# 3d-graphics-from-scratch

3d-graphics-from-scratch is a C wireframe renderer for Linux and Windows using SDL3. It projects 3D vertices to 2D screen space and draws lines between them.

## Status

Compiles and runs on Linux x86_64 with GCC 13.2.1 and SDL3.

## Requirements

- GCC 13.2.1
- SDL3 3.1.3
- GNU Make 4.4.1
- libm

## Build

```
make
```

## Run

```
./out
```

## Layout

- main.c: Entry point and main loop calling frame() every 1/FPS seconds.
- win.c: Initialises SDL3 video, window, and renderer.
- project.c: Perspective projection via coordinate/z and viewport transformation.
- render.c: Iterates through vertices and phases to draw lines via SDL_RenderLine.
- config.h: Compile-time settings for window size, colors, and model selection.
- vector_t.h: Definition of vec_t structure with x, y, z floats.
- phase_t.h: Definition of phase_t structure with index_from and index_to uint32_t.
- models/: Header files containing vertex (vec_t) and edge (phase_t) arrays.

## How it works

The main loop in main.c:mainloop() updates the rotation angle based on FPS and ROTATIONAL_SPEED_PERCENTAGE. It calls frame() in render.c, which clears the screen with BG_RED, BG_GREEN, BG_BLUE and sets the draw color to FG_RED, FG_GREEN, FG_BLUE. draw_lines() iterates through the phases array, rotating each pair of 3D points around the Y-axis using rotate_x_around_yaxis() and rotate_z_around_yaxis() in project.h. rotate_x_around_yaxis calculates x * cos(angle) - z * sin(angle). project_coordinate() performs perspective projection by dividing the rotated coordinate by the translated Z value. transform_x_coordinate() maps the -1.0 to 1.0 range to 0 to WINDOW_WIDTH pixels. Finally, SDL_RenderLine() draws the edge on the renderer.
