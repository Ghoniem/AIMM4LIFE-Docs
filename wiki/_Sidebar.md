**AIMM4LIFE** (AI-assisted Material Models for product LIFE prediction)

- [Home](Home.md)

<details><summary><b>Animations</b></summary>

- [All animations](Animations.md)
- Grain growth
  - [Normal, 2D](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/grain_growth_2d_normal.mp4)
  - [Abnormal, 2D](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/grain_growth_2d_abnormal.mp4)
  - [Vertex reference, 2D](../media/visualization/animations/networks/polycrystal_boundary_network_vertex_dynamics/grain_growth_2d_vertex_reference.mp4)
  - [Grain growth, 3D cutaway](../media/visualization/animations/continua/polycrystal_stochastic_lattice_dynamics/grain_growth_3d_cutaway.mp4)
  - [Recrystallization, 3D cutaway](../media/visualization/animations/continua/polycrystal_stochastic_lattice_dynamics/recrystallization_3d_cutaway.mp4)
- Aggregate materials
  - [Pebble-bed compaction](../media/visualization/animations/networks/packed_particle_network/pebble_bed_compaction.mp4)
- Dislocation dynamics
  - [Tungsten pillar, 900 K](../media/visualization/animations/microstructure/discrete_DD/pillar_compression_tungsten.mp4)
  - [Copper pillar](../media/visualization/animations/microstructure/discrete_DD/pillar_compression_copper.mp4)
  - [Copper forest, periodic cell](../media/visualization/animations/microstructure/discrete_DD/periodic_cube_dislocation_network_copper.mp4)
  - [Zirconium pillar](../media/visualization/animations/microstructure/discrete_DD/pillar_compression_zirconium.mp4)
  - [Zirconium cell, hexagonal](../media/visualization/animations/microstructure/discrete_DD/periodic_cube_dislocation_network_zirconium.mp4)
  - [Forest hardening, tubes](../media/visualization/animations/microstructure/discrete_DD/forest_hardening_copper_microstructure_tubes.mp4)
  - [Frank-Read, absorbing boundary](../media/visualization/animations/microstructure/discrete_DD/frank_read_source_copper_absorbing.mp4)
- Printed lattices
  - [Kelvin lattice, tension](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_lattice_tension.mp4)
  - [Kelvin lattice, compression](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_lattice_3x3x3_compression.mp4)
  - [Kelvin crush, no contact](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_crush_no_contact.mp4)
  - [Kelvin crush, with contact](../media/visualization/animations/networks/printed_lattice_ligament_network/kelvin_crush_with_contact.mp4)
- Woven composites
  - [Plain weave, 0/90 layup](../media/visualization/animations/networks/woven_carbon_composite_damage_network/woven_coupon_plain_0_90_tension.mp4)
  - [Layer-to-layer interlock, conduction](../media/visualization/animations/networks/woven_carbon_composite_damage_network/woven_layer_to_layer_interlock_conduction.mp4)

</details>

<details open><summary><b>Start here</b></summary>

- [Installation](Installation.md)
- [Quick start](Quick-Start.md)
- [Running a simulation](Running-a-Simulation.md)
- [Frequently asked questions](Frequently-Asked-Questions.md)

</details>

<details><summary><b>Architecture</b></summary>

- [Architecture](Architecture.md)
- [AIMMS layers](AIMMS-Layers.md)
- [AIMMS 2](AIMMS-2.md)
- [Observation and provenance](Observation-and-Provenance.md)
- [Third-party libraries](Third-Party-Libraries.md)

</details>

<details><summary><b>Engine (state-transition framework)</b></summary>

- [The state-transition network](The-State-Transition-Network.md)
- [Declaring a network](Declaring-a-Network.md)
- [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md)
- [Auxiliary variables](Auxiliary-Variables.md)
- [Mean-field formulation](Mean-Field-Formulation.md)
- [Stochastic formulation](Stochastic-Formulation.md)
- [Hybrid execution](Hybrid-Execution.md)
- [Discrete-time formulation](Discrete-Time-Formulation.md)
- [Spatial formulation](Spatial-Formulation.md)

</details>

<details><summary><b>Theory</b></summary>

- General: the engine
  - [Continuum–network duality](Continuum‐Graph-Network-Duality.md)
  - [Conservation laws](Conservation-Laws.md)
  - [From the master equation to the mean field](From-the-Master-Equation-to-the-Mean-Field.md)
  - [Rate laws](Rate-Laws.md)
  - [Reaction–diffusion theory](Reaction-Diffusion-Theory.md)
  - [Discrete-time maps](Discrete-Time-Maps.md)
  - [Size-space reduction](Size-Space-Reduction.md)
