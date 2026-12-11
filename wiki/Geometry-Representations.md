# Geometry: Representations

`geometry/representations/` holds the geometric objects that models and generators share. Not all of them are meshes:

- embedded networks of typed edges, and periodic cells;
- level sets, voxel grids and tessellations;
- textile geometries and their midline networks;
- lattice geometries with their deformed and damaged solids;
- ligament sections;
- superquadric particles;
- the scene description of a run's state, for the rendered animations (1.7.1).

The first five modules date from 0.3.0. The others came with the woven composite (0.4.11, 0.4.14), the printed lattice (0.4.20), the aggregate materials (stage A1) and the visualization plan (1.7.1).

These parts of AIMMS import it:

- the engine: `aimms/engine/network/embedded_network.py` holds a `geometry.representations.EmbeddedNetwork` for its positions and edges;
- the woven composite `woven_carbon_composite_damage_network`: `midline_network`, `textile_geometry.deformed` and `embedded_network`;
- the printed lattice `printed_lattice_ligament_network`: `lattice_geometry`, `lattice_deformation` and `ligament_sections`;
- the foam model `grain_edge_foam_ligament_network`: `lattice_deformation`;
- the solvers in `solvers/deterministic/nonlinear/ligament_network/`: `lattice_deformation` and `ligament_sections`;
- the aggregate model `packed_particle_network`, whose C++ `model/particle_kernels/particle_geometry.hpp` is the twin of `particle_geometry.py`. The model's tests import the Python module.

`level_set`, `voxel_grid`, `periodic_cell` and `tessellation` are not imported by any material model at this release.

## Modules

### `embedded_network.py` (0.3.0)

- `EDGE_KINDS = ("line", "element", "tow", "fold")`:
  - `"line"`: a dislocation line, or a crack-front link;
  - `"element"`: a bar or beam;
  - `"tow"`: a textile tow;
  - `"fold"`: an origami or kirigami fold line.
- `PeriodicBox(lengths, origin, periodic)` has `minimum_image(vectors)` and `wrap(points)`.
- `EmbeddedNetwork(nodes, edges, kinds=None, node_labels=None, edge_labels=None, periodic_box=None, name, validate=True)` holds nodes `(V, 2 or 3)` and edges `(E, 2)`. Its members:
  - `edge_vectors` (minimum image with a box), `edge_lengths`, `degrees`, `incidence_matrix`, `of_kind(kind)` and `bounding_box`;
  - `from_engine(network, kinds, periodic_box)` and `to_engine(cycles, exempt_vertices)`;
  - `write(path, format)` (VTU or VTKHDF), `describe()` and `unchecked(nodes, edges)`.

### `periodic_cell.py` (0.3.0)

`PeriodicCell(lengths, origin, periodic, mesh, pairs, primary)` is an RVE box. It has `from_generated_mesh(generated)`, `volume`, `box`, `wrap`, `minimum_image`, `distance`, `n_primary`, `periodic_defect(nodal)`, `periodize(nodal)` and `images(points, layers=1)`.

### `level_set.py` (0.3.0)

A level set is negative inside. `LevelSet` has `evaluate(points)`, `inside`, `on_mesh(mesh, name)` and `volume(lower, upper, resolution=64)`.

- Exact signed distances: `Sphere(center, radius)`, `Box(lower, upper)` (exact outside the corners too), `Cylinder(base, axis, radius, height)` (capped) and `HalfSpace(point, normal)`.
- Combinations: `Union` (min), `Intersection` (max), `Difference` (max(a, -b)) and `Complement` (-a). The operators are `|`, `&`, `-` and `~`. Their zero sets are exact, but their values are bounds on the distance.

### `voxel_grid.py` (0.3.0)

`VoxelGrid(values, spacing, origin)` holds values of shape `(nx, ny, nz[, ncomp])`. Its members:

- `from_array`, `from_image_stack(images, spacing, origin, pattern="*.tif*", mode="L")` (Pillow, imported on use) and `from_level_set(level_set, lower, upper, shape)`;
- `cell_centers`, `index_of`, `sample(points, fill=nan)` and `volume_fraction(label)`;
- `to_mesh(labels)`, a hexahedral `Mesh` whose region is the voxel label.

