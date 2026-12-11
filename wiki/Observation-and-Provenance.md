# Observation and provenance

The engine's `aimms/engine/observation/` package holds what is measured and what is recorded about each run. It is inherited from ENNDS unchanged. Every run directory in AIMMS, whether made by a driver, a notebook or the [model builder](Model-Builder.md), is a `SimulationOutput` and carries `provenance.json` and `provenance.md`.

| Object | Role |
|---|---|
| `RunRecord` | one run of the engine: times, the state trajectory, and its context |
| `ConservationResidual`, `conservation_residuals` | the balance of every conservation law along a trajectory |
| `LinearObservable`, `family_total`, `moment`, `mean_index`, `distribution` | quantities computed from populations |
| `SimulationOutput` | the timestamped output directory of a model's run, with its provenance |
| `find_runs`, `latest_run` | finding such directories |
| `publish_reference` | copying a finished run into a tracked reference directory |

`RunRecord` and `LinearObservable` are imported from `aimms.engine`; the others from `aimms.engine.observation`.

## RunRecord

`Simulation.run` returns a `RunRecord`.

```python
import json
import tempfile
from pathlib import Path

import numpy as np
from aimms.engine import (ConservationLaw, GraphStateNetwork, LinearObservable, Parameter, ParameterTable,
                                  RateKernel, RunRecord, Simulation, StateFamily, Transition)

network = GraphStateNetwork("chain", ParameterTable([Parameter("k_in", 3.0, "m^-3 s^-1"),
                                                     Parameter("k_1", 2.0, "s^-1"),
                                                     Parameter("k_out", 0.5, "s^-1")]))
A = network.add_family(StateFamily("A", unit="m^-3"))
B = network.add_family(StateFamily("B", unit="m^-3"))
network.add_conservation_law(ConservationLaw("total", {"A": 1.0, "B": 1.0}))
network.add_transition(Transition("inflow", [], [A], RateKernel.constant("k_in", unit="m^-3 s^-1")))
network.add_transition(Transition("conversion", [A], [B], RateKernel.constant("k_1", unit="s^-1")))
network.add_transition(Transition("outflow", [B], [], RateKernel.constant("k_out", unit="s^-1")))

record = Simulation(network, parameters={"k_1": 4.0}).run(end_time=10.0)
record.times.shape, record.values.shape      # (101,), (101, 3)
```

| Member | Contents |
|---|---|
| `times`, `values` | the output times, and one row of unknowns per time |
| `populations(family)` | times × states of one family |
| `auxiliary(name)` | times × components of one [auxiliary variable](Auxiliary-Variables.md) |
| `conservation_residuals` | a `ConservationResidual` per law |
| `positivity(tolerance=0.0)` | the most negative population, and how many entries are below `-tolerance` |
| `summary()` | the network, the formulation label, the time range, success, the largest relative residual per law, positivity |
| `success` | whether the solver reported success |
| `layout`, `families` | the state-vector layout and the state families |
| `manifest` | the context (below) |
| `path` | the directory, once saved or loaded |

### The manifest

| Key | Contents |
|---|---|
| `network` | the network's name |
| `formulation` | the formulation's `describe()`: label, class and options |
| `solver` | the solver's `describe()`: class and settings |
| `system` | the compiled system's `describe()`: numbers of unknowns, populations and transitions |
| `parameters` | every parameter with its value, unit, symbol, description and source |
| `parameters_overridden` | the names overridden for this run |
| `solver_success`, `solver_message`, `solver_statistics` | what the solver reported |
| `provenance` | `created` (UTC), `engine_version`, `git_commit`, `git_dirty`, `python`, `platform`, `numpy`, `scipy` |

The git commit is `None` outside a repository.

### Save and load

```python
scratch = Path(tempfile.mkdtemp())

directory = record.save(root=scratch / "runs")          # <root>/<UTC YYYYMMDD_HHMMSS>_chain/
sorted(p.name for p in directory.iterdir())             # ['manifest.json', 'trajectory.npz']

loaded = RunRecord.load(directory)
np.array_equal(loaded.values, record.values)            # True
loaded.conservation_residuals["total"]                  # the residuals are available again
```

`save(directory=None, root="runs", label=None)`:

