# Plasma–material interaction

`material_models/plasma_material_interaction/`

The class of energy and particle exchange between a plasma and a material surface. Its models are grouped by what the
plasma delivers to the surface; the first grouping directory is `heat_flux/` (author decision, 0.2.0).

| Model | Path | Method | Status |
|---|---|---|---|
| [Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md) | `heat_flux/z_pinch_heat_flux_model/` | MF–DET with auxiliary variables (0-D); model-owned axial finite volumes | ported in 0.2.0 from ENNDS `application_fields/plasma_material_interaction/z_pinch_heat_flux_model` (tag `aimms-freeze`), which migrated ZapRepo `HeatFluxModel/` at `8352c90` |

| [Cathode model](Cathode-Model.md) | `cathode_model/` | planned: solids by finite elements, the porous insert by beam elements, the lithium as a hydraulic network, a heat pulse from the Z-pinch model | since 1.6.1 the parametric solid model in two designs and the assembly of version 2; since 1.6.2 its finite-element meshes, the insert's beam network and the pore network (no physics); since 1.6.3 the hydraulic network of the lithium (steady flow, seepage through the nose); since 1.6.4 the heat-flux model's pulse through a typed port and the nose's energy balance with lithium evaporation on a one-dimensional column; since 1.6.5 the transient heat transfer through the whole cathode (a new C++ conduction solver, the skin's columns, the insert's network); since 1.6.6 the thermostructural response (solids, a layered shell, the struts, tied; two new C++ solvers); since 1.6.7 the whole chain as one coupled run, two way inside the cathode, trains of pulses and level 2 with the heat-flux model; the plan's stages C5b, C7 and C8 follow |

## The vocabulary

`material_models/classes/plasma_material_interaction/vocabulary/README.md`, moved unchanged from ENNDS in 0.2.0:

| Engine kind | Plasma–material interaction |
|---|---|
| state | species inventory, material state, or stored energy in a resolved region |
| inflow | external particle injection or deposited energy |
| conversion | ionization, recombination, phase change, or energy transfer between stores |
| interaction | collisional exchange or reactions involving multiple species |
| outflow | particle exhaust, radiation, surface energy loss, or removed material |

These are the class's meanings, not a requirement that every model use every transition kind. Current, temperature,
geometry and cumulative diagnostics can be auxiliary variables rather than populations. A nonlinear energy budget is
measured by a model diagnostic; it is not automatically a linear engine conservation law. Each model declares the
processes its equations actually contain: the Z-pinch model's particle network uses electron and neutral line
densities, and its heat flux and erosion remain diagnostic closures, as in the source.

Shared physics is promoted to the vocabulary only when a second model needs it (the promotion rule).

## Couplings

None run yet. The Z-pinch model's `ports.yaml` declares its inputs and outputs by name, unit and shape (cathode heat
flux, fluence, surface erosion and erosion rate, current, electron temperature, the energy residual). Since 1.6.0 its
`cathode_heat_flux` is a typed port with the payload `surface_heat_flux_history/1`, and its Century and FuZE cases
are reconciled with the author's paper and recorded for the cathode model, which will read the pulse through that
port ([Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md)); since 1.6.1 the [cathode model](Cathode-Model.md) exists as a
solid model, since 1.6.2 with its meshes and networks, since 1.6.3 with its hydraulic network, and since 1.6.4 with its first ports: it reads the heat-flux model's pulse (`surface_load_history/1`, made by the adapter `heat_flux_history_to_surface_load` from `surface_heat_flux_history/1`) and publishes the state of its pulsed surface (`cathode_surface_return/1`); since 1.6.7 the whole chain runs as one coupling (`coupled_studies/cathode_pulse.py`), with level 2 returning the evaporated lithium to the heat-flux model's axial variant through `impurity_source_history/1`. The development plan names the outputs of this class as inputs of the radiation-damage models (sub-surface
defect source terms) and of the fracture models (surface crack initiation).

## Ion-material collisions (0.4.27, stage B0)

`ion_material_collision/binary_collision_cascades/` is AIMMS's own binary-collision-approximation code for energetic
ions on a surface (plan: `docs/development_plans/plasma_material_interaction/ion_material_collision_plan.pdf`). Stage B0
built the harness and the reference: a case description (source, target, physics options), the element data with
sources, and RustBCA 3.0.0 as the validation reference, built with cargo from its pinned archive and run as a separate
program with every option mapped one to one. Stage B1 (0.4.29) added the C++ physics core of one collision in `aimms/physics/radiation_transport/binary_collision/`, equal to RustBCA's own kernel to round-off, and the Philox generator; Stage B2 (0.4.31) added the serial transport of incident ions without recoils (`model/transport_runner.py`), equal to RustBCA in distribution on 100 cases; Stage B3 (0.4.32) tested the surface barrier against its closed forms, added the compounds WC and WO3, and compared reflection with RustBCA on 455 cases; 0.4.33 judged R_N against Thomas, Janev and Smith as the article states the law; Stage B4 (0.4.34) added the full cascade (vacancies, interstitials, replacements) and the NRT and arc-dpa estimates, compared with RustBCA on 23 cases; Stage B5 (0.4.36) compared sputtering with RustBCA on 120 cases and checked Thompson's peak; 0.4.38 coded the reference laws from their articles and compared W self-sputtering with the measurements of Hechtl et al. and Wu and Hechtl; and judged D on W against the TRIM.SP fit of report IPP 9/82. Stage B6 (0.4.39) runs the histories in parallel with OpenMP, bit-identical to the serial run. Stage B7 (0.4.40) adds the Kokkos path with a history-based and an event-based kernel and order-free tallies, bit-identical to the serial run on Kokkos's CPU spaces; its CUDA half is a Colab notebook (`studies/colab_a100_kokkos.ipynb`). Stage B8 (0.4.45) draws the incident ions from a source (mixtures, energy and angular spectra, beam spots) and transports them through layered targets, checked against RustBCA at oblique incidence and through layers. Stage B10 (0.4.46) gives the model its driver, notebook, reference run and `physics.yaml`, with the backend (serial, OpenMP, Kokkos) as an option. Stage B9 (0.4.47) gives each primary recoil of W the surviving pairs and clusters of MD laws (Setyawan, Sand, De Backer) and publishes the port `implantation_source/1`.
Its port `implantation_source/1` will feed `surface_evolutions/gas_recycling`.

## Planned (phase 7)

From the development plan ("The material classes and their models") and `vocabulary/PLAN.md`:

- **The surface-state vocabulary:** adatoms, vacancies, implanted helium and hydrogen, fuzz tendrils, erosion and
  redeposition, and their transitions under plasma flux. Not yet written.
- **The next models:** a near-surface helium bubble and fuzz-growth network, and a hydrogen trapping–detrapping
  network, both reusing the radiation-damage reaction classes with a depth axis and a surface boundary.
- **The Z-pinch model** (its `PLAN.md`): the surface response coupled to the class vocabulary (implanted species,
  erosion and redeposition); the validity range of the model card against experimental data in phase 6.

## Read more

- `vocabulary/README.md`,
  `vocabulary/PLAN.md`
- [Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md), [Material models](Material-Models.md)
