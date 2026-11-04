[Português](API-de-Entrada)

# Input API

`UTFKctInputManager` (`core/input_manager.gd`) is an autoload. It picks the
input source, filters the joints, runs the gestures, and gives your scene the
same numbers from a Kinect v1, a Kinect v2, SimBridge, or the mouse. Your scene
talks to it and to nothing below it.

```
bridge process -> input adapter -> UTFKctInputManager -> UTFKctAccessibilityManager -> your scene
```

It runs with `process_priority = -100`, so its values are current when your
`_process()` reads them. The full reference is
[`docs/KINECT_INTEGRATION.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#read-input-in-a-scene).

## Coordinate spaces

| Space | Range | Axes | Returned by |
| --- | --- | --- | --- |
| Sensor meters | meters | `+X` player's right, `+Y` up, `+Z` away from the sensor | `get_player_state()` |
| Normalized | 0..1 | x toward the player's right, y up | `get_hand_cursor(hand)` |
| Screen | pixels | x right, y down | `UTFKctHandCursor.to_screen(normalized, viewport_size)` |

Normalized values are body relative. `UTFKctAccessibilityManager` measures
each hand from the shoulder center, scales it by the calibrated limits, and
clamps it to 0..1.

## Hands and pointers

| Method | Returns |
| --- | --- |
| `get_hand_ids() -> Array[StringName]` | `[&"left", &"right"]`, the player's own hands |
| `get_pointer_ids() -> Array[StringName]` | The hands in single player. With seats taken, one or two pointers per seated player |
| `is_hand_tracked(hand: StringName) -> bool` | True while that hand's joint is `TRACKED` |
| `is_any_hand_tracked() -> bool` | True when at least one hand is `TRACKED` |
| `is_hand_resting(hand: StringName) -> bool` | True while the hand hangs at the player's side |
| `is_hand_pointing(hand: StringName) -> bool` | `TRACKED` and not resting. Only a pointing hand charges a dwell |
| `is_hand_present(hand: StringName) -> bool` | Pointing, or frozen for less than `HAND_GRACE_SECONDS` (0.6 s) |
| `is_hand_visible(hand: StringName) -> bool` | Whether a cursor should be drawn for this hand |
| `get_hand_cursor(hand: StringName) -> Vector2` | The calibrated, smoothed 0..1 cursor. It freezes while the hand is not `TRACKED` |

Every per-hand method also accepts the pointer ids from `get_pointer_ids()`.

## Tracking and source

| Method or signal | Meaning |
| --- | --- |
| `is_player_tracked() -> bool` | A body is tracked right now |
| `signal player_detected()` | A body became tracked |
| `signal player_lost()` | The tracked body was lost |
| `signal adapter_changed(source_id: StringName)` | The active source changed |
| `get_active_source() -> StringName` | `&"kinect_v2"`, `&"kinect_v1"`, or `&"mouse_keyboard"` |
| `get_roster_source() -> StringName` | The source the roster reads. Stays the Kinect while the mouse has control |
| `get_device_info() -> Dictionary` | The bridge's `hello` fields, such as `dev`, `rate`, `fov`, `min_dist`, and `seated`, plus `smoothing_default` |
| `get_control_state() -> StringName` | `CONTROL_KINECT` or `CONTROL_MOUSE` |
| `signal control_state_changed(state: StringName)` | Control moved between the sensor and the mouse |
| `is_mouse_ignored() -> bool` | True while the sensor has control and mouse events are swallowed |

The signals only report changes. Read `is_player_tracked()` once in `_ready()`
as well. SimBridge reports as one of the Kinect sources.

## Joints

`get_player_state() -> UTFKctPlayerInputState` returns the current frame.
Treat it as read-only: the manager replaces it every frame.

```gdscript
var state := UTFKctInputManager.get_player_state()
var head := state.get_joint(UTFKctGenericJoint.Id.HEAD)
if head != null and head.tracking == UTFKctGenericJoint.Tracking.TRACKED:
	print(head.position)
```

- `UTFKctGenericJoint.Id` has eleven joints: `HEAD`, `TORSO`, `HIP_CENTER`,
  `SHOULDER_LEFT`, `SHOULDER_RIGHT`, `ELBOW_LEFT`, `ELBOW_RIGHT`,
  `WRIST_LEFT`, `WRIST_RIGHT`, `HAND_LEFT`, and `HAND_RIGHT`.
- `UTFKctGenericJoint.Tracking` is `NOT_TRACKED` (0), `INFERRED` (1), or
  `TRACKED` (2). `UTFKctJointData.is_usable()` is true for the last two.
- `get_joint(id)` returns null for an absent joint.
- `state.player_tracked`, `state.body_id`, `state.source_id`, and
  `state.timestamp_ms` describe the frame.
- `state.shoulder_center()` falls back to one shoulder, then the torso.

With a Kinect source, a One Euro filter (`core/hand_motion_filter.gd`) runs on
every joint. An inferred joint stays at its last tracked position. The default
strength is 0.35 for Kinect v1 and 0.20 for Kinect v2.

## Gestures

| Signal | Meaning |
| --- | --- |
| `swipe_left()`, `swipe_right()` | A fast sideways flick past the profile's swipe threshold |
| `lean_changed(direction: int)` | The torso leans: -1 left, 1 right, 0 back to center |

Swipe and lean run on one hand the manager picks: the right hand, until it has
been unable to point for 0.4 s while the left one can. Never make a lean
required to play.

## Dwell

| Method or signal | Meaning |
| --- | --- |
| `set_hand_owner(hand: StringName, target_id: StringName) -> bool` | Claim a hand for a target, or release it with `&""`. False while another hand holds the target |
| `get_hand_owner(hand: StringName) -> StringName` | The target this hand holds |
| `get_target_hand(target_id: StringName) -> StringName` | The hand holding this target |
| `get_hand_dwell_progress(hand: StringName) -> float` | 0..1 over the profile's dwell duration |
| `hand_dwell_started`, `hand_dwell_progress_changed`, `hand_dwell_completed`, `hand_dwell_cancelled` | Each carries `(hand, target_id)`. Progress also carries `progress: float` |

[Dwell and UI Components](Dwell-and-UI-Components) shows the claim loop.

## Hand shapes

Kinect v2 reports whether a hand is open, closed, or in a lasso. Kinect v1
cannot. Every game must run on a Kinect v1, a Kinect v2, or the mouse, so a
grab is an optional shortcut and dwell stays the input that works everywhere.

| Method, signal, or constant | Meaning |
| --- | --- |
| `supports_hand_states() -> bool` | True when the source behind `get_pointer_ids()` reports shapes: a Kinect v2 bridge (or SimBridge `--grip`) that announced `hand_state`, or the mouse. False on Kinect v1. During a mouse override it answers for the mouse |
| `supports_hand_states_for(pointer: StringName) -> bool` | The same for one pointer. False for a pointer not in `get_pointer_ids()` |
| `get_hand_state(pointer: StringName) -> int` | The debounced shape for `&"left"`, `&"right"`, or a seat pointer such as `&"p1"` or `&"p2_left"` |
| `is_hand_closed(pointer: StringName) -> bool` | The shape is `HAND_STATE_CLOSED` |
| `signal hand_state_changed(pointer: StringName, state: int)` | Fires once per debounced change, including the drop back to unknown. Only visible pointers fire it, and a pointer that goes away while holding a shape fires `HAND_STATE_UNKNOWN` first |
| `HAND_STATE_UNKNOWN`, `HAND_STATE_OPEN`, `HAND_STATE_CLOSED`, `HAND_STATE_LASSO` | 0, 1, 2, 3 |

`get_hand_state` is `HAND_STATE_UNKNOWN` when the source has no shapes, when
nobody is tracked, while the hand rests, and for a pointer not in
`get_pointer_ids()`. A new shape is reported after `HAND_STATE_HOLD_SECONDS`
(0.1 s) of high-confidence readings of it, so a flickering fist never fires
twice; unsure frames in between pause that count. Frames that do not confirm
the current shape add doubt, and `HAND_STATE_LOW_CONFIDENCE_HOLD_SECONDS`
(0.3 s) of doubt drops it to unknown. In follow mode a seat pointer that moves
to the other hand starts over at unknown. With the mouse, holding the left
button closes `&"right"` at once; a mouse-driven seat pointer still goes
through the debounce.

Keep the dwell path on every target and treat a fist over the claimed target
as a faster press:

```gdscript
func _on_hand_state_changed(pointer: StringName, state: int) -> void:
	if state == UTFKctInputManager.HAND_STATE_CLOSED \
			and UTFKctInputManager.get_hand_owner(pointer) == &"crate":
		pick_up()  # also called from hand_dwell_completed; ignores a second call
```

Show a "close your hand" hint only while `supports_hand_states()` is true.
The full guide is
[`docs/KINECT_INTEGRATION.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#hand-shapes).

## Shadows

`get_shadow_frame() -> Dictionary` returns the newest composed 1280x720 label
image, or `{}` when the source has none. The keys are `image` (`FORMAT_L8`),
`body_ids`, `tracked_body_ids`, `visible_labels`, `timestamp_ms`,
`sensor_timestamp_ms`, and `session`. Label 0 is background and labels 1 to 6
are body slots. The image expires after 200 ms, and the mouse and SimBridge
never send one, so handle `{}` every frame.

`get_player_silhouette()` and `get_player_silhouettes()` return the older
64x53 bit masks from bridges built before the composed image.

## Multiplayer

| Method or signal | Meaning |
| --- | --- |
| `get_roster() -> UTFKctPlayerRoster` | The seats |
| `is_multiplayer_enabled() -> bool`, `set_multiplayer_enabled(enabled: bool, persist: bool = false)` | The roster on or off |
| `get_join_mode() -> StringName`, `set_join_mode(mode: StringName, persist: bool = false) -> bool`, `cycle_join_mode(persist: bool = false) -> StringName` | How a new player joins |
| `get_cursor_mode() -> StringName`, `set_cursor_mode(mode: StringName, persist: bool = false) -> bool` | `follow` or `both_hands` |
| `get_max_players() -> int`, `set_max_players(count: int)`, `get_device_max_bodies() -> int` | Seat limits |
| `open_lobby_session()`, `close_lobby_session(start: bool)`, `is_lobby_open() -> bool` | The lobby's join session |
| `set_accepting_joins(accepting: bool)`, `is_accepting_joins() -> bool` | The join gate |
| `get_lead_slot() -> int`, `get_pointer_slot(pointer)`, `get_pointer_hand(pointer)`, `get_pointer_color(pointer)`, `get_pointer_label(pointer)` | Seat and pointer lookups |
| `roster_player_joined`, `roster_player_left`, `roster_player_lost`, `roster_player_restored` | Each carries the `UTFKctPlayerSlot` |
| `roster_slot_changed(slot, old_body_id)`, `multiplayer_changed`, `join_mode_changed`, `cursor_mode_changed`, `pointers_changed`, `accepting_joins_changed` | State changes |

See [Multiplayer](Multiplayer).
