# Packed particle networks: theory

This page is the theory of a packing of particles (sand, gravel, crushed rock, and the Li4SiO4, Li2TiO3 and beryllium pebble beds of fusion blankets) compressed and heated, in which each particle is a superquadric body whose surface is slaved to an internal network of vertices, particles touch through Hertz, Mindlin and Coulomb contacts, and particles break by the failure of their internal bonds. For the model's stages, see [Aggregate materials](Aggregate-Materials.md). The code is `material_models/networks/packed_particle_network/`. The model is an application since 0.5.13 (stages A0 to A13 built: A13 in 0.5.15 and 0.5.16, A11's compressed and heated beds in 0.5.19). Its report, `docs/Papers/packed_particle_network/packed_particle_report.pdf` (0.5.14), states the theory as built with its verification; the theory as planned is the class plan, `docs/development_plans/aggregate_materials/aggregate_materials_plan.tex`, with its "as built" notes and the model's `PLAN.md`. Sections below mark what is built and what is planned.

## State and variables

The model is PT-DET (`model_card.yaml`): every particle is resolved, equilibrium is reached by an explicit or an implicit march, and contact and fracture are events.

| Object | What it is |
|---|---|
| reference shape | a superquadric with semi-axes $`a_1,a_2,a_3`$ and exponents $`\epsilon_1,\epsilon_2`$ in the body frame $\mathbf{X}$; mass $m$, inertia $`\mathbf{J}_0`$ |
| internal vertices | $n$ vertices with reference positions $`\mathbf{X}_i`$, current positions $`\mathbf{x}_i`$ and masses $`w_i`$, $`\sum w_i=m`$: level 0 ($n=7$), level 1 ($n=15$), level 2 (a body-centered lattice of 27 or more, for fracture) |
| map | the affine map $\mathbf{F}$ (or the quadratic $\tilde{\mathbf{A}}\in\mathbb{R}^{3\times9}$) fitted to the vertices; in the march of deformable particles each particle's unknowns are its center $\mathbf{c}$ and $\mathbf{F}$ |
| contact | the overlap $\delta$, normal $\mathbf{n}$, effective radius $R^\ast$, accumulated tangential displacement $`\mathbf{u}_t`$ and tangential force $`\mathbf{F}_t`$ |
| bonds | at level 2, the first and second neighbors of the lattice, each with a Weibull strength |
| discrete states | particle `intact`/`fragmented`, contact `open`/`stick`/`slip`, bond `intact`/`broken` (`material_models/classes/aggregate_materials/vocabulary/`) |

## Governing equations

### The particle

The reference surface is

```math
G(\mathbf{X})=\left(\left|\frac{X_1}{a_1}\right|^{2/\epsilon_2}+\left|\frac{X_2}{a_2}\right|^{2/\epsilon_2}\right)^{\epsilon_2/\epsilon_1}+\left|\frac{X_3}{a_3}\right|^{2/\epsilon_1}=1
```

inside where $`G\lt 1`$; $`\epsilon_1=\epsilon_2=1`$ is an ellipsoid. The outward normal is $\mathbf{N}=\nabla G/|\nabla G|$; volume and inertia have closed forms in beta functions (Podlozhnyuk et al.). The internal vertices are placed so that their second moment equals the body's, $`\sum_i w_i\mathbf{X}_i\mathbf{X}_i^{\mathsf T}=\int_V\rho\,\mathbf{X}\mathbf{X}^{\mathsf T}\,dV`$ along the principal axes, with a scale $`\lambda_k`$ per axis (level 0: the center and $`\pm\lambda_ka_k`$; for a sphere with zero center weight, $\lambda=\sqrt{3/5}$). The default center weight is $`w_0=m/n`$.

**Shape matching.** With $`\mathbf{c}=\sum w_i\mathbf{x}_i/m`$, $`\mathbf{p}_i=\mathbf{x}_i-\mathbf{c}`$ and $`\mathbf{q}_i=\mathbf{X}_i`$, the weighted least-squares affine map is (Müller et al.)

```math
\mathbf{F}=\mathbf{A}_{pq}\mathbf{A}_{qq}^{-1},\qquad \mathbf{A}_{pq}=\sum_i w_i\mathbf{p}_i\mathbf{q}_i^{\mathsf T},\qquad \mathbf{A}_{qq}=\sum_i w_i\mathbf{q}_i\mathbf{q}_i^{\mathsf T}
```

