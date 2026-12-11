# Adding a material model

How to add a model to AIMMS: one system, one model, one publication, under `material_models/<class>/<model>/`. To
bring in a model from an existing code, read [Migrating an existing code](Migrating-an-Existing-Code.md) as well.

## Where it goes

`material_models/<class>/<model>/`, in full lower-case words with underscores (Naming rules). Use an
existing class if the model belongs to one ([Material models](Material-Models.md)); a new class needs
`material_models/<class>/vocabulary/` (what a state and a transition mean in that class), its own `README.md` and
`PLAN.md`, and an entry in `validation/tests/test_skeleton.py`, which lists the twelve classes. The tests and locked
references go to `validation/tests/<class>/<model>/`.

## What it must have

The layout of `material_models/microstructure/mean_field_dislocation_density/` is a good model to copy.

| Item | Location | Checked by |
|---|---|---|
| short entry and plan | `README.md`, `PLAN.md` | `test_skeleton.py` |
| the description | `APPLICATION.md` (the name is kept from ENNDS) | `test_simulation_notebooks.py`, for every model with code and a notebook |
| typed ports | `ports.yaml`: `inputs` and `outputs` with `kind`, `unit`, `axes`, `file`; a typed port is `kind: port` with `payload: <name>/<version>` | `test_skeleton.py`; `interfaces/test_internal_interfaces.py` validates every `ports.yaml` against `interfaces/internal/schemas/port.json` |
| model card | `model_card.yaml`: name, class, model, version, status, description, formulation (kind, populations, auxiliary variables, vocabulary, solvers), conserved quantities, lineage, authors, publication, parameter files, locked references (tests, references, lock script, tolerance, reference output), host interfaces, ports | `test_skeleton.py` (the schema `ai_interface/schemas/model_card.json` comes with phase 6) |
| model-builder contract | `physics.yaml` (format `physics: 1`, schema `model_builder/schemas/physics_contract.json`): every driver option as JSON Schema with the driver's default, `x-unit` where units are established, `x-advanced` for numerical tuning, component kinds, study types, presets, observables; geometry, selections and conditions where the model declares them (0.4.7) | `model_builder/test_physics_contracts.py` |
| the network declaration | `model/network_declaration.py`, where the model has a network | the model's tests |
| the driver | `model/simulation_driver.py` (below) | `test_simulation_notebooks.py`, `test_run_provenance_identity.py` |
| inputs | `parameters/` and, where needed, `data/` | |
| example documents | `examples/smoke.aimms` and `examples/reference.aimms`, the driver's presets as model documents | `model_builder/test_example_documents.py`, `test_smoke_from_documents.py` |
| the notebook | `simulations/run_simulation.ipynb`, with `simulations/README.md` | `test_simulation_notebooks.py` |
| one finished run | `simulations/reference_output/<short name>/` | `test_simulation_notebooks.py` |
| studies | `studies/`, where the model has them | |
| tests and locked references | `validation/tests/<class>/<model>/`, its `reference/` and `scripts/` | |
| the paper | `docs/Papers/<model>/` | |
| entries elsewhere | the README's model table, `docs/development_plans/applications/APPLICATIONS.md`, the development plan, the wiki ([Material models](Material-Models.md) and a page of its own) | |

`physics.yaml` and the example documents can be drafted from the driver with `model_builder/tools/write_physics_contract.py`
and `model_builder/tools/write_examples.py`, then edited by hand (units, choices, groups). Defaults must stay equal
to the driver's.

## Rules

- **Three tiers, dependencies upward only.** The engine (`aimms/engine/`) never says cluster, defect,
  dislocation or crack; a model imports `solvers.*` and `geometry.*`, never the engine shims
  (`aimms.engine.solver.*`).
- **No imports between models.** They exchange data through `interfaces/` (ports, adapters, `MaterialState`); a
  within-class import of a shared operator is allowed when the plan says so and the model card lists it under
  `depends_on` (`test_tier_rules.py` checks it).
- **Promotion rule.** Code lives in the model that first needs it, and moves to the class vocabulary, the engine or
  `solvers/` when a second model needs it.
- **Solvers are C++.** New solver work is C++, built with CMake through the compiled-solver bridge into the per-user
  cache, with a `AIMMS_BUILD_*` option in the top-level `CMakeLists.txt`; Python prepares inputs, drives runs, reads
  output and makes figures. Third-party libraries come through `aimms_find_or_fetch` and are registered in
  `backend/libraries/manifest.yaml` with their license ([Third-party libraries](Third-Party-Libraries.md),
  [Writing a compiled kernel](Writing-a-Compiled-Kernel.md)).
- **Options are named strings,** never integers.
- **Every new capability gets a locked reference** and a test that compares against it; any change to a rate kernel
  or to stoichiometry ships with its conservation residual.
- **No run output in the repository.** Only `simulations/reference_output/` and the locked references are tracked;
  tracked paths stay under 190 characters and no file is over 50 MB.

## The driver

`model/simulation_driver.py` provides:

| Name | Role |
|---|---|
| `APPLICATION`, `DEFAULTS`, `PRESETS`, `OUTPUT_ROOT` | the description (with `class` and `model`), the default controls grouped in dictionaries, the presets (`"reference"` and `"smoke"` at least) and the output folder, `scratch_folder("<model>")` from `backend/user_projects.py` (`<projects>/scratch/<model>/runs/`) |
| `build(force=False, verbose=True)` | builds the compiled kernel through the bridge, or reports that there is nothing to build |
| `describe()` | the text of the notebook's description section |
| `configure(preset, **overrides)` | merges and validates the controls |
| `create_output(cfg, executables)` | the timestamped run directory with `provenance.json` and `provenance.md` |
| `run(cfg, output)` | the simulation |
| `gather(cfg, result, output)` | results, figures and the summary |

Make parameters in one place in the driver, so that the main run, an ensemble and a sweep cannot disagree. The
model builder runs the driver through one standard adapter (`model_builder/physics/adapter.py`), as the notebook does;
a model does not write an adapter of its own unless it needs one.

## Ports and couplings

If the model reads or publishes data that another model uses, declare a typed port in `ports.yaml`, with a payload
in `interfaces/internal/schemas/` (a new payload or a new version where columns or units differ). The conversion
between payloads is an adapter in `interfaces/internal/adapters/`, with the physics assumptions written there, a
reference and a test; a participant in `interfaces/internal/participants.py` wraps the driver for the coupling
schedule. Every coupling is tested equal to its models run alone. See [Internal interfaces](Internal-Interfaces.md).

## The notebook

Add the model to `docs/simulation_notebooks/generate_simulation_notebooks.py` and run it. Do not write the notebook
by hand. Commit it without outputs.

## The reference output

From a clean tree (commit first), run the `reference` preset, call `output.finish(summary)`, then
`aimms.engine.observation.simulation_output.publish_reference(run, destination, exclude)`. Use a short folder
name: tracked paths must stay under 190 characters.

## Before committing

```bash
.venv/Scripts/python -m pytest validation/tests/test_tier_rules.py validation/tests/test_skeleton.py validation/tests/test_simulation_notebooks.py
.venv/Scripts/python -m pytest validation/tests/model_builder/test_physics_contracts.py validation/tests/model_builder/test_example_documents.py
.venv/Scripts/python -m pytest validation/tests/interfaces/test_internal_interfaces.py
.venv/Scripts/python -m pytest validation/tests/<class>/<model>
```

Then regenerate the validation reports with the release ([Validation and reports](Validation-and-Reports.md),
