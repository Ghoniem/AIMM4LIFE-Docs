# Woven textiles: woven composite damage network

`material_models/woven_textiles/`

## The class

The woven-textiles class holds networks of elements that are damaged: the tows and crossovers of a woven coupon, each in a damage state, with heat conduction on the same network. It has one model, `woven_carbon_composite_damage_network`, ported in release 0.2.0 (phase 2) from ENNDS `application_fields/mechanics_of_materials/woven_carbon_composite_damage_network` (tag `aimms-freeze`) without a change of physics.

The vocabulary (`woven_textiles/vocabulary/README.md`) is the "Element damage networks" column of the ENNDS mechanics-of-materials vocabulary, split by class in 0.2.0. It is a table only:

| Engine kind | Element damage networks |
|---|---|
| state | an element in a damage state; a site with stored energy |
| inflow | heat source; the prescribed load path |
| conversion | damage advance (intact → cracked → broken → pulled out) |
| interaction | none at first |
| outflow | heat to a fixed-temperature boundary |
| conserved | element count across damage states; thermal energy |
| auxiliary variables | the displacement field |

Planned (phase 7): the tow, crossover and damage-state vocabulary factored from the model into `vocabulary/`, with no physics change; the locked references must pass unchanged after the factoring.

## The model

`material_models/networks/woven_carbon_composite_damage_network/`

| | |
|---|---|
| Import | `material_models.networks.woven_carbon_composite_damage_network.model` (Python only; nothing to build) |
| Model-builder contract | `physics.yaml` (component kind `network`; study type `quasi_static_loading`) |
| Ports | `ports.yaml` (binding to the port schema is listed for phase 4 in `PLAN.md`) |
| Model card | `model_card.yaml` (read by the external interfaces in phase 5; validity range in phase 6) |
| Model documents | `examples/smoke.aimms`, `examples/reference.aimms` |
| Tests and locked references | `validation/tests/networks/woven_carbon_composite_damage_network/` |
| Paper | `docs/Papers/woven_carbon_composite_damage_network/` |

## The system

A tensile coupon of plain-weave carbon cloth (Fuel Cell Earth CC6, PAN fibers) coated with graphite by solar methane pyrolysis. The question is the whole tensile stress–strain curve (toe, lock-up, discrete load drops, peak and tail) and the thermal conductivity against strain, from one network of elements that carries the mechanics and the heat conduction over one damage state.

The coupon is a two-dimensional slice in the plane $(x, z)$: $x$ is the loading direction, along the warp, and $z$ is the through-thickness direction. $`n_c`$ warp tows cross the width; each is a chain of $`n_x + 1`$ vertices at its crossovers with the weft, at

```math
x_{j,i} = i\,p, \qquad z_{j,i} = (-1)^{i+j}\,a,
```

with $p$ the crossover spacing and $a$ the crimp half-amplitude. Adjacent warp tows are 180° out of phase.

| Size | Tows $`n_c`$ | Crossovers $`n_x`$ | Axial elements | Crossover elements | Free unknowns |
|---|---|---|---|---|---|
| `fast` | 10 | 28 | 280 | 261 | 540 |
| `default` | 15 | 48 | 720 | 686 | 1410 |
| `fine` | 22 | 80 | 1760 | 1701 | 3476 |

## The network

### The coupon (model code)

The coupon is an embedded network, `model/embedded_network.py`: vertices with coordinates, two families of elements, and the damage state they share. Its graph is the engine's `EmbeddedNetwork` (`aimms.engine.network`); the element families, their laws and the damage state are model code.

**States.** Every element is resolved, and its state is a damage state.

| Element | States |
|---|---|
| axial element (a segment of a tow: a fiber core and a graphite shell in parallel, with a slack) | intact; shell cracked; core broken, on a frictional pull-out law; pulled out (the end of the pull-out law, reached continuously) |
| crossover element (a normal spring, a shear spring with frictional saturation and, in a fraction $`f_b`$ of the crossovers, a graphite bridge) | bridge intact; bridge ruptured. The weft and shear springs remain in either state |

