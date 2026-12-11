# Geometry: Packing Generator

`geometry/generators/packing/` makes packings of particles: spheres, spheroids, ellipsoids and convex superquadrics in periodic boxes, walled boxes and cylinders. It is stage A2 of the aggregate-materials plan. The two growth algorithms are C++, a header-only pybind11 module `packing_kernels` built through the compiled-solver bridge. Python draws the seeds, drives the runs and measures the packings independently of the C++. Its user is the aggregate model `material_models/networks/packed_particle_network/`, whose `physics.yaml` entry `PACKING` names `geometry/generators/packing/` and whose tests generate packings with it. No `model/` module of that model imports it directly at this release. This page is written from `geometry/generators/packing/README.md` and the module docstrings.

## Python modules

### `packing_generator.py`

- `PackingSpec` has these fields:
  - `n_particles`, `domain` (a `PackingDomain`) and `method`;
  - the shape: `shape`, `aspect_ratio`, `semi_axes` and `exponents`;
  - `sizes` (a `SizeDistribution`) and `seed`;
  - for Lubachevsky-Stillinger: `growth_rate`, `pressure_limit` (default 1e7) and `max_events`;
  - for Jodrey-Tory: `cell_fraction`, `contraction`, `initial_fraction`, `rotation_step` and `max_iterations`.

  `settings()` gives the record of the choices.
- `PackingDomain(kind, extent, ends)` has the constructors `periodic_box(lengths)`, `walled_box(lengths)` and `cylinder(radius, height, ends)`, and the members `radius`, `volume` and `periodic_axes`. The lower corner is at the origin, and a cylinder's axis runs along z at (R, R).
- `SizeDistribution(kind, spread).draw(n, rng)` gives relative equal-volume diameters normalized to a mean of one.
- `unit_semi_axes(shape, aspect_ratio, semi_axes, exponents)` gives semi-axes scaled to an equal-volume diameter of one.
- `scale_for_fraction(fraction, sizes, domain)` gives the scale at which the particles fill `fraction` of the domain.
- `generate_packing(spec) -> Packing` runs the packing. It needs the compiled module.
- `Packing` holds `positions`, `diameters` (equal-volume), `orientations` (unit quaternions w, x, y, z), `semi_axes`, `packing_fraction` and `record`. Its methods are `domain` and `digest()`.

**Random streams.** One `numpy.random.SeedSequence(seed)` spawns four PCG64 streams: sizes, positions, velocities and orientations. A seed therefore fixes a packing bit for bit. The sphere and ellipsoid kernels use only +, -, *, / and sqrt, built without fused multiply-add. The superquadric kernels also use `pow`, so their packings repeat bit for bit only on one platform and math library. The final scale is the largest that has no overlap at the final positions.

### `packing_analysis.py`: independent checks in Python

| Function | What it measures |
|---|---|
| `overlap_report(packing)` | the largest pair and wall overlap and the smallest gap ratio. Spheres use center distances (`cKDTree`). Ellipsoids use the Perram-Wertheim scale maximized by `scipy.optimize`. Superquadrics use a certified lower bound from a primal (SLSQP, then the KKT system) and a dual |
| `contact_numbers(packing, tolerance=1e-6)` | the contacts per sphere |
| `bond_order_q6(packing, cutoff=1.2)` | Steinhardt's global Q6 (about 0.57 for fcc, near zero for a random packing) |
| `plane_wall_profile(packing, axis, depths, side)` | the porosity on planes parallel to a box wall (exact for spheres) |
| `cylinder_wall_profile(packing, depths, ...)` | the porosity on coaxial cylinders below the wall, on a fixed point grid |
| `neighbor_pairs`, `shape_matrices`, `perram_wertheim_scale` | helpers |
| `superquadric_gauge`, `superquadric_gauge_gradient`, `superquadric_support`, `superquadric_contact_bracket`, `is_superquadric` | helpers for superquadrics |

### `compiled_packing.py`

