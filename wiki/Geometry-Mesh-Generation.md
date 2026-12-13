# Geometry: Mesh Generation

`geometry/mesh/generation/` makes unstructured first-order tetrahedral meshes of a box with Gmsh, optionally with periodic faces, and pairs the periodic vertices. In AIMMS 0.3.0 it was moved from ENNDS's `graph_state_dynamics/solver/mesh_generation`. The engine module of that name now re-exports every moved name, so the engine stays in sync with ENNDS. The result is the engine's own `TetrahedralMesh`, so nothing downstream depends on Gmsh. Its user is discrete DD: `material_models/microstructure/discrete_DD/model/periodic_cell_mesh.py` calls `generate_box_mesh` to mesh its periodic cell. The folder has no README of its own. This page is written from the module docstring of `box_mesh_generation.py` and from `geometry/mesh/README.md`.

## Module `box_mesh_generation.py`

The package `__init__` re-exports `GeneratedMesh`, `generate_box_mesh`, `gmsh_available` and `write_gmsh`; since stage R25e of the AIMMS 2 plan `periodic_vertex_pairs` is the periodic cell's (`aimms/geometry/representations/periodic_cell.py`). Gmsh is imported only when a mesh is generated.

| Name | Inputs | Output |
|---|---|---|
| `gmsh_available()` | | whether the Gmsh Python interface can be imported |
| `generate_box_mesh(lengths, element_size, *, origin=(0,0,0), periodic=(False, False, False), algorithm="delaunay", seed=0)` | box lengths, target element size, the periodic axes | a `GeneratedMesh` |
| `periodic_vertex_pairs(vertices, origin, lengths, periodic, tolerance=None)` | vertex coordinates and the box | the pairs: each vertex of an upper periodic face with the vertex one period below it |
| `write_gmsh(path, mesh)` | a `TetrahedralMesh` | a Gmsh 2.2 ASCII file (first-order tetrahedra, the region as both tags), which `read_gmsh` reads ([Geometry-IO](Geometry-IO.md)) |

### `GeneratedMesh` (dataclass)

| Field / method | Meaning |
|---|---|
| `mesh` | the `TetrahedralMesh` |
| `lengths`, `origin`, `periodic` | the box and its periodic axes |
| `periodic_pairs` | the pairs of `periodic_vertex_pairs` |
| `primary` | for every vertex, the one vertex that stands for all of its periodic copies |
| `n_primary` | the number of primary vertices: an unknown per primary vertex is a periodic field |
| `periodic_defect(nodal)` | the largest difference of a nodal field between a vertex and its primary vertex |
| `describe()` | a summary |

**Periodic faces.** Along a periodic axis, the mesh of the upper face is the translate of the mesh of the lower face (Gmsh's `setPeriodic`). Every vertex of an upper face then has a partner on the lower face one period away. A vertex on an edge or corner shared by periodic faces has a partner along each of them. `geometry.representations.PeriodicCell.from_generated_mesh` takes a `GeneratedMesh` and gives the same pairing as a representative volume element ([Geometry-Representations](Geometry-Representations.md)).

## Options (named strings)

- `algorithm`: `"delaunay"` (Gmsh's 3D algorithm 1) or `"frontal"` (algorithm 4). Any other value raises `ValueError`.

`seed` sets Gmsh's `Mesh.RandomSeed`, so that a mesh can be reproduced on one platform and Gmsh version.

## Gmsh session

Gmsh is started through `geometry.gmsh_session.initialize()`. The Gmsh 4.15 wheel's `gmsh.initialize` rewrites the native process `PATH`, and on Windows cuts it to a few entries, and sets `PYTHONPATH`, while `os.environ` keeps the old values. The wrapper puts both back, so that compiled solvers started later in the same process still load their DLLs. Its functions are `initialize(**options)` (which passes `interruptible=False` unless told otherwise) and `restore_environment(names=GUARDED)`, with `GUARDED = ("PATH", "PYTHONPATH")`.

## Third-party libraries

- **Gmsh 4.15.2** (GPL-2.0-or-later): the Python wheel only, from the pip extra `geometry` (`backend/libraries/manifest.yaml`, kind `python_runtime`, optional). It is never linked into AIMMS C++. Meshes reach C++ solvers as files or arrays.
- NumPy.

## Tests

- `validation/tests/test_mesh_generation.py`, through the engine re-export `aimms.engine.solver.mesh_generation`.
- `validation/tests/geometry/test_gmsh_session.py`: the environment is restored after `initialize`.
- `validation/tests/geometry/test_geometry_io_round_trips.py` and `test_geometry_registry.py`.

## Related pages

[Geometry-Mesh](Geometry-Mesh.md), [Geometry-Mesh-Library](Geometry-Mesh-Library.md), [Geometry-Solid-Modeling](Geometry-Solid-Modeling.md), [Geometry-IO](Geometry-IO.md), [Dislocation-Dynamics](Dislocation-Dynamics.md), Engine-Synchronization, [Third-Party-Libraries](Third-Party-Libraries.md).
