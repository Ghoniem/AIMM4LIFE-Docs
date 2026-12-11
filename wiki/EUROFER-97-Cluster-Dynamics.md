# EUROFER 97 cluster dynamics

`material_models/microstructure/mean_field_cluster_dynamics/eurofer97/`
(Python package `material_models.microstructure.mean_field_cluster_dynamics.eurofer97`)

Class: [Radiation damage](Radiation-Damage.md). Status: ported in 0.2.0 from ENNDS
`application_fields/radiation_damage/eurofer97_cluster_dynamics` (tag `aimms-freeze`) without a change of physics;
RadCluster `cf62e56` lineage. Files: `README.md`, `APPLICATION.md` (the full description inherited from ENNDS),
`PLAN.md`, `physics.yaml`, `ports.yaml`, `model_card.yaml`.

## The system

EUROFER 97, a reduced-activation ferritic–martensitic steel, under fission or fusion irradiation. The question is the
evolution of the dislocation-loop and cavity populations, and the swelling. The unknowns are the concentrations
(atomic fraction) of self-interstitial clusters and loops, of vacancy clusters and cavities, and the helium held in
cavities. Time is in seconds.

## The network

The model declares the system twice, for two purposes.

### The EUROFER 97 graph (`model/network_declaration.py`)

`declare_network(input_data, reaction_rates, equations=..., cascade=...)` builds the EUROFER 97 reaction
admissibility graph and declares each of its edges to the engine through the class vocabulary.

**Populations and state families.**

| Population | Polarity | Sizes | Engine family |
|---|---|---|---|
| `bulk-111` | self-interstitial | from 1; mobile up to `i_mobile`. Glissile ½⟨111⟩ loops and the small mobile clusters; it holds the monomer pool and receives all cascade production | `SIA` |
| `bulk-100` | self-interstitial | from `n_loop_min` (default 4); sessile ⟨100⟩ loops | `SIA100` |
| `bulk` | vacancy | from 1; mobile up to `v_mobile` | `VAC` |

Helium is the single resolved gas.

**Transitions.** The graph has 24 edge families, each one of the vocabulary's reaction classes (ten in 1.0.29, eleven since 1.0.31):

| Kind | Edges |
|---|---|
| inflow | cascade sources of self-interstitials and of vacancies |
| conversion | thermal monomer emission (P5) from ½⟨111⟩ loops, ⟨100⟩ loops and cavities; the unary ½⟨111⟩ → ⟨100⟩ transformation |
| interaction | recombination (P1); cavity growth and shrinkage by monomers (P2); loop growth and shrinkage (P3), for both loop populations; coalescence of ½⟨111⟩ clusters, of vacancy clusters, the ½⟨111⟩ junction reaction and absorption of ½⟨111⟩ by ⟨100⟩ loops; vacancy–interstitial annihilation for both loop populations; trap mutation (P7) |
| outflow | fixed sinks (P4): dislocations, grain boundaries and precipitates |

The radiation re-solution edge (P8) is a solute-trapping edge. It needs a composition axis that this declaration does
not materialize, so 23 of the 24 edges are translated and P8 is listed as untranslated.

**Conservation law.** Signed defect content, $q = \chi n$.

**Kernels.** Every kernel is an array already computed by `ReactionRates`; the declaration recombines them and
derives no rate. The same-polarity coalescence kernel is

```math
K_{n,n'} = \frac{8\pi\,(\xi_n + \xi_{n'})\,(D_n + D_{n'})}{\Omega^{2/3}}, \qquad \xi_n = \left(\frac{3n}{8\pi}\right)^{1/3},
```

with $`D_n`$ the effective diffusivity (zero for sessile sizes) and $\Omega$ the atomic volume.

### The production equations (`model/production_network.py`)

`declare_production_network(P)` is the Python specification of the C++ right-hand side `rhs_case2` in
`model/rate_kernels.cpp`: discrete sizes, fission (helium case 2), quasi-steady free helium, the full system. It reads
the coefficients the C++ solver receives (`compiled_solver_bridge.solver_parameters(sim, cfg)`), so both see the same
numbers.

**States.**

