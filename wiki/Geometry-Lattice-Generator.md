# Geometry: Lattice Generator

`geometry/generators/lattice/` makes printed lattices and reads them back. It was added in release 0.4.20 as printed-lattice plan stages L1 and L2.

- `generate_lattice(LatticeSpec)` turns a cell type, a cell size and strut-radius distributions into a `LatticeGeometry`, a centerline network with exact nodes and a radius at each centerline point ([Geometry-Representations](Geometry-Representations.md)).
- `extract_centerlines(stl)` recovers the same kind of `LatticeGeometry` from the STL surface of a printed or designed part.
- `classify_lattice` identifies which known cell type a periodic lattice is.

The package has no README of its own. Its description is in `geometry/generators/README.md` and in the module docstrings. Its user is `material_models/networks/printed_lattice_ligament_network/`: `simulation_driver.py`, `continuum_lattice.py` and `foam_energy_partition.py` in `model/`, and several studies. The foam model, `networks/grain_edge_foam_ligament_network`, uses `lattice_spec.Distribution`.

## Modules

### `lattice_spec.py`: the description (named strings and numbers)

- `LatticeSpec` has these fields:
  - `cell` (default `"kelvin"`);
  - `cells`, the repeats, or `envelope`, a closed STL to fill;
  - `cell_size` and `strut_radius`, each a value, a `Distribution` or a `RadiusField`;
  - `relative_density`, a target that is optional;
  - `perturbation`, Zhu et al.'s nodal perturbation, and `fixed_faces`;
  - `defects`, `boundary`, `finite_faces`, `seed`, `prism_height`, `seeds_per_cell`, `seed_separation` and `length_unit`.

  Its methods are `validate()` (names the first wrong field), `record()`, `mean_cell_size()` and `is_envelope()`.
- `Distribution(kind, mean, cv)` is a positive random quantity.
- `RadiusField(kind, axis, start, end, function, name)` is a radius that depends on position: a linear grading along an axis, or a named function of the strut midpoint.
- `Defects` lists the as-built defects: `missing_fraction`, `missing_rule`, `overhang_angle`, `build_axis`, `waviness_amplitude`, `waviness_wavelength` and `diameter_cv`.

### `unit_cells.py`

- `strut_cell(name, prism_height=1.0)` returns the strut table in fractional coordinates, `(S, 2, 3)`, and the cell aspect.
- `voronoi_seeds(name)` returns the seeds of a regular Voronoi-type cell.
- `COORDINATION` gives the known coordination numbers of each cell, which the tests check.

### `lattice_generator.py`

- `generate_lattice(spec) -> LatticeGeometry` builds the lattice in two ways:
  - **Strut cells** are tiled and their endpoints folded on the box. In a periodic box every strut keeps the integer image shift of its head.
  - **Voronoi-type cells** are the edges of `polycrystal_tessellation.power_diagram`. A periodic box shorter than three cells is repeated to three cells and folded back. A cell-size distribution is realized by Laguerre weights fitted to drawn cell volumes.

  Then come the perturbation, the conformal trimming to an envelope, the radii, the defects and, if a relative density is the target, one radius factor solved on the closed-form density. Each option draws from its own stream of `numpy.random.SeedSequence(seed)` (`STREAMS`), so a seed reproduces the lattice bit for bit.
- Helpers:
  - `sample(distribution, n, rng)`, `fold`, `perturb`;
  - `canonical_topology`, a topology that does not depend on round-off (used for cross-platform comparison since 0.4.35);
  - `winding_number(points, vertices, triangles)`, the generalized winding number (Jacobson et al. 2013);
  - `trim_to_envelope(nodes, ligaments, vertices, triangles)`.

### `surface_voxelization.py` (stage L2, steps 1 and 2)

- `load_surface(source)` reads an STL path, a `Mesh` with a `triangle` block, or `(vertices, triangles)`, and merges exactly equal vertices (`merge_exact`).
- `merge_vertices` merges vertices within a tolerance.
- `surface_report(vertices, triangles, self_intersection_check)` reports watertightness, orientation, self-intersections, degenerate triangles, connected pieces, the bounding box, the area and the volume.
- `self_intersections` counts crossing triangle pairs.
- `voxelize(vertices, triangles, origin, spacing, counts, option)` returns a boolean grid.
- `SurfaceDistance` gives the exact unsigned distance to the surface, with periodic images and `ridge_radius`.
- `closest_points_on_triangles` and `cut_face_triangles` are the remaining helpers.

### `centerline_extraction.py` (stage L2)

`extract_centerlines(source, settings=None, **options) -> CenterlineExtraction` runs the pipeline:

1. read and check the surface;
2. detect periodicity from cut faces;
3. voxelize at h <= d_min / 8;
4. compute the exact distance transform;
5. thin the voxels in 3D with scikit-image;
6. find junction clusters and chains;
7. prune spurs, merge, collapse degree-2 nodes and split kinks;
8. place section-centroid centerlines, with vertices at the intersection of their ligaments' axes;
9. fold onto one image of each node and ligament;
10. measure r(s), the ovality and the node zones.

`ExtractionSettings` holds every step's option, and `.record()` writes them out. `CenterlineExtraction.geometry` is a `LatticeGeometry`, and `.network()` gives its embedded network. `compare_lattices(reference, extracted, h)` gives the measures of the V10 round trip.

### `cell_classification.py` (stage L2)

`classify_lattice(lattice, candidates, max_isomorphism_nodes=2000)` returns `{"cell", "cells", "cell_size", "match", "candidates"}`. A `"congruent"` match is a translation that carries nodes and ligaments, with their image shifts, onto the generator's reference lattice. A `"graph_isomorphism"` match is a multigraph isomorphism found by networkx VF2++. The helpers are `reference_lattice`, `cell_census`, `match_nodes`, `ligament_keys` and `congruent`.

## Options (named strings)

- `CELLS`, the strut cells and the Voronoi cells:
  - `STRUT_CELLS`: `simple_cubic`, `body_centered_cubic`, `body_centered_cubic_z`, `face_centered_cubic`, `octet`, `diamond`, `triangular_prism`;
  - `REGULAR_VORONOI_CELLS`: `kelvin`, `rhombic_dodecahedron`, `weaire_phelan`;
  - `RANDOM_VORONOI_CELLS`: `voronoi`, `laguerre`.
- `DISTRIBUTIONS`: `constant`, `lognormal`, `gamma`, `normal`. `RADIUS_FIELDS`: `linear_grading`, `function`.
- `BOUNDARIES`: `periodic`, `finite`. `FINITE_FACES`: `skin`, `open`. `MISSING_RULES`: `random`, `overhang`. `AXES`: `x`, `y`, `z`.
- Extraction:
  - `SKELETONS`: `medial_thinning`, `mean_curvature`;
  - `PERIODICITIES`: `detect`, `periodic`, `finite`;
  - `CENTERLINES`: `automatic`, `smoothed`, `straight`;
  - `RADIUS_PROFILES`: `surface_distance`, `distance_transform`, `section_area`;
  - `VERTEX_POSITIONS`: `axis_intersection`, `inscribed_center`;
  - `CLASSIFICATIONS`: `cell_types`, `none`;
  - `DISTANCE_FIELDS`: `euclidean_transform`, `surface_distance`.
- Voxelization: `VOXELIZATIONS`: `automatic`, `ray_crossings`, `winding_number`. `SELF_INTERSECTION_CHECKS`: `winding_number`, `triangle_pairs`, `none`.

## Third-party libraries

- NumPy and SciPy: sparse graphs, `cKDTree`, `ndimage` and `brentq`.
- **scikit-image 0.26.0** (BSD-3-Clause, optional Python runtime in `backend/libraries/manifest.yaml`): `skimage.morphology.skeletonize` for the 3D thinning. It is imported when called.
- **networkx** (a base dependency): the graph isomorphism of the classification and of the extraction.
- The `"cad"` and `"implicit"` solids of the result belong to `LatticeGeometry` (Gmsh OCC and scikit-image marching cubes; [Geometry-Representations](Geometry-Representations.md)).

## Tests

These are in `validation/tests/networks/printed_lattice_ligament_network/`:

- `test_lattice_generator.py`, with the lock `reference/lattice_generator_cases.json` (made by `scripts/make_lattice_generator_reference.py`);
- `test_centerline_extraction.py`, with the lock `reference/centerline_round_trip.json` (made by `scripts/make_centerline_extraction_reference.py`);
- `test_lattice_rendering.py`, `test_ligament_kernels.py`, and the case modules `lattice_cases.py`, `extraction_cases.py`, `coupling_cases.py`, `march_cases.py` and `rendering_cases.py`.

Off macOS arm64 the comparisons follow `lock_platform.py`, as the author decision "The printed lattice off macOS" in `CLAUDE.md` states. `validation/tests/geometry/test_edge_network_foam.py` uses `Distribution`.

## Related pages

[Geometry-Generators](Geometry-Generators.md), [Geometry-Representations](Geometry-Representations.md), [Geometry-Foam-Generator](Geometry-Foam-Generator.md), [Geometry-IO](Geometry-IO.md), [Printed-Lattices](Printed-Lattices.md), [Theory-Printed-Lattices](Theory-Printed-Lattices.md), [Third-Party-Libraries](Third-Party-Libraries.md).