linear in the vertex positions, $`\mathbf{F}=\sum_i\mathbf{p}_i\mathbf{g}_i^{\mathsf T}`$ with $`\mathbf{g}_i=w_i\mathbf{A}_{qq}^{-1}\mathbf{q}_i`$. The polar decomposition $\mathbf{F}=\mathbf{R}\mathbf{U}$ gives the rotation and stretch. A surface point is slaved as $`\mathbf{x}_s=\mathbf{c}+\mathbf{F}\mathbf{X}_s`$, so the deformed surface is $G(\mathbf{F}^{-1}(\mathbf{x}-\mathbf{c}))=1$. The quadratic map uses $`\tilde{\mathbf{q}}=(q_1,q_2,q_3,q_1^2,q_2^2,q_3^2,q_1q_2,q_2q_3,q_3q_1)`$ centered on its weighted mean $\bar{\mathbf{q}}$, $`\hat{\mathbf{q}}_i=\tilde{\mathbf{q}}_i-\bar{\mathbf{q}}`$:

```math
\tilde{\mathbf{A}}=\Big(\sum_i w_i\mathbf{p}_i\hat{\mathbf{q}}_i^{\mathsf T}\Big)\Big(\sum_i w_i\hat{\mathbf{q}}_i\hat{\mathbf{q}}_i^{\mathsf T}\Big)^{-1},\qquad \mathbf{x}_s=\mathbf{c}+\tilde{\mathbf{A}}\big(\tilde{\mathbf{q}}(\mathbf{X}_s)-\bar{\mathbf{q}}\big)
```

It needs level 1 or 2. A contact point on the surface is an interface vertex $`\mathbf{x}_c=\sum_iN_i(\mathbf{X}_c)\mathbf{x}_i`$, with $`N_i(\mathbf{X})=w_i/m+\mathbf{X}\cdot\mathbf{g}_i`$ for the affine map; a contact force $\mathbf{f}$ is shared as $`\mathbf{f}_i=N_i\mathbf{f}`$.

**Energy.** With the Green strain $\mathbf{E}=\tfrac12(\mathbf{F}^{\mathsf T}\mathbf{F}-\mathbf{I})$ and Lamé constants $\lambda,\mu$,

```math
W_\mathrm{p}=V_0\,\psi(\mathbf{F}),\qquad \psi=\frac\lambda2(\mathrm{tr}\mathbf{E})^2+\mu\mathrm{tr}(\mathbf{E}^2)
```

(Saint Venant-Kirchhoff), or the compressible neo-Hookean $`\psi=\tfrac\mu2(\mathrm{tr}\mathbf{C}-3)-\mu\ln J+\tfrac\lambda2(\ln J)^2`$, $\mathbf{C}=\mathbf{F}^{\mathsf T}\mathbf{F}$, $J=\det\mathbf{F}$; this is the pseudo-rigid body's stored energy (Cohen and Muncaster). The residual of the vertices not carried by the map, $`\mathbf{r}_i=\mathbf{x}_i-\mathbf{c}-\mathbf{F}\mathbf{q}_i`$, is held by a penalty

```math
W_\mathrm{r}=\frac{k_\mathrm r}{2}\sum_i w_i|\mathbf{r}_i|^2,\qquad k_\mathrm r=\beta_\mathrm r\,\frac{E}{\rho\,a^2}
```

with $`\beta_\mathrm r`$ of order ten. A thermal stretch enters as $`\mathbf{F}=\mathbf{F}_\mathrm e\mathbf{F}_\theta`$, $`\mathbf{F}_\theta=(1+\alpha(T-T_0))\mathbf{I}`$, with $\psi$ acting on $`\mathbf{F}_\mathrm e`$.

### Contact

