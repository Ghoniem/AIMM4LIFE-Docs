# Validation and reports

All tests of AIMMS live in `validation/`. No model has a `tests/` folder of its own.

| Folder | Contents |
|---|---|
| `validation/benchmarks/` | small networks with exact solutions, used by the engine tests ([Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md)); `coupling/overhead.py`, the overhead budget of the internal interfaces |
| `validation/tests/test_*.py` | the engine tests and the repository rules |
| `validation/tests/<class>/<model>/` | each model's tests; its locked references are in `reference/`, the scripts that locked them in `scripts/` (Locked references) |
| `validation/tests/solvers/`, `geometry/`, `backend/` | the solver layer, the geometry layer and the third-party library recipe (0.3.0) |
| `validation/tests/interfaces/` | the internal interfaces and the two couplings (0.4.0) |
| `validation/tests/model_builder/` | the model builder (0.3.1, 0.4.7) |
| `validation/tests/database/` | the fusion-materials database |
| `validation/validation_test_results/` | one report per test, the summary, and `generate_validation_reports.py` |

`validation/tests/conftest.py` points `AIMMS_PROJECTS` at a temporary folder for the test session, so no test writes
into the user's projects folder.

## Run the tests

```bash
.venv/Scripts/python -m pytest                                  # the full suite (6 h 17 min for 0.4.0, every compiled model built)
.venv/Scripts/python -m pytest validation/tests/test_tier_rules.py
.venv/Scripts/python -m pytest validation/tests/<class>/<model>
```

On Linux and macOS the interpreter is `.venv/bin/python`. Tests that need a compiled kernel skip with their reason
when it is not built; a compile or link error is never a skip (`BuildEnvironmentError` only, for a missing CMake,
compiler or downloadable library). Tests that need a frozen source, a license or a long run skip with a precise
reason. Opt-in switches: `AIMMS_MODEL_BUILDER_FULL=1` (the cluster-dynamics smoke runs and the running chain),
`AIMMS_VERTEX_FULL=1` and `AIMMS_LATTICE_FULL=1` (long grain-growth runs), `GSD_FRACTURE_FULL=1` (fracture sweeps),
`AIMMS_ENNDS_PATH` (the engine-sync check against an ENNDS checkout).

The test counts of each release are in the CHANGELOG:
for 0.4.0, 2298 test cases, 2268 passed, 30 skipped, 0 failed. The 30 skips each come from the test's own condition
(study records, opt-in runs, no CUDA, a build without Kokkos, the frozen z-pinch export, no ENNDS checkout, no
Doxygen).

## Continuous integration

