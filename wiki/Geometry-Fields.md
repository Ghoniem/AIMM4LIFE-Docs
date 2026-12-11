# Geometry: Fields

`geometry/fields/` holds the field object. A field is a set of values on the nodes, elements or quadrature points of a tetrahedral `geometry.mesh.Mesh`. You can interpolate it at points, project it onto another mesh and integrate it over the mesh. It has been filled since release 0.3.0. The field is meant to carry the states of SP-DET, continuum DD and (planned) phase-field models, so that a field on one mesh is projected onto another by the field object instead of by each model. At this release no material model, solver or `model_builder` module imports `geometry.fields`. Its users are the geometry tests and the VTK writers of `geometry/io`, which write fields as point and cell data.

## Module

`geometry/fields/field.py`. The package `__init__` re-exports `Field`, `PointLocator` and `LOCATIONS`.

### `LOCATIONS = ("node", "element", "quadrature")`

| Location | Rows | Meaning |
|---|---|---|
| `"node"` | one per mesh node | interpolated with the mesh's Lagrange basis: P1 on `tetra`, P2 on `tetra10` (the shape functions of `geometry.mesh.lagrange_tetrahedra`) |
| `"element"` | one per tetrahedron | constant on each element |
| `"quadrature"` | `m x q`, element-major | one row per quadrature point of the rule `rule` |

Values are stored as `(n, ncomp)`.

### `PointLocator(mesh, candidates=24)`

This class finds the tetrahedron that contains each point. It builds a SciPy `cKDTree` of the element centroids and the inverse Jacobian of every tetrahedron, then tests the `candidates` nearest elements.

- `barycentric(points, elements)` returns the barycentric coordinates of the points in the given elements.
- `locate(points, tolerance=1e-10)` returns the element index (-1 when the point is outside), the barycentric coordinates `(p, 4)` and the smallest coordinate of each point. For a point outside every element, the barycentric coordinates are those of the element whose smallest coordinate is largest.

### `Field(mesh, location, values, name="field", rule=None, unit="")`

| Member | What it does |
|---|---|
| `Field.from_function(mesh, function, location="node", name="field", rule=None)` | samples `function(points (p, 3)) -> (p,)` or `(p, ncomp)` at the nodes, the element centroids or the quadrature points |
| `n_components` | the number of components |
| `locator` | the field's `PointLocator` (built on first use) |
| `interpolate(points, outside="nan", tolerance=1e-10)` | the field's values at arbitrary points |
| `element_average()` | the element field of the mean over each element; exact for polynomials the quadrature integrates |
| `integrate(rule=None)` | the integral of the field over the mesh, `(ncomp,)`, by the mesh quadrature |
| `project(to_mesh, samples="fourteen_point", refine=1, conservative=False)` | the field carried onto another mesh |

**Projection.** A node field is interpolated at the target nodes. A target node outside the source mesh takes the value at its nearest source element. For an element field, each source element is sampled at the points of the rule `samples` in each of the `8**refine` children of its uniform refinement, with their physical weights. Each sample is located in the target mesh and adds weight times value to the element that contains it.

- `conservative=False` (the default) gives the volume-weighted average, sum(w v) / sum(w). Constants are preserved, and a nested refinement or coarsening is transferred exactly, integral included. On unrelated meshes the integral is preserved only to the sampling accuracy, which improves with `refine`.
- `conservative=True` gives sum(w v) / |T|. This preserves the integral exactly whenever every sample lands in the target mesh, but constants then hold only to the sampling accuracy.

A target element that no sample reaches takes the source value at its centroid.

## Options

- `location`: `"node"`, `"element"` or `"quadrature"`.
- `outside` (of `interpolate`): `"nan"` (rows of NaN for points in no element), `"raise"` (a `ValueError`) or `"nearest"` (the value at the nearest element).
- `rule` and `samples`: the tetrahedral quadrature rules `"four_point"` (exact to degree 2) and `"fourteen_point"` (exact to degree 5) of `geometry.mesh.lagrange_tetrahedra` ([Geometry-Mesh](Geometry-Mesh.md)).

## Third-party libraries

NumPy and SciPy (`scipy.spatial.cKDTree`). It needs no optional library.

## Tests

- `validation/tests/geometry/test_geometry_fields.py`: exactness against analytic integrals, and projection round trips.
- `validation/tests/geometry/test_geometry_vtk_writers.py`: fields written to VTU, VTKHDF and legacy VTK and read back.

## Related pages

[Geometry](Geometry.md), [Geometry-Mesh](Geometry-Mesh.md), [Geometry-IO](Geometry-IO.md), [Spatial-Formulation](Spatial-Formulation.md), [Finite-Elements](Finite-Elements.md).
