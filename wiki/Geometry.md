# Geometry

Most material models are tied to a geometry: a spatially resolved cluster-dynamics march runs on a tetrahedral mesh of a specimen; a discrete dislocation dynamics simulation runs in a periodic or finite cell whose surfaces carry boundary conditions; a crack network grows in a body whose boundary is discretized by boundary elements; a woven coupon is a network of tows embedded in space; a polycrystal is a tessellation of grains. In ENNDS each application kept its own geometry. Since release 0.3.0 AIMMS collects them in one module, `geometry/`, so that a geometry is created once and used by several models and solvers, and so that it can enter from outside: a CAD file, a mesh from a finite-element host, an image stack.

## Subpackages

| Page | Subpackage | Description |
|---|---|---|
| [Geometry-Solid-Modeling](Geometry-Solid-Modeling.md) | `geometry/solid_modeling/` | `GmshSolidModel` over Gmsh Open CASCADE (primitives, Booleans, STEP/IGES, physical groups, meshing to `Mesh`) and the OCP kernel (Open CASCADE from Python, 1.4.0) |
| [Geometry-Fields](Geometry-Fields.md) | `geometry/fields/` | `Field` on nodes, elements or quadrature points: interpolation, projection between meshes, integration |
| [Geometry-Generators](Geometry-Generators.md) | `geometry/generators/` | overview: Voronoi and Laguerre polycrystals, grain-edge networks, and the four generator subpackages |
| [Geometry-Foam-Generator](Geometry-Foam-Generator.md) | `geometry/generators/foam/` | open-cell foams from a polycrystal's grain-edge network (`grain_edge_network/1`) |
| [Geometry-Lattice-Generator](Geometry-Lattice-Generator.md) | `geometry/generators/lattice/` | printed lattices from a cell type and distributions; centerlines from STL; cell-type classification |
| [Geometry-Packing-Generator](Geometry-Packing-Generator.md) | `geometry/generators/packing/` | Lubachevsky-Stillinger and Jodrey-Tory packings (C++ `packing_kernels`) and their measures |
| [Geometry-Textile-Generator](Geometry-Textile-Generator.md) | `geometry/generators/textile/` | woven textiles as swept yarn solids, with the constant-area interpenetration repair |
| [Geometry-IO](Geometry-IO.md) | `geometry/io/` | readers and writers: Gmsh, VTK (VTU, VTI, VTKHDF, legacy), MFEM, ABAQUS, COMSOL, STL, MoDELib |
| [Geometry-Mesh](Geometry-Mesh.md) | `geometry/mesh/` | overview: `Mesh`, `TetrahedralMesh`, the ten-node tetrahedra and quadrature |
| [Geometry-Mesh-Generation](Geometry-Mesh-Generation.md) | `geometry/mesh/generation/` | Gmsh box meshes with periodic faces and the periodic vertex pairing |
| [Geometry-Library](Geometry-Library.md) | `geometry/library/` | the geometry library (1.4.10): the stored meshes and four parametric solids (a converging-diverging nozzle, a cylindrical leading edge and the Allison C3X vane from public NASA sources; since 1.4.11 a film-cooled turbine blade rebuilt from the dimensions of a solid model the author supplied; since 1.4.12 a heat-pipe-cooled hypersonic leading edge and a cruise missile rebuilt from measurements of files the author supplied), each driven by its parametric design table |
| [Geometry-Mesh-Library](Geometry-Mesh-Library.md) | `geometry/library/meshes/` | tracked meshes: the zirconium 200 nm cube (`zirconium/cube_200nm`) and the zircaloy meshes (`zircaloy/...`) |
| [Geometry-Representations](Geometry-Representations.md) | `geometry/representations/` | embedded networks, periodic cells, level sets, voxel grids, tessellations, textile and lattice geometries, ligament sections, superquadric particles |

## Layout