**Transitions.**

| Kind | In the coupon |
|---|---|
| conversion | every damage event: an element leaves one damage state and enters another. All conversions are irreversible. A broken core takes its shell with it |
| inflow, outflow | none in the mechanics: no element is created or removed |
| interaction | none declared. Elements influence each other through the equilibrium field, which depends on the states of all elements at once, and not through a rate that is a product of two populations |

A conversion has no rate. An element changes state when its utilization, demand over capacity, reaches 1 at equilibrium:

```math
u_s = \frac{\varepsilon_+}{\varepsilon_{c,s}}, \qquad
u_f = \frac{\varepsilon_+}{\varepsilon_{c,f}}, \qquad
u_g = \frac{\sqrt{F_n^2 + (\beta F_s)^2}}{t_c},
```

for the shell, the core and the bridge, with $`\varepsilon_+ = \max(\varepsilon, 0)`$.

**Conservation.** The element count across damage states:

```math
N_{\rm intact} + N_{\rm cracked} + N_{\rm broken} = N_{\rm axial}, \qquad
N^{\rm bridge}_{\rm intact} + N^{\rm bridge}_{\rm ruptured} = N_{\rm bridges}.
```

Mechanical energy is not conserved (friction, pull-out and fracture dissipate it), and the code does not yet audit it.

**Unknowns that are not populations.** The positions $X$ of the free vertices. They have no rate: they minimize the energy at every damage state.

### Governing equations of the coupon

The axial element, with $\ell$ its length, $`L_0`$ its reference length, $s$ its slack, and $`d_f`$, $`d_s`$ the damage of core and shell:

```math
\varepsilon = \frac{\ell - L_0(1+s)}{L_0}, \qquad
EA = (1-d_f)\,EA_f + (1-d_s)\,EA_s, \qquad
N = \begin{cases} EA\,\varepsilon, & \varepsilon \gt  0 \\ \kappa\,EA\,\varepsilon, & \varepsilon \le 0 \end{cases}
```

with $\kappa = 0.02$. After the core breaks, the element follows a pull-out law in the opening $`\delta = \ell - \ell_{\rm fail}`$: the force is $`P_0`$ for $\delta \le 0$, falls linearly as $`P_0(1 - \delta/L_{\rm emb})`$, and is zero beyond the embedded length $`L_{\rm emb}`$.

The crossover element, with $`g_z`$ and $`g_x`$ the changes of the relative position of its two vertices, $`b \in \{0, 1\}`$ marking a bridge and $`d_g`$ its damage:

```math
k_n = k_{\rm weft} + (1-d_g)\,b\,k_{bn}, \qquad
k_s = k_{\rm shear} + (1-d_g)\,b\,k_{bs}, \qquad
\tau = \tau_{\rm slip}\,[1 + 2(1-d_g)\,b],
```

```math
F_n = k_n\,g_z, \qquad F_s = \tau \tanh\left(\frac{k_s\,g_x}{\tau}\right).
```

Failure strains are Weibull-distributed with weakest-link scaling to the element length, and spatially correlated:

```math
\varepsilon_c = \varepsilon_0 \left(\frac{L_{\rm ref}}{L}\right)^{1/m} \left[-\ln(1-u)\right]^{1/m}.
```

Equilibrium at a grip displacement $U$ and a frozen damage state, and the recorded stress:

```math
\frac{\partial E}{\partial X}\left(X;\ U,\ \text{damage}\right) = 0, \qquad \sigma = \frac{F}{W\,t},
```

with $F$ the reaction at the driven grip, $W$ the simulated width and $t$ the cloth thickness.

