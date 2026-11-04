[Português](Multijogador)

# Multiplayer

Multiplayer is off by default. With it on, the module tracks several bodies,
gives each seated player a seat, a color, and a cursor, and lets any of them
press a dwell button. A game written for one player keeps working, because
every single-player call follows the lead seat.

## Seats per sensor

| Source | Seats |
| --- | --- |
| Kinect v2 | 6 |
| Kinect v1 | 2. SDK 1.8 tracks joints for two skeletons only |
| SimBridge | The `--players` count, 1 to 6 |
| Mouse | 1 |

The bridge announces its limit in `hello.bodies`. `get_device_max_bodies()`
reads it, and `utfpr_kinect/multiplayer/max_players` (default 6) caps it too.

## Turn it on

- Press F11 in the [debug overlay](Debug-Overlay). The choice is saved.
- Pass `-- --multiplayer` on the command line, for one run.
- Call `UTFKctInputManager.set_multiplayer_enabled(true)`.

The supervisor then relaunches a bridge it started, with `--multi`. A bridge
built before multiplayer exits with code 2 on that flag. The supervisor retries
it once without the flag and keeps it single-body for the session.

## The Play together lobby

`ui/lobby.tscn` (`UTFKctPlayLobby`) seats players one at a time, always in the
lowest free seat: "Player 1, raise your hand", then Player 2, and so on.

- A player joins by holding a tracked hand at least 5 cm above the head for
  0.6 s. Two players raising at once both get seats.
- A seat whose player walks away shows "Come back" for 1.5 s, then frees up.
- Start is enabled once one seat is taken, and any seated player can hold it.
  Back and Escape leave.
- Each seat card shows the slot color, a `P1` badge, and a state word, so
  nobody has to tell colors apart.
- Every prompt goes through the narration hook. See [Host Hooks](Host-Hooks).

The lobby never changes scenes. It emits `closed(start: bool)`. Start keeps the
seats. Back frees them and restores the previous multiplayer setting.

Joins only count while the join gate is open. The lobby opens it with
`open_lobby_session()` and closes it with `close_lobby_session(start)`. For
development, `-- --accept-joins` leaves the gate open without the lobby.

## Join modes

Shift+F11 cycles the mode, `-- --join-mode=` sets it for one run, and
`set_join_mode()` sets it from code.

| Mode | A player joins by |
| --- | --- |
| `raise_hand` | Holding a tracked hand above the head for 0.6 s. The default |
| `stand_still` | Staying inside the play area (1.0 to 3.5 m away, within 1 m of center) without moving more than 12 cm for 2 s, while holding a tracked hand out in front of the torso and above the hip. Works seated or in a wheelchair |
| `either` | Whichever finishes first |

The lobby prompt always says "raise your hand", even in `stand_still` mode.

## Pointers

Menus loop over `UTFKctInputManager.get_pointer_ids()`. With no seat taken it
returns `[&"left", &"right"]`. With seats taken it returns each seated
player's pointers in slot order. Every per-hand call accepts these ids.

| Cursor mode | Pointers per player |
| --- | --- |
| `follow` (default) | One: `&"p1"` to `&"p6"`. It follows one hand and switches after that hand has been unable to point for 0.4 s while the other can |
| `both_hands` | Two: `&"pN_left"` and `&"pN_right"` |

The player switches the mode with the Pointers in a group tile, and
`-- --cursor-mode=follow` or `both_hands` overrides it for one run.

The lowest occupied seat is the lead. `get_player_state()`, `get_hand_cursor()`
with `&"left"` and `&"right"`, and the gestures all follow the lead. When the
lead leaves, the next occupied seat becomes lead.

## The roster

`UTFKctInputManager.get_roster()` returns a `UTFKctPlayerRoster` of
`UTFKctPlayerSlot` seats.

```gdscript
func _ready() -> void:
	UTFKctInputManager.roster_player_joined.connect(_on_joined)

func _on_joined(slot: UTFKctPlayerSlot) -> void:
	print("%s joined on body %d" % [slot.label, slot.body_id])

func _process(_delta: float) -> void:
	var shared := UTFKctAccessibilityManager.get_profile()
	for slot in UTFKctInputManager.get_roster().get_active_slots():
		var cursor := slot.normalize_joint(UTFKctGenericJoint.Id.HAND_RIGHT, shared)
```

A slot has `index`, `label` (`P1` to `P6`), `color` (Okabe-Ito colors),
`status` (`EMPTY`, `ACTIVE`, or `LOST`), `body_id`, and `state`, that body's
latest `UTFKctPlayerInputState` in raw meters. `normalize_joint(id, shared)`
returns (-1, -1) when the slot is not active.

Roster methods: `get_slots()`, `get_active_slots()`, `get_slot(index)`,
`get_slot_for_body(body_id)`, `active_count()`, `occupied_count()`,
`is_full()`, and `get_join_progress()`, which maps each waiting body id to
0..1 for a join ring.

The roster keeps a seat when two players cross, because both SDKs keep a body
id through a cross. When the sensor issues a new id after a full occlusion, the
seat takes the nearest unclaimed body within 0.45 m of where it was last seen.

## Known limits

- The sensor bridges' `--multi` path compiles but has not run against a real
  sensor. SimBridge checks it on the wire.
- Calibration is shared. Per-player calibration needs a capture that reads one
  slot, and saving it needs an identity that survives a session.
- Re-acquire uses position only. A newcomer who steps into a lost player's spot
  within the 1.5 s grace takes that seat.

Full reference:
[`docs/MULTIPLAYER.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/MULTIPLAYER.md).
