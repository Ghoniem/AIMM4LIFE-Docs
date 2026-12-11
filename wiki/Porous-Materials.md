# Porous materials: foams from the edges of a polycrystal

`material_models/networks/grain_edge_foam_ligament_network/` is the first model of the porous-materials class
(`material_models/classes/porous_materials/PLAN.md`, pulled forward from phase 7 by the author's decision of 2026-10-24). It
makes an open-cell foam from the triple lines of a grain structure (the struts) and its quadruple points (the nodes),
and loads the foam as a network of elastoplastic ligaments with failure. A foam made by a thermal process (grains
grown, or a boundary network relaxed by surface tension) is a porous material; lattices made by design (CAD and 3D
printing) are the [printed lattices](Printed-Lattices.md). The printed lattice built these foams in 0.4.25; release
0.4.37 moved them here.

## The five choices

| Choice | Here |
|---|---|
| Network | a `grain_edge_network/1` record (the vertex model's tessellation or relaxed 3D boundary network, the continuum model's grown grain map), or the straight edges of a periodic tessellation built by `geometry/generators/grain_edge_network.py` (Kelvin's packing perturbed, Voronoi, Laguerre) |
| Representation | the struts of `geometry/generators/foam/edge_network_foam.py` (`FoamSpec`, `foam_from_edge_network`) on the edges: cell size, mid-span radius or its distribution, Jang's length law, the area profile, short edges collapsed, a target relative density; then the embedded network of ligament segments and node zones |
| Dynamics | equilibrium at each increment at frozen internal variables, then the failure events at frozen load |
| Solver | the C++ lattice march, `solvers/deterministic/nonlinear/ligament_network/` (shared with the printed lattice since 0.4.37) |
| Coupling | in: `grain_edge_network/1` from `polycrystal_grain_dynamics` (participant `PorousFoam`); out: `homogenized_response/1` |

## Running it

`model/simulation_driver.py` has the dictionaries `EDGE_NETWORK`, `FOAM`, `MATERIAL`, `NETWORK`, `LOADING`, `FAILURE`,
`PARAMETER_OVERRIDES` and `OUTPUT`, and the presets `"reference"` (a perturbed Kelvin polycrystal of 16 grains made
into Jang struts of 316L at a target 6 % relative density, compressed in uniaxial stress to 10 % in 20 increments) and
`"smoke"` (to 2 % in 4 increments). A run writes the stress-strain curve, the failure events, the homogenized response,
`lattice_snapshot/1` snapshots, the figures and, when asked, pictures of the deformed solid (PyVista off screen) and
VTKHDF files.

In a coupled run, `GrainEdgeNetworkSource` publishes a grain model's network and `PorousFoam` writes the port's record
to a file (hashed in the run's provenance) and runs the driver on it. Four coupled foams (Voronoi, Laguerre with the
length law, relaxed Kelvin, a grown continuum microstructure) are compared in the grain-growth report, Section 6.8
(`docs/Papers/polycrystal_grain_dynamics/make_foam_figures.py`).

## Verification

- The move check: the coupled smoke case run through `PorousFoam` reproduces, bit for bit on the lock's machine class,
  the lock the printed lattice's driver made before the move (`reference/foam_driver_smoke.json`: 96 nodes,
  192 ligaments, 4 increments, none unconverged); elsewhere the record and every discrete outcome exactly.
- The driver's tessellation gives the vertex model's `grain_edge_network/1` columns exactly.
- The coupled run equals the model run alone on the same record, bit for bit (`test_grain_foam_coupling.py`).
- The foam builder (`validation/tests/geometry/test_edge_network_foam.py`): the cell size, every profile and the
  length law, distributions reproduced by their seed, the target density, the collapse of short edges.
- With flat faces the mean corner angle of a foam is 120° − 60° C/V exactly (`test_grain_edge_network.py`).

## Where it stands

Stages F0 to F4 of the class plan are done. Not yet built: the thermal network on the foam (the printed lattice's
coupling module stays in that model), a notebook and a tracked reference run, and the class's acceptance cases
(Hashin–Shtrikman bounds and a dilute-limit case as locked references). Harb et al. 2013's open-cell foam cases stay
with the printed lattice, which replicates that paper with idealized unit cells.

## Animation and scene export (1.7.6)

The grain-edge foam gains the opt-in `OUTPUT.animation_states` (every increment kept by the march's `KeptMarch`; every
other output the same, byte for byte), the animation `deformation` (the deformed solid by damage state, broken segments
as gaps, turning) and the scene export `deformed_solid`, the printed lattice's (the march's
`lattice_scene_export.py`): its solid moved and torn by every state, in millimeters (Version 1.7.6).
The rendered movie of that release was removed from the repository (author decision 2026-11-13: the tracked movies are the ones
made the original way); the model's movie is
[`animation_foam_compression.mp4`](../media/visualization/animations/networks/grain_edge_foam_ligament_network/animation_foam_compression.mp4),
the same run of the preset `reference` drawn by the model's own animation `deformation` through `make_animation`.
