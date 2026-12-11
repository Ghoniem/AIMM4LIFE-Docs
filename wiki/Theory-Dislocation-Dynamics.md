# Discrete dislocation dynamics: theory

The model follows dislocation lines in face-centered cubic, body-centered cubic and hexagonal close-packed crystals: lines are stored as a directed graph of nodes and straight segments, each carrying a Burgers vector $\mathbf b$ and a slip-plane normal $\mathbf n$. The optional vacancy-climb model adds nonconservative motion. The nodes glide under the Peach–Koehler force through a mobility law, and the topology changes by events (remeshing, junctions, annihilation, cross slip, nucleation, exit through free surfaces). The model's page is [Dislocation dynamics](Dislocation-Dynamics.md); the code is `material_models/microstructure/discrete_DD/` (AIMMS-DD, ported from ENNDS application B). This page follows the technical report `docs/Papers/crystal_plasticity_dislocation_dynamics/crystal_plasticity_dislocation_dynamics.tex`, the model's `APPLICATION.md`, `physics.yaml`, `model_card.yaml` and the topic reports in the same paper folder.

## Vacancy-mediated climb of dislocation lines

The DC1 mobility law adds an opt-in climb displacement to the glide calculation. A prescribed vacancy supersaturation supplies the osmotic driving force. The model offers linear and diffusion-limited kinetics, prescribed or saturated jog density, and a fixed or density-dependent outer cutoff. A per-step vacancy ledger relates the nonconservative displacement of the line to vacancy exchange. The edge-character floor regularizes nearly screw segments; it is an assumption of the segment law.

The zero-climb-mobility limit reproduces the inherited glide calculation bit for bit. The reference is the Python specification in `model/mobility_laws/vacancy_climb.py`. Rank-two vertex climb requires explicit selection. DC1 supports the host path; device execution with climb was deferred. PR #381, PR #384

## State and variables

| Object | In the graph | Stored as |
|---|---|---|
| node (vertex) | position $`\mathbf x_v`$ and a kind: discretization, physical, pinned, boundary; in a cylinder also `surface` and `virtual` | coordinates in units of $b$ |
| segment (directed edge) | chord from tail to head, with a glide-plane normal in Miller indices | the incidence matrix $D$ |
| loop (circuit) | a cycle with an integer Burgers vector in units of $`a_{\rm lat}/2`$ | the edge–cycle matrix $L$ and the rows of $\boldsymbol\beta$ |

A segment's Burgers vector is not stored. It is the sum of the Burgers vectors of the circuits that traverse it. With $`N_v`$ vertices, $`N_e`$ directed edges and $`N_c`$ circuits, the incidence matrix $D$ ($`N_v\times N_e`$) has $`D_{ve}=-1`$ if $v$ is the tail of $e$, $+1$ if it is the head, and $0$ otherwise. The edge–cycle matrix $L$ ($`N_e\times N_c`$) has $`L_{e\alpha}=\pm1`$ when circuit $\alpha$ uses edge $e$ along or against its arrow, and $0$ otherwise. The Cartesian edge Burgers vectors are

```math
\mathsf B=\frac{a_{\rm lat}}{2}\,L\,\boldsymbol\beta ,\qquad D\,\mathsf B=\frac{a_{\rm lat}}{2}\,(DL)\,\boldsymbol\beta ,
```

with $\boldsymbol\beta$ the $`N_c\times3`$ array of integer circuit vectors and $`a_{\rm lat}`$ the lattice constant.

Further state carried by a run: the glide-swept slip accumulator $G$ (`plastic_distortion`), the rewrite transfer (`topology_distortion`), the applied stress (under load control), and, when `energy_evaluation="total_energy"`, the elastic energy and the accumulated drag work.

**Units.** The march runs in reduced units: lengths in $b=|\mathbf b|$, stresses in the shear modulus $\mu$, drag in the linear drag coefficient $`B_d`$, time in $`B_d/\mu`$. The report's examples use $`b=\mu=B_d=1`$, Poisson's ratio $\nu=0.3$ and core width $`a_c=b`$ unless a test says otherwise. A named material (`MATERIAL.name`) sets the structure, $\nu$ and the screw-to-edge drag ratio.

## Governing equations

### Conservation of the Burgers vector

