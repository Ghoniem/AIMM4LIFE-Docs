# Frequently asked questions

## Runs and projects

### Where did my run go?

Into your projects folder, outside the repository. `<projects>` is `AIMMS_PROJECTS`, or `~/AIMMS_projects` by default (`backend/user_projects.py`); to put it elsewhere, see [Installation, the projects folder](Installation.md#the-projects-folder).

| Run | Directory |
|---|---|
| from a model document (`aimms run`, `aimms.builder.Model`) | `<projects>/<project>/runs/<UTC time>_<commit>[-dirty]_<study>/` |
| from a driver or a notebook, outside a project | `<projects>/scratch/<model>/runs/<UTC time>_<commit>[-dirty]_<tag>/` |
| a study script of a model, outside a project | `<projects>/scratch/<model>/studies/` |
| `RunRecord.save()` with no argument | `runs/<UTC time>_<network>/` under the current directory |

`latest_run(root)` from `aimms.engine.observation` returns the newest run under a folder. See [Running a simulation](Running-a-Simulation.md) and [Observation and provenance](Observation-and-Provenance.md).

### Why is nothing written into the repository?

By the author's decision of release 0.3.1, as in COMSOL: the software is driven from a project on the user's side. A project holds its document, inputs, runs with their provenance, and its own documents; a user who wants to version a project makes it a git repository of its own. The repository keeps code, contracts, examples and locked references only, and one finished run per model in `simulations/reference_output/`. `simulations/output/` is retired.

### How do I run a model quickly, or without opening its notebook?

Every model with a driver has the presets `"reference"` and `"smoke"`, and the example document `examples/smoke.aimms`:

```bash
aimms new-project quick --from microstructure/mean_field_cluster_dynamics/eurofer97/examples/smoke.aimms
aimms run ~/AIMMS_projects/quick/quick.aimms
```

A notebook reads its preset from `GSD_SIMULATION_PRESET` (default `"reference"`), so it also runs headless:

```bash
GSD_SIMULATION_PRESET=smoke .venv/Scripts/python -m nbconvert --to notebook --execute \
    --ExecutePreprocessor.timeout=-1 --output-dir <scratch> \
    material_models/<class>/<model>/simulations/run_simulation.ipynb
```

### `aimms check` reports an error: what does it mean?

The check runs before anything is computed and names the node and the setting at fault: an option the model's `physics.yaml` does not declare, a choice outside its list, a quantity in a unit other than the declared one (units are compared, never converted), or a coupling whose ports, payloads or modes do not match. Fix the document and check again. See [Model builder](Model-Builder.md).

## Windows

### A clone, a checkout or a worktree fails with "Filename too long"

Windows limits a path to 260 characters. Enable long paths for the checkout:

```bash
git config core.longpaths true
```

AIMMS keeps every tracked path under 190 characters, so that a clone into a deep folder still fits. A test enforces this (`test_tracked_paths_fit_a_windows_checkout` in `validation/tests/test_simulation_notebooks.py`). When you publish a reference output, give its folder a short name for the same reason.

### The first build of SUNDIALS: does the path limit matter?

No. The compiled-solver bridge builds a library in a short directory and installs it into the per-user cache `~/.aimms/libraries`. See [Compiled kernels](Compiled-Kernels.md).

### A script fails with UnicodeEncodeError at the console

Set the console encoding before running:

```bash
PYTHONIOENCODING=utf-8 .venv/Scripts/python <script>
```

The EUROFER 97 and zirconium workbook readers print non-ASCII characters that the Windows console's default encoding cannot represent. Set the variable also before a headless notebook run.

### A compiled kernel was built on another machine and does not start

Run the model's `simulation_driver.build()`. It discards a CMake cache that was configured for another source directory, rebuilds, and starts each executable once to prove it loads. `build(force=True)` discards the build directory in any case.

## Libraries

### Where does SUNDIALS (or MFEM, Kokkos, Eigen) come from?

From the lookup of `backend/libraries/`: an explicit hint (`SUNDIALS_DIR`, `SUNDIALS_ROOT`, `MFEM_DIR`, `Kokkos_DIR`, ...; for SUNDIALS also `CMAKE_PREFIX_PATH`, a conda environment and `VCPKG_ROOT`), `AIMMS_LIBRARIES_DIR`, the per-user cache `~/.aimms/libraries` (`AIMMS_CACHE` moves it), the earlier ENNDS cache `~/.gsd/libraries` (`GSD_CACHE`), a `Libraries/` folder above the repository, and the system. If none has it, the bridge downloads the pinned release, checks its SHA-256 against `backend/libraries/manifest.yaml`, and builds it once. `python -m aimms.platform.compiled_solver_bridge status` prints what is found. See [Third-party libraries](Third-Party-Libraries.md).

## Tests

### Why are tests skipped?

A test skips when something it needs is not on the machine; it does not fail. The suite runs with `-ra` (set in `pyproject.toml`), so pytest lists every skipped test with its reason at the end.

| Reason | Which tests | What to do |
|---|---|---|
| the compiled kernel is not built, or a tool or library is missing | tests of the models with a C++ kernel | run the model's `simulation_driver.build()` (the Build cell of its notebook) |
| the dislocation-dynamics extension was built without Kokkos; no CUDA kernels | the Kokkos tests of discrete DD; the CUDA test | build with Kokkos (`AIMMS_ENABLE_KOKKOS`); CUDA needs a GPU toolchain |
| the frozen RadCluster snapshot is not available | the EUROFER 97 migration tests | set `RADCLUSTER_SNAPSHOT` to a `RadCluster_2_1` directory, or `RADCLUSTER_REPO` to a RadCluster clone, or put a `RadCluster` clone beside the AIMMS checkout |
| no ENNDS checkout | the optional engine-sync comparison | set `AIMMS_ENNDS_PATH` |
| an opt-in long run | brittle-fracture sweeps, the grain-growth full cases, the coupled chain with cluster dynamics running | set `GSD_FRACTURE_FULL=1`, `AIMMS_VERTEX_FULL=1`, `AIMMS_LATTICE_FULL=1` or `AIMMS_MODEL_BUILDER_FULL=1` |
| an optional package | the notebook panel without ipywidgets, pictures without PyVista, the code reference without doxygen | install the extra (see [Installation](Installation.md)) |

**Frozen snapshots.** A model migrated from another repository may read that repository's frozen commit. The code is extracted once, with `git archive` (which writes nothing to the source repository), into `.cache/` inside the checkout (not tracked).

### What does GSD_REFERENCE_TOLERANT=1 do?

It forces the tolerant comparison against a locked reference. Some comparisons depend on the mathematical library, or on the build of a solver library: they are exact on the platform that locked the reference and hold to a stated tolerance elsewhere. Setting `GSD_REFERENCE_TOLERANT=1` selects the tolerant comparison on the locking platform too.

| Model | Exact comparison | Tolerant comparison |
|---|---|---|
| dislocation-density material point | on Windows: the printed text is identical; it depends on the SUNDIALS build that loads | the printed values to 1e-3 relative; the default off Windows |
| woven composite | on Windows, with the processor and the NumPy and SciPy versions recorded in the reference manifest | 1e-6 up to the first unconverged solve |
| polycrystal plasticity | on Windows (MSVC, static runtime library): every line is identical | identical verdicts, and the printed time histories to 1e-9 |

See Locked references and [Validation and reports](Validation-and-Reports.md).

### How long does the suite take?

With every compiled solver built, about 90 minutes on Windows; the material models dominate. Run one model with `.venv/Scripts/python -m pytest validation/tests/<class>/<model>`, the model builder with `validation/tests/model_builder`, or the engine tests alone by naming their files, such as `validation/tests/test_benchmarks.py`. CI runs the fast subset listed in `.github/workflows/ci.yml`.

### Regenerating the validation reports fails

`validation/validation_test_results/generate_validation_reports.py` compiles one LaTeX report per test and a summary. It needs `pdflatex` on `PATH`. The engine and the tests do not need it.

## Names

### Why do names still say GSD or ENNDS?

The engine was called Graph State Dynamics (GSD) in ENNDS through version 2.4.1, and AIMMS inherits it unchanged. Names inside the inherited code were kept on purpose, so that nothing that works had to change and the engine stays identical with ENNDS:

| Kept | Example |
|---|---|
| the engine package | `graph_state_dynamics`, a shim since 1.0.0: the engine is `aimms.engine`, and the old name gives the same modules |
| environment variables | `GSD_SIMULATION_PRESET`, `GSD_REFERENCE_TOLERANT`, `GSD_FRACTURE_FULL`, `GSD_VALIDATION_DIR`, `GSD_CACHE` (legacy) |
| the earlier per-user cache | `~/.gsd/libraries` (read; new builds go to `~/.aimms/libraries`) |
| the central object | the Graph State Network (GSN) |
| the `"field"` and `"application"` entries of a driver's `APPLICATION` | the ENNDS names (`mechanics_of_materials`, ...), since run directories and reference outputs use them; the AIMMS identity is in `"class"` and `"model"` |
| locked references and reference outputs | they record the names in use when they were made |

New AIMMS settings use the `AIMMS_` prefix (`AIMMS_PROJECTS`, `AIMMS_CACHE`, `AIMMS_LIBRARIES_DIR`, `AIMMS_ENNDS_PATH`).

### Why do some locked references record `fields/...` or `application_fields/...` paths?

The ENNDS applications' package was `fields/` through ENNDS 2.4.1, then `application_fields/`; AIMMS 0.2.0 moved every application to `material_models/<class>/`. The application `dislocation_density_viscoplasticity` was `eurofer97_dislocation_viscoplasticity` through ENNDS 3.0.0 and is now `microstructure/mean_field_dislocation_density`. Locked references and reference outputs made before those moves keep the old names, because a reference is never rewritten.

## Git

### A dotfile I added is not tracked

Check your global gitignore. The author's ignores `.*`, so the repository's `.gitignore` re-includes the dotfiles that must be tracked: `.gitignore`, `.gitattributes`, `.dockerignore` and `.github/`. With such a global rule, any other new dotfile needs its own `!` line in `.gitignore`, or `git add -f`.

### Why are `.cache/` and `runs/` not in the repository?

They are made on the machine: the frozen source snapshots and the engine's run records. They are git-ignored. Model runs are not in the checkout at all: they go to the projects folder.

## Read more

- Code: `solvers/compiled_solver_bridge/build.py`, `backend/user_projects.py`, `model_builder/projects.py`, `validation/tests/test_simulation_notebooks.py`, `generate_validation_reports.py`
- Repository: `README.md`, `.gitignore`
- Wiki: [Installation](Installation.md), [Quick start](Quick-Start.md), [Running a simulation](Running-a-Simulation.md), [Model builder](Model-Builder.md), [Compiled kernels](Compiled-Kernels.md), [Observation and provenance](Observation-and-Provenance.md), [Validation and reports](Validation-and-Reports.md), [Glossary](Glossary.md)
