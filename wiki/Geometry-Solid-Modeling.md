# Geometry: Solid Modeling

`geometry/solid_modeling/` (named `geometry/cad/` until release 1.4.0) builds solid models through two Open CASCADE kernels: Gmsh's (OCC), which is also the mesher, and OCP, Open CASCADE Technology 8.0.1 from Python, the modeling kernel of the feature sequence of the solid modeling plan (releases on the minor 1.4). With Gmsh's kernel You can make primitives, combine them with Booleans, import and export STEP and IGES, name physical groups, and mesh the model into a `geometry.mesh.Mesh` whose regions and `physical_names` are those groups. It has been filled since release 0.3.0. No material model's `model/` code imports it at this release. The woven-composite study `material_models/networks/woven_carbon_composite_damage_network/studies/textile_geometry_gallery.py` uses `GmshSolidModel.ruled_loft` to write yarn solids as STEP. The printed-lattice tests call `gmsh_has_open_cascade()` to decide whether to run the `"cad"` solid of `LatticeGeometry`, which drives Gmsh OCC itself ([Geometry-Representations](Geometry-Representations.md)).

## Module

`geometry/solid_modeling/gmsh_kernel.py` (`occ_model.py` until 1.4.0) and `open_cascade_python_kernel.py`. The package `__init__` re-exports `GmshSolidModel`, `gmsh_has_open_cascade`, `open_cascade_python_available` and `open_cascade_version`. Gmsh is imported only when it is used.

### `gmsh_has_open_cascade() -> bool`

This function returns whether the `gmsh` wheel can be imported and was built with Open CASCADE (it checks `General.BuildOptions`). If it starts Gmsh itself, it finalizes Gmsh afterward.

### `GmshSolidModel(name="aimms")`

Named `CadModel` until release 1.4.0 (and `gmsh_has_open_cascade` was `gmsh_has_occ`). Its provenance names its kernel, `"kernel": "gmsh_open_cascade"`.

A `GmshSolidModel` is a context manager over one Gmsh model. On entry it starts Gmsh through `geometry.gmsh_session.initialize()` if Gmsh is not running, and on exit it finalizes Gmsh only if this model started it. It keeps a `provenance` dict with the kernel, the model name and the list of operations.

An entity is a `(dim, tag)` pair or a list of pairs. A bare integer is taken as a volume tag.

| Method | Inputs | Output / effect |
|---|---|---|
| `box(lower, size)` | corner, edge lengths | a volume |
| `cylinder(base, axis, radius)` | base point, axis vector (its length is the height), radius | a volume |
| `sphere(center, radius)` | | a volume |
| `ruled_loft(rings)` | closed polygonal sections `(n, k, 3)` with corresponding points | a solid ruled between consecutive sections (a swept yarn of `geometry.generators.textile`) |
| `fuse(a, b)`, `cut(a, b)`, `intersect(a, b)` | entities | the Boolean result |
| `volumes()` | | the volume entities of the model |
| `measure(entities)` | | the total volume (dim 3), area (2) or length (1) |
| `bounding_box(entities=None)` | | the box of the entities, or of the whole model |
| `boundary(entities)` | | the faces bounding the entities |
| `faces_in_box(lower, upper)` | | the faces that lie entirely inside the box (for selecting boundary faces) |
| `physical_group(dim, entities, name, tag=-1)` | | a named physical group; it becomes a mesh label |
| `import_shapes(path)` | `.step`, `.stp`, `.iges`, `.igs` | the imported entities |
| `export(path)` | `.step`, `.stp`, `.iges`, `.igs`, `.brep` | writes the geometry; any other extension raises `ValueError` |
| `mesh(element_size, order=1, dimension=3, seed=0, algorithm="delaunay")` | | a `geometry.mesh.Mesh` |

`mesh` works this way: when the model has physical groups, Gmsh keeps only the elements of those groups, and their tags and names become the mesh's `regions` and `physical_names`. When it has none, every element is kept with region 0.

```python
from aimms.discretization.solid_meshing import GmshSolidModel

with GmshSolidModel("bracket") as cad:
    block = cad.box((0, 0, 0), (2, 1, 1))
    hole = cad.cylinder((1, 0.5, -0.1), (0, 0, 1.2), 0.25)
    solid = cad.cut(block, hole)
    cad.physical_group(3, solid, "steel")
    cad.physical_group(2, cad.faces_in_box((-0.01, -0.01, -0.01), (0.01, 1.01, 1.01)), "clamped")
    cad.export("bracket.step")
    mesh = cad.mesh(element_size=0.2)   # "steel" and "clamped" are its labels
```

### Curves of layer 1 (`curves.py`, release 1.4.2)

Stage C1: exact curves in NumPy, with no kernel (scipy is used for the elliptic integrals and imported only there).
Import them from `geometry.solid_modeling.curves` (or from the package, which loads neither kernel nor scipy).

| Class | Curve and parameter |
|---|---|
| `Line(start, end)` | the segment, t in [0, 1] |
| `CircularArc(center, radius, start_angle, end_angle, normal, reference_direction)` | an arc of at most one turn; the parameter is the angle from the reference direction, the same number as Open CASCADE's |
| `EllipseArc(center, major_radius, minor_radius, ...)` | the parameter is the eccentric angle; arc length by incomplete elliptic integrals |
| `Polyline(points)` | parametrized by arc length (vertices at the cumulative chord lengths) |
| `Helix(origin, radius, pitch, start_angle, end_angle, normal, reference_direction)` | any number of turns; curvature a/(a^2+b^2) and torsion b/(a^2+b^2) with b = pitch / 2 pi, in closed form |
| `BSplineCurve(degree, knots, control_points)` | the full knot vector, not necessarily clamped; `from_piecewise_polynomial` (a scipy `CubicSpline` as the same curve, exactly), `interpolate`, `insert_knot` |
| `RationalBSplineCurve(degree, knots, control_points, weights)` | conics exactly; `from_circular_arc` |
| `TrimmedCurve`, `ReversedCurve` | a part of any curve with its parameter kept; a curve run the other way |

