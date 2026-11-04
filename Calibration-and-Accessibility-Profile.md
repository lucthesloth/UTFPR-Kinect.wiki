[Português](Calibracao-e-Perfil-de-Acessibilidade)

# Calibration and accessibility profile

Every player has a different reach. Calibration measures it, and the
accessibility profile stores it with the player's comfort settings. A player
with 10 cm of reach and a player with 80 cm both cover the whole screen.

## The profile

`UTFKctAccessibilityProfile` (`core/accessibility_profile.gd`) is a `Resource`.
The reach limits are meters from the shoulder center.

| Field | Default | Meaning |
| --- | --- | --- |
| `left_limit` | -0.35 | Left edge of the reach |
| `right_limit` | 0.35 | Right edge |
| `down_limit` | -0.30 | Bottom edge |
| `up_limit` | 0.25 | Top edge |
| `dwell_duration` | 1.4 | Seconds a hand holds still to press a target |
| `input_smoothing` | 0.25 | Filter strength. The device default replaces it until the player picks one |
| `smoothing_chosen` | false | True once the player picked a smoothing level |
| `swipe_threshold` | 0.32 | How far a swipe travels |
| `swipe_max_duration` | 1.2 | Longest swipe, in seconds |
| `dead_zone` | 0.02 | Dead zone for `UTFKctMovementDetector`, which no module screen uses yet |
| `movement_sensitivity` | 1.0 | Gain for `UTFKctMovementDetector` |
| `seated_mode` | true | The player sits |
| `reduced_motion` | false | Fewer moving effects, for example on dwell tiles |

`normalize_joint(state, id) -> Vector2` turns one joint into a 0..1 position
with this profile's limits.

## Load and save

`UTFKctAccessibilityManager` (`core/accessibility_manager.gd`) is an autoload
that holds the active profile.

| Method or signal | Meaning |
| --- | --- |
| `load_profile() -> UTFKctAccessibilityProfile` | Reads `utfpr_kinect/storage/profile_path` and makes it active |
| `save_profile(profile: UTFKctAccessibilityProfile = null)` | Writes the active profile, or the one you pass |
| `has_saved_profile() -> bool` | Tells a first run from a later one |
| `last_load_used_defaults() -> bool` | True when the last load found no file |
| `get_profile()`, `set_profile(profile)` | The active profile |
| `get_dwell_duration()`, `get_swipe_threshold()`, `get_smoothing()`, `get_dead_zone()`, `is_seated_mode()`, `is_reduced_motion()` | Single values from the active profile |
| `signal profile_changed(profile)` | The active profile changed |
| `signal calibration_completed(profile)` | A calibration finished |

A save keeps keys the module does not read, so your game can store its own
settings in the same file. Saves drop the retired keys `preferred_hand`,
`auto_hand`, and `timers_enabled`.

While no file exists at `storage/profile_path`, the module reads
`user://profile.cfg`, where builds before the module split saved the profile.
The next save writes the new path and leaves the old file alone.

A scene you run on its own skips your boot scene, so load the profile yourself:

```gdscript
UTFKctAccessibilityManager.load_profile()
```

## The calibration screen

`ui/calibration.tscn` (`UTFKctCalibrationUI`) runs four steps:

1. Reach left with the left hand.
2. Reach right with the right hand.
3. Raise both hands as high as is comfortable.
4. Lower both hands as far as is comfortable.

Only `TRACKED` samples count, so a flickering hand cannot record a wrong edge.
Up and down take whichever hand went further. If the named hand has not been
seen for 3 s, the other hand stands in and the prompt drops the hand name. A
player with one arm can still finish.

Space or Enter (`calibration_skip`) skips calibration and saves the defaults.
When the screen is done it saves the profile and emits
`finished(skipped: bool)`. It never changes scenes. Your game connects the
signal and decides where to go:

```gdscript
const CALIBRATION := preload("res://addons/utfpr_kinect/ui/calibration.tscn")

func open_calibration() -> void:
	var screen := CALIBRATION.instantiate()
	screen.finished.connect(func(_skipped: bool) -> void:
		screen.queue_free())
	add_child(screen)
```

F2 in the [debug overlay](Debug-Overlay) emits `recalibrate_requested`.
Connect it to your calibration screen.

Both hands share one calibrated range, measured from the shoulder center. To
reach the far right edge, the left hand has to cross the body. Keep targets
away from the extreme edges if a player with limited reach must touch them with
either hand. The four corners example keeps its targets 0.1 in from each edge.

## What the player can change

The settings panel (`ui/accessibility_ui.tscn`) writes to the same profile.
Its first page, Movement and selection, has these tiles:

| Tile | Choices |
| --- | --- |
| Selection time | Quick 0.8 s, Standard 1.4 s, Slow 2.0 s, Slowest 2.6 s |
| Movement distance | Small movement, Standard, Big movement |
| Position | Sitting, Standing |
| Steady my hand | Off, Light, Medium, Heavy |
| Calibrate movement | Emits `calibration_requested`. Hidden when `allow_calibration` is false |
| Pointers in a group | One per player, Both hands. Shown only with multiplayer on |

The second page, More settings, has Calmer screen and Restore defaults. See
[Dwell and UI Components](Dwell-and-UI-Components) to add your own tiles.

Full reference:
[`docs/KINECT_INTEGRATION.md`, Calibration](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#calibration).