`geometry.io.write_vti` writes a `VoxelGrid` ([Geometry-IO](Geometry-IO.md)).

### `tessellation.py` (0.3.0)

`Tessellation(seeds, orientations, cell_vertices, volumes, lengths, origin, periodic, provenance)` is what `voronoi_tessellation` returns. It has `n_grains`, `rotation_matrices`, `grain_of(points)` (the nearest seed, with minimum images) and `assign_regions(mesh, offset=1)` (labels elements by the grain of their centroid). `quaternion_to_matrix(q)` converts unit quaternions. The richer 2D and 3D tessellation of the grain models is a separate class in `geometry/generators/polycrystal_tessellation.py` ([Geometry-Generators](Geometry-Generators.md)).

### `textile_geometry.py` (0.4.11)

- `Yarn(name, family, ply, centerline, widths, heights, outline, section, up, width_axes, state)` has `frames`, `rings`, `surface`, `volume`, `length`, `arc_length` and `section_areas`.
- `TextileGeometry(yarns, box_lower, box_upper, spec, length_unit, report)` has `families`, `plies`, `yarn(name)`, `volumes`, `to_grid()` and `from_grid(grid)` (VTU and VTKHDF), and `columns()` (the payload `textile_geometry/1`).
- `deformed(geometry, midline, positions, rotations, ...)` moves the yarns with their midline network (stage W6).
- Options: `DAMAGE_STATES` (`intact`, `shell_cracked`, `softening`, `core_broken`, `bridge_ruptured`, `separated`) and `SECTION_CODES`.

### `midline_network.py` (0.4.14)

`extract_midline_network(geometry, elements_per_spacing=1, weft="resolved") -> MidlineNetwork` puts vertices at contacts, at yarn ends and at equal subdivisions. Each edge has a `role` label and carries closed-form section properties, gaps, normals, and crossing and locking angles. Vertex labels (yarn, arc, frame) map back to the solids, and face sets give the grips and electrodes. `MidlineNetwork` has `network`, `sets`, `yarn_names`, `of_role(role)`, `code(role)` and `describe()`.

