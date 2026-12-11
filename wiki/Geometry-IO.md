# Geometry: IO

`geometry/io/` reads and writes meshes and geometries. It handles the Gmsh `.msh` 2.2 and 4.1 formats; the VTK formats (XML `.vtu`, image data `.vti`, VTKHDF and legacy `.vtk`); MFEM, ABAQUS `.inp`, COMSOL `.mphtxt` and STL; and MoDELib's `evl` and `aLoops` exchange files. Exodus II, ANSYS `.cdb` and image-stack meshing are stubs that raise `NotImplementedError`. It has been filled since release 0.3.0, and `vti.py` was added in 0.4.12. Nothing in `geometry/io` imports VTK or PyVista: the VTK writers are pure NumPy, except VTKHDF, which needs h5py.

These parts of AIMMS use it:

- the zircaloy spatial cluster-dynamics model (`read_gmsh` in `model/march_driver.py`, for its library meshes); until 1.0.56 the zirconium spatially resolved model, now retired (code at the git tag `archive/spatially-resolved-cluster-dynamics`), used `read_msh` in `model/finite_element_case.py` and `read_msh_tetrahedra` in `postprocessing/mesh_file_reader.py`;
- the printed lattice (`read_mesh` in `compiled_continuum_solid.py`, `write_stl` in `continuum_lattice.py`);
- the phase-field and stochastic-lattice grain models (`write_vti` for grain maps);
- the woven-composite studies (`write_vtkhdf`);
- `aimms/results/render.py` (`UnstructuredGrid`, `write_vtu`, `write_vtkhdf`; `model_builder/results/` until 2.0.7);
- `aimms/results/scene_exports.py` (`write_scene_stage`: the scene stages of the rendered animations, since 1.7.1; `model_builder/results/` until 2.0.7);
- the engine, whose `aimms/engine/formulation/finite_element_space.py` re-exports `read_gmsh`.

## Dispatch (`geometry/io/__init__.py`)

- `read_mesh(path, format=None) -> Mesh` and `write_mesh(path, mesh, format=None, **options)` choose the format from the extension, unless `format=` names it.
- `format_of(path, table=READERS)` gives the format of a path.
- `READERS` and `WRITERS` map each format name to `(extensions, function, description)`. `geometry.registry` exposes them as `FileFormat` records with `implemented` and `carries_fields` flags.

## Modules

