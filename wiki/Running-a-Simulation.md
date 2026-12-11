# Running a simulation

A material model is run in one of two ways, and both call the same driver (`model/simulation_driver.py`) with the same settings:

| Way | Use it for | Writes to |
|---|---|---|
| a **model document** (`.aimms`), run with `aimms run` or through `aimms.builder.Model` | studies, sweeps, ensembles, coupled models, results and exports; a record of every edit | `<projects>/<project>/runs/` |
| the **driver from Python** or the model's notebook `simulations/run_simulation.ipynb` | one run of one model, scripting, development | `<projects>/scratch/<model>/runs/` |

`<projects>` is the user's projects folder, outside the repository: `AIMMS_PROJECTS`, or `~/AIMMS_projects` by default (`backend/user_projects.py`). Nothing a run writes goes into the repository; `simulations/output/` is retired since 0.3.1.

The folder may be grouped by subject (2026-11-12): a project kept in `<projects>/<group>/` is found there (`project_folder`), and since 1.0.65 so is a model's own folder, so that a driver run goes to `<projects>/<group>/<model>/runs/` when a group holds the model's folder (`scratch_folder(model)`); a model in no group stays in `scratch/<model>/` (see [Installation](Installation.md#the-projects-folder)).

## From a model document

A model document is YAML: parameters with units, components (a material point, a mesh, a network) with their physics, and studies. Each of the seventeen models with a driver has `examples/smoke.aimms` and `examples/reference.aimms`, its driver's presets as documents, and a short notebook, `simulations/run_document.ipynb` (since 0.5.17), that loads one, runs it and plots what it observes; `model_builder/examples/` has documents across models (the chain cluster dynamics -> discrete DD -> material point, the zirconium cube, a grain network, an ensemble with plots and exports).

```yaml
aimms_document: 2
name: polycrystal_plasticity_smoke
components:
- id: polycrystal_plasticity
  kind: material_point
  physics:
  - id: model
    model: continua/polycrystal_plasticity
studies:
- id: smoke
  steps:
  - physics: [model]
    type: quasi_static_loading
  preset: smoke
```

From the shell (the `aimms` command is installed by `pip install -e .`):

```bash
aimms new-project first --from continua/polycrystal_plasticity/examples/smoke.aimms
aimms check ~/AIMMS_projects/first/first.aimms     # every check of the compiler, before anything runs
aimms run   ~/AIMMS_projects/first/first.aimms     # check, compile and run; --study <id> runs one study
```

`new-project` makes `<projects>/<name>/` with `<name>.aimms`, `inputs/`, `runs/` and `docs/`; `--root` names another projects folder. `run` prints each run directory.

From Python:

```python
from aimms.builder import Model, load

m = Model("eurofer97_773K")                       # the project <projects>/eurofer97_773K
m.parameters["T"] = "773.15 K"
cd = m.components.material_point("point").physics.add(
    "microstructure/mean_field_cluster_dynamics/eurofer97", id="cd")
cd.options["PHYSICS.cascade"] = "fusion"
study = m.studies.add("smoke", physics=cd, type="time_dependent", preset="smoke")
m.check()                       # names the node and the setting at fault
runs = study.run()              # <projects>/eurofer97_773K/runs/<UTC>_<commit>_smoke/
m.save()                        # <projects>/eurofer97_773K/eurofer97_773K.aimms

m = load("<projects>/first/first.aimms")                # an existing document (give the full path)
m.run()                                                 # every study; m.run(["smoke"]) for one
```

Options are grouped by the driver's dictionaries (`PHYSICS`, `SOLVER`, ...); an option not written takes the driver's default through the preset. Quantities carry their unit and must be in the unit the model declares in its `physics.yaml`; units are compared, never converted. Each run is made by the model's driver in a worker process. See [Model builder](Model-Builder.md) for sweeps, ensembles, couplings, conditions, results, undo and redo, and the notebook panel.

## From Python, through the driver

Every driver provides `APPLICATION`, `DEFAULTS`, `PRESETS`, `OUTPUT_ROOT`, `build`, `describe`, `configure`, `create_output`, `run` and `gather`:

```python
from material_models.continua.polycrystal_plasticity.model import (
    simulation_driver as driver)

executables = driver.build()                       # the C++ kernel, built and started once
cfg = driver.configure("reference",                # defaults, then the preset, then these dictionaries
                       GRAINS={"count": 64},
                       PARAMETER_OVERRIDES={"kocks_mecking.k1": 120.0})
output = driver.create_output(cfg, executables)    # <projects>/scratch/polycrystal_plasticity/runs/...
result = driver.run(cfg, output)
summary = driver.gather(cfg, result, output)
output.finish(summary)
print(output.path)
```

`configure` raises on an unknown dictionary, key or choice before anything expensive runs.

## The notebooks

Each model with a driver has `simulations/run_simulation.ipynb`. Open it with the `.venv` environment as its kernel and run the cells in order. The notebooks share eight sections:

| § | Section | What it does |
|---|---|---|
| 1 | Environment | finds the repository root from the notebook's own folder; nothing depends on the machine |
| 2 | Build | configures and builds the compiled kernel and starts it once, or reports that there is nothing to build |
| 3 | The application | its class, formulation, system and source |
| 4 | **Control parameters** | `PRESET` and the control dictionaries; only the settings you change need entries |
| 5 | **Material and input parameters, and their overrides** | the parameter set, and `PARAMETER_OVERRIDES` applied on top of it |
| 6 | Validate | an unknown key or an inconsistent setting raises here |
| 7 | Run | the simulation |
| 8 | Gather the output | results, figures and provenance |

You normally edit only §4 and §5. All notebooks come from one template, `docs/simulation_notebooks/generate_simulation_notebooks.py`; edit the template or a model's entry there, run it, and commit the notebooks without outputs.

Headless, with a preset taken from the environment:

```bash
GSD_SIMULATION_PRESET=smoke .venv/Scripts/python -m nbconvert --to notebook --execute \
    --ExecutePreprocessor.timeout=-1 --output-dir <scratch> \
    material_models/<class>/<model>/simulations/run_simulation.ipynb
```

On Windows set `PYTHONIOENCODING=utf-8` first. (The `GSD_` prefix of settings is kept from ENNDS.)

## Presets

`PRESET` (or a study's `preset:`) names a configuration of the driver. Every model has `"reference"` and `"smoke"`; some have more.

| Model | `reference` | `smoke` | Others |
|---|---|---|---|
| EUROFER 97 cluster dynamics | RadCluster's reference case to 40 dpa | RadCluster's short grid to 2 dpa, about 30 min | |
| Zircaloy spatial cluster dynamics | the B1 march on the 200 nm cube (`zircaloy/cube_200nm`) to 10 dpa, on the provisional parameters | the B1 march on the coarsest unit cube scaled to 200 nm, to 1e-3 dpa | `surrogate_reference`, `surrogate_smoke` (the uniform surrogate) |
| Dislocation-density material point | 500 strain-controlled cycles at Δε = 1.0 % | three cycles | `creep_reference` |
| Polycrystal plasticity | 16 grains, Kocks–Mecking law, 100 steps, seconds | 4 grains, 10 steps | `orowan_reference`, `dislocation_density` |
| Discrete DD | the driver's default configuration | 3 steps | `galerkin`, `closed_source`, `closed_energy`, `source_pair_junction`, `periodic_forest`, `irradiated_iron`, `micropillar_900K`, `micropillar_900K_no_image` |
| Vertex grain growth | the driver's default network | 60 grains, short | `stage_two_smoke` |
| Stochastic lattice grain growth | the driver's default lattice | a 64-cell lattice, 150 grains | |
| Brittle fracture | the workbook's disk case grown to its stop | two growth steps | `frozen_source`, `flaw_population`, `closure_conserving`, `kinking_growth`, `inclined_crack` |
| Woven composite | the fine coupon | the fast coupon, two ensemble coupons | `calibrated` |
| Z-pinch heat flux | the source's reference case | a 2 µs run | `century`, `century_axial` |

Each driver's module docstring and each `simulations/README.md` describe its presets and outputs.

## What a run writes

```text
<projects>/scratch/<model>/runs/<UTC YYYYMMDD_HHMMSS>_<commit>[-dirty]_<tag>/    a driver or notebook run
<projects>/<project>/runs/<UTC YYYYMMDD_HHMMSS>_<commit>[-dirty]_<tag>/          a model-builder run
```

In a folder grouped by subject, `scratch/<model>` is `<group>/<model>` and `<project>` is `<group>/<project>` for the folders kept in a group.

The tag is the driver's `OUTPUT["tag"]` (each driver has a default made from its settings), and for a model-builder run the study's id, with the sweep value or the seed of the point. A run directory is never overwritten: a name that exists gets a numeric suffix.

| File | Contents |
|---|---|
| `provenance.json`, `provenance.md` | every setting and override; the input files and executables with their SHA-256; the git commit and whether the tree had uncommitted changes; the engine version; the machine and library versions; the wall time, the status and the run's summary |
| `resolved.aimms`, `status.json` | model-builder runs only: the frozen document of this run, and its status |
| `coupling_record.json` | coupled studies only: every read with its snapshot version, for the replay |
| results and `figures/` | the model's own tables and figures; each `simulations/README.md` lists them |

To find runs:

```python
from aimms.engine.observation import find_runs, latest_run
from aimms.platform.user_projects import scratch_folder

latest_run(scratch_folder("polycrystal_plasticity"))
```

See [Observation and provenance](Observation-and-Provenance.md).

## Reference outputs

Each model keeps one finished run in `simulations/reference_output/<short name>/`, tracked by git, so that a checkout shows what a run writes without running it. It is made with `publish_reference(run, destination)` from `aimms.engine.observation`, from a clean tree.