| Family | Meaning |
|---|---|
| `SIA[n]`, $n = 1 \ldots I$ | self-interstitial clusters |
| `VAC[m]`, $m = 1 \ldots V$ | vacancy clusters |
| `helium_in_cavities` | the helium held in cavities |
| `SIA_beyond_grid`, `VAC_beyond_grid` | the defect content of products larger than the size axis. The C++ drops these products; the declaration keeps their content, so that signed defect content is a declared conservation law. The cluster populations are the same |

**Transitions.**

| Channel | Kind |
|---|---|
| production | inflow |
| self-interstitial emission, $`I_{n+1} \to I_n + I_1`$ | conversion |
| vacancy emission, $`V_{m+1} \to V_m + V_1`$, corrected for helium pressure | conversion |
| self-interstitial coalescence, $`I_t + I_p \to I_{t+p}`$, mobile projectile $p$ | interaction |
| vacancy coalescence | interaction |
| annihilation by mobile vacancies | interaction |
| absorption of mobile self-interstitials by cavities | interaction |
| loop–loop coarsening, a gated pair sum over sessile loops | interaction |
| fixed sinks | outflow |
| cavity sweeping (zero unless the channel is on) | outflow |
| helium uptake, emission and loss | inflow and outflow |

The production network has 514,512 transition members (the acceptance test uses $I = V = 1000$).

**Conservation laws.**

```math
Q = \sum_{n} n\,c^{I}_{n} - \sum_{m} m\,c^{V}_{m} + R_I - R_V ,
```

where $`R_I`$ and $`R_V`$ are the two beyond-grid reservoirs. Production and the fixed sinks change $Q$; no other
transition does. The second law is `helium_in_cavities`.

**Auxiliary variables.** None. The conservation laws are accumulator rows of the stoichiometric matrix.

### Governing equations

```math
\frac{d\mathbf{c}}{dt} = \mathbf{S}\,\mathbf{J}(\mathbf{c}, t), \qquad J_e = K_e\,\varphi_e(\mathbf{c}), \qquad \varphi_e = \prod_{v \in e} \max(c_v, 0).
```

Rate laws that need an aggregate (the total vacancy content, the quasi-steady helium pool, the peak used by the
loop-coarsening gate) read whole families; the Jacobian treats those reads as frozen.

## Formulation and solver

| Item | Choice |
|---|---|
| formulation | [MF–DET](Mean-Field-Formulation.md): one equation per size (`"discrete"`), or discrete sizes up to `i_discrete` and `v_discrete` followed by logarithmic bins that carry moments (`"bin_moment"`); see [Size-space reduction](Size-Space-Reduction.md) |
| helium | fission selects the decoupled reduction (case 2); fusion the mean-field reduction (case 1) |
| production solver | the C++ program built from `model/CMakeLists.txt`: `model/stiff_ode_integration.cpp` (parameter file, outputs, sliding windows, concentration floor, diagnostics) hands the right-hand-side kernel of `rate_kernels.cpp` to the AIMMS CVODE driver, `solvers/deterministic/ode/cvode` (static library `aimms_cvode_driver`), through the C ABI `solvers/include/aimms/ode_kernel_abi.h`. Linear solvers: GMRES with a Jacobi or Woodbury preconditioner, KLU, band or dense. The split (0.3.0) reproduces the previous outputs bit for bit. Since 1.0.41, KLU on the discrete fission equations with quasi-steady helium uses the kernel's exact Jacobian (`jacobian_case2`) and reaches 2 dpa 3.6 times faster than the default, and since 1.0.43 KLU on the bin-moment fission equations of the presets (`jacobian_bin_moment`) reaches 2 dpa on the `smoke` preset in 55.6 s against 512.6 s. **Since 1.0.43 the default is `linsol = "automatic"`**: KLU on the analytic Jacobian where the build has KLU and the configuration has the Jacobian, else GMRES with Woodbury as before; the run records its choice (`linear_solver` in `provenance.json`). See Version 1.0.43; two more opt-in options are `restart_step = "continued"` and `mobile_species = "algebraic"` (SUNDIALS IDA). See Version 1.0.41. See [Compiled kernels](Compiled-Kernels.md) and [Stiff integration](Stiff-Integration.md) |
| specification | the declared networks, integrated by the engine's stiff integrator (the Python BDF, `solvers/deterministic/ode/bdf`, is the locked reference) |
| agreement | `solver.exe --evaluate_rhs=<state>` evaluates one C++ right-hand side for comparison with the declaration |

