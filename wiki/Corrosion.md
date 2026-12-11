# Corrosion

`material_models/corrosion/` (since 1.11.0; the corrosion plan, the Overleaf project `6af9c0394f165c70a807045a`, the
source of truth). Corrosion is the loss or transformation of a material by its reaction with an environment; the class
holds three regimes, each with one reference example meant to be copied by later studies.

| Model | Regime | Reference example | Ports | Stages |
|---|---|---|---|---|
| `gas_phase_corrosion` | a hot gas: recession, reaction- or diffusion-limited, volatile scales | `carbon_carbon_nozzle_throat` (Evans G-90 firing as Thakre and Yang 2008 specify it) | in `gas_edge_state/1`; out `surface_recession/1` | G1 1.11.1, G2 1.11.2 |
| `liquid_metal_corrosion` | a flowing liquid metal: dissolution, deposition, scales, depleted and ferrite layers | `steel_316_in_sodium_loop` (HEDL-TME 76-20) | out `liquid_metal_chemistry/1`, `wall_corrosion_state/1` | L1 1.11.3, L2 1.11.4 |
| `stress_corrosion_cracking` | oxidation, hydrogen, hydrides, delayed hydride cracking, crack-tip electrochemistry | `zircaloy_cladding_in_water` (IAEA-TECDOC-1649) | in `water_chemistry/1`; out `crack_environment/1` | S1 1.11.5, S2 1.11.6 |

## Governing models

The four environmental models share elemental inventory checks, with different interface closures for gas kinetics, liquid-metal mass transfer, environmental cracking and oxide growth. [Corrosion and oxide-growth theory](Theory-Corrosion-and-Oxide-Growth.md)

## Rules (author decisions of 2026-11-15)

- K1: the three models and the vocabulary; each example as data and a study. K2: permissive libraries linked (NASA CEA,
  decision N1; IPhreeqc, N3), LGPL and GPL codes only as processes, condensed phases on AIMMS's own minimizer. K3: every
  value with its source and data tier, never from memory. K4: a method named by its physics. K5: a gap is refused unless
  given. K6: long runs resume bit for bit.
- N2: surface kinetics and boundary layer are AIMMS's own C++ (Cantera a check); N4-N6: the examples are literature
  examples; N7: Fortran optional; N8: no tie to the zircaloy cluster dynamics at first.

## Status

Stage K0 (1.11.0): the class, vocabulary, skeletons, payloads, the examples' values from the document's tables, the CEA
and IPhreeqc recipes (found only), the data set `corrosion_systems` (gaps and sources). See

Stage G1 (1.11.1), `gas_phase_corrosion`: the solver S1 (`solvers/deterministic/nonlinear/gas_equilibrium/`: the NASA
Glenn functions, frozen mixtures and the frozen throat in C++, held to their Python specifications; NASA CEA 3.3.4 built
by the compiled-solver bridge and linked where a Fortran compiler is found; `AIMMS_BUILD_GAS_EQUILIBRIUM`, OFF), an
ideal-gas phase and species of fixed composition in AIMMS's own Gibbs-energy minimizer, the solver S2
(`solvers/deterministic/ode/surface_kinetics/`: global heterogeneous rates with their conservation residuals, coverages
on CVODE, the Hertz-Knudsen flux; `AIMMS_BUILD_SURFACE_KINETICS`, OFF), the carbon reactions of Thakre and Yang's
Table 1 (`tab:carbon-kinetics`), the edge gas of the nozzle example and the port `gas_edge_state/1`. The printed inlet
composition is not the equilibrium at 8.27 MPa and 3000 K (CO2 0.148 against 0.21) and one column of the 1996 manual
is not reproduced with the present data (strict expected failures); the frozen composition stays the edge gas. The
reaction-limited rate (2.89 mm/s at 2300 K against the measured 0.099 mm/s) is reported, not a prediction: the
transport is stage G2's. See Version 1.11.1.