| Module | Format | Public names | Notes |
|---|---|---|---|
| `gmsh_msh.py` | Gmsh ASCII 2.2 and 4.1 | `read_msh`, `write_msh(path, mesh, version="4.1")`, `read_gmsh`, `read_msh_tetrahedra`, `GMSH_TYPES`, `CELL_TO_GMSH`, `CELL_DIMENSION` | All element types, physical names, regions and entities, with an exact round trip. `read_gmsh` is ENNDS's first-order tetrahedra reader, moved verbatim, and returns a `TetrahedralMesh`. `read_msh_tetrahedra` is DisloCluster's drawing reader |
| `vtu.py` | VTK XML `.vtu` | `write_vtu(path, item, fields=(), encoding="binary")`, `read_vtu` | Pure NumPy. ASCII or base64 binary (uncompressed, `UInt64` headers). Writes a `Mesh` with its fields, an embedded network or an `UnstructuredGrid` |
| `vti.py` | VTK XML image data `.vti` | `write_vti(path, values, spacing, origin, name, fields, encoding="binary")`, `read_vti` | The cells of a voxel grid, such as a grain map (`labels`). It is not in the mesh tables because image data is not a mesh |
| `vtkhdf.py` | VTKHDF 1.0 `UnstructuredGrid` (`.vtkhdf`, `.hdf`) | `write_vtkhdf(path, item, fields=())`, `read_vtkhdf` | Needs h5py and gives a clear `ImportError` without it. Read by ParaView 5.10 and later, VisIt and `vtkHDFReader` |
| `vtk_legacy.py` | legacy `.vtk` ASCII, version 4.2 | `write_vtk(path, item, fields=(), title)`, `read_vtk` | Every array as `FIELD` data; floats written with `repr`, so exactly |
| `unstructured_grid.py` | (in memory) | `UnstructuredGrid` (`from_mesh`, `from_network`, `from_flat`, `equals`, `connectivity`, `n_cells`), `line_configuration`, `as_grid`, `grid_to_mesh`, `VTK_TYPES`, `EDGE_KIND_CODES` | The layout the three VTK writers share. Node fields go to point data and element fields to cell data. Quadrature fields go to cell data with `q x ncomp` components. `line_configuration` holds dislocation loops with Burgers vectors |
| `mfem_mesh.py` | MFEM mesh v1.0 | `write_mfem(path, mesh, shift_zero_attributes=True)`, `read_mfem`, `mesh_dimension` | First order only (pass `mesh.linear()`). Region 0 is written as attribute 1 unless the shift is off |
| `abaqus_inp.py` | ABAQUS `.inp` | `write_inp(path, mesh, heading)`, `read_inp`, `ABAQUS_TYPES` | C3D4, C3D10, C3D8, C3D6, S3, STRI65, S4, T3D2, T3D3. Boundary labels become element surfaces; physical names become alias sets |
| `comsol_mphtxt.py` | COMSOL `.mphtxt`, version 4 | `write_mphtxt(path, mesh, allow_zero=False)`, `read_mphtxt` | First order only. COMSOL numbers domains from 1, so region 0 needs `allow_zero` |
| `stl.py` | STL ASCII and binary | `write_stl(path, mesh, binary=False, name)`, `read_stl`, `surface_triangles` | Writes the `triangle` block or the outward boundary faces of the tetrahedra. Reading merges exactly equal vertices. A binary round trip is exact only to float32 |
| `modelib_evl.py` | MoDELib `evl_<N>.txt`, `cdNodes.txt` | `EvlConfiguration` (`read_evl`, `.write`, `.lines`, `.counts`, `.nodes`, `.empty`), `write_cd_nodes`, `read_cd_nodes`, `HEADER_FIELDS` | Keeps every record verbatim and exposes the CD block as an array. Its output is byte-identical to the retired zirconium spatial model's writers, held since 1.0.56 to the locked files in `validation/tests/geometry/reference/modelib/` (`evl_snapshot.txt`, `cdNodes.txt`), recorded from those writers before their removal |
| `modelib_aloops.py` | MoDELib `aLoops` individual loops | `LoopSet`, `write_aloops(path, plane_ids, radii_SI, sides, centers, is_vacancy)`, `read_aloops` | Byte-identical to `discrete_loops.write_microstructure` of the retired zirconium report, held since 1.0.56 to the locked file `validation/tests/geometry/reference/modelib/aloops.txt` (inputs in `inputs.json`) |
| `unsupported_formats.py` | Exodus II, ANSYS `.cdb`, image-stack meshing | (stubs) | Raise `NotImplementedError` and say what to use meanwhile: meshio with `Mesh.from_meshio`, an export to `.inp` or `.msh`, or `VoxelGrid.from_image_stack` with `VoxelGrid.to_mesh` |

## Options (named strings)

- `encoding` of `write_vtu` and `write_vti`: `"ascii"` or `"binary"`.
- `version` of `write_msh`: `"2.2"` or `"4.1"`.
- `format` of `read_mesh` and `write_mesh`: a key of `READERS` or `WRITERS`, such as `"gmsh"`, `"vtu"`, `"vtkhdf"`, `"vtk"`, `"mfem"`, `"abaqus"`, `"comsol"` or `"stl"`.

## Scene stages (`scene_stage.py`, 1.7.1; since 2.0.7 `aimms/results/scene_stage.py`, the old path an alias)

A scene stage is a run's kept states as a USD stage, for the rendered animations (visualization plan, stage V1; Version 1.7.1). `write_scene_stage(directory, states, display, metadata=None, sparse_volume_writer=None)` takes the states as `SceneState` objects ([Geometry-Representations](Geometry-Representations.md), `scene_description.py`) and writes five layers into a folder of its own:

| Layer | Holds |
|---|---|
| `scene.usda` | the root: it composes the others; the stage's unit, the time codes, and the physical time of every state (`aimms:times`, `aimms:time_unit`) |
| `geometry.usdc` | the true scale: every item of every state, nothing exaggerated |
| `fields.usda` | one `Volume` prim per field, naming the files a sparse-volume writer made (stage V2; without one the fields are left out and named) |
| `display.usda` | colors, display widths, color maps, materials, and the exaggerated copies with their factors |
| `cameras.usda` | the views |

