# Publications

## How to cite AIMMS

From CITATION.cff:

| Field | Value |
|---|---|
| title | AIMMS: AI-assisted Material Models |
| type | software |
| author | Nasr M. Ghoniem, Digital Materials Solutions, Inc. (DMS) |
| version | 0.4.1 |
| date released | 2026-10-22 |
| repository | https://github.com/Ghoniem/AIMMS |
| license | https://github.com/Ghoniem/AIMMS/blob/main/LICENSE |
| reference | ENNDS 4.0.0 (https://github.com/Ghoniem/ENNDS), whose engine and materials applications AIMMS inherits at tag `aimms-freeze` |

As a sentence:

> N. M. Ghoniem, *AIMMS: AI-assisted Material Models*, version 0.4.0 (2026), https://github.com/Ghoniem/AIMMS.

```bibtex
@software{Ghoniem2026AIMMS,
  author  = {Ghoniem, N. M.},
  title   = {{AIMMS}: {AI}-assisted Material Models},
  version = {0.4.0},
  year    = {2026},
  url     = {https://github.com/Ghoniem/AIMMS}
}
```

The license makes the citation a condition of every permission: "publications and reports that use the Software
must cite it as given in CITATION.cff". See [License and permission](License-and-Permission.md). `CITATION.cff` records
no DOI.

## The architecture and the plans

| Document | Location |
|---|---|
| *AIMMS Development Plan*, the specification of AIMMS: layout, port map, phases, interfaces, progress record; kept in step with the code | `docs/AIMMS_Architecture/AIMMS_Development_Plan.tex` and `.pdf` |
| *AIMMS Model Builder Plan* (MB-1 to MB-5) | `docs/development_plans/model_builder/AIMMS_Model_Builder_Plan.tex` and `.pdf` |
| the grain-growth and recrystallization plan (Parts I and II) | `docs/development_plans/grain_growth_and_recrystallization/` |
| N. M. Ghoniem, *Evolutionary Neural Network Dynamics of States (ENNDS): Strategy, Architecture, and Integration* (2026), the engine's specification, inherited from ENNDS | `docs/ENNDS_Architecture/GSD_Strategy_Architecture_and_Integration.pdf` (copied from ENNDS 10.14.4 on 2026-11-09, pull request #215) |
| the AIMMS-DD architecture (written in ENNDS as the ENNDS-DD architecture) | `docs/development_plans/dislocation dynamics/Architecture/ENNDS_DD_Architecture.pdf` |

## Papers and reports

`docs/Papers/` holds one folder per model or engine topic, with the manuscript as LaTeX, PDF and BibTeX, its figures
and, where the paper has one, `make_figures.py` and `results.json`. The folders inherited from ENNDS keep their ENNDS
names (`docs/Papers/README.md` maps each to its AIMMS class).

| Model or topic | Paper or report | Folder in `docs/Papers/` |
|---|---|---|
| the engine | *Evolutionary Neural Network Dynamics of States: A Field-Neutral State-Transition Architecture for Scientific Simulation*, the framework paper | `graph_state_dynamics_paper/` |
| the engine | *Stochastic Dynamics on Graph State Networks: a Jump-Process Formulation Built from Declared Transitions* | `stochastic_dynamics/` |
| [EUROFER 97 cluster dynamics](EUROFER-97-Cluster-Dynamics.md) | *A Graph-Based Cluster Dynamics Framework for Irradiated Materials*, with its supplementary material (`generalized_CD`); J. Nucl. Mater., submitted 2026 | `eurofer97_cluster_dynamics/` |
| [Zirconium spatial cluster dynamics](Zirconium-Spatial-Cluster-Dynamics.md) (the model retired in 1.0.56; superseded by [Spatial cluster dynamics of zircaloy](Zircaloy-Spatial-Cluster-Dynamics.md)) | the self-consistent SRCD manuscripts (`SC_manuscript`, `self_consistent_SRCD`), reports and presentations, copied from DisloCluster `735c552` | `spatial_cluster_dynamics/` |
| [Dislocation-density viscoplasticity](Dislocation-Density-Viscoplasticity.md) | *Dislocation-Density Creep and Cyclic Viscoplasticity of EUROFER 97 as a Graph State Network* | `dislocation_density_viscoplasticity/` |
| [Crystal plasticity](Crystal-Plasticity.md) | *Polycrystal Elasto-Viscoplastic Crystal Plasticity as a Graph State Network* | `polycrystal_elastoviscoplastic_crystal_plasticity/` |
| [Dislocation dynamics](Dislocation-Dynamics.md) | the discrete-DD paper and its validation reports (anisotropic DD, the compiled solver and junctions, dipole bypass, convergence and end points, ...) | `crystal_plasticity_dislocation_dynamics/` |
| [Crack networks](Crack-Networks.md) | brittle-solid crack networks by the variational crack element method | `brittle_solid_crack_network_variational/` |
| [Woven composite damage network](Woven-Composite-Damage-Network.md) | *A Graph-Network Model of Damage and Heat Conduction in Woven Carbon-Carbon Composites* | `woven_carbon_composite_damage_network/` |
| [Z-pinch heat flux model](Z-Pinch-Heat-Flux-Model.md) | Z-pinch heat flux and cathode loading | `z_pinch_heat_flux_model/` |
| [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md), vertex dynamics (new in AIMMS) | `grain_boundary_benchmarks.pdf` (stage 0), `two_dimensional_vertex_dynamics.pdf` (stage 1, 0.2.2 and 0.2.3), `anisotropy_junction_mobility_and_pinning.pdf` (stage 2, 0.3.2) | `polycrystal_boundary_network_vertex_dynamics/` |
| [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md), stochastic lattice (new in AIMMS) | `stochastic_lattice_grain_growth.pdf` (stage 3, 0.3.2) | `polycrystal_stochastic_lattice_dynamics/` |
| [Model builder](Model-Builder.md), [AI interface](AI-Interface.md) (new in AIMMS) | *The AIMMS Model Builder: Design and Implementation*: model documents and their identities, the `physics.yaml` contracts, the pipeline, studies, couplings, jobs, results, the model server, the GUI drawn screen by screen, the AI interface on its operations (MB-1 to MB-4b, phase 6) | `model_builder/` |

The [Fusion materials database](Fusion-Materials-Database.md) writes PDF reports of its fits (0.2.6) into the user's
projects folder; they are not tracked.

## References the models rest on

| Reference | Used for |
|---|---|
| N. M. Ghoniem, *A Generalized Graph-Based Cluster Dynamics Framework for Irradiated Materials*, J. Nucl. Mater. (submitted, 2026) | the radiation-damage method |
| M. von Smoluchowski, *Z. Phys. Chem.* **92U** (1918) 129-168, [doi:10.1515/zpch-1918-9209](https://doi.org/10.1515/zpch-1918-9209) | the coagulation benchmark |
| Ghoniem, Matthews and Amodeo, Res Mechanica 29 (1990) 197-219 | the creep model of the material-point dislocation-density model |
| Heronimus, Castillo Castañaza and Fisher, *Surf. Coat. Technol.* 521, 133100 (2026) | calibration of the woven composite (its Table 3) |
| Barton et al., *ECMech*, LLNL (2018) | the crystal-plasticity kernels |
| Po et al., JOM 66 (2014) 2108 (MoDELib) | the reference of discrete DD, used with G. Po's permission |
| McElfresh and Marian, Acta Materialia 245 (2023) 118631 | the cold-worked iron case of grain-growth stage 5 and the tungsten model |
| Ghoniem, J. Mater. Sci.: Mater. Theory 10 (2026) 6 and 9 | the variational crack element method |

The literature collection's papers (142 PDFs, about 360 MB) are not copied into AIMMS: they stay in the ENNDS repository
at `aimms-freeze`, under `docs/Literature/<application>/`. Since 2026-11-09 (pull request #215) everything else of those
folders is in AIMMS under `docs/Literature/<application>/`: each folder's README (the citation of every file and what the
application takes from it), its `.bib` files and its notes (the Smoluchowski translation and its verified equations,
`Zr_CD_main.tex`, `rico.txt`); `.gitignore` keeps any PDF copied beside them out of git (`docs/Literature/README.md`).
The Cyclic-Plasticity repository, from which the dislocation-density material point was migrated, is kept as history in
`docs/archive/cyclic_plasticity/` (pull request #217: its source at `v1.2.1`, documents and notebooks; not built, not
tested). The validation reports cite the sources of their expected values; see
[Benchmarks and exact solutions](Benchmarks-and-Exact-Solutions.md).

## The three levels of publication

Inherited from the ENNDS specification: "Publications form three levels, which also tells a reader which paper to
cite for what: a *framework* paper on ENNDS itself, a *field-method* paper for each field vocabulary, and one
*application* paper per application." In AIMMS the levels are the engine, the class method, and one paper per
model.

| Level | Example |
|---|---|
| framework (engine) | the framework paper above |
| class method | graph-based cluster dynamics for irradiated materials |
| model | one per model |

The repository has one `CITATION.cff`, at its root.