**The self-interstitial emission monomer.** RadCluster `cf62e56` moves an emitting cluster down one size but does not
return the emitted monomer to $`I_1`$. `sia_emission_monomer = "returned"` (the default) conserves; `"dropped"`
reproduces the frozen arithmetic bit for bit. A transition that loses content cannot be declared to the engine, so
the declaration always has the conserving form.

## Options and presets

The driver's `DEFAULTS` (`model/simulation_driver.py`), mirrored option by option in `physics.yaml`
(`validation/tests/model_builder/test_physics_contracts.py` checks them):

| Dictionary | Keys and defaults |
|---|---|
| `DOMAIN` | `I` 80000, `V` 20000, `i_mobile` 5, `v_mobile` 5, `i_discrete` 100, `v_discrete` 5, `I_bin` 18, `V_bin` 20 |
| `PHYSICS` | `solver_mode` `"full_system"` (or `"active_window"`), `equations` `"bin_moment"` (or `"discrete"`), `cascade` `"fission"` (or `"fusion"`), `shape_function` `"linear"` (or `"lognormal"`, `"constant"`), `he_kinetics` `"quasi_steady_state"` (or `"dynamic"`), `C_floor` 1e-25, `sia_loop_split` True, `n_loop_min` 4, `sia_emission_monomer` `"returned"` (or `"dropped"`) |
| `SOLVER` | `t_span` [1e-6, 4e8] s (4e8 s is 40 dpa at 1e-7 dpa/s), `n_points` 40, `log_time` True, `rtol` 1e-5, `atol` 1e-20, `timeout_s` 172800, `points_per_segment` 10, `max_doublings` 0, `boundary_threshold` 0.05, `solver_method` {`linsol` `"automatic"` (KLU on the analytic Jacobian where it can, else GMRES; since 1.0.43), `preconditioner` `"Woodbury"`, `window_width` 10, `concentration_threshold` 1e-22, `window_pad` 20} |
| `MATERIAL` | `workbook` None (`parameters/input_parameters.xlsx`) |
| `PARAMETER_OVERRIDES` | empty; any workbook symbol (`T`, `eta`, `rho_d`, `Z_i`, ...), placed in the workbook dictionary that holds it after the workbook is read |
| `OUTPUT` | `tag` None (`"<equations>_<cascade>_I<I>V<V>_im<i>vm<v>"`), `plots` True |

| Preset | Changes | Meaning |
|---|---|---|
| `reference` | none | RadCluster's reference case: workbook row 9305 to 40 dpa, bin-moment. 50 minutes in RadCluster's record; longer on the test machine |
| `smoke` | `I` 40000, `v_mobile` 1, `i_discrete` 40, `I_bin` 20, `V_bin` 24; `rtol` 1e-6, `t_span` [1e-6, 2e7] s, `timeout_s` 3600; tag `smoke` | RadCluster's trend-only short grid to 2 dpa; 28 minutes on the 24-thread Windows machine it was tested on |

`configure` checks that `equations`, `cascade` and `sia_emission_monomer` are among their choices, that the discrete
ranges lie inside the domain and that `t_span` increases.

## Ports and observables

`ports.yaml` (schema `interfaces/internal/schemas/port.json`):

| Direction | Name | Kind | Content |
|---|---|---|---|
| in | `parameter_workbook` | file | `parameters/input_parameters.xlsx` |
| in | `domain`, `physics`, `solver`, `parameter_overrides` | mapping | the driver's dictionaries |
| out | `trajectory` | file | `results/results_t.npy`, `results/results_y.npy` |
| out | `summary`, `diagnostics` | file | `results/summary.csv`, `results/diagnostics.txt` |
| out | `microstructure_exchange` | file | `results/microstructure_exchange.json`: loop and cavity distributions in diameter at the last time (`model/microstructure_exchange.py`; `simulation_driver.export_microstructure` writes it for a finished run) |
| out | `loop_distribution` | typed port, `size_distribution/1` | the same content in memory, through `interfaces/internal/payload_io.publish_size_distribution` |

