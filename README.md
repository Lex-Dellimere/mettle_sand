# mettle_sand

I wrote a falling sand world that runs on every core of the CPU. It's [Mettle](https://github.com/The-Mettle-Project/Mettle) with [Window](https://github.com/Lex-Dellimere/Window), my window library, and it doesn't touch the GPU.

Pick a material and pour it with the mouse. Sand piles up, water and oil level out with the oil on top, fire burns wood, oil and plants, water puts fire out and turns to steam, lava turns water to stone and plants grow into water. Grains and drops speed up as they fall.

The world is split into 64x64 chunks and each step runs in four passes. Each pass takes one corner of every 2x2 block of chunks, so the chunks running at the same time are a whole chunk apart and no two threads ever touch the same cell. A chunk where nothing changed sleeps until something next to it moves. Every chunk seeds its random numbers from the step and its own index, so one thread and sixteen end up with the same world.

Each material has a height and the light comes from the upper left, so piles catch the light on top and every grain is a little bump. Things cast shadows on the back wall, water gets darker the deeper it is, and fire and lava light up the dark around them.

## Build and run

You'll need the Mettle compiler and mbuild. mbuild fetches Window from the registry.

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
- `--demo` starts from the demo scene instead of an empty world.
- `--headless FILE` runs without a window and saves the last frame as a PPM. On an empty world a scripted mouse pours things. `--steps N` sets how many steps, and `--record DIR` with `--every N` saves a frame every N steps.
- `--bench N` times N steps on one core and on all of them and checks both give the same world. Add `--rain` to fill the world with falling sand instead of the demo scene.
- `--seconds N` closes the window after N seconds.

```bash
mbuild run check
```

The check makes sure no grain is left hanging in the air, no sand or water appears or disappears, one core and all cores agree, and sand, water and oil settle in that order.

## Controls

The left button pours and the right button erases. 1 to 9 and 0 pick a material, or you can click one in the bar at the bottom. The wheel or [ and ] change the brush size. Space pauses, C clears, D loads the demo scene and Escape quits. The title bar shows the frame rate, how long a step, drawing and showing the frame take, and how many chunks are awake.

## License

Apache-2.0
