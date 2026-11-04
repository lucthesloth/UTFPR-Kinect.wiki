[Português](Solucao-de-Problemas)

# Troubleshooting

Start with the [debug overlay](Debug-Overlay): press F1 and read the bridge
state and the last lines the bridge printed. Most problems show up there.

## The project fails to load the autoloads

`addons/utfpr_kinect/` is empty. A plain clone does not fetch submodules. Run
`git submodule update --init`, or clone with `--recurse-submodules`. If you
copied the folder, check that the path is exactly `addons/utfpr_kinect/`.

## The game stays on the mouse with a sensor attached

Open the overlay with F1.

- State `crashed`: read the last error and the log lines. "no v2 bridge
  executable" means the game found no bridge. Check that `bridge/prebuilt/`
  is there, or build the bridge in Release.
- State `disabled`: look for `--no-bridge`, `autostart` set to false in the
  bridge config file, a headless run, or another program holding the UDP port
  (`utfpr_kinect/bridge/udp_port`, 27015 by default).
- A log line `Microsoft.Kinect 1.8 is not installed` (or 2.0): install the
  Kinect for Windows Runtime for your sensor. The addon does not ship
  `Microsoft.Kinect.dll`.

## The bridge runs but no player is tracked

- Check the distance. Kinect v1 needs about 0.8 m, or 0.4 m in near mode, and
  Kinect v2 about 0.5 m.
- Check that only one Kinect SDK or runtime is installed. With both, the
  sensor can bind to the wrong driver. Device Manager then shows the sensor as
  healthy while the SDK reports nothing connected.
- For Kinect v2, confirm the USB 3.0 port and the KinectMonitor service.

## SimBridge runs but nothing moves

A bridge started with `--dev sim` matches no adapter. Use the default
`kinect_v2`, or `--dev kinect_v1`. A bridge you started yourself shows as
`external` in the overlay. The prebuilt SimBridge also needs a .NET 7 runtime
or newer.

## A hand flickers in and out of `is_hand_tracked()`

The sensor is inferring the hand, usually because it is behind the body or out
of view. Keep targets inside the player's calibrated reach, and treat a
missing hand as "not here right now", not as an error.

## The cursor covers only part of the screen, or overshoots

The profile does not match this player. Press F2 to recalibrate. If you run a
scene on its own, check that it calls
`UTFKctAccessibilityManager.load_profile()`.

## Left and right look swapped

Do not flip x. `UTFKctHandCursor.to_screen()` draws a mirror image, which is
what a player facing the screen expects.

## The shadow image is always empty

`get_shadow_frame()` returns `{}` with the mouse and with SimBridge. With a
sensor, check the visual port, bind errors, and frame counts in the overlay.
A bridge built before the composed image sends only the older silhouette mask.

## F1 does nothing

The scene was started on its own and did not call
`UTFKctDebugOverlay.install(get_tree())`. If your project already had a
`debug_toggle_overlay` action, the plugin kept your binding.

## Nothing happens when calibration finishes or the lobby closes

Module screens never change scenes. Connect `finished` on
`UTFKctCalibrationUI` or `closed` on `UTFKctPlayLobby`. The screen logs one
warning that names the signal to connect.

## Mouse clicks reach my scene while the Kinect has control

`_input` runs in reverse tree order, so your scene sees the event before
`UTFKctInputManager` swallows it. Check `UTFKctInputManager.is_mouse_ignored()`
in your `_input`.

## Multiplayer stays at one body

A bridge built before multiplayer exits with code 2 on `--multi`. The
supervisor retries it once without the flag and keeps it single-body for the
session, and the overlay says so. Rebuild the bridge, or use the current
prebuilt one.

## An exported game finds no bridge

Godot does not export `bridge/`. Copy each `bridge/prebuilt/<Name>/` folder to
`bridge/<Name>/` next to the game executable. See [Bridges](Bridges#where-the-game-looks).

Full reference:
[`docs/KINECT_INTEGRATION.md`, Troubleshooting](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md#troubleshooting).