Every closed traversal has zero boundary, so $DL=0$ entry by entry, and therefore $D\mathsf B=0$: the sum of incoming minus outgoing Burgers vectors is zero at every vertex (Frank's rule). For a node with incoming arms $`\mathbf b_1,\mathbf b_2`$ and an outgoing junction arm $`\mathbf b_3`$ this reads $`\mathbf b_1+\mathbf b_2-\mathbf b_3=0`$. The identity is checked in integers after every construction and rewrite; the residual is zero, not small. An open pinned arc has a nonzero boundary at its supports; the interior check is then $PDL=0$ with $P$ the selection of free-vertex rows. The continuum form is $`\partial_j\alpha_{ij}=0`$ for Nye's line-density tensor

```math
\alpha_{ij}(\mathbf x)=\sum_\alpha b_{\alpha,i}\oint_{\Gamma_\alpha}\xi_j(s)\,\delta\bigl(\mathbf x-\mathbf X(s)\bigr)\,ds ,
```

with $\boldsymbol\xi=d\mathbf X/ds$ the unit tangent of line $`\Gamma_\alpha`$.

### Stress and force

The stress is the applied field plus the sum of the fields of the segments, each evaluated with the non-singular theory of Cai et al. (2006), which spreads the core over the width $`a_c`$. For a segment with chord $`\boldsymbol\ell=\mathbf x_1-\mathbf x_0`$, length $\ell$ and sense $\boldsymbol\xi=\boldsymbol\ell/\ell$, the Peach–Koehler force per unit length and its vertex shares are

```math
\begin{gathered}
\mathbf g(u)=\bigl[\boldsymbol\sigma(\mathbf x_0+u\boldsymbol\ell)\,\mathbf b\bigr]\times\boldsymbol\xi, \\
\mathbf f_0\mathrel{+}=\ell\int_0^1(1-u)\,\mathbf g(u)\,du, \\
\mathbf f_1\mathrel{+}=\ell\int_0^1u\,\mathbf g(u)\,du .
\end{gathered}
```

Contributions of neighboring segments add at a vertex.

### Motion

Under linear drag the default nodal approximation gives each vertex half of each adjacent segment's drag:

```math
k_v=\sum_{e\ni v}\frac{B_{d,e}\,\ell_e}{2},\qquad k_v\,\mathbf v_v=\mathbf f_v .
```

The consistent (Galerkin) option integrates linear velocity shape functions, with the segment matrix

```math
K_e=\frac{B_{d,e}\,\ell_e}{6}\begin{bmatrix}2&1\\1&2\end{bmatrix}\otimes I_3 ,\qquad (Q^\top K Q)\,\mathbf u=Q^\top\mathbf F,\quad \mathbf V=Q\,\mathbf u ,
```

where $Q$ is an orthonormal basis of the admissible directions, $\mathbf F$ the stacked nodal forces and $\mathbf V$ the stacked velocities. One independent plane normal confines a vertex to a plane, two to their intersection line, three fix it; prescribed supports stay fixed. For positive drag $\mathbf F^\top\mathbf V=\mathbf V^\top K\mathbf V\ge0$.

### Slip and plastic distortion

For a closed polygon, the oriented area vector is $`\mathbf A_\alpha=\tfrac12\sum_e L_{e\alpha}\,\mathbf x_{\rm tail(e)}\times\mathbf x_{\rm head(e)}`$, and the Burgers-weighted area content is

```math
\mathcal A(X,L)=\sum_\alpha\mathbf b_\alpha\otimes\mathbf A_\alpha=\frac12\sum_e\mathbf b_e\otimes\bigl(\mathbf x_{\rm tail(e)}\times\mathbf x_{\rm head(e)}\bigr).
```

A segment whose endpoints move by $`\mathbf d_0,\mathbf d_1`$ in a step sweeps

```math
\Delta\mathbf A_e=\frac{\mathbf d_0+\mathbf d_1}{2}\times\left(\boldsymbol\ell+\frac{\mathbf d_1-\mathbf d_0}{2}\right),\qquad G\mathrel{+}=\sum_e\mathbf b_e\otimes\Delta\mathbf A_e .
```

The volume-averaged plastic distortion increment is $\Delta\boldsymbol\beta^p=-\Delta G/\Omega$, with $\Omega$ the specimen volume; for $`\mathbf b=b\,\mathbf m`$ on a plane of normal $\mathbf n$ this is $`\Delta\gamma\,\mathbf m\otimes\mathbf n`$ with $`\Delta\gamma=-b\,\Delta S/\Omega`$ and $\Delta S$ the change of signed area. A rewrite $k$ that changes the area content without glide is recorded as $`T_k=\mathcal A_{k,+}-\mathcal A_{k,-}`$, and the slip residual

```math
r_A=\mathcal A_{\rm current}-\mathcal A_{\rm initial}-G-\sum_k T_k
```

is checked to round-off.

### Energy balance (optional)

With `energy_evaluation="total_energy"` the elastic energy $E$ is evaluated from Cai et al.'s double line integral, independently of the force assembly. With $`R_a=(|\mathbf r|^2+a_c^2)^{1/2}`$, $`H=I/R_a-\mathbf r\otimes\mathbf r/R_a^3`$ and $`\lambda=2/R_a+a_c^2/R_a^3`$ for the separation $\mathbf r$ of two line elements $d\boldsymbol\ell$, $d\boldsymbol\ell'$ with Burgers vectors $\mathbf b$, $\mathbf b'$:

```math
\begin{gathered}
d\mathcal E=-\frac{\mu}{8\pi}\lambda(\mathbf b\cdot d\boldsymbol\ell)(\mathbf b'\cdot d\boldsymbol\ell') \\
-\frac{\mu}{4\pi(1-\nu)}(\mathbf b\cdot H\mathbf b')(d\boldsymbol\ell\cdot d\boldsymbol\ell') \\
+\frac{\mu\lambda}{4\pi(1-\nu)}\Bigl[(\mathbf b\cdot\mathbf b')(d\boldsymbol\ell\cdot d\boldsymbol\ell')-\nu(\mathbf b\cdot d\boldsymbol\ell')(d\boldsymbol\ell\cdot\mathbf b')\Bigr],
\end{gathered}
```

```math
E=\frac12\sum_{e,e'}\int_e\int_{e'}d\mathcal E ,\qquad \Phi=E+\boldsymbol\sigma^{\rm app}:\mathcal A ,
```

where the ordered sum includes self pairs. The energy residual is

```math
r_E=\Phi(t)-\Phi(0)+\int_0^t\sum_v\mathbf f_v\cdot\mathbf v_v\,dt-\sum_k\bigl(\Phi_{k,+}-\Phi_{k,-}\bigr).
```

### Load control

Under strain-rate control of a periodic cell the load is $`s\,\mathbf d\otimes\mathbf d`$ along the direction $\mathbf d$, with $`ds/dt=M\,(\dot\varepsilon-\dot\varepsilon^p)`$, where $M$ is the stiffness of the control (its symbol in `test_load_control.py`), $\dot\varepsilon$ the prescribed rate and $\dot\varepsilon^p$ the glide flux over the cell volume along $\mathbf d$. Constant stress, constant stress rate and a stress-history table are the other options. In a micropillar the load can pass through a machine of finite stiffness (`LOADING.machine_stiffness_ratio`, the control of Cui, Po and Ghoniem 2017).

## Rate laws, constitutive laws and parameters

**Elasticity.** Isotropic linear elasticity by default. `MATERIAL.elasticity="anisotropic"` adds Mura's line integral with Barnett's angular integral to the isotropic field as a regularized correction; its non-singular core is a construction of the code, not a published model, and is available in open crystals only.

**Viscous drag.** $v=\tau b/B$, with $B$ blended between the edge and screw drags by the character angle. Drags are $`B=B_0+B_1T`$ in the material files.

**Kink-pair law for screws in body-centered cubic metals** (`MATERIAL.mobility="kink_pair"`; Po et al. 2016, ported from MoDELib commit e8f7238; `GlideMaterial::kink_pair_screw_speed` in `model/glide_march.h`, parameters in `model/mobility_laws/kink_pair.py`):

```math
\begin{gathered}
v_e=\frac{\tau b}{B_e}, \\
v_s=\frac{\tau b}{B(\Delta g)}\exp\!\left(-\frac{\Delta H_0\,\Delta g}{2k_BT}\right), \\
\Delta g=\max\!\Bigl(0,\;(1-\Theta^p)^q-\frac{T}{T_0}\Bigr), \\
v=v_s\cos^2\theta+v_e\sin^2\theta ,
\end{gathered}
```

with $\tau$ the glide force per unit length over $|\mathbf b|$ at the vertex, $`\Delta H_0`$ the activation enthalpy, $p,q$ the Kocks–Argon–Ashby exponents, $`T_0=T_fT_m`$ the athermal temperature, $\theta$ the character angle, and $`\Theta=|\tau+a_1\tau_1|/\bigl(a_0\tau_C\,\sigma((a_2\tau_\perp+a_3\tau_{\perp1})/(a_0\tau_C))\bigr)`$ the non-Schmid ratio ($`\tau_1`$ the shear on the conjugate $`\{110\}`$ plane, $`\tau_\perp,\tau_{\perp1}`$ the non-glide components, $`\tau_C`$ the Peierls stress, $\sigma(x)=2/(1+e^{2x})$). $B(\Delta g)$ interpolates between the kink drag $`B_kw/2h`$ ($w$ the kink width, $h$ the kink height) and the phonon drag $`B_0+B_1T`$. Options add a friction stress, a screw capture angle and a thermal rate scale (see `kink_pair.py`).

**Relativistic drag** (`MARCH.velocity_limit="relativistic"`): $`v=v_{\rm free}/\sqrt{1+v_{\rm free}^2/c_s^2}`$ with $`c_s=\sqrt{\mu/\rho}`$; the default is a hard cap.

**Junctions.** `REACTIONS.junction_criterion`: `"frank"` (default; Frank's squared-vector rule, a product forms when $`|\mathbf b_3|^2\lt |\mathbf b_1|^2+|\mathbf b_2|^2`$), `"total_energy"` (a whole-network potential decrease beyond the quadrature uncertainty), or `"line_tension"` (Frank's rule plus the line-tension condition of Dupuy and Fivel 2002 where Frank's rule is neutral). Zipping, unzipping, overlap, sessile junctions and multijunction splitting have their own options in `physics.yaml`.

**Cross slip.** `"deterministic"`: a screw chain of at least two segments within `cross_slip_angle` (2°) of $\mathbf b$ moves to the plane of largest glide force when that force exceeds `cross_slip_factor` (1.2) times the present one. `"stochastic"`: each candidate is drawn with a rate after Kubin et al. (1992), parameters without calibrated values. `"thermally_activated"`: barriers from the material file (zirconium, Li et al. 2023; tungsten, provisional).

**Surface nucleation.** Rate $`N\nu_0\exp(-G/k_BT)`$ per site and system, with $`G=U_0-|\tau|\Omega_a`$ (`"linear"`) or the barrier form of Zhu et al. (2008); Poisson draws from a seeded generator; prefactors are chosen, not measured.

**Parameter sources** (`parameters/`):

| File | Values | Source |
|---|---|---|
| `copper.json` | FCC; $b=0.2556$ nm, $\mu=48$ GPa, $\nu=0.34$; $`B_1=3.3333\times10^{-7}`$ Pa s/K (edge and screw) | MoDELib `Cu.txt` at e8f7238 |
| `iron.json` | BCC; $b=0.24799$ nm, $\mu=86$ GPa, $\nu=0.291$ | MoDELib `FeCrAl_Fe.txt` (the file marks $b$ "Check this again") |
| `tungsten.json` | BCC; $b=0.2722$ nm, $\mu=161$ GPa, $\nu=0.28$; kink-pair block | MoDELib `W.txt`; `tungsten_li2026.json` uses $\mu=101.5$ GPa of Li et al. (2026) |
| `zirconium.json` | HCP; $b=0.3233$ nm, $\mu=33$ GPa, $\nu=0.34$, $c/a=1.593$ | MoDELib `Zr.txt` |
| `zirconium_li2023.json` | prismatic and basal kink-pair laws ($`\Delta H_0=2.3`$ and $5.06$ eV, $`\tau_C=38.22`$ and $137.24$ MPa, $p=0.86$, $q=1.69$, $`T_f=0.8`$, $`T_m=2128`$ K); cross-slip barriers 0.6, 2.2 and 8.1 eV | Li, Po, Cui and Ghoniem (2023), Table A1, Table 1, Sec. 2.3 |
| `zirconium_akhtar_fit.json` | a kink-pair law refitted to Akhtar and Teghtsoonian's measurements | a fit, not a measured set |

The cubic anisotropic constants come from Hirth and Lothe (1982), Table 13-1.

## Numerical formulation

- **Solver.** The march is C++ (`model/glide_march.cpp` on `model/dislocation_network.cpp`), bound with pybind11 as the module `compiled_kernels` and built through `solvers/compiled_solver_bridge` from `model/CMakeLists.txt`. It is the model's own kernel, not a solver under `solvers/`; the boundary element solver it compiles for pillars is `solvers/deterministic/pde/boundary_elements`.
- **Force quadrature.** Composite Gauss–Legendre quadrature with subdivisions from $`\ell/a_c`$ and a cap; distance-graded (`force_near_field_factor`); the segment stress split at the foot of the perpendicular (`"split_at_foot"`, the default) to avoid cancellation, or the direct MoDELib arrangement.
- **Time integration.** Adaptive Heun:

```math
X_{n+1}=X_n+\frac{\Delta t}{2}(\mathbf V_0+\mathbf V_1),\qquad \epsilon=\frac{\Delta t}{2}\max_v\|\mathbf v_{1,v}-\mathbf v_{0,v}\| ,
```

  with acceptance by error and displacement limits (the fastest vertex moving 10 b per step by default, 6 b under the pillar standard), cut at the first swept contact (`collision_detection="swept"`). Options: a linearly implicit ROS2 step for the short range, two-group subcycling (Sills, Aghaei and Cai 2016), the population displacement step (`MARCH.f_pop`), and a two-clock march for thermally activated laws.
- **Rewrites.** After an accepted step: reactions (junction, annihilation, cross slip), remeshing (uniform or curvature-adaptive), then closure and velocities are rechecked. The thirteen rewrites of the march are declared to the engine as transitions with zero kernels (`model/network_declaration.py`).
- **Far field.** Distance cutoff with cell lists; the multipole expansion of Wang, Ghoniem and LeSar (2004) on an octree; in a periodic cell a spectral far field (Hasimoto's splitting with a Gaussian deposit on a radix-2 FFT grid, plus a near-field bracket).
- **Finite bodies.** A cylinder with virtual closure of exited segments and the image stress by boundary elements, an analytic half-space image (Mindlin) with a residual by boundary or finite elements, or the eigenstrain coupling to the engine's finite elements.
- **Parallel execution.** OpenMP or Kokkos host spaces with identical bits; device paths and domain decomposition are described in [Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md) and [Domain Decomposition](Dislocation-Dynamics-Domain-Decomposition.md).

## Verification

Tests are in `validation/tests/microstructure/discrete_DD/`, locked references in its `reference/`.

| What | Test | Reference and result |
|---|---|---|
| Straight-segment and loop fields | `test_elastic_fields.py` | Hirth and Lothe's closed forms (1e-8); equilibrium, rotation, remeshing invariance |
| Segment stress against MoDELib | `test_modelib_parity.py` | `reference/modelib_segment_stress.npz` (200 segments, 20 points, three core widths; 2e-10) |
| MoDELib force assembly and flow | `test_modelib_glide_loop.py`, `test_modelib_source.py` | `modelib_glide_loop*.npz`, `modelib_source_*.npz` and manifests |
| Peach–Koehler force, velocity $`\tau b/B_d`$ | `test_dislocation_network.py` | parallel edges to 1e-8 |
| Energy normalization and balance | `test_elastic_energy.py`, `test_stress_gradient.py`, `test_v2_energy_identity.py` | self energy, force gradients, $`r_E`$ |
| Closure and slip ledger | `test_topology_accounting.py`, `test_network_declaration.py` | $DL=0$ in integers; $`r_A`$ at round-off |
| The retired Python solver | `test_compiled_kernels.py`, `test_compiled_march.py`, `test_compiled_march_options.py`, `test_multinode_splitting_cpp.py` | `python_solver_*.npz` with `python_solver_manifest.json`; `multinode_splitting_*.npz` |
| Tracked runs replay bit for bit | `test_reference_output_replay.py` | `simulations/reference_output/` (`fr/`, `ce/`) |
| Frank–Read critical stress | `test_source_critical_stress.py` | Foreman's slope $A/(2\pi)$, $A=1$ (edge), $1/(1-\nu)$ (screw); a 5 % guard |
| Emission period, source regrowth | `test_source_emission_period.py`, `test_source_regrowth.py` | `source_emission_contact.json/.npz` |
| Periodic dipole at 45° | `test_periodic_dipole.py` | Hirth and Lothe, Sec. 5-5 |
| Junction lengths, strength | `test_junction_strength.py`, `test_junction_strength_convergence.py`, `test_line_tension_junctions.py` | converged within 5 % in rate and mesh; no second code |
| Anisotropic field | `test_anisotropic_elasticity.py` | Kelvin, Stroh, finite differences |
| Spectral and multipole far fields | `test_spectral_far_field.py`, `test_multipole_far_field.py` | direct image sum (4e-6); direct summation |
| Load control | `test_load_control.py` | Orowan's relation within 0.1 % |
| Mobility laws | `test_micropillar_surface.py`, `test_zirconium_prismatic_basal.py`, `test_population_step.py` | the kink-pair formula (3 %), Li et al. (2023) Table A1, the relativistic law |
| Cross slip | `test_cross_slip.py`, `test_cross_slip_clock.py` | screw dipole critical height $`h_c=(\sqrt8/3)\mu b/(2\pi\tau)`$ within 8 % |

Tolerances: graph arrays exact; coordinates and stresses at the tolerances stated in each test (`model_card.yaml`).

## The obstacle strength of irradiation loops

A row of prismatic loops, one per period $L$, holds a straight line until the resolved stress reaches $`\tau_c`$; the
row strength is $`\alpha_\mathrm{row}=\tau_c/\tau_0`$ with $`\tau_0=\mu b/L`$. Each stress level is brought to rest, so
$`\alpha_\mathrm{row}`$ does not depend on the drag. It is measured per loop family $i$ (1/2<111>, <100>) and line
character, and fitted to the form of the line tension's logarithm, with no sign assumed:

```math
\alpha_\mathrm{row}=A+B\ln\frac{L}{d}
```

For the loops of a cell, family $i$ has number density $`N_i`$, mean diameter $`d_i`$ and $`L_i=1/\sqrt{N_i d_i}`$. With
the statistical factor $F$ of a random array against a row, and edge and screw averaged,

```math
\begin{gathered}
\alpha_i=F\,\frac{\alpha_\mathrm{row}^\mathrm{edge}(L_i/d_i)+\alpha_\mathrm{row}^\mathrm{screw}(L_i/d_i)}{2}, \\
\tau_i=\alpha_i\,\mu b\sqrt{N_i d_i}, \\
\tau=\Big(\sum_i\tau_i^2\Big)^{1/2}.
\end{gathered}
```

The payload carries one obstacle set with $`N=\sum_i N_i`$ and $`Nd=\sum_i N_i d_i`$, and
$`\alpha_\mathrm{obstacle}=\tau/(\mu b\sqrt{Nd})`$, so the adapter reproduces $\tau$ exactly. $F=0.81$ (Foreman and
Makin 1966) and the root-sum-square were measured by random fields of loops (L3: factors 0.79 to 1.20, F kept at
0.81; the mixed fields on the root-sum-square, not the linear sum); a 1/2<111> loop of the line's
own Burgers vector, whose absorption the march does not represent, counts as the others. The measured coefficients
and the 2 dpa values are on [Dislocation dynamics](Dislocation-Dynamics.md); code: `studies/loop_obstacle_strength.py`,
`model/loop_obstacle_hardening.py`.

## Assumptions and limits

- Perfect dislocations only: no partials, no stacking fault, no climb.
- Linear drag in the default law; the anisotropic field is a regularized correction, open crystals only; the spectral far field is isotropic and orthorhombic; its zero-mean-stress convention is checked only for configurations with no net plastic strain.
- Hexagonal crystals carry perfect $\langle a\rangle$ and $\langle c+a\rangle$ dislocations; their junction products are named as data but the march does not tell them apart.
- Deterministic cross slip is athermal; the stochastic rule has no calibrated parameters and neither uses the Escaig stress; tungsten's thermally activated law is provisional.
- Finite bodies only as cylinders; the image field's torsional mode converges at first order (0.65 of Eshelby's twist at 40 × 40 elements), and the image stress is not evaluated within half an element of the surface.
- No strain-hardening result, no validated zirconium stress, no multijunction strength and no interaction coefficient yet ([Dislocation dynamics](Dislocation-Dynamics.md), "What the code has not shown").
- A model card's validity range is "to be declared (phase 6)" in `model_card.yaml`.

## References

- J. P. Hirth and J. Lothe, *Theory of Dislocations*, 2nd ed., Wiley, New York, 1982.
- W. Cai, A. Arsenlis, C. R. Weinberger and V. V. Bulatov, A non-singular continuum theory of dislocations, *J. Mech. Phys. Solids* 54 (2006) 561–587. doi:10.1016/j.jmps.2005.09.005
- G. Po, M. S. Mohamed, T. Crosby, C. Erel, A. El-Azab and N. Ghoniem, Recent progress in discrete dislocation dynamics and its applications to micro plasticity, *JOM* 66 (2014) 2108–2120. doi:10.1007/s11837-014-1153-2
- G. Po, Y. Cui, D. Rivera, D. Cereceda, T. D. Swinburne, J. Marian and N. Ghoniem, A phenomenological dislocation mobility law for bcc metals, *Acta Mater.* 119 (2016) 123.
- Y. Li, G. Po, Y. Cui and N. Ghoniem, Prismatic-to-basal plastic slip transition in zirconium, *Acta Mater.* 242 (2023) 118451. doi:10.1016/j.actamat.2022.118451
- Y. Li, I. Lalani, M. Maron, W. Hixson, B. Wang, N. Ghoniem and G. Po, Temperature-activated dislocation avalanches signaling brittle-to-ductile transition in BCC micropillars, *Scripta Mater.* 277 (2026) 117233.
- F. C. Frank and W. T. Read, Jr., Multiplication processes for slow moving dislocations, *Phys. Rev.* 79 (1950) 722–723. doi:10.1103/PhysRev.79.722
- A. J. E. Foreman, The bowing of a dislocation segment, *Phil. Mag.* 15 (1967) 1011–1021. doi:10.1080/14786436708221645
- J. F. Nye, Some geometrical relations in dislocated crystals, *Acta Metall.* 1 (1953) 153–162. doi:10.1016/0001-6160(53)90054-6
- L. Dupuy and M. C. Fivel, A study of dislocation junctions in FCC metals by an orientation dependent line tension model, *Acta Mater.* 50 (2002) 4873–4885. doi:10.1016/S1359-6454(02)00356-7
- V. V. Bulatov et al., Dislocation multi-junctions and strain hardening, *Nature* 440 (2006) 1174–1178. doi:10.1038/nature04658
- L. P. Kubin, G. Canova, M. Condat, B. Devincre, V. Pontikis and Y. Bréchet, Dislocation microstructures and plastic flow: a 3D simulation, *Solid State Phenom.* 23–24 (1992) 455–472.
- U. F. Kocks, A. S. Argon and M. F. Ashby, Thermodynamics and kinetics of slip, *Prog. Mater. Sci.* 19 (1975) 1–291.
- R. B. Sills, A. Aghaei and W. Cai, Advanced time integration algorithms for dislocation dynamics simulations of work hardening, *Modelling Simul. Mater. Sci. Eng.* 24 (2016) 045019.
- Z. Wang, N. Ghoniem and R. LeSar, Multipole representation of the elastic field of dislocation ensembles, *Phys. Rev. B* 69 (2004) 174102.
- H. Hasimoto, On the periodic fundamental solutions of the Stokes equations and their application to viscous flow past a cubic array of spheres, *J. Fluid Mech.* 5 (1959) 317–328.
- T. Mura, *Micromechanics of Defects in Solids*, 2nd ed., Martinus Nijhoff, Dordrecht, 1987.
- D. M. Barnett, The precise evaluation of derivatives of the anisotropic elastic Green's functions, *Phys. Status Solidi (b)* 49 (1972) 741–748.
- R. D. Mindlin, Force at a point in the interior of a semi-infinite solid, *Physics* 7 (1936) 195.
- J. A. El-Awady, S. B. Biner and N. M. Ghoniem, A self-consistent boundary element, parametric dislocation dynamics formulation of plastic flow in finite volumes, *J. Mech. Phys. Solids* 56 (2008) 2019.
- Y. Cui, G. Po and N. Ghoniem, Influence of loading control on strain bursts and dislocation avalanches at the nanometer and micrometer scale, *Phys. Rev. B* 95 (2017) 064103. doi:10.1103/PhysRevB.95.064103
- T. Zhu, J. Li, A. Samanta, A. Leach and K. Gall, Temperature and strain-rate dependence of surface dislocation nucleation, *Phys. Rev. Lett.* 100 (2008) 025502.
- G. Po and coworkers, MoDELib v2.2.0, commit e8f72386500bb0557ad8b60d171470c6dcc29e70, https://github.com/MechanicsOfDefects/MoDELib (used with G. Po's written permission).
