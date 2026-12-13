# Geometry: Mesh Library

`geometry/library/meshes/` holds meshes that are tracked in git because more than one study uses them, together with the case files that describe them. They are registered in `geometry.registry.MESH_LIBRARY`, and `geometry.registry.mesh_path(name)` locates their files. The library holds `zirconium/cube_200nm`, DisloCluster's 200 nm cube of the zirconium SP-DET march (moved in 0.3.0 from the zirconium model's `geometry/` folder), and since 1.0.24 the zircaloy family, `zircaloy/unit_cube/edge_{4,8,16}` and `zircaloy/crystal_1um/edge_{5,10,20}` (the section `zircaloy/` below).

Its users:

- `material_models/microstructure/spatially_resolved_cluster_dynamics/`. Its march reads the `zircaloy/` meshes (below). Its study `studies/baseline_inherited_cube_200nm.py` reduces reruns of the inherited march on `zirconium/cube_200nm` and compares them with the locked record `validation/tests/microstructure/spatially_resolved_cluster_dynamics/reference/inherited_spatial_march_cube_200nm.json`; its 200 nm single crystals are sized to this cube's node count.
- The geometry tests (`validation/tests/geometry/`, below).
- Until 1.0.56, the zirconium spatial model, `material_models/microstructure/spatially_resolved_cluster_dynamics/zirconium/` (retired; code at the git tag `archive/spatially-resolved-cluster-dynamics`). Its `model/application_paths.py` set `GEOMETRY_DIR` to `geometry/library/meshes/zirconium`, its driver's default case was `"cube_200nm"`, and its `studies/spatial_march_cube_200nm.py` read `cube_200nm/polycrystal.txt`. The mesh stays in the library as geometry.
- The model builder. A document's geometry feature `library_mesh` names a library mesh, for example `geometry("library_mesh", "zirconium/cube_200nm")`. `model_builder/compile/components.py` checks the name against `MESH_LIBRARY` and reads the mesh with `Mesh.read(mesh_path(name))`.

The zirconium folder has no README of its own; its description is in `geometry/mesh/README.md` and `geometry/registry.py`. The zircaloy folder has one, `geometry/library/meshes/zircaloy/README.md`.

## `zirconium/cube_200nm/`

| File | Content |
|---|---|
| `cube_200nm.msh` | Gmsh ASCII 2.2 (about 1.4 MB): 6,762 vertices and 31,481 first-order tetrahedra in unit coordinates (the unit cube). In the ten-node space it has 47,828 nodes (`LibraryMesh.nodes_quadratic`) |
| `polycrystal.txt` | the MoDELib-style case file. It gives the material file, `absoluteTemperature=573` K, `meshFile=cube_200nm.msh`, and the deformation gradient `F = 618.62047633776683 I` with `X0 = 0`, which maps mesh nodes X to x = F (X - X0) in Burgers-vector units. It also gives `periodicFaceIDs=` (empty: not periodic, with Dirichlet conditions on the whole surface) and the grain rotation `C2G1` (identity) |
| `case.json` | the `GEOMETRY` and `MESH` entries that generated the mesh. These come from DisloCluster's `200nmCube_Moments` case (case id `cubic_200nm_o1_cb96efc60459e506`): geometry type `"cubic"` with `size_nm` 200; the mesh with `target_elements` 15000, `lc_nm` 25, element order 1, and a boundary layer (`boundary_thickness_nm` 40, `boundary_lc_nm` 10, 5 layers across, size ratio 0.35), optimized |

`polycrystal.txt` names the zirconium material file by a relative path, `materialFile=../../../../../material_models/microstructure/mean_field_cluster_dynamics/zirconium/parameters/Zr3d_ghoniem.txt`, because MoDELib's case format needs one. The registry records this reference in `MESH_LIBRARY["zirconium/cube_200nm"].references`, and a test checks that it resolves.

To load the mesh into the engine's units:

```python
import numpy as np
from aimms.discretization.registry import mesh_path
from aimms.geometry.representations.mesh import Mesh

mesh = Mesh.read(mesh_path("zirconium/cube_200nm"))       # unit coordinates
burgers_units = mesh.mapped(deformation_gradient=618.62047633776683 * np.eye(3))
```

The factor is the one written in `polycrystal.txt`. The retired zirconium spatial model did not hard-code it: its `FiniteElementCase.read` (`model/finite_element_case.py`, at the tag) read `F` and `X0` from the case file, and `FiniteElementCase` mapped the mesh read by `read_msh` with them.

## The registry entry

`LibraryMesh(name, path, nodes_quadratic, description, files, references)`:

- `name`: `"zirconium/cube_200nm"`;
- `path`: `"library/meshes/zirconium/cube_200nm/cube_200nm.msh"`, relative to `geometry/`;
- `files`: `("case.json", "cube_200nm.msh", "polycrystal.txt")`;
- `references`: the material file above.