Every curve, at a scalar or an array of parameters of any shape: `point`, `derivative(t, order)` (orders 0 to 3),
`speed`, `tangent`, `curvature`, `torsion`, `frenet_frame`, `rotation_minimizing_frame(parameters, initial_normal)`,
`arc_length(start, end)`, `length`, `parameter_at_arc_length(s)`, `closest_parameter(x)`, `closest_point(x)`,
`distance(x)`, `trimmed(start, end)`, `reversed()`, `to_dictionary()` and `curve_from_dictionary(record)`.

Conventions (fixed for the stages that follow):
- A frame is 3 x 3 with COLUMNS (tangent, normal, binormal), right-handed and orthonormal, as `SegmentCurve.frame` of
  the stent generator (`StentSegment.frames()` there stores rows, the transpose).
- Points are 3D (two coordinates lie in z = 0); arc length is measured from the start of the domain; no units, angles
  in radians; `trimmed(a, b)` keeps the parameter for every class (`Line.part` and `Polyline.part` start it again).
- Stated tolerances (`curve_base.py`): arc length 1e-13 relative (adaptive 16-point Gauss-Legendre), its inverse 1e-12
  of the length, the closest parameter 1e-14 of the domain from 33 samples per interval of the curve's
  `sampling_breakpoints` (a helix gives them every half turn and searches only the turns that can hold the nearest
  point, so that any number of turns is handled), a curve straight where the sine between r' and r'' is below 1e-12.
- The rotation-minimizing frame is the double reflection method (Wang, Juttler, Zheng and Liu, 2008), of fourth
  order: on a helix of radius 1 and pitch pi over two turns its angle to the exact frame is 3.1e-7 rad at 50 steps
  per turn, 1.9e-8 at 100, 1.2e-9 at 200 and 7.6e-11 at 400; the test holds 2e-9 rad at 200.
- A B-spline's interior knot of multiplicity degree + 1 is a jump: accepted (the exact form of a piecewise polynomial
  that jumps), listed by `jumps()`, not measured by the arc length, and refused by the Open CASCADE conversion.

`open_cascade_python_geometry.py` (OCP loaded when called): `to_geom_curve(curve)` (Open CASCADE's bounded `Geom_*`
curve: `Geom_BSplineCurve` for both splines and the polyline, the conics trimmed; a helix is refused with the reason,
having no exact curve there until the curve on a cylinder of stage C2), `geom_parameter_map(curve)` and
`geom_parameter(curve, t)` (Open CASCADE's parameter of the layer 1 parameter), `geom_curve_derivatives`, `to_edge`.

### Surfaces of layer 1 and curves on them (`surfaces.py`, `curves_on_surfaces.py`, release 1.4.3)

Stage C2: exact surfaces in NumPy, with no kernel. Import them from `geometry.solid_modeling.surfaces` (or from the
package). The classes carry the suffix `Surface`; the level sets `Sphere`, `Cylinder` and `Box` of
[Geometry-Representations](Geometry-Representations.md) are another representation and keep their names.

| Class | Surface and parameters (u, v) |
|---|---|
| `PlaneSurface(origin, axis, reference_direction, u_interval, v_interval)` | Cartesian coordinates in the plane |
| `CylindricalSurface(origin, radius, axis, reference_direction, u_interval, v_interval)` | (angle, height), Open CASCADE's (U, V) and the stent's (theta, z); principal curvatures (-1/R, 0) |
| `ConicalSurface(origin, radius, half_angle, ...)` | (angle, distance along the generator); the apex `apex_parameter` is singular: the normal raises there |
| `SphericalSurface(origin, radius, ...)` | (longitude, latitude); K = 1/R^2 and H = -1/R, the poles included in closed form |
| `ToroidalSurface(origin, major_radius, minor_radius, ...)` | (angle around the axis, angle around the tube); principal curvatures -1/r and -cos v/(R + r cos v), area 4 pi^2 R r |
| `ExtrudedSurface(curve, direction, v_interval)` | a curve of 1.4.2 moved along a direction |
| `RevolvedSurface(curve, origin, axis, u_interval)` | a meridian turned about an axis |
| `RuledSurface(first, second)` | straight lines between two curves at equal parameter |
| `SweptSurface(section, path, initial_normal, frame_steps)` | a section carried along a path in its rotation-minimizing frame (`frame(v)`) |
| `BSplineSurface(degree_u, degree_v, knots_u, knots_v, control_points)` | tensor product, on `b_spline_basis.py` |
| `RationalBSplineSurface(..., weights)` | quadrics exactly; `from_revolved_curve` |

Every surface, at scalars or arrays of (u, v): `point`, `derivative(u, v, order_u, order_v)` (every total order up to
3), `normal`, `first_fundamental_form`, `second_fundamental_form`, `shape_operator`, `normal_partials`,
`principal_curvatures` (increasing, with their directions), `gaussian_curvature`, `mean_curvature`,
`normal_curvature(u, v, direction)`, `geodesic_torsion(u, v, direction)`, `is_singular`, `is_umbilic`, `area`,
`closest_parameters(x)`, `closest_point(x)`, `distance(x)`, `to_dictionary()` and `surface_from_dictionary(record)`.

`CurveOnSurface(surface, parameter_curve, normal_offset=None)` is the curve S(u(t), v(t)) of a curve drawn in the
surface's parameters. It is a `Curve` (arc length, closest point, trimming, frames), and adds `darboux_frame` (3 x 3,
columns T, u = n x T, n), `normal_curvature`, `geodesic_curvature`, `geodesic_torsion` and `material_curvature`
(tau_g, -kappa_n, kappa_g). With `normal_offset` (a number, a curve or a callable d(t, order)) the curve leaves the
surface along its normal. `CurveOnSurface.on_cylinder_from_developed(cylinder, developed_curve)` wraps the stent
generator's flat curve (s, z, dr) exactly.

