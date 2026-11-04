[Português](Mouse-e-Teclado)

# Mouse fallback

You can build and test a Kinect scene with no sensor. The mouse and keyboard
adapter (`core/adapters/mouse_keyboard_adapter.gd`) is always available, and it
takes over whenever no bridge streams. Your scene reads it through the same
`UTFKctInputManager` calls.

## What the mouse does

The adapter builds a synthetic upper body in meters from the pointer position,
then sends it through the normal pipeline. Calibration, filtering, dwell, and
swipes all run on it.

- The pointer drives the right arm only. `is_hand_tracked(&"left")` stays
  false, and the left hand never gets a cursor.
- Holding the left mouse button raises the left hand above the head. That
  raise exists only for the multiplayer join rule, so the mouse can seat
  Player 1 in the lobby.
- The synthetic head sits 6 cm above the highest point the pointing hand
  reaches (`HEAD_CLEARANCE`), so the pointer never counts as a raised hand.
- With no Kinect connected the player is always tracked, so `player_lost`
  never fires.
- A or the Left arrow, and D or the Right arrow (`debug_swipe_left` and
  `debug_swipe_right`), move the hand sideways fast enough to fire a swipe.
- There is no shadow image.
- `get_active_source()` returns `&"mouse_keyboard"`
  (`UTFKctInputAdapter.SOURCE_MOUSE`).

A scene that needs a left hand has to offer its own stand-in. The four corners
example relabels the mouse hand when you press Tab:

```gdscript
if UTFKctInputManager.get_active_source() == UTFKctInputAdapter.SOURCE_MOUSE and normalized.has(&"right"):
	normalized = {_mouse_plays: normalized[&"right"]}
```

## The mouse with a Kinect connected

With a Kinect adapter active, `UTFKctInputManager` hands control between the
sensor and the mouse. `get_control_state()` returns `CONTROL_KINECT` or
`CONTROL_MOUSE`, and `control_state_changed` fires on every change.

| Control passes to | When |
| --- | --- |
| Kinect | A tracked body has at least one `TRACKED` hand, and the mouse has not moved or clicked for `CONTROL_MOUSE_STILL_SECONDS` (1.5 s) |
| Mouse | No Kinect hand has been on screen for `CONTROL_HANDS_GONE_SECONDS` (1 s), any mouse button is pressed, or the mouse travels `CONTROL_MOUSE_TRAVEL_FRACTION` (4%) of the viewport diagonal within 0.5 s |

- While the Kinect has control, the OS cursor is hidden and
  `UTFKctInputManager._input` swallows every mouse event. The click that takes
  control is swallowed too. A desk bump of a few pixels does not count.
- While the mouse has control, the Kinect adapter stays active. The roster
  keeps reading Kinect bodies, `get_roster_source()` still names the sensor,
  and seats survive the hand-off in both directions.
- If control falls to the mouse without anyone touching it, nobody is tracked
  until the mouse moves or clicks. This matches a Kinect with nobody in front
  of it.

`_input` runs in reverse tree order, so your scene's `_input` sees a mouse
event before the manager swallows it. If your scene reads mouse buttons in
`_input`, check `UTFKctInputManager.is_mouse_ignored()` first.

## SimBridge, the other option

The mouse skips the Kinect adapter. To test the Kinect path itself without a
sensor, run SimBridge with `-- --bridge-variant=sim`. It sends a synthetic
seated skeleton over the real protocol. See [Bridges](Bridges#simbridge).

Full reference:
[`docs/KINECT_INTEGRATION.md`, Work without a sensor](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#work-without-a-sensor).