`geometry.registry.describe()["mesh_library"]` lists the names.

## What is not here

The plan names a second zirconium mesh: the 500 nm hexagonal prism, with 90,617 MoDELib nodes (90,616 conforming). It is in neither AIMMS nor the ENNDS export at `aimms-freeze`. `run_configuration.py` documents only the generator's option names (`GEOMETRY` type `"hexagonal"`, and the `MESH` fields of DisloCluster's `Gmsh/generate_mesh.MeshSpec`), not the parameters of that mesh, and the generator itself was not brought over. The mesh is therefore not registered. It can be added to `library/zirconium/` and to `MESH_LIBRARY` once the file or its exact recipe is recovered from DisloCluster.

## Third-party libraries

None are needed to read the mesh: `geometry.io.read_msh` and `read_gmsh` are pure NumPy. The mesh was generated with Gmsh in DisloCluster, and Gmsh is not needed to use it.

## Tests

- `validation/tests/geometry/test_geometry_mesh.py` checks the `Mesh` object and the quadratic space on this mesh against the inherited `QuadraticTetrahedralSpace`, locked in `reference/quadratic_space_cube_200nm.json`. Integer arrays and node coordinates are compared by SHA-256. Arrays computed by batched linear algebra are held to their norms to 1e-13 relative, and to the identities of the space.
- `validation/tests/geometry/test_geometry_registry.py` (`test_mesh_library`) checks that the files exist and that the ten-node count is 47,828, and that the README records the 500 nm prism as absent.
- Until 1.0.56, `validation/tests/microstructure/spatially_resolved_cluster_dynamics/zirconium/test_spatial_march.py` reran the zirconium march on this mesh against `spatial_march_cube_200nm.json` (the test is at the tag; the record is kept unchanged as the zircaloy model's `reference/inherited_spatial_march_cube_200nm.json`).

## `zircaloy/` (release 1.0.24)

The meshes of the spatially resolved cluster dynamics of zircaloy (`docs/development_plans/spatial_CD_for_zircaloy/PLAN.md`, section 4), added by step 6, the fast step. Two families, each at refinements that halve the element size, generated by `geometry/mesh/generation/zircaloy_library_meshes.py` with Gmsh 4.15.2 (a box meshed with first-order tetrahedra of one size, Delaunay, seed 0, one thread) and written in the Gmsh 2.2 ASCII format that `read_gmsh` reads. Beside each mesh, a JSON record holds the recipe, the counts and the SHA-256 of the file; `validation/tests/geometry/test_zircaloy_mesh_library.py` holds every file to its record.

| Registry name | Box | Element size | Vertices | Tetrahedra | Ten-node nodes |
|---|---|---|---|---|---|
| `zircaloy/unit_cube/edge_4` | unit cube | 1/4 | 144 | 391 | 810 |
| `zircaloy/unit_cube/edge_8` | unit cube | 1/8 | 718 | 2,783 | 4,702 |
| `zircaloy/unit_cube/edge_16` | unit cube | 1/16 | 4,072 | 19,359 | 29,333 |
| `zircaloy/crystal_1um/edge_5` | 1000 nm cube | 200 nm | 238 | 743 | 1,418 |
| `zircaloy/crystal_1um/edge_10` | 1000 nm cube | 100 nm | 1,206 | 4,980 | 8,127 |
| `zircaloy/crystal_1um/edge_20` | 1000 nm cube | 50 nm | 7,444 | 37,255 | 54,970 |

The unit cube serves the manufactured-solution benchmark of the fast step (B22). Its fourth refinement (32 elements along an edge, about 150,000 tetrahedra) is not tracked, since its file would be about 9 MB; the benchmark generates it with the same recipe when Gmsh is available. The 1 micrometer crystal, a cube of 1000 nm in nanometers with every element in region 1, serves the spatial march (B28); the march declares the grain orientation per region.

## Related pages

[Geometry-Mesh](Geometry-Mesh.md), [Geometry-IO](Geometry-IO.md), [Geometry](Geometry.md), [Zircaloy-Spatial-Cluster-Dynamics](Zircaloy-Spatial-Cluster-Dynamics.md), [Zirconium-Spatial-Cluster-Dynamics](Zirconium-Spatial-Cluster-Dynamics.md) (retired), [Theory-Zirconium-Spatial-Cluster-Dynamics](Theory-Zirconium-Spatial-Cluster-Dynamics.md), [Model-Builder](Model-Builder.md), Locked-References.

Since release 1.4.10 the meshes are one half of the geometry library, `geometry/library/`; the other half is its
parametric solids ([Geometry: Library](Geometry-Library.md)).
