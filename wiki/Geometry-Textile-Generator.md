# Geometry: Textile Generator

`geometry/generators/textile/` makes woven textiles as swept yarn solids. It was added in release 0.4.11 as stage W1 of the woven composite plan. A `TextileSpec` names the yarn families, the weave architecture, the plies and the crimp. `generate_textile(spec)` returns a `TextileGeometry` ([Geometry-Representations](Geometry-Representations.md)) in which yarns are swept along their centerlines without twist, and the overlap at every crossover is measured on the drawn surfaces and either repaired at constant section area or only reported. The midline network for the damage march is then extracted with `geometry.representations.extract_midline_network`. Its user is `material_models/networks/woven_carbon_composite_damage_network/`: `model/textile_coupon.py` and `model/spatial_coupon.py` (`build_textile`, `TextileSpec`, `YarnFamily`, `Ply`), and the studies `through_thickness.py` and `textile_geometry_gallery.py`. The subpackage has no README of its own; its summary is in `geometry/generators/README.md`.

## Modules

### `textile_spec.py`: the description

- `YarnFamily(name, width, height, spacing, section="ellipse", section_exponent=4.0, fiber_volume_fraction=0.6, coating_thickness=0.0)` describes the warp, weft or binder.
- `Ply(angle=0.0, offset=(0, 0), gap=0.0)` is a ply's orientation about the thickness axis (in degrees), its in-plane nesting offset and the stacking gap below it.
- `TextileSpec` has these fields:
  - `warp`, `weft`, `architecture` and `binder`;
  - `plies` and `repeats` (along the warp and the weft);
  - the pattern parameters `twill_float`, `satin_harness`, `satin_step` and `layers`;
  - `crimp_shape`, `crimp_amplitude` and `interpenetration`;
  - `coating` and `matrix`;
  - `stations_per_spacing`, `section_points` and `length_unit`.

  Its methods are `validate()`, `three_dimensional` and `families`.

### `weave_patterns.py`

- `pattern_matrix(kind, twill_float, satin_harness, satin_step)` gives the matrix with `+1` where warp i passes over weft j and `-1` where it passes under. A plain weave is 2 x 2; a twill is `2k` square with floats of `k`; a satin is `n` square.
- `binder_levels(architecture, layers)` gives the level of each binder at each weft column, in units of the contact pitch `d`.

### `sections.py`

- `unit_outline(shape, n, exponent=4.0, aspect=0.3)` gives `n` points of a centered, counterclockwise unit outline (`n` a multiple of 8).
- `section_area(shape, width, height, exponent)` gives the area in closed form.
- `section_properties(...)` gives A, I_2, I_3, the torsion constant J and the perimeter.
- `polygon_area(xy)` gives the shoelace area.

An affine change of width and height at constant `w h` keeps the area exactly. The `"flatten"` repair relies on that.

### `sweep.py`

- `segment_frames(points, up)` gives rotation-minimizing frames, with no twist about the tangent.
- `mitered_rings(...)` gives the section of each station in the miter plane of its two segments. It refuses a section too large for its bend.
- `closed_surface(rings, start, end)` gives a closed, outward-oriented triangulated surface.
- `enclosed_volume(points, triangles)` gives the volume by the divergence theorem.

Each piece of a yarn is a prism between miter planes, so a constant section of area A swept along a polyline of length L encloses exactly A L.

### `textile_generator.py`

- `build_textile(spec)` gives the yarns as generated, before any interpenetration check.
  - **2D weaves:** warp `i` runs along x at y = (i + 1/2) s_warp, and weft `j` runs along y. At a crossover the yarn on top is at +d/2 and the other at -d/2. Between crossovers the height follows `crimp_shape`. Plies are stacked from the bottom, then turned, offset and raised.
  - **3D weaves:** `L` layers of straight warp sit between `L + 1` layers of weft, bound by binders that follow `binder_levels`.
- `generate_textile(spec)` adds the interpenetration check, and the repair when it is asked for.

### `interpenetration.py`

- `find_contacts(geometry, scale=1.0)` gives `Contact` records of kind `"crossover"`, `"ply_contact"` or `"side"`.
- `overlap_volume(geometry, contact, resolution=96)` measures the overlap by parallel ray casting on the drawn surfaces.
- `apply(geometry, mode="flatten")` checks every contact, repairs crossovers and ply contacts, and records the report.

The `"flatten"` repair lowers the height of both yarns near a contact and widens them by the same factor. Their area is unchanged. The factor is found by stepping down and then bisecting. Residual overlaps, and any side overlaps the widening causes, are reported.

## Options (named strings)

- `ARCHITECTURES`:
  - 2D: `plain`, `twill`, `satin`;
  - 3D: `orthogonal_3d`, `layer_to_layer`, `through_thickness`;
  - `slice_2d`, the legacy coupon's zig-zag: `crimp_shape` `polyline`, one ply, no binder, and `repeats` = (cells along x, chains) with at least two chains.
- `CRIMP_SHAPES`: `polyline`, `sine`, `spline` (the default).
- `INTERPENETRATION`: `flatten` (the default) or `report_only`.
- `sections.SHAPES`: `ellipse`, `lenticular`, `power_ellipse`, `rectangle`.
- `COATINGS`: `none`, `graphite_shell`. `MATRICES`: `none`, `polymer`, `carbon`.

## Third-party libraries

NumPy and SciPy (`CubicSpline`, `cKDTree`) only. A yarn's STEP solid is made with `geometry.solid_modeling.GmshSolidModel.ruled_loft(yarn.rings())`, which needs Gmsh with Open CASCADE ([Geometry-Solid-Modeling](Geometry-Solid-Modeling.md)).

## Tests

- `validation/tests/geometry/test_geometry_textile.py`, with the lock `reference/textile_geometry_cases.json` (made by `scripts/make_textile_geometry_reference.py`).
- `validation/tests/geometry/test_geometry_midline_network.py`, with the lock `reference/midline_network_cases.json`.
- `validation/tests/geometry/test_geometry_reconstruction.py`: the deformed textile and the VTKHDF round trip. It skips without h5py.
- `validation/tests/networks/woven_carbon_composite_damage_network/test_textile_coupon.py` and `test_textile_rendering.py`.

## Related pages

[Geometry-Generators](Geometry-Generators.md), [Geometry-Representations](Geometry-Representations.md), [Geometry-Solid-Modeling](Geometry-Solid-Modeling.md), [Geometry-IO](Geometry-IO.md), [Woven-Composite-Damage-Network](Woven-Composite-Damage-Network.md), [Theory-Woven-Composite-Damage-Network](Theory-Woven-Composite-Damage-Network.md).