Stage G2 (1.11.2), `gas_phase_corrosion`: the solver S3 (`solvers/deterministic/nonlinear/boundary_layer_mass_transfer/`:
Bartz's coefficient with the heat-mass analogy, the film with blowing, the state of a reacting surface and its steady
state, a stagnant layer, the paralinear scale, the equilibrium ablation rate; `AIMMS_BUILD_BOUNDARY_LAYER_MASS_TRANSFER`,
OFF) and the solver S4 (conduction with a receding surface in one coordinate, in
`solvers/deterministic/pde/heat_conduction/`; `AIMMS_BUILD_RECEDING_SURFACE_CONDUCTION`, OFF), each in C++ equal to its
Python specification; the throat insert as a parametric solid on the geometry library's nozzle, the edge states and
films at 35 stations, the coupled march of an ablating wall (`AIMMS_BUILD_GAS_PHASE_CORROSION`, OFF), the port
`surface_recession/1` and the study `nozzle_throat_firing`. On the reference firing the wall is still heating when the
firing ends (2121 K at 4.0 s): the mean throat rate from 1.75 to 4.0 s is 0.0814 mm/s against the measured 0.099 mm/s,
and the steady surface of the same film model gives 0.367 mm/s, the film model's over-prediction (3.7 times the
measurement). The metallized firings at the steady surface: Geisler's 14 to 20 % below the measurements, Borie's 3.5 %
below, Evans's 2.3 times its measurement; case ISPM-07's slope 26 % low. Nothing is tuned; ten criteria are kept as strict
expected failures with their causes (six of the solvers, four of the example), and the thermal model of the insert is
an assumption of `sec:working-assumptions` until its sources are supplied. The stagnation-point boundary layer as a
boundary-value problem is not built. See Version 1.11.2.

Stage L1 (1.11.3), `liquid_metal_corrosion`: the solver S6 (`solvers/linear_algebra/graph_mass_transfer/`, a C++ kernel
held to its Python specification; `AIMMS_BUILD_GRAPH_MASS_TRANSFER`, OFF), the sodium's chemistry (oxygen on three
scales; Fe, Cr, Ni, Mn with their sources and data tiers), the steel's activities, the chromite threshold on AIMMS's own
minimizer (a synthetic description, labeled so), the reference laws as named options, the loop STCL-1 as a ring with a
cold trap, and the port `liquid_metal_chemistry/1` published. The reference law (`eq:bagnall-jacobs`) is the model's
prediction, within a factor of 2 of both data sets of the loop; the transfer-limited mechanism over-predicts the
measured element rates by 163 to 1151 times and the fitted surface step is 2.3 times too fast at 538 degC (strict
expected failures, with B-L07(c) and two printed digits). See Version 1.11.3.

Stage L2 (1.11.4), `liquid_metal_corrosion`: the solver S5 (`solvers/deterministic/pde/multicomponent_diffusion/`, a
C++ kernel held to its Python specification; `AIMMS_BUILD_MULTICOMPONENT_DIFFUSION`, OFF): Fe, Cr, Ni and Mn on one
lattice under surface fluxes, with a receding surface and a moving interface in local equilibrium. The model gains the
wall's march under the surface law, four surface rate constants fitted at 604 degC and 0.5 ppm (data tier T2), the
downstream profile, carbon exchange and the port `wall_corrosion_state/1`; the wall study (runs R7 to R14) completes the
example and validates it on a second loop at 600 to 700 degC. B-L05 and B-L06 are met; the intercepts, exponents and
depleted depths of the loop are predicted (4.4 um at 3000 h, 6.6 um at 8000 h) and the second loop's losses are within a
factor of 2. Eleven criteria are strict expected failures, among them the depleted depth at 700 degC (27.9 um against
less than 3 measured), the temperature dependence and the downstream effect. The ferrite layer runs on a synthetic
description and is reported only. See Version 1.11.4.

