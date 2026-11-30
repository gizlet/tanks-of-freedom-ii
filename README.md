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

The upstream project sets a 1280×800 base viewport. Its default game settings enable shadows, decoration shadows and 2× MSAA. For this test, the official ARM64 build of Godot 4.7.2 ran in Compatibility mode with OpenGL ES 3.1 on Mali-G31 (Panfrost, Mesa 25.0.7). Cage presented the game over Wayland on the R36S display at 640×480.

1. Start at 640×480 and check that the menu text and controller focus are usable.
2. Play the opening campaign mission for one minute. Pan and zoom the camera, move several units and wait through an AI turn. Record steady frame rate, pauses and peak memory.
3. Repeat on a larger map with more units. Aim for 30 FPS during ordinary play and check first-use stutters separately.
4. Compare the same map and camera movements with MSAA and both shadow settings disabled. Upstream already uses these settings on Steam Deck.

The pinned revision imported and reached the main menu on an Apple M2 Max with Godot 4.7.2 in Compatibility mode at a requested window size of 640×480. The startup log noted an HDR texture conversion and unavailable lighting and depth-of-field effects. Forced exit reported unreleased resources.

### R36S measurements

The benchmark panned and zoomed the camera for 12 seconds and sampled the 8 seconds after ending the turn. It ran with audio disabled. Low settings disabled MSAA, shadows, decoration shadows, and tilt shift.

| Map | Settings | Scene load | Pan and zoom | After ending the turn |
| --- | --- | ---: | ---: | ---: |
| Prologue mission 1 | Low | 15.5 s | 1.52 FPS | 1.29 FPS |
| Prologue mission 1 | Default | 15.3 s | 0.80 FPS | 0.79 FPS |
| Amber Noon mission 6 | Low | 21.7 s | Timed out | Unmeasured |

Every sampled frame during camera movement in the prologue exceeded 50 ms. The longest frame took 1.53 s on low settings and 2.45 s on default settings. Amber Noon reported a mission script error while loading. The kernel logged repeated Panfrost GPU scheduler timeouts during the run, and the benchmark stopped before sampling frame times. This configuration falls well short of the 30 FPS target for a playable R36S example.