Heat conduction uses one conductance per element, at the current damage. A cracked shell loses a fraction of its conductance; a broken element keeps a small conductance across the gap; a crossover conducts through its contact (rising with the junction force), its bridge and the gas in the pore. The conductances are the weights of a graph Laplacian. Two conductivities are reported, with $Q$ the heat flow between held vertices:

```math
k_{\rm axial} = \frac{Q\,L_g}{W\,t\,\Delta T} \quad \text{(grip to grip)}, \qquad
k_{\rm cross} = \frac{Q\,W}{L_g\,t\,\Delta T} \quad \text{(first tow to last tow)}.
```

### Declared to the engine (`model/network_declaration.py`)

**The equal-load-sharing fiber bundle, in strain** (`declare_fibre_bundle`). Two populations, `intact` and `broken`, the fractions of the fibers. One conversion, `fibre_failure`, `intact` → `broken`, whose kernel is the Weibull hazard of the failure strain. The march variable is the strain, not time:

```math
h(\varepsilon) = \frac{m}{\varepsilon_0}\left(\frac{\varepsilon}{\varepsilon_0}\right)^{m-1}, \qquad
\frac{dN_{\rm intact}}{d\varepsilon} = -h(\varepsilon)\,N_{\rm intact}, \qquad
\sigma = E\,\varepsilon\,N_{\rm intact} = E\,\varepsilon\,\exp\left[-(\varepsilon/\varepsilon_0)^m\right].
```

The last expression is Daniels' law. The conservation law is `fibre_count` (`intact` + `broken`).

**Steady heat conduction on an embedded network** (`declare_conduction`, `declare_coupon_conduction`). Every site that is not held at a fixed temperature is a state whose population is its stored energy $`U_i = C_i T_i`$. An element of conductance $G$ between sites $i$ and $j$ is a pair of conversions, $i \to j$ at the rate $`(G/C_i)\,U_i`$ and $j \to i$ at the rate $`(G/C_j)\,U_j`$; the net flow is $`G(T_i - T_j)`$. An element to a site held at $`T_b`$ is an inflow $`G\,T_b`$ and an outflow $`(G/C_i)\,U_i`$. Thermal energy is a conservation law: only the boundary transitions change the total. The frozen model has no heat capacities, so the capacity defaults to 1 J/K at every site; the steady state does not depend on it.

Neither declared network has auxiliary variables.

## Formulation and solver

| Part | Formulation | Solver |
|---|---|---|
| the coupon | PT–DET: every element is resolved, and damage advances as events at frozen equilibrium | `model/network_equilibrium.py`: Newton on the analytic sparse tangent with a line search (at most 60 iterations), then L-BFGS (at most 600). `model/event_driven_march.py` (on `solvers.deterministic.event_driven.EventDrivenMarch`): at each grip increment, equilibrium, then conversion of every element whose utilization is 1 or more, then equilibrium again at the same grip displacement, until none converts. See [Event-driven march](Event-Driven-March.md) |
| conduction during the march | an uncoupled probe at frozen damage | a linear solve of the graph Laplacian (`model/heat_conduction.py`), every `probe_every`-th increment |
| the bundle | [MF–DET](Mean-Field-Formulation.md) in strain | the engine's stiff integrator: accurate to the integrator's tolerance |
| the bundle | MF–DET in discrete strain steps ([Discrete-time formulation](Discrete-Time-Formulation.md)) | `MapIteration`: the kernel is the conditional failure probability of one step, so each step is exact |
| the bundle | [PR–STOCH](Stochastic-Formulation.md) | `GillespieDirect`, in the Weibull exposure $`u = (\varepsilon/\varepsilon_0)^m`$, where the hazard is 1; an ensemble gives the distribution of the bundle strength |
| declared conduction | MF–DET, steady state | the engine's `QuasiSteadyField` (Newton); the transient is the same system integrated in time |

The inner loop of the march is an avalanche: a failure at fixed grip displacement sheds load onto other elements, which may fail in turn. Its size is recorded, and the loop is capped at `max_avalanche` passes. The march stops early when the force has fallen below `stop_fraction` of its peak. There is no compiled code.

