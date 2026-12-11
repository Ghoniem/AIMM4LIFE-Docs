# Aggregate materials

Packed particles, such as sand, gravel, crushed rock and the ceramic and beryllium pebble beds of fusion blankets,
compressed and heated. The class lives in `material_models/aggregate_materials/`; its plan is
`docs/development_plans/aggregate_materials/aggregate_materials_plan.pdf` (stages A0 to A12, validation cases V1 to V17).

## `packed_particle_network`

Each particle is a rigid sphere or a deformable superquadric body, an internal network whose motion slaves its surface
(affine or quadratic shape matching, the pseudo-rigid body of Cohen and Muncaster). Particles touch through contact
between their deformed surfaces, with Hertz, Mindlin and Coulomb laws; they break by removal, replacement or splitting
along the bonds of their internal network; and heat crosses the packing through the contacts' solid spots and the gas
in their gaps, with the particles lumped, harmonic or resolved, coupled to the mechanics by friction heat and thermal
expansion. The report is `docs/Papers/packed_particle_network/packed_particle_report.pdf` (0.5.14).

## The five choices

| Choice | Here |
|---|---|
| Network | a packing from `geometry/generators/packing/` (Lubachevsky–Stillinger or Jodrey–Tory; equal, log-normal or uniform sizes; superquadrics, spheroids and spheres) in a die or a periodic cell |
| Representation | per particle, a rigid body or an internal network (level 0, 1 or 2) whose affine map slaves its superquadric; contacts as the edges between particles, in the states open, stick and slip |
| Dynamics | quasi-static compression: equilibrium at each step, then breakage events at frozen load; heat on the contact network (spot and gap conductances, helium after Petersen 1970) |
| Solver | the C++ march of spheres (`packing_march.hpp`) or of deformable particles (`deformable_march.hpp`), explicit (Verlet with Cundall's damping, or FIRE) or implicit (Newton, load control, arc length); the thermal network (`solvers/linear_algebra/thermal_network/`) |
| Coupling | friction heat and thermal expansion, `"staggered"`, `"iterated"` or `"none"`; ports to a material point, `homogenized_response/1` and `effective_conductivity/1` |

## Running it

```python
from material_models.networks.packed_particle_network.model import simulation_driver as driver
driver.build()
cfg = driver.configure("smoke", HEATING={"wall_temperature": 800.0})
output = driver.create_output(cfg)
result = driver.run(cfg, output)
output.finish(driver.gather(cfg, result, output))
```

or `simulations/run_simulation.ipynb`, or the model builder:
`aimms new-project bed --from networks/packed_particle_network/examples/compaction_with_heat.aimms`. The
dictionaries are `MATERIAL`, `SHAPE`, `PARTICLE`, `CONTACT`, `FRACTURE`, `PACKING`, `LOADING`, `MARCH`, `THERMAL`,
`COUPLING`, `HEATING`, `PARAMETER_OVERRIDES` and `OUTPUT`; the presets `"reference"` (200 Li4SiO4 spheres compressed by
1.5 % in a die, then heated from the floor at 700 K for 6 s; about ten seconds), `"smoke"` and `"deformable"` (affine
particles with bond-network splitting). Combinations not built (the quadratic map in the march, time dependence,
radiation, rolling resistance, the floor's heating of deformable particles) are refused by name; `HEATING.kind = "volumetric"` heats rigid and deformable particles from within, between the die's cooled x walls. A run writes the stress–strain and
k_eff–strain curves, the heating history, the events, the two port records, the materials rows it used (with the
estimated ones named), pictures of the bed and, when asked, a movie and VTKHDF files for ParaView.

The reference run (`simulations/reference_output/bed_reference/`) reaches 14.1 MPa at 1.5 % with k_eff rising from 0.74
to 1.06 W/m/K, and after 6 s of heating its mean temperature is 572 K and its axial stress 29.5 MPa (thermal expansion
against the die).

| Stage | Status |
|---|---|
| A0 skeleton, materials tables | done (0.4.41); every row filled in 0.5.9 (cited values and stated estimates) |
| A1 particle geometry | done (0.4.41) |
| A2 packing generation | done (0.4.41); V9's loose packing met by A6c's frictional compression (0.4.50) |
| A3 internal network, slaving map, energies | done (0.4.41) |
| A4 contact | done (0.4.41) but V2's comparison with Thornton and Yin |
| A5 the deformable particle between plates | done (0.4.44): the bulk-corrected Hertz law for stiff particles, Tatara's law tabulated for rubber-like ones (to D/2R = 0.2) |
| A6 the march | part a done (0.4.48): spheres in a periodic cell (Verlet with Cundall's damping or FIRE, Hertz-Mindlin-Coulomb, Love-Weber, energy books); V6 met against Duffy and Mindlin (0.13 %). Part b done (0.4.49): V10 met (exponent 1.524, Z_c 5.96 to 5.97). Part c done (0.4.50): V9.2 met, V7 recorded as not met (K / K_W 0.82 to 0.88). Part d1 done (0.4.51): walls, a piston and gravity. Part d2 done (0.4.52): the implicit march, load control and arc length. Part d3 done (0.4.53): the deformable particles in the march, and the milestone A1 -> A3 -> A4 -> A6 met (64 spheroids, explicit and implicit within 2.5e-8). A6 done |
| A7 observables | done (0.4.54): mean stress, fabric, coordination, force networks, wall stresses, a cylinder wall; the mean stress equals the wall stress (1.6e-4); V11 recorded; V12 met (Janssen's length to 2.2 %) |
| A8 fracture | done (0.4.55, 0.5.1, 0.5.3): the sphere's field under its contacts (Hiramatsu and Oka's center reproduced), the core criterion at the bonds, removal and replacement, V8 met against McDowell and Amon, the split with its refit, and the fragments in the march of deformable particles |
| A9 heat | part a done (0.5.4): the spot and gap conductances of a contact, heat through a packing of lumped spheres; V14 and V15 met. Part b done (0.5.6): friction heat, thermal strain of spheres, staggered and iterated coupling. Part c done (0.5.8): conduction inside the particles, harmonic and resolved (decision D10), V13 met. A9 is done for spheres; radiation and temperature-dependent properties move to A11 |
| A10 rendering | done (0.5.11): the particles' exact surfaces by stress, temperature or kind, the force network, cut-aways and dies; VTKHDF time series for ParaView; movies of die compaction, heating and breakage |
| A11 pebble beds | done: part a (0.5.9), the materials tables complete (cited values and stated estimates), helium from Petersen 1970, Abou-Sena et al.'s unloaded Li2TiO3 bed within 25 % at 50 and 500 C (its fall with temperature not reproduced); part b (0.5.19), V16, a Li4SiO4 bed compressed in a periodic cell against Reimann and Hermsmeyer (twice as stiff on loading, almost reversible on unloading, k_eff 16 to 35 % above; not met), and V17, a smaller heated Li2TiO3 bed after Van Lew, Ying and Abdou with 1 to 15 % of its pebbles removed (k* 0.67 at 15 % against 0.30; not met: the bed resettles and regains its contacts) |
| A12 application | done: part a (0.5.13), the driver, notebook, reference run, model-builder documents and typed ports; part b (0.5.14), the report `docs/Papers/packed_particle_network/` and this page; part c (0.5.26, 0.5.28), the report's example: volumetric heating of rigid and deformable particles, breakage during a hold, and 100 deformable Li4SiO4 pebbles crushed by 15 % (23 breaks) then heated, k_eff 0.89 of the uncrushed bed's (the 10 h hold not run) |
| A13 time dependence | done: part a (0.5.15), one particle (viscoelastic, Norton creep) and one contact (Lee and Radok, power-law creep of the neck after An et al.), V18 and V19 met; parts b and c (0.5.16), time in both marches, creep and relaxation holds and load steps through the driver, V20's time exponents met and its stress exponents not, V21 within 25 % of Reimann et al.'s correlation at 4.4 to 8.6 MPa and short at 2.2 MPa |

Code: `geometry/representations/particle_geometry.py`, `geometry/generators/packing/` (`packing_kernels`), and the
model's `model/particle_kernels/` (`particle_kernels`, with the march `packing_march.hpp`). Tests: `validation/tests/aggregate_materials/`.

## Scene export of the packed bed (1.7.6)

The packed bed's kept states (`OUTPUT.animation_states`) are exported as scene stages (the scene export
`particle_bed`; Version 1.7.6): rigid particles as **instances** of the unit superquadric (scaled by the
semi-axes, turned by the map, placed at the center: the MP4's particles exactly), a deformable map as a surface of
mapped meshes, the die's edges, floor and piston, the mean stress per particle; the MP4's turbo on a logarithmic scale
with limits fixed over the run; nothing interpolated. Blender's own import of an instancer keeps no instance attribute,
so the final tier draws instancers itself. The rendered movie of that release was removed from the repository (author decision 2026-11-13: the tracked movies are the ones made the original way); the model's movie is 
[`animation_pebble_bed_compaction.mp4`](../media/visualization/animations/networks/packed_particle_network/animation_pebble_bed_compaction.mp4).
