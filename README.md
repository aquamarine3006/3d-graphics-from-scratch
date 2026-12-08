# 3d-graphics-from-scratch

3d-graphics-from-scratch projects 3D vertices to 2D screen space and draws lines between them. It runs on Linux and Windows.

## Status

Compiles and runs on Linux x86_64 with GCC 16.1.1 and SDL3.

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

- config.h: settings for resolution, colors, model path
- main.c: entry point and event loop
- Makefile: build rules and compiler flags
- manifest.scm: guix package manifest
- models/: header files with vertex and edge data
- phase_t.h: phase_t structure definition
- project.c: projection and rotation logic
- render.c: line and point drawing routines
- vector_t.h: vec_t structure definition
- win.c: sdl3 window and renderer initialization

## How it works

The main loop in main.c:mainloop() calculates the rotation angle based on elapsed time and ROTATIONAL_SPEED_PERCENTAGE. It calls frame() in render.c to clear the buffer and set the draw color. draw_lines() iterates through the phases array. It rotates each 3D point pair around the Y-axis using rotate_x_around_yaxis() and rotate_z_around_yaxis() from project.h. rotate_x_around_yaxis() computes x * cos(angle) - z * sin(angle). project_coordinate() performs perspective projection by dividing the rotated coordinate by the translated Z value. transform_x_coordinate() maps the projection from -1.0..1.0 range to 0..WINDOW_WIDTH pixels. SDL_RenderLine() draws the resulting 2D edge.