- With no argument, it writes `runs/<UTC time>_<network name>/` under the current directory. `runs/` is not tracked by git.
- `label` replaces the network name. `directory` gives the whole path.
- The directory must not exist: a record is never overwritten.

| File | Contents |
|---|---|
| `trajectory.npz` | `times`, `values`, and the conservation weights |
| `manifest.json` | the manifest above, plus the layout, the families, the names of the conservation laws, the accumulator indices and the summary |

## Conservation residuals

For each law with weights w, the formulation integrates an accumulator A_w beside the populations. It holds the net inflow minus outflow of the weighted quantity. The residual is

```text
r(t) = w·c(t) − w·c(0) − (A_w(t) − A_w(0))
```

```python
residual = record.conservation_residuals["total"]
residual.max_relative               # at round-off for a correct assembly
residual.total[-1], residual.accumulated[-1]
```

| Member | Contents |
|---|---|
| `law` | the law's name |
| `total` | w·c(t) |
| `accumulated` | A_w(t) − A_w(0) |
| `residual` | r(t) |
| `scale` | the larger of max \|w·c\| and max \|A_w\| |
| `max_absolute`, `max_relative` | the largest \|r\|, and that divided by `scale` |

In a stochastic trajectory every event adds `w·ν` to the accumulator, and the residual is exactly zero. `conservation_residuals(values, weights, accumulator_index)` computes the same from arrays. The meaning of a residual is on [Conservation laws](Conservation-Laws.md).

Any change to a rate kernel or to stoichiometry ships with the conservation residual it produces.

## Observables

```python
weighted = LinearObservable("weighted", {"A": 1.0, "B": 2.0})
weighted.evaluate(record.values, record.families)[-1]   # A + 2 B at the last time
```

`LinearObservable(name, weights, unit=None, description="")` is a named linear functional of the populations. Its weights are given like those of a conservation law: per family, a scalar, an array or a callable of the axis values. `network.add_observable(observable)` stores it with the network.

| Function (`aimms.engine.observation`) | Returns |
|---|---|
| `family_total(populations)` | the sum over a family's states, at every time |
| `moment(populations, family, axis, order)` | the raw moment `Σ x^order c(x)` along one axis |
| `mean_index(populations, family, axis)` | the population-weighted mean index along one axis |
| `distribution(populations, family)` | populations reshaped onto the family's axes |
| `negative_populations(values, n_populations, tolerance)` | the positivity check used by `record.positivity` |

## SimulationOutput

Every model's driver writes one directory per run under its `OUTPUT_ROOT`, `<projects>/scratch/<model>/runs/` in the user's projects folder outside the repository (`AIMMS_PROJECTS`, default `~/AIMMS_projects`; `backend.user_projects.scratch_folder`). A run of the model builder goes under `<projects>/<project>/runs/` instead: the worker points the driver's output root there. `SimulationOutput` makes that directory and keeps its provenance.

```text
<UTC YYYYMMDD_HHMMSS>_<git commit, 7 characters>[-dirty]_<tag>/
    provenance.json     machine-readable
    provenance.md       the same, for reading
    resolved.aimms      model-builder runs: the frozen document of this run
    status.json         model-builder runs: the run's status
    ...                 the model's results, tables and figures
```

The drivers add the AIMMS identity of the model to the record (`provenance.json` key `model`, for example `material_models.continua.polycrystal_plasticity`, from `APPLICATION["model"]`), without changing the engine. A coupled study of the model builder writes one run directory with `coupling_record.json` (every read with its snapshot version) and one folder per running physics.

```python
from aimms.engine.observation import (SimulationOutput, find_runs, latest_run, publish_reference,
                                              repository_root)

parameter_file = scratch / "input.txt"
parameter_file.write_text("T = 573\n")

output = SimulationOutput.create(scratch / "output", "example_application", tag="first run",
                                 configuration={"RUN": {"end_time": 10.0}}, overrides={"k_1": 4.0},
                                 inputs={"parameters": parameter_file}, repository=repository_root())
json.loads((output.path / "provenance.json").read_text())["status"]     # 'running'

output.write_table("populations.csv", {"time": record.times, "A": record.populations("A")[:, 0]})
output.write_arrays("trajectory", times=record.times, values=record.values)
output.write_json("summary.json", record.summary())
output.finish({"final_B": float(record.populations("B")[-1, 0])})

provenance = json.loads((output.path / "provenance.json").read_text())
provenance["status"], provenance["files"]
# ('completed', ['populations.csv', 'trajectory.npz', 'summary.json'])
```

