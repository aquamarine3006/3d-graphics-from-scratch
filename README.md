# 3d-graphics-from-scratch

This project projects 3D vertices to 2D screen space and renders lines and points using SDL3. It runs on Linux.

## Status

Compiles and executes on Linux x86_64 with GCC 16.1.1 and SDL3 3.4.12.

## Requirements

- GCC 16.1.1
- SDL3 3.4.12
- GNU Make 4.4.1
- libm

## Build

```sh
make
```

## Run

```sh
./out
```

## Examples

![Render 1](./render_example_1.png)
![Render 2](./render_example_2.png)

## Layout

- config.h: resolution, color, and model path settings
- main.c: entry point and event loop
- Makefile: build rules and compiler flags
- manifest.scm: Guix package manifest
- models/: vertex and edge data headers
- phase_t.h: phase_t structure definition
- project.c: projection and rotation logic
- render.c: line and point drawing routines
- vector_t.h: vec_t structure definition
- win.c: SDL3 window and renderer initialization
