<p align="center"><img src="https://raw.githubusercontent.com/Ghoniem/AIMM4LIFE-Docs/main/media/docs/wiki/images/material_model_descriptions.svg" alt="Material Model Descriptions" width="96"></p>

# Material Model Descriptions

A short description of every material model of AIMM4LIFE™, for people deciding whether a model fits their problem and
for people deciding whether the platform is worth building on. Each description says **what the model does today**,
**where it applies**, and **how a user can extend it** to a new material or a new application. A line on **maturity**
says how far the model has been checked: *verified* means the numbers agree with exact solutions and conservation
laws, *calibrated* means constants were fitted to published measurements, and *validated* means predictions were
compared with measurements that were not used in the fit. The descriptions keep to what the models' own records
state.

<details open><summary><img src="https://raw.githubusercontent.com/Ghoniem/AIMM4LIFE-Docs/main/media/docs/wiki/images/material_model_descriptions.svg" width="28" align="middle" alt=""> <b>Material Model Descriptions</b> (open a class, then pick a model)</summary>

<details><summary><b>Networks</b>: materials made of connected members</summary>

- [Printed lattices](#printed-lattices)
- [Metal foams](#metal-foams)
- [Woven composites](#woven-composites)
- [Pebble and particle beds](#pebble-and-particle-beds)
- [Bioresorbable stents](#bioresorbable-stents)
- [Grain growth by boundary networks](#grain-growth-by-boundary-networks)
- [Tungsten recrystallization](#tungsten-recrystallization)
- [Fracture and fragmentation](#fracture-and-fragmentation)

</details>

<details><summary><b>Continua</b>: fields in solids and components</summary>

- [Liquid-metal cathode](#liquid-metal-cathode)
- [Fusion blanket](#fusion-blanket)
- [First-wall creep-fatigue life](#first-wall-creep-fatigue-life)
- [Hypersonic leading edge](#hypersonic-leading-edge)
- [Pitting corrosion of implants](#pitting-corrosion-of-implants)
- [Grain growth by phase field](#grain-growth-by-phase-field)
- [Grain growth by Monte Carlo](#grain-growth-by-monte-carlo)
- [Solidification](#solidification)
- [Crystal plasticity](#crystal-plasticity)

</details>

<details><summary><b>Kinetics and Thermodynamics</b>: reactions, corrosion and phase equilibria</summary>

- [Hot-gas corrosion](#hot-gas-corrosion)
- [Liquid-metal corrosion](#liquid-metal-corrosion)
- [Stress corrosion cracking](#stress-corrosion-cracking)
- [Oxide scale growth](#oxide-scale-growth)
- [Zinc transport in the artery wall](#zinc-transport-in-the-artery-wall)
- [Recrystallization kinetics](#recrystallization-kinetics)
- [Phase diagrams](#phase-diagrams)

</details>

<details><summary><b>Microstructure</b>: defects, dislocations and the properties they set</summary>

- [Radiation damage](#radiation-damage)
- [Radiation damage in space](#radiation-damage-in-space)
- [Mechanical properties](#mechanical-properties)
- [Zirconium mechanical properties](#zirconium-mechanical-properties)
- [Dislocation dynamics](#dislocation-dynamics)
- [Properties from material reports](#properties-from-material-reports)

</details>

<details><summary><b>Transport</b>: particles and heat arriving at a surface</summary>

- [Plasma heat flux](#plasma-heat-flux)
- [Ion collisions in solids](#ion-collisions-in-solids)

</details>

</details>

How the models share code and exchange data is on [Material models](Material-Models.md); the mathematics of each is
on its Theory page; the movies are on [Animations](Animations.md).

---

## Networks

Materials whose behavior is set by connected members: struts, yarns, particles in contact, grain boundaries, cracks.
The model follows each member, so that damage in one place shifts load to its neighbors.

### Printed lattices

*In the code: `printed_lattice_ligament_network`.*

**What it does today.** Computes how a 3D-printed lattice carries load in tension or compression, from first yield
through the failure of struts and nodes to collapse, and how it conducts heat. Every strut is a set of elastoplastic
beam segments. The lattice generator makes cubic, body-centered, face-centered, octet, diamond, Kelvin,
Weaire-Phelan and random (Voronoi) cells, or reads strut centerlines from an STL file. Further studies run on the
same lattice: a heat exchanger with coolant, Joule heating, impact waves, and hydrogen or tritium diffusion with
trapping. The reference case is a stainless steel 316L lattice crushed between platens.

**Where it applies.** Lightweight structural lattices, energy absorbers, lattice heat exchangers, and hydrogen
retention in porous fusion components.

**How to extend it.** A new alloy is a table of properties with sources (Ti-6Al-4V, 316L and AlSi10Mg are included).
A new geometry is a choice of cell, size and strut radius, or an STL file. Loading, failure and thermal settings are
options of the run.

**Maturity.** Verified against a continuum finite-element solid (stiffness within 5 %). Absolute strengths of printed
lattices are not yet validated, and most alloy rows are assumed values awaiting measured strut data.

### Metal foams

*In the code: `grain_edge_foam_ligament_network`.*

**What it does today.** Computes the compression of an open-cell foam whose struts follow the edges of a grain
structure, the way foams made by thermal processes form. The foam is loaded as a periodic network of elastoplastic
ligaments. The reference case gives the modulus, the peak stress and the collapse mode, and a study gives how
stiffness and strength scale with density and how cell irregularity lowers stiffness.

**Where it applies.** Metal foams for energy absorption and porous structures, and foams whose skeleton comes from a
real or simulated grain structure.

**How to extend it.** Supply a grain-edge network (from the grain growth models, or a Kelvin, Voronoi or Laguerre
tessellation), the strut profile and the density, and the alloy's property table.

**Maturity.** The ligament mechanics are verified against exact lattice solutions. The model has not been compared
with a measured foam; it has no platens or densification yet.

### Woven composites

*In the code: `woven_carbon_composite_damage_network`.*

**What it does today.** Computes the whole tensile curve of a woven carbon cloth coupon, including the load drops as
tows crack, break and pull out, and how its electrical and thermal conduction change with damage. One network carries
both the mechanics and the conduction. It is calibrated to eight published specimens of graphite-coated carbon cloth
(errors of 7 to 11 % in modulus, strength and peak strain). A textile generator makes plain, twill, satin and 3D
weaves.

**Where it applies.** Design of woven and carbon-carbon composites, and damage sensing by electrical resistance during
loading.

**How to extend it.** Add measurements for a new cloth and refit the four parameters with the supplied calibration
study; choose another weave from the generator; switch on the viscoelastic or oxidation options.

**Maturity.** Calibrated on the 2D form of the model. The 3D form runs on nominal parameters, and the conduction
results are predictions without data to check them yet.

### Pebble and particle beds

*In the code: `packed_particle_network`.*

**What it does today.** Computes a packed bed of particles compressed in a die and heated: contact forces, crushing of
particles into fragments, and heat flow through contacts, gas gaps and radiation. Particles are spheres or more
general rounded shapes. The reference case crushes 200 lithium orthosilicate pebbles and gives the bed stress with
breakage and the effective thermal conductivity in helium. An unloaded lithium titanate bed is predicted within 25 %
of measurements.

**Where it applies.** Ceramic breeder and beryllium pebble beds of fusion blankets; sand, gravel and crushed rock.

**How to extend it.** Add a material table (quartz sand, Li4SiO4, Li2TiO3 and beryllium are included) and a gas;
choose particle sizes, packing, contact and fracture laws. Creep and viscoelastic contacts are available.

**Maturity.** Contact, packing and heat laws are verified. Two validation cases on compressed beds are not met (the
elastic model is about twice too stiff on first loading), and pebble strength data are estimates.

### Bioresorbable stents

*In the code: `zinc_stent_network`.*

**What it does today.** Computes the life of a zinc stent that dissolves in the body: crimping and expansion against
an artery, corrosion strut by strut over months, the breaking of struts and the shift of load to those that remain.
Six families of stent designs are driven by tables of dimensions, with solid models and STEP export. Corrosion rates
are fitted to published animal data for pure zinc and for a Zn-Cu-Mn alloy. A coupled study adds zinc ions in the
artery wall and ranks designs.

**Where it applies.** Bioresorbable coronary stents and pediatric pulmonary-artery scaffolds; comparing designs before
bench and animal tests.

**How to extend it.** A new design is a new row set in a design table, with no code change. A new alloy needs its
flow law and corrosion rate; the model refuses to run on missing data rather than guess.

**Maturity.** The mechanics are verified against exact solutions and a continuum model. Not yet validated against a
measured inflation; no design has been certified against the life requirement, and the pediatric program awaits
partner test data.

### Grain growth by boundary networks

*In the code: `polycrystal_boundary_network_vertex_dynamics`.*

**What it does today.** Follows the grain boundaries of a 2D polycrystal as they move under their own tension, with
grains shrinking, vanishing and swapping neighbors. Options add boundaries whose energy and mobility depend on
misorientation, pinning by particles, stored energy and slow junctions, giving normal and abnormal growth. It also
makes grain structures (Voronoi and Laguerre, 2D and 3D) and grain statistics.

**Where it applies.** Annealing and grain-size control, particle pinning (for example nanoparticles in cast alloys),
and making starting grain structures for other models.

**How to extend it.** Replace the benchmark boundary energy and mobility with a material's measured values, and
choose the boundary laws and particle populations.

**Maturity.** Verified against exact laws of grain growth (area conserved to round-off, published topology
statistics reproduced). Runs in benchmark units; no comparison with experiment yet. The 3D network stops at its
first topological change, so 3D growth runs on the phase-field and Monte Carlo models.

### Tungsten recrystallization

*In the code: `tungsten_recrystallization_vertex_dynamics`.*

**What it does today.** Computes how fast cold-rolled tungsten recrystallizes when annealed: nuclei on prior grain
boundaries, growth driven by stored energy that recovers with time, and a boundary mobility that depends on
temperature. The mobility is calibrated on published half times at 1200 and 1350 °C and then predicts the half times
at 1250 and 1300 °C within 15 %. Sensitivity indices show which inputs matter.

**Where it applies.** Service-temperature limits of tungsten plate in fusion plasma-facing components.

**How to extend it.** Another metal or plate needs its measured half times or fraction curves, its stored energy and
its recovery data in the parameter file.

**Maturity.** Calibrated on one data set. It does not yet reproduce the shape of the measured curves (no incubation
time), and the grain-resolved form its name promises is not built.

### Fracture and fragmentation

*In the code: `brittle_fracture`, with its study `fragmentation`.*

**What it does today.** Grows networks of interacting cracks in a brittle solid: cracks kink, branch, join and cut the
body into pieces. The method is published (Ghoniem, 2026) and gives stress intensity factors within a few percent.
The reference case splits a disk under diametral compression. The fragmentation study starts from a random
population of flaws and runs ensembles under compression or thermal shock, with crack-face contact, a toughness that
varies in space, and runs that pause and resume.

**Where it applies.** Ceramics, rock and brittle plasma-facing materials; the Brazilian disk test; thermal-shock
resistance.

**How to extend it.** A material needs its elastic constants and toughness. Flaw populations, loading programs and
ensemble designs are files a user edits.

**Maturity.** Verified against exact crack solutions. Not yet validated against measured fracture loads; the
fragmentation statistics are being rerun after a correction and no scaling law is claimed yet.

---

## Continua

Components and microstructures described by fields: temperature, stress, composition, phase.

### Liquid-metal cathode

*In the code: `cathode_model`.*

**What it does today.** Computes how a tungsten cathode wetted by flowing liquid lithium survives the heat pulses of a
Z-pinch fusion plasma. A parametric solid model (five threaded pieces, a perforated nose, a graded porous insert) is
joined to the lithium flow through the pores, the evaporating film on the nose, heat transfer and the structural
response, in one coupled run over a train of pulses. For the reference pulse the film stays 162 K below boiling and
the skin stress is under 5 % of its limit; with the flow stopped a pulse train never settles.

**Where it applies.** Liquid-metal plasma-facing electrodes and, more widely, capillary-fed porous components under
pulsed heating.

**How to extend it.** Every dimension is a row of a design table; operating conditions, materials and closure
constants are rows with sources. A new design needs no code change.

**Maturity.** Verified (energy balances close to round-off; a coupled run equals its parts). Not validated: no
measured cathode exists to compare with, and many inputs are assumed.

### Fusion blanket

*In the code: `fusion_blanket`.*

**What it does today.** Builds the solid model of the blanket and first wall of the Fusion Nuclear Science Facility
from a table of dimensions: the mid-plane section, the inboard and outboard segments and a full sector of 25 parts,
with STEP files, dimensioned drawings and ready meshes for thermal and structural analysis. Two published designs come
from the same builder. Volumes match exact formulas, no two parts overlap, and sixteen sectors close the torus.

**Where it applies.** The starting geometry for blanket and first-wall analysis, design variants, and exchange with
CAD and finite-element codes.

**How to extend it.** Edit rows of the design table (a new design is a new table); switch detailed coolant channels
on; choose mesh sizes in a parameter file.

**Maturity.** Geometry only: it runs no physics itself. About half of the dimensions are read from publications and
the rest are stated assumptions.

### First-wall creep-fatigue life

*In the code: `first_wall_creep_fatigue`.*

**What it does today.** Studies how pulse length and duty cycle set the life of a fusion first wall made of EUROFER 97
steel with a tungsten layer. The dislocation-based material model with a damage law sits at every point of a
finite-element model of the wall. The damage law is calibrated to published fatigue tests (lives within a factor of
1.25 at 550 °C), the wall temperature is computed through a pulse (hottest steel 482 °C), and the first pulses of
stress and damage are computed.

**Where it applies.** Lifetime of pulsed fusion components, and of other hot steel structures under cyclic thermal
load with hold times.

**How to extend it.** Operating conditions, pulse scenarios, the damage law and test data are rows of parameter files
with sources; the damage model exports to COMSOL.

**Maturity.** Calibrated at the material level. The study is paused before the lifetime stage: lives quoted so far
are extrapolations from the first pulses, and irradiation is not yet included.

### Hypersonic leading edge

*In the code: `hypersonic_leading_edge`.*

**What it does today.** Computes the heating, cooling and stresses of a vehicle's nose leading edge at Mach 5, 8 and
10, for two designs: a coated carbon-carbon edge that cools by radiation, and a 3D-printed tungsten edge with a
lattice wick cooled by pumped lithium that evaporates through a perforated skin. At Mach 10 the uncooled tungsten
edge reaches 2642 K in 40 s; the lithium-cooled edge holds 1432 K for the full 130 s with a 0.5 W pump. Four movies
tell the whole story from assembly to structural response.

**Where it applies.** Hot structures of hypersonic and space vehicles; comparing actively cooled printed designs with
passive ones.

**How to extend it.** Flight points, materials, coolant and solver settings are rows of parameter files; the vehicle
and the edge are design tables. A measured or computed surface load can replace the built-in one through a declared
port.

**Maturity.** Verified (energy closes to 1e-9). Many inputs are estimates, there is no comparison with flight or test
data, and the failure assessment is not finished.

### Pitting corrosion of implants

*In the code: `zinc_crown_phase_field`.*

**What it does today.** Resolves how a metal surface dissolves where its protective film is broken: the moving
corrosion front, ion transport in the fluid, and the speeding of corrosion by stress, on a 3D mesh of a stent strut.
It measures pit shape and statistics and passes them to the stent model as a corrosion law.

**Where it applies.** Stress-assisted localized corrosion of bioresorbable implants; supplying corrosion laws to
component-scale models.

**How to extend it.** A new metal needs five kinetic constants and its elastic and plastic properties; surface
defects are seeded from a chosen distribution.

**Maturity.** Verified against exact moving-front solutions. Zinc's kinetic constants are not available from any
source in hand, so results are in scaled units; the model serves calibration, with no ready-made study yet.

### Grain growth by phase field

*In the code: `polycrystal_phase_field_dynamics`.*

**What it does today.** Computes grain growth in 2D and 3D on a grid by two continuum methods. A 3D run from 80,000
grains reproduces published grain statistics (13.7 faces per grain) and the growth law in about five minutes.

**Where it applies.** Reference grain-growth statistics, and grown 3D microstructures as input to the foam and
oxidation models.

**How to extend it.** Supply a material's boundary energy, mobility and grid spacing in place of the benchmark
values.

**Maturity.** Verified against exact shrinking-grain and topology laws. Benchmark units and equal boundaries only; no
comparison with experiment yet.

### Grain growth by Monte Carlo

*In the code: `polycrystal_stochastic_lattice_dynamics`.*

**What it does today.** Computes grain growth and recrystallization as random boundary jumps on a lattice, with
nucleation, stored energy and inert particles that pin boundaries. Results are the same on any number of processor
threads. It agrees with the boundary-network model on the same microstructure within 4 %, with nothing fitted, and a
particle-pinning study was run for titanium carbide in zinc.

**Where it applies.** Annealing after deformation, recrystallization kinetics, grain refinement by particles.

**How to extend it.** Calibrate the lattice clock for a material's boundary energy and mobility with the supplied
study; set orientation classes, stored energy and particle fractions.

**Maturity.** Verified. Benchmark units; no comparison with experiment yet.

### Solidification

*In the code: `solidification_microstructure`.*

**What it does today.** Computes what freezing leaves in an alloy, at three levels of detail: the solidification path
and segregation (equilibrium and Scheil), the dendrite tip and arm spacing, and a phase-field simulation of dendrites
and many grains in 2D and 3D with nucleation on particles. It uses AIMM4LIFE's own thermodynamic solver, with no
third-party software or database. For a copper-zinc alloy it gives the non-equilibrium freezing range; for the zinc
alloy program it gives paths across a five-element composition space.

**Where it applies.** Casting and additive manufacturing: segregation, freezing range, phase selection, grain
refinement by inoculants.

**How to extend it.** A new alloy needs a thermodynamic description transcribed from a published assessment, then the
cooling conditions and kinetic constants (diffusivities, interface energies), which have no defaults.

**Maturity.** Verified (a 2D dendrite meets the exact tip relation within 3 %). The phase-field cases are synthetic,
and zinc's kinetic constants are gaps, so grain sizes are indicative.

### Crystal plasticity

*In the code: `polycrystal_plasticity`.*

**What it does today.** Computes how a polycrystal deforms grain by grain: as an average over grains, or as a full
3D field of stress and slip in a voxel microstructure. A dislocation-based law carries the microstructure of the
mean-field model onto slip systems, with obstacles from irradiation that moving dislocations clear away. For EUROFER
97 steel it gives tensile curves from 20 to 550 °C and after irradiation, and shows irradiated grains forming cleared
slip channels where unirradiated ones harden evenly. It exports as an Abaqus UMAT and a COMSOL External Material.

**Where it applies.** Stress-strain response of polycrystals; loss of ductility and flow localization in irradiated
steels; material laws inside finite-element codes.

**How to extend it.** A new alloy needs elastic constants, a parameter set mapped from the mean-field model, and
measured true stress-strain curves; irradiated cases need loop density and size.

**Maturity.** Verified. The EUROFER 97 tensile constants are fitted and identified, but the fit misses its own
tolerance above 450 °C, so the set is reported as computed, not calibrated.

---

## Kinetics and Thermodynamics

Reactions between a material and its environment, and the phases an alloy forms.

### Hot-gas corrosion

*In the code: `gas_phase_corrosion`.*

**What it does today.** Computes how fast a wall recedes under a hot reacting gas: the gas state along the wall,
transport through the boundary layer, surface reactions, and heat conduction into a wall whose surface moves. The
reference case is a carbon-carbon rocket nozzle throat in a published motor firing; the computed erosion rate is 18 %
below the measurement with nothing fitted to it.

**Where it applies.** Rocket nozzle erosion, and other walls attacked by combustion gases.

**How to extend it.** Copy the example's parameter file for another wall or gas, add its surface reactions, and edit
the nozzle's design table. The class guide lists the steps.

**Maturity.** Compared with several published firings (within 4 to 26 %). The agreement depends on an assumed thermal
model of the insert, and metallized propellants are over-predicted.

### Liquid-metal corrosion

*In the code: `liquid_metal_corrosion`.*

**What it does today.** Computes corrosion of steel in flowing liquid metal around a loop: dissolution in the hot leg,
deposition in the cold leg, and the loss of chromium, nickel and manganese from the steel by diffusion under the
receding surface. The reference case is type 316 steel in a published sodium loop over 8000 hours; computed weight
loss is 64 to 92 % of the measured values, with four constants fitted at one condition.

**Where it applies.** Sodium-cooled reactor cladding and piping; with new property data, lead and lithium systems.

**How to extend it.** Write the liquid's properties, edit the solubility, steel, diffusion and loop rows, and fit the
surface constants to one condition with the supplied study.

**Maturity.** Calibrated at one condition and compared with a second loop (within a factor of two). Its temperature
dependence is too weak, and the loop's dimensions are assumed.

### Stress corrosion cracking

*In the code: `stress_corrosion_cracking`.*

**What it does today.** Computes environment-assisted cracking in two steps: what the environment does to the metal
(water chemistry, oxide growth, hydrogen uptake and hydrides), then crack growth by a measured velocity law gated by
that hydrogen. The reference case is Zircaloy fuel cladding in reactor water with the international
delayed-hydride-cracking test; the oxide law reproduces 43 published coupons to 16 % with no fitted constant. A
turbine-disc steel is a second example.

**Where it applies.** Nuclear fuel cladding, steam turbine discs, and other cracking set by environment and stress.

**How to extend it.** Choose the crack-growth law, copy an example's parameter file, add the transcribed test tables
and the water chemistry.

**Maturity.** Verified, with oxide and hydrogen laws checked against published tests. The crack velocities reproduce
the published fit of the same specimens, which checks the model's arithmetic and is not an independent validation.

### Oxide scale growth

*In the code: `oxide_scale_growth`.*

**What it does today.** Computes the growth of a layered oxide scale into a metal: in 1D with sharp layer boundaries,
and in 3D on a polycrystal where each grain and each oxide is tracked and grain boundaries carry oxygen faster. The
example is tungsten in air with its four oxides. Oxygen is conserved to round-off, and six sets of published
measurements are transcribed for calibration.

**Where it applies.** Oxidation of tungsten in a fusion loss-of-vacuum accident; scale-forming metals at high
temperature.

**How to extend it.** Edit the metal's and oxides' rows and add measurement files; grain structures arrive from the
grain growth models.

**Maturity.** Verified against published 1D models. The 3D inputs are synthetic so far: calibration and validation
against the measurements, evaporation of the oxide and breakaway are the next stages.

### Zinc transport in the artery wall

*In the code: `arterial_zinc_transport`.*

**What it does today.** Computes where zinc ions released by a dissolving stent go: diffusion through the layers of
the artery wall, binding to tissue, clearance, and the growth of tissue over the struts. It runs in a loop with the
stent model, so that tissue coverage changes the corrosion rate and the corrosion feeds the wall.

**Where it applies.** Comparing stent designs by the zinc exposure of the wall against cell-toxicity thresholds;
other degradable implants.

**How to extend it.** Supply transport coefficients for the tissue; all are required inputs with no defaults.

**Maturity.** Verified against exact solutions, with zinc conserved. Not validated: no measured coefficients are
available, so it ranks designs and does not predict concentrations.

### Recrystallization kinetics

*In the code: `recrystallization_kinetics_network`.*

**What it does today.** Computes the recrystallized fraction against time as a small set of rate equations, for
nucleation at sites, at a constant rate or on grain boundaries, in 2D or 3D, with recovery. It runs in half a second
and agrees with the classical closed forms to nine digits. It can take the stored energy from the mechanical
properties model.

**Where it applies.** Fast screening of annealing schedules; the mean-field partner of the grain-resolved models.

**How to extend it.** A material needs its boundary mobility and activation energy, stored energy, nuclei density and
a recovery law in a parameter file.

**Maturity.** Verified. Benchmark units: no material is represented yet.

### Phase diagrams

*In the code: `computed_phase_diagrams`.*

**What it does today.** Computes which phases an alloy forms at a temperature and composition, by minimizing the
Gibbs energy with AIMM4LIFE's own solver (no third-party thermodynamic software or database). It gives equilibria,
driving forces, property diagrams, binary diagrams and ternary sections. It reproduces 34 of 40 published invariant
points across six binary systems, and covers the zinc-rich corner of Zn-Cu-Li-Mn-Ti for stent alloys and parts of
Zr-Fe-Cr-Nb for cladding alloys.

**Where it applies.** Alloy design; input thermodynamics for solidification, corrosion and phase-field models.

**How to extend it.** Add a system by transcribing a published thermodynamic assessment into a data register (each
value with its source and a second reading), or load a database file.

**Maturity.** Verified against the publications' own calculated diagrams; where a published description misses its
own figure it is kept as printed and the miss is reported. Comparisons with measurements are a later stage.

---

## Microstructure

The defects inside the material, and the mechanical properties they set.

### Radiation damage

*In the code: `mean_field_cluster_dynamics`, with its studies `eurofer97` and `zirconium`.*

**What it does today.** Computes how irradiation fills a metal with defects over time: dislocation loops of two kinds,
cavities with helium, and the swelling they cause, as averages over the material. The main study is EUROFER 97 steel
under a fission or fusion neutron spectrum, on a network of half a million reactions solved by fast stiff solvers. At
5 dpa the loop density and size fall inside the ranges measured on this steel, and swelling stays below the measured
bound. Either study can be advanced step by step at one material point under a temperature and a dose rate, for
another model to read its loops (zirconium: its a-loops and c-loops, with no declared range of validity and a fit
not yet remade after its atomic volume was corrected).

**Where it applies.** Steels for fusion and fission reactors: the effect of dose, temperature, dose rate and helium;
supplying irradiation obstacles to the hardening and dislocation models.

**How to extend it.** Temperature, dose rate and spectrum are options. A new material needs its defect energies and
reaction parameters in a workbook.

**Maturity.** Verified against the frozen research code it came from. The comparison with measurements is across a
gap in dose (5 dpa computed, 15 to 32 dpa measured), and the march to 40 dpa does not yet complete.

### Radiation damage in space

*In the code: `spatially_resolved_cluster_dynamics`.*

**What it does today.** Resolves radiation damage inside a crystal or a polycrystal of zirconium alloy in 3D: mobile
defects diffuse at different speeds along different crystal directions and are absorbed at grain boundaries, while
ten families of dislocation loops grow at every point. The loop kinetics are calibrated against 150 published
neutron-irradiation measurements from eleven data sets. The reference run shows loops arranging themselves in layers
47 nm apart, inside the measured range of 15 to 55 nm. A GPU version of the march is built.

**Where it applies.** Zirconium fuel cladding: loop structure against dose, temperature and grain size, the basis for
predicting irradiation growth and creep.

**How to extend it.** Material constants are database records; measurements are tables; mesh, irradiation and solver
settings are options. Alloying chemistry would be an added set of reactions.

**Maturity.** Calibrated in the uniform limit (densities within about 0.4 decade). The spatially resolved results are
not yet validated against a measurement, and the layer amplitudes are not converged with the mesh.

### Mechanical properties

*In the code: `mean_field_dislocation_density`.*

**What it does today.** Predicts tension, creep, fatigue and creep-fatigue of a steel from the evolution of its
dislocation structure: mobile and stored dislocations, subgrains, internal stress and damage. One set of constants
for EUROFER 97 covers creep rates (within about a quarter decade), cyclic softening in 19 tests, a cycle with a hold,
and tension to 500 °C; 20 of 20 fatigue lives fall within a factor of two. One strength factor per heat extends it to
F82H, T91, HT9, Grade 91 and Grade 92. It exports as an Abaqus UMAT and a COMSOL External Material, and its
predictions are ready-made studies in the Model Builder.

**Where it applies.** Design life of high-temperature steel components for fusion, fission and power plants;
material laws for finite-element analysis.

**How to extend it.** Add an alloy by a mapping (a strength factor and its damage clock) or by a full parameter set
fitted with the supplied calibration studies; test data are files with sources. New mechanisms are options that are
off by default. First parameter sets for zinc alloys exist.

**Maturity.** Calibrated on published data for EUROFER 97 and five other steels. Deformation at and above 650 °C is a
stated limit, primary creep strain is too large, and irradiated behavior is planned.

### Zirconium mechanical properties

*In the code: `zirconium_mechanical_properties`.*

**What it does today.** Computes thermal creep of zirconium and its alloys from the same dislocation physics as the
steel model, with slip on the systems of the hexagonal crystal and the texture of the product (tube or plate). It is
compared with 348 published creep rates of pure zirconium (about half a decade overall) and has presets for
Zircaloy-2, Zircaloy-4 and Zr-1Nb.

**Where it applies.** Creep of nuclear fuel cladding and zirconium structures; the base for irradiation creep when
joined to the radiation damage model.

**How to extend it.** Edit the parameter file, add an alloy's data tables, and supply the texture as crystal axes and
weights.

**Maturity.** Research stage. Calibrated for thermal creep only; some data series are missed by more than a decade,
and it is not yet a ready-made study.

### Dislocation dynamics

*In the code: `discrete_DD`.*

**What it does today.** Follows individual dislocation lines in a crystal as they glide, multiply, form junctions,
annihilate and leave through surfaces, in cubic and hexagonal metals, in a bulk cell or a micropillar. It runs on
processors and on GPUs (4 to 11 times faster on a data-center GPU). Examples: copper, iron, tungsten and zirconium;
tungsten pillars compressed from 300 to 900 K; forest hardening in copper. Climb by vacancy diffusion is a first
option for high temperature.

**Where it applies.** Strength of small volumes; hardening by dislocation forests and irradiation loops; measuring
the constants that the mechanical properties model uses, in place of fitting them.

**How to extend it.** A new metal is a file of crystal structure, elastic constants and mobility law. Starting
microstructures, loading and boundaries are options; irradiation loops arrive from the radiation damage model.

**Maturity.** Verified against exact solutions and an independent code. Comparisons with pillar experiments and
published hardening are encouraging but are single realizations, not yet validation.

### Properties from material reports

*In the code: `empirical_models`.*

**What it does today.** Answers "what is this property at these conditions?" from the material property reports that
AIMM4LIFE generates, with no physics of its own: a table of nominal values with bands and sources, stress-strain
curves in three standard forms, and creep curves. Reports exist for EUROFER 97, F82H, tungsten, vanadium alloys,
zirconium, zinc, silicon carbide and lithium. It is reached from the Model Builder, a notebook, or by asking the
assistant.

**Where it applies.** Design data with provenance for engineering analysis; the baseline against which the physical
models are judged.

**How to extend it.** Add a material's data records and generate its report; the model then serves it with no code
change.

**Maturity.** Exact by construction: every number is the report's, and nothing is given outside a report's stated
range.

---

## Transport

Particles and heat arriving at a material's surface.

### Plasma heat flux

*In the code: `z_pinch_heat_flux_model`.*

**What it does today.** Computes the heat pulse that a Z-pinch fusion discharge puts on its electrode, from the
circuit through breakdown and compression to the heat flux at the surface, with an estimate of erosion for the
chosen electrode material. Two devices are reproduced from the author's paper (peak flux 2.3 GW/m² against the
published 2.4 for one of them).

**Where it applies.** Thermal loading and erosion of electrodes in sheared-flow-stabilized Z-pinch devices; it
supplies the load to the cathode model.

**How to extend it.** Device and circuit parameters are workbook rows; the electrode material is chosen from a list
to which materials can be added.

**Maturity.** Verified against its source and reconciled with the paper (50 of 57 printed results met). Not yet
validated against a measured heat flux or erosion.

### Ion collisions in solids

*In the code: `binary_collision_cascades`.*

**What it does today.** Follows energetic ions into a surface by Monte Carlo: how deep they stop, the damage they
create, how many are reflected, and how many surface atoms they sputter, for layered targets and compounds. It
agrees with the open reference code RustBCA on about 700 cases (helium at 10 keV on tungsten: range 41.4 nm against
41.3). It runs in parallel with identical results, and a companion solver covers fast protons in water.

**Where it applies.** Plasma-facing materials, ion implantation, ion-beam damage experiments, and proton-beam ranges.

**How to extend it.** Add an element as data records, define compounds and layers, and describe the ion source by
energy and angle.

**Maturity.** Validated against a reference code. Electronic stopping is not calibrated, and helium sputtering is 1.5
to 2 times the experimental fit.
