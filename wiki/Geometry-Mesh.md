# Geometry: Mesh

`geometry/mesh/` holds the mesh object that the solvers and the spatially resolved formulations bind to: `Mesh`. It also holds the engine's first-order view `TetrahedralMesh` with the structured `box_mesh`, the ten-node tetrahedra (their node order, quadrature and shape functions), Gmsh mesh generation ([Geometry-Mesh-Generation](Geometry-Mesh-Generation.md)) and the mesh library ([Geometry-Mesh-Library](Geometry-Mesh-Library.md)). It has been filled since release 0.3.0.

These parts of AIMMS use it:

- the engine (`aimms/engine/formulation/finite_element_space.py` re-exports `TetrahedralMesh`, `box_mesh` and the `lagrange_tetrahedra` names);
- the solvers `solvers/deterministic/pde/quadratic_tetrahedra`, `finite_elements` and `boundary_elements`;
- the zircaloy spatial cluster-dynamics model (`TetrahedralMesh` and `lagrange_tetrahedra` in `model/march_driver.py`); until 1.0.56 the zirconium spatially resolved model, now retired (code at the git tag `archive/spatially-resolved-cluster-dynamics`), used `Mesh` in `model/finite_element_case.py`;
- discrete DD (`TetrahedralMesh` in `model/finite_element_image_field.py`, `generate_box_mesh` in `model/periodic_cell_mesh.py`);
- the printed lattice (`Mesh` in `model/continuum_lattice.py`);
- `model_builder/compile/components.py` (`Mesh`, `CELL_TYPES`).

## Modules

### `mesh.py`: `Mesh` (new in 0.3.0)

`Mesh(nodes, cells, regions=None, physical_names=None, entities=None, quadrature=None, provenance=None)`

