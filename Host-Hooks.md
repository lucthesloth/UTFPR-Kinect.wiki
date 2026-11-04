[Português](Ganchos-do-Host)

# Host hooks

The module never names your game. Its screens ask `UTFKctHost`
(`core/host.gd`) for words, narration, and sounds. Each request runs a hook,
and your game replaces the hooks it cares about. A game that sets none still
gets working, silent screens with the module's own text.

## The hooks

Replace a hook with `UTFKctHost.set_hook(hook: StringName, callable: Callable)`.
An invalid `Callable` puts the default back.

| Hook | Called as | Default |
| --- | --- | --- |
| `HOOK_TEXT` | `text(key) -> String` | The module tables in `locales/<code>.json`: the current language, then English, then the key itself |
| `HOOK_HAS_TEXT` | `has_text(key) -> bool` | Whether those tables have the key |
| `HOOK_PLAY_INSTRUCTION` | `play_instruction(id)` | Silent |
| `HOOK_STOP_INSTRUCTION` | `stop_instruction()` | Silent |
| `HOOK_SET_NARRATION_ENABLED` | `set_narration_enabled(on)` | Does nothing. No module screen calls it yet |
| `HOOK_PLAY_SFX` | `play_sfx(id)` | Silent |

This script prints narration requests. Attach it to a node in your startup
scene to test a hook without an audio service:

```gdscript
extends Node

func _ready() -> void:
	UTFKctHost.set_hook(UTFKctHost.HOOK_PLAY_INSTRUCTION, _print_instruction)

func _print_instruction(id: StringName) -> void:
	print(UTFKctHost.narration_text(id))
```

`get_hooks()` and `set_hooks(hooks)` save and restore every hook, and
`reset()` clears them all. Tests use these.

## Narration

Narration ids are semantic: `calibrate_left`, `calibrate_right`,
`calibrate_up`, `calibrate_down`, `lobby_intro`, `lobby_raise_p1` to
`lobby_raise_p6`, `lobby_joined_p1` to `lobby_joined_p6`, `lobby_ready`, and
`lobby_full`.

- `UTFKctHost.NARRATION_KEYS` maps every id to the text key the screen shows.
- `UTFKctHost.narration_key(id) -> String` returns that key, or `""`.
- `UTFKctHost.narration_text(id) -> String` returns the words through your
  text hook.

A text-to-speech hook that speaks `narration_text(id)` says exactly what is on
screen. Your hook can also say something else for an id, or play a recording.
The lobby calls `stop_instruction()` before a newer announcement, so a queue
that never interrupts still stays in step.

## Language

The default text hook follows `TranslationServer.get_locale()`, mapped to
`en`, `pt-br`, or `de`. `pt_BR` becomes `pt-br`, `de_AT` becomes `de`, and any
language the module does not ship falls back to `en`.

| Function | Use |
| --- | --- |
| `UTFKctHost.set_locale(code: String)` | Pin the module to `en`, `pt-br`, or `de`. `""` follows `TranslationServer` again |
| `UTFKctHost.notify_locale_changed(code: String)` | Call after your own language switch. Open screens re-read their words |
| `UTFKctHost.get_locale() -> String` | The code the default text hook reads |
| `UTFKctHost.events.locale_changed` | The signal open screens listen to |

## Reuse the module's loader

A game with its own translation tables can reuse the loader and the fallback
rule:

- `UTFKctHost.load_tables(directory: String) -> Dictionary` reads every
  `<code>.json` in a directory into flat dot-key tables, code to table.
- `UTFKctHost.find_text(tables: Dictionary, code: String, key: String) -> Dictionary`
  looks the key up in that code's table, then in English. It returns
  `{"text", "locale"}`, where `locale` is `""` when no table has the key.
- `UTFKctHost.module_tables() -> Dictionary` returns the module's own tables,
  so you can merge them under yours.

```gdscript
var tables := UTFKctHost.load_tables("res://addons/utfpr_kinect/locales")
var found := UTFKctHost.find_text(tables, "pt-br", "calibration.ready")
if found["locale"].is_empty():
	push_warning("missing text: calibration.ready")
```

To override module text, merge your project's translations over
`UTFKctHost.module_tables()`, then provide `HOOK_TEXT` and `HOOK_HAS_TEXT`
callbacks. Without those hooks, the addon uses its bundled translations.

## Screen signals

Hooks cover words and sounds. Navigation goes through signals: no module
screen changes scenes. [Dwell and UI Components](Dwell-and-UI-Components#ready-made-screens)
lists every screen signal.

Full reference:
[`docs/KINECT_INTEGRATION.md`, Give the module words, a voice, and sounds](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#give-the-module-words-a-voice-and-sounds).
