# Writing a compiled kernel

> **Since 2.0.9 (AIMMS 2, stage R8, the plan's `sec:migration-r8-built`)** the finite-element core is `aimms/methods/finite_elements/core/` (C++ on MFEM 4.8, option `AIMMS_BUILD_FINITE_ELEMENT_CORE`, module `finite_element_core_kernels`), and the eight MFEM solvers live beside it in `aimms/methods/finite_elements/`: `elasticity_and_diffusion` (the former `solvers/deterministic/pde/finite_elements`), `elastoplastic` (with `continuum_solid/`), `thermo_viscoplastic`, `heat_conduction` (with the coupled graph and the receding-surface kernel), `stokes_flow`, `dissolution_phase_field`, `layered_shell` and `allen_cahn` (the MFEM march of `phase_field`). The build bridge is `aimms/platform/compiled_solver_bridge/` (`python -m aimms.platform.compiled_solver_bridge build-library <name>`). The old `solvers.*` paths named on this page, `python -m aimms.platform.compiled_solver_bridge ...` among them, are shims through 2.0.x (the same objects; forwarding headers at the old C++ paths); new code names the new paths. See Version 2.0.9.

> **Since 2.0.8 (AIMMS 2, stage R7, the plan's `sec:migration-r7-built`)** the methods that name no physics live in `aimms/methods/`: the graph operators (`solvers/linear_algebra/graph_*`, `thermal_network`) in `aimms/methods/graph_operators/`, `sparse_assembly`, `null_space` and `constrained_linear_system` in `aimms/methods/sparse_linear_algebra/`, `network_equilibrium` and `quasi_steady` in `aimms/methods/nonlinear/`, the dual numbers and `jacobians` in `aimms/methods/automatic_differentiation/`, the shared C++ headers in `aimms/methods/include/aimms/`, and `bdf`, `batched_bdf`, `cvode`, `ida`, `rosenbrock`, `contact_march`, `map_iteration`, `operator_split` and `event_driven` in `aimms/methods/time_integration/` (with the time-integration interface, `interface.py`). The old `solvers.*` paths named on this page are shims through 2.0.x (the same objects); new code imports `aimms.methods`. See Version 2.0.8.

Python is the executable specification of every method. C++ is the production kernel. The two must agree. This page says how a kernel is placed, built, connected to a shared solver and tested. For the kernels that exist, see [Compiled kernels](Compiled-Kernels.md).

## The rule

From the ENNDS specification (Section "Python and C++"), carried into AIMMS:

> The Python implementation of a method is its *executable specification*; the C++ implementation is the production kernel; the two are required to agree. New physics is developed in Python, passes its conservation test, and is then mirrored in C++. A method has one home: the Python module and the C++ sources for it sit in the same directory under the same name.

> An application may supply a hand-written compiled right-hand side in place of the one the engine generates from the declaration, on the condition that the two agree. The generated form is the specification; the hand-written form is an optimization tested against it.

AIMMS adds: new solver work is C++ only, and the solvers live in `solvers/`. A model keeps its physics kernels (rate equations, kinetics, force laws) and their bindings; it does not keep a time integrator, a linear solver or a march of its own when the library has one.

## Same directory, same name

The kernel sits in the model's `model/`, beside its Python counterpart. Under `material_models/`:

| Model | C++ | Python beside it |
|---|---|---|
| `microstructure/mean_field_cluster_dynamics/eurofer97` | `rate_kernels.cpp` | `rate_kernels.py`; the declaration is `production_network.py` |
| `microstructure/mean_field_dislocation_density` | `creep_solver.cpp`, `viscoplasticity_solver.cpp` | `creep_solver.py`, `viscoplasticity_solver.py`; the declaration is `network_declaration.py` |
| `continua/polycrystal_plasticity` | `kinetics_evaluation.cxx`, `polycrystal_march.cxx`, `slip_kinetics/dislocation_density_viscoplasticity.h` | `kinetics_evaluation.py`, `polycrystal_march.py`, `slip_kinetics.py`; the declaration is `network_declaration.py` |
| `microstructure/mean_field_cluster_dynamics/zirconium` | `uniform_rate_equations.cpp`, `uniform_rate_equations_core.h` | `uniform_rate_equations.py` |

By the promotion rule a kernel stays in the model until a second model needs it; then the shared part moves to `solvers/` (or to the engine), as the CVODE driver, the null-space solve and the grain-growth marches did in 0.3.0.

## Two ways to use a shared solver

**1. Through the ODE kernel C ABI.** A model with stiff rate equations hands its right-hand side to the shared CVODE driver (`solvers/deterministic/ode/cvode/`) through `solvers/include/aimms/ode_kernel_abi.h`. The model keeps the arithmetic; the driver keeps the time integration, the linear solvers and the Jacobian plumbing. EUROFER 97 is the first user.

1. Write the right-hand side as `int rhs(double t, const double* y, double* ydot, void* user_data)` (0 on success, > 0 recoverable, < 0 unrecoverable). Optionally give the Jacobian structure (`jacobian_nnz`, `jacobian_pattern`: CSC, 0-based int64 indices, sorted rows, diagonal included), its values (`jacobian_values`), a Jacobian–vector product (`jacobian_times_vector`) and the dense columns of a Woodbury border (`dense_column_count`, `dense_columns`).
2. Fill an `aimms_ode_kernel` with `aimms_ode_kernel_init(size, rhs, user_data)`, then the optional entries. The driver checks `abi_version` and `struct_size` before it reads the struct.
3. In C++: `CvodeDriver driver; driver.configure(settings); OdeKernelFormulation f(&kernel); driver.bind(f);`, write the initial state into `driver.state().data`, then `driver.advance(t)`. Link `aimms_cvode_driver` (add `${AIMMS_ROOT}/solvers/deterministic/ode/cvode` with `add_subdirectory`; it finds SUNDIALS and LAPACK through `FindOrFetch.cmake`).
4. From Python: export `const aimms_ode_kernel* <symbol>(const char* configuration)` from a shared library (`AIMMS_ODE_KERNEL_EXPORT`), give the formulation `compiled_kernel = CompiledOdeKernel(library, symbol)`, and use `CvodeSolver` (`ode.cvode`); build the runner once with `solvers.deterministic.ode.cvode.build_runner()`.

**2. By compiling the solver's sources into the model's target.** The boundary elements (`solvers/deterministic/pde/boundary_elements[/plane]`), the null-space solve (`solvers/linear_algebra/null_space`), the vertex march (`solvers/deterministic/event_driven/vertex_march`) and the lattice march (`solvers/stochastic/monte_carlo/lattice_march`) are compiled into the model's own module, reached as `${AIMMS_ROOT}/solvers/...` in its `model/CMakeLists.txt`, with the solver's directory on the include path. The march sources include the model's kernel headers (for example `flip_rates.h`), so the solver stays generic and the physics stays in the model.

A new C++ solver implements the common contract of `solvers/include/aimms/solver_contract.hpp` (`aimms::solvers::Solver`: `configure`, `bind`, `step` or `advance`, `state`, `statistics`, `capabilities`) and gets a Python class on `solvers/contract.py` listed in its package's `SOLVER_CLASSES` and in `solvers/registry.py` ([Solvers](Solvers.md)).

## CMake layout

Each model with a kernel has one CMake project, `model/CMakeLists.txt`, built into `<model>/build/` (the zirconium kernels were built by the spatially resolved model's driver from the mean-field project until that model was retired in 1.0.56; they are now built by hand, `cmake -S model -B build`). Every project sets C++17 without compiler extensions, finds the repository root by walking up, and gets every third-party library through `aimms_find_or_fetch`, never through its own `find_package` or `FetchContent` ([Third-party libraries](Third-Party-Libraries.md)):

```cmake
if(NOT AIMMS_ROOT)
  set(_aimms_dir "${CMAKE_CURRENT_SOURCE_DIR}")
  while(NOT EXISTS "${_aimms_dir}/backend/libraries/FindOrFetch.cmake")
    get_filename_component(_aimms_parent "${_aimms_dir}" DIRECTORY)
    if(_aimms_parent STREQUAL _aimms_dir)
      message(FATAL_ERROR "No backend/libraries/FindOrFetch.cmake above ${CMAKE_CURRENT_SOURCE_DIR}")
    endif()
    set(_aimms_dir "${_aimms_parent}")
  endwhile()
  set(AIMMS_ROOT "${_aimms_dir}" CACHE PATH "The AIMMS repository root")
endif()
include("${AIMMS_ROOT}/backend/libraries/FindOrFetch.cmake")

aimms_find_or_fetch(sundials REQUIRED)
aimms_find_or_fetch(openmp OPTIONAL)
target_link_libraries(solver SUNDIALS::cvode SUNDIALS::nvecserial)
```

| Model | Targets | Libraries |
|---|---|---|
| `eurofer97` | `solver` (from `stiff_ode_integration.cpp`, `sparse_jacobian.cpp`, `rate_kernels.cpp`, linked with `aimms_cvode_driver`) | SUNDIALS CVODE with the band, GMRES and dense linear solvers; KLU, LAPACK (the Woodbury preconditioner) and OpenMP when found |
| `mean_field_cluster_dynamics/zirconium` | `solver` (from `stiff_ode_integration.cpp`, `uniform_rate_equations.cpp`), `jacobian_check` | SUNDIALS CVODES and ARKODE; OpenMP when found |
| `mean_field_dislocation_density` | `creep_solver`, `viscoplasticity_solver` | SUNDIALS 7, CVODE |
| `polycrystal_plasticity` | the static library `crystal_plasticity_kernels`; `kinetics_evaluation`, `polycrystal_march`; the kernel tests; the interface libraries and `interface_verification` | none |
| `discrete_DD`, `brittle_fracture`, the two grain-growth models | a pybind11 module each (`compiled_kernels`, `vertex_dynamics_kernels`, `lattice_dynamics_kernels`) | pybind11; Eigen and OpenMP as listed on [Compiled kernels](Compiled-Kernels.md); Kokkos for DD |

The crystal-plasticity project compiles its kernel tests from the validation folder (`validation/tests/continua/polycrystal_plasticity/kernel_tests/`), so test sources stay out of the model.

## An option that evaluates one right-hand side

A kernel must be comparable with its specification without integrating. Give the executable an option that reads one state, evaluates the right-hand side once, and prints it:

| Kernel | Option |
|---|---|
| EUROFER 97 `solver` | `--evaluate_rhs=<state>` |
| `creep_solver`, `viscoplasticity_solver` | `--evaluate_rhs` |
| crystal plasticity | the program `kinetics_evaluation`, the counterpart of `--evaluate_rhs` |

The declaration must receive the same numbers as the kernel. `production_network.py` declares the EUROFER 97 right-hand side from `compiled_solver_bridge.solver_parameters(sim, cfg)` (the model's module), the coefficients the C++ receives. The cyclic kernel reads its loading history from text with 12 digits, and `history_rows` gives the declaration those numbers.

## The round-off equality test

One test per kernel holds the two implementations together. Any change to the kernel, or to the specification, must keep it at round-off.

| Kernel | Test | Agreement |
|---|---|---|
| EUROFER 97 `rate_kernels.cpp` | `test_production_equations.py` | ≤ 2.7e-15 of \|S\|\|J\| on all 2,001 components, at three states |
| `creep_solver.cpp` | `test_dislocation_network.py` | ≤ 1e-12 relative in all five rates, at nine states |
| `viscoplasticity_solver.cpp` | `test_dislocation_network.py` | ≤ 1e-12 in all seven rates, the stress and the glide velocity |
| crystal-plasticity kinetics headers | `test_kinetics_declaration.py` | slip rates equal (the test allows 1e-13); density rates to 1e-13 of the terms |
| `slip_kinetics/dislocation_density_viscoplasticity.h` | `test_kernel_equals_the_specification` in `test_dislocation_density_law.py` | 2e-11 or better |

Write the kernel in the order of the specification. Regrouping algebraically identical terms moves the last digits. The vocabulary module `material_models/classes/mechanical_properties/vocabulary/dislocation_density_kinetics.py` keeps its expression order for this reason: the dislocation-density viscoplasticity model's round-off equality with its C++ kernel depends on it.

The zirconium kernel is held differently. Its 40-equation core is not declared to the engine; it reproduces its locked trajectory bit for bit, and `jacobian_check` compares its forward-mode automatic-differentiation Jacobian with central differences ([Jacobians](Jacobians.md)).

A solver moved into `solvers/` is held to its locked reference across the move: the EUROFER 97 outputs are byte for byte the same before and after the split of the CVODE driver.

## `ensure_built` and portable builds

Do not ask the user to run CMake. The model's `simulation_driver.build()` (the notebook's Build cell) calls `solvers.compiled_solver_bridge.ensure_built(program)`, with a `CompiledProgram` that names the source directory, the build directory, the executables, a probe argument for each, and the manifest libraries it needs (`libraries=("sundials",)`, or the older `needs_sundials`). It does four things:

| Step | What it does |
|---|---|
| Libraries | finds each library from its hints, `AIMMS_LIBRARIES_DIR`, the per-user cache `~/.aimms/libraries` (`AIMMS_CACHE`), the legacy `~/.gsd/libraries`, a `Libraries/` folder above the repository, or the system. If none has it, it downloads the pinned archive, checks its SHA-256, and builds static libraries into the per-user cache |
| Stale caches | discards a build directory whose CMake cache was configured for another source directory or another compiler |
| Build | configures once, then runs `cmake --build` every time; the incremental build does nothing when nothing changed |
| Proof | starts each executable once with its probe argument. Existing on disk is not the same as being able to start |

Static libraries carry no runtime DLLs, which is the usual reason a binary built on one Windows machine will not start on another. Libraries are built in a short directory under the system temporary folder, because under a long cache path MSBuild's files exceed Windows' 260-character path limit.

Tests that need a kernel skip when it is not built, as in continuous integration; only a `BuildEnvironmentError` (a missing tool or library) may become a skip, never a compile error.

## The static runtime on Visual Studio

Where a locked reference must be reproduced to the last digit, the runtime library matters. With Visual Studio's DLL runtime the Orowan polycrystal tests of the crystal-plasticity model differ from the lock in the last printed digit (about 1e-13); the mathematical functions of the two runtimes differ. Its `CMakeLists.txt` therefore links the static runtime:

```cmake
set(CMAKE_MSVC_RUNTIME_LIBRARY "MultiThreaded$<$<CONFIG:Debug>:Debug>")
```

Two related points from the same model:

- Random numbers whose algorithm the C++ standard leaves to the library are not portable. Grain orientations come from `gnu_library_normal_distribution.h`, never from `std::normal_distribution`. The compiled stochastic solvers follow the same rule: their binomial, Poisson and exponential samplers are written out in `random_variates.hpp`.

## Conservation with every kernel change

> A change to a rate kernel or to stoichiometry is accepted only together with the conservation residual it produces.

In MF–DET each conservation law is an accumulator row, so the residual of the declared network is at round-off. A hand-written kernel has no such guarantee, and the residual is how its errors are found: the Frenkel-pair residual of the frozen EUROFER 97 kernel, 1.24e-2, was a monomer missing from one emission term; with the monomer returned it is 2.9e-7. See [Migrating an existing code](Migrating-an-Existing-Code.md).

## Third-party kernels

The crystal-plasticity kernels are LLNL's ExaCMech and SNLS (BSD-3-Clause), vendored in the model and registered in `backend/libraries/manifest.yaml`. Their LICENSE and NOTICE files stay beside the code, and their C++ identifiers are unchanged. No GPL or LGPL library is linked into an AIMMS binary. See [Third-party libraries](Third-Party-Libraries.md) and [License and permission](License-and-Permission.md).

## Checklist

| Item | Done when |
|---|---|
| the kernel is in `model/`, under the name of its Python counterpart | the two files sit side by side |
| `model/CMakeLists.txt` builds it, with `aimms_find_or_fetch` for every library | `simulation_driver.build()` returns the executables or the module |
| a shared solver is used through the ABI or by compiling its sources from `solvers/` | no time integrator or march is copied into the model |
| it evaluates one right-hand side | the option prints the rates of a given state |
| the equality test passes | the declaration equals the kernel at round-off |
| the conservation residual is reported | it ships with the change |
| the tests skip without the build | the suite passes where nothing is compiled |