Stage S1 (1.11.5), `stress_corrosion_cracking`: the water on the USGS IPhreeqc 3.9.0 with `llnl.dat` (solver S7,
`solvers/deterministic/nonlinear/aqueous_speciation/`; the bridge builds the library, `build-library iphreeqc`) and oxide
growth, hydrogen pickup, hydrogen transport with thermal diffusion and hydrides (solver S9,
`solvers/deterministic/ode/oxidation_and_hydrides/`, C++ kernels equal to their Python specification, hydrogen conserved
to round-off). The cladding example's first part (`studies/cladding_oxide_and_hydrogen.py`): 8.9 µm of oxide and 79 ppm of
hydrogen after four years at 320 to 360 °C by the autoclave laws (lower bounds for service), no hydrides in service, and
rims of 218 to 559 µm at the water side for 600 to 1280 ppm with the assumed capacity of 1000 ppm. Met: B-S01 to B-S03,
B-S08 b and c, the criteria E1 to E6. Not met, kept as strict expected failures: five quantities of the 2013 manual's
examples with the 3.9.0 database (B-S08 a) and the assumed water's pH at 300 °C, 6.707 against 6.9 to 7.4 (B-S08 d). See

Stage S2 (1.11.6), `stress_corrosion_cracking`: the electrochemical kinetics (solver S8,
`solvers/deterministic/nonlinear/electrochemical_kinetics/`: partial currents with diffusion limits, the mixed potential,
the charge balance of a one-dimensional crack, slip-dissolution) and the environmental crack growth (solver S10,
`aimms/physics/damage_mechanics/environmental_crack_growth/` (until 2.0.17 `solvers/deterministic/nonlinear/environmental_crack_growth/`): delayed hydride cracking with its threshold table and the
gate of the hydrogen state, the plateau law, a crack marched under its stress intensity), both C++ kernels equal to their
Python specifications. The cladding example's second part (`studies/pin_loading_hydride_cracking_test.py`), the
pin-loaded cracking test of IAEA-TECDOC-1649 coupled to stage S1's hydrogen and hydrides: 3.63e-8 m/s at 250 °C beside
the measured 3.47e-8 ± 0.70e-8, the velocities from 150 to 275 °C at 0.87 to 1.15 of the measured means, arrests by
unloading inside the measured thresholds, no cracking in service. The turbine-disc variant by the plateau law lies
within a factor of 3 of McMinn's rates in deaerated water. `crack_environment/1` is published and
`crack_stress_intensity/1` read (the brittle-fracture model's stress intensity through an adapter above the models).
Met: B-S04 to B-S06, B-S07 a, c and d, B-S09, the criteria E7 to E14; not met, a strict expected failure: B-S07 b at a
step of 1 s. The velocity criteria hold the report's own fit to the specimens it was fitted to (a check of the
transcription and the march, not independent data). See Version 1.11.6.

Stage K7 (1.11.7), the plan's last: each model has a driver (`model/simulation_driver.py`, presets `reference` and
`smoke`), a contract (`physics.yaml`), a model card (`model_card.yaml`: the conservation gates, the ranges of validity
where the model was compared with measurements, the assumed values, every benchmark with its verdict), example
documents, a run notebook, and a movie of its example by `make_animation` in `visualization/animations/corrosion/`
(the nozzle's firing; the sodium loop's loss and deposition with the depleted layer; the cladding's oxide and hydrides
and the pin-loaded crack; see [Animations](Animations.md)). A range of validity names an option the run reads or a
number the run records and the options it was compared on, and on another run its gate is not established. The class's
README has a guide per model, "how to copy an example for another system": the files, the rows, the data, the tests and
lock scripts to copy, and what to check before a number is believed. The status of the plan (the document's
`sec:status`) is written from the three cards: of 86 items of the models 51 are met, 22 met in part, 8 short, 4
reported and 1 open, every one not met a strict expected failure with its cause; the 41 working assumptions stand, each
with what replaces it, and 19 sources are wanted. See Version 1.11.7.

**Oxide scale growth**, the fourth model (stage W0, 1.11.8; the author's request and decisions WD1 to WD8 of
2026-11-16): `oxide_scale_growth`, with the example `tungsten_in_air`. It is validated against the measurements of
tungsten's oxidation and benchmarked against the multilayer models of Marian's group (`sec:tungsten-oxidation`):
- Huang et al. 2022 track four line-compound oxides (WO3, WO2.9, WO2.72, WO2) on the metal, free oxygen diffusing in
  each layer and every interface moving by a Stefan condition.
- Zhang et al. 2026 add a saturating surface uptake, a fitted metal-side flux and jumps at porous interfaces, and fit
  13 parameters by differential evolution to an Arrhenius fit of the measured growth constants.

