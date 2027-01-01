---
name: sculta
description: Verified Sculta 0.6.0 practices to try CAD shapes quickly before build123d. Covers when to use it, units, primitives, pipe booleans, asserts, STEP export, the MCP server, an OCCT check of the solid, and known limits. Use when you make a blockout, a fit check or a quick concept part.
---

# Sculta

These facts are verified on `sculta 0.6.0`. Each snippet here was run
against the native `sculta` and `sculta-mcp` 0.6.0 binaries. Each STEP
check was run with build123d 0.11.1. For another version, or for a
function that is not here, test it in a short script first. Use
`sculta spec`, `sculta spec -t <topic>` and `sculta help <sub>` for the
language reference.

## Sculta or build123d

1. Use build123d for each part that goes into the source tree of a product
   repo. Use build123d also for a part that needs a true fillet on selected
   edges, a selected-face shell, a thread, a loft, a sweep or a B-rep query.
2. Use Sculta to try shapes quickly before you write build123d. Use it for
   blockouts, fit checks, a first view for a review, and "is this possible"
   questions. Sculta gives a valid solid in 20–35 ms with the native binary.
   A cold build123d process needs 7–9 s.
3. You can send a Sculta STEP to a slicer or a fabricator only if both
   conditions are true:
   - The part has only boxes, cylinders, cones, 2D-filleted extrusions and
     booleans.
   - OCCT reads the STEP as one valid solid with no B-spline or mesh faces.
4. Do not commit Sculta output as the source of a part. When a concept is
   accepted, write it again in build123d, with its checks and a test. See
   the build123d skill.

## Install

- Use the pinned `sculta` and `sculta-mcp` that your environment provides.
- Do not run the `curl ... | sh` agent setup from the upstream README. It
  runs a script that is not pinned and not reviewed.

## Units

The default unit is the metre. Start each file with `units("mm")`. Without
it, `box(60, 40, 6)` is 60 m wide, and the STEP is 60 000 mm wide.

## Build

A part is a primitive, then a pipe of operations. A line that starts with
`|` continues the statement above it.

```text
# Bracket blockout. All lengths in mm.
units("mm")
width = 60.0
depth = 40.0
plate_t = 6.0
boss_r = 8.0
boss_h = 20.0
hole_r = 3.0
pitch = 40.0
segs = 128

assert pitch / 2 + hole_r < width / 2, "hole breaks out of the plate"
assert boss_r < pitch / 2 - hole_r, "boss meets a hole"

part = box(width, depth, plate_t, at=(0, 0, plate_t / 2))
  | add(cyl(boss_r, boss_h, segs=segs, at=(0, 0, plate_t + boss_h / 2)))
  | cut(cyl(hole_r, 2 * plate_t, segs=segs, at=[(-pitch / 2, 0, plate_t / 2), (pitch / 2, 0, plate_t / 2)]))
  | cut(cyl(2.0, 2 * boss_r + 2, segs=segs, axis=x, at=(0, 0, plate_t + boss_h / 2)))
```

- Primitives are centred on `at=`. The default `at` is the origin.
- `box(sx, sy, sz)`, `cyl(r, h, segs=32, axis=z)`, `cone(r0, r1, h)` and
  `pipe(r_out, r_in, h)` are the primitives for a part that you can export.
- `at=` takes one point or a list of points. A list makes one copy at each
  point.
- `axis=x` or `axis=y` turns a cylinder onto that axis.
- `rot=(rx, ry, rz)` on a primitive, or `| rot(rx, ry, rz)` on a part,
  turns it. Angles are in degrees.
- Set `segs=128` on curved primitives. The default of 32 gives a coarse
  mesh volume.
- Add all material first, then cut all holes.

```text
units("mm")
ring = pipe(20, 17, 10, segs=128)
  | add(cyl(4, 12, segs=128, axis=x, at=(24, 0, 0)))
  | rot(0, 0, 45)
```

## 2D fillet and chamfer, then extrude

A 2D fillet or chamfer gives exact cylinder and plane faces in the STEP.

