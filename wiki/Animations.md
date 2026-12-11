# Animations

Showcase movies of AIMMS simulations. Most are about thirty seconds long, drawn in the display scheme of
the model that produced it, with the view turning slowly so that a three-dimensional structure is seen
from every side.

The files live in `visualization/animations/` of the
repository; GitHub plays an `.mp4` in the browser when you open its page. What each movie assumes is
recorded in `visualization/animations/README.md`.

New animations are added as results are produced.

**Where a movie is (1.7.0).** The folder was `docs/animations/` until release 1.7.0. Each movie now sits in the folder of
the material model that made it, `visualization/animations/<material class>/<model>/`, with its script and its
provenance record beside it. The data some movies are made from is kept for exchange, with its provenance and hashes,
under the same relative path in
`visualization/animation_data/`. Rendered
movies (USD scenes with OpenVDB volumes, Blender Cycles) are the plan of
`docs/visualization_plans/`, whose first
stage is Version 1.7.0. Since Version 1.7.1 a run's kept states can
be exported as a USD scene stage (`make_scene_export`; brittle fracture is the first model): the true scale in one
layer, the look and what is exaggerated in another. Since Version 1.7.3 a stage is rendered into a
movie by `make_rendered_animation`: a preview with OpenUSD Storm (seconds) or the final movie with Blender Cycles
(minutes), to the same standard, its frames kept as OpenEXR in the projects folder. Since Version 1.7.4
discrete DD is exported and rendered too, a long run in value clips. Since Version 1.7.5 the grain
maps (voxel labels) and the zircaloy SRCD's fields (resampled from its nodes to nested grids, the error measured) are
exported and rendered with the far octant cut away. Since Version 1.7.6 the printed lattice and the grain-edge foam
(solids torn by every state), the woven coupon (magnified as its MP4), the packed bed (particles as instances) and the
2D vertex grains (each grain a polygon) are exported and rendered. Since Version 1.7.7 the zinc stent
network is: its deployment, its corrosion life (struts receding to their remaining section, broken elements as gaps),
a coupled life with free Zn2+ in the wall, and the design gallery as instances.

## Rendered movies

