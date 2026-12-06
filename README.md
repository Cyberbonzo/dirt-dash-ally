# Dirt Dash on ROG Ally

A Linux source patch and per-game profile for the Namco arcade racer. Tested on a ROG Ally Z1 Extreme running Bazzite. Build it with your own Dirt Dash game data and the [namco22-decompile 0.11.0 source](https://github.com/spacestate1/namco22-decompile/tree/8f3ccbec682cbad53f0f693e0705528a9e8c3667).

## Driving and display

- The profile uses fullscreen 1920×1080 internal rendering and widescreen geometry. On the Ally, an identical City replay averaged 16.69 ms per game frame (59.9 FPS) at both 854×480 and 1920×1080. Mountain also averaged 59.9 FPS at 1080p. Both resolutions had occasional longer frames.
- Steer with the left stick, accelerate with RT and brake with LT. The steering patch damps sudden rotation at speed, gives deliberate turn-in a small boost, and tapers that boost as the car slides.
- Six CPU opponents travel at 95% of their original speed. Each timed checkpoint gives its original award plus ten seconds.
- The arcade keeps its own difficulty in each cabinet save. To match the tested settings, enter test mode with F2, choose **Game Options → Game Difficulty → A**, then leave test mode. B is the cabinet default.

## Build on Linux

Use a Linux build environment with Git, GCC, CMake, Ninja, Python 3, pkg-config, SDL2, zlib and OpenGL development files. On Bazzite you can use a development container with the game project directory mounted. Run these commands in Bash. Replace the ROM path with the location of your own set.

```bash
git clone https://github.com/Cyberbonzo/dirt-dash-ally.git
cd dirt-dash-ally
patch_dir="$PWD"
git clone --filter=blob:none --no-checkout https://github.com/spacestate1/namco22-decompile.git upstream
git -C upstream sparse-checkout set dirtdash engine include third_party tools/gen tools/namco22
git -C upstream checkout --detach 8f3ccbec682cbad53f0f693e0705528a9e8c3667
git -C upstream apply --check "$patch_dir/dirt-dash-ally.patch"
git -C upstream apply "$patch_dir/dirt-dash-ally.patch"
cd upstream/dirtdash
python3 tools/setup_roms.py "/path/to/dirtdash.zip"
cmake -S . -B build -G Ninja -DCMAKE_C_COMPILER=gcc -DCMAKE_BUILD_TYPE=Release
cmake --build build --target dd -j4
cp -n "$patch_dir/dd_controls.cfg" ./dd_controls.cfg
./build/dd --fullscreen
```

Use the World DT2 Ver.A program (`dirtdasha`). A merged `dirtdash.zip` includes its program chips. For split archives, pass both paths to `tools/setup_roms.py`. For an existing installation with custom buttons, merge the desired keys from the supplied profile into your existing `dd_controls.cfg`.

## Steam and saves

Add `upstream/dirtdash/build/dd` as a non-Steam game. Set **Start In** to the absolute path of `upstream/dirtdash` and **Launch Options** to `--fullscreen`. The working directory contains the extracted assets, the settings and the saves. To keep progress across builds, use the same working directory or copy the following files with the game closed.

| File | What the game saves and loads |
| --- | --- |
| `dd_eeprom.nv` | The original cabinet rankings, initials and operator settings. |
| `dd_stage_times.csv` | Each completed City, Hill, Jungle, Mountain and Snow time, including finishes outside the top five. Open the **Dirt Dash** menu with Esc or R3 to see your last and best logged times per stage. |

The history starts when the patch is installed. Existing cabinet rankings carry over through the EEPROM. Build products, ROMs and personal save files stay local.
