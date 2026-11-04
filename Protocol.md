[Português](Protocolo)

# Protocol

A bridge talks to the game over loopback UDP. You only need this page to write
a new bridge or to debug traffic. Game code never sees packets. The full
specification is
[`docs/PROTOCOL.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/PROTOCOL.md).

## Transport

- UDP over IPv4, on `127.0.0.1` only.
- The game listens on port 27015 (`utfpr_kinect/bridge/udp_port`).
- The body socket carries one UTF-8 JSON object per datagram, with no framing.
- A second socket carries the binary shadow image, on port 27016 by default.
  `utfpr_kinect/bridge/visual_port` set to 0 means the body port plus one.
- Every datagram stays under 1200 bytes. A `body` packet is about 400 bytes.

## Bridge to game

### hello

Sent once per second while the bridge runs, even before it sees a body. The
game picks its adapter from `dev` and does no SDK probing of its own.

```json
{"t": "hello", "proto": 1, "dev": "kinect_v1", "sdk": "1.8.0", "rate": 30,
 "fov": [57.0, 43.0], "depth": [640, 480], "min_dist": 0.8, "max_dist": 4.0,
 "seated": true, "bodies": 2}
```

Only `t`, `proto`, and `dev` are required. `dev` is `kinect_v1`, `kinect_v2`,
or `sim`. `bodies` is 6 for Kinect v2, 2 for Kinect v1, and the `--players`
count for SimBridge. Current Kinect bridges also send `silhouette`,
`shadow_format`, `visual_port`, and `visual_session`. The Kinect v2 bridge, and
SimBridge with `--grip`, send `"hand_state": true` because their body packets
carry hand shapes. The Kinect v1 bridge never does. The game ignores fields it
does not know.

### body

Sent at `rate` Hz, also when nobody is tracked, so the game can tell "bridge
alive, no player" from "bridge dead".

```json
{"t": "body", "ts": 1737480000123, "tracked": true, "bid": 1,
 "j": {"head": [0.02, 0.61, 2.10, 2], "hand_right": [0.33, -0.01, 1.94, 2]},
 "hs": [1, 2], "hc": [1, 1]}
```

- `ts` is a millisecond timestamp that strictly increases within one bridge
  session. The game drops a packet whose `ts` is not newer than the last one.
- `bid` is a small bridge-local body id.
- Each joint is `[x, y, z, state]` in meters, sensor space: `+X` the player's
  right, `+Y` up, `+Z` away from the sensor. `state` is 0 not tracked,
  1 inferred, 2 tracked.
- With `tracked` false, `j`, `hs`, and `hc` are left out. A joint the device
  cannot supply is left out, never sent as null.
- `hs` and `hc` are optional and list the left hand first. `hs` is 0 unknown,
  1 open, 2 closed, 3 lasso. `hc` is 0 low or 1 high confidence. The v2 bridge
  maps `Body.HandLeftState`, `Body.HandRightState`, `Body.HandLeftConfidence`,
  and `Body.HandRightConfidence`; `NotTracked` becomes 0. A game that ignores
  both fields keeps working.

### mbody

Sent only when the bridge runs with `--multi`. After the `body` packet for the
locked body, the bridge sends one `mbody` per tracked body, the locked one
included, with the same `ts`:

```json
{"t":"mbody","ts":1737480000123,"bid":3,"i":0,"n":2,"j":{"head":[0.02,0.61,2.1,2]},"hs":[1,2],"hc":[1,1]}
{"t":"mbody","ts":1737480000123,"bid":1,"i":1,"n":2,"j":{"head":[-0.61,0.6,2.4,2]},"hs":[0,1],"hc":[0,1]}
```

A frame is complete once `i` values 0 to `n - 1` arrive. A frame with nobody
tracked carries one marker, `{"t":"mbody","ts":...,"n":0}`. Each `mbody`
carries its own body's `hs` and `hc`. The largest `mbody`, with all eleven
joints and both hand fields, is about 545 bytes.

### Shadow image (KSV1)

Current Kinect v1 and v2 bridges compose one 1280x720 L8 label image from the
depth segmentation. Label 0 is background and labels 1 to 6 are body slots.
Each datagram has a 56-byte little-endian header followed by up to 1100 bytes
of gzip data:

| Offset | Bytes | Value |
| --- | --- | --- |
| 0 | 4 | ASCII `KSV1` |
| 4 | 8 | Visual session |
| 12 | 8 | Body frame timestamp, shared with `body` and `mbody` |
| 20 | 4 | Compressed frame length, at most 1048576 |
| 24 | 2 | Chunk index |
| 26 | 2 | Chunk count |
| 28 | 2 | Width, 1280 |
| 30 | 2 | Height, 720 |
| 32 | 24 | Six signed 32-bit body ids. Zero marks an empty slot |

The game accepts chunks in any order, decodes only the newest complete frame,
and drops images older than 200 ms. Older bridges send a JSON `silhouette`
bit mask instead, which the game still reads.

### bye

Sent on a clean shutdown, so the game drops to the fallback adapter at once:
`{"t": "bye", "dev": "kinect_v2"}`.

## Game to bridge

Optional. A bridge that ignores these is still compliant: `{"t": "ping"}`
(answered with `{"t":"pong"}`), `{"t": "set_rate", "rate": 30}`, and
`{"t": "set_seated", "seated": true}`.

## The eleven joints

`head`, `torso`, `hip_center`, `shoulder_left`, `shoulder_right`,
`elbow_left`, `elbow_right`, `wrist_left`, `wrist_right`, `hand_left`, and
`hand_right`. Both sensor generations track all eleven. Nothing else may
appear in `j`. Hand shapes travel in `hs` and `hc` instead, because only
Kinect v2 has them; on Kinect v1 dwell does that job.

The game calls a player tracked when `tracked` is true and `head`, `torso`,
and one hand have `state` 1 or more. Kinect v1 seated mode leaves `Spine` and
`HipCenter` untracked, so the v1 bridge estimates both from the shoulders and
marks them inferred.

## Timeouts and supervision

- No datagram for 2.0 s: the game treats the bridge as dead, falls back to the
  next adapter, and emits `player_lost`.
- A `hello` with a different `dev`: the game switches adapters.
- The supervisor kills a bridge that sends nothing for 3 s after streaming, or
  nothing within 8 s of launch.

Every bridge accepts `--parent-pid <n>` (exit when process `n` is gone),
`--stdin-control` (exit on a `stop` line or a closed stdin), `--verbose` (one
stats line per second), and `--multi`. On quit the game writes `stop`, waits up
to 0.6 s, and then kills the bridge.