`SimulationOutput.create(root, application, tag=None, configuration=None, overrides=None, inputs=None, executables=None, repository=None)`:

- The directory name is made from the time, the commit and the tag (the application's name when there is no tag). Characters that are not letters, digits or `._+-` become `-`. An existing name gets a numeric suffix; a run directory is never overwritten.
- `provenance.json` is written when the directory is created and rewritten by `finish`. An interrupted run therefore still says what it was: its status stays `running`.

### What provenance.json holds

| Key | Contents |
|---|---|
| `application`, `tag`, `directory` | what was run, and the directory's name |
| `status` | `running`, `completed` or `failed` |
| `started`, `finished`, `wall_seconds` | UTC times and the wall time |
| `configuration` | every control and parameter setting |
| `overrides` | the overrides, listed separately |
| `inputs` | for each input file, its path and SHA-256 |
| `executables` | for each compiled executable, its path and SHA-256 |
| `repository` | `git_commit`, `git_dirty`, `engine_version` |
| `machine` | `system`, `release`, `machine`, `processor`, `cpus`, `python` |
| `libraries` | the versions of `python`, `numpy`, `scipy` |
| `summary` | the summary the driver passes to `finish` |
| `model` | the AIMMS model, added by the driver |
| `files` | every file written into the directory |

### Writing results

| Method | Writes |
|---|---|
| `output.file(name)` | returns a path inside the run directory (parent directories are created) |
| `output.write_json(name, data)` | a JSON file |
| `output.write_arrays(name, **arrays)` | a compressed `.npz` |
| `output.write_table(name, table)` | a CSV from a pandas DataFrame, or from a mapping of equal-length columns |
| `output.save_figure(figure, name, dpi=150)` | a figure (`.png` unless the name has a suffix) |
| `output.adopt(path)` | records a file that application code wrote itself |
| `output.finish(summary=None, status="completed")` | records the summary, the wall time and the status; lists every file; rewrites the provenance |

## find_runs and latest_run

```python
find_runs(scratch / "output") == [output.path]          # True: oldest first
latest_run(scratch / "output") == output.path           # True
latest_run(scratch / "nothing")                         # None
```

`find_runs(root, pattern="*")` returns the directories under `root` that hold a `provenance.json`, oldest first (names start with the time). `latest_run` returns the last one, or `None`.

## publish_reference

A run directory is not in the repository. A reference copy is, so that a checkout carries one complete example of what the model writes.

```python
report = publish_reference(output.path, scratch / "reference_output" / "first", exclude=("trajectory.npz",))
report["kept"], report["omitted"]                       # 4, ['trajectory.npz']
```

`publish_reference(run, destination, exclude=(), largest_file_megabytes=40.0)`:

- `exclude` holds glob patterns relative to the run. Any file above `largest_file_megabytes` is left out as well.
- What was left out is listed, with sizes, in `REFERENCE.md` beside the copy.
- The run must have completed (`ValueError` otherwise).
- The destination must not exist (`FileExistsError`): a reference is replaced by publishing under a new name, never overwritten.

Each model keeps one finished run in `simulations/reference_output/<short name>/`. Use a short folder name: tracked paths must stay under 190 characters. Publish from a clean tree, after `output.finish(summary)`.

## Read more

- Code: `observation/run_record.py`, `observation/simulation_output.py`, `observation/conservation_residuals.py`, `observation/observables.py`, `backend/user_projects.py`
- Tests: `validation/tests/test_serialization_and_records.py`, `validation/tests/test_simulation_support.py`, `validation/tests/test_run_provenance_identity.py`
- Wiki: [Mean-field formulation](Mean-Field-Formulation.md), [Running a simulation](Running-a-Simulation.md), [Model builder](Model-Builder.md), [Validation and reports](Validation-and-Reports.md), [Conservation laws](Conservation-Laws.md), [Glossary](Glossary.md)
