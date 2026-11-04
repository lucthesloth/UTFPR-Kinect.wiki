[Português](Dwell-e-Componentes-de-Interface)

# Dwell and UI components

Dwell is the only selection gesture in the module. The player holds a hand
still over a target, a ring fills, and the target fires. The hold takes the
profile's `dwell_duration`, 1.4 s by default. No screen in the module needs a
mouse click.

## Claim a hand yourself

`UTFKctInputManager` runs one dwell per hand or pointer. A target claims a hand
while that hand is over it and releases it with an empty id. A target belongs
to one hand at a time, so two hands on one button cannot press it twice.

```gdscript
const BUTTON_ID := &"my_button"

func _process(_delta: float) -> void:
	for hand in UTFKctInputManager.get_pointer_ids():
		var point := UTFKctHandCursor.to_screen(UTFKctInputManager.get_hand_cursor(hand), size)
		var over := UTFKctInputManager.is_hand_present(hand) and button_rect.has_point(point)
		if over and UTFKctInputManager.get_target_hand(BUTTON_ID).is_empty():
			UTFKctInputManager.set_hand_owner(hand, BUTTON_ID)
		elif not over and UTFKctInputManager.get_hand_owner(hand) == BUTTON_ID:
			UTFKctInputManager.set_hand_owner(hand, &"")

func _exit_tree() -> void:
	var hand := UTFKctInputManager.get_target_hand(BUTTON_ID)
	if not hand.is_empty():
		UTFKctInputManager.set_hand_owner(hand, &"")
```

Release every hand in `_exit_tree()`, because `UTFKctInputManager` outlives
your scene. Then connect `hand_dwell_completed(hand, target_id)` and check
`target_id`. Progress only runs while the owning hand points, that is, while
it is `TRACKED` and raised.

## UTFKctDwellTile

`ui/dwell_tile.gd` does the claim loop for you. It extends `PanelContainer`.

| Member | Meaning |
| --- | --- |
| `@export var target_id: StringName` | The dwell id. Must be unique among live tiles |
| `@export var enabled: bool` | False ignores every hand. Also `set_enabled(value)` |
| `@export var kind: Kind` | `SETTING`, `NAV`, `PRIMARY`, or `CHOICE`. Picks the theme variation |
| `var selected: bool` | Draws a steady border and a check badge, for the current value of a picker |
| `signal activated()` | The hold completed |
| `signal focus_changed(focused: bool)` | A hand moved onto or off the tile |
| `is_focused()`, `is_armed()`, `has_hand(hand)`, `contains_hand(hand)` | State queries |

The rules it follows:

- The tile is never smaller than `MINIMUM_SIDE` (280 px), and it accepts a hand
  up to `EDGE_FORGIVENESS` (24 px) outside its edge.
- A new tile ignores hands for `ARM_DELAY` (0.35 s), and only arms after every
  hand has left it. A page that appears under a raised hand cannot fire at once.
- The first pointer to charge owns the tile. Other pointers only light the
  focus ring, and one of them takes over when the owner leaves.
- A hand resting at the player's side is ignored.

## UTFKctDwellProgress

`ui/dwell_progress.gd` is a `Sprite2D` ring with 21 frames. It picks the frame
from progress, not from a clock, so the ring goes back down when a shaky hand
loses ground. A knob marks the head of the arc, so the ring reads without
color.

- `@export var only_target: StringName`: show one target only. Empty follows
  any target.
- `@export var only_hand: StringName`: show one pointer only, such as
  `&"left"` or `&"p2_left"`. Set it before the ring enters the tree.
- `set_progress(progress: float)` and `frame_for_progress(progress) -> int`
  drive it by hand.

## UTFKctHandCursor

`ui/cursor.tscn` is a `CanvasLayer` that draws one cursor per pointer, with a
dwell ring each. The left hand is the right hand's art mirrored. A seated
player's cursor takes the seat color and a `P1`..`P6` badge, so identity
never rests on color alone. A frozen hand draws at half opacity, a resting
hand at 0.3, and a hand gone longer than the grace time disappears. When nobody
is tracked, a hint replaces the cursors after 0.6 s.

It also holds the static helpers every scene uses:

- `UTFKctHandCursor.to_screen(normalized: Vector2, viewport_size: Vector2) -> Vector2`
- `UTFKctHandCursor.to_normalized(point: Vector2, viewport_size: Vector2) -> Vector2`

## Ready-made screens

No screen changes scenes. Each one emits a signal and your game decides where
to go.

| Scene | Class | Signals |
| --- | --- | --- |
| `ui/calibration.tscn` | `UTFKctCalibrationUI` | `finished(skipped: bool)` |
| `ui/accessibility_ui.tscn` | `UTFKctAccessibilityUI` | `closed()`, `calibration_requested()`, `defaults_restored()` |
| `ui/lobby.tscn` | `UTFKctPlayLobby` | `closed(start: bool)` |
| `ui/cursor.tscn` | `UTFKctHandCursor` | none |

If nothing is connected when calibration finishes or the lobby closes, the
screen stays put and logs one warning that names the signal.

## Add tiles to the settings panel

`UTFKctAccessibilityUI` owns two pages, `PAGE_SETTINGS` and `PAGE_ACTIONS`.
Your game adds tiles to them and adds pages of its own:

```gdscript
var panel := $Panel as UTFKctAccessibilityUI
var look := panel.add_page(&"ui.accessibility.subtitle_look", 2)
panel.add_tile(UTFKctAccessibilityUI.PAGE_ACTIONS, {
	"id": &"acc_look", "role": &"action", "icon": "res://icons/leaf.svg",
	"opens_page": look,
})
panel.add_tile(look, {
	"id": &"acc_trail", "role": &"setting", "icon": "res://icons/comet.svg",
	"state": func() -> Dictionary: return {"label": trail_name(), "index": trail},
	"choices": trail_choices,
	"choose": set_trail,
})
```

- `add_page(subtitle_key: StringName, columns: int = 3) -> int` returns the new
  page index. A host page gets its own back and Done tiles.
- `add_tile(page: int, entry: Dictionary, position: int = -1)` puts the tile at
  that grid position, or at the end with `-1`.
- `role` is `setting` (opens a picker), `toggle` (flips on one hold), or
  `action` (does one thing).
- A `setting` needs `state`, `choices`, and `choose`. A `toggle` needs `value`
  and `toggle`. An `action` needs `activate` or `opens_page`.

The full key table is in
[`docs/KINECT_INTEGRATION.md`, Add your own settings](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#add-your-own-settings).

## Change the look

Set `utfpr_kinect/ui/theme` to your own theme, or to an empty string to inherit
your project theme. A custom theme needs every type variation the screens
read: `TileSetting`, `TileNav`, `TilePrimary`, `TileChoice`, the label types,
the chips, `Card`, `DwellBar`, and the `GameColors` colors.
`ui/theme/utfpr_kinect_theme.tres` has all of them, so copy it as your
starting point. The full list is in
[`docs/KINECT_INTEGRATION.md`, Change the look](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#change-the-look).
