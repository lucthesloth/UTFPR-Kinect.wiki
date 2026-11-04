[Português](Painel-de-Depuracao)

# Debug overlay

`UTFKctDebugOverlay` (`ui/debug_overlay.gd`) shows the whole input chain on
one screen. When input feels wrong, open it first.

## Install it

Your boot scene installs the overlay once. A scene you run on its own with F6
must install it too. The call is safe to repeat:

```gdscript
UTFKctDebugOverlay.install(get_tree())
```

The overlay lives under the window root, so it survives every scene change.
`install()` returns the overlay as a `CanvasLayer`.

## What it shows

Press F1 (`debug_toggle_overlay`) to open and close it.

- Left panel: which adapter won, what the source says about itself, the raw
  meters, the calibrated cursor, the calibration span, and dwell progress.
  With multiplayer on, every slot with its label, color, status, and body id,
  plus a join bar for each waiting body.
- Right panel: the bridge state (running, starting, probing, stopping,
  stalled, crashed, external, stopped, or disabled), the PID, uptime, restart
  count, last error, packets per second, and the last ten lines the bridge
  printed. It also shows the shadow socket: visual port, bind error, chunk
  count, completed and rejected frames, and frame age.

## Keys

F2 (`debug_recalibrate`) works at any time. It emits `recalibrate_requested`,
and your game connects that signal to its calibration screen.

These keys work while the overlay is open. The right panel has a button for
each one.

| Key | Action |
| --- | --- |
| F3 | Start the bridge |
| F4 | Stop the bridge. It stays stopped until you start it |
| F5 | Restart the bridge |
| F6 | Toggle auto-restart after a crash or stall |
| F7 | Cycle the variant: auto, v2, v1, sim. Restarts a running bridge |
| F8 | Cycle the legacy mask size: 64x53, 48x40, 32x27. The shadow image stays 1280x720 |
| F9 | Toggle the bridge's `--verbose` stats lines |
| F10 | Toggle launching at startup |
| F11 | Toggle multiplayer. Saved |
| Shift+F11 | Cycle the join mode: raise_hand, stand_still, either. Saved |

Each key fires only with exactly its modifiers, so Shift+F11 never also toggles
multiplayer. F12 stays free because Windows reserves it for debuggers. Each
key saves only its own setting to the bridge config file, so a command-line
override is never saved by accident.

## Add your own rows

Register a section. The callable returns a `Dictionary` of label to value and
runs on every refresh:

```gdscript
UTFKctDebugOverlay.add_section("SESSION", func() -> Dictionary:
	return {"best score": str(best_score)})
```

`remove_section(title)` takes it away, and `get_section_titles()` lists the
sections.

## More output

Pass `-- --bridge-verbose` or press F9. The bridge then prints one stats line
per second, and the overlay shows it. The supervisor prints its state changes
to stdout, for example
`Bridge supervisor: disabled, headless run; pass --bridge to launch`. Run the
console build of Godot to see them.

Full reference:
[`docs/KINECT_INTEGRATION.md`, Debugging](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#debugging).