## Parameters and presets

The driver's `DEFAULTS`:

| Dictionary | Keys and defaults |
|---|---|
| `COUPON` | `size` `"fine"`, `seed` 10 |
| `LOADING` | `strain_max` 0.055, `n_steps` None, `max_avalanche` 400, `stop_fraction` 0.06 |
| `THERMAL` | `coupling` `"uncoupled"`, `probe_every` 2 |
| `ENSEMBLE` | `coupons` 24, `size` `"fast"`, `first_seed` 500, `strain_max` 0.05, `n_steps` 45 |
| `BRIDGE_SWEEP` | `fractions` [0.0, 0.05, 0.1, 0.2, 0.35], `seeds` 4, `size` `"fast"`, `first_seed` 100, `strain_max` 0.05, `n_steps` 45, `probe_every` 6 |
| `RUN` | `processes` None, `verification` `"full"` |
| `MATERIAL` | `parameter_set` `"source_defaults"`, `specimen` None |
| `PARAMETER_OVERRIDES` | empty; any parameter by its dotted name, applied last |
| `OUTPUT` | `tag` None, `figures` True |

| Preset | Changes | Meaning |
|---|---|---|
| `reference` | `PARAMETER_OVERRIDES` {`fiber.n_filaments`: 2100} | the source notebook's configuration: the `fine` coupon, seed 10, 140 increments to 5.5 % strain, the 24-coupon ensemble and the sweep with four seeds per fraction. Several minutes |
| `calibrated` | `size` `"default"`, `seed` 0; `parameter_set` `"calibrated_hironimus_2026"`, `specimen` `"baseline_cloth"` | the `default` coupon with the parameters calibrated to the baseline cloth of Heronimus et al. (2026) |
| `smoke` | `size` `"fast"`, `seed` 0; `coupons` 2; `fractions` [0.0, 0.35], `seeds` 1; `verification` `"quick"` | about half a minute |

**One material per run.** `coupon_parameters(cfg, size, seed)` in the driver is the only place where parameters are made. The main coupon, every coupon of the ensemble and every coupon of the sweep call it, so the parameter set and the overrides apply to all of them.