W0 transcribes their printed data (two figures digitized), names the six experimental papers of the validation (figure
readings stand in until the author supplies them), and resolves ten readings of the printed text as assumed choices.
It proposes solver S11 for the 3D oxidation of a polycrystal: layers in each grain, fast diffusion and oxide growth
along the grain boundaries, the grain structure from the grain models through ports. The stages are W1 (1D
verification), W2 (the polycrystal), W3 (calibration and validation), W4 (stability, vapor, volatilization), W5 (the
fusion case) and the future W6 (neutron-irradiated tungsten, transmutation and new phases), with benchmarks B-W01 to
B-W22. The rows are in `oxide_scale_growth/parameters/`, the project in `<projects>/corrosion/tungsten_in_air/`. See

**Stage W1** (1.11.9, `sec:tungsten-oxidation-w1`): solver S11's one-dimensional sharp-interface path
(`solvers/deterministic/pde/polycrystal_oxidation/`, C++ equal to its Python specification on macOS arm64, the published
explicit scheme a second specification) and the study `verification_in_one_dimension.py` (B-W01 to B-W09). One and two
layers meet their closed forms at second order (B-W01, B-W03), and the model's oxygen ledger closes to round-off. What is
not met is kept as a strict expected failure with its cause:
- Huang et al.'s Stefan condition is not conservative (B-W02);
- their 1 nm and 1 ns grid cannot be run (B-W04);
- reading R3 has no value for one or two sublayers, and with the surface totals of their figures the scale is three
  times thinner than their Fig. 5, which would need a WO2 diffusivity about nine times their Table 2 (B-W05);
- Zhang et al.'s model rests on parts it does not print (B-W06 to B-W09).

The six validation papers are transcribed (`oxide_scale_growth/data/measurements/`, 1087 rows, facts only). Sikka and
Rosa's diffusivity confirms Huang et al.'s Table 2, and Huang et al.'s transition widths do not follow from Gulbransen and
Andrew. The author's decision WD9 makes S11 in 3D a grand-potential multiphase field, built on the phase-equilibria
plan's march, with B-W10 to B-W14 restated. See Version 1.11.9.

**Stage W1's open items, closed** (1.11.10; the author's decisions WD10 to WD15 of 2026-11-17, `sec:w1-open`): B-W05
with reading R13, B-W02 the model's own ledger (met), B-W04 on ten cells across the thinnest layer (met at 973 to 1273 K,
not at 873 and 923 K), the WO2 diffusivity factor a finding, W3 from AIMMS's reading of Zhang et al.'s model, the assumed
inputs accepted (WO2.9's uptake energy as well).

**Stage W2** (1.11.10, `sec:tungsten-oxidation-w2`): solver S11's three-dimensional path, the grand-potential multiphase
field on the phase-equilibria plan's `grand_potential_march.hpp` with opt-in additions (a third axis, a held surface, the
boundaries' projected mobility with delta D_gb held, seeding, the ledger at every step, an exact restart; the
solidification model unchanged bit for bit), its Python specification `polycrystal_field_specification.py`, the 1D path's
conservative interface (`interface_binding = "total_jump"`), and the grain structure through `grain_label_field/1`. The
study `polycrystal_in_three_dimensions.py` ran B-W10 to B-W15 on synthetic wells and boundary values
(`tab:w-ox-w2-controls`): the planar one layer converges (B-W10 (a), order 1.22, 0.13 %), the two layers reach 0.23 % at
an order of 0.72 (B-W10 (b) not met), the published inputs are not run (B-W10 (c): 4.6e6 to 2.3e15 explicit steps and no
jump in their stacks); B-W11 waits for its sources; B-W12 is not met (the diffuse boundary's capacity is of order eta);
the bicrystal is symmetric and convergent but keeps a capillary wedge at D_gb / D = 1 (B-W13 not met); the ledger and a
permutation of the grains (B-W14) and the restart and the port (B-W15) are met. In the formulation as built the
polycrystal's boundaries carry no oxygen ahead of the scale (one order parameter per oxide); the open items are
`sec:w2-open`. A movie of the polycrystal is in `visualization/animations/kinetics_and_thermodynamics/oxide_scale_growth/`. See