Conventions (fixed for the stages that follow):
- The normal is r_u x r_v made unit, outward for the analytic surfaces of revolution. A curvature is negative where the
  surface bends away from its normal, so the plan's "cos^2(phi)/R" and "1/r" are magnitudes.
- With s the arc length: dT/ds = kappa_g u + kappa_n n, du/ds = -kappa_g T + tau_g n, dn/ds = -kappa_n T - tau_g u.
- On a cylinder of radius R, a curve at the angle phi from the circumferential direction has
  T = cos(phi) e_theta + sin(phi) e_z, u = -sin(phi) e_theta + cos(phi) e_z, n = e_r, kappa_n = -cos^2(phi)/R,
  tau_g = sin(phi) cos(phi)/R, and kappa_g the signed plane curvature of the developed curve (s, z): the stent
  generator's signs (`geometry/generators/stent/segments.py`), held by a test that reproduces its reference curves for
  the gallery designs `open_p2p` and `helix_free` (positions to 1.6e-14 mm at equal spline parameter).
- Stated tolerances (`surface_base.py`): a point is singular where |r_u x r_v| is below 1e-12 times the larger of
  |r_u|^2 and |r_v|^2, an umbilic where the principal curvatures differ by less than 1e-9 times the sum of their
  magnitudes; area 1e-12 relative (tensor Gauss-Legendre, 16 x 16 points per panel), the closest parameters 1e-12 of
  the domain's widths (from 17 samples in each direction per rectangle of the surface's `sampling_breakpoints`).
- Singular points raise or return a documented value: the cone's apex has no normal (`ValueError`), a sphere's poles
  return the limits in closed form, a revolved meridian on its axis raises.

Open CASCADE (`open_cascade_python_geometry.py`, OCP loaded when called): `to_geom_surface(surface)`,
`geom_surface_parameters`, `geom_surface_derivatives`, `geom_surface_properties` (`GeomLProp_SLProps`), `to_face`,
`to_geom2d_curve`, and `to_edge` of a `CurveOnSurface`. A helix's exact edge is
`to_edge(helix_on_cylindrical_surface(helix))`. Not converted (refused with the reason): swept surfaces, ruled surfaces
on arcs or rational curves, curves with a normal offset.

Open at this release: the arc length of a curve that crosses the knot lines of a spline surface does not converge
(`ArithmeticError`); `measure(shape, 2)` of the OCP kernel is a fixed Gauss rule, off by 1.7e-6 to 2.4e-2 on free-form
faces (exact on planes, cylinders, cones, spheres and tori), to be made adaptive in stage C3
(Version 1.4.3).

### The feature sequence (`features.py`, `sequence.py`, `part.py`, release 1.4.4)

Stage C3: a part is an ordered sequence of named features, built by the kernel `"open_cascade_python"` (OCP). The
features are records in NumPy, with no kernel; the kernel loads at `build`.

| Feature | Makes | Names it generates (faces unless said) |
|---|---|---|
| `Sketch` (`rectangle`, `polygon`, `circle`) | a planar face from closed loops of layer 1 curves, with holes | `face`; edges `edge_<i>`, `hole_<j>_edge_<i>`, `edges` |
| `Extrude(profile, distance, direction, symmetric)` | a prism | `start_cap`, `end_cap`, `lateral`, `lateral_<i>`, `hole_<j>_lateral_<i>`; edges `start_edges`, `end_edges`, `lateral_edges` |
| `Revolve(profile, axis_origin, axis_direction, angle)` | a solid of revolution | `lateral`, `lateral_<i>`, and below a full turn `start_cap`, `end_cap` |
| `Sweep(profile, spine, frame)` | a section along a curve; `frame` = `"rotation_minimizing"`, `"frenet"`, `"surface_normal"` (the Darboux frame of a `CurveOnSurface`) | `start_cap`, `end_cap`, `lateral`, `lateral_<i>`; edges `start_edges`, `end_edges` |
| `Loft(profiles, ruled)` | a solid through sketches in different planes | `start_cap`, `end_cap`, `lateral` |
| `Fuse`, `Cut`, `Intersect` | a Boolean of bodies | edges `section_edges`; the faces are the inputs', followed |
| `Fillet`, `Chamfer` | rounded or beveled edges | `blend`; `bevel` |
| `Shell(body, open_faces, thickness, direction)` | a wall, `"inward"` or `"outward"` | `inner`, `rim` |
| `Transform` | `"translate"`, `"rotate"`, `"mirror"`, `"scale"` | none; the body's names follow the copy |
| `Pattern` | `"linear"`, `"circular"`, `"along_curve"`; `combine` = `"compound"` or `"fuse"` | `instance_<i>`; the body's names hold every copy |
| `ImportShape(path)` | a STEP, IGES, BREP or STL file | `faces`, `face_<i>`; edges `edges` |