- **A time code is a state index.** Nothing is interpolated: read a stage at integer time codes, or through `open_scene_stage`, which opens it with held interpolation (a time between two states gives the state at or before it). A plain open blends two states at a time between them, because held interpolation cannot be stored in a file.
- **Points are float32 about a local origin** (the item's translation, in double precision); the writer reports the resolution this gives (`point_resolution_m`).
- **Units:** points in the stage's unit; every attribute in SI, with the unit in its name (`opening_m`, `speed_m_per_s`) and in a table on the root prim.
- An array is written when it changes; one that never changes is written once.
- `read_scene_state(stage, index)` gives the true layer back as a `SceneState`; `scene_times(stage)` the states' times; `scene_hash(directory)` the SHA-256 of a stage's files.
- The module names no model and imports `pxr` (the `usd-core` wheel, pip extra `visualization`) only when a function is called. It is not in `READERS` or `WRITERS`: a stage is not a mesh.
- **Categorical colors (1.7.4):** an `Appearance` may carry `CategoryColors` (an integer attribute per element, a color and label a value, and ordered flags with a color, or hidden, and a width factor), written as metadata of the item in the display layer; a camera may turn about its own `turn_axis`.

## Sparse volumes (`sparse_volume/`, 1.7.2; since 2.0.7 `aimms/results/sparse_volume/`, the old path an alias)

The volumes a scene stage names: fields (K5) and grain maps (K4) as OpenVDB files, one grid a file
(visualization plan, stage V2;
default). Build it with `aimms.results.sparse_volume.build()`: the compiled-solver bridge builds OpenVDB 13.0.0, oneTBB
2022.3.0, Blosc 1.21.6 and zlib 1.3.2 into the per-user cache first (static, about two and a half minutes, once).

```python
from aimms.results import sparse_volume
sparse_volume.write_field("phi.vdb", field)          # a Field, dense or sparse; returns what the file says of it
field = sparse_volume.read_field("phi.vdb")          # back in meters, as a sparse Field
values = sparse_volume.sample_field("phi.vdb", points_m, interpolation="linear")
```

- Float grids are float32, labels Int32 and exact; the class is `level_set`, `fog_volume` or `unknown`. No VDB Points.
- **The transform is in the stage's unit** (the field's metadata `stage_meters_per_unit`, which the stage writer sets): a
  10 µm voxel is 10 in a stage in micrometers. A level set's distances are in that unit too; other values keep their SI
  unit.
- Metadata `aimms:<key>`: unit, class, level, volume, group, state, time, description and the field's own entries.
- The same field written twice is the same file (the header's random tag is replaced by one computed from the file).
- Also `write_labels`, `file_grids`, `read_grid`, `surface_level_set` (a closed mesh's level set), `refined_level` (a
  finer level where needed) and `nested_level_difference`.
- In a stage (`write_scene_stage(..., sparse_volume_writer=sparse_volume.write_item)`): one `Volume` prim a volume with
  one asset a field; a field's file is written when it changes (one file, without a state number, for a field that
  never changes); `label_volumes=True` writes a grain map as an Int32 grid too.
- `test_sparse_volume.py` (16; those that need the module skip with the reason where it is not built).

## Render and movie tiers (`scene_rendering/`, 1.7.3; since 2.0.7 `aimms/results/scene_rendering/`, the old path an alias)

The rendered animations' tiers (Version 1.7.3); renderers are external processes, never imported:

- `renderer_programs`: Blender by `AIMMS_BLENDER` (else `blender` on the path), `usdrecord` by `OPENUSD_ENV` (else
  `OPENUSD_MAMBA_ROOT/envs/openusd`), as the manifest's external programs.
- `render_view`: `render_view.usda`, the stage's root as its sublayer with one camera a view, conformed to the frame and
  turned about z; both tiers read it (Storm and Cycles agreed within 0.34 px).
- `preview_render` (Storm through `usdrecord`) and `final_render` with `blender/cycles_render.py` (Cycles; the model's
  look: surfaces, the difference of two level sets, edges and points as tubes and rods; EXR and PNG; fixed samples and
  seed).
- `frame_plan` (frame k shows state floor(k n / F); `plan_problems`) and `movie_assembly` (caption band, color bar,
  ffmpeg H.264 CRF 18 or ProRes 4444).
- Since 1.7.4 the final tier's look has `curves_as_tubes` (curves grouped by the look's categories, swept by geometry
  nodes with a sphere at every point), `points_as_spheres` and `polygon`; `frames_per_call` renders many frames in one
  Blender process, and the render view turns a camera about its `turn_axis`.