The movies rendered with Blender Cycles in versions 1.7.3 to 1.7.7 were removed from the repository on 2026-11-13
(the author's decision: Blender renders are overkill with poor results for these movies). Every model's movie here
is made the original way: by the model's own animation through `make_animation`, and for the zinc stent by the
PyVista movies of its life report with the author's camera path. The scene exports and the render tiers stay in
the code; the version pages 1.7.3 to 1.7.7 describe the removed movies, which remain in the repository's history.

## Corrosion

The reference examples of the three models of `material_models/corrosion/` (release 1.11.7, stage K7 of the corrosion
plan), each made by the model's own animation through `make_animation` from a run that kept its states
(`OUTPUT.animation_states`; the same numbers with it on), 30.0 s at 24 frames a second, in
`visualization/animations/corrosion/`,
each with its record (the file's SHA-256, the run's commit and files, the state of every frame).

| Movie | What it shows |
|-------|---------------|
| [Nozzle throat firing](../media/visualization/animations/kinetics_and_thermodynamics/gas_phase_corrosion/animation_nozzle_throat_firing.mp4) | the reference firing of the carbon/carbon (G-90 graphite) nozzle throat, 4.0 s at 8.27 MPa and 3000 K (400 states): the insert's half-section with every cell colored by its temperature, the recession and the wall temperature |
| [Sodium loop wall](../media/visualization/animations/kinetics_and_thermodynamics/liquid_metal_corrosion/animation_sodium_loop_wall.mp4) | type 316 steel (alloy 3) in the sodium loop STCL-1 through its five exposures to 8000 h (441 states at equal times): the loop's loss and deposition cell by cell, and the depleted layer of the wall |
| [Cladding oxide and hydrides](../media/visualization/animations/kinetics_and_thermodynamics/stress_corrosion_cracking/animation_cladding_oxide_and_hydrides.mp4) | Zircaloy-4 cladding in water for 1461 d and through a shutdown (525 states): the oxide, the hydrogen in solution and in hydrides through the wall with the two solvi, the temperature |
| [Pin-loaded crack growth](../media/visualization/animations/kinetics_and_thermodynamics/stress_corrosion_cracking/animation_pin_loading_crack_growth.mp4) | the pin-loaded test of delayed hydride cracking at 250 °C (518 states): the specimen with the growing crack, the hydrogen and the temperature through the cycle, the stress intensity |

## Zinc stent

| Movie | What it shows |
|-------|---------------|
| [Zinc stent life, uniform corrosion](../media/visualization/animations/networks/zinc_stent_network/zinc_stent_uniform_life.mp4) | a 12-ring zinc stent corroding uniformly at Zn-2Cu-0.5Mn's calibrated rate to 37.9 months, struts colored by their remaining section; 60 s on the author's camera path: one slow turn about the stent's axis (0.4 degrees a frame), a zoom out, a flythrough of the lumen, a closing turn |
| [Zinc stent life under pitting](../media/visualization/animations/networks/zinc_stent_network/zinc_stent_pitting_life.mp4) | assumed Weibull pitting (seed 1) to the march's mechanical stop at 18.9 months, broken elements in orange; the same path |
| [Zinc stent break-up under pitting](../media/visualization/animations/networks/zinc_stent_network/zinc_stent_pitting_breakup.mp4) | seed 1 carried past the stop to 36 months with the corrosion state alone (geometry frozen), broken elements not drawn; the same path |
| [Zinc stent deployment](../media/visualization/animations/networks/zinc_stent_network/zinc_stent_deployment.mp4) | crimp, insertion, expansion against the artery and recoil (450 increments), 20 s, turning |
| [Stent design gallery](../media/visualization/animations/networks/zinc_stent_network/stent_design_gallery.mp4) | the gallery's stent designs one after another with their names, patterns and sizes |

**Make your own (1.0.12).** Any run whose model declares an animation can be made into a movie: *Animate* in the GUI,
or ask AIMMS ("make a movie of 3D grain growth"); a printed lattice can be previewed without loading, turning and
flown through (*Lattice preview*). See Version 1.0.12.

## Made by make_animation

| Movie | What it shows |
|-------|---------------|
| [Pebble-bed compaction](../media/visualization/animations/networks/packed_particle_network/animation_pebble_bed_compaction.mp4) | 200 rigid pebbles pressed to 4.5 %, 18 breaking, turbo stress and the live curve |
| [A woven coupon to failure](../media/visualization/animations/networks/woven_carbon_composite_damage_network/animation_woven_coupon_damage.mp4) | a one-ply plain weave pulled until it fails, damage colors, turning |
| [Crack growth](../media/visualization/animations/networks/brittle_fracture/animation_brittle_crack_growth.mp4) | brittle fracture's reference: the crack network opened over sigma_yy |
| [Zircaloy cluster fields](../media/visualization/animations/microstructure/spatially_resolved_cluster_dynamics/animation_cluster_fields.mp4) | the zircaloy SRCD's B1 march on the 200 nm cube to 1 dpa: mid-plane maps of the vacancy site fraction and the prismatic loop number density |
| [A grain-edge foam compressed](../media/visualization/animations/networks/grain_edge_foam_ligament_network/animation_foam_compression.mp4) | a 16-grain Kelvin foam of 316L compressed to 10 %, its solid colored by damage state, turning |
| [A sandwich-graded lattice, turned and flown through](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_sandwich_lattice_preview.mp4) | a 5x5x5 Kelvin lattice, no loading: one revolution, then a flythrough between the struts |

## Solid models

| Movie | What it shows |
|-------|---------------|
| [Assembling the liquid-lithium cathode](../media/visualization/animations/continua/cathode_model/cathode_version_2_assembly.mp4) | the five pieces of the cathode's design version 2, cut open by a quarter, put together in seven steps: three threaded joints screwed at their true leads, then the assembled cathode turning, with the lithium's flow (geometry only, no physics) |
| [Assembling the blanket's inboard segment](../media/visualization/animations/continua/fusion_blanket/inboard_segment_assembly.mp4) | how the parts of the blanket's inboard segment fit together: on a shortened display segment (1 m of the 7 m, its top closure and one side taken off), the silicon carbide inserts, the stagnant lead-lithium, the breeding lead-lithium, the homogenized first wall channel zone, the two main helium manifolds and their helium arrive along the machine's axis and seat where the built model has them, then the side and the top closure; an exploded view that closes; the pull back to the full 7 m segment and a slow turn about it; the cut at the mid-plane with the detailed section of stage B1 laid on it (geometry only, no physics); 61.6 s; see [Fusion blanket](Fusion-Blanket.md) |
| [Assembling the blanket's outboard segment](../media/visualization/animations/continua/fusion_blanket/outboard_segment_assembly.mp4) | how the parts of the blanket's outboard segment fit together, driven by the assembly sequence's data of stage B3: the model cut for display through the middle of a column (the cut is the movie's), the second blanket's steel stands and what it holds (inserts, stagnant and breeding lead-lithium, the first wall's channel zone) rises in place; the zone of its helium manifolds seats from behind, and the tungsten kink shell and vertical stabilizing shells, the first blanket's manifold zone and the first blanket arrive from the plasma's side, each along the radial line of the sector's middle; a close view of the top end (closures, turnaround windows, the inserts' ends); the whole segment, an exploded view that closes, a slow turn about the segment; the cut at the mid-plane (geometry only, no physics); 60.4 s; see [Fusion blanket](Fusion-Blanket.md) |