- `build_packing_kernels(force=False, verbose=True)` configures and builds the module for the running interpreter.
- `compiled_module()` returns the module, or raises `ImportError`. `compiled_available()` says whether it loads.
- `packing_kernels_build_directory()` gives the build folder, in the per-user cache of the bridge (`AIMMS_CACHE` overrides it). `packing_kernels_module_file()` gives the built file.

## The compiled module `packing_kernels/`

| File | Content |
|---|---|
| `packing_domain.hpp` | the periodic box, walled box and cylinder; the minimum image; the cell grid; the first contact of a quadratic gap |
| `lubachevsky_stillinger.hpp` | the event-driven compression of growing hard spheres: pair, wall and cylinder collisions, cell crossings, a thermostat and the reduced pressure every 20 N collisions, and a stop at a jammed packing |
| `ellipsoid_contact.hpp` | the Perram-Wertheim contact scale of two ellipsoids and its orientation gradients |
| `superquadric_contact.hpp` | the contact scale of two convex superquadrics (exponents in [0.1, 1.9]) as the gauge of the Minkowski sum, from closed-form support functions (Newton in `HyperDual<2>`) |
| `jodrey_tory.hpp` | the Jodrey-Tory contraction (the worst pair moved apart each step, with a turning step for non-spherical shapes) |
| `packing_bindings.cpp` | the pybind11 functions `lubachevsky_stillinger`, `jodrey_tory`, `ellipsoid_contact`, `shape_matrix`, `rotated`, `superquadric_support` and `superquadric_contact` |
| `CMakeLists.txt` | uses `aimms_find_or_fetch(pybind11)`; `hyper_dual.hpp` comes from `solvers/deterministic/nonlinear/network_equilibrium/`; `-ffp-contract=off` (MSVC: `/fp:precise`) |

The top-level CMake option is `AIMMS_BUILD_PACKING_KERNELS` (OFF by default), which `geometry/CMakeLists.txt` adds. The module is built with `default_toolchain()`, as every in-process extension module is.

## Options (named strings)

- `PACKING_METHODS`: `"lubachevsky_stillinger"` (spheres only) or `"jodrey_tory"`.
- `SHAPE_KINDS`: `"sphere"`, `"spheroid"` (`aspect_ratio`, polar over equatorial), `"ellipsoid"` (`semi_axes`) or `"superquadric"` (`semi_axes` and `exponents` in `EXPONENT_RANGE` (0.1, 1.9); Jodrey-Tory only).
- `SIZE_DISTRIBUTIONS`: `"equal"`, `"lognormal"` (the parametrization of `polycrystal_tessellation`'s log-normal sizes) or `"uniform"`.
- `DOMAIN_KINDS`: `"periodic"`, `"box"` or `"cylinder"`. `CYLINDER_ENDS`: `"walls"` or `"periodic"`.

## Limits (stage A2, from the README)

- The event-driven march moves spheres only, so ellipsoids and superquadrics are packed by Jodrey-Tory.
- The cylinder wall takes spheres only.
- Frictionless hard spheres jam no looser than about 0.60. Random loose packing (0.55) waits for deposition with friction (stage A6).

## Third-party libraries

- pybind11, through `backend/libraries/FindOrFetch.cmake`.
- NumPy and SciPy (`cKDTree`, `scipy.optimize`).

## Tests

These are in `validation/tests/networks/packed_particle_network/`:

- `test_packing_generation.py`, with the lock `reference/packing_generation_cases.json` (written by `scripts/make_packing_generation_reference.py`; cases in `packing_generation_cases.py`);
- `test_packing_observables.py` (`observables_cases.py`);
- `spheroid_milestone_cases.py`.

## Related pages

[Geometry-Generators](Geometry-Generators.md), [Geometry-Representations](Geometry-Representations.md) (the `Superquadric` particle), [Aggregate-Materials](Aggregate-Materials.md), [Compiled-Kernels](Compiled-Kernels.md), [Writing-a-Compiled-Kernel](Writing-a-Compiled-Kernel.md), [Third-Party-Libraries](Third-Party-Libraries.md).
