[Português](Instalacao)

# Installation

The addon must sit at `res://addons/utfpr_kinect/`. Its scenes, autoloads, and
defaults use that path, so a copy anywhere else fails to load.

## Get the files

Pick one of the two methods.

### Copy the folder

1. Download the repository from https://github.com/lucthesloth/utfpr_kinect.
2. Put its contents in `addons/utfpr_kinect/` inside your Godot project.

### Add a git submodule

From your project root:

```bash
git submodule add https://github.com/lucthesloth/utfpr_kinect.git addons/utfpr_kinect
git submodule update --init
```

A clone of your game then needs `git clone --recurse-submodules`, or
`git submodule update --init` after a plain clone. Without it,
`addons/utfpr_kinect/` is an empty folder and the project fails to load the
autoloads.

## Enable the plugin

Open **Project > Project Settings > Plugins** and enable **UTFPR Kinect**.
Enabling it changes three things and saves `project.godot`:

- It adds the autoloads `UTFKctAccessibilityManager` and `UTFKctInputManager`,
  in that order. The input manager reads the profile in its own `_ready()`, so
  the accessibility manager loads first. If your project lists the input
  manager first, enabling the plugin moves it after the other.
- It adds five input actions. An action your project already has keeps your
  bindings.
- It registers the `utfpr_kinect/` project settings with their defaults.

| Action | Keys |
| --- | --- |
| `debug_swipe_left` | A, Left |
| `debug_swipe_right` | D, Right |
| `debug_toggle_overlay` | F1 |
| `debug_recalibrate` | F2 |
| `calibration_skip` | Space, Enter |

Disabling the plugin removes the two autoloads when they still point at the
addon. It leaves the input actions and the settings in place.

## Project settings

Every setting lives under `utfpr_kinect/` in Project Settings. A project that
never enabled the plugin still gets these defaults.

| Setting | Default | What it controls |
| --- | --- | --- |
| `storage/profile_path` | `user://utfpr_kinect/profile.cfg` | Where the comfort profile is saved |
| `storage/bridge_config_path` | `user://utfpr_kinect/bridge.cfg` | Where the bridge and multiplayer settings are saved |
| `bridge/editor_root` | `addons/utfpr_kinect/bridge` | The bridge folder when you run from the editor |
| `bridge/export_subfolder` | `bridge` | The bridge folder next to an exported executable |
| `bridge/udp_port` | `27015` | The loopback port the game listens on |
| `bridge/visual_port` | `0` | The shadow image port. Zero means the body port plus one, normally 27016 |
| `bridge/autostart` | `true` | Whether a bridge launches at startup |
| `bridge/default_variant` | `auto` | `auto`, `v2`, `v1`, or `sim` |
| `multiplayer/max_players` | `6` | Seats in the roster, 1 to 6 |
| `multiplayer/join_mode` | `raise_hand` | `raise_hand`, `stand_still`, or `either` |
| `multiplayer/cursor_mode` | `follow` | `follow` or `both_hands` |
| `ui/theme` | `res://addons/utfpr_kinect/ui/theme/utfpr_kinect_theme.tres` | The theme the module screens apply. Empty means none |

The bridge config file overrides `bridge/autostart`, `bridge/default_variant`,
`multiplayer/join_mode`, and `multiplayer/cursor_mode` once it holds a value.

## Export a game

Godot does not export `bridge/`, because the folder has a `.gdignore`. After
you export:

1. Copy each `addons/utfpr_kinect/bridge/prebuilt/<Name>/` folder to
   `bridge/<Name>/` next to the game executable.
2. Add `addons/utfpr_kinect/tests/*` to the export preset's exclude filter, so
   the test suites stay out of the build.

[Bridges](Bridges) has the full search order.

## Next

Build your first scene in [Quick Start](Quick-Start).