`.github/workflows/ci.yml`. **What each event runs** (pull requests #214 and #268, 2026-11-09 and 2026-11-12): CI runs
on a pull request and a push to `main` only (before, every push of every branch and tag ran the whole matrix, and the
account's Actions minutes ran out). A pull request and a push to `main` run the fast jobs (`python`, `gui`, `cmake`,
`engine-sync`) on Linux and Windows; the nightly schedule (09:17 UTC) and `workflow_dispatch` run the whole matrix,
macOS and the compiled jobs (`compiled`, `particles`, `zircaloy`) included, and a scheduled run whose default branch has
not moved in a day does nothing. macOS is measured nightly, not on every change, because it bills at ten times Linux a
minute and was 72 % of the cost of a full run (one full matrix: 415 min and $9.03). The compiled jobs keep the bridge's
build cache (`~/.aimms`) between runs. Run the whole matrix by hand before a tag. The `plan` job decides which runners
a run uses, and runs the matrix anyway when it cannot read the branch's last commit.

The jobs:

| Job | What it runs |
|---|---|
| `python` (Ubuntu, macOS, Windows; Python 3.14) | the pinned environment and an editable install; the **fast tests**, a list of paths in the workflow (the engine tests, the repository rules, `database`, `polycrystal_grain_dynamics`, `polycrystal_plasticity`, `backend`, `solvers`, `geometry`, `model_builder`, `interfaces`), without the runs that need compiled solvers or long runs; then the vertex-dynamics and stochastic-lattice solvers built through the compiled-solver bridge and their compiled tests |
| `engine-sync` | `backend/tools/sync_engine.py --check` in decision-log mode (no ENNDS checkout) |
| `cmake` (Ubuntu, macOS, Windows) | the top-level `CMakeLists.txt` configured and built with every component OFF except `AIMMS_BUILD_VERTEX_DYNAMICS` and `AIMMS_BUILD_STOCHASTIC_LATTICE` |

Every job draws with matplotlib's Agg backend (`MPLBACKEND=Agg`). The compiled solvers that need SUNDIALS or MFEM,
the smoke presets and the coupled runs of compiled models belong to the full suite (the plan's nightly job).

## What a test records

Every test receives the `validation` fixture (`validation/tests/validation_record.py`, a pytest plugin loaded for
every test folder) and records what it compares:

```python
def test_something(validation):
    validation.compare("quantity", expected, computed, "criterion")
    validation.arrays("curve", time=t, model=y, reference=y_ref)
    validation.network(network)
    validation.note("a remark for the report")
```

`validation.raised` records an expected exception and `validation.attempt` a transition the test tried. When
`GSD_VALIDATION_DIR` names a folder (the report generator sets it), each test writes its record there.

## Reports

```bash
.venv/Scripts/python validation/validation_test_results/generate_validation_reports.py
.venv/Scripts/python validation/validation_test_results/generate_validation_reports.py --tests <paths> --output-directory <folder>
```

The generator runs the suite, reads the records and the JUnit outcomes, draws each figure from the arrays the test
itself recorded, and writes and compiles (with `pdflatex`):

| Output | Contents |
|---|---|
| `validation_test_results/<test module>/<test>.tex`, `.pdf` | one report per test function: purpose, method, acceptance criterion, a diagram of the network the test builds, every quantity compared, and the source of the expected values |
| `validation_test_results/<test module>/figures/` | the figures of those reports |
| `validation_test_results/validation_summary.tex`, `.pdf` | the index of every test and its outcome |
| `validation_test_results/validation_results.json` | every recorded comparison |

`--tests` selects tests and then requires `--output-directory`, so the full-suite summary stays intact;
`--compile-workers` runs LaTeX compilations in parallel. The reports are regenerated from the full run of every
release (step 5 of the Release procedure). The database has a generated validation document of
its own, `validation_test_results/database_fusion_materials.md`. Some retained folders (`dd_*`, `junctions`,
`source_operation`, `mechanics_of_materials`, ...) are history from ENNDS and keep the paths they recorded.

## Locked references

A migrated model is checked against outputs of its frozen source, and every new capability against a reference
locked from a clean commit. Each reference is kept in `reference/` with a manifest (the source commit, the commands,
the library versions, SHA-256 digests). See Locked references.

## Rules the suite enforces

| Test | Rule |
|---|---|
| `test_tier_rules.py` | the engine contains no field words and imports no model; models never import one another |
| `solvers/test_models_import_the_solver_layout.py` | models, solvers and paper scripts import from `solvers.*` and `geometry.*`, not the engine shims |
| `test_skeleton.py` | the twelve material classes, a model card for every model, the ENNDS layout retired |
| `test_simulation_notebooks.py` | every model with a driver has its eight-section notebook, a complete driver, no machine paths, no committed outputs, a reference output from a clean tree; `test_tracked_paths_fit_a_windows_checkout`: tracked paths under 190 characters |
| `test_run_provenance_identity.py` | every driver records its AIMMS model identity in `provenance.json` |
| `interfaces/test_internal_interfaces.py` | every `ports.yaml` is valid and its typed ports name known payloads; the interface foundation imports no model |
| `model_builder/test_model_builder_layer.py` | nothing below `model_builder/` imports it; projects and runs live outside the repository |
| `model_builder/test_physics_contracts.py` | every driver option is in its `physics.yaml` with the driver's default |
| `test_sync_engine.py` | the engine-sync tool and its decision log |
| `test_wiki_publication.py` | the wiki publication: release pages, the sidebar's hand-written and generated parts, the generated code-reference pages; the Doxygen code reference builds where doxygen is installed |

## Conservation

Any change to a rate kernel or to stoichiometry ships with the conservation residual it produces. In MF-DET the
conservation laws are accumulator rows of the system, so their residuals are at round-off. See
[Conservation laws](Conservation-Laws.md).
