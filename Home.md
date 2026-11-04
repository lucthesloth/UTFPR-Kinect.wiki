[Português](Inicio)

# UTFPR Kinect

UTFPR Kinect is a Godot 4.7 addon that turns a Kinect v1 or v2 into accessible
body input. A bridge process reads the sensor, and the addon turns each hand
into a 0..1 cursor scaled to the player's calibrated reach. With no sensor, the
mouse and keyboard take over, so every scene also runs on a laptop.

The bundled `examples/four_corners/` scene demonstrates hand input,
calibration, and tracking loss without another game project.

## Start here

1. [Installation](Installation): copy the folder or add a submodule, then
   enable the plugin.
2. [Quick Start](Quick-Start): build a scene that follows both hands and
   presses a button with a dwell.
3. [Input API](Input-API): every call and signal on `UTFKctInputManager`.

## Guides

- [Calibration and Accessibility Profile](Calibration-and-Accessibility-Profile)
- [Dwell and UI Components](Dwell-and-UI-Components)
- [Host Hooks](Host-Hooks): text, narration, sounds, and screen signals
- [Multiplayer](Multiplayer)
- [Mouse Fallback](Mouse-Fallback)
- [Debug Overlay](Debug-Overlay)

## Internals

- [Bridges](Bridges): the three bridge processes, prebuilt and rebuilt
- [Protocol](Protocol): the UDP packets between a bridge and the game
- [Testing](Testing)
- [Troubleshooting](Troubleshooting)

## Full reference

These pages are a guide. The complete English reference lives in the
repository:

- [`docs/KINECT_INTEGRATION.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/KINECT_INTEGRATION.md)
- [`docs/MULTIPLAYER.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/MULTIPLAYER.md)
- [`docs/PROTOCOL.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/docs/PROTOCOL.md)
- [`bridge/README.md`](https://github.com/lucthesloth/utfpr_kinect/blob/main/bridge/README.md)