`FeatureSequence(name, features)` has `add`, `replaced(feature)` (one feature's parameters changed) and
`build(kernel="open_cascade_python", result=None) -> Part`. A `Part` has `faces(name)`, `edges(name)`, `select`,
`measure(dimension, name=None, tolerance=None)`, `bounding_box`, `count`, `is_valid`, `write_step`, `tessellate` and
`provenance`. Where a feature takes faces or edges it takes a name, `EdgesOf(name)`, `EdgesBetween(first, second)` or
a tuple of those.

```python
from aimms.geometry.solid_modeling import Cut, Extrude, FeatureSequence, Fillet, Sketch

sequence = FeatureSequence("bracket", [
    Sketch.rectangle("outline", 2.0, 1.0), Extrude("block", profile="outline", distance=1.0),
    Sketch.circle("circle", 0.25, origin=(0.0, 0.0, -0.5)), Extrude("pin", profile="circle", distance=2.0),
    Cut("drilled", target="block", tools=("pin",)),
    Fillet("eased", body="drilled", edges="block.lateral_edges", radius=0.1)])
part = sequence.build()                             # kernel "open_cascade_python"
part.measure(3)                                     # 1.7950663856865359 = 2 - pi/16 - (4 - pi) 0.01
part.measure(2, "block.end_cap")                    # 1.7950663856865365: the top keeps its name, drilled and eased
len(part.faces("eased.blend")), len(part.faces("pin.lateral"))   # (4, 1): the fillets; the hole's wall
wider = sequence.replaced(Sketch.rectangle("outline", 3.0, 1.0)).build()   # a parameter change: the same names
wider.measure(2, "block.end_cap")                   # 2.7950663856865363
part.faces("pin.end_cap")                           # RemovedNameError: ... were removed by the feature 'drilled'
part.write_step("bracket.step")                     # and gmsh_exchange.part_mesh(part, 0.1) for its tetrahedra
```

Names follow each operation by the kernel's own record: removed if reported removed; else moved to the shapes
reported modified; else kept if the shape is in the result; else gone. A name that loses every shape raises
`RemovedNameError` naming the feature that removed it. Which operations report their history is stated in the
builders (`open_cascade_python_generating_features.py`, `open_cascade_python_modifying_features.py`) and held in
their tests (Version 1.4.4).

A part reaches Gmsh as a STEP file: `gmsh_exchange.import_part(model, part)` returns its entities in a
`GmshSolidModel`, and `gmsh_exchange.part_mesh(part, element_size, order=1)` its tetrahedra as a `geometry.mesh.Mesh`
(one region named after the part; named faces as mesh labels are stage C5's).

Short at this release: the area of a side face extruded from a spline with interior knots is known to 2.4e-8 to
4.2e-4 only; a shell's wall below 1e-3 (inward) or 1e-2 (outward) of the caller's unit and a fillet's radius below
2e-6 are refused by Open CASCADE (build larger and scale); a reversed helix is refused as a spine; a compound
pattern does not check that its copies are apart.

### The sequence as a document (`sequence_document.py`, release 1.4.5)

A `FeatureSequence` is also a document of plain data: `solid_modeling_sequence: 1` (the format version), `name`,
`kernel`, `length_unit` (`"m"`, `"cm"`, `"mm"`, `"um"` or `"nm"`: a statement of what the numbers mean; nothing is
scaled) and `features`, each feature its `type`, its `name` and its fields, a curve or a surface by its own
`to_dictionary`. The schema is `model_builder/schemas/geometry_sequence.json` (JSON Schema draft 2020-12, one
definition per feature type), which this package reads by its path; it imports nothing of the model builder, and
reading, checking and hashing a document loads no kernel.

```python
from aimms.geometry.solid_modeling import Cut, Extrude, FeatureSequence, Sketch, read_sequence

sequence = FeatureSequence("bracket", [
    Sketch.rectangle("outline", 2.0, 1.0), Extrude("block", "outline", 1.0),
    Sketch.circle("hole", 0.25), Extrude("pin", "hole", 1.0),
    Cut("drilled", "block", ["pin"])], length_unit="mm")
sequence.hash()                                     # '006135a848e59ce59fa6f7fc704254e5f3d14f427a5c5558ea9c61e188a53e8a'
sequence.write("bracket.yaml")                      # or "bracket.json"; no kernel is loaded so far
again = read_sequence("bracket.yaml")               # checked against the schema; a problem names its node
again.hash() == sequence.hash()                     # True (and for the JSON file)
part = again.build()
part.measure(3)                                     # 1.803650459150638 = 2 - pi/16, equal to sequence.build()'s
part.provenance["sequence"]                         # {'name': 'bracket', 'hash': '0061...3e8a', 'length_unit': 'mm', 'format': 1}
document = sequence.to_document()
document["features"][1]["distance"] = "tall"
FeatureSequence.from_document(document)             # SequenceDocumentError: features[1].distance: 'tall' is not of type 'number'

from model_builder.server.geometry_view import part_view
part_view(part)["counts"]                           # {'points': 154, 'triangles': 144, 'faces': 7}; 9 named choices
```

| Function | What it does |
|---|---|
| `FeatureSequence.to_document()`, `FeatureSequence.from_document(document)` | the normalized document (every field of every feature present, vectors as three floats, `-0.0` as `0.0`), and the sequence of a document; a field left out takes the feature's default |
| `sequence.write(path)`, `write_sequence(sequence, path)`, `read_sequence(path)` | YAML (`.yaml`, `.yml`) or JSON (`.json`) by the suffix |
| `sequence.hash()`, `sequence_document.document_hash(document)` | the SHA-256 of the canonical JSON of the normalized document (sorted keys, separators `,` and `:`, ASCII, floats by `repr`): the same for any order of the keys, for YAML and JSON, and with a default left out or written |
| `sequence_document.document_problems(document)` | the problems, each beginning with its node (`features[2].distance: ...`): the schema, then the names (unique, every input made earlier), then each feature's own checks. `from_document` raises `SequenceDocumentError` with the list in `problems` |
| `part.sequence`, `part.provenance["sequence"]` | the name, hash, length unit and document format of the sequence that built the part |

In the [model builder](Model-Builder.md) a part is a geometry feature of the kind `solid_model`, and the viewer draws
it (`model_builder/server/geometry_view.part_view`). Curves read back bit for bit since this release
(`curve_base.orthonormal_axes` returns orthonormal axes as given), which the hash needs.

Short at this release (Version 1.4.5): a `kernel` that is a list or a mapping raises a `TypeError`
instead of a named problem; an `import` feature's file content is not in the hash; a hash of computed (not typed)
numbers was compared on macOS arm64 only.

### Conversions (`conversions.py`, release 1.4.6)

`geometry.solid_modeling.conversions` takes a `Part`, or curves of layer 1, to every other representation of
`geometry/`. The classes of `geometry/representations/`, `geometry/mesh/` and `geometry/io/` are unchanged (the
conversions live here), importing the module loads no kernel, and lengths are the part's own.

```python
import numpy as np
from aimms.geometry.solid_modeling import Cut, Extrude, FeatureSequence, Fillet, Sketch
from aimms.geometry.solid_modeling.conversions import (to_embedded_network, to_level_set, to_polygon_data, to_step,
                                                       to_stl, to_voxel_grid)
from aimms.discretization.solid_meshing import to_mesh
from aimms.geometry.solid_modeling.curves import Helix

part = FeatureSequence("bracket", [
    Sketch.rectangle("outline", 2.0, 1.0), Extrude("block", profile="outline", distance=1.0),
    Sketch.circle("circle", 0.25, origin=(0.0, 0.0, -0.5)), Extrude("pin", profile="circle", distance=2.0),
    Cut("drilled", target="block", tools=("pin",)),
    Fillet("eased", body="drilled", edges="block.lateral_edges", radius=0.1)], length_unit="mm").build()
part.measure(3)                                     # 1.7950663856865359

mesh = to_mesh(part, element_size=0.1)              # 9045 tetrahedra in the region "eased"
sorted(mesh.physical_names)                         # ['block.end_cap', 'block.lateral', ..., 'eased', 'eased.blend', 'pin.lateral', 'pin.lateral_0']
mesh.physical_group("pin.lateral")                  # the triangles of the hole's wall

level = to_level_set(part)                          # method "tessellation": 256 triangles, error_bound 0.00244949
points = np.array([[0.9, 0.0, 0.5], [0.0, 0.0, 0.5], [1.5, 0.0, 0.5]])
level.evaluate(points)                              # [-0.1  0.24879618  0.5]: in the wall, in the hole, outside
to_level_set(part, method="exact").evaluate(points) # [-0.1  0.25  0.5]
level.measured_deviation()                          # 0.0012: 0.49 of the linear deflection on this part
level.volume(level.lower, level.upper, 96)          # 1.7977 (voxel counting)
grid = to_voxel_grid(part, 0.02)                    # values of shape (102, 52, 52); the inside counts 1.7984

to_stl(part, "bracket.stl")                         # binary, 256 facets, normals outward
to_step(part, "bracket.step")
text = to_polygon_data(part)                        # VTK XML polygon data with the cell arrays "face" and "choice"

helix = Helix(origin=(0.0, 0.0, 0.0), radius=1.0, pitch=2.0 * np.pi * 0.5, end_angle=4.0 * np.pi)
network = to_embedded_network(helix, 16, sections={"profile": "circle", "width": 0.1, "thickness": 0.1},
                              frame="frenet")       # 17 nodes, 16 edges of kind "element"
network.node_labels["geodesic_curvature"][3]        # 0.7999999999999998 = a/(a^2+b^2), the helix's curvature
network.node_labels["geodesic_torsion"][3]          # 0.3999999999999999 = b/(a^2+b^2)
network.edge_labels["rest_length"].sum()            # 14.049629462081453 = helix.length
network.node_labels["frame"].shape                  # (17, 3, 3), by rows T, u, n
```

| Function | What it gives |
|---|---|
| `to_mesh(part, element_size, order=1, algorithm="delaunay", seed=0, face_groups="every_name")` | a `geometry.mesh.Mesh` through a STEP file and Gmsh (`GmshSolidModel.mesh`): tetrahedra in one region named after the part, and the names of the part's faces as physical groups and `Mesh.physical_names`. `algorithm` is `"delaunay"` or `"frontal"`; `order` 1 or 2. `face_groups`: `"every_name"` (a face with several names has its triangles once per name; a face without a name has none, so the triangles are not the boundary counted once), `"first_name"` (the boundary once, unnamed faces in the group `unnamed`) or `"none"` |
| `box_less_rods_tetrahedra(...)`, `box_face_of_points(...)` (1.6.3, `box_complement_meshing.py`) | the tetrahedra of a box less rods and spheres (the fluid of a strut lattice's cell), with the box's faces labeled and, for a periodic box, matching meshes on opposite faces; built on `gmsh_meshing`'s steps for the Stokes solver's window calibration of the cathode model |
| `to_conforming_mesh(parts, element_size, local_sizes=None, growth_distance=None, interface_names=None, face_groups=None, order=1, algorithm="delaunay", seed=0, optimize=True, conforming=True)` (1.6.2, `conversion_to_conforming_mesh.py`) | several parts in contact as one `geometry.mesh.Mesh` with shared nodes on their interfaces: the parts reach Gmsh as STEP files, one fragment of their volumes makes the interfaces' faces shared, each part is a region, the parts' named faces are physical groups and each named interface is a group of its own; `local_sizes` refines toward named faces through a size field (`gmsh_meshing.add_face_size_field`). With `conforming=False` the parts are in one mesh without shared nodes (an overlap of parts is then not detected). A triangle in several groups is written once per group. First user: the [cathode model](Cathode-Model.md) |
| `match_faces(model, part)`, `import_named_part(model, part)` | the map from the part's faces to Gmsh's after a STEP import (area and centroid, the face inside Gmsh's bounding box, then three points on the candidate's surface; a face that cannot be told apart is refused by name), and the import with its physical groups, for a model that meshes with its own options |
| `to_embedded_network(curves, stations, sections=None, frame="rotation_minimizing", merge_tolerance=None)` | a `geometry.representations.EmbeddedNetwork` of kind `"element"` (NumPy, no kernel): `stations` an integer (edges of equal arc length) or arc lengths per curve; node labels `kind`, `segment`, `arc_length`, `parameter`, `frame` ((V, 3, 3) by ROWS T, u, n), `geodesic_curvature`, `normal_curvature`, `geodesic_torsion`, `width`, `thickness`; edge labels `role`, `member`, `segment`, `profile`, `area`, `rest_length` and the mean curvatures: the names of the stent's network. `frame`: `"rotation_minimizing"`, `"frenet"` or `"surface_normal"` (a `CurveOnSurface`: its Darboux frame and curvatures, bit for bit) |
| `to_level_set(part, method="tessellation", linear_deflection=None)` | `PartLevelSet`, a `LevelSet`: `evaluate(points)` is the signed distance, negative inside; `inside(points)`; `lower`, `upper` for `volume(lower, upper, resolution)`. `"exact"`: the kernel's extrema and solid classifier per point (`error_bound` 1e-7). `"tessellation"`: the distance to the kernel's triangles, the sign by ray parity; `error_bound` is the linear deflection and `measured_deviation()` measures the true difference |
| `to_voxel_grid(part, spacing, method="tessellation", padding=1)` | a `VoxelGrid` (`uint8`): 1 where a voxel's center is inside the part |
| `to_stl(part, path, linear_deflection=None, angular_deflection=0.5, binary=True)` | the kernel's triangles through `geometry/io/stl.py`, normals outward; the default deflection is 1e-3 of the bounding box's diagonal |
| `to_step(part, path)` | the part as STEP (AP214, no names) |
| `to_polygon_data(part, linear_deflection=None)` | VTK XML polygon data with the cell arrays `face` and `choice`: the triangles the model builder's viewer draws (both use `part_faces.face_table` and `part_triangles`) |

Measured on a filleted bracket and a tube swept along a helix, against the kernel's volume (Version 1.4.6
has the table): the mesh within its bound in the element size (the tube -1.27e-1, -3.04e-2, -7.63e-3 at h = 0.1,
0.05, 0.025, second order; the bracket's error changes sign); STL +6.66e-4 and -2.09e-2 at the default deflection
(bound: area times deflection over volume); counted volumes 1.2e-3 to 1.9e-2 at the finest spacing; the STEP round
trip 2.0e-13. A beam network equals layer 1 at its stations to 5.6e-16 and its rest lengths sum to the arc length.

Short at this release:
- the `error_bound` of `"tessellation"` is the linear deflection d, the control of Open CASCADE's mesher and not a
  bound on every face: kept on planes, cylinders (0.50 d) and the filleted bracket (0.49 d), exceeded on the swept
  tube (1.21 d), a ball (2.07 d) and a torus (4.45 d). Ask a smaller deflection for such parts, or use `"exact"`;
- the volumes counted on voxels are held to 0.3 of a worst-case bound, far above the measured errors, and the
  locked values are compared on macOS arm64 only (the STEP round trip and the exact part everywhere);
- a `Part` wrapping a reversed solid gives an STL with inward normals; `to_mesh` refuses the algorithm `"hxt"`;
- a rotation-minimizing frame at a station depends on the stations before it (4.2e-8 at 24 edges on the tube), so
  networks of different stations are compared with `"surface_normal"` or `"frenet"`; a closed curve with merged
  ends cut into two edges gives two parallel edges between the same two nodes;
- a selection picked on a part in the model builder's viewer is still refused by the document's check.

### The first user: the zinc stent (release 1.4.7)

The stent generator (`geometry/generators/stent/`) is the first user of the package (Version 1.4.7,
[Bioresorbable zinc stents](Zinc-Stent.md)).

- `stent_curves.segment_curves_on_cylinder(segmented, corner_angle=None)`: per segment a `CurveOnSurface` on its
  layer's `CylindricalSurface`, from the generator's own flat spline converted exactly to a B-spline; a braid's
  over and under passes are the curve's `normal_offset`. `ArcLengthMap(curve)` gives stations at arc lengths.
- `stent_network.to_embedded_network(..., source="curves")` (opt-in; the default `"polyline"` is unchanged): the
  stations' positions, frames and curvatures from those curves, with the node label `parameter`.
- `stent_solid.stent_feature_sequence`, `stent_part`, `write_stent_step`: a `Sketch` and a `Sweep`
  (`sweep_segment_<k>`, frame `"surface_normal"`) per segment; `junctions` `"separate"`, `"fused"` or `"automatic"`;
  a fused part by `"tube_cut"` (rectangle, trapezoid: tall struts fused and intersected with the tube, so that the
  inner and outer faces are exact cylinders) or `"direct"` (circle, ellipse, rounded rectangle); every part held by
  `check_stent_part` (valid, every segment there, one solid per connected component, the volume within bounds, no
  face inside a solid) or refused with a `StentSolidError`.

What the package gained: the feature `Compound` (bodies side by side without a Boolean, in the schema of the
sequence document); `fuzzy_tolerance` on `Fuse`, `Cut` and `Intersect` (0 by default; written to a document only
where it is not zero, so that every hash is unchanged); `Part.non_manifold_edges()` and `PartTriangles.open_edges`;
a second meshing in `tessellate` on a text-format copy of a shape where the mesher leaves a face without triangles.

Short at this release: the model's beam network keeps the generator's arithmetic (the lengths of layer 1 differ by
2.87e-8, above the inflation lock's 1e-8); the gallery's `closed_s` (136 struts) and the chevron at its defaults
are refused as fused solids; layer 1's arc-length inverse raises `ArithmeticError` on the helical band's segments
of 3e-4 mm.

### The demonstration: a gallery of stent solids (release 1.4.8)

draws it off screen (`material_models/networks/zinc_stent_network/studies/stent_solid_gallery.py`; results in
the projects folder, `<projects>/stent_solid_model_gallery/results/`). All 20 built; 16 are fused into one solid per
connected component with no face inside a solid. What the package refused, as it should: a sweep along a segment
with a corner inside it, where a section of finite width would fold. One finding left open: a braid wire thinned to
every fourth point is refused because the sweep's auxiliary spine and its acceptance share the tolerance 1e-9 with
no margin (measured 1.02e-9 to 1.17e-9).

![Expanded and crimped](../media/docs/wiki/images/stent_gallery_hero.png)

### The parametric design table (`parametric_design_table.py`, release 1.4.9)

A solid model is driven by one table of its dimensions (author decision 2026-11-11). Version 1.4.9
adds the reader and converts the stent solids. The table is a CSV file the user edits: a header (`design`,
`generator`, optionally `base_table` for a variant) and one row per independent dimension or option with `name`,
`symbol`, `value`, `unit`, `status` (`measured`, `assumed`, `chosen`), `source` and `description`. The geometry code
reads every dimension from it; a derived dimension is computed and has no row; each run copies the table it used into
its record and hashes it.

```python
from aimms.geometry.solid_modeling import read_parametric_design_table

table = read_parametric_design_table("parametric_design_tables/gallery/plain_coil.csv")
table.length("wire_diameter")            # 0.15 (mm; a row in um or m is converted)
table.options("section_profile")         # ('circle',)
thicker = table.with_entries({"wire_diameter": 0.2})   # what an edit of the file does
table.hash(), thicker.record()["changed_rows"]         # the content's SHA-256; {'wire_diameter': '0.2'}
print(table.to_markdown())               # the table of a document, made from the file
```

A model states the rows its generator reads in a `ParametricDesignSchema`; `table.validate(schema)` refuses a row
the generator does not know, a missing row, a wrong unit, a value that is not positive, an option outside its
choices and rows that contradict each other, each message naming the file and the row. The stent tables are in
`material_models/networks/zinc_stent_network/parametric_design_tables/` and are read through
`model/stent_parametric_design.py` ([Bioresorbable zinc stents](Zinc-Stent.md)).

### Gmsh meshing steps (`gmsh_meshing.py`, release 1.4.1)

Stage C0b moved the Gmsh code that eight paths wrote for themselves here: the lattice's CAD solid
(`LatticeGeometry.solid("cad")`), the box mesh and the two library meshes (box, hexagonal prism), discrete DD's pillar,
the printed lattice's continuum (`continuum_lattice.solid_tetrahedra`) and finite element mesh
(`finite_element_mesh.tetrahedra`), and the zinc stent's crown study. Every one of their fourteen test outputs was hashed
before and after the move: identical to the bit. No model calls Gmsh's Open CASCADE interface now.

| Function | Does |
|---|---|
| `gmsh_model(name)` | a context with a new Gmsh model; Gmsh started (environment kept) if not running, the model removed and Gmsh finalized after if started here |
| `set_mesh_options(gmsh, size_max, size_min, algorithm_3d, size_from_curvature, optimize, random_seed, threads)` | the mesh options; 3D algorithms by name `"delaunay"`, `"frontal"`, `"hxt"` |
| `add_rod`, `rod_and_sphere_union(gmsh, rods, spheres, order, clip_box)` | a strut segment as a cylinder or cone; the union of segments and node spheres fused in a named order (`"given"`, `"reversed"`, `"rotated"`), optionally clipped to a box |
| `extrude_outline(gmsh, points, pieces, height)` | a closed outline of `"spline"` and `"line"` pieces made a face and extruded along z |
| `cylinder_tetrahedra(radius, height, size_min, size_max)` | a cylinder meshed in positive tetrahedra |
| `model_volume`, `read_tetrahedra`, `read_triangles`, `compact`, `swap_inverted` | exact volume; the mesh read back, renumbered to the vertices used, and oriented |

### OCP kernel (`open_cascade_python_kernel.py`, release 1.4.0)

OCP is the pip package `cadquery-ocp-novtk` 8.0.1.1.0, imported as `OCP` (the variant without VTK: `cadquery-ocp` pins vtk 9.6.2 and AIMMS pins 9.7.1). It is imported on first use.

| Function | Output |
|---|---|
| `open_cascade_python_available()` | whether OCP imports |
| `open_cascade_version()` | the Open CASCADE release it carries, for provenance (`"8.0.1"`) |
| `measure(shape, dimension, tolerance=None)` | exact volume (3), area (2) or length (1); each edge counted once. Since 1.4.4 the area and the volume are Open CASCADE's adaptive integration to 1e-12 (`tolerance` asks for less), the fixed rule kept where it is exact (a face extruded from a line or a circle). Since 1.4.2 the length is Open CASCADE's adaptive arc length to 1e-12 (the fixed Gauss rule used before was short by up to 2.4e-3 on ellipse arcs and B-splines) |
| `load_open_cascade_python()` | (1.4.2) loads Gmsh, where installed, then OCP. Any code that imports from `OCP` calls it first: on macOS arm64, with OCP's libraries loaded before Gmsh's, the first Boolean of Gmsh's Open CASCADE kernel ends the process |
| `distinct_subshapes(shape, kind)` | the distinct vertices, edges, faces, shells or solids |
| `write_step(shape, path)`, `read_step(path)` | STEP exchange; a part written here is read by `GmshSolidModel.import_shapes` for meshing; silent since 1.4.4 |
| `is_valid(shape)`, `tessellate(shape, linear_deflection, angular_deflection=0.5)` | (1.4.4) `BRepCheck_Analyzer`; the triangles of the faces, oriented outward |
| `write_iges`, `read_iges`, `write_brep`, `read_brep`, `write_stl`, `read_stl` | (1.4.4) the other exchange formats of `ImportShape` |

The stages that follow (the feature sequence as the model builder's geometry sequence, conversions, the zinc stent) are in the plan.

## Options

- `algorithm` of `mesh`: `"delaunay"` (Gmsh 3D algorithm 1) or `"frontal"` (algorithm 4).
- `order`: 1 or 2 (first- or second-order elements).

## Third-party libraries

- **OCP 8.0.1.1.0** (`cadquery-ocp-novtk`; Apache-2.0 binding, Open CASCADE LGPL-2.1-only with the OCCT exception): the Python wheel only, from the pip extra `geometry` (manifest entry `open_cascade_python`, kind `python_runtime`, optional), never linked into AIMMS C++.
- **Gmsh 4.15.2** (GPL-2.0-or-later): the Python wheel only, from the pip extra `geometry` (`backend/libraries/manifest.yaml`, kind `python_runtime`, optional). It is never linked into AIMMS C++. Open CASCADE comes with the wheel, and `gmsh_has_open_cascade()` reports whether it is there.
- NumPy.

## Tests

- `validation/tests/geometry/test_geometry_cad.py`: analytic volumes and areas, and STEP and IGES round trips. It is skipped, with the reason given, when Gmsh lacks Open CASCADE.
- `validation/tests/geometry/solid_modeling/` (1.4.2): `test_curve_base.py`, `test_analytic_curves.py` and `test_b_spline_curves.py` (NumPy and scipy only; locked references `reference/analytic_curves.json` and `reference/b_spline_curves.json`, written by the lock scripts beside them) and `test_open_cascade_python_geometry.py` (skipped, with the reason given, when OCP is not installed). Since 1.4.3: `test_surface_base.py`, `test_analytic_surfaces.py`, `test_generated_surfaces.py`, `test_b_spline_surfaces.py` and `test_curves_on_surfaces.py` (locked references `reference/analytic_surfaces.json`, `generated_surfaces.json`, `b_spline_surfaces.json`, `curves_on_surfaces.json`) and `test_open_cascade_python_surfaces.py` (agreement with `GeomLProp_SLProps`; skipped, with the reason given, when OCP is not installed). Since 1.4.4: `test_features_and_sequence.py`, `test_part_names.py`, `test_generating_features.py`, `test_modifying_features.py` (locked references `reference/generating_features.json`, `modifying_features.json`) and `test_gmsh_exchange.py`.
- `validation/tests/geometry/test_solid_modeling_features.py` (1.4.4): the plan's locked references of the feature sequence (`reference/solid_modeling_features.json`): analytic volumes and areas, a named face that keeps its name, a STEP round trip, the same part from both kernels.
- `validation/tests/geometry/test_solid_modeling_sequence.py` (1.4.5): the plan's locked references of the sequence as a document (`reference/solid_modeling_sequence.json`, four sequences): a saved, loaded and rebuilt sequence has the same hash and the same measures; with `solid_modeling/test_sequence_document.py` (the schema against the feature records, refusals named by node). The model builder's side is in `validation/tests/model_builder/` (`test_solid_model_view.py` and the contract tests).
- `validation/tests/geometry/test_solid_modeling_conversions.py` (1.4.6): the plan's locked references of the conversions (`reference/solid_modeling_conversions.json`): volumes and areas across the kernel, the tetrahedral mesh, STL, polygon data read back by VTK, the level set, the voxel grid and STEP; mesh labels equal to the feature names; a beam network equal to layer 1 at its stations. With `solid_modeling/test_conversion_to_mesh.py`, `test_conversion_to_network.py`, `test_conversion_to_level_set.py`, `test_conversion_to_files.py` and `test_part_faces.py`, each with its lock. Skipped, with the reason given, when OCP or Gmsh's Open CASCADE is not installed (the network tests need neither).
- `validation/tests/geometry/stent_generator/test_stent_curves.py` and `test_stent_solid_model.py` (1.4.7): the plan's locked references of the first user (`reference/stent_curves.json`, `reference/stent_solid_model.json`): strut lengths and curvatures of layer 1 against the generator's, the swept and fused solids, the STEP round trip and the file read by Gmsh; with the model's `validation/tests/networks/zinc_stent_network/test_stent_solid_model.py` and, in `solid_modeling/`, `test_compound_feature.py` and `test_boolean_fuzzy_tolerance.py`.
- `validation/tests/geometry/solid_modeling/test_parametric_design_table.py` (1.4.9; the standard library only): the file written and read back, the hash of the content, typed access, every message of the reader and of a schema, `with_entries`, variants by `base_table`, the record and the copies of a run, Markdown and LaTeX; `test_parametric_design_table_document.py` beside it: the document's table of one stent design equal to its file, every cited label defined, the document's equations recomputed. `validation/tests/networks/zinc_stent_network/test_stent_parametric_design.py` (1.4.9): the 32 stent tables against the dictionaries of 1.4.8 (`reference/stent_designs_of_release_1_4_8.json`), the derived dimensions, the refusals, edits of a table's text followed by the stent and (with OCP) by the solid, no dimension left in the gallery's script.
- `validation/tests/geometry/test_geometry_textile.py`: the STEP export of a yarn by `ruled_loft`.
- `validation/tests/networks/printed_lattice_ligament_network/test_lattice_generator.py` and `test_lattice_rendering.py`: these use `gmsh_has_open_cascade()` as a skip guard.

## Related pages

[Geometry](Geometry.md), [Geometry-Mesh](Geometry-Mesh.md), [Geometry-Mesh-Generation](Geometry-Mesh-Generation.md), [Geometry-IO](Geometry-IO.md), [Geometry-Textile-Generator](Geometry-Textile-Generator.md), [Third-Party-Libraries](Third-Party-Libraries.md).

### The geometry library's solids (release 1.4.10)

built through this package from its parametric design table alone ([Geometry: Library](Geometry-Library.md)). The
reader has a new kind of value for them, an area (`mm2`, `cm2`, `m2`; `table.area(name, unit="mm2")`;
`RowRule(name, "area")`): the nozzle's source gives the duct by its areas. A solid's generator states its schema,
computes its derived dimensions, builds feature sequences (`Sketch`, `Revolve`, `Extrude`, lofts and cuts) and
returns a closed form or an independent estimate of each part's volume, which the kernel's volume is held to.

Version 1.4.14 adds named rendering appearances, `geometry/appearance` ([Geometry: Appearances](Geometry-Appearances.md)): a part's look named `"nickel/brushed"` instead of a color, the metals' colors computed from published optical constants.

dimensions measured on a SOLIDWORKS part the author supplied, and adds `Part.distances_to_boundary(points)`: the
distance from points to a part's boundary on the kernel's geometry (`BRepExtrema_DistShapeShape`), not on triangles,
with which the rebuilt blade is compared with the file's display points.
