# Installation

> **Since 2.0.9 (AIMMS 2, stage R8, the plan's `sec:migration-r8-built`)** the finite-element core is `aimms/methods/finite_elements/core/` (C++ on MFEM 4.8, option `AIMMS_BUILD_FINITE_ELEMENT_CORE`, module `finite_element_core_kernels`), and the eight MFEM solvers live beside it in `aimms/methods/finite_elements/`: `elasticity_and_diffusion` (the former `solvers/deterministic/pde/finite_elements`), `elastoplastic` (with `continuum_solid/`), `thermo_viscoplastic`, `heat_conduction` (with the coupled graph and the receding-surface kernel), `stokes_flow`, `dissolution_phase_field`, `layered_shell` and `allen_cahn` (the MFEM march of `phase_field`). The build bridge is `aimms/platform/compiled_solver_bridge/` (`python -m aimms.platform.compiled_solver_bridge build-library <name>`). The old `solvers.*` paths named on this page, `python -m aimms.platform.compiled_solver_bridge ...` among them, are shims through 2.0.x (the same objects; forwarding headers at the old C++ paths); new code names the new paths. See Version 2.0.9.

## Python environment

```bash
git clone https://github.com/Ghoniem/AIMMS.git
cd AIMMS
git config core.longpaths true                            # Windows: see below
python -m venv .venv
.venv/Scripts/python -m pip install -r requirements.txt   # pinned; tested on Python 3.14
.venv/Scripts/python -m pip install -e .                  # AIMMS, the engine and the aimms command
.venv/Scripts/python -m pytest
```

On Linux and macOS use `.venv/bin/python`. AIMMS needs Python 3.11 or later (`requires-python >=3.11`); CI runs on Python 3.14, where the pins of `requirements.txt` are tested.

- The base install (`pyproject.toml`, package `aimms` 1.0.0) needs only NumPy, SciPy, NetworkX and PyYAML. It installs the packages `aimms` (with the engine, `aimms.engine`), `graph_state_dynamics` (the engine's shim), `solvers`, `geometry`, `material_models`, `interfaces`, `model_builder`, `model_optimizer`, `ai_interface` and `backend`, and three commands: `aimms` (the model builder: `new-project`, `check`, `run`, `serve`), `aimms-db` (the fusion materials database) and `aimms-ask` (the AI interface's orchestrator).
- `requirements.txt` pins the full environment of the material models (pandas, openpyxl, matplotlib, nbconvert, ipywidgets and others) and, under "AIMMS extras", the AI interface, data-exchange, geometry and C++-binding packages.
- The extras of `pyproject.toml` install subsets of the same pins: `pip install -e .[ai,exchange,geometry,visualization,widgets,database,dev]`.

| Extra | Packages | Used by |
|---|---|---|
| `ai` | anthropic, openai, jsonschema, pydantic | the AI interface (phase 6); pydantic is also needed by the model builder's document classes |
| `exchange` | pyarrow, h5py | VTKHDF and HDF5 output (`geometry/io`, model-builder exports) |
| `geometry` | gmsh, meshio, ezdxf, svgpathtools, numpy-stl | mesh generation and CAD (`geometry/`), the fracture model's DXF, SVG and STL importers |
| `visualization` | matplotlib, pyvista, vtk, imageio, imageio-ffmpeg, reportlab | figures and pictures, headless only; the database's PDF property reports |
| `widgets` | ipywidgets | the model builder's notebook panel (`model_builder/widgets/`) |
| `database` | mcp, jsonschema, sympy | the materials properties database (`aimms/materials/data/property_fits`, serving `fusion_materials` and `fission_materials`) |
| `dev` | pytest, pybind11, ninja | tests and compiled-kernel builds |
| `test` | pytest | tests only |

The base install imports and runs without PyVista and VTK. Everything plots headless (`MPLBACKEND=Agg`, PyVista `off_screen=True`), and every use of the optional packages skips cleanly when they are missing. Install CMake 3.20 or later separately for compiled solvers. Regenerating the validation reports also needs `pdflatex`.

Since `pydantic` is listed only in `requirements.txt` and the `ai` extra, install one of them before using the model builder.

**What to expect.** With every compiled solver built, the full suite on Windows takes about 90 minutes; tests that need a compiled solver, an optional library or an optional checkout skip with their reason (`pytest -ra`). CI runs the fast subset listed in `.github/workflows/ci.yml`. The engine-sync check runs without ENNDS: `.venv/Scripts/python backend/tools/sync_engine.py --check`.

## The projects folder

Runs never go into the repository. They go to the user's projects folder, `AIMMS_PROJECTS`, or `~/AIMMS_projects` when it is not set (`backend/user_projects.py`); the folder is created on first use. See [Running a simulation](Running-a-Simulation.md).

**Putting the folder elsewhere** (a synced drive, for example). Set `AIMMS_PROJECTS` for your user, where every way of starting AIMMS reads it:

- macOS: add `export AIMMS_PROJECTS="/path/to/AIMMS_projects"` to `~/.zshenv` (terminals, scripts, editors' terminals), and run `launchctl setenv AIMMS_PROJECTS "/path/to/AIMMS_projects"` for apps started from the Dock or Finder (the desktop app, VS Code, Jupyter); `launchctl setenv` lasts until logout, so put it in a login item or rerun it after a restart. Restart the apps afterwards.
- Windows: `setx AIMMS_PROJECTS "D:\path\to\AIMMS_projects"` (a user variable), then open new terminals and restart the apps.
- Check: `python -c "from aimms.platform.user_projects import projects_root; print(projects_root())"`.

**Tiers** (since 2.1.99). The folder may keep its groups in three tiers, `point` (no geometry or spatial variables), `meso` (a microstructure) and `system` (a component or sizable geometry): `<projects>/<tier>/<group>/<project>`. Once one of these folders exists at the top, projects are found in their tiers, a new project goes beside its group, and a new group needs its tier, `AIMMS_PROJECT_TIER` (or the `tier=` argument of `project_folder`); without it AIMMS stops and names the three tiers. A folder with no tier folder works as before.

To move an existing folder, copy its contents into the new one (projects and `scratch/` merge by name; nothing in two places has the same run directory), check the copy, then delete the old folder. Run and result records keep the paths they were written with (`provenance.json`, logs): records are never rewritten. Model documents name their inputs relative to their project, so projects open from the new place.

**Grouped by subject** (author decision 2026-11-12). Projects may be kept in groups, `<projects>/<group>/<project>/` (`backend.user_projects.project_folder` finds them; a new project goes into the group given or `AIMMS_PROJECT_GROUP`), and so may a model's own folder of runs outside a project: since 1.0.65 `scratch_folder(model)` is `<projects>/<group>/<model>/runs/` when a group holds the model's folder, else `<projects>/scratch/<model>/runs/`. Delivered cards go to the `cards` folder of the group that holds their model's folder (`<projects>/<group>/cards/`), else `<projects>/cards/`. A group is any folder other than `scratch` (its name may hold a space); a name held by two groups is an error naming both. On a new machine nothing is grouped, and the flat layout is the default.

On the author's machines the folder is on Google Drive (`/Users/ghoni/My Drive/Research/AIMMS_projects` on macOS, `D:\GoogleDrive_D\My Drive\Research\AIMMS_projects` on Windows; CLAUDE.md, author decisions of 2026-11-10).

## C++ toolchain and compiled kernels

The production solvers are C++17, built with CMake. On the development machine: MSVC 2022 on Windows (GCC or Clang elsewhere), CMake, and the libraries of `backend/libraries/manifest.yaml`.

The solver checks `PATH` for CMake first. If a macOS application launched from the Dock cannot find it there, the solver also checks `/opt/homebrew/bin`, `/usr/local/bin` and `/Applications/CMake.app/Contents/bin` in that order. Run `python -m aimms.platform.compiled_solver_bridge status` to see the executable selected for the current environment in the `cmake` field.

A model's kernel is built through the compiled-solver bridge on first use, from its notebook's Build cell, or from Python:

```python
from material_models.continua.polycrystal_plasticity.model import simulation_driver
simulation_driver.build()            # build(force=True) discards the build directory first
```

It configures CMake once, builds incrementally, and starts each executable once to prove that it loads. A CMake cache left by another machine or another checkout location is discarded.

| Model (`material_models/...`) | Libraries its `CMakeLists.txt` asks for |
|---|---|
| `microstructure/mean_field_cluster_dynamics/eurofer97` | SUNDIALS (with KLU when available), OpenMP, LAPACK |
| `microstructure/mean_field_cluster_dynamics/zirconium` (no driver of its own since the spatial zirconium model was retired in 1.0.56: `cmake -S model -B build` from its folder) | SUNDIALS, OpenMP |
| `microstructure/spatially_resolved_cluster_dynamics` | pybind11, SUNDIALS, Eigen, OpenMP optional |
| `microstructure/mean_field_dislocation_density` | SUNDIALS |
| `continua/polycrystal_plasticity` | none: CMake and a C++17 compiler |
| `microstructure/discrete_DD` | pybind11, Eigen, OpenMP; Kokkos optional |
| `networks/brittle_fracture` | Eigen, pybind11, OpenMP |
| `networks/polycrystal_boundary_network_vertex_dynamics` | pybind11 |
| `continua/polycrystal_stochastic_lattice_dynamics` | pybind11, OpenMP |
| `systems/z_pinch_heat_flux_model` | SUNDIALS, OpenMP |

The solver library's own C++ (the CVODE driver, MFEM finite elements, boundary elements, compiled Gillespie and tau-leaping) is built the same way. The top-level `CMakeLists.txt` has one option per component: `AIMMS_BUILD_CVODE`, `AIMMS_BUILD_MFEM`, `AIMMS_BUILD_GEOMETRY`, `AIMMS_BUILD_BEM`, `AIMMS_BUILD_STOCHASTIC`, `AIMMS_BUILD_DD`, `AIMMS_BUILD_CABI`, `AIMMS_BUILD_VERTEX_DYNAMICS`, `AIMMS_BUILD_STOCHASTIC_LATTICE`, `AIMMS_BUILD_TESTS`, and `AIMMS_ENABLE_KOKKOS` (off by default). CI configures and builds it with every component OFF.

By hand, for one model:

```bash
cd material_models/microstructure/mean_field_cluster_dynamics/eurofer97
cmake -S model -B build -DCMAKE_BUILD_TYPE=Release -DSUNDIALS_DIR=<sundials install>
cmake --build build --config Release
```

Tests that need a kernel skip when it is not built. See [Compiled kernels](Compiled-Kernels.md) and [Writing a compiled kernel](Writing-a-Compiled-Kernel.md).

## Third-party libraries

`backend/libraries/` holds the recipe of every library (`manifest.yaml`: version, URL, SHA-256, SPDX license, kind, build options), never its sources or binaries. CMake and Python look for a library in one order:

1. its explicit hint (`SUNDIALS_DIR`, `SUNDIALS_ROOT`, `MFEM_DIR`, `Kokkos_DIR`, `EIGEN3_INCLUDE_DIR`, `BOOST_INCLUDE_DIR`, ...);
2. `AIMMS_LIBRARIES_DIR` (for example `backend/libraries/install/<platform>`, git-ignored);
3. the per-user cache `~/.aimms/libraries` (`AIMMS_CACHE` moves it);
4. the earlier ENNDS cache `~/.gsd/libraries` (`GSD_CACHE`), so that existing builds are reused;
5. a `Libraries/` folder found by walking up from the repository (for example `D:/GitHub/Libraries`);
6. the system.

A missing header-only library (Eigen 3.4.0, pybind11 3.0.1, Boost 1.85.0) is downloaded with its SHA-256 checked; a missing compiled one (SUNDIALS 7.1.1, MFEM 4.8, Kokkos 4.7.01) is built once into the cache:

```bash
.venv/Scripts/python -m aimms.platform.compiled_solver_bridge status                    # what is found, and where a build would go
.venv/Scripts/python -m aimms.platform.compiled_solver_bridge build-library sundials
```

Every `CMakeLists.txt` uses `aimms_find_or_fetch(<name>)` from `backend/libraries/FindOrFetch.cmake`. No GPL or LGPL library is linked into an AIMMS binary: Gmsh is used from Python only. See [Third-party libraries](Third-Party-Libraries.md) and backend/libraries/README.md.

## Windows notes

- Enable long paths for the checkout: `git config core.longpaths true`. Tracked paths are kept under 190 characters so that a clone in a deep folder works.
- Set `PYTHONIOENCODING=utf-8` when running the EUROFER 97 or zirconium scripts at a console: their workbook readers print non-ASCII characters.
- The crystal-plasticity kernels link Visual Studio's static runtime library. With the DLL runtime, three of its tests differ from the locked reference in the last printed digit.

## Container image

`.github/workflows/container_image.yml` builds an image from the `Dockerfile` (Python 3.14, SUNDIALS 7.1.1) when a `v*` tag is pushed: `ghcr.io/<owner>/aimms:<version>`. It carries the repository, its environment and the compiled solvers; the build arguments `AIMMS_VERSION` and `AIMMS_COMMIT` record the version and commit in the image.