`loop_distribution` feeds discrete DD's `initial_loops` through the adapter `size_distribution_to_discrete_loops`
([Internal interfaces](Internal-Interfaces.md)). In the coupled participant of `interfaces/internal/participants.py`
(`ClusterDynamics`), the run publishes its exchange record at initialization (0.4.7).

Observables declared in `physics.yaml` (read by the model builder's results): `final_dose_dpa`, `swelling`,
`N_loops`, `mean_n_i`, `N_voids`, `mean_n_v`, `C_He_tot`, `C_SIA_tot`, and the conservation residuals `delta_FP`
(Frenkel pairs) and `delta_He` (helium), from `provenance.json`'s summary and `results/summary.csv`.

## Run it

From the model document (`examples/smoke.aimms`, the `smoke` preset as a document; `examples/reference.aimms` for
`reference`):

```bash
aimms new-project eurofer97_smoke --from microstructure/mean_field_cluster_dynamics/eurofer97/examples/smoke.aimms
aimms run ~/AIMMS_projects/eurofer97_smoke/eurofer97_smoke.aimms
```

From Python, with the model builder:

```python
from aimms.builder import Model
m = Model("eurofer97_773K")
m.parameters["T"] = "773.15 K"
cd = m.components.material_point("point").physics.add(
    "microstructure/mean_field_cluster_dynamics/eurofer97", id="cd")
cd.options["PHYSICS.cascade"] = "fusion"
study = m.studies.add("smoke", physics=cd, type="time_dependent", preset="smoke")
m.check()
runs = study.run()                 # <projects>/eurofer97_773K/runs/<UTC>_<commit>_<application>_smoke/
```

With the driver alone (what the notebook `simulations/run_simulation.ipynb` calls):

```python
from material_models.microstructure.mean_field_cluster_dynamics.eurofer97.model import (
    simulation_driver as driver)

executables = driver.build()
cfg = driver.configure("smoke", PHYSICS={"sia_emission_monomer": "returned"})
output = driver.create_output(cfg, executables)
summary = driver.gather(cfg, driver.run(cfg, output), output)
output.finish(summary)
```

`build` configures, builds and start-tests the C++ solver through `solvers/compiled_solver_bridge` into the model's
`build/`. SUNDIALS 7.1.1 is found through `SUNDIALS_DIR` or a `Libraries/sundials-7.1.1` folder above the
repository; the other libraries through `backend/libraries/FindOrFetch.cmake`.

A driver run writes `<projects>/scratch/eurofer97/runs/<UTC time>_<commit>[-dirty]_<tag>/` (a project run,
`<projects>/<project>/runs/`), with `provenance.json` and `provenance.md`, and RadCluster's own output in `results/`:
`summary.csv`, `diagnostics.txt`, `results_t.npy`, `results_y.npy`, `plots/` and `microstructure_exchange.json`. The
tracked finished run is `simulations/reference_output/short_grid_2dpa/`. See [Running a simulation](Running-a-Simulation.md).

## Source and frozen commit

RadCluster `main` at `cf62e56` (`https://github.com/Ghoniem/RadCluster`), code in `RadCluster_2_1/`. In ENNDS the
kernels, the workbook, the data and the C++ CVODE solver were moved, renamed and refactored in three commits each for
Stage 2 and Stage 5, with the regression test run between them; AIMMS 0.2.0 moved the model the same way, and 0.3.0
moved the CVODE driver and its preconditioners to `solvers/deterministic/ode/cvode`. The tests that compare with
RadCluster's graph walker read the frozen commit through `model/radcluster_snapshot.py` and skip without it.

## Validation results

Tests: `validation/tests/microstructure/mean_field_cluster_dynamics/eurofer97/` (locked references in
`reference/`, check scripts in `scripts/`); see Locked references.

| Test file | Comparison | Result |
|---|---|---|
| `test_radcluster_migration.py` | graph and layout against RadCluster's declaration | identical; 23 of 24 edges translated |
| | right-hand side, discrete, im5vm2 ($I = V = 1000$), against RadCluster's graph walker | within 3.8e-15 of the flux magnitudes |
| | right-hand side, bin-moment, against RadCluster's reconstruct, walk and project | within 8.7e-15 |
| | bin-moment reduction against RadCluster's | bitwise, all three closures |
| `test_radcluster_comparison.py` | trajectories on sizes 1 to 40, to 1e-3 s, same solver | within 1e-5 on six observables at 31 times |
| | the walker's equations against the production C++ | recorded, not asserted (see Known limits) |
| `test_production_solver.py` | im5vm2 and its variants ($t$ = 1e-4, 1e-3, 1e-2 s; $I = V = 3000$), frozen arithmetic, against the frozen production runs | every observable within 1e-5 |
| `test_production_equations.py` | declared right-hand side against the C++ kernel | within 2.7e-15 of the flux magnitudes on all 2,001 components, at three states |
| | trajectory to 0.01 s, both at `rtol` 1e-8 | within 2e-7 on content and number of self-interstitials and vacancies, and cavity helium |
| | Frenkel-pair residual of im5vm2 at 0.01 s | frozen: 1.24e-2; with the monomer returned: 2.9e-7. Helium residual 2e-14 |
| | bin-moment without bins against the discrete equations | within 1.9e-5 at 0.01 dpa (criterion 1e-4) |
| `test_microstructure_exchange.py` | binning in diameter; the export of the tracked 2 dpa run | number density conserved to 1e-13 and mean size to 1e-12; the file is made from the saved state without integrating |

The engine integrates the full im5vm2 network of the graph declaration (3,000 populations, about 30,000 reactions) to
1e-2 s in under a second, and conserves signed defect content to 4e-16.

**The Frenkel-pair residual.** The time integral of the dropped monomer flux equals the deficit of the
self-interstitial ledger, so the omission is the whole residual; the vacancy arm closes to 1e-12. With the monomer
returned, the total self-interstitial concentration rises 0.5 %. The locked references are `reference/im5vm2.json`
and `im5vm2_production_runs.json` (frozen, `"dropped"`) and `im5vm2_corrected.json` (`"returned"`).

## Known limits and open items

- **The walker's equations are not the production equations.** The graph declaration reproduces RadCluster's Python
  walker. Against the production C++, its total self-interstitial concentration is 1.4 to 3.8 times the C++ value and
  its total vacancy concentration 1.1 to 1.2 times. Several channels are written differently in the two. The
  production declaration is the specification of the C++.
- **The production declaration covers one case:** discrete sizes, fission, quasi-steady helium, the full system.
  Other options raise `NotImplementedError`.
- **P7 and P8.** The C++ kernel evaluates neither trap mutation nor radiation re-solution.
- **Long loop-coarsening runs** leak content across the upper size boundary when the loop distribution outgrows the
  axis. In the 0.01 dpa loop-coarsening case the Frenkel-pair residual is 6.9e-3 at $I = V = 1000$ and 3.9e-3 at 3000,
  and the run is not converged in the domain size. Check the residual against the axis length.
- **Overrides.** A `PARAMETER_OVERRIDES` key that is in none of the workbook dictionaries is added to the reactions
  dictionary rather than refused (`_apply_overrides`).
- **The C++ tests skip** without the built solver (in `build/Release`, `build/Debug` or `build/`); the walker tests
  skip without the frozen snapshot. The IDA test also skips when SUNDIALS was built without IDA.
- **The operator split** of the mobile species was built to step 2 and stopped: accurate, but 13 to 26 times slower
  (`docs/development_plans/eurofer97_operator_split/REPORT.md`).
- **Run time.** The smoke preset takes about a minute to 2 dpa with KLU (46 to 56 s on an Apple M-series Mac, 1.0.43); with GMRES, about 9 minutes there and half an hour on the Windows machine of its record.
- **Validity range** of the model card: phase 6.

## Read more

- `README.md`,
  `APPLICATION.md`,
  `model_card.yaml`
- The paper: `docs/Papers/eurofer97_cluster_dynamics/generalized_CD.pdf` (*Graph-based cluster dynamics for
  irradiated materials*, J. Nucl. Mater., submitted 2026)
- `solvers/deterministic/ode/README.md`: how a model plugs its right-hand side into the CVODE driver