- **Nodes:** `(N, 3)` float64. Two-dimensional input is padded with z = 0.
- **Cells:** element blocks by cell type, with int64 connectivity in VTK node order. The types are `vertex`, `line`, `line3`, `triangle`, `triangle6`, `quad`, `tetra`, `tetra10`, `hexahedron` and `wedge` (`CELL_TYPES`, which gives each type's dimension, node count, order, VTK id and linear and quadratic partners).
- **Labels:** `regions` holds one tag per element of every block (the Gmsh physical tag of a volume element, or the boundary label of a face element). `entities` holds the elementary tags, and `physical_names` maps a name to `(dimension, tag)`.
- **Order** and **quadrature:** a named rule per cell type. `DEFAULT_QUADRATURE` gives `four_point` for tetrahedra, `three_point` for triangles and `two_point` for lines. `simplex_quadrature(cell_type, rule)` gives the reference points and weights.

| Member | What it does |
|---|---|
| `n_nodes`, `dimension`, `order`, `volume_cell_types`, `tetra_type`, `tetrahedra`, `element_regions`, `n_elements`, `describe()` | properties and a summary |
| `same_as(other)` | the same nodes, blocks and labels, bit for bit |
| `physical_group(name)`, `region_names(dimension)` | look up labels |
| `boundary_labels()` | tag -> sorted vertex triples of the labeled boundary triangles |
| `boundary_faces()` | the faces seen once among the tetrahedra |
| `quadratic()` | the second-order mesh: a node at the midpoint of every edge |
| `linear()` | the first-order mesh: midpoint nodes dropped and vertices renumbered |
| `refined()` | the uniform refinement of first-order tetrahedra, each split into eight |
| `mapped(deformation_gradient, shift)` | every node X mapped to F (X - X0), the arithmetic of `TetrahedralMesh.mapped` |
| `jacobians()`, `element_volumes()`, `centroids()` | element geometry |
| `quadrature_rule()`, `quadrature_coordinates()`, `quadrature_weights()` | the physical quadrature points and weights |
| `quality()` | `radius_ratio` (3 r_in / R_circ), `edge_ratio` and `signed_volume` of each tetrahedron |
| `from_tetrahedral_mesh(mesh)`, `tetrahedral_mesh()` | conversion to and from the engine view |
| `to_meshio()`, `from_meshio(m, region_key=None)` | conversion to and from meshio (needs meshio) |
| `Mesh.read(path, format=None)`, `write(path, format=None, **options)` | through `geometry.io` ([Geometry-IO](Geometry-IO.md)) |

`file_provenance(path)` gives a file and its SHA-256 for `Mesh.provenance`.

### `tetrahedral_mesh.py` (moved verbatim from ENNDS `formulation/finite_element_space.py`)

- `TetrahedralMesh(vertices (n, 3), tetrahedra (m, 4), regions)` is the engine's first-order view. It has `.mapped(deformation_gradient, shift)`. Every element of one region shares its material coefficients.
- `box_mesh(lengths=(1,1,1), divisions=(2,2,2), origin=(0,0,0))` gives a structured mesh of a box: each of the nx ny nz cells is cut into six tetrahedra (the Kuhn triangulation).

### `lagrange_tetrahedra.py` (moved verbatim from the same ENNDS module)

- `EDGES` is the ten-node edge order (0,1), (1,2), (0,2), (0,3), (1,3), (2,3), which is the VTK and ABAQUS C3D10 order. `FACES` lists the faces.
- `tetrahedral_quadrature(rule="four_point")` gives the barycentric points `(q, 4)` and weights on the reference tetrahedron, whose volume is 1/6.
- `shape_functions(points)` gives `(q, 10)`: lambda_i (2 lambda_i - 1) at a vertex and 4 lambda_i lambda_j at an edge. `shape_gradients_barycentric(points)` gives `(q, 10, 4)`.
- `quadratic_connectivity(vertices, tetrahedra)` gives the ten-node connectivity with one node per unique edge. It was factored out of `QuadraticTetrahedralSpace` with the same arithmetic.

The quadratic space and its CSR assembly stay with the solvers in `solvers/deterministic/pde/quadratic_tetrahedra/` ([Finite-Elements](Finite-Elements.md)).

### Subfolders

| Folder | Page |
|---|---|
| `generation/` | [Geometry-Mesh-Generation](Geometry-Mesh-Generation.md): Gmsh box meshes with periodic faces |
| `library/` | [Geometry-Mesh-Library](Geometry-Mesh-Library.md): meshes tracked in git (zirconium `cube_200nm`) |

## Options (named strings)

- Tetrahedral quadrature: `"four_point"` (exact to degree 2: the stiffness of quadratic elements, but not their mass) and `"fourteen_point"` (Walkington, exact to degree 5: the mass of quadratic elements).
- Triangle and line rules: `"three_point"` and `"two_point"` (the defaults in `DEFAULT_QUADRATURE`).
- Cell types: the keys of `CELL_TYPES` listed above.

## Third-party libraries

NumPy and SciPy. meshio is used only by `to_meshio` and `from_meshio` (pip extra `geometry`). Gmsh is used only by `generation/`.

## Tests

- `validation/tests/geometry/test_geometry_mesh.py`: the `Mesh` object against the inherited space, bit for bit, locked in `reference/quadratic_space_cube_200nm.json`.
- `validation/tests/geometry/test_geometry_io_round_trips.py`, `test_geometry_registry.py` and `test_geometry_fields.py`.
- `validation/tests/test_finite_element_method.py`, which uses `box_mesh` through the engine re-export, and `validation/tests/solvers/deterministic/pde/test_finite_element_eigenstrain.py`.
- `validation/tests/microstructure/discrete_DD/test_eigenstrain_coupling.py`.

## Related pages

[Geometry](Geometry.md), [Geometry-Mesh-Generation](Geometry-Mesh-Generation.md), [Geometry-Mesh-Library](Geometry-Mesh-Library.md), [Geometry-IO](Geometry-IO.md), [Geometry-Fields](Geometry-Fields.md), [Finite-Elements](Finite-Elements.md), [Boundary-Elements](Boundary-Elements.md), [Spatial-Formulation](Spatial-Formulation.md), Engine-Synchronization.