- `ROLES`: `yarn_segment`, `binder_segment`, `crossover`, `ply_contact`, `hinge`, `pull_out`, `matrix_strut`.
- `WEFT_MODES`: `resolved`, or `condensed` (one warp-to-warp edge per weft segment, the legacy coupon's crossover elements).
- `FACES`: `x_min` ... `z_max`.

### `lattice_geometry.py` (0.4.20, printed-lattice stage L1)

`LatticeGeometry` holds:

- `nodes`, and `ligaments` with the integer image `shifts` of their heads;
- `centerlines` with `radii` at each point, and `node_radii`;
- the box (`lengths`, `origin`, `periodic`), and `cell`, `cell_size`, `faces` and `settings`.

Its members:

- topology and lengths: `degrees`, `coordination`, `ligament_lengths` and `chord_lengths`;
- the closed-form `solid_volume()` and `relative_density(method="closed_form")`, with the exact node-overlap correction;
- `voxel_volume(h, sampling="jittered")`, voxel integration with stratified points;
- `signed_distance_grid(h, blend)`;
- `solid(option="implicit", ...)` and `write_stl`;
- `to_embedded_network(stations_per_ligament=4, node_zones="segments")`, with edge kind `element` and the roles `ligament_segment` and `node_zone`;
- `coordinate_hash()`, `describe()` and `arrays()`.

The module also has `orient_outward`, `enclosed_volume`, `node_ball_radius`, `node_union_volume`, `half_cylinder_in_ball` and `sphere_rule`.

- `SOLID_OPTIONS`:
  - `cad`: a Gmsh OCC union, with its exact volume recorded;
  - `implicit`: capsule distance functions with a smooth minimum and scikit-image marching cubes.
- `NODE_ZONE_OPTIONS`: `segments`, `none`. `EDGE_ROLES`: `ligament_segment`, `node_zone`. `FUSE_ORDERS`: `given`, `reversed`, `rotated`.

### `lattice_deformation.py` (0.4.20, stage L8)

- `LatticeSnapshot` (schema `lattice_snapshot/1`) holds the node positions and rotations, the edge and vertex states, the failure fraction of each broken edge, edge and node fields, `VertexSeparation`s and the box gradient. It has `reference`, `rigid_motion`, `problems`, `record` and `from_record`.
- `bind_surface(geometry, network, surface, node_zone_factor=1.0) -> SurfaceBinding` binds every vertex of a generated or imported STL to a ligament, an arc and a chain bracket, or to a node blob.
- `deform_surface(binding, snapshot, blending) -> DeformedSurface` applies a smoothstep blend of rigid motions, with dual quaternions near nodes (Kavan et al. 2008). It splits broken ligaments and separated nodes and duplicates torn triangles. `DeformedSurface` has `magnified`, `to_grid`, `mesh` and `cut_away`.
- `deformed_network_grid`, `write_milestone(directory, name, surface, network_grid)` (VTKHDF) and `project_to_surface`. The quaternion helpers are `matrix_to_quaternion`, `quaternion_product`, `quaternion_to_rotation` and `dual_quaternion_blend`. `LatticePrimitives` searches the capsules.
- Options:
  - `EDGE_STATES`: intact, yielded, softening, broken;
  - `VERTEX_STATES`: intact, cracked, separated;
  - `BLENDING_OPTIONS`: `dual_quaternion_near_nodes`, `dual_quaternion`, `linear`;
  - `CUTAWAY_OPTIONS`: none, octant, half;
  - `PROJECTION_OPTIONS`: `exact_surface`, `none`;
  - `EDGE_FIELDS`, `NODE_FIELDS`.

### `ligament_sections.py` (0.4.20, stage L3)

- `LigamentSection` has the constructors `circle`, `ellipse`, `reuleaux_triangle`, `three_cusp_hypocycloid` and `polygon`, and the members `area`, `outline`, `closed_form`, `scaled_to_area` and `fiber_section(n_fibers=2000)`.
- `FiberSection` is a Delaunay fiber mesh. It integrates A, I2, I3 and I23 exactly per fiber, and gives the torsion constant and the nu = 0 shear areas by quadratic triangles.
- `AreaProfile(kind, mid_area, mean_length, material, constants, stations, areas)` has `area(s, length)`, `volume(length)` and `mid_span_area(length)`.
- Options: `SECTION_SHAPES` and `AREA_PROFILES` (`prismatic`, `jang`, `measured`). `JANG_CONSTANTS` gives the aluminum and polyurethane constants of Harb et al. 2013.

### `particle_geometry.py` (aggregate-materials stage A1)

- `Superquadric(semi_axes, exponents)` has the constructors `sphere`, `spheroid`, `ellipsoid` and `of_kind`. Its members:
  - `implicit`, `gradient`, `normal`, `hessian` and `curvatures` (principal, Gaussian and mean);
  - `radial_projection`, `surface_point(eta, omega)` and `surface_mesh(n_eta, n_omega)`;
  - the closed-form `moment(p, q, r)` (Beta functions), `volume`, `second_moment`, `mass` and `inertia_tensor`.
- `AffineMap(center, gradient)` gives the deformed implicit function, normal, volume and second moment. `QuadraticMap(center, coefficients)` has `local_gradient`.
- `deformed_mesh`, `mesh_volume`, `mesh_area`, `quadratic_basis`, `beta` and `tangent_basis`.
- `SHAPE_KINDS`: `sphere`, `spheroid`, `superquadric`.

### `scene_description.py` (1.7.1, visualization plan stage V1)

What a model's scene adapter returns and the stage writer ([Geometry-IO](Geometry-IO.md), `scene_stage.py`) writes. NumPy only.

| Kind | Class | Holds |
|---|---|---|
| K1 | `Curves` | polylines (`points`, `curve_vertex_counts`), true `widths`, attributes |
| K2 | `Surface` | a polygon mesh (`points`, `face_vertex_counts`, `face_vertex_indices`), attributes |
| K3 | `Instances` | points, or copies of `prototypes` with `prototype_indices`, `orientations` (w, x, y, z) and `scales` |
| K4 | `VoxelLabels` | an integer label per voxel (`labels`, `corner`, `spacing`) |
| K5 | `Field` | a number per voxel, with its unit and class (`density` or `level_set`) |

- `Attribute(name, values, unit, interpolation, description)`: one row per point (`"vertex"`), per element (`"uniform"`) or one in all (`"constant"`); the unit is SI, `"1"` for a number without dimension.
- `SceneState(index, time, time_unit, label, meters_per_unit, items, diagnostics)`: one kept state at its true scale, in meters.
- `DisplayScheme(appearances, exaggerations, cameras, scale, notes)`: the look, kept apart from the state. An `Exaggeration(item, vector, factor, copies)` asks for display copies of an item with its points moved by multiple x factor x a vertex vector of the item; `Appearance` gives a color, an opacity, a display width and a `ColorMap` with fixed limits; `Camera` a view.
- `check_scene_state` and `check_display_scheme` raise `SceneDescriptionError`, naming the state, the item and the fault.
- `label_boundary_surface(labels)`: the faces between unlike voxels as a surface of squares, with the labels on the two sides; `exaggerated_points(item, exaggeration, multiple)`.

The woven model keeps its own coupon `embedded_network.py` under the promotion rule; it was not moved in 0.3.0.

**Since 1.7.2 (stage V2)** a `Field` has a sparse form: `voxels` (rows of three integers) with one value each, and a
`background` for the voxels not listed. A level set (`field_class="level_set"`, the signed distance to a closed surface)
states its band's half width as its background; `"values"` is the class of anything else a reader samples (the
distance to an open surface). `volume` groups fields into one volume of the stage, `level` places a field in a nest of
lattices (each dividing the one before from the same corner), and `metadata` goes into the file.
`SceneState.display_items` are fields derived for display, each with its `exaggeration_factor`, written into the
display layer only. `VoxelLabels` gained `background` and `metadata`. `check_scene_state` checks all of it.

