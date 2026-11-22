# mettle_sand

A falling sand world on every CPU core, written in [Mettle](https://github.com/The-Mettle-Project/Mettle) and drawn with [Window](https://github.com/Lex-Dellimere/Window), with no GPU.

Pick a material and pour it with the mouse. Sand piles up, water and oil find their level with the oil on top, fire burns wood, oil and plants, water puts fire out and turns to steam, lava turns water to stone, and plants grow into water. Falling grains and drops speed up as they fall.

The world is cut into 64x64 chunks and each step runs in four passes. A pass updates every fourth chunk on all cores at once, and chunks in the same pass are a whole chunk apart, so two threads never touch the same cell. A chunk where nothing changed sleeps until something next to it changes. Each chunk draws its random numbers from the step number and its own index, so one thread and sixteen give the same world.

Every material has a height, and the picture is lit from the upper left. Piles catch the light on top and fall into shade underneath, every grain is a small bump, everything throws a shadow on the back wall, water darkens with depth, and fire and lava light up the dark around them.

On a Ryzen 7 8845HS with 16 threads, a 1920x1080 world full of falling sand takes 13.0 ms a step on one core and 3.1 ms on all of them.

## Build and run

You need the Mettle compiler and mbuild. mbuild fetches Window from the registry.

```bash
mbuild run sand
```

```bash
mbuild run sand -- --demo
```

```bash
mbuild run sand -- --size 1920x1080 --scale 1
```

- `--size WxH` sets the world size in cells, 640x360 by default.
- `--scale N` draws each cell as an N by N block, 2 by default.
- `--demo` starts with the demo scene instead of an empty world.
- `--headless FILE` runs with no window and saves the last frame as a PPM. With an empty world a scripted cursor pours materials. `--steps N` sets how many steps, and `--record DIR` with `--every N` saves a frame every N steps.
- `--bench N` times N steps on one core and on all cores and checks that both give the same world. Add `--rain` to fill the world with falling sand instead of using the demo scene.
- `--seconds N` closes the window after N seconds.

```bash
mbuild run check
```

runs the checks: no grain is left in the air, no sand or water is lost or made, one core and all cores agree, and sand, water and oil settle in that order.

## Controls

The left button pours, the right button erases. 1 to 9 and 0 pick a material, or click it in the bar at the bottom. The wheel or [ and ] size the brush. Space pauses, C clears, D loads the demo scene, Escape quits. The title shows the frame rate, the time for a step, for drawing and for showing the frame, and how many chunks are awake.

## License

Apache-2.0
