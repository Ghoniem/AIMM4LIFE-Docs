# Geometry: Generators

`geometry/generators/` holds the generators that make microstructures from a few named choices and a seed: Voronoi and Laguerre polycrystals, the edge network of a polycrystal, open-cell foams, printed lattices, packings of particles and woven textiles. Each generator returns a representation of [Geometry-Representations](Geometry-Representations.md), such as a `Tessellation`, `LatticeGeometry` or `TextileGeometry`, or a record of arrays. By the promotion rule a generator lives here once more than one model needs it.

These models use the generators:

- The polycrystal grain-dynamics models import `polycrystal_tessellation` and `grain_edge_network`: `polycrystal_boundary_network_vertex_dynamics`, `polycrystal_phase_field_dynamics` and `polycrystal_stochastic_lattice_dynamics`.
- The printed lattice, `printed_lattice_ligament_network`, imports `lattice`.
- The foam model, `networks/grain_edge_foam_ligament_network`, imports `foam`, `grain_edge_network` and `lattice.lattice_spec.Distribution`.
- The woven composite, `woven_carbon_composite_damage_network`, imports `textile`.
- The aggregate model, `networks/packed_particle_network`, uses `packing` according to its `physics.yaml` and its tests.
- `interfaces/internal/participants.py` imports `grain_edge_network.write_json`.

## Subpackages

| Subpackage | Page | Content |
|---|---|---|
| `foam/` | [Geometry-Foam-Generator](Geometry-Foam-Generator.md) | open-cell foams from a polycrystal's grain-edge network |
| `lattice/` | [Geometry-Lattice-Generator](Geometry-Lattice-Generator.md) | printed lattices from a cell type and distributions; centerline extraction from STL; cell-type classification |
| `packing/` | [Geometry-Packing-Generator](Geometry-Packing-Generator.md) | Lubachevsky-Stillinger and Jodrey-Tory packings (C++ `packing_kernels`) and their measures |
| `textile/` | [Geometry-Textile-Generator](Geometry-Textile-Generator.md) | woven textiles as swept yarn solids, with the interpenetration repair |

## Top-level modules

### `voronoi.py` (0.3.0; re-exported by `geometry.generators`)

- `voronoi_tessellation(n_grains, lengths=(1,1,1), origin=(0,0,0), periodic=True, seed=0, seeds=None) -> Tessellation` draws seeds uniformly in the box and one uniformly distributed rotation per grain from one PCG64 `numpy.random.Generator`. Cells are periodic (26 images) or clipped to the box, and the cell volumes sum to the box volume. The seed, the bit generator and the NumPy version are recorded in the provenance. Since 0.4.5 the cells are the zero-weight, three-dimensional case of `power_diagram`, which reproduces the earlier locked volumes to 1.1e-14.
- `uniform_rotations(n, rng)` returns `n` unit quaternions `(w, x, y, z)` that are uniform on SO(3) (Shoemake 1992), with `w >= 0`.

### `polycrystal_tessellation.py` (moved here in 0.4.5 from grain-growth stage 0)

- `power_diagram(seeds, weights, cell, boundary="periodic", margin=None, merge_tolerance=1e-9) -> Tessellation` gives the Voronoi (zero weights) or Laguerre (power) diagram in the domain `[0, cell]`, in 2D or 3D.
- `generate_tessellation(n_grains, dimension=2, cell=None, boundary="periodic", seed=0, sizes="uniform", size_spread=0.4, size_tolerance=0.01, max_iterations=50, weights=None)` gives a seeded random tessellation. With `sizes="lognormal"`, the Laguerre weights are fitted by Newton iteration on the cell measures.
- `voxel_grain_map(tessellation, shape)` gives the grain label at the center of every voxel of a regular grid.
- `Tessellation` (this module's own dataclass) holds the seeds, weights, vertices, edges, measures and edge grains. In 3D it also holds the faces, `face_edges` and `face_grains`. Its methods include `incidence_matrix()`, `cycle_matrix()` (2D, `D L = 0`), `shell_matrix()` (3D, `F G = 0`), `boundary_network()` (the engine's `EmbeddedNetwork`), `on_wall()` and `arrays()`.
- Options: `BOUNDARIES = ("periodic", "box")` and `SIZES = ("uniform", "lognormal")`.

### `grain_edge_network.py` (the payload `grain_edge_network/1`)

This module gives the triple lines of a 3D polycrystal as polylines between its quadruple points. The record has the columns `vertex_position`, `edge_vertices`, `edge_shift`, `edge_points`, `edge_point_offset`, `edge_grains` and `grain_volume`. Its attributes are the box, `periodic`, `length_unit`, `source` and others.

- `from_tessellation(tessellation, source="tessellation", ...)` gives straight edges, each with the grains of its faces.
- `from_triangulated_network(...)` gives the curved triple lines of the vertex model's 3D boundary network.
- `laguerre_of_grain_map(labels, spacing, tolerance=0.03, ...)` fits a periodic Laguerre tessellation to the centroids and volumes of a voxel grain map (the `"grown_continuum"` source). It keeps each grain's position and size, but not its exact shape.
- `grain_centroids_and_volumes`, `tessellation(grains=64, seed=1, sizes="uniform", seeds="random", ...)`, `kelvin_complex(cubic_cell=2.0)` (16 truncated octahedra) and `from_two_complex(complex_, spacing)`.
- `check(record)` checks that a record is consistent. `write_json(record, path)` and `read_json(path)` write and read the file a driver reads.
- Options: `SOURCES = ("tessellation", "relaxed_network", "grown_continuum")` and `SEEDS = ("random", "kelvin")`.

## Third-party libraries

The top-level modules use NumPy and SciPy (sparse matrices, `cKDTree`). See each subpackage page for its own libraries: scikit-image, networkx and Gmsh for `lattice/`, and pybind11 for `packing/`.

## Tests

- `validation/tests/geometry/test_geometry_voronoi.py`, with the locked reference `reference/voronoi_tessellation_seed_2026.json`.
- `validation/tests/networks/polycrystal_boundary_network_vertex_dynamics/test_polycrystal_tessellation.py`, with the locked reference `reference/tessellation_cases.npz`. Other tests in that folder also use the tessellations.
- `validation/tests/geometry/test_grain_edge_network.py`, `validation/tests/interfaces/test_grain_foam_coupling.py` and the `test_grain_edge_network.py` files of the vertex and phase-field model tests.
- `validation/tests/test_two_complex.py`.

## Related pages

[Geometry](Geometry.md), [Geometry-Representations](Geometry-Representations.md), [Polycrystal-Grain-Dynamics](Polycrystal-Grain-Dynamics.md), [Porous-Materials](Porous-Materials.md), [Printed-Lattices](Printed-Lattices.md), [Aggregate-Materials](Aggregate-Materials.md), [Woven-Composite-Damage-Network](Woven-Composite-Damage-Network.md), [Internal-Interfaces](Internal-Interfaces.md).