## Third-party libraries

- NumPy and SciPy, which are required.
- Pillow, used only by `VoxelGrid.from_image_stack`.
- **scikit-image** (optional), for the marching cubes of `LatticeGeometry.solid("implicit")`.
- **Gmsh** with OCC (optional, Python only), for `solid("cad")`.
- h5py, for the VTKHDF output.

The manifest entries are in `backend/libraries/manifest.yaml`.

## Tests

- `validation/tests/geometry/`:
  - `test_geometry_representations.py`, `test_geometry_vti.py`, `test_geometry_vtk_writers.py` and `test_geometry_voronoi.py`;
  - `test_scene_description.py` (the scene description; NumPy only);
  - `test_geometry_textile.py`;
  - `test_geometry_midline_network.py` (lock `reference/midline_network_cases.json`);
  - `test_geometry_reconstruction.py` and `test_edge_network_foam.py`.
- `validation/tests/test_embedded_network.py` tests the engine's `EmbeddedNetwork`, which holds this one.
- `validation/tests/networks/printed_lattice_ligament_network/`: `test_lattice_generator.py`, `test_ligament_sections.py`, `test_lattice_rendering.py`, `test_lattice_march.py`, `test_ligament_kernels.py` and `test_ligament_plasticity.py`.
- `validation/tests/networks/packed_particle_network/`: `test_particle_geometry.py` (lock `reference/particle_geometry_cases.json`), `test_contact.py` and `test_packing_generation.py`.
- `validation/tests/networks/woven_carbon_composite_damage_network/`: `test_textile_coupon.py` and `test_spatial_coupon.py`.

## Related pages

[Geometry](Geometry.md), [Geometry-Generators](Geometry-Generators.md), [Geometry-Lattice-Generator](Geometry-Lattice-Generator.md), [Geometry-Textile-Generator](Geometry-Textile-Generator.md), [Geometry-Packing-Generator](Geometry-Packing-Generator.md), [Geometry-IO](Geometry-IO.md), [Geometry-Mesh](Geometry-Mesh.md), [Printed-Lattices](Printed-Lattices.md), [Woven-Composite-Damage-Network](Woven-Composite-Damage-Network.md), [Aggregate-Materials](Aggregate-Materials.md), [Declaring-a-Network](Declaring-a-Network.md).