## Lithium flow in the cathode

| Movie | What it shows |
|-------|---------------|
| [A tracer in the cathode's lithium](../media/visualization/animations/continua/cathode_model/cathode_lithium_tracer.mp4) | a passive tracer carried by the computed steady flow of the lithium (release 1.6.3; inlet pressure 15.4 kPa, inertial losses): up the feed bore, through the graded Kelvin insert, out through the 73 holes of the nose and down the return path, from 0.35 ms to 1.41 s in log time; half of the lithium is new in the insert after 59 ms and at the outlet after 370 ms |
| [The lithium film on the cathode's nose](../media/visualization/animations/continua/cathode_model/cathode_lithium_film.mp4) | the lithium film emerging from the nose's perforations (reconstructed from the steady seepage), then the FuZE pulse as computed by stage C4: the film's surface to 1384 K, 45 nm of the 100 um film evaporated, the metal stays covered; the vapor drawn as dots (display, not computed); no film of stage C3's dry-out map dries under this pulse |
| [The cathode in five acts](../media/visualization/animations/continua/cathode_model/cathode_full_story.mp4) | 210 s in five acts: the version 2 assembly ending on the quarter cutaway; a half cut with the lithium filling the feed bore and then the insert (an illustration, not a computed flow), closing again; the nose's lithium film (fill reconstructed) under the FuZE pulse with its vapor (dots, a display of the computed evaporated mass); the heat of the pulse through the whole assembly from stage C4's 74 recorded 3D states, the rise on a log scale, with close-ups, a fly-through of the cooling lattice and a pull-out; act 5, the structural response from stage C5's 30 states: the von Mises stress on a log scale in the heat act's camera language, the displacement since the pre-pulse state on the shape magnified 30,000 times, and the ringing as the six lowest computed mode shapes, 3 s each at a display amplitude (the amplitudes the pulse excites need the dynamic stage C5b) |
| [The hypersonic leading edge, option B, Mach 5](../media/visualization/animations/continua/hypersonic_leading_edge/hypersonic_full_story_option_b_mach_5.mp4) and [Mach 10](../media/visualization/animations/continua/hypersonic_leading_edge/hypersonic_full_story_option_b_mach_10.mp4) | 210 s in five acts (1.12.10): the coarse vehicle and option B's printed tungsten cartridge assembled; the lithium filling the cartridge's own liquid regions by stage H6's fill march; the aerodynamic load and the lithium's evaporation on the nose; the heat of the 130 s exposure, cooled against dry to 40 s, the lithium colored by its recorded temperatures; the structural response of stage H7 (von Mises stress, the displacement magnified 20 times, the yield ratio, the struts' forces); the central span section |
| [The hypersonic leading edge, option A, Mach 5](../media/visualization/animations/continua/hypersonic_leading_edge/hypersonic_full_story_option_a_mach_5.mp4) and [Mach 10](../media/visualization/animations/continua/hypersonic_leading_edge/hypersonic_full_story_option_a_mach_10.mp4) | 144 s in three acts (1.12.10): the coarse vehicle assembled, its coated carbon-carbon nose leading edge cut; stage H5's heat over the 130 s exposure; stage H7's structural response (the stress index, the coating's strain over its limit, the displacement magnified 40 times, the spanwise stress) |

## Heat, structure and pulse trains in the cathode

| Movie | What it shows |
|-------|---------------|
| [The FuZE pulse through the cathode](../media/visualization/animations/continua/cathode_model/cathode_heat_transfer.mp4) | the thermal march of stage C4 (release 1.6.5): the FuZE pulse (32.89 J, the plasma's total power spread over the nose's curved surface, R15) heating the lithium film and the tungsten skin of the nose, then the cooling to 1.64 s as the heat passes into the skin, the struts, the flowing lithium and the solids; the pulse in linear time, the cooling in log time; 30 s; see [Cathode model](Cathode-Model.md) |
| [The Century pulse drying the nose](../media/visualization/animations/continua/cathode_model/cathode_dry_out.mp4) | stage C4's Century run with flowing lithium, footprint `flux_density` (a sensitivity: production uses `total_power`, R15) and a 1.78 µm film: the covered nose turning, then the 306.5 J pulse evaporating the whole film (the cap is bare between the recorded states at 245.0 and 260.5 µs, its tungsten to 1553 K), the heat entering the skin, struts, lithium and solids on a quarter cutaway (log temperature rise) and the cooling of the whole assembly to 1.64 s; the vapor reconstructed for display; 80 s; see [Cathode model](Cathode-Model.md) |
| [The cathode's structural response](../media/visualization/animations/continua/cathode_model/cathode_structural_response.mp4) | the quasi-static structural response of stage C5 (release 1.6.6) under stage C4's FuZE run: the von Mises stress and the temperature rise side by side in a meridional section through the pulse and the cooling to 1.64 s, the deformation magnified 33.6 times; the skin's outer layer at the apex reaches 48.8 MPa at 186 µs; 30 s; see [Cathode model](Cathode-Model.md) |
| [A train of Century pulses, flowing lithium](../media/visualization/animations/continua/cathode_model/cathode_pulse_train_century_flowing.mp4) | stage C6's coupled train (release 1.6.7) with the lithium flowing: the leading pulses resolved, the warm-up under the pulses' mean flux, the pulses at the periodic state and the cooling, each frame the nearest recorded state; 30 s; see [Cathode model](Cathode-Model.md) |
| [A train of Century pulses, stopped flow](../media/visualization/animations/continua/cathode_model/cathode_pulse_train_century_stopped.mp4) | the same flat view of the stopped-flow train of R16 (b) (173 of the run's 211 recorded states shown); 30 s; see [Cathode model](Cathode-Model.md) |
| [The stopped-flow train in three dimensions](../media/visualization/animations/continua/cathode_model/cathode_pulse_train_story_century_stopped.mp4) | 90 s in four acts on the train's phases, in the full-story movie's heat style on a quarter cutaway, colored by the rise above the state before the train on one log scale (0.001 to 1000 K), with a side panel of the named points and the periodic measure per pulse: the leading pulses resolved (23 s); the warm-up under the pulses' mean flux (25 s, a smooth heating, not resolved pulses); the pulses at the periodic state (25 s); the cooling (17 s). Nothing is interpolated; the structural results are not shown; see [Cathode model](Cathode-Model.md) |

## Solidification

| Movie | What it shows |
|-------|---------------|
| [Zinc alloy grains on TiC (movie A)](../media/visualization/animations/continua/solidification_microstructure/zinc_grains_on_titanium_carbide.mp4) | grains on TiC, free growth followed by the Scheil path; illustrative positions and impingement, light-blue melt, black particles |
| [Rotating full 3D volume (additional movie B)](../media/visualization/animations/continua/polycrystal_stochastic_lattice_dynamics/inert_particle_pinning_volume.mp4) | same verified replay as movie B, quarter cutaway exposing actual internal grains and black particles; slow 120-degree rotation in 30 s, 30 fps; recorded run information and explicit composition/physical-temperature gaps |
| [Grain growth with particles (movie B)](../media/visualization/animations/continua/polycrystal_stochastic_lattice_dynamics/inert_particle_pinning.mp4) | exact replay of the 3D 5% particle, seed-1 study; three sections, fixed black particles, lattice clock; still growing at the end; 30 s, 30 fps |
| [Zn-1Cu solidification (movie C)](../media/visualization/animations/continua/solidification_microstructure/zinc_copper_solidification.mp4) | illustrative 2D solidification and copper segregation; 30 s, 30 fps; ends at 99.865% solid, with the full-freezing and original copper-inventory misses retained |
| [A dendrite growing in three dimensions](../media/visualization/animations/continua/solidification_microstructure/dendrite_growth_3d.mp4) | stage PE7f of the grand-potential phase field (release 1.2.25, synthetic units): a seed grows into a needle with four fins along the cube axes (k = 0.5, Omega = 0.55, fourfold anisotropy 0.05, the double well); its surface in shiny brass by the interface's composition, turning about the growth axis, beside the tip's speed (steady from t = 1400) and Ivantsov's ratio (1.43, the tip no paraboloid at this coarse width); 121 recorded states with the frames between them interpolated for display (the author's request, 2026-11-18), 60 s; see [Phase equilibria](Phase-Equilibria.md) |
| [A dendrite growing into a supersaturated liquid](../media/visualization/animations/continua/solidification_microstructure/dendrite_growth.mp4) | benchmark S6 of the grand-potential phase field (release 1.2.23, synthetic units): a seed of a dilute binary alloy (k = 0.5, Omega = 0.55, fourfold anisotropy 0.02) grows into a dendrite with side branches, the solute piling up ahead of the tip; the composition in the laboratory frame with the march's moving window outlined, beside the tip's speed and Ivantsov's ratio, which approaches 1 (1.019 at t = 20000); 601 recorded states, 30 s; see [Phase equilibria](Phase-Equilibria.md) |

## Grain growth and recrystallization

| Movie | What it shows |
|-------|---------------|
| [Normal grain growth, two dimensions](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/grain_growth_2d_normal.mp4) | 2,000 grains of the vertex model coarsening to about 400: boundaries move by their curvature, junctions switch, small grains vanish |
| [Abnormal grain growth, two dimensions](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/grain_growth_2d_abnormal.mp4) | one special grain (eight times the matrix mobility) outgrowing a coarsening matrix: 994 grains at 8 s, 158 at 29 s |
| [Grain growth in three dimensions](../media/visualization/animations/continua/polycrystal_stochastic_lattice_dynamics/grain_growth_3d_cutaway.mp4) | a 96<sup>3</sup> lattice with the far octant cut away so the interior grains show, turning through one revolution while the structure coarsens |
| [Recrystallization in three dimensions](../media/visualization/animations/continua/polycrystal_stochastic_lattice_dynamics/recrystallization_3d_cutaway.mp4) | new grains with no stored energy growing into a deformed matrix of 350 grains, to full recrystallization |

The models are [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md): the vertex model of the boundary
network in two dimensions, and the stochastic lattice in three.

## Aggregate materials

| Movie | What it shows |
|-------|---------------|
| [Pebble-bed compaction](../media/visualization/animations/networks/packed_particle_network/pebble_bed_compaction.mp4) | 100 deformable Li4SiO4 pebbles pressed by a piston to 15 % axial strain, 23 of them breaking into 46 fragments, coloured by mean stress while the camera turns about 300 degrees around the die |

The run recorded 31 states and the frames between them are interpolated; the scripts that made it sit
beside it in `visualization/animations/`.

## Dislocation dynamics

| Movie | What it shows |
|-------|---------------|
| [Tungsten micropillar compression](../media/visualization/animations/microstructure/discrete_DD/pillar_compression_tungsten.mp4) | a tungsten pillar compressed at 900 K: the stress-strain curve leaves the elastic line, 2,293 segments, 597 surface exits, 175 bursts in 14 stress drops, the surface deformed by the plastic displacement |
| [Dislocation forest in a periodic copper cell](../media/visualization/animations/microstructure/discrete_DD/periodic_cube_dislocation_network_copper.mp4) | a periodic cell whose line is half straight threading lines and half glide loops, colored by the twelve face-centered cubic slip systems, junctions red |
| [Copper micropillar compression](../media/visualization/animations/microstructure/discrete_DD/pillar_compression_copper.mp4) | the same pillar in copper, cross slip switched off, 24 single-arm sources feeding 892 surface exits and 94 bursts |
| [Zirconium micropillar compression](../media/visualization/animations/microstructure/discrete_DD/pillar_compression_zirconium.mp4) | a zirconium pillar compressed off the c axis so that prismatic <a> slip is driven, 5,196 surface exits and 73 bursts in 31 stress drops; along c the easy system has zero Schmid factor and the pillar never yields |
| [Dislocation network in a periodic zirconium cell](../media/visualization/animations/microstructure/discrete_DD/periodic_cube_dislocation_network_zirconium.mp4) | an athermal hexagonal cell, lines colored by basal, prismatic and pyramidal plane, through yield at 6.7 MPa into softening |
| [Frank-Read source with an absorbing boundary](../media/visualization/animations/microstructure/discrete_DD/frank_read_source_copper_absorbing.mp4) | a source in copper emitting four loops; a loop that has glided wholly beyond the absorbing radius is removed, so loops leave and the source emits again |
| [An edge line through a field of loops](../media/visualization/animations/microstructure/discrete_DD/field_mixed_edge_s1.mp4) | an edge line driven through a random field of 1/2<111> and <100> loops: it bows between them, is held by four at once by sessile <100> junctions, and passes at 0.40 to 0.45 tau_0 (the [loop obstacle strength](../media/docs/Papers/loop_obstacle_strength/loop_obstacle_strength.pdf) report) |
| [A screw line through the same field](../media/visualization/animations/microstructure/discrete_DD/field_mixed_screw_s1.mp4) | the same field with a screw line, which passes at 0.15 to 0.20 tau_0 |

The model is [Dislocation dynamics: pillars and zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md).
Lines are drawn in the scheme of the model's `microstructure_picture.py`: a tube per segment colored by
its glide plane, with shades for the plane's Burgers vectors, junctions red and thicker, and the body or
cell translucent.

## Printed lattices

| Movie | What it shows |
|-------|---------------|
| [A tungsten heat exchanger at steady temperature](../media/visualization/animations/networks/printed_lattice_ligament_network/heat_exchanger_temperature.mp4) | Figure 3 of the graph Laplace conduction report turned and flown through: 1.4 million tungsten struts, graded 1:30, between 200 C below and 2000 C above |
| [The tungsten heat exchanger heating up](../media/visualization/animations/networks/printed_lattice_ligament_network/heat_exchanger_transient.mp4) | the same part at 200 C, its top stepped to 2000 C: the heat front crosses the graded lattice in log time and relaxes to the steady state, with k(T) and c_p(T) of tungsten |
| [A pressure pulse through the heat exchanger, base clamped](../media/visualization/animations/networks/printed_lattice_ligament_network/heat_exchanger_impact_reflecting.mp4) | the same part struck on its fine top face by a 1 MPa, 2 us pulse: the compression band crossing the graded lattice in 12 us, striking the clamped base and returning, every strut resting blue and changing color as the wave passes, the energies beside it; one revolution, then a flythrough to the far side (1.0.22) |
| [The same pulse, base absorbing](../media/visualization/animations/networks/printed_lattice_ligament_network/heat_exchanger_impact_absorbing.mp4) | the base on matched dashpots: the band reaches it and leaves, the dashpots taking 99.9 % of the pulse's work; one revolution, then a flythrough (1.0.22) |
| [Kelvin lattice in tension](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_lattice_tension.mp4) | a 5x5x5 Kelvin lattice of 316L between frictionless platens pulled to 8 % strain: struts yield, then break and are left as gaps, 376 broken at the end |
| [Kelvin lattice in compression](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_lattice_3x3x3_compression.mp4) | a 3x3x3 Kelvin lattice crushed to 24.5 % strain: a 17.5 MPa peak, then collapse as struts yield and fold. It shows no densification, because the model has no strut-to-strut contact yet |
| [Kelvin lattice crushed, no contact](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_crush_no_contact.mp4) | a 3x3x3 Kelvin lattice crushed to 85 % strain with the struts passing through one another: the stress reaches exactly zero at 37 % and the rest of the crush carries nothing |
| [Kelvin lattice crushed, with contact](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_crush_with_contact.mp4) | the same lattice with strut contact, to the same axes: a higher peak and more broken struts, stopping at 10.75 % when a perturbed fracture avalanche defeats the solver |

The model is [Printed lattices](Printed-Lattices.md). Struts are colored by
damage state -- intact gray, yielded yellow -- and a broken strut is drawn as an empty gap. Its failure
constants are assumed, chosen to show the failure path, not measured for a part.

The two are not a matched pair -- tension is 5x5x5 and compression 3x3x3 -- so compare the shapes
of the curves, not the counts: tension sheds load from a 9.5 MPa peak by brittle fracture, while
compression holds a 17.5 MPa peak and then collapses by yielding with a fifth as many breaks.

## Woven composites

| Movie | What it shows |
|-------|---------------|
| [Plain weave, 0/90 layup, in tension](../media/visualization/animations/networks/woven_carbon_composite_damage_network/woven_coupon_plain_0_90_tension.mp4) | the same in two plies at 0 and 90 degrees, the second shedding load as the first breaks |
| [Layer-to-layer interlock, with its conduction](../media/visualization/animations/networks/woven_carbon_composite_damage_network/woven_layer_to_layer_interlock_conduction.mp4) | an interlock coupon inside a drawn matrix, with the thermal conductivity and the electrical resistance along the load traced beside it as the load rises and sheds |

The model is [Woven composite damage network](Woven-Composite-Damage-Network.md). Yarns are
colored by damage state: intact gray, core broken red.

In the interlock movie the **matrix is drawn, not modeled** -- the model carries a matrix only as a named
attribute, and the reinforcement carries the whole load -- so the pink box shows where a matrix would be
and the title says so on every frame. Its load peaks at 132 MPa at 1.28 % strain and sheds to 16 MPa at
3.80 % as eleven beams break; over that path the resistance doubles while the conductivity falls only
15 %, because the thermal network keeps parallel pore and gap paths that the electrical network has not.

## How they are made

Nothing between a run's states is invented. The frame rate is chosen so that a movie lasts thirty seconds
and stays above about 24 frames a second, and the view advances 0.4 degrees a frame, one revolution over a
full-length movie.

Two qualifications: the pebble-bed movie interpolates between its 31 recorded states, as its section
above says; and the woven movies have more frames than the run has states, so each frame shows the nearest
recorded state and consecutive frames repeat one. Every other movie draws one computed configuration a
frame.

## Earlier results, copied into the gallery

Movies of earlier runs, copied from the campaign, reference and validation records they belong to (the
records themselves are unchanged). They are short clips of a few seconds, made before the view was set to
turn, so they do not read as the thirty-second showcases above.

### Other dislocation-dynamics runs

| Movie | What it shows |
|-------|---------------|
| [Forest hardening, tubes](../media/visualization/animations/microstructure/discrete_DD/forest_hardening_copper_microstructure_tubes.mp4) | the validation record of flow stress at a line density of 1e12, 40 s |

### Grain growth

| Movie | What it shows |
|-------|---------------|
| [Vertex reference](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/grain_growth_2d_vertex_reference.mp4) | the reference run of the two-dimensional boundary network, 4 s |

## Left where they are

The figures of the force-cutoff and OpenMP reports in `docs/Papers/` are not copied here: they are the
same Frank-Read source re-run at different numerical settings (three force cutoffs, two thread counts),
two of them sixteen minutes long, and they belong to the reports that discuss them.

## Zinc nanoparticle local-contact movies

The first two movies are complete: `contact_mechanisms.mp4` (pinning, co-migration and detachment, with a marginal-threshold inset) and `mobility_driving_regimes.mp4` (18 central trajectories and the original 162-case outcome inventory). Each is 60 seconds, 1920 by 1080 at 30 fps, with all 1800 frames decoded and checked. They read unchanged native C++ histories: all 14 endpoint fields match for 162 matrix cases plus one separate analytical co-migration reference. The maximum relative energy defect over retained transient observations is 4.132e-6, below 1e-5; it differs from the earlier endpoint-only maximum. These are dimensionless single-contact verification films. Physical Zn/TiC kinetics and resolved 3D grain-growth production remain pending.

| Movie | Content |
|---|---|
| [Contact mechanisms](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/contact_mechanisms.mp4) | Fixed particle, co-migration, release and marginal threshold |
| [Mobility and driving-force map](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/mobility_driving_regimes.mp4) | Six mobility ratios by three driving forces; nominal size-row collapse explicitly identified |
| [Resolved axisymmetric contact](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/resolved_annular_contact.mp4) | Computed surface/sphere contact, three matched mobilities and supercritical release; 60 s, 1080p/30 fps, native state/frame maps |

Black markers are particles; blue markers are boundary coordinates. These local diagrams do not compute a bowed boundary surface. The later spatial films retain the requested quarter cutaway, slow rotation and material/temperature captions.