```text
units("mm")
plate = rect2d(60, 40) | fillet2d(5, segs=16) | cut2d(slot2d(20, 8)) | extrude2d(0, 6)
```

- `rect2d(w, h, r=5)` also gives rounded corners.
- `chamfer2d(d)` cuts the corners of a 2D profile.
- `extrude2d(profile, z0, z1)` extrudes from `z0` to `z1`.

## Parameters and asserts

- Give each dimension a name at the top of the file. Calculate derived
  sizes from the named dimensions.
- Write one `assert <expr>, "message"` for each limit.
- `assert a and b` does not parse (exit 1). Write two asserts.
- `volume(p)`, `size_x(p)`, `size_y(p)`, `size_z(p)`, `clearance(a, b)`
  and `section_area(p, z)` are available in an assert.
- There is no CLI flag to set a parameter. To try a variant, edit the
  value in a copy of the file.

## Evaluate and export

```bash
mkdir -p out
sculta eval --strict -o out/part.step -o out/part.3mf part.sculta
```

- Make the output directory first. Sculta does not make it, and it exits 1.
- Exit 0: the part is valid and the files are written.
- Exit 3: an assert failed. Sculta writes no file. The message has the
  assert text and the values.
- Exit 1: a parse or other error.
- Only the last part that you changed is exported. Add `--scene` to export
  all named parts. Prefix a helper part with `_` to keep it local.
- `--json` prints the volume, bounding box and mesh checks as JSON.

## MCP server

```bash
sculta-mcp --root <project dir>
```

- Always set `--root`. It limits `eval.out`, `export` and `load()` to that
  directory. A path outside it gives an error and writes no file.
- The server has 4 tools: `eval` (run code, with `out: [...]` to export),
  `inspect` (scene checks, lint, or a spec topic), `tx` (snapshots) and
  `export`.
- The server stops when its stdin closes.

## Check the solid

Sculta reports its own `volume()` from the mesh. It is a little less than
the true volume (about 0.03 % less at `segs=128` in our tests). Use a
tolerance for a Sculta volume. Read the STEP with OCCT for the true
geometry:

```python
import math
from collections import Counter

from build123d import GeomType, import_step

EXACT = {GeomType.PLANE, GeomType.CYLINDER, GeomType.CONE}


def check_step(path, volume, size, rel_tol=1e-3, abs_tol=0.01):
    shape = import_step(path)
    solids = shape.solids()
    assert len(solids) == 1, f"{len(solids)} solids, expected 1"
    solid = solids[0]
    assert solid.is_valid, "OCCT says the solid is not valid"
    faces = Counter(f.geom_type for f in solid.faces())
    bad = {t: n for t, n in faces.items() if t not in EXACT}
    assert not bad, f"faces that are not exact: {bad}"
    assert math.isclose(solid.volume, volume, rel_tol=rel_tol), solid.volume
    got = solid.bounding_box().size
    for axis, (g, e) in enumerate(zip((got.X, got.Y, got.Z), size)):
        assert abs(g - e) <= abs_tol, f"axis {axis}: size {g}, expected {e}"
```

- Compare the volume with a hand estimate.
- Many facets as PLANE faces show a mesh, not a true shape. Compare the
  face count with the features that you expect.
- Straight edges can be B-spline edges. This is acceptable. The faces must
  be exact.

## Known limits in 0.6.0

- No fillet on edges that you select. `bevel(edges, w, segs=8)` works only
  on fixed edge sets such as `vertical`, `top_rim` and `outer_rim`. With
  `segs=1` it gives a chamfer.
- Threads, text and lofts between curved profiles export as plane facets.
  `thread(r_minor, r_major, pitch, turns)` needs `r_minor < r_major`.
- `text3d` gives many solids in the STEP, not one.
- `shell(t, open_top=true)` removes only the top face.
- `revolve` of an open profile joins both ends to the axis. A ring profile
  then gives a filled solid. Sculta prints a warning. End the profile on
  its first point to get a ring. Check the volume of each revolve.
- There is no B-rep query. Selectors are mesh tags, not edges that you find.
- There is no CLI flag to set a parameter.