- Since 1.7.5 the look has `voxel_cutaway` (Int32 or float grids read with the `openvdb` module Blender bundles, the
  levels of a field composed on the finest lattice, nothing interpolated, a box cut away, each face in its voxel's
  label color or color map) and `surface_by_label` (a mesh's faces in the colors of an integer per face). Fixed: the
  render view applied a display scale other than 1 twice (and three times to its cameras), and the color bar was drawn
  under the scene.
- Since 1.7.6 `surface_by_label` draws polygons of any size, hides the faces whose `hidden_attribute` is nonzero (a
  broken strut's gap), takes its labels from another prim of the same faces (`label_prim`: an exaggerated copy carries
  none), colors by a color map (`coloring`) and extrudes (`solidify_units`); `curves_as_tubes` takes an
  `attributes_prim`; `instances_colored` draws a `PointInstancer` from the stage with the `pxr` Blender bundles (Blender
  5.3.0's own import keeps no instance attribute and turns by the half-precision quaternions). The stage writer refuses
  a model's metadata that would replace its own keys.
- Since 1.7.7 the render opens the stage once for the point counts and the volume files of every state
  (`render_view.point_counts_of_states`, `volume_files_of_states`; in 1.7.6 it opened a 277 MB stage once a frame, 28
  minutes before the first frame), and `make_scene_export` hashes the run files an adapter names (`run_files`).
- `validation/tests/geometry/test_scene_rendering.py` (12; the smoke of both tiers and the camera agreement opt-in,
  `AIMMS_RENDER=1`).

## Third-party libraries

- NumPy.
- **h5py** for VTKHDF only, from the pip extra `exchange` (`pyproject.toml`). It is not a base dependency.
- **usd-core** (`pxr`) for scene stages only, from the pip extra `visualization`; imported when a stage is written or read.
- **Blender** and conda-forge **openusd** (`usdrecord`): external programs run by `scene_rendering` as their own processes (1.7.3).
- **OpenVDB** 13.0.0 with **oneTBB** 2022.3.0, **Blosc** 1.21.6 and **zlib** 1.3.2, static inside the module `sparse_volume` (1.7.2), built by the compiled-solver bridge.
- meshio is not imported here. It is used by `Mesh.to_meshio` and `Mesh.from_meshio`, and the stubs point to it for Exodus and ANSYS files.
- **ParaView** is listed in `backend/libraries/manifest.yaml` as an external viewer that reads these files; AIMMS only writes them. `numpy_stl` in the manifest belongs to the fracture drawing importer. `geometry/io/stl.py` is an independent NumPy reader and writer.

## Tests

In `validation/tests/geometry/`:

- `test_scene_stage.py` (15 cases on a small scene of every kind; those that open a stage are skipped with the reason where `usd-core` is absent);
- `test_geometry_io_round_trips.py` and `test_geometry_io_external_files.py` (with the data in `reference/mfem_4.8_data`);
- `test_geometry_vtk_writers.py`, whose files are also read by VTK's readers when VTK can be imported;
- `test_geometry_vti.py`, `test_geometry_modelib_parity.py` (the MoDELib writers byte for byte against `reference/modelib/`, and every file read back) and `test_geometry_unsupported_formats.py`; `test_geometry_io_round_trips.py` also checks `read_msh_tetrahedra`, DisloCluster's mesh reader, against `read_msh` on the 200 nm cube.

Also `validation/tests/model_builder/test_results_pipeline.py`, the `test_volume_views.py` files of the phase-field and stochastic-lattice models, and the printed-lattice tests `test_centerline_extraction.py`, `test_continuum_solid.py`, `test_lattice_generator.py` and `test_lattice_rendering.py`.

## Related pages

[Geometry](Geometry.md), [Geometry-Mesh](Geometry-Mesh.md), [Geometry-Fields](Geometry-Fields.md), [Geometry-Representations](Geometry-Representations.md), [External-Interfaces](External-Interfaces.md), [Zircaloy-Spatial-Cluster-Dynamics](Zircaloy-Spatial-Cluster-Dynamics.md), [Zirconium-Spatial-Cluster-Dynamics](Zirconium-Spatial-Cluster-Dynamics.md) (retired), [Model-Builder](Model-Builder.md), [Third-Party-Libraries](Third-Party-Libraries.md).
