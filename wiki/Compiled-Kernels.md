# Compiled kernels

> **Since 2.0.9 (AIMMS 2, stage R8, the plan's `sec:migration-r8-built`)** the finite-element core is `aimms/methods/finite_elements/core/` (C++ on MFEM 4.8, option `AIMMS_BUILD_FINITE_ELEMENT_CORE`, module `finite_element_core_kernels`), and the eight MFEM solvers live beside it in `aimms/methods/finite_elements/`: `elasticity_and_diffusion` (the former `solvers/deterministic/pde/finite_elements`), `elastoplastic` (with `continuum_solid/`), `thermo_viscoplastic`, `heat_conduction` (with the coupled graph and the receding-surface kernel), `stokes_flow`, `dissolution_phase_field`, `layered_shell` and `allen_cahn` (the MFEM march of `phase_field`). The build bridge is `aimms/platform/compiled_solver_bridge/` (`python -m aimms.platform.compiled_solver_bridge build-library <name>`). The old `solvers.*` paths named on this page, `python -m aimms.platform.compiled_solver_bridge ...` among them, are shims through 2.0.x (the same objects; forwarding headers at the old C++ paths); new code names the new paths. See Version 2.0.9.

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

**Python is the executable specification. C++ is the production kernel.** New solver work is C++; Python prepares inputs, drives runs, reads output, makes figures and tests. A model keeps its physics kernels (rate equations, kinetics, force laws) and their bindings in its own `model/` folder, beside their Python counterparts, with a CMake project in the same directory, and compiles the shared solver sources of `solvers/` it needs. A test holds each kernel equal to its specification.

`solvers/compiled_solver_bridge/` (moved from the engine's `solver/compiled_solver_bridge/` in AIMMS 0.3.0; the old path is an alias) makes such a program ready on the machine at hand, without depending on where the repository lives or on which machine built it last. Every library version, URL and SHA-256 it uses comes from `backend/libraries/manifest.yaml` ([Third-party libraries](Third-Party-Libraries.md)).

## Build a model's kernel

Every model with compiled code builds it from its driver. This is the Build cell of its notebook (see [Running a simulation](Running-a-Simulation.md)):

```text
from material_models.<class>.<model>.model import simulation_driver
executables = simulation_driver.build()          # {name: path of the executable or module}
```

`build(force=False, verbose=True)` hands the model's `CompiledProgram` to `solvers.compiled_solver_bridge.ensure_built`. Under `material_models/`:

| Model | Builds | Third-party libraries | Solver sources it compiles from `solvers/` |
|---|---|---|---|
| `microstructure/mean_field_cluster_dynamics/eurofer97` | `solver` | SUNDIALS (KLU if built with it), LAPACK and OpenMP optional | `deterministic/ode/cvode` (links `aimms_cvode_driver`) |
| `microstructure/spatially_resolved_cluster_dynamics` | the Python modules `zircaloy_surrogate_kernels` and `zircaloy_march_kernels` (and `zircaloy_kinetics_kernels`, built by `model/kinetics/compiled_kinetics.py`) | pybind11, SUNDIALS, Eigen (the march), OpenMP optional | `deterministic/ode/cvode` (links `aimms_cvode_driver`), `deterministic/pde/anisotropic_reaction_diffusion` (the march) |
| `microstructure/mean_field_dislocation_density` | `creep_solver`, `viscoplasticity_solver` | SUNDIALS | none |
| `continua/polycrystal_plasticity` | `polycrystal_march`, `kinetics_evaluation`, `interface_verification`, the kernel tests, the interface libraries | none (ExaCMech and SNLS are vendored) | none |
| `microstructure/discrete_DD` | the Python module `compiled_kernels` | pybind11, Eigen, OpenMP; Kokkos when `GSD_KOKKOS_BACKENDS` names backends | `deterministic/pde/boundary_elements` |
| `networks/brittle_fracture` | the Python module `compiled_kernels` | pybind11, Eigen, OpenMP | `deterministic/pde/boundary_elements/plane`, `linear_algebra/null_space` |
| `networks/polycrystal_boundary_network_vertex_dynamics` | the Python module `vertex_dynamics_kernels` | pybind11 | `deterministic/event_driven/vertex_march` |
| `continua/polycrystal_stochastic_lattice_dynamics` | the Python module `lattice_dynamics_kernels` | pybind11, OpenMP optional | `stochastic/monte_carlo/lattice_march` |
| `transport/z_pinch_heat_flux_model` | `zpinch_solver`, `zpinch1d_solver` | SUNDIALS, OpenMP | none |

The solver library's own compiled parts build the same way, on first use: `solvers.deterministic.pde.finite_elements.build()` (MFEM, module `finite_element_kernels`), `solvers.deterministic.pde.boundary_elements.build()` (module `boundary_element_kernels`), `CompiledGillespieSolver.module()` and `CompiledTauLeapingSolver.module()` (into `~/.aimms/builds/solvers_stochastic_*`), and `solvers.deterministic.ode.cvode.build_runner()` (the shared `aimms_cvode_runner`).

By hand, for a model that needs SUNDIALS:

```bash
cmake -S model -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release
```

Each `CMakeLists.txt` finds the repository root by walking up to `backend/libraries/FindOrFetch.cmake` and calls `aimms_find_or_fetch(<library>)`, so no `-DCMAKE_PREFIX_PATH` is needed when SUNDIALS is in the per-user cache, under `AIMMS_LIBRARIES_DIR`, in a `Libraries/` folder above the repository, or named by `SUNDIALS_DIR`. The top-level `CMakeLists.txt` has one option per component (`AIMMS_BUILD_CVODE`, `AIMMS_BUILD_MFEM`, `AIMMS_BUILD_BEM`, `AIMMS_BUILD_STOCHASTIC`, `AIMMS_BUILD_DD`, `AIMMS_BUILD_VERTEX_DYNAMICS`, `AIMMS_BUILD_STOCHASTIC_LATTICE`, `AIMMS_BUILD_CABI`, `AIMMS_ENABLE_KOKKOS`, ...); CI configures and builds it with every component OFF, and the compiled solvers belong to the nightly job.

## The command line

```text
python -m aimms.platform.compiled_solver_bridge status                          # where SUNDIALS, MFEM and Kokkos are found
python -m aimms.platform.compiled_solver_bridge build-library sundials|mfem|kokkos [--backends serial,threads] [--cuda] [--toolchain clang-cl]
python -m aimms.platform.compiled_solver_bridge build <module:attribute>       # an attribute that is a CompiledProgram
```

## CompiledProgram

A `CompiledProgram` describes a CMake project and what it must produce.

```text
CompiledProgram(name, source_dir, build_dir, executables, probe={}, cmake_options=(), needs_sundials=None,
                kokkos_backends=(), needs_mfem=False, toolchain=None, libraries=())
```

| Field | Meaning |
|---|---|
| `name` | used in messages |
| `source_dir` | the directory with `CMakeLists.txt` |
| `build_dir` | the build directory |
| `executables` | the names the build must produce (empty for a Python extension module) |
| `probe` | for each executable, the arguments that make it start and exit, such as `["--help"]` or `[]`; an executable without a probe is checked for existence only |
| `cmake_options` | extra options for the configure step |
| `libraries` | the manifest names of the libraries it uses (`"sundials"`, `"mfem"`, `"kokkos"`, `"eigen"`, ...); a name not in the manifest raises `ValueError` |
| `needs_sundials`, `needs_mfem`, `kokkos_backends` | the older flags, mapped onto `libraries`; `needs_sundials` is true by default when `libraries` is empty |
| `toolchain` | a compiler other than CMake's default (for example `"clang-cl"`) |

```python
import tempfile
from pathlib import Path
from aimms.platform.compiled_solver_bridge import CompiledProgram, executable_path, stale_cache, user_cache

scratch = Path(tempfile.mkdtemp())
source, build = scratch / "model", scratch / "build"
source.mkdir()

program = CompiledProgram("example solver", source, build, ("solver",), probe={"solver": ["--help"]})
stale_cache(program)                # None: there is no CMake cache yet
executable_path(build, "solver")    # None: nothing is built yet
user_cache().name                   # '.aimms'
```

## ensure_built

```text
ensure_built(program, force=False, repository_root=None, build_libraries=True, verbose=True) -> {name: path}
```

It does four things, in order.

**1. Libraries.** For each library the program needs, the bridge looks for an install in the order of the manifest (the same order as `FindOrFetch.cmake`):

1. the library's explicit hints in the environment (`SUNDIALS_DIR`, `SUNDIALS_ROOT`, `MFEM_DIR`, `GSD_MFEM_DIR`, `KOKKOS_DIR`, `Kokkos_ROOT`, ...; for SUNDIALS also `CMAKE_PREFIX_PATH`, a conda environment and `VCPKG_ROOT`);
2. `AIMMS_LIBRARIES_DIR` (for example `backend/libraries/install/<platform>/`, git-ignored);
3. the per-user cache `~/.aimms/libraries` (`AIMMS_CACHE` moves it);
4. the legacy ENNDS cache `~/.gsd/libraries` (`GSD_CACHE`), so builds made before 0.3.0 are reused;
5. a `Libraries/` folder found by walking up from the repository (for example `D:/GitHub/Libraries`), with its `win_install`, `mac_install` and `install` sub-folders;
6. for SUNDIALS, the system prefixes (`/usr/local`, `/opt/homebrew`, `/usr`).

If none has it and `build_libraries` is true, the bridge downloads the pinned archive, checks its SHA-256 against the manifest (a mismatch deletes the archive and raises `BuildError`), and builds SUNDIALS (CVODE, CVODES, ARKODE), MFEM or Kokkos as static libraries into the per-user cache. This takes a few minutes, once per machine. Static libraries carry no runtime DLLs, which is the usual reason a binary built on one Windows machine will not start on another. The build tree goes in a short directory under the system's temporary folder, because under a long cache path the build exceeds Windows' 260-character path limit; only the install goes into the cache.

The configure step receives `-DAIMMS_ROOT=<repository>` and the resolved prefixes as hints (`CMAKE_PREFIX_PATH` and `SUNDIALS_DIR`, `MFEM_DIR`, `Kokkos_ROOT`, and the first manifest hint of any other listed library).

**2. Stale caches.** A CMake cache records the absolute source directory it was configured for. If the repository has moved, or the cache came from another machine or another compiler, the build directory is discarded and configured again. `force=True` discards it in any case.

Since 2026-11-16 (pull request #326) a build also records what it was built from: `ensure_built` writes
`aimms_build_source.json` (the source directory and the SHA-256 of the C++ and CMake sources, with the files the
CMakeLists names through `${AIMMS_ROOT}`) and rebuilds from clean when the sources differ. Every loader with a
`CompiledProgram` calls `refresh_stale_build` (with `out_of_date`) before it loads, so a module built from another
worktree (even one since deleted) or from other sources is rebuilt, never loaded in place of the current code. The test
is `validation/tests/solvers/test_compiled_solver_bridge_sources.py`.

```python
build.mkdir()
(build / "CMakeCache.txt").write_text("CMAKE_HOME_DIRECTORY:INTERNAL=/another/machine/model\n")
stale_cache(program)                # '/another/machine/model'
```

**3. Build.** CMake is configured once. `cmake --build --parallel` then runs every time, in the `Release` configuration: it does nothing when nothing changed, and rebuilds whatever sources did change.

**4. Proof.** Each executable with a probe is run once (`starts`). Existing on disk is not the same as being able to start: an executable that exits with no output and an unexpected code most likely misses a runtime library.

It returns a dictionary from executable name to path.

### When it fails

Problems that cannot be fixed automatically raise `BuildError`, with the step that failed. `BuildEnvironmentError`, a subclass, says that the machine lacks a tool or a library (CMake, a C++ compiler or Visual Studio, Ninja, clang-cl, a library that is not installed and could not be downloaded, or a system library such as LAPACK, OpenMP or KLU that CMake did not find). It is the only `BuildError` a test may turn into a skip; a compile or link error in AIMMS's own sources, an archive whose SHA-256 is not the manifest's, or a build without its executable must fail.

| Problem | Error |
|---|---|
| CMake is not on `PATH` | `BuildEnvironmentError`: install CMake 3.20 or later |
| no C++ compiler, or a library the configure did not find | `BuildEnvironmentError`, with the last lines of the failed command |
| a compile error | `BuildError`, with the last lines of the failed command |
| the build finished without an executable | `BuildError`: the name and the build directory |
| an executable does not start | `BuildError`: the path and the exit code |

## executable_path

`executable_path(build_dir, name)` returns the built executable, or `None`. It looks under `Release/`, then `Debug/`, then the build directory itself, and adds `.exe` on Windows. Models and tests use it to find a kernel without building:

```python
(build / "Release").mkdir()
executable_path(build, "solver") is None        # True: still not built
```

Tests that need a kernel skip when this returns `None` (see [Frequently asked questions](Frequently-Asked-Questions.md)).

## Other helpers

| Function | Returns |
|---|---|
| `status(repository_root=None)` | where each buildable library is found, the cache and the build type (what `status` prints) |
| `library_prefixes(name, repository_root=None)`, `sundials_prefixes(...)` | the install prefixes that hold a library, most specific first |
| `build_sundials(verbose=True)`, `build_mfem(verbose=True, cuda=False)`, `build_kokkos(backends, ...)` | the prefix in the per-user cache, building it if needed |
| `fetch_source(name)` | the extracted, SHA-256-checked source archive of a manifest library |
| `stale_cache(program)` | the source directory a cache was configured for, if it is not this program's; else `None` |
| `starts(path, arguments)` | `(started, message)` for one probe run |
| `toolchain(name)`, `add_runtime_directories(build_dir)` | a non-default compiler's environment; the runtime-library folders an extension module needs on Windows |
| `user_cache()` | the per-user directory, `~/.aimms` (`AIMMS_CACHE`); `~/.gsd` when only the legacy `GSD_CACHE` is set |
| `describe_machine()` | system, release, machine, processor, number of processors, Python version; nothing that identifies the user |

A run's provenance records the path and the SHA-256 of every executable it used (see [Observation and provenance](Observation-and-Provenance.md)).

## The `--evaluate_rhs` convention

A kernel must be comparable with its specification without integrating. Each kernel therefore evaluates one right-hand side at a given state and returns it:

| Kernel | How | Python wrapper |
|---|---|---|
| EUROFER 97 `solver` | `solver --param_file=<file> --evaluate_rhs=<state file>`; the state is a binary array of doubles, and the result is written beside it as `<state file>.rhs` | `eurofer97/model/compiled_solver_bridge.evaluate_compiled_rhs(sim, solver_config, y)` |
| `creep_solver` | `--evaluate_rhs=<state file>`; the state is text with 17 significant digits, and the rates are printed with the same precision | `mean_field_dislocation_density/model/creep_solver.evaluate_rate(parameters, temperature, state)` |
| `viscoplasticity_solver` | `--history=<file> --evaluate_rhs=<state file>` | `mean_field_dislocation_density/model/viscoplasticity_solver.evaluate_rate(params, history, state)` |
| crystal plasticity | the program `kinetics_evaluation` evaluates the slip and hardening kinetics once | `polycrystal_plasticity/model/kinetics_evaluation.py` |

The Python side is the network declared to the engine. Its right-hand side is `system.rhs(t, y)` of the [mean-field formulation](Mean-Field-Formulation.md), evaluated at the same state.

## Equal at round-off

| Model | Specification | Kernel | Agreement | Test |
|---|---|---|---|---|
| EUROFER 97 | `model/production_network.py` | `solver --evaluate_rhs` | ≤ 2.7e-15 of \|S\|\|J\| on all 2,001 components, at three states | `test_production_equations.py` |
| Dislocation-density viscoplasticity, creep | `model/network_declaration.py` | `creep_solver --evaluate_rhs` | ≤ 1e-12 relative in all five rates, at nine states | `test_dislocation_network.py` |
| Dislocation-density viscoplasticity, cyclic | `model/network_declaration.py` | `viscoplasticity_solver --evaluate_rhs` | ≤ 1e-12 in all seven rates, the stress and the glide velocity | `test_dislocation_network.py` |
| Crystal plasticity | `model/network_declaration.py`, `model/slip_kinetics.py` | `kinetics_evaluation` | round-off (the test's limit is 1e-13) | `test_kinetics_declaration.py` |

The tests are in `validation/tests/<class>/<model>/`. The kernels of the shared solvers are held the same way: the CVODE driver's C ABI on a Robertson kernel, the compiled Gillespie and tau-leaping solvers against their Python specifications, the plane boundary elements and the null-space solve against theirs ([Solvers](Solvers.md)).

Rules:

- Any change to a kernel, or to its specification, must keep its test at round-off.
- The specification must receive the same numbers as the kernel. The EUROFER 97 declaration is built from `compiled_solver_bridge.solver_parameters(sim, cfg)` (the model's own module of that name). The cyclic kernel reads its loading history from text with 12 digits, and `history_rows` gives the declaration the same numbers.
- Any change to a rate kernel or to stoichiometry ships with the conservation residual it produces.

## Read more

- Code: `solvers/compiled_solver_bridge/build.py`, `solvers/compiled_solver_bridge/README.md`, `backend/libraries/README.md`
- Tests: `validation/tests/test_simulation_support.py`, `validation/tests/test_compiled_extension_isolation.py`, `validation/tests/solvers/registry/test_compiled_bridge_generalized.py`
- A model's use: `eurofer97/model/simulation_driver.py`
- Wiki: [Writing a compiled kernel](Writing-a-Compiled-Kernel.md), [Third-party libraries](Third-Party-Libraries.md), [Installation](Installation.md), [Running a simulation](Running-a-Simulation.md), [Solvers](Solvers.md), [Observation and provenance](Observation-and-Provenance.md), [Validation and reports](Validation-and-Reports.md), [Frequently asked questions](Frequently-Asked-Questions.md), [Stiff integration](Stiff-Integration.md)