- Radiation damage
  - [Spatially resolved cluster dynamics of zircaloy](Theory-Zircaloy-Spatial-Cluster-Dynamics.md)
  - [EUROFER 97 cluster dynamics](Theory-EUROFER-97-Cluster-Dynamics.md)
  - [Zirconium cluster dynamics](Theory-Zirconium-Cluster-Dynamics.md)
  - [Zirconium spatial cluster dynamics](Theory-Zirconium-Spatial-Cluster-Dynamics.md)
- [Dislocation dynamics (AIMMS-DD)](Theory-Dislocation-Dynamics.md)
- Polycrystal plasticity
  - [Dislocation-density viscoplasticity](Theory-Dislocation-Density-Viscoplasticity.md)
  - [Crystal plasticity](Theory-Crystal-Plasticity.md)
- Polycrystal grain dynamics
  - [Boundary-network vertex dynamics](Theory-Boundary-Network-Vertex-Dynamics.md)
  - [Phase-field grain dynamics](Theory-Phase-Field-Grain-Dynamics.md)
  - [Stochastic lattice grain dynamics](Theory-Stochastic-Lattice-Grain-Dynamics.md)
  - [Recrystallization kinetics network](Theory-Recrystallization-Kinetics-Network.md)
  - [Tungsten recrystallization](Theory-Tungsten-Recrystallization.md)
