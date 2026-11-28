---
name: terminal-style
description: Make animated "terminal style" visuals - 3D objects drawn out of text characters (like the spinning ASCII donut) with colored characters, a soft screen glow, CRT scanlines and a blinking prompt. Use when someone asks for a terminal-style, ASCII-art, text-mode, retro-terminal or green-screen background, animation, logo or loading screen, or for "something like the spinning sakura terminal background".
---

# Terminal style

Turns any 3D shape into a spinning, lit, colored object made of text characters, on a dark
"terminal screen" with glow, scanlines and a blinking prompt. The look comes from a small,
fast engine in `template.html` (plain HTML + canvas, no libraries, no build step).

## How the look works

1. **Point cloud.** The object is built once as thousands of points on its surface. Each point
   has a position, a surface normal, a material id (petal, stem, glaze...) and a 0..1 "tone".
2. **Project to a character grid.** Each frame the points are rotated (spin, tilt, sway) and
   projected with perspective onto a grid of character cells. Characters are about twice as
   tall as wide, so screen y is squashed by about 0.55.
3. **Z-buffer.** Only the nearest point in each cell is kept, so the object hides its own back.
4. **Lighting to characters.** Brightness = normal · light direction (plus a little ambient).
   Brightness picks a character from the ramp `.,-~:;=!*#$@`, dark to dense.
5. **Color per cell.** `scene.color(material, brightness, tone)` returns a CSS color.
   **Round the numbers in it** (the `step()` helper) so there are only a few dozen distinct
   colors. Cells are drawn grouped by color, one `fillStyle` per group, which keeps it fast.
6. **Screen effects.** Text goes on its own canvas, then: dark background, a cheap bloom (the
   text shrunk 4x and stretched back with additive blending), the sharp text, a pre-drawn CRT
   layer (scanlines every 3px + vignette), and a prompt line with a blinking block cursor.

Thin sheets (petals, leaves, paper, flags) are listed in `thin`: when you see their back, the
normal is flipped and it is drawn a bit darker, so both sides look lit.

## Making something

1. Copy `template.html` (next to this file) to where the user wants it. Name it after the thing,
   for example `spinning-koi.html`.
2. Add a new scene to `SCENES` and make it the default (or open it with `?scene=name`).
   A scene has:
   - `build(add)`: adds surface points with `add(x, y, z, nx, ny, nz, material, tone)`. Use the
     helpers: `surface(add, f(u, v), opts)` samples any parametric surface and computes normals
     for you; `sphere(...)` and `torus(...)` are ready made. Keep the object about -1..1 in size.
     Return `{ flipZ: true }` if it faces away from the viewer.
   - `color(material, light, tone)`: the color of one cell (round the numbers with `step`).
   - `motion(t)`: `{ tilt, spin, sway }` in radians at time t (seconds). `spin` turns it like a wheel
     facing you, `tilt` nods it, `sway` turns it left and right. Slow and gentle looks best.
   - `light`: direction the light comes from (x right, y up, z toward the viewer is negative).
   - `thin`: material ids that are thin sheets. `size`: how big on screen (0.3 to 0.45).
   - `prompt`, `background`, `promptColor`: the fake shell line at the bottom and the colors.
3. Build shapes out of several surfaces with different materials, and give it detail where the
   eye goes (notches, curls, small parts like stamens or sprinkles). See `shapes.md` for recipes:
   petals, leaves, hearts, cylinders, cones, surfaces of revolution, lathe profiles, text extrusion.
4. Open the file in a browser and look at it. Check:
   - It's lit (if a part is dark where it should be bright, its normals point inward: pass
     `flip: true` to `surface`, or flip the sign of the normal you `add`).
   - The side you want faces the viewer (z toward the viewer is negative).
   - It fills a good part of the screen and stays smooth.
   If you can take screenshots (a headless browser, or a browser tool), do, and fix what looks off.
5. Tell the user how to open it, and the knobs they can change (colors in `color`, speed in
   `motion`, `CHAR` for letter size, `RAMP` for the character set).

## Using it inside another app

- As a page background: put the canvas `position: fixed; inset: 0; z-index: -1` behind the content,
  and make the page's own background transparent.
- Inside a host that already runs a frame loop and gives you `draw(ctx, w, h, t)`: keep the build
  step in your init, and move the body of `frame(t)` into draw. Pre-allocate the grids on resize.
- Keep the point count around 20k-80k. More points don't add detail once every cell is filled;
  smaller `du`/`dv` only help for small parts.

## Variations that fit the style

- Change the character ramp: `" .:-=+*#%@"`, block shades `" ░▒▓█"`, or binary `"01"`.
- Monochrome green or amber screen: return one hue from `color` and vary only lightness.
- Add terminal text around it: a typed-out boot log, a status bar, a blinking cursor.
- Several objects: build them into one cloud at different offsets, or run two scenes.
- Interaction: tie `spin` or `tilt` to the mouse position for a "drag to rotate" feel.

## Keep it fast

- Build the point cloud once (and only rebuild grids on resize), never per frame.
- Round colors so there are few groups; never set `fillStyle` per cell.
- Keep the bloom at 1/4 size, and draw the CRT layer once.
- No `ctx.filter`, `shadowBlur` or `getImageData` inside the frame loop.