The overlap of two deformed surfaces is $`\delta=-(\mathbf{x}_B-\mathbf{x}_A)\cdot\mathbf{n}\gt 0`$ in contact, $\mathbf{n}$ the unit normal from $A$ to $B$, found by the common-normal conditions (Wellmann et al.), solved as built on the support functions $h$: $\mathbf{n}$ maximizes $`-h_B(-\mathbf{n})-h_A(\mathbf{n})`$, with the support point of a superquadric under an affine map in closed form. The effective radius is $R^\ast=\sqrt{R'R''}$ from the principal relative curvatures ($`1/R^\ast=1/R_A+1/R_B`$ for spheres).

### Equilibrium

The total potential of the packing is

```math
\Pi=\sum_\mathrm{particles}\big(W_\mathrm p+W_\mathrm r\big)+\sum_\mathrm{contacts}W_n(\delta)-W_\mathrm{ext}
```

with the path-dependent tangential forces added to the residual as non-conservative terms. Rotations are carried by the vertices through $\mathbf{R}$. The energy books are $`W_\mathrm{ext}=W_\mathrm p+W_\mathrm r+W_n+W_t+D_f+D_\mathrm{damp}+D_\mathrm{frac}+K`$, checked at every step.

**Observables.** The mean stress (Christoffersen et al.; Love-Weber) with $\mathbf{f}^c$ the force at contact $c$ and $\mathbf{l}^c$ the branch vector between the centers, the fabric tensor (Oda) and the coordination,

```math
\bar\sigma_{ij}=\frac1V\sum_c f^c_i\,l^c_j,\qquad \Phi_{ij}=\frac1{N_c}\sum_c n^c_in^c_j,\qquad Z=\frac{2N_c}{N_p}
```

For deformable particles the stress is the affine virial, $`(1/V)\bigl[\sum\mathbf{f}\otimes(\mathbf{x}_j-\mathbf{x}_i)-\sum V_0\mathbf{P}\mathbf{F}^{\mathsf T}\bigr]`$ ($\mathbf{P}$ the first Piola stress), which equals Love-Weber's in equilibrium.

## Rate laws, constitutive laws and parameters

**Normal law.** Hertz, with $`1/E^\ast=(1-\nu_A^2)/E_A+(1-\nu_B^2)/E_B`$ and $a$ the contact radius:

```math
F_n=\tfrac43E^\ast\sqrt{R^\ast}\,\delta^{3/2},\qquad a=\sqrt{R^\ast\delta},\qquad k_n=\frac{dF_n}{d\delta}=2E^\ast a
```

derived from the energy $\tfrac{8}{15}E^\ast\sqrt{R^\ast}\delta^{5/2}$, so its derivatives are exact. Normal damping (Tsuji et al.) is $`\gamma_n\sqrt{m^\ast k_n}\,\dot\delta`$, $m^\ast$ the reduced mass; $`\gamma_n`$ is an input (the map from a coefficient of restitution is open). For deformable particles (stage A5, author's choice) the law is `hertz_bulk_corrected`,

```math
\delta=c\,F^{2/3}-\beta_\mathrm b F,\qquad \beta_\mathrm b=\frac{2h^2}{V E}
```

Hertz's approach ($c$ its coefficient) less the map's own shortening per contact under two opposed contacts ($V$ the particle's volume; $h$ is not defined further in `PLAN.md`; in the march $`\beta_\mathrm b=\sum 2|\mathbf{X}|^2/(V_0E)`$ over the two contact points, $\mathbf{X}$ the contact point in the body frame), inverted on its rising branch. For rubber-like particles a `tabulated` law carries Tatara's large-deformation solution less the map's shortening in uniaxial stress (`model/tatara_contact.py`); it is not independent of Tatara.

**Tangential law.** Mindlin's stiffness with $`1/G^\ast=(2-\nu_A)/G_A+(2-\nu_B)/G_B`$ and the Coulomb return mapping, $\mu$ the friction coefficient:

```math
k_t=8G^\ast a,\qquad \mathbf{F}_t^\mathrm{trial}=\mathbf{F}_t^{(k)}-k_t\,\Delta\mathbf{u}_t,\qquad \mathbf{F}_t=\begin{cases}\mathbf{F}_t^\mathrm{trial},&|\mathbf{F}_t^\mathrm{trial}|\le\mu F_n\\ \mu F_n\,\mathbf{F}_t^\mathrm{trial}/|\mathbf{F}_t^\mathrm{trial}|,&\text{otherwise}\end{cases}
```

with dissipation $`\Delta D_f=|\mathbf{F}_t|\,|\Delta\mathbf{u}_t^\mathrm{slip}|`$. Options: a smoothed law (a smooth maximum of $`|\mathbf{F}_t^\mathrm{trial}|`$ and $`\mu F_n`$ with a length $l$, for the implicit march), and Mindlin-Deresiewicz at a constant normal force (Masing branches with memory; Thornton and Yin's varying-force scheme is not implemented). The Coulomb limits use the elastic normal force. Rolling resistance: $`\mathbf{M}_r=-k_r\Delta\boldsymbol\theta_r`$, $`|\mathbf{M}_r|\le\mu_rR^\ast F_n`$, $`k_r=k_t(R^\ast)^2`$, off for superquadrics.

**Fracture** (stage A8). At level 2 the bonds' stress under the affine map is the elastic field of the sphere under its contacts (one Hertz contact balanced by a uniform body force, in Papkovich-Neuber solutions with zonal solid harmonics, summed over the contacts; decision D7). A bond's stress is the largest principal stress at its midpoint (default) or its normal stress $\mathbf{t}\cdot\boldsymbol\sigma\cdot\mathbf{t}$. Only core bonds, with midpoints within half the radius, break (decision D9). Strengths are drawn from the Weibull law

```math
P_s=\exp\!\left[-\frac{V_e}{V_0}\left(\frac{\sigma}{\sigma_0}\right)^{m}\right]
```

with $`V_e`$ the bond's volume, $`V_0`$ a reference volume, $`\sigma_0`$ the scale and $m$ the Weibull modulus, calibrated so that single-particle crushing reproduces $`\sigma_f=0.9F_f/d^2`$ (Hiramatsu and Oka). A broken sphere is removed, replaced by Ciantia et al.'s fourteen balls (the lost 47 % recorded as fines), or, for deformable spheres, split through its center normal to the largest principal stress at the failed core bond, each half refitted as the ellipsoid of its second moment, clipped at the crack plane; mass and momentum are conserved to round-off. Fragments do not break again.

**Heat** (stage A9, parts a and b; lumped spheres). Each sphere is a node with capacity $`mc_p`$; each contact, and each pair separated by less than $`0.5\,r_{ij}`$ ($`r_{ij}=2R^\ast`$), is a link of the thermal network with the conductance of the contact spot and the gas in the gap,

```math
H=2k_sa+\int_a^{r_\mathrm{max}}\frac{2\pi r\,\mathrm dr}{(g(r)+2\ell)/k_g+r_\mathrm s(r)},\qquad r_\mathrm s(r)=\frac{\pi r}{4}\Big(\frac1{k_A}+\frac1{k_B}\Big),
```

$`k_s=2k_Ak_B/(k_A+k_B)`$, $g(r)$ Hertz's gap outside the spot (tending to $r^2/(2R^\ast)-\delta$), $\ell$ the gas's temperature-jump distance and $`r_\mathrm{max}`$ half the chord to the nearest other neighbor. For touching spheres with $`\kappa=k_s/k_g\gg1`$ its coefficient of $\ln\kappa$ is Batchelor and O'Brien's $`\pi k_g r_{ij}\ln\kappa^2`$. The temperatures obey $`C_i\dot T_i=\sum_jH_{ij}(T_j-T_i)+Q_i`$ by implicit Euler. Coupled, each contact's Coulomb dissipation is heat, half to each sphere, and the radii follow the temperatures, $`r=r_0(1+\alpha(T-T_\mathrm{ref}))`$, the elastic energy this puts into the contacts booked as thermal work; a step is staggered or iterated to convergence. Inside a particle (`THERMAL.particle`, decision D10) a sphere is one node (`"lumped"`), the exact sphere between its contacts (`"harmonic"`: a center node and a node at each contact joined by the inverse of $Z^\mathrm c$),

```math
Z^\mathrm c_{cc}=\sum_{n\ge1}\frac{(\beta_n^c)^2}{4\pi kRn}+\frac1{20\pi kR}-\frac1{2\pi kR},\qquad Z^\mathrm c_{cd}=\sum_{n\ge1}\frac{2n+1}{4\pi kRn}\beta_n^c\beta_n^dP_n(\mathbf e_c\cdot\mathbf e_d)+\frac1{20\pi kR},
```

$`\beta_n`$ the Legendre moments of each contact's own flux (the sphere's Neumann function less the half space the contact law already holds), or the level-2 lattice of 27 vertices with its edges calibrated on the harmonic two-pole resistance (`"resolved"`).

**Planned laws** (declared in `physics.yaml`, not built): viscoelastic (Prony series, Simo's exponential update) and Norton creep of the particle; Lee-Radok and Ting viscoelastic contacts and An et al.'s neck growth by creep (A13); radiation and temperature-dependent properties (A11).

**Parameters.** Four materials tables in `parameters/` (quartz sand, Li4SiO4, Li2TiO3 and Be pebbles), a helium table (`parameters/gases/`) and a register of pebble-bed measurements (`parameters/measurements/`). Since 0.5.9 every row carries a value: measured, derived or assumed from a cited paper, or this model's estimate with its stated basis and a bracketing range (basis `estimated`). The class plan's section "Material data" lists every row with its source. The rows read from papers:

| Material | Row | Value | Source |
|---|---|---|---|
| Li4SiO4 | $E$ | 90 GPa | Gan and Kamlah 2010, Eq. 24 |
| Li4SiO4 | $\nu$ | 0.24 | assumed, Gan and Kamlah 2010 |
| Li4SiO4 | $\rho$ | 2260 kg m⁻³ | Gan and Kamlah 2010 |
| Li4SiO4 | diameter | 0.5 mm | assumed, Gan and Kamlah 2010 |
| Li4SiO4 | $\mu$ | 0.1 | assumed, Gan and Kamlah 2010 |
| Li4SiO4 | $k$ | 4.0 W m⁻¹ K⁻¹ | assumed, Reimann and Hermsmeyer 2002 |
| Li2TiO3 | $\rho$ | 2930 kg m⁻³ | Abou-Sena, Ying and Abdou 2007 |
| Li2TiO3 | diameter | 1.85 mm | midpoint of their 1.7 to 2.0 mm |
| Li2TiO3 | $k$ | 3.53 W m⁻¹ K⁻¹ | Abou-Sena, Ying and Abdou 2007 |
| Be | diameter | 1 mm | Reimann et al. 2002 |
| Be | $k$ | 160 W m⁻¹ K⁻¹ | assumed, Reimann and Hermsmeyer 2002 |
| quartz sand | $\mu$ | 0.5 | assumed, McDowell and Bolton 1998 |
| helium | $`k_g`$, $\mu$, $`c_p`$ | $`k_g=2.682\times10^{-3}(1+1.123\times10^{-3}P)\,T^{0.71(1-2\times10^{-4}P)}`$ | Petersen 1970, Risø 224, Eqs. 4-4, 6-1, 7-1 |

The estimated rows (36 of 48, and helium's accommodation coefficient, 0.3 within 0.1 to 0.5) carry their basis: a Neumann–Kopp sum of the oxides' JANAF heat capacities for $`c_p`$, handbook values for beryllium and quartz, and the usual ranges of their kind of material for expansion, emissivity, restitution, friction and crush statistics. V8's crushing statistics are McDowell and Amon's Quiou sand ($m=1.51$, $`\sigma_{c0}=41.4`$ MPa as $F/d^2$).

## Numerical formulation

- **Kernels.** C++ in `model/particle_kernels/` (module `particle_kernels`): `particle_geometry.hpp`, `particle_map.hpp`, `particle_energy.hpp` (energies by `HyperDual<9>`), `contact_detection.hpp` (cell list on bounding spheres, the common normal on support functions), `contact_laws.hpp` (Hertz by `HyperDual<1>`, Mindlin, Coulomb), `plate_compression.hpp`, `packing_march.hpp` (`SpherePacking`) and `deformable_march.hpp` (`DeformablePacking`), on `solvers/deterministic/nonlinear/network_equilibrium/hyper_dual.hpp`. The Python twin of the geometry is `geometry/representations/particle_geometry.py`.
- **Packing generation.** `geometry/generators/packing/` (module `packing_kernels`): Lubachevsky-Stillinger event-driven growth (spheres) and Jodrey-Tory force-biased growth (spheres, ellipsoids, convex superquadrics).
- **Explicit march.** Velocity Verlet with the vertex masses (Cundall and Strack),

```math
\mathbf{v}_i^{n+1/2}=\mathbf{v}_i^n+\tfrac{\Delta t}{2w_i}\mathbf{f}_i^n,\qquad \mathbf{x}_i^{n+1}=\mathbf{x}_i^n+\Delta t\,\mathbf{v}_i^{n+1/2},\qquad \mathbf{v}_i^{n+1}=\mathbf{v}_i^{n+1/2}+\tfrac{\Delta t}{2w_i}\mathbf{f}_i^{n+1}
```

with Cundall's local damping $`\mathbf{f}_i\leftarrow\mathbf{f}_i-\alpha_\mathrm d|\mathbf{f}_i|\,\mathrm{sgn}(\mathbf{v}_i)`$ or FIRE (Bitzek et al., the default). For deformable particles FIRE runs on $(\mathbf{c},\mathbf{F})$ with a time step bounded by Gershgorin estimates.
- **Implicit march.** Newton on $\partial\Pi/\partial\mathbf{x}=0$ with exact contact Jacobians (the contact written once for values and forward-mode numbers), an active-set loop for the contacts, load control and Crisfield's arc length. $dR^\ast/dq$ is omitted in the contact forces (the usual DEM convention); its work is bounded by the implicit books ($1.7\times10^{-5}$).
- **Loading.** Strain control of a periodic cell, isotropic compression under pressure, rigid walls with a moving piston (a die), gravity and a fixed cylinder wall (deposition, explicit only).
- **Work.** The cell's work in a strain step is $`-\int V\bar{\boldsymbol\sigma}:\mathbf{L}\,dt`$ along the affine path, by the composite Simpson rule. Mindlin's springs have no state function; their stored energy is their accumulated elastic work. The books close to $10^{-6}$ of $`W_\mathrm{ext}`$ on quasi-static paths.
- The driver, notebook and reference run are A12's (0.5.13); see [Aggregate materials](Aggregate-Materials.md).

## Verification

All tests are in `validation/tests/networks/packed_particle_network/`, locks in its `reference/`.

| Test | Lock | What it checks |
|---|---|---|
| `test_model_skeleton.py` | | the skeleton files, not yet an application, the ports, `physics.yaml` against the plan's table of options and decisions, the materials tables (complete rows; a row still to be sourced cannot be read), the class vocabulary |
| `test_particle_geometry.py` | `particle_geometry_cases.json` | superquadric geometry against closed forms (A1) |
| `test_packing_generation.py` | `packing_generation_cases.json` | V9: $\phi$ of Lubachevsky-Stillinger and Jodrey-Tory packings; the frictionless loose packing kept as an expected failure |
| `test_particle_map.py` | `particle_map_cases.json` | V3 rigid motions free of force and energy, V4 homogeneous stretch at the closed-form energy and stress, forces against central differences |
| `test_contact.py` | `contact_cases.json` | V1 Hertz, detection against brute-force sampling, Coulomb sliding, Mindlin-Deresiewicz against Johnson's closed forms at constant normal force (standing in for V2's Thornton-Yin loop), rolling, damping |
| `test_plate_compression.py` | `plate_compression_cases.json` | V5: a particle between plates, Hertz to $10^{-5}$ at small loads, the tabulated law against Tatara to $D/2R=0.2$ |
| `test_packing_march.py` | | V6 against Duffy and Mindlin (within 0.13 %); the image search |
| `test_jamming.py` | `jamming_cases.json` | V10: pressure exponent 1.524, $`Z_c`$ 5.96 to 5.97 |
| `test_frictional_packing.py` | `frictional_packing_cases.json`, `makse_protocol_cases.json` | V9.2 met ($`\phi_J`$ 0.557 to 0.566); V7 recorded as not met ($`K/K_W`$ 0.82 to 0.88) |
| `test_walls_and_gravity.py`, `test_implicit_march.py` | | walls, piston, gravity; explicit and implicit agree to $10^{-5}$ |
| `test_deformable_march.py` | `spheroid_milestone.json` | 64 jammed spheroids, explicit and implicit stresses within $2.5\times10^{-8}$ |
| `test_packing_observables.py` | `observables_cases.json` | mean stress equals the wall stress ($1.6\times10^{-4}$); V11 recorded; V12 Janssen's length within 2.2 % |
| `test_sphere_contact_field.py`, `test_fracture_march.py` | `fracture_cases.json` | Hiramatsu and Oka's center tension; removal and replacement in the march; the books' fracture term |
| `test_crushing_and_splitting.py` | `crushing_cases.json` | V8: 50 particles give $m=1.55\pm0.17$, $`\sigma_{c0}=40.0\pm3.8`$ MPa against McDowell and Amon; splits conserve mass and momentum |
| `test_deformable_fracture.py` | `deformable_fracture_cases.json` | splits of deformable spheres in a jammed packing of 64 leave the books unchanged to round-off |
| `test_packing_heat.py` | `heat_cases.json` | V14: the spot $`2k_sa`$, the gap against its closed forms, Batchelor and O'Brien's $\ln\kappa$ coefficient within 0.6 %; V15: a simple cubic array conducts $H/d$ exactly, a heated column follows the continuum to $1.7\times10^{-4}$ |
| `test_particle_conduction.py` | `particle_conduction_cases.json` | V13: the harmonic sphere between two spots within 1.6 % of $1/(2ka)$ at $a/R=0.01$; the calibrated lattice equals it on the cubic array; the jammed bed's $`k_\mathrm{eff}`$ by the three options |
| `test_packing_rendering.py` | | A10: the drawn surfaces equal the generated geometry at zero load; the particles' stresses sum to the cell's; the VTKHDF series reads back exactly; frames and movies drawn |
| `test_pebble_bed.py` | `pebble_bed_cases.json` | A11a: Abou-Sena et al.'s unloaded Li2TiO3 bed within 25 % at 50 and 500 °C over the estimated accommodation range; its fall with temperature not reproduced; the material data complete |
| `test_pebble_compression.py` | `pebble_compression_cases.json` | V16: a Li4SiO4 bed in uniaxial compression in a periodic cell against Reimann and Hermsmeyer; at 0.642 the loading strain 0.50 to 0.54 of the measured, the unloading 0.31 to 0.52, k_eff in helium 1.16 to 1.35 (not met, strict expected failures); at 0.636 the unloading within 5 % |
| `test_heated_bed.py` | `heated_bed_cases.json` | V17: 1320 heated Li2TiO3 spheres after Van Lew, Ying and Abdou, 1 to 15 % removed; k* 0.67 at 15 % against 0.30, the mid-plane coordination 4.60 to 4.70 against 7.0 to 5.5, the profile's rms 0.11 to 0.13 against 0.02 (not met, strict expected failures) |
| `test_thermomechanical_packing.py` | `coupling_cases.json` | thermal strain against Hertz; friction heat halved at a wall; uncoupled equals the heat alone; staggered and iterated within 0.24 % at small steps; friction heat equals the dissipation |

The time-dependence cases (V18 to V21) are in `test_time_dependence.py`, `test_bed_creep.py`, `test_pebble_creep.py` and `test_deformable_time.py` (A13).

## Assumptions and limits

- The affine (pseudo-rigid) map carries the bulk stretch only; the stress concentrated at each contact is Hertz's. Without the bulk correction the model is softer than an elastic sphere beyond about $D/2R=3\times10^{-4}$; the affine map cannot follow Tatara past $D/2R\approx0.2$.
- Contact detection refuses exponents of two or more (flat faces) and the quadratic map.
- $dR^\ast/dq$ is dropped in the contact forces, so for deformed non-spherical bodies the force is not the exact gradient of the Hertz energy.
- V2's comparison with Thornton and Yin's published loop and V7 (bulk modulus within 10 % of Walton and Digby) are not met; V7 is recorded.
- Fragments do not break again; the plate contact of the quadratic map and of superquadrics is open.
- At $\kappa=27$ the contacts' Biot number $`H/(k_sR)`$ is about 0.4, so a lumped sphere over-conducts by about a fifth; the harmonic or resolved particle removes it (a jammed, compressed bed then 1.25 times Abou-Sena et al.'s unloaded one). Deformable particles are heated lumped, each a sphere of its own volume, by a volumetric source only (A12c, 0.5.28); a fragment with no path to a cooled wall is held at the wall's temperature.
- No radiation. The compressed Li4SiO4 bed (V16) is about twice as stiff as the measured one and unloads almost reversibly (no rearrangement or contact plasticity); the heated bed with removed pebbles (V17) resettles under gravity and keeps 0.67 of its k_eff at 15 % removed, against Van Lew et al.'s 0.30 (A11b, 0.5.19). Time dependence: one particle (viscoelastic, Norton creep) and one contact (Lee and Radok, power-law creep of the neck after An et al.) are built (A13a, 0.5.15) and run in both marches with creep and relaxation holds (A13b and A13c, 0.5.16), in which particles can break (A12c). The report's example, 100 deformable Li4SiO4 pebbles crushed by 15 % in a die and heated from within, is not held for the plan's 10 h: the explicit creep hold would take weeks.

## References

From `docs/development_plans/aggregate_materials/bibliography.tex` (DOIs resolved against Crossref on 2026-10-24).

- A. H. Barr, Superquadrics and angle-preserving transformations, IEEE Comput. Graph. Appl. 1 (1981) 11-23. doi:[10.1109/MCG.1981.1673799](https://doi.org/10.1109/MCG.1981.1673799)
- A. Podlozhnyuk, S. Pirker, C. Kloss, Efficient implementation of superquadric particles in Discrete Element Method within an open-source framework, Comput. Part. Mech. 4 (2017) 101-118. doi:[10.1007/s40571-016-0131-6](https://doi.org/10.1007/s40571-016-0131-6)
- M. Müller, B. Heidelberger, M. Teschner, M. Gross, Meshless deformations based on shape matching, ACM Trans. Graph. 24 (2005) 471-478. doi:[10.1145/1073204.1073216](https://doi.org/10.1145/1073204.1073216)
- H. Cohen, R. G. Muncaster, The Theory of Pseudo-rigid Bodies, Springer (1988). doi:[10.1007/978-1-4613-9589-8](https://doi.org/10.1007/978-1-4613-9589-8)
- C. Wellmann, C. Lillie, P. Wriggers, A contact detection algorithm for superellipsoids based on the common-normal concept, Eng. Comput. 25 (2008) 432-442. doi:[10.1108/02644400810881374](https://doi.org/10.1108/02644400810881374)
- H. Hertz, Ueber die Berührung fester elastischer Körper, J. Reine Angew. Math. 92 (1882) 156-171. doi:[10.1515/crll.1882.92.156](https://doi.org/10.1515/crll.1882.92.156)
- K. L. Johnson, Contact Mechanics, Cambridge University Press (1985). doi:[10.1017/CBO9781139171731](https://doi.org/10.1017/CBO9781139171731)
- R. D. Mindlin, Compliance of elastic bodies in contact, J. Appl. Mech. 16 (1949) 259-268. doi:[10.1115/1.4009973](https://doi.org/10.1115/1.4009973)
- R. D. Mindlin, H. Deresiewicz, Elastic spheres in contact under varying oblique forces, J. Appl. Mech. 20 (1953) 327-344. doi:[10.1115/1.4010702](https://doi.org/10.1115/1.4010702)
- C. Thornton, K. K. Yin, Impact of elastic spheres with and without adhesion, Powder Technol. 65 (1991) 153-166. doi:[10.1016/0032-5910(91)80178-L](https://doi.org/10.1016/0032-5910(91)80178-L)
- Y. Tsuji, T. Tanaka, T. Ishida, Lagrangian numerical simulation of plug flow of cohesionless particles in a horizontal pipe, Powder Technol. 71 (1992) 239-250. doi:[10.1016/0032-5910(92)88030-L](https://doi.org/10.1016/0032-5910(92)88030-L)
- K. Iwashita, M. Oda, Rolling resistance at contacts in simulation of shear band development by DEM, J. Eng. Mech. 124 (1998) 285-292. doi:[10.1061/(ASCE)0733-9399(1998)124:3(285)](https://doi.org/10.1061/(ASCE)0733-9399(1998)124:3(285))
- Y. Tatara, On compression of rubber elastic sphere over a large range of displacements, Part 1: theoretical study, J. Eng. Mater. Technol. 113 (1991) 285-291. doi:[10.1115/1.2903407](https://doi.org/10.1115/1.2903407)
- D. O. Potyondy, P. A. Cundall, A bonded-particle model for rock, Int. J. Rock Mech. Min. Sci. 41 (2004) 1329-1364. doi:[10.1016/j.ijrmms.2004.09.011](https://doi.org/10.1016/j.ijrmms.2004.09.011)
- Y. Hiramatsu, Y. Oka, Determination of the tensile strength of rock by a compression test of an irregular test piece, Int. J. Rock Mech. Min. Sci. 3 (1966) 89-99. doi:[10.1016/0148-9062(66)90002-7](https://doi.org/10.1016/0148-9062(66)90002-7)
- G. R. McDowell, A. Amon, The application of Weibull statistics to the fracture of soil particles, Soils Found. 40 (2000) 133-141. doi:[10.3208/sandf.40.5_133](https://doi.org/10.3208/sandf.40.5_133)
- M. O. Ciantia, M. Arroyo, F. Calvetti, A. Gens, An approach to enhance efficiency of DEM modelling of soils with crushable grains, Géotechnique 65 (2015) 91-110. doi:[10.1680/geot.13.P.218](https://doi.org/10.1680/geot.13.P.218)
- P. A. Cundall, O. D. L. Strack, A discrete numerical model for granular assemblies, Géotechnique 29 (1979) 47-65. doi:[10.1680/geot.1979.29.1.47](https://doi.org/10.1680/geot.1979.29.1.47)
- P. A. Cundall, Distinct element models of rock and soil structure, in: E. T. Brown (Ed.), Analytical and Computational Methods in Engineering Rock Mechanics, Allen & Unwin (1987) 129-163 (no DOI).
- E. Bitzek, P. Koskinen, F. Gähler, M. Moseler, P. Gumbsch, Structural relaxation made simple, Phys. Rev. Lett. 97 (2006) 170201. doi:[10.1103/PhysRevLett.97.170201](https://doi.org/10.1103/PhysRevLett.97.170201)
- B. D. Lubachevsky, F. H. Stillinger, Geometric properties of random disk packings, J. Stat. Phys. 60 (1990) 561-583. doi:[10.1007/BF01025983](https://doi.org/10.1007/BF01025983)
- W. S. Jodrey, E. M. Tory, Computer simulation of close random packing of equal spheres, Phys. Rev. A 32 (1985) 2347-2351. doi:[10.1103/PhysRevA.32.2347](https://doi.org/10.1103/PhysRevA.32.2347)
- J. Christoffersen, M. M. Mehrabadi, S. Nemat-Nasser, A micromechanical description of granular material behavior, J. Appl. Mech. 48 (1981) 339-344. doi:[10.1115/1.3157619](https://doi.org/10.1115/1.3157619)
- M. Oda, Fabric tensor for discontinuous geological materials, Soils Found. 22 (1982) 96-108. doi:[10.3208/sandf1972.22.4_96](https://doi.org/10.3208/sandf1972.22.4_96)
- J. Duffy, R. D. Mindlin, Stress-strain relations and vibrations of a granular medium, J. Appl. Mech. 24 (1957) 585-593. doi:[10.1115/1.4011605](https://doi.org/10.1115/1.4011605)
- K. Walton, The effective elastic moduli of a random packing of spheres, J. Mech. Phys. Solids 35 (1987) 213-226. doi:[10.1016/0022-5096(87)90036-6](https://doi.org/10.1016/0022-5096(87)90036-6)
- C. S. O'Hern, L. E. Silbert, A. J. Liu, S. R. Nagel, Jamming at zero temperature and zero applied stress: the epitome of disorder, Phys. Rev. E 68 (2003) 011306. doi:[10.1103/PhysRevE.68.011306](https://doi.org/10.1103/PhysRevE.68.011306)
- M. Sperl, Experiments on corn pressure in silo cells: translation and comment of Janssen's paper from 1895, Granular Matter 8 (2006) 59-65. doi:[10.1007/s10035-005-0224-z](https://doi.org/10.1007/s10035-005-0224-z)
- Y. Gan, M. Kamlah, Discrete element modelling of pebble beds: with application to uniaxial compression tests of ceramic breeder pebble beds, J. Mech. Phys. Solids 58 (2010) 129-144. doi:[10.1016/j.jmps.2009.10.009](https://doi.org/10.1016/j.jmps.2009.10.009)
- J. Reimann, L. Boccaccini, M. Enoeda, A. Y. Ying, Thermomechanics of solid breeder and Be pebble bed materials, Fusion Eng. Des. 61-62 (2002) 319-331. doi:[10.1016/S0920-3796(02)00214-4](https://doi.org/10.1016/S0920-3796(02)00214-4)
