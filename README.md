# Tanks of Freedom II for Gizlet

A Gizlet example that references the upstream Godot 4 game **Tanks of Freedom II**, an isometric turn-based strategy game by **P1X**. Gizlet maintains the example and device test notes. The game comes from the upstream repository.

[Game page and downloads](https://czlowiekimadlo.itch.io/tanks-of-freedom-ii) · [Upstream source](https://github.com/P1X-in/tanks-of-freedom-ii/tree/5d3329c2faa01e7767fbf45d73880258948eeea2) · [Upstream licenses and credits](https://github.com/P1X-in/tanks-of-freedom-ii/blob/5d3329c2faa01e7767fbf45d73880258948eeea2/LICENSE.md)

## Run the upstream game

Install Godot 4.7.2. Use the pinned source revision to reproduce the checks below.

```sh
git clone https://github.com/P1X-in/tanks-of-freedom-ii.git
cd tanks-of-freedom-ii
git checkout --detach 5d3329c2faa01e7767fbf45d73880258948eeea2
godot --headless --path . --import --rendering-method gl_compatibility
godot --path . --rendering-method gl_compatibility --resolution 640x480 \
  --print-fps
```

The game is copyright © 2025 P1X. Upstream licenses the code and most graphics under MIT. See its license file for font and audio licenses and restrictions on promotional assets.

## R36S performance check

The upstream project sets a 1280×800 base viewport. Its default game settings enable shadows, decoration shadows and 2× MSAA. Compatibility rendering is the starting point for the Mali-G31 on Gizlet OS. The stock Godot Linux build needs a display server. On the R36S, use an ARM64 Godot build with a Wayland compositor on DRM/KMS and confirm that the renderer reports Panfrost.

1. Start at 640×480 and check that the menu text and controller focus are usable.
2. Play the opening campaign mission for one minute. Pan and zoom the camera, move several units and wait through an AI turn. Record steady frame rate, pauses and peak memory.
3. Repeat on a larger map with more units. Aim for 30 FPS during ordinary play and check first-use stutters separately.
4. Compare the same map and camera movements with MSAA and both shadow settings disabled. Upstream already uses these settings on Steam Deck.

The pinned revision imported and reached the main menu on an Apple M2 Max with Godot 4.7.2 in Compatibility mode at a requested window size of 640×480. The startup log noted an HDR texture conversion and unavailable lighting and depth-of-field effects. Forced exit reported unreleased resources.

R36S results are pending a run on the physical device.