- [Phase equilibria, solidification and zinc alloys](Theory-Phase-Equilibria-and-Solidification.md)
- [Corrosion and oxide growth](Theory-Corrosion-and-Oxide-Growth.md)
- [First-wall creep-fatigue](First-Wall-Creep-Fatigue.md#the-material-point-with-damage-stage-f1)
- [Scaffold fiber mechanics and corrosion](Zinc-Stent.md)
- [Fusion cathode heat transfer and structural coupling](Cathode-Model.md)
- [Fracture: crack networks](Theory-Crack-Networks.md)
- [Porous materials: grain-edge foams](Theory-Grain-Edge-Foams.md)
- [Printed materials: printed lattices](Theory-Printed-Lattices.md)
- [Aggregate materials: packed particles](Theory-Packed-Particle-Networks.md)
- [Woven textiles](Theory-Woven-Composite-Damage-Network.md)
- Plasma–material interaction
  - [Z-pinch heat flux model](Theory-Z-Pinch-Heat-Flux-Model.md)
  - [Binary-collision cascades](Theory-Binary-Collision-Cascades.md)

</details>

<details><summary><b>Solvers and numerical methods</b></summary>

- [Solvers](Solvers.md)
- [Stiff integration](Stiff-Integration.md)
- [Jacobians](Jacobians.md)
- [Stochastic simulation](Stochastic-Simulation.md)
- [Finite elements](Finite-Elements.md)
- [Boundary elements](Boundary-Elements.md)
- [Nonlinear and linear solvers](Nonlinear-and-Linear-Solvers.md)
- [Operator splitting](Operator-Splitting.md)
- [Event-driven march](Event-Driven-March.md)
- [Constitutive integration](Constitutive-Integration.md)
- [Compiled kernels](Compiled-Kernels.md)

</details>

<details><summary><b>Geometry</b></summary>

- [Geometry](Geometry.md)
  - [Solid modeling](Geometry-Solid-Modeling.md)
  - [Appearances](Geometry-Appearances.md)
  - [Fields](Geometry-Fields.md)
  - [Generators](Geometry-Generators.md)
    - [Foam](Geometry-Foam-Generator.md)
    - [Lattice](Geometry-Lattice-Generator.md)
    - [Packing](Geometry-Packing-Generator.md)
    - [Textile](Geometry-Textile-Generator.md)
  - [Input and output](Geometry-IO.md)
  - [Library](Geometry-Library.md)
  - [Mesh](Geometry-Mesh.md)
    - [Generation](Geometry-Mesh-Generation.md)
    - [Library](Geometry-Mesh-Library.md)
  - [Representations](Geometry-Representations.md)

</details>

<details><summary><b>Material models</b></summary>

- [All material models](Material-Models.md)
- [Radiation damage](Radiation-Damage.md)
  - [EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md)
  - [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md)
  - [Zirconium spatial cluster dynamics](Zirconium-Spatial-Cluster-Dynamics.md)
- [Dislocation dynamics (AIMMS-DD)](Dislocation-Dynamics.md)
  - [Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md)
  - [Pillars and zirconium studies](Dislocation-Dynamics-Pillars-and-Zirconium.md)
  - [On GPUs](Dislocation-Dynamics-on-GPUs.md)
  - [Domain decomposition](Dislocation-Dynamics-Domain-Decomposition.md)
- [Mechanical properties](Mechanical-Properties.md)
  - [Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md)
  - [Crystal plasticity](Crystal-Plasticity.md)
- [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md)
- [Fracture: crack networks](Crack-Networks.md)
- [Porous materials: foams](Porous-Materials.md)
- [Printed materials: printed lattices](Printed-Lattices.md)
- [Phase equilibria](Phase-Equilibria.md)
- [Zinc stents](Zinc-Stent.md)
- [Aggregate materials: packed particles](Aggregate-Materials.md)
- [Woven textiles](Woven-Composite-Damage-Network.md)
- [Plasma–material interaction](Plasma-Material-Interaction.md)
  - [Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md)
  - [Cathode model](Cathode-Model.md)
  - [Binary-collision cascades](Plasma-Material-Interaction.md#ion-material-collisions-0427-stage-b0)
- [Fusion structures](Fusion-Structures.md)
  - [Fusion blanket](Fusion-Blanket.md)
  - [First wall creep-fatigue](First-Wall-Creep-Fatigue.md)
- [Corrosion](Corrosion.md)
- [Aerospace structures](Aerospace-Structures.md)
  - [Hypersonic leading edge](Hypersonic-Leading-Edge.md)
- [Fusion materials database](Fusion-Materials-Database.md)

</details>

<details><summary><b>Case Studies</b></summary>

- [All papers and reports](Case-Studies.md)
- Graph state dynamics: the engine
- Stochastic dynamics
- A graph-based cluster dynamics framework for irradiated materials
- Spatially resolved cluster dynamics of zirconium
  <details><summary>6 more</summary>

  - Self consistent SRCD
  - GW Phase4 D1M1 Presentation
  - GW Phase4 D1M2 Presentation
  - Parallel optimization
  - D1M1 main GP
  - GW Phase4 D1M1 NG
  </details>

- Crystal plasticity and dislocation dynamics (AIMMS-DD)
  <details><summary>34 more</summary>

  - Anisotropic dislocation dynamics
  - Basic plan completion
  - Compiled solver and junctions
  - Dipole bypass
  - Dipole convergence
  - Dipole endpoint diagnosis
  - ENNDS DD features and provenance
  - ENNDS dislocation dynamics
  - Eshelby inclusions and defect clusters
  - F8 acceptance record
  - Force distance cutoff comparison
  - Half space image superposition
  - Junction multinode validation
  - Junction plan completion
  - Junction strength
  - Kokkos execution space
  - Kokkos march operations
  - Kokkos spectral far field
  - Micropillar image stress
  - Multinode splitting C++
  - Multipole and pillar loading completion
  - Multipole boundary elements
  - Multipole far field
  - Multipole refinements
  - OpenMP 10,000 thread comparison
  - Pillar boundary loading
  - Python solver retirement
  - Repeated source progress
  - Step size study
  - Strain rate matching
  - Surface nucleation avalanches
  - Zirconium cells and pillars
  - Zirconium CRSS against temperature
  - Zirconium screw cell flow stress
  </details>

- Dislocation-density viscoplasticity of EUROFER 97
- Polycrystal elastoviscoplastic crystal plasticity
- Grain growth and recrystallization
- Boundary-network vertex dynamics
  <details><summary>2 more</summary>

  - Anisotropy junction mobility and pinning
  - Grain boundary benchmarks
  </details>

- Stochastic lattice grain growth
- Crack networks in brittle solids
- Printed lattices: the ligament network
- Woven carbon composites: the damage network
  <details><summary>1 more</summary>

  - Woven network report
  </details>

- Z-pinch heat flux model
- The coupled microstructure chain
- The obstacle strength of irradiation loops
- External interfaces
- Release 0.5.0
- The model builder

</details>

<details><summary><b>Interfaces and the model builder</b></summary>

- [Internal interfaces](Internal-Interfaces.md)
- [External interfaces](External-Interfaces.md)
- [Model builder](Model-Builder.md)
- [Model optimizer](Model-Optimizer.md)
- [AI interface](AI-Interface.md)
</details>

<details><summary><b>Validation</b></summary>

- [Validation and reports](Validation-and-Reports.md)
- [Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md)
- [Results summary](Results-Summary.md)

</details>

<details><summary><b>Developing</b></summary>

- [Adding a material model](Adding-a-Material-Model.md)
- [Migrating an existing code](Migrating-an-Existing-Code.md)
- [Writing a compiled kernel](Writing-a-Compiled-Kernel.md)

</details>

<details><summary><b>Roadmap and reference</b></summary>

- Code statistics (lines and languages, updated at each publication)
- [Glossary](Glossary.md)
- [Publications](Publications.md)
- [License and permission](License-and-Permission.md)

</details>

<details><summary><b>Versions</b></summary>

</details>
