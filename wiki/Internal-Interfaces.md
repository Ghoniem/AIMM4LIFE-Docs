# Internal interfaces

How AIMMS models exchange data while they run: in memory, through typed ports, without a file round trip and
without a copy by default. Released in Version 0.4.0 (phase 4 of the development plan); the code is
in `interfaces/internal/`. Since Version 0.4.7 a coupled chain can also be written in a model
document and run through the [Model builder](Model-Builder.md).

## The pieces

| Piece | File | What it is |
|---|---|---|
| `MaterialState` | `material_state.py` | the state of one **region** (as in COMSOL): named columns, each with a unit (the engine's notation), an element type, axes, a shape and a payload schema, plus attributes (scalars and labels). A producer writes a column in place; `publish(time)` makes an immutable, versioned `Snapshot` whose arrays are read-only views of the producer's memory. `schema()` gives an Arrow-compatible schema |
| payload | `schemas/payloads.py` | what a port carries, with a version: `size_distribution/1` (the exchange record of cluster dynamics), `discrete_loops/1`, `forest_hardening/1`, `hardening_parameters/1`; since 1.6.0 `surface_heat_flux_history/1` (the heat-flux pulse on a cathode, made from a run directory by `surface_heat_flux_records.py`, which imports no model); since 1.6.4 `surface_load_history/1` (that pulse as the load on a named face of the cathode, written by the adapter `heat_flux_history_to_surface_load`: the footprint, the erosion closure for the film's and the wall's material, the constants the two models share; `surface_load_records.py` holds its checks, the step averages that conserve the fluence, and its Arrow snapshots); since 1.6.6 `structural_state/1` (one state of the cathode's structural model: displacements, stresses and utilizations of the solids, the skin's layers and the struts, SI); since 1.6.5 `temperature_field/1` (the cathode's temperatures at solid, strut and lithium nodes at recorded times) and `wall_heat_exchange/1` (the heat through each link to a wall), and the adapter `liquid_metal_state_to_exchange_ports` (strut and wall exchange in a liquid metal's conduction limit; it refuses Pr >= 0.7), `cathode_surface_return/1` and `nose_film_state/1`; the participant `RecordedHeatFluxPulse` replays a recorded run of the heat-flux model or makes a fresh one, and `coupled_studies/cathode_nose_heat_pulse.py` drives the [cathode model](Cathode-Model.md)'s nose column from it (synchronous, staggered, one way); since 1.6.7 `lithium_network_flow/1` and `impurity_source_history/1` (with the adapter `surface_return_to_impurity_source`), the cathode's participants `CathodeHydraulicNetwork`, `CathodeNoseAndHeatTransfer` and `CathodeStructure`, the participant `AxialHeatFluxPulse` (the heat-flux model's axial variant with a lithium source, route A), and `coupled_studies/cathode_pulse.py` (the coupled pulse, the train of pulses, level 2 and the replay). A change of columns or units is a new version |
| port schema | `schemas/port.json` | the schema every `ports.yaml` is validated against; a typed entry is `kind: port`, `payload: <name>/<version>` |
| record conversion | `payload_io.py` | a format-1 record into a state and back, bit for bit |
| port, connection | `ports.py` | typed ports read from `ports.yaml`; `Connection` (mode, scheme, adapter, `max_lag`, tolerance, cadence); `bind`, the check before anything runs |
| adapter | `adapters/` | the registry and the tested functions that convert one payload into another: the only place where the physics assumptions of a coupling are written, each with a reference and a test. Adapters declare the units of their settings |
| schedule | `schedule.py` | runs the participants in the modes their connections state, records what every read used, and replays a run from its record |
| participants | `participants.py` | the drivers of the coupled models wrapped for the schedule (`ClusterDynamics`, `DiscreteDD`, `MaterialPoint`), and recorded producers of results already computed (`RecordedSizeDistribution`, `RecordedForestHardening`, `RecordedPayload`; the `RECORDED` table) |
| C++ view | `include/aimms/material_state.hpp`, `material_state_pybind.hpp` | typed spans over the producer's memory; `require` and `number` refuse a wrong unit, rank, element type or name |

**Layers.** `material_state.py`, `payload_io.py` and `schemas/` import no model, so a model may publish through
them. The adapters, the participants and the schedule sit above the models and may call their functions. Models
never import one another.

**Buffers.** Each `MaterialState` holds a pool of buffer sets. A buffer set is reused only when no snapshot or view of
it is alive (each view holds a lease); a column not written in a step is carried forward by one copy. Buffers across
processes (`interfaces/internal/buffers/`) are planned for phase 5.

## What `bind` checks

Before a coupled run starts, `bind` names every problem it finds: unknown ports and wrong directions, payload
mismatches (with the adapters registered for that pair), a wrong adapter, two feeds of one input, feedback loops
whose connections disagree on mode or scheme, an asynchronous connection in an iterated loop, and a negative
`max_lag`.

## Run modes, per connection

Every connection states its mode. In a model document (format 2) the chain of the two couplings reads:

```yaml
multiphysics:
- from: cluster_dynamics.loop_distribution
  to: dislocation_dynamics.initial_loops
  adapter: size_distribution_to_discrete_loops
  mode: synchronous
  scheme: staggered
- from: dislocation_dynamics.forest_hardening
  to: material_point.hardening
  adapter: forest_hardening_to_law_parameters
  mode: synchronous
  scheme: staggered
```

(from `model_builder/examples/eurofer97_dd_material_point_chain.aimms`).

- **Synchronous, staggered**: the models advance in one thread, in the participants' order (Gauss-Seidel); a
  consumer after its source reads this step's value, one before it reads the previous step's.
- **Synchronous, iterated**: the steps of a feedback loop restart from checkpoints until the exchanged values change
  by less than the tolerance.
- **Asynchronous**: one thread per participant; a consumer reads the newest snapshot within `max_lag` (a model time
  in `Connection`; coupling steps in a model document). A synchronous connection in a threaded run waits for exactly
  its ordered version.

Every read is recorded; `replay` reproduces a run from its record, and an asynchronous run replays synchronously,
bit for bit. Adapters run once per source snapshot.

## The two couplings

| Coupling | Adapter | What crosses | Tested against |
|---|---|---|---|
| EUROFER 97 cluster dynamics -> discrete DD | `size_distribution_to_discrete_loops` | the loop distribution, drawn as prismatic loops in a DD cell through DD's own `draw_loops` (in the consumer's Burgers vector; both magnitudes recorded) | the `irradiated_iron` preset reading the same record from its file: trajectory, history, junction decisions and events bit for bit (25 loops) |
| discrete DD -> material point | `forest_hardening_to_law_parameters` | the forest and dispersed-barrier coefficients of DD (`model/hardening_measures.py`), mapped onto the law's existing `sigma_o = M tau_f`, `xi = M alpha`, and `N_p`, `r_p` matching the dispersed-barrier stress; the law is unchanged | the material-point smoke run with the same parameters given by hand: every file bit for bit; the dispersed-barrier stress reproduced to 1e-14 |

The typed ports are EUROFER 97 `loop_distribution`; discrete DD `initial_loops` and `forest_hardening`; material
point `hardening`.

In the model-builder chain the DD hardening is the loops' obstacle hardening from their measured row strength (loop-obstacle-strength steps L2 and L4: `data/loop_obstacle_strength.json`, evaluated by discrete DD at the loops it receives; at 2 dpa alpha_obstacle = 0.275 over both loop families, 18.0 MPa resolved), with the statistical factor 0.81 and the root-sum-square of the two families assumed until the random fields (L3) measure them. From 0.4.7 to 0.5.5 it was a recorded file,
`material_models/microstructure/discrete_DD/data/forest_hardening_assumed_eurofer97_2dpa.json`, assumed
(alpha_obstacle = 0.4); a document can still name such a file through `recorded_outputs`. Since 0.4.7 the `ClusterDynamics` participant can also run the EUROFER 97 driver instead of
reading a record, and publishes its distribution at initialization.

## Cost

Measured on the development machine (CI checks the same bounds on Linux, macOS and Windows,
`validation/benchmarks/coupling/overhead.py`): a port read 0.37 us; the adapter from 300 to 3000 bins x3.8 (one
pass: x10); the schedule 133 us per coupling step, 0.09 % of a discrete-DD step (budget 1 %).

## Tests

`validation/tests/interfaces/`: `test_internal_interfaces.py` (state, payloads, binding), `test_coupling_schedule.py`
(staggered against the arithmetic by hand, iterated against the implicit coupled solution to 1e-12, asynchronous
replay), `test_couplings.py` (the two couplings against the models run alone), `test_material_state_cpp.py` (the C++
view reads the NumPy memory itself) and `test_coupling_overhead.py`. CI's fast tests run this folder without the two
coupled runs of the compiled models.

## Not yet

- Exchange across processes (Apache Arrow IPC or shared memory): phase 5, with the finite-element hosts
  ([External interfaces](External-Interfaces.md)).
- A loop set of varying size across coupling steps; a discrete-DD participant that relaxes a network it is given.
