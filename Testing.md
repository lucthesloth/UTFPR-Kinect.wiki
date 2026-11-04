[Português](Testes)

# Testing

The module has two kinds of tests: GDScript suites that run headless in Godot,
and .NET programs that check the bridge wire format. No test needs a sensor.

## GDScript suites

The suites in `tests/` are `SceneTree` scripts. Each one exits 0 on success.
The addon cannot hold its own `project.godot`, because Godot skips a folder
that has one. The runner builds a throwaway host project instead:

1. It copies the addon into a temp folder, without `.git`, `bin`, and `obj`.
2. It writes a minimal `project.godot` with the plugin and both autoloads.
3. It imports twice. The first import of a fresh project has crashed inside
   Godot while importing a font, so only the second must succeed.
4. It runs `tests/host_setup.gd`, then every `tests/test_*.gd`.

`APPDATA` points into the host, so `user://` files never touch your real
settings. The runner deletes the host when every suite passes.

### Run them

On Windows:

```powershell
$env:GODOT = "C:\Godot\Godot_v4.7.2-stable_win64_console.exe"
tests\run_tests.ps1
tests\run_tests.ps1 -Suite test_four_corners.gd -Keep
```

`-Godot <path>` works in place of the `GODOT` variable. On Linux or macOS:

```bash
GODOT=/path/to/godot tests/run_tests.sh
GODOT=/path/to/godot tests/run_tests.sh --keep test_multiplayer.gd
```

A suite fails on a nonzero exit code or on any `SCRIPT ERROR` line in its log.
`-Keep` and `--keep` leave the host and its logs in place. The runner exits 2
when it cannot find Godot.

### The suites

| Suite | Covers |
| --- | --- |
| `test_bridge_supervisor.gd` | Supervisor decisions, with a fake process backend and a hand-driven clock |
| `test_four_corners.gd` | The four corners example: phase order, the wrong hand, holds, restart |
| `test_hand_motion_filter.gd` | The One Euro hand filter on noisy input |
| `test_hand_states.gd` | Hand shapes: `hs`/`hc` parsing, the `hello` capability, the debounce, seat pointers, the mouse button, and Kinect v1 |
| `test_module_screens.gd` | The plugin, the settings, and the screens with no host game behind them |
| `test_mouse_control.gd` | The mouse join and the hand-off between the Kinect and the mouse |
| `test_multiplayer.gd` | Roster joins, crossing, occlusion, grace, player cap |
| `test_multiplayer_receiver.gd` | The `mbody` receive path and its wiring into the roster |
| `test_player_cursors.gd` | Pointer ids, the lead feed, the join gate, follow mode, shared menu tiles, and the lobby session |
| `test_shadow_receiver.gd` | KSV1 decoding of `tests/fixtures/shadow_frame.bin` |

Two scripts stay out of the runner:

- `test_bridge_integration.gd` checks real SimBridge packets. Start SimBridge
  first, then run
  `godot --headless --path . --script res://addons/utfpr_kinect/tests/test_bridge_integration.gd`.
- `smoke_bridge_supervisor.gd` launches SimBridge through the supervisor,
  kills it with `taskkill`, and checks the restart. It runs on Windows only:
  `godot --headless --path . --script res://addons/utfpr_kinect/tests/smoke_bridge_supervisor.gd -- --bridge --bridge-variant=sim`.

From a game that has the plugin enabled, run any suite directly:

```bash
godot --headless --path . --script res://addons/utfpr_kinect/tests/test_four_corners.gd
```

A `-s` script compiles before the autoloads exist. In your own suites, reach
the manager with `root.get_node(^"UTFKctInputManager")`, and do not
`preload` a script that names an autoload.

## Bridge wire tests

These need the .NET SDK. They run SimBridge or the packet builders, never a
sensor.

```
dotnet run --project addons/utfpr_kinect/bridge/Tests/MultiBodyWire -c Release
dotnet run --project addons/utfpr_kinect/bridge/Tests/MultiBodyWire -c Release -- --capture <path to SimBridge.exe> --players 4 --seconds 12
dotnet run --project addons/utfpr_kinect/bridge/Tests/ShadowWire -c Release
```

- `MultiBodyWire` checks the `mbody` builder, and with `--capture` the
  SimBridge `--players` script on the real UDP stream. It binds a free port,
  never 27015, so it can run beside the game.
- `ShadowWire` checks label composition, the KSV1 header, the gzip round
  trip, and that body packets keep flowing while the visual worker has a
  backlog. After a wire format change, regenerate the fixture with
  `-- --fixture addons/utfpr_kinect/tests/fixtures/shadow_frame.bin` and
  commit it.

The repository has no CI. Run the suites yourself before you push.
