# Radiation damage

`material_models/radiation_damage/`

The class of defect clusters in irradiated metals: self-interstitial clusters and loops, vacancy clusters and
cavities, and helium. It was the first field of ENNDS. Its models came from RadCluster and DisloCluster through ENNDS
(tag `aimms-freeze`, commit `eaae7e1e`) in AIMMS 0.2.0; RadCluster and DisloCluster stay frozen as the record of the
papers that cite them.

## States and transitions

A state is a defect cluster, identified by four labels $(\chi, n, p, c)$: polarity (vacancy or self-interstitial),
size, population and composition.

| Engine kind | Radiation damage |
|---|---|
| state | defect cluster: polarity, size, population, composition |
| inflow | displacement cascade, transmutation |
| conversion | thermal emission, loop-character change |
| interaction | monomer absorption, recombination, coalescence |
| outflow | loss at dislocations and grain boundaries |

The vocabulary is the Reaction Admissibility Graph (RAG). It has eleven reaction classes, each a specialization of one
engine kind:

| Engine kind | Reaction class | Elementary action |
|---|---|---|
| inflow | source | cascade or transmutation injection |
| conversion | dissociation | thermal monomer emission, $n \to n-1$ |
| conversion | inter-population | $p \to p'$ at fixed size and composition |
| interaction | growth | same-polarity monomer absorption, $n \to n+1$ |
| interaction | shrinkage | opposite-polarity monomer impingement, $n \to n-1$ |
| interaction | recombination | cross-polarity monomer annihilation |
| interaction | annihilation | cross-polarity cluster–cluster reaction |
| interaction | coalescence | same-polarity cluster–cluster growth |
| interaction or conversion | solute trapping | $`c \to c \pm e_s`$: trapping is binary, detrapping is unary |
| conversion | Frenkel-pair emission | an interstitial cluster emits a vacancy, $n \to n+1$ (1.0.31) |
| outflow | sink | absorption at a fixed sink |

Signed defect content, $q = \chi n$, is declared as a conservation law. Every class that acts inside the host
conserves it, so the engine checks each translated reaction when it is declared. See
[Declaring a network](Declaring-a-Network.md) and [Rate kernels and rate laws](Rate-Kernels-and-Rate-Laws.md).

## The vocabulary tier

`material_models/classes/radiation_damage/vocabulary/`: the eight files of ENNDS `application_fields/radiation_damage/vocabulary`,
moved unchanged in 0.2.0 (RadCluster `cf62e56`, `py_utils/core`, before that).

| Module | Contents |
|---|---|
| `defect_cluster.py` | `Polarity`, `Population`, and the cluster identifier $(\chi, n, p, c)$ |
| `reaction_classes.py` | the eleven reaction classes (`EdgeClass`) and the stoichiometric contract of each (`EdgeClassSpec`) |
| `reaction_admissibility_graph.py` | `ReactionAdmissibilityGraph` and `Edge`: the container that a material declares its populations, edges and kernels into |
| `transition_families.py` | `declare_graph_state_network`: every RAG edge declared as engine transition families, so the engine assembles $d\mathbf{c}/dt = \mathbf{S}\mathbf{J}$. It replaces RadCluster's graph walker |
| `helium_loading_reduction.py` | `HeReductionMode`: the helium-loading reduction modes |
| `state_layout.py` | RadCluster's state layout (`Block`, `StateLayout`), kept for the material declarations that use it |
| `reaction_graph_export.py` | graph diagnostics: `to_networkx`, `structural_report`, `write_graphml`, `vertex` |

How `transition_families.py` reproduces the walker:

- **Concentrations clamped at zero.** The rate law is non-negative mass action, $\varphi = \prod \max(c, 0)$.
- **Reflection at the top of a size axis.** A reaction whose product is larger than the axis is not admissible, and
  the engine excludes it when the network is built.
- **Monomer pools.** Growth consumes a same-polarity monomer; shrinkage and recombination consume an
  opposite-polarity monomer; dissociation emits a same-polarity monomer.
- **Self-coalescence.** Each unordered pair $`i \lt  j`$ carries $`(K_{ij} + K_{ji})/2`$; $i = j$ carries $`K_{ii}/2`$ and
  consumes two reactants.