**Calibration.** `studies/calibration_against_hironimus_2026.py` fits four parameters per specimen (`fiber.n_filaments`, `fiber.eps_f0`, `bridge.k_weft`, `weave.crimp_amplitude`) to four targets (the low-strain modulus, the high-strain modulus, the tensile strength and the strain at the peak) of the eight specimens of Table 3 of Heronimus, Castillo Castañaza and Fisher (2026). The measurements are in `data/hironimus_2026_measurements.json`, each with its page and table or figure; the fitted sets are in `parameters/calibrated_parameters.json`. (The data file is named `hironimus`; the first author's name is Heronimus.)

## Ports and observables

**Ports** (`ports.yaml`, initial declaration). Inputs: the coupon size and seed, the maximum strain and number of increments, the thermal coupling, the parameter set, the specimen, the overrides, and the measurements. Outputs: the tensile curve, the conductivity, the response measures, the damage state, the strength ensemble, the bridge sweep and the verification record. The model has no typed (`kind: port`) connection yet.

**Observables** (`physics.yaml`): `tensile_strength`, `strain_at_peak`, `initial_modulus`, `lock_up_modulus`, `work_of_fracture`, `stress` (the tensile curve), `axial_conductivity`, `transverse_conductivity` and `ensemble_mean_strength`.

## Source and frozen commit

Fisher `main` at `2aad261` (`fnet` 0.1.0): `Code/fnet/` and `Code/tests/`, migrated into ENNDS in stages A0 to A2, then moved from ENNDS (`aimms-freeze`, `eaae7e1e`) to AIMMS in release 0.2.0 (move, rename, refactor as three commits). The freeze is the commit that fixes the source notebook's override defect. The notebook, its recorded runs and the plan stay in Fisher; the recorded runs are locked as reference data. The model is pure Python (numpy and scipy).

The measurements are from B. T. Heronimus, R. X. Castillo Castañaza and T. S. Fisher, *Surf. Coat. Technol.* **521**, 133100 (2026).

## Validation results

Tests: `validation/tests/networks/woven_carbon_composite_damage_network/`; see Locked references. At the move to AIMMS the 63 inherited tests passed with the same counts and tolerances as before the move.

| Test file | Comparison | Result |
|---|---|---|
| `test_woven_composite_damage_network.py` | the 24 tests of the frozen source, on the migrated code | 24 of 24 |
| `test_fisher_migration.py` | the six verification errors against the locked values | G1 1.67e-8, G2 5.17e-10, S1 4.16e-3, T1 1.34e-15, T2 1.11e-16, V2 9.00e-3, as the source reports |
| | three recorded tensile runs (`baseline`, `default-seed0`, `fine-seed10`) against Fisher's provenance records | identical in every response measure and solver count; strengths 73.17, 73.90 and 150.34 MPa |
| | the 24-coupon ensemble and the bridge sweep | the locked strengths and table |
| `test_bundle_and_conduction_networks.py` | the declared bundle by the discrete-strain map against Daniels' law | 3e-16 to 1e-15 of the peak |
| | the declared bundle by the rate equations in strain | 2.9e-12 (the integrator's tolerance at `rtol` 1e-13) |
| | the bundle as a jump process, 200 bundles of 2000 fibers, against the asymptotic strength statistics | mean 2077.7 against 2074.5 MPa |
| | declared conduction against series, parallel and bar solutions | round-off |
| | declared conduction on the coupon, pristine and damaged, against the model's own solver | below 1e-12 |
| `test_calibration.py` | the data file, the targets and the stored fit; one specimen's stored model values recomputed | reproduced |
| `test_simulation_driver.py` | the smoke preset against the locked `baseline` run and the locked studies | reproduced; outputs and provenance written |

**The calibration**, on eight held-out seeds of the `fast` coupon: root-mean-square relative errors over the eight specimens of 6.7 % (low-strain modulus), 7.7 % (high-strain modulus), 8.7 % (strength) and 11 % (strain at the peak, read from Fig. 10 of the article). The largest errors are 17 %, 16 %, 18 % and 21 %. No fitted parameter ran to a bound.

**Comparison tolerances.** On the machine where the reference was locked the comparison is at round-off (1e-12 relative), and integers are compared exactly. Elsewhere, or with `GSD_REFERENCE_TOLERANT=1`, the comparison is to 1e-4 relative and only up to the first equilibrium solve that did not converge.

## Known limits and open items

Physics does not change in a migration; the first eight items are the source's limitations, carried over unchanged.

1. **Post-peak equilibrium is not converged.** In `fine-seed10`, 73 of 263 equilibrium solves do not converge, the first at strain 0.0369 against a peak at 0.0358. The peak is the last converged point; the tail, the residual stress and the work of fracture are not trustworthy.
2. **The strength is a maximum over a jagged plateau,** and it scatters by 12 to 14 % over seeds. Do not quote the strength of a single run without the ensemble.
3. **The model is a two-dimensional slice.** Weft tows appear only as junction stiffness.
4. **Only the uncoupled thermal mode exists.** Conduction is probed at frozen damage; there is no thermal strain, no heat source and no cooldown residual stress.
5. **No tow sub-network.** A whole tow is one element, so the bridge fraction cannot change the strength.
6. **The friction regularization is unverified.** The effect of the smoothing length of the `tanh` law has not been measured.
7. **Element-length invariance has not been tested.**
8. **One reasonableness check fails** at the `fast` size with the notebook's material (2100 filaments per tow): the high-strain modulus is 11454 MPa, above the measured range's 11200 MPa. `fine-seed10` fails the same check (12201 MPa). The checks are recorded in each run's `checks.json`, not asserted.
9. **The area convention.** The model's stress is the force over the simulated width times the cloth thickness. The article's is the force over the solid cross-section of fiber and graphite. The two differ by a factor of 4 to 13 for the fitted sets, so the fitted `fiber.n_filaments` is an effective number of load-bearing filaments per tow, not the cloth's filament count.
10. **One parameter set per specimen.** The fit describes each curve; it does not predict a curve from processing.
11. **The fitted set does not carry to the larger coupon unchanged.** On the `default` coupon the strength is 11 to 27 % above the measurement, and the low-strain modulus of the two stiff-toe specimens is about 70 % below it, because that measure depends on the number of increments.
12. **Partly on the shared layers.** The coupon's graph is the engine's `EmbeddedNetwork` and the sequencing of the march is `EventDrivenMarch` of `solvers/deterministic/event_driven/` (moved there from the engine in 0.3.0). The equilibrium solver (`network_equilibrium.py`), the element laws and the damage events are model code; the engine has no unknowns fixed by equilibrium and no transitions triggered by a threshold.

The plan (`docs/development_plans/woven composites/WOVEN_COMPOSITE_DAMAGE_NETWORK_PLAN.md`, rewritten for AIMMS on 2026-10-23) has two sets of stages. W1 to W9 are new: a three-dimensional textile geometry and its color renderer, the midline network extracted from it, analytical viscoelastic edge kernels (beam, strut, pull-out, crossover, hinge, cohesive) with graceful failure, a march in load steps or time steps with the evolving geometry reconstructed for the 3D view, and an electric field with the network resistance as a damage variable; the first end-to-end milestone is W1, W2, W3a, W5 and W6. F1 to F10 are kept from the ENNDS plan, with F6 replaced by W1 to W3, F7 now W7, and F1 part of W5. The two-dimensional slice stays the default until W2 and W5 reproduce its locked references.

**W1 is built (release 0.4.11).** `geometry/generators/textile/` generates the textile as swept yarns (plain, twill and satin weaves, layups, orthogonal, layer-to-layer and through-thickness 3D weaves), measures and repairs the overlaps at crossovers at constant section area, and writes VTKHDF and STEP; `model/postprocessing/textile_rendering.py` draws it off screen colored by family, ply, yarn or damage state, and `studies/textile_geometry_gallery.py` draws every architecture. See Version 0.4.11.

**W2 is built (release 0.4.14).** `geometry/representations/midline_network.py` extracts the network of vertices and edges from the textile geometry, with closed-form section properties and a map back to the solids. The coupon is now one case of it: generated as a `slice_2d` textile with the weft condensed into the crossover elements, it equals `build_coupon`'s coupon for every size and seeds 0 to 9, and `NETWORK.source = "textile_geometry"` runs the model on it (`"legacy_slice"` stays the default). See Version 0.4.14.

**W3a is built (release 0.4.16).** The six edge kernels (strut, corotational beam, pull-out, crossover, hinge, cohesive) are C++ in `model/edge_kernels/`: each energy in closed form, its forces and tangent exact derivatives. They reproduce a cantilever, the elastica, a twisted bar and the model's legacy laws; the C++ march that uses them is W5. See Version 0.4.16.
**W5 and W6 are built (release 0.4.17).** The network is solved in C++ (Newton with a line search, on vectors and on
the manifold of positions and rotations). `MARCH.solver = "newton"` runs the legacy coupon equal to its locked runs up
to their first unconverged solve; `model/spatial_coupon.py` loads a three-dimensional coupon of beams, crossovers,
hinges and pull-outs to failure, and `textile_geometry.deformed` rebuilds the yarn solids at each milestone for the
pictures (`studies/spatial_coupon_milestones.py`). See Version 0.4.17.
**W4 to F10 are built (release 0.4.20).** On the 3D coupon: graceful failure with the crack band and cohesive ply
contacts (W4), the analytic limits of F2, the electric field and the resistance as a damage variable (W8), thermal
strain, cooldown and Joule heating (W7), viscoelastic edges in time steps (W3b), the burst statistics of a bundle (F4),
the friction smoothing (F9), the Kron reduction and fiber fragmentation (F5, part), the 3D path in the driver with
homogenized tables (W9), and oxidation (F10). Run it with the preset `spatial`
(`examples/spatial.aimms`). The stage notes list what is open. See Version 0.4.20.
**The open items were taken up (release 0.4.22).** The legacy slice's post-peak path converges with
`KERNELS.pullout = "frictional"`; a tow sub-network gives the condensed tow and the load-sharing crossover; an orthogonal
weave is pulled through its thickness; the shell's hoop and radial stresses, a periodic cell, and Newton on the coupled
electric and thermal fields. See Version 0.4.22.

## Run it

**From a model document:**

```bash
aimms new-project woven_smoke --from networks/woven_carbon_composite_damage_network/examples/smoke.aimms
aimms run ~/AIMMS_projects/woven_smoke/woven_smoke.aimms
```

**From the driver:**

```python
from material_models.networks.woven_carbon_composite_damage_network.model import (
    simulation_driver as driver)

executables = driver.build()                 # nothing to compile
cfg = driver.configure("calibrated", COUPON={"seed": 3})
output = driver.create_output(cfg, executables)
summary = driver.gather(cfg, driver.run(cfg, output), output)
output.finish(summary)
```

An override reaches every coupon of the run: `driver.configure("smoke", PARAMETER_OVERRIDES={"fiber.n_filaments": 2100})`. A run writes `parameters_used.json`, `tensile_curve.csv`, `conductivity.csv`, `response_measures.json`, `damage_state.npz`, `verification.json`, `bridge_sweep.csv`, `ensemble.csv`, their statistics, `checks.json` and `figures/`. A driver run outside a project writes to `<projects>/scratch/woven_carbon_composite_damage_network/runs/`. The tracked finished run is `simulations/reference_output/fine_seed10/`. See [Running a simulation](Running-a-Simulation.md) and [Model builder](Model-Builder.md).

## Read more

- `APPLICATION.md`, `README.md` and `PLAN.md` in the model folder; `woven_textiles/vocabulary/README.md`
- The paper: `docs/Papers/woven_carbon_composite_damage_network/`
- `docs/development_plans/woven composites/WOVEN_COMPOSITE_DAMAGE_NETWORK_PLAN.md`: the model in AIMMS's terms, code homes and the engine capabilities it would need, the three-dimensional pipeline (geometry, midline network, kernels, march, reconstruction, electric field), stages W1–W9 and F1–F10, the predictions and the calibration
- `docs/development_plans/applications/MECHANICS_OF_MATERIALS_PLAN.md` §6 (application A) and §11 (decisions), the ENNDS plan kept as history
- [Mechanical properties](Mechanical-Properties.md) (where the other ENNDS mechanics applications went)

## Scene export (1.7.6)

The 3D path's kept states (`OUTPUT.animation_states`) are exported as scene stages (the scene export `textile_damage`;
deformed midline (`textile_geometry.deformed`, a broken core splitting its yarn) with its family and damage state, and
the midline's edges with the broken cores. The MP4's tenfold magnification is a display copy that **is the MP4's
drawing exactly** (a per-point offset with the factor 10); a piece whose section folds is a centerline, drawn as a tube
as the MP4 draws it. The rendered movie of that release was removed from the repository (author decision 2026-11-13: the tracked movies are the ones made the original way); the model's movie is 
[`animation_woven_coupon_damage.mp4`](../media/visualization/animations/networks/woven_carbon_composite_damage_network/animation_woven_coupon_damage.mp4)
(the same run).
