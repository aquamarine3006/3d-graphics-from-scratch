# 3d-graphics-from-scratch

## What it is

3d-graphics-from-scratch is a C wireframe renderer using SDL3. It reads 3D vertex coordinates and edge index pairs from header files, applies Y-axis rotation and perspective projection, and renders 2D points and lines.

## Status

Builds successfully on Linux x86_64 using GCC and SDL3.

## Requirements

- GCC toolchain
- SDL3 library (`libSDL3`)
- GNU Make
- C math library (`libm`)

## Build

```
make
```

## Run

```
./out
```

## Layout

- `main.c`: Entry point and main event loop.
- `win.h`, `win.c`: SDL window and renderer setup (`win_t`).
- `project.h`, `project.c`: Coordinate projection, normalization, and Y-axis rotation.
- `render.h`, `render.c`: Point and line rendering routines (`frame`, `draw_points`, `draw_lines`).
- `config.h`: Window resolution, frame rate, colors, animation options, and selected model path.
- `vector_t.h`: 3D vector structure definition (`vec_t`).
- `phase_t.h`: Model edge index pair structure definition (`phase_t`).
- `models/`: Header files defining 3D model vertices and edge phases.
- `Makefile`: Build rules and compiler flags.
- `manifest.scm`: Guix package environment specifiers.