- **Annihilation.** $(\chi, n) + (-\chi, n')$ leaves a survivor of size $|n - n'|$ on the larger side, or nothing if
  the sizes are equal.
- **Solute trapping.** These edges need a composition axis. A graph without one does not materialize them; they are
  listed in the network's metadata as `untranslated_edges` and contribute nothing.

The bin-moment mathematics that RadCluster kept beside its graph is field-neutral, so it is in the engine
(`aimms/engine/formulation/state_reduction/`); see [Size-space reduction](Size-Space-Reduction.md).

## Models

Two model folders with material instances, and the zircaloy model on its own:

| Model | Instance | System | Method | Page |
|---|---|---|---|---|
| `mean_field_cluster_dynamics` | `eurofer97/` | EUROFER 97 under fission or fusion irradiation | MF–DET, discrete sizes and bin moments | [EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md) |
| `mean_field_cluster_dynamics` | `zirconium/` | the uniform zirconium loop model (40 equations), the immobile operator of the retired spatial march | MF–DET | [Zirconium spatial cluster dynamics](Zirconium-Spatial-Cluster-Dynamics.md) (no notebook of its own) |
| `spatially_resolved_cluster_dynamics` | (none) | effective zirconium under irradiation: a uniform surrogate and a march on a tetrahedral mesh of a crystal | MF–DET surrogate, SP–DET operator-split march | [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md) |

The ENNDS application `zirconium_spatial_cluster_dynamics` was split by its import graph: the uniform model, the
immobile operator, the workbook, the byte-exact material file and the one CMake project of the compiled solver went
to `mean_field_cluster_dynamics/zirconium/`; the march, post-processing, studies and simulations to
`spatially_resolved_cluster_dynamics/zirconium/`, which imported the mean-field model through `depends_on` in its
`model_card.yaml`. That spatial model was retired in 1.0.56 (author decision, 2026-11-09) and superseded by
`spatially_resolved_cluster_dynamics/`, built fresh from the manuscript and importing nothing of the zirconium models. Its
code and records stay at the git tag `archive/spatially-resolved-cluster-dynamics`; five of its modules moved unchanged to the
mean-field zirconium model (`model/run_configuration.py`, `model/integration_options.py`, `model/boundary_stress.py`,
`model/field_export.py`, `studies/immobile_operator_baseline.py`), whose DisloCluster-migration test uses them. The
models of the class do not import one another. Each model level has a `ports.yaml` that lists its instances.

## Ports and couplings

The EUROFER 97 model publishes the typed port `loop_distribution` (payload `size_distribution/1`): loop and cavity
number densities binned in diameter, the same content as `results/microstructure_exchange.json`. The adapter
`interfaces/internal/adapters/size_distribution_to_discrete_loops` turns it into prismatic loops for the
`initial_loops` port of [discrete DD](Dislocation-Dynamics.md). The zircaloy model publishes `loop_distribution`
(`size_distribution/1`) and `nodal_state` (`zircaloy_state/1`, the march's nodal state, also its checkpoint). The
mean-field zirconium model declares its inputs and outputs by name and file only. See [Internal interfaces](Internal-Interfaces.md).

## Tests

| Model | Tests and locked references |
|---|---|
| EUROFER 97 | `validation/tests/microstructure/mean_field_cluster_dynamics/eurofer97/` |
| zirconium, mean field | `validation/tests/microstructure/mean_field_cluster_dynamics/zirconium/` |
| zircaloy | `validation/tests/microstructure/spatially_resolved_cluster_dynamics/` (with the retired zirconium spatial model's two locked 200 nm records, `reference/inherited_spatial_march_cube_200nm.json` and `inherited_dislocluster_march_cube_200nm.json`, copied unchanged in 1.0.56) |

## Open and planned

- **EUROFER 97.** The trap-mutation and radiation re-solution edges (P7, P8) are declared in the graph, but the C++
  kernel does not evaluate them, and P8 is not translated to the engine. Phase 6: the validity range in
  `model_card.yaml`.
- **Zirconium, mean field.** The 40-equation C++ core of the uniform model is not yet declared to the engine as a
  network. Its CVODES driver is not yet split onto the solver ABI (CHANGELOG 0.3.0).
- **Zircaloy.** Production (step 9) and modes B2 and B3 (step 10) of its plan. Step 9 also ports what it needs of the
  retired zirconium spatial model's post-processing (animations, microscopy slices, denuded zones, grain-boundary
  profiles, size spectra, hardening, the MoDELib exchange, run reports) from the tag.
- **Plasma coupling.** The plan names sub-surface defect source terms from the plasma–material interaction models as
  an input of this class (phase 7; see [Plasma–material interaction](Plasma-Material-Interaction.md)).
- **Candidate studies** named by the ENNDS specification (`docs/ENNDS Architecture/GSD_Strategy_Architecture_and_Integration.tex`)
  and not built here: EUROFER 97 loop-network loss, segregation and precipitation; irradiation hardening of zirconium.

## Read more

- `material_models/classes/radiation_damage/vocabulary/README.md`
- `mean_field_cluster_dynamics/README.md`,
  `spatially_resolved_cluster_dynamics/README.md`
- N. M. Ghoniem, *Graph-based cluster dynamics for irradiated materials*, J. Nucl. Mater. (submitted, 2026);
  `docs/Papers/eurofer97_cluster_dynamics/generalized_CD.pdf`
- The zirconium reports and manuscripts: `docs/Papers/spatial_cluster_dynamics/`
