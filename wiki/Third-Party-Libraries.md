# Third-party libraries

> **Since 2.0.9 (AIMMS 2, stage R8, the plan's `sec:migration-r8-built`)** the finite-element core is `aimms/methods/finite_elements/core/` (C++ on MFEM 4.8, option `AIMMS_BUILD_FINITE_ELEMENT_CORE`, module `finite_element_core_kernels`), and the eight MFEM solvers live beside it in `aimms/methods/finite_elements/`: `elasticity_and_diffusion` (the former `solvers/deterministic/pde/finite_elements`), `elastoplastic` (with `continuum_solid/`), `thermo_viscoplastic`, `heat_conduction` (with the coupled graph and the receding-surface kernel), `stokes_flow`, `dissolution_phase_field`, `layered_shell` and `allen_cahn` (the MFEM march of `phase_field`). The build bridge is `aimms/platform/compiled_solver_bridge/` (`python -m aimms.platform.compiled_solver_bridge build-library <name>`). The old `solvers.*` paths named on this page, `python -m aimms.platform.compiled_solver_bridge ...` among them, are shims through 2.0.x (the same objects; forwarding headers at the old C++ paths); new code names the new paths. See Version 2.0.9.

`backend/libraries/` is the single home of every third-party library AIMMS imports, links or runs. It holds the **recipe**, never the library: no source or binary of a third-party library is committed. Compiled libraries are built from their pinned archives into a per-user cache; header-only ones are found on the machine or downloaded with their SHA-256 checked; Python packages are pinned in `requirements.txt`; external programs exchange files with AIMMS. It was set up in release 0.3.0.

The rule for code: every `CMakeLists.txt` uses `aimms_find_or_fetch`, never its own `find_package` or `FetchContent`, and a new library is registered in the manifest with its license before it is used.

## Layout

| File | Content |
|---|---|
| `manifest.yaml` | one entry per library: version, source URL, SHA-256, SPDX license, kind, linkage, optional, pip extra, build options, variants, hints, detection, the components that use it, local folder names, notes |
| `manifest.py` | the Python API (`Library`, `load_manifest`, `library`, `cache_root`, `legacy_cache_roots`, `libraries_dir`, `find_libraries_folder`, `search_prefixes`, `detected_prefix`, `install_prefix`, `verify_sha256`); `python -m backend.libraries.manifest list` and `prefixes <name>` |
| `generate_cmake_pins.py` | writes `manifest_pins.cmake` (`AIMMS_PIN_<NAME>_VERSION`, `_URL`, `_SHA256`, `_KIND`, `_LOCAL_NAMES`, `_LICENSE`, `_OPTIONAL`, `_ARCHIVE_ROOT`) from the YAML |
| `manifest_pins.cmake` | generated; never edited by hand |
| `FindOrFetch.cmake` | `aimms_find_or_fetch(<name> [REQUIRED\|OPTIONAL] [COMPONENTS ...] [VARIANT v])`, the one lookup every `CMakeLists.txt` uses |
| `generate_notice.py` | writes `licenses/NOTICE` from the YAML |
| `licenses/` | `<name>.txt`, the upstream license text of every entry, and `NOTICE` |
| `install/` | optional installs for this checkout (`AIMMS_LIBRARIES_DIR=backend/libraries/install/<platform>`); git-ignored |

The compiled-solver bridge (`solvers/compiled_solver_bridge/`, [Compiled kernels](Compiled-Kernels.md)) reads every pin from the manifest through `backend.libraries.manifest`; no version, URL or SHA-256 is written anywhere else, and a test checks this.

## Kinds

| Kind | Meaning | Linkage |
|---|---|---|
| `compiled` | built from the archive by the compiled-solver bridge | static |
| `header_only` | headers (or vendored sources) compiled into an AIMMS target | compiled in |
| `python_runtime` | a pip package imported from Python only, never linked | Python |
| `external_program` | a separate program AIMMS exchanges files with or runs as a process | process |
| `system` | supplied by the compiler, the operating system or a package manager (vcpkg, apt, Homebrew); AIMMS never downloads or builds it | dynamic |
| `not_used` | recorded so that its absence is a decision | none |

## The libraries

`manifest.yaml` is authoritative; this table is a summary.

| Library | Version | Kind | License | Used by |
|---|---|---|---|---|
| SUNDIALS | 7.1.1 | compiled | BSD-3-Clause | the CVODE driver; EUROFER 97, zirconium (mean field), zircaloy, z-pinch, material-point dislocation density |
| MFEM | 4.8 | compiled, optional | BSD-3-Clause | `solvers/deterministic/pde/finite_elements` |
| Kokkos | 4.7.01 | compiled, optional | Apache-2.0 WITH LLVM-exception | discrete DD, `backend/kokkos` |
| Eigen | 3.4.0 | header_only | MPL-2.0 | boundary elements, fracture, discrete DD, the MoDELib comparison driver |
| pybind11 | 3.0.1 (pip 3.1.0) | header_only | BSD-3-Clause | the Python extension modules |
| Boost | 1.85.0 | header_only, optional | BSL-1.0 | the MoDELib comparison driver only |
| ExaCMech, SNLS | 0.4.3, 0.4.2 | header_only, vendored beside the polycrystal model | BSD-3-Clause | `continua/polycrystal_plasticity` |
| SuiteSparse KLU | 2.3.5 (vcpkg) | system, optional, dynamic | LGPL-2.1-or-later | EUROFER 97 (`linsol 'klu'`) |
| LAPACK / OpenBLAS | 3.12.1 / 0.3.29 (vcpkg); Accelerate on macOS | system, optional | BSD-3-Clause | EUROFER 97 (Woodbury preconditioner) |
| OpenMP | the compiler's | system, optional | (compiler runtime) | EUROFER 97, zirconium, z-pinch, boundary elements, fracture; every use has a serial fallback |
| MPI | the system's (Open MPI or MPICH on Linux and macOS, Microsoft MPI on Windows), found by CMake's FindMPI | system, dynamic, optional | BSD-3-Clause-Open-MPI | the AIMMS-DD march executable only, with `DISLOCATION_DYNAMICS_USE_MPI` (since 0.4.3); without MPI it runs its domains as threads ([domain decomposition](Dislocation-Dynamics-Domain-Decomposition.md)) |
| Gmsh | 4.15.2 | python_runtime, extra `geometry` | GPL-2.0-or-later | `geometry` (mesh generation, CAD), the zircaloy meshes (the zirconium cube was made by DisloCluster) |
| ezdxf, svgpathtools, numpy-stl | 1.4.5, 1.8.0, 4.1.1 | python_runtime, extra `geometry` | MIT, MIT, BSD-3-Clause | the fracture drawing importer |
| matplotlib, PyVista, VTK, imageio, imageio-ffmpeg | 3.11.2, 0.49.0, 9.7.1, 2.38.1, 0.6.0 | python_runtime, extra `visualization` | PSF-2.0, MIT, BSD-3-Clause, BSD-2-Clause, BSD-2-Clause | figures, DD tube pictures, movies |
| ReportLab | 5.0.1 | python_runtime, extra `visualization` | BSD-3-Clause | the database's PDF reports |
| ipywidgets | 8.1.9 | python_runtime, extra `widgets` | BSD-3-Clause | the model builder's notebook panel |
| SymPy, MCP Python SDK | 1.14.0, 2.3.0 | python_runtime, extra `database` | BSD-3-Clause, MIT | the fusion materials database |
| ffmpeg, ParaView | 7.1 (bundled by imageio-ffmpeg), any | external_program | GPL-3.0-or-later (that build), BSD-3-Clause | movies; viewing VTU and VTKHDF |
| MoDELib | 2.2.0 (`e8f7238`) | external_program, file exchange | GPL-2.0-only | the DD comparison locks; the zirconium material file format |
| Ginkgo | 1.10.0 | compiled, optional (a CUDA variant for the A100) | BSD-3-Clause | the zircaloy SRCD's fast step on Kokkos with the algebraic multigrid coarse solve (`solvers/deterministic/pde/anisotropic_reaction_diffusion_device`, the device march); pull request #250 |
| amgcl | 1.5.0 | header_only, optional | MIT | `solvers/deterministic/pde/thermo_viscoplastic` (the first wall creep-fatigue study, 1.9.4) |
| OpenVDB, oneTBB, Blosc, zlib | 13.0.0, 2022.3.0, 1.21.6, 1.3.2 | compiled, optional, static | Apache-2.0, Apache-2.0, BSD-3-Clause AND BSD-2-Clause AND MIT, Zlib | `aimms/results/sparse_volume` (`AIMMS_BUILD_SPARSE_VOLUME`, OFF; the visualization plan from stage V2, 1.7.2); oneTBB stays static inside the module |
| NASA CEA | 3.3.4 | compiled, optional (needs a Fortran compiler) | Apache-2.0 | `solvers/deterministic/nonlinear/gas_equilibrium` (`AIMMS_BUILD_GAS_EQUILIBRIUM`, OFF; the corrosion plan's solver S1, 1.11.1) |
| IPhreeqc | 3.9.0 | compiled, optional | LicenseRef-USGS-PHREEQC-User-Rights | `solvers/deterministic/nonlinear/aqueous_speciation` (`AIMMS_BUILD_AQUEOUS_SPECIATION`, OFF; the corrosion plan's solver S7, 1.11.5); its databases installed with it, never committed |
| OCP (Open CASCADE Technology from Python) | 8.0.1.1.0 | python_runtime, optional | Apache-2.0 AND LGPL-2.1-only WITH OCCT-exception-1.0 | `geometry/solid_modeling`, the modeling kernel of the feature sequence (1.4.0 on); never linked |
| usd-core | 26.11 | python_runtime, optional | LicenseRef-TOST-1.0 | `geometry/io`, the scene stage of the visualization plan (1.7.1 on) |
| OpenUSD (`usdrecord`), Blender | 26.08, 5.2 | external_program | LicenseRef-TOST-1.0, GPL-3.0-or-later | the preview and final render tiers of the rendered animations (1.7.3); each runs as its own process, never imported or linked |
| Qt | – | not_used | – | nothing, by decision |

The base Python dependencies (NumPy, SciPy, NetworkX, PyYAML) and the other extras of `pyproject.toml` (`exchange`: pyarrow and h5py; `ai`; `dev`; `test`) are pinned in `requirements.txt`, tested on Python 3.14 in `.venv/`.

## Lookup order

The same in CMake (`FindOrFetch.cmake`) and in Python (`manifest.search_prefixes`):

1. **Explicit hints**, as `-D` or environment variables, backward compatible with every earlier `CMakeLists.txt`: `SUNDIALS_DIR`/`SUNDIALS_ROOT`, `MFEM_DIR`/`GSD_MFEM_DIR`, `Kokkos_DIR`/`KOKKOS_DIR`/`Kokkos_ROOT`, `EIGEN3_INCLUDE_DIR`/`Eigen3_DIR`, `pybind11_DIR`, `BOOST_INCLUDE_DIR`/`Boost_INCLUDE_DIR`/`BOOST_ROOT`. A hint may name a CMake package directory or an install prefix.
2. **`AIMMS_LIBRARIES_DIR`** (CMake variable or environment), for example `backend/libraries/install/<platform>/`.
3. **The per-user cache** `$AIMMS_CACHE/libraries` (default `~/.aimms/libraries`), then the **legacy cache** `$GSD_CACHE/libraries` (default `~/.gsd/libraries`), where the builds made before AIMMS 0.3.0 are and keep being found.
4. **A `Libraries/` folder** found by walking up from the project's source directory (for example `D:/GitHub/Libraries`), nearest first.
5. **The system**: `find_package`'s own search (`CMAKE_PREFIX_PATH`, vcpkg, conda, Homebrew, `/usr`, Program Files).
6. **Not found**: a header-only library (Eigen, pybind11, Boost) is downloaded with `FetchContent` from the pinned URL with `URL_HASH SHA256=<pin>`; a compiled one (SUNDIALS, MFEM, Kokkos) stops the configure with the command that builds it, `python -m aimms.platform.compiled_solver_bridge build-library <name>`.

In steps 2 to 4 a library is the folder `<name>-<version>[-<variant>]` or one of its `local_names` (for example `boost_1_85_0`), each also with its `win_install/`, `mac_install/` and `install/` sub-folders. Python's `Path.home()` and CMake agree on the home directory (`USERPROFILE` on Windows).

Special cases, ported verbatim from the projects that had them: `aimms_find_or_fetch(sundials COMPONENTS klu)` prefers the vcpkg `x64-windows-rel` SUNDIALS built with KLU (EUROFER 97) unless a hint names another; `aimms_find_or_fetch(lapack)` seeds the vcpkg tree and falls back to its `lapack.lib`/`openblas.lib` (Accelerate on macOS); `aimms_find_or_fetch(openmp)` finds Homebrew's keg-only libomp on macOS. The Eigen system fallback takes only headers of the pinned version.

**Results.** `AIMMS_<NAME>_FOUND`, `AIMMS_<NAME>_PREFIX` and `AIMMS_<NAME>_RESOLVED_BY` (also in the CMake cache), and the usual targets: `SUNDIALS::<component>` and `SUNDIALS_DIR`; `mfem` and `MFEM_INCLUDE_DIRS`; `Kokkos::kokkos`; `Eigen3::Eigen` and `EIGEN3_INCLUDE_DIR`; Python and `pybind11_add_module`; `Boost::headers`; `LAPACK::LAPACK`; `OpenMP::OpenMP_CXX`; `AIMMS_SUITESPARSE_KLU_FOUND`. A second call in the same configure does nothing, so several projects can be configured together. `python_runtime`, `external_program` and `not_used` libraries are refused: they are never linked.

## The cache

| Folder | What is there |
|---|---|
| `~/.aimms/libraries/<name>-<version>[-<variant>]/` | compiled libraries the bridge built (for example `sundials-7.1.1`, `mfem-4.8`, `kokkos-4.7.01-serial-threads`) |
| `~/.aimms/builds/` | builds of the solver library's own modules (for example `solvers_stochastic_gillespie`, `solvers_ode_cvode`) |
| `~/.gsd/libraries/` | the legacy ENNDS cache, still searched |

`AIMMS_CACHE` moves the AIMMS cache; when only the legacy `GSD_CACHE` is set, new builds go there, as before 0.3.0. A new build goes to `AIMMS_LIBRARIES_DIR` if set. Build trees go to a short folder under the system temporary directory (Windows path limits); only the install goes into the cache. An upgrade goes to a new `<name>-<version>` folder; the old one stays until removed by hand. `python -m aimms.platform.compiled_solver_bridge status` shows what is found where.

## Every CMakeLists.txt

Every `CMakeLists.txt` that needs a library starts with this bootstrap (it finds the repository root by walking up, never by counting `../` levels), then calls `aimms_find_or_fetch`:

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

The top-level `CMakeLists.txt` sets `AIMMS_ROOT` and includes `FindOrFetch.cmake` before its components.

## Adding or upgrading a library

1. Edit its entry in `manifest.yaml` (version, URL with `{version}`, components, notes). Download the archive into a scratch folder, never into the repository, and record its SHA-256 (`python -c "from backend.libraries.manifest import sha256_of; print(sha256_of('<archive>'))"`). An entry without an archive (system, pip wheel, external program) has `sha256: null` and a `sha256_reason`.
2. Regenerate the pins and the notice: `python backend/libraries/generate_cmake_pins.py` and `python backend/libraries/generate_notice.py`.
3. Put the upstream license text in `licenses/<name>.txt` (header: name and version, `SPDX-License-Identifier`, use in AIMMS, upstream URL; then the text).
4. For a compiled library, rebuild into the cache with `python -m aimms.platform.compiled_solver_bridge build-library <name>`.
5. Run `validation/tests/backend/` and the tests of every component the entry lists. A version change of a library behind a locked reference (SUNDIALS behind the zirconium immobile-operator lock, for example) must keep that reference or take a new lock by the migration rules; never loosen a tolerance.

## Licensing rule

- GPL and LGPL libraries are **never linked into an AIMMS binary** (the solvers, the Python extension modules, the C ABI and the FE-host plugins).
- **Gmsh** (GPL-2.0-or-later) is a Python runtime only: `import gmsh` from the pip wheel; meshes reach C++ as files or arrays. `aimms_find_or_fetch(gmsh)` is a configure error.
- **SuiteSparse KLU** (LGPL-2.1-or-later) is optional and linked **dynamically** only, through the vcpkg SUNDIALS built with KLU; without it the EUROFER 97 solver builds without `linsol 'klu'`.
- **MoDELib** (GPL-2.0-only) exchanges files only. The comparison driver in `validation/tests/microstructure/discrete_DD/scripts` compiles MoDELib sources into a validation-only executable in a scratch folder, never part of AIMMS and never distributed. It is used under the written permission of G. Po held by the author.
- **ffmpeg** (the GPL build that imageio-ffmpeg ships) runs as a separate process.
- **Eigen** is MPL-2.0; the definition `EIGEN_MPL2_ONLY` excludes its few LGPL files at compile time.
- Compiler runtimes (libgomp, the gfortran runtime next to vcpkg's OpenBLAS) are shipped under the GCC runtime library exception.

`validation/tests/backend/test_library_licenses.py` enforces the rule from the manifest.

## Visualization policy

- Visualization is **Python post-processing only**. Nothing graphical (VTK C++, Qt, OpenGL) is ever linked into the AIMMS C++ solvers or the C ABI. There is no Qt GUI (`qt` is a `not_used` entry; see [Model builder](Model-Builder.md) for the model builder's interfaces).
- `geometry/io` writes meshes, fields (nodal, element, quadrature), embedded networks and dislocation configurations as **VTU (a pure-NumPy writer) and VTKHDF (h5py, the extra `exchange`)**, which need neither `vtk` nor `pyvista`; ParaView and VisIt read them. Without h5py the VTKHDF writer raises an `ImportError` naming the extra, and VTU still works ([Geometry](Geometry.md)).
- **Headless everywhere**: matplotlib with the **Agg** backend (`MPLBACKEND=Agg` in CI), figures saved to files, never `plt.show()` outside notebooks; PyVista with **`off_screen=True`**. A function's `show=True` leaves the figure open for a notebook, which displays it inline.
- matplotlib, PyVista, VTK, imageio, imageio-ffmpeg and ReportLab are the pip extra **`visualization`**. The base install imports and runs without PyVista and VTK; every use of them is guarded and skips cleanly when they are missing.

`validation/tests/backend/test_headless_visualization.py` scans the tracked Python files for `plt.show(`, interactive backends, GUI toolkit imports, on-screen plotters and unguarded `pyvista`/`vtk` imports, and imports the base packages with PyVista and VTK blocked.

## Tested by

`validation/tests/backend/`: `test_library_manifest.py` (schema, generated CMake pins, the Python search API, and the rule that the bridge holds no pins of its own), `test_cmake_library_lookup.py` (every CMake project finds its libraries through `FindOrFetch.cmake` only, with no fixed-depth relative path, in the order `manifest.py` searches), `test_library_licenses.py` (license texts and the licensing rule), `test_headless_visualization.py`.

## Read more

- `backend/libraries/README.md`, `backend/libraries/manifest.yaml`.
- Plan: `docs/AIMMS_Architecture/AIMMS_Development_Plan.tex`, section "Cross-platform portability".
- Wiki: [Compiled kernels](Compiled-Kernels.md), [Writing a compiled kernel](Writing-a-Compiled-Kernel.md), [Installation](Installation.md), [Solvers](Solvers.md), [Geometry](Geometry.md), [License and permission](License-and-Permission.md).
