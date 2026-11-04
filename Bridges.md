[Português](Bridges-do-Sensor)

# Bridges

The game never links a Kinect SDK. A bridge is a small console program that
links one SDK, reads the sensor, and streams joints to the game over loopback
UDP. Kinect v1 and v2 runtimes never have to load in one process.

| Project | Target | Needs |
| --- | --- | --- |
| `bridge/KinectV1Bridge/` | `net48`, x86 | Kinect for Windows SDK 1.8 |
| `bridge/KinectV2Bridge/` | `net48`, x64 | Kinect for Windows SDK 2.0 |
| `bridge/SimBridge/` | `net7.0` | nothing |

All three link `bridge/Shared/BridgeCore.cs`, which holds the packet types,
the JSON writer, the joint names, and the body lock. The wire format cannot
drift between them.

Both sensor SDKs ship .NET Framework assemblies that Microsoft never ported,
so .NET Core and .NET 5 or newer cannot host them. `net48` is the only target
that works. `KinectV2Bridge` is x64 because the v2 driver and service are
64-bit only.

## Hand shapes

`KinectV2Bridge` sends each body's hand shape, open, closed, or lasso, as the
optional `hs` and `hc` fields and announces `hand_state` in `hello`.
`KinectV1Bridge` sends neither, because SDK 1.8 skeletons have no hand shape.
The Kinect for Windows Toolkit 1.8 `InteractionStream` reports grip and
release, and it is the only possible v1 source; the bridge does not use it. On
v1 the game reads every hand as unknown, so games keep dwell and swipe as the
input that works on every sensor. See [Input API](Input-API#hand-shapes).

## The game starts the bridge

`UTFKctInputManager` creates a bridge supervisor (`core/bridge_supervisor.gd`)
in its `_ready()`. The supervisor runs for every scene, including one you start
with F6. At startup it:

1. Listens for 1.2 s. If datagrams already arrive, it adopts that bridge and
   leaves it running.
2. Otherwise launches a bridge. The `auto` variant tries v2 first, and when
   that exits without sending anything, the next attempt uses v1.
3. Restarts a bridge that exits or goes silent for 3 s, waiting 1, 2, 4, 8,
   and then 15 s between attempts. 20 s of clean streaming resets the wait.
4. Stops the bridge when the game quits.

The supervisor is off in a headless run unless you pass `--bridge`, so tests
never launch one.

## Where the game looks

From the editor, under `addons/utfpr_kinect/bridge/`:

1. `<Name>/bin/Release/<framework>/<Name>.exe`, your own build. `<framework>`
   is `net48` or `net7.0`.
2. `<Name>/bin/Debug/<framework>/<Name>.exe`
3. `prebuilt/<Name>/<Name>.exe`, the committed build
4. `<Name>/<Name>.exe`

In an exported game: `bridge/<Name>/<Name>.exe` next to the executable, then
`bridge/<Name>.exe`, then `<Name>.exe` in the game folder.

`exe_path` in the bridge config file, or `--bridge-path=<file>`, beats all of
these. A missing override is an error, and the game does not fall back.

## Prebuilt bridges

`bridge/prebuilt/` holds Release builds of all three, so a fresh checkout runs
without the .NET SDK or a Kinect SDK.

| Folder | Runs with |
| --- | --- |
| `prebuilt/SimBridge/` | .NET 7 runtime or newer. `RollForward` is `Major`, so .NET 8 or 9 also works |
| `prebuilt/KinectV2Bridge/` | .NET Framework 4.8 and the Kinect for Windows Runtime 2.0 |
| `prebuilt/KinectV1Bridge/` | .NET Framework 4.8 and the Kinect for Windows Runtime 1.8 |

`Microsoft.Kinect.dll` is left out. The Kinect runtime installs it into the
global assembly cache, and the SDK license lists only the runtime installer as
redistributable. A sensor bridge started without its runtime prints
`Microsoft.Kinect 1.8 is not installed` (or 2.0) and exits with code 1.

## Rebuild

`bridge/build.ps1` runs `dotnet build -c Release` for each bridge and replaces
its `prebuilt/<Name>/` folder. It needs the .NET SDK 7.0 or newer.
`bridge/build.cmd` runs the same script from `cmd`.

```bat
bridge\build.cmd
bridge\build.cmd -Bridge SimBridge
bridge\build.cmd -KinectSdk10Dir "C:\Program Files\Microsoft SDKs\Kinect\v1.8"
```

- `-Bridge` takes `SimBridge`, `KinectV2Bridge`, `KinectV1Bridge`, or several.
  The default is all three.
- The sensor bridges compile against `Assemblies\Microsoft.Kinect.dll` under
  `KINECTSDK10_DIR` and `KINECTSDK20_DIR`, which the SDK installers set.
  `-KinectSdk10Dir` and `-KinectSdk20Dir` override them.
- When an SDK is missing, the script names it, skips that bridge, leaves its
  old `prebuilt/` folder alone, and exits with code 1.

Commit the new files in `prebuilt/` afterwards. To build one project without
touching `prebuilt/`:

```
dotnet build addons/utfpr_kinect/bridge/KinectV2Bridge -c Release
```

## SimBridge

SimBridge sends a synthetic seated skeleton over the real protocol, so the
Kinect code path runs with no sensor. Start it with `-- --bridge-variant=sim`,
press F7 in the overlay until the variant reads `sim`, or run it yourself
before the game:

```
dotnet run --project addons/utfpr_kinect/bridge/SimBridge -- --motion sweep
dotnet run --project addons/utfpr_kinect/bridge/SimBridge -- --dev kinect_v1 --motion lost
dotnet run --project addons/utfpr_kinect/bridge/SimBridge -- --multi --players 4
```

| `--motion` | What the hand does |
| --- | --- |
| `idle` | Drifts a few millimeters |
| `sweep` | Crosses the full reach over 20 s |
| `dwell` | Moves to a point, holds 3 s, moves on |
| `swipe` | Rests, dashes in 0.3 s, returns over 4 s |
| `lost` | 4 s tracked, then 3 s untracked |

Other flags: `--dev kinect_v1|kinect_v2|sim`, `--hand left|right`,
`--reach <metres>`, `--noise <metres>`, `--intruder`, `--duration <s>`, and
`--players <n>`. `--grip none|cycle|open|closed` adds hand shapes for the
driven hand: `cycle` repeats open, a 40 ms closed flicker, a held fist, and a
short low-confidence spell every 5 s. SimBridge refuses `--grip` with
`--dev kinect_v1`. The game has no adapter for `--dev sim`, so with that value
it stays on the mouse. For the full list, run
`dotnet run --project addons/utfpr_kinect/bridge/SimBridge -- --help`.

## Game command line

Put these after `--` on the game's command line:

| Argument | Effect |
| --- | --- |
| `--no-bridge` | Do not launch a bridge this run |
| `--bridge` | Launch a bridge even in a headless run |
| `--bridge-variant=<auto, v2, v1, sim>` | Use this bridge for this run |
| `--bridge-path=<file>` | Use this executable for this run |
| `--bridge-verbose` | Pass `--verbose` to the bridge |
| `--bridge-players=<1..6>` | Players SimBridge simulates in multiplayer |
| `--multiplayer`, `--no-multiplayer` | Turn the roster on or off for this run |
| `--join-mode=<raise_hand, stand_still, either>` | Join mode for this run |
| `--max-players=<1..6>` | Most players at once, for this run |
| `--cursor-mode=<follow, both_hands>` | Cursor mode for this run |
| `--accept-joins` | Accept joins without the lobby |

The overlay saves its choices to the bridge config file
(`utfpr_kinect/storage/bridge_config_path`): `autostart`, `auto_restart`,
`variant`, `mask_size`, `verbose`, `exe_path`, `extra_args`, and
`sim_players` in `[bridge]`, and `enabled`, `join_mode`, and `cursor_mode` in
`[multiplayer]`. A command-line override is never saved.

## What is verified

SimBridge is built, run, and checked on the wire. Both sensor bridges compile
in Release against the installed SDKs. A connected Kinect v1 or v2 has not yet
been used to verify live streaming, tracking quality, the `--multi` path, or
how reliably a real fist reads as closed. The v2 hand shape mapping has not
been compiled yet.
[`bridge/README.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/bridge/README.md#what-is-verified-and-what-is-not)
lists the open hardware checks.
