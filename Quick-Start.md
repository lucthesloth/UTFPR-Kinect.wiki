[Português](Inicio-Rapido)

# Quick start

In this tutorial we build a scene with two hand cursors, a Start button the
player presses by holding a hand still, and a message when nobody is in front
of the sensor. It runs with a Kinect or with the mouse.

Before you start, [install the addon and enable the plugin](Installation).

## 1. Create the scene

1. Create a new scene with a `Control` root named `Main`. Set its layout to
   **Full Rect**.
2. Attach a new script, `main.gd`.
3. Instance `res://addons/utfpr_kinect/ui/cursor.tscn` as a child. This is
   `UTFKctHandCursor`: it draws one cursor per hand with a dwell ring, and one
   per seated player in multiplayer.

## 2. Add a dwell button

1. Add a child node of type `UTFKctDwellTile`. It is a `PanelContainer`, and
   it is never smaller than 280x280 px.
2. Name it `StartTile` and set **Target Id** to `start` in the Inspector.
3. Add a `Label` inside it with the text `Start`.
4. Add a `Label` named `LostLabel` to `Main` with the text
   `Step in front of the sensor`.

For the module's look, set the theme of `Main` to
`res://addons/utfpr_kinect/ui/theme/utfpr_kinect_theme.tres`.

## 3. Write the script

```gdscript
extends Control

@onready var _start: UTFKctDwellTile = $StartTile
@onready var _lost: Label = $LostLabel


func _ready() -> void:
	UTFKctDebugOverlay.install(get_tree())
	UTFKctAccessibilityManager.load_profile()
	UTFKctInputManager.player_detected.connect(_on_tracking_changed)
	UTFKctInputManager.player_lost.connect(_on_tracking_changed)
	_start.activated.connect(_on_start)
	_on_tracking_changed()


func _on_tracking_changed() -> void:
	_lost.visible = not UTFKctInputManager.is_player_tracked()


func _on_start() -> void:
	print("Start pressed")
```

- `UTFKctDebugOverlay.install()` gives you F1. A game normally does this once
  in its boot scene, and a repeat call is safe.
- `load_profile()` reads the player's calibrated reach. Without it, the
  default profile applies.
- The tracking signals only report changes, so the last line reads the
  current state once.

## 4. Run it

Press F6. Without a sensor, the mouse moves the right hand cursor. Hold it over
Start. The ring fills in 1.4 s, and the Output panel prints `Start pressed`.

To try the Kinect code path without a sensor, run the scene with SimBridge:

```
godot --path . res://main.tscn -- --bridge-variant=sim
```

With a sensor attached, the addon starts the right bridge on its own.

## 5. Read the hands yourself

Gameplay usually needs the raw cursor positions. Read them in `_process()`.
`UTFKctInputManager` runs with `process_priority = -100`, so its values are
already current for this frame.

```gdscript
func _process(_delta: float) -> void:
	for hand in UTFKctInputManager.get_hand_ids():
		if UTFKctInputManager.is_hand_tracked(hand):
			var point := UTFKctHandCursor.to_screen(UTFKctInputManager.get_hand_cursor(hand), size)
			_hit_test(hand, point)
```

`get_hand_cursor()` is 0..1 with y up. `to_screen()` flips y and leaves x alone,
so the screen mirrors the player. Do not flip x.

Score only on `TRACKED` data. `is_hand_tracked()` is false for a hand the
sensor is guessing at, for example one behind the body.

## Where to go next

- `examples/four_corners/` is a complete small game: touch four corners with
  the left hand, then with the right. The
  [walkthrough](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#walkthrough-the-four-corners-example)
  builds it line by line.
- [Input API](Input-API) lists every call.
- [Host Hooks](Host-Hooks) shows how to give the module screens your words,
  voice, and sounds.
