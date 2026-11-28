# Shape recipes

All of these go inside a scene's `build(add)`. Coordinates: x right, y up, z away from the viewer
(negative z is toward you). Keep objects roughly within -1..1.

How `motion` turns things: `spin` turns around the z axis (the line from you into the screen, like a
wheel facing you), `tilt` nods it around the x axis, `sway` turns it around the y axis (left and right).
A flat thing drawn in the x-y plane (a flower, a heart, a coin) faces you at tilt 0; an upright thing
(a vase, a tree, a person) stands up at tilt 0 and turns nicely with `sway`.

`surface(add, f, opts)` samples `f(u, v) -> [x, y, z]` over `opts.u` and `opts.v` (ranges) with steps
`opts.du` / `opts.dv`, works out normals, and calls `add` for each point. Other options:
`material`, `tone(u, v)`, `skip(u, v)` (return true to leave a hole), `flip` (turn normals around).

To place, rotate or copy a surface, wrap `add`:

```js
const rotZ = (add, ang, dx = 0, dy = 0, dz = 0) => {
  const c = Math.cos(ang), s = Math.sin(ang);
  return (x, y, z, nx, ny, nz, m, t) => add(x * c - y * s + dx, x * s + y * c + dy, z + dz, nx * c - ny * s, nx * s + ny * c, nz, m, t);
};
```

## Petal (cupped, with a notch at the tip)

```js
const petal = (s, v) => {              // s: 0 center -> 1 tip, v: -1..1 across
  const hw = 0.44 * Math.pow(Math.sin(Math.PI * Math.min(1, s * 0.62 + 0.04)), 1.1) * Math.pow(s, 0.35);
  const x = 0.06 + s * 0.94, y = v * hw;
  const z = 0.30 * x * x + 0.18 * v * v * s - 0.06 * s * s * Math.cos(v * Math.PI);
  return [x, y, z];
};
for (let k = 0; k < 5; k++)
  surface(rotZ(add, k * TAU / 5), petal, { u: [0.02, 1], v: [-1, 1], du: 0.008, dv: 0.016, material: 0,
    tone: (s) => s, skip: (s, v) => s > 1 - 0.13 * Math.max(0, 1 - Math.abs(v) / 0.28) });
```
Mark petals as `thin: [0]`. Change the count (5), width (0.44), cup (0.30) and notch (0.13)
for other flowers: 4 wide petals for a dogwood, 12 thin ones for a daisy, layered rings for a rose.

## Leaf (with a center fold)

```js
surface(add, (s, v) => {
  const w = 0.35 * Math.sin(Math.PI * s);           // widest in the middle
  return [s * 1.2 - 0.6, v * w, 0.12 * Math.abs(v) * w * 3 - 0.1 * Math.sin(Math.PI * s)];
}, { u: [0, 1], v: [-1, 1], du: 0.006, dv: 0.03, material: 0, tone: (s, v) => Math.abs(v) });
```

## Surface of revolution (vases, cups, bells, bottles, chess pieces)

Give a profile radius `r(h)` for heights `h` from 0 to 1 and spin it around the y axis:

```js
const r = (h) => 0.25 + 0.2 * Math.sin(h * Math.PI * 1.5);   // the outline
surface(add, (a, h) => [r(h) * Math.cos(a), h * 1.6 - 0.8, r(h) * Math.sin(a)],
  { u: [0, TAU], v: [0, 1], du: 0.04, dv: 0.01, material: 0, tone: (a, h) => h, flip: true });
```
It stands upright, so turn it with `sway` (and keep `tilt` small).

## Cylinder and cone

```js
surface(add, (a, h) => [0.3 * Math.cos(a), h - 0.5, 0.3 * Math.sin(a)], { u: [0, TAU], v: [0, 1], du: 0.05, dv: 0.02, flip: true });
surface(add, (a, h) => [0.4 * (1 - h) * Math.cos(a), h - 0.5, 0.4 * (1 - h) * Math.sin(a)], { u: [0, TAU], v: [0, 1], du: 0.05, dv: 0.02, flip: true });
```

## Heart (puffy)

```js
surface(add, (a, b) => {
  // a 2D heart outline, puffed into 3D
  const hx = 16 * Math.pow(Math.sin(a), 3) / 17;
  const hy = (13 * Math.cos(a) - 5 * Math.cos(2 * a) - 2 * Math.cos(3 * a) - Math.cos(4 * a)) / 17;
  const k = Math.sqrt(Math.sin(b));                   // full size around the middle, closing to a point front and back
  return [hx * k, hy * k + 0.1, 0.35 * Math.cos(b)];
}, { u: [0, TAU], v: [0, Math.PI], du: 0.02, dv: 0.04, material: 0 });
```

## Box (six faces)

Flat faces are easiest with the normal written out (it points straight out of each face):

```js
const st = 0.02;
for (let ax = 0; ax < 3; ax++) for (const sgn of [1, -1]) {
  const n = [0, 0, 0]; n[ax] = sgn;
  for (let u = -0.5; u <= 0.5; u += st) for (let v = -0.5; v <= 0.5; v += st) {
    const p = [0, 0, 0]; p[ax] = sgn * 0.5; p[(ax + 1) % 3] = u; p[(ax + 2) % 3] = v;
    add(p[0], p[1], p[2], n[0], n[1], n[2], ax, 0);
  }
}
```

## Text or a logo, extruded

Draw the text on a small offscreen canvas, read its pixels once in `build`, and add a point
(normal toward the viewer, `0, 0, -1`) for every filled pixel, plus side points along the edges:

```js
const c = document.createElement("canvas"); c.width = 200; c.height = 60;
const g = c.getContext("2d"); g.font = "bold 48px sans-serif"; g.fillText("HELLO", 4, 48);
const d = g.getImageData(0, 0, 200, 60).data;
for (let y = 0; y < 60; y++) for (let x = 0; x < 200; x++) if (d[(y * 200 + x) * 4 + 3] > 128)
  for (let z = -0.06; z <= 0.06; z += 0.03) add(x / 100 - 1, 0.3 - y / 100, z, 0, 0, z < 0 ? -1 : 1, 0, y / 60);
```
(`getImageData` is fine here because it runs once, not every frame.)

## Little extras

- Small round parts (pollen, sprinkles, eyes): `sphere(add, x, y, z, r, { material, du: 0.5, dv: 0.5 })`.
- Lines (stems, stamens, antennae): step along the line and `add` points with a normal facing out.
- Color by height, distance from center, or noise: put that number in `tone`.