| Subpackage | Content |
|---|---|
| `geometry/mesh/` | `Mesh` (nodes, element blocks, labels, order, quadrature), `TetrahedralMesh` and `box_mesh`, the ten-node tetrahedra (`lagrange_tetrahedra.py`), Gmsh generation (`generation/`), the mesh library (`library/`) |
| `geometry/io/` | readers and writers: Gmsh `.msh` 2.2 and 4.1, VTK legacy, VTU, VTKHDF, MFEM, ABAQUS `.inp`, COMSOL `.mphtxt`, STL, MoDELib `evl` and `aLoops`; Exodus II, ANSYS `.cdb` and image-stack meshing as stubs |
| `geometry/fields/` | `Field`: values on nodes, elements or quadrature points; interpolation, projection between meshes, integration |
| `geometry/representations/` | embedded networks, periodic cells, level sets, voxel grids, tessellations, textile geometries and midline networks, lattice geometries and their deformed solids, ligament sections, superquadric particles |
| `geometry/generators/` | Voronoi polycrystals with seeded uniform orientations; power diagrams; grain-edge networks; foams (`foam/`), printed lattices (`lattice/`), particle packings (`packing/`), woven textiles (`textile/`) |
| `geometry/solid_modeling/` | Gmsh Open CASCADE (primitives, Booleans, STEP/IGES, named physical groups, meshing to `Mesh`) and OCP, the modeling kernel of the solid modeling plan (1.4) |
| `geometry/gmsh_session.py` | the one way to start Gmsh |
| `geometry/registry.py` | `REPRESENTATIONS`, `READERS`, `WRITERS`, `EXCHANGE_FORMATS`, `MESH_LIBRARY` |

**Rules.** Nothing in `geometry/` imports the engine, the solvers or a material model at import time. The engine imports `geometry.mesh` and `geometry.representations`, and `solvers/deterministic/pde/quadratic_tetrahedra` imports `geometry.mesh`, so cycles are impossible. `import geometry` loads nothing (PEP 562) and works without PyVista, VTK, Gmsh or Matplotlib. The module is Python, with one exception: the packing generators' C++ module `packing_kernels` (`geometry/generators/packing/packing_kernels/`, CMake option `AIMMS_BUILD_PACKING_KERNELS`), a pybind11 extension built through the compiled-solver bridge. Gmsh is never linked into C++.

## The mesh object

`geometry.mesh.Mesh` is the mesh the solvers and the spatially resolved formulations bind to:

- nodes, an (N, 3) float64 array;
- element blocks by cell type (`tetra`, `tetra10`, `triangle`, `triangle6`, `line`, `line3`, `vertex`, `quad`, `hexahedron`, `wedge`; VTK node order) with int64 connectivity;
- labels: `regions` per element, `entities`, `physical_names`, `boundary_labels()`;
- `order`, and a quadrature rule per cell type;
- operations: `quadratic()`, `linear()`, `refined()`, `boundary_faces()`, `mapped(F, X0)`, `quality()`;
- views and conversions: `from_tetrahedral_mesh` / `tetrahedral_mesh()` (the engine's first-order view), `to_meshio` / `from_meshio`, `read` / `write`.

| Module | Content | Origin |
|---|---|---|
| `mesh.py` | `Mesh` | new in 0.3.0 |
| `tetrahedral_mesh.py` | `TetrahedralMesh` (the engine's first-order view) and `box_mesh` (Kuhn triangulation) | ENNDS `formulation/finite_element_space.py`, moved verbatim |
| `lagrange_tetrahedra.py` | the ten-node order `EDGES`, `FACES`; `tetrahedral_quadrature` (`four_point`, `fourteen_point`), `shape_functions`, `shape_gradients_barycentric`, `quadratic_connectivity` | the same, moved verbatim; `quadratic_connectivity` factored out of `QuadraticTetrahedralSpace` with the same arithmetic |
| `generation/` | `generate_box_mesh` (Gmsh box meshes with periodic faces), `periodic_vertex_pairs`, `write_gmsh` | ENNDS `solver/mesh_generation`, moved |

The quadratic space and its CSR assembly stay with the solvers (`solvers/deterministic/pde/quadratic_tetrahedra/`, [Finite-Elements](Finite-Elements.md)). The engine modules `aimms/engine/formulation/finite_element_space.py` and `aimms/engine/solver/mesh_generation/` re-export every moved name for engine synchronization; models import `geometry.*`.

### The mesh library

`geometry/library/meshes/` holds meshes that are used by more than one study and are tracked in git:

| Name | Files | Content |
|---|---|---|
| `zirconium/cube_200nm` | `cube_200nm.msh`, `polycrystal.txt`, `case.json` | DisloCluster's 200 nm cube of the zirconium SP–DET march: 6,762 vertices, 31,481 first-order tetrahedra in unit coordinates, mapped by `polycrystal.txt`'s deformation gradient to Burgers-vector units; 47,828 nodes in the ten-node space |

`geometry.registry.mesh_path("zirconium/cube_200nm")` locates it. `polycrystal.txt` names the zirconium material file by a relative path (MoDELib's case format needs one); the registry records that reference and a test checks that it resolves.

The plan names a second zirconium mesh, the 500 nm hexagonal prism (90,617 MoDELib nodes). It is in neither AIMMS nor the ENNDS export, and no recipe for it is recorded, so it is not registered. It can be added when the file or its exact recipe is recovered.

## Readers and writers

`geometry.io.read_mesh(path)` and `write_mesh(path, mesh)` choose the format from the extension; `READERS` and `WRITERS` list them.

| Module | Format | Notes |
|---|---|---|
| `gmsh_msh.py` | Gmsh ASCII 2.2 and 4.1 | `read_msh` / `write_msh`: all element types, physical names, regions and entities; exact round trip. `read_gmsh` is the ENNDS tetrahedra reader (moved verbatim); `read_msh_tetrahedra` is DisloCluster's drawing reader |
| `vtu.py` | VTK XML `.vtu` | pure NumPy; ASCII or base64 binary; meshes with node, element and quadrature-point fields, embedded networks, dislocation line configurations |
| `vti.py` | VTK XML image data `.vti` (since 0.4.12) | pure NumPy; the cell arrays of a voxel grid, for example a grain map (`labels`) to open in ParaView; `write_vti` / `read_vti` |
| `vtkhdf.py` | VTKHDF 1.0 | needs h5py (the pip extra `exchange`); a clear `ImportError` without it |
| `vtk_legacy.py` | legacy `.vtk` ASCII | FIELD data arrays |
| `unstructured_grid.py` | (in memory) | the layout the three VTK writers share; `line_configuration` for dislocation loops with Burgers vectors |
| `mfem_mesh.py` | MFEM mesh v1.0 | first order |
| `abaqus_inp.py` | ABAQUS `.inp` | C3D4, C3D10, ...; boundary labels as element surfaces; names as alias sets |
| `comsol_mphtxt.py` | COMSOL `.mphtxt` | first order |
| `stl.py` | STL ASCII and binary | the outward boundary faces of a volume mesh |
| `modelib_evl.py` | MoDELib `evl_<N>.txt`, `cdNodes.txt` | byte-identical to the retired zirconium spatial model's writers (locked files in `validation/tests/geometry/reference/modelib/` since 1.0.56) |
| `modelib_aloops.py` | MoDELib `aLoops` individual loops | byte-identical to the retired zirconium spatial model's `discrete_loops.write_microstructure` (locked `reference/modelib/aloops.txt`) |
| `unsupported_formats.py` | Exodus II, ANSYS `.cdb`, image-stack meshing | raise `NotImplementedError` saying what to use instead |

Nothing in `geometry/io` imports VTK or PyVista. ParaView and VisIt read the VTU, VTI and VTKHDF files ([Third-party libraries](Third-Party-Libraries.md), visualization policy). The MoDELib formats let a dislocation configuration be exchanged with MoDELib in both directions (file exchange only). At 0.3.0 the zirconium model files still use their own copies of the evl and aLoops writers; the `geometry/io` writers write the same bytes.

## Fields

`Field(mesh, location, values)`, with `location` one of `"node"` (P1 on `tetra`, P2 on `tetra10`), `"element"`, `"quadrature"` (element-major rows for the field's rule).

- `interpolate(points)` locates points in tetrahedra (barycentric coordinates).
- `project(to_mesh)` interpolates nodal fields and transfers element fields by a volume-weighted average: exact for nested meshes; `conservative=True` preserves the integral exactly on any pair of meshes.
- `integrate()` uses the mesh quadrature; `element_average()`; `Field.from_function`.

The field object is meant to carry the states of SP–DET, continuum DD and (planned) phase-field models, so that a field on one mesh is projected onto another by the field object rather than by each model.

## Representations

| Module | Content |
|---|---|
| `embedded_network.py` | `EmbeddedNetwork`: nodes, edges of kind `line`, `element`, `tow` or `fold`, node and edge labels, an optional `PeriodicBox` (minimum-image edge vectors); `from_engine` and `to_engine`; VTU and VTKHDF output. The engine's `aimms.engine.network.EmbeddedNetwork` holds one for its positions and edges and keeps the state-graph view (cycles, exempt vertices, checked rewrites), its API unchanged |
| `periodic_cell.py` | `PeriodicCell`: an RVE box, wrap and minimum image, periodic node pairs and primary nodes of its mesh |
| `level_set.py` | exact signed distance of `Sphere`, `Box`, `Cylinder`, `HalfSpace`; `Union`, `Intersection`, `Difference`, `Complement` |
| `voxel_grid.py` | `VoxelGrid` from arrays, image stacks (Pillow) or level sets; sampling; hexahedral `to_mesh` |
| `tessellation.py` | `Tessellation` (grains, seeds, orientations, cell volumes), `grain_of`, `assign_regions` |

The woven-composite model keeps its own coupon `embedded_network.py` (promotion rule; not moved in 0.3.0).

## Generators and solid modeling

**Voronoi polycrystals.** `geometry.generators.voronoi_tessellation(n_grains, lengths, origin, periodic, seed)`: seeds uniform in the box and orientations uniform on SO(3) (Shoemake quaternions), from one PCG64 `numpy.random.Generator`; periodic cells (26 images) or cells clipped to the box (mirror images); cell volumes sum to the box volume; the seed and bit generator are recorded in the provenance. `uniform_rotations(n, rng)`.

**Woven textiles (0.4.11).** `geometry.generators.textile`: a `TextileSpec` (yarn families with section shape, size and spacing; the architecture: plain, twill, satin, or the orthogonal, layer-to-layer and through-thickness 3D weaves; plies with angle, offset and gap; the crimp shape) and `generate_textile(spec)`, which returns a `TextileGeometry` of yarns swept along their centerlines without twist, with the overlap at every crossover measured on the drawn surfaces and repaired at constant section area (`"flatten"`) or only reported (`"report_only"`). A swept yarn encloses its section area times its centerline length exactly (each piece is a prism between miter planes). `TextileGeometry.to_grid()` writes VTU or VTKHDF and `from_grid()` reads it back; `GmshSolidModel.ruled_loft(yarn.rings())` gives a yarn's solid for STEP; `columns()` is the payload `textile_geometry/1`. Locked reference: `validation/tests/geometry/reference/textile_geometry_cases.json`.

**Midline networks (0.4.14).** `geometry.representations.extract_midline_network(geometry, elements_per_spacing, weft)` gives the `EmbeddedNetwork` of a textile geometry: vertices at the crossovers, the yarn ends and equal subdivisions between crossovers; edges whose `role` label is yarn_segment, binder_segment, crossover, ply_contact or hinge, with the section properties of `sections.section_properties` (closed forms for the ellipse and rectangle), gaps, normals, crossing and locking angles; vertex labels (yarn, arc, frame) that map back to the solids; face sets. `weft="condensed"` turns each weft segment between two warps into one warp-to-warp edge. Locked reference: `validation/tests/geometry/reference/midline_network_cases.json`.

**Solid modeling.** `geometry.solid_modeling.GmshSolidModel` (`geometry.cad.CadModel` until 1.4.0) is a context manager over one Gmsh model with the Open CASCADE kernel: `box`, `cylinder`, `sphere`; `fuse`, `cut`, `intersect`; `measure`, `bounding_box`, `boundary`, `faces_in_box`; `physical_group(dim, entities, name)`; `import_shapes` (STEP, IGES) and `export` (STEP, IGES, BREP); `mesh(element_size, order)` returns a `geometry.mesh.Mesh` whose regions and `physical_names` are the physical groups. `gmsh_has_open_cascade()` says whether the installed Gmsh has Open CASCADE.

```python
from aimms.discretization.solid_meshing import GmshSolidModel

with GmshSolidModel() as cad:
    body = cad.cut(cad.box((0, 0, 0), (1, 1, 1)), cad.sphere((0.5, 0.5, 0.5), 0.25))
    mesh = cad.mesh(element_size=0.1, order=2)      # a geometry.mesh.Mesh
```

## Gmsh

Gmsh 4.15.2 (GPL-2.0-or-later) is used only through its Python wheel (the pip extra `geometry`), imported when a mesh is generated or a CAD model built; it is never built or linked into AIMMS C++, and meshes reach the C++ solvers as files or arrays. Gmsh is started only through `geometry.gmsh_session.initialize()`, which puts back the `PATH` and `PYTHONPATH` that `gmsh.initialize` rewrites in the native environment, so that compiled solvers started later in the same process still load their libraries.

## The registry

`geometry/registry.py` lists what the module offers, for people and for the AI interface:

| Name | What it lists |
|---|---|
| `REPRESENTATIONS` | `mesh`, `tetrahedral_mesh`, `field`, `embedded_network`, `periodic_cell`, `level_set`, `voxel_grid`, `tessellation`: the class and its capabilities (dimension, periodicity, mesh order, export formats) |
| `READERS`, `WRITERS` | format to extensions, function, whether it carries fields, whether it is implemented |
| `EXCHANGE_FORMATS` | the MoDELib formats (`modelib_evl`, `modelib_aloops`, `modelib_cd_nodes`) |
| `MESH_LIBRARY` | the meshes of `geometry/library/meshes/`; `mesh_path(name)` |

`registry.describe()` returns all of it as a JSON-serializable dictionary. Importing the registry imports the geometry classes (NumPy and SciPy only), never VTK, PyVista or Gmsh.

## Who uses it

| User | What it takes from `geometry` |
|---|---|
| the engine | `geometry.mesh` (the `TetrahedralMesh` view, the ten-node order and quadrature) and `geometry.representations.EmbeddedNetwork` |
| `solvers/deterministic/pde/quadratic_tetrahedra`, `finite_elements`, `boundary_elements` | `TetrahedralMesh`, `box_mesh`; `surface_of_mesh` turns any tetrahedral mesh into a boundary surface |
| `microstructure/spatially_resolved_cluster_dynamics` | the `zircaloy/` meshes of the library through `geometry.registry.MESH_LIBRARY`, read with `geometry.io.read_gmsh` into a `geometry.mesh.TetrahedralMesh`, and `geometry.mesh.lagrange_tetrahedra` for the ten-node connectivity (`model/march_driver.py`); the inherited `zirconium/cube_200nm` in its baseline study. The zirconium spatial model it superseded (retired in 1.0.56) used `read_msh`, `geometry.mesh.Mesh` and `read_msh_tetrahedra` |
| `microstructure/discrete_DD` | `geometry.mesh.generation.generate_box_mesh` for its periodic cell, `TetrahedralMesh` and the Gmsh session for its finite-element image field |

## Planned

Items not in 0.3.0 are listed in each subfolder's `PLAN.md`: Gmsh hexahedra and surface triangles; Laguerre tessellations, lattices and image volumes (tomography); pore, void and inclusion packings, weave unit cells, printed-lattice struts and layer stacks, fold patterns, dislocation and crack seeds; fields on voxel grids and hexahedra; Exodus, ANSYS `.cdb` and image-stack readers. Geometry as a typed input port of a model (`ports.yaml`), shared by reference through `MaterialState`, belongs to the interface work ([Internal-Interfaces](Internal-Interfaces.md)).

## Tested by

`validation/tests/geometry/`: `test_geometry_mesh.py` (the `Mesh` object against the inherited space, bit for bit, locked in `reference/quadratic_space_cube_200nm.json`), `test_geometry_io_round_trips.py`, `test_geometry_io_external_files.py`, `test_geometry_vtk_writers.py` (also read by VTK's readers when VTK is importable), `test_geometry_modelib_parity.py`, `test_geometry_unsupported_formats.py`, `test_geometry_fields.py`, `test_geometry_representations.py`, `test_geometry_voronoi.py` (locked reference `reference/voronoi_tessellation_seed_2026.json`), `test_geometry_cad.py` (skipped with the reason when Gmsh lacks Open CASCADE), `test_geometry_registry.py`, `test_gmsh_session.py`. Also `validation/tests/test_mesh_generation.py` and `test_embedded_network.py`.

## Read more

- `geometry/README.md` and the README and `PLAN.md` of every subfolder.
- Plan: `docs/AIMMS_Architecture/AIMMS_Development_Plan.tex`, section "The geometry module".
- Wiki: [Finite-Elements](Finite-Elements.md), [Boundary-Elements](Boundary-Elements.md), [Spatial-Formulation](Spatial-Formulation.md), [Zircaloy-Spatial-Cluster-Dynamics](Zircaloy-Spatial-Cluster-Dynamics.md), [Zirconium-Spatial-Cluster-Dynamics](Zirconium-Spatial-Cluster-Dynamics.md) (retired), [Dislocation-Dynamics](Dislocation-Dynamics.md), [Third-Party-Libraries](Third-Party-Libraries.md), [External-Interfaces](External-Interfaces.md).
