# Printed lattice ligament network: theory

The model treats a printed lattice (Ti-6Al-4V, 316L or AlSi10Mg made by selective laser melting, or the aluminum and polyurethane open-cell foams of Harb et al. 2013) as a network of elastoplastic ligaments. The lattice comes from a cell type with distribution functions, or from the centerlines of an STL file. The model loads it in tension or compression, follows first yield, ligament and node failure and load redistribution, conducts heat through a thermal network on the same stations, and draws the deformed and damaged solid. The formulation is PT–DET for one specimen, with every ligament resolved, and PT–STOCH for ensembles over realizations. For usage, see [Printed lattices](Printed-Lattices.md). The code is in `material_models/networks/printed_lattice_ligament_network/`; the C++ kernels are in `solvers/deterministic/nonlinear/ligament_network/`, `solvers/deterministic/nonlinear/network_equilibrium/` and `solvers/linear_algebra/thermal_network/`. The source of the equations below is the model report, `docs/Papers/printed_lattice_ligament_network/report_theory.tex`.

## State and variables

The lattice is a graph $\mathcal{G}=(\mathcal{V},\mathcal{E})$. Its vertices are nodes at reference positions $`\mathbf{X}_v`$. Its edges are ligaments, each with a centerline polyline $`\mathbf{c}_e(s)`$ and a radius profile $`r_e(s)`$, where $s$ is the arc length. In a periodic box with edge lengths $\mathbf{L}$, an edge from $a$ to $b$ carries an integer image shift $`\mathbf{t}_e`$, and its head sits at $`\mathbf{X}_b+\mathbf{L}\circ\mathbf{t}_e`$ (`geometry/representations/lattice_geometry.py`, `LatticeGeometry`). Lengths are in millimeters in the generator and in meters in the solver. The driver converts between them.

| Quantity | Symbol | Where it lives |
|---|---|---|
| vertex position and rotation | $\mathbf{x}$, $\mathbf{R}$ | every vertex of the embedded network (lattice nodes and ligament stations) |
| increments | a translation and a spin $\boldsymbol\theta$, with $`\mathbf{R}\leftarrow\exp([\boldsymbol\theta]_\times)\mathbf{R}`$ | the Newton update |
| basic deformations of a segment | $\mathbf{v}$ (six components) | each `ligament_segment` edge |
| fiber plastic strain, backstress, accumulated plastic strain | $`\mathbf{e}_p`$, $\boldsymbol\beta$, $p$ | each fiber at each Gauss section |
| fiber ductile damage, softening | $D$, $\omega$ | each fiber |
| station temperature | $`T_i`$ | each station of the thermal network |
| load factor or master displacement | $\lambda$; a platen displacement or a component $`H_{ij}`$ of the macroscopic displacement gradient | the march |

The damage states are declared to the engine as a state-transition network (`model/damage_state_declaration.py`):

- ligament: `intact` $\to$ `yielded` $\to$ `softening` $\to$ `broken`;
- vertex: `intact` $\to$ `cracked` $\to$ `separated`.

The conserved quantities of the model card are the element count (every ligament and every vertex is in exactly one damage state) and the thermal energy of the thermal network, balanced at every step against the boundary power and the plastic heat.

## Governing equations

### Solid volume and relative density

A target relative density $`\rho^*`$ is met by solving for the strut radius with the closed-form solid volume

```math
V_s=\sum_{v}V_{\mathrm{node},v}+\sum_{e}\Bigl(\sum_{k}\tfrac{\pi}{3}\Delta s_k\,(r_k^2+r_kr_{k+1}+r_{k+1}^2)-V^{\mathrm{cap}}_{e,a}-V^{\mathrm{cap}}_{e,b}\Bigr)
```

The inner sum is over the frusta along each centerline, with length $`\Delta s_k`$ and end radii $`r_k`$, $`r_{k+1}`$. The caps $V^{\mathrm{cap}}$ are the half-cylinders inside each node ball, which are removed. The node volume $`V_{\mathrm{node},v}`$ is the union of the node's incident cylinders inside its ball, integrated on a sphere rule (`LatticeGeometry.solid_volume`).

### Section variation along a ligament

The area varies along a ligament by a ratio $a(\xi)$, where $`\xi\in[0,1]`$. The ligament can be prismatic, follow a measured table, or follow Jang's profile:

```math
\frac{A(\xi)}{A_0}=c_1\,\bar\xi^{4}+c_2\,\bar\xi^{2}+1,\qquad \bar\xi=\Bigl(\xi-\tfrac12\Bigr)\frac{\ell}{\bar\ell}
```

Here $\ell$ is the ligament length and $\bar\ell$ is the mean ligament length. With Jang's profile the ligament is thick at the nodes, and its mid-span area follows Jang's length law $`A_0(\eta)=A_0\,(d_1+d_2\,\eta^{-b})`$ with $\eta=\ell/\bar\ell$. The area $A$ scales as $a$, the moments $I$ and $J$ as $a^2$, and the fiber coordinates as $\sqrt a$.

### Segment kinematics

A segment between vertices $a$ and $b$ is corotational. With rigid node zones, its ends sit at $`\mathbf{x}_{\mathrm{end}}=\mathbf{x}+\mathbf{R}\mathbf{o}`$. The offset $\mathbf{o}$ has length $`r_n=\lambda_n r_{\max}`$ from the vertex, with $`\lambda_n`$ the node-zone factor (written $\lambda$ in the report; the option `node_zone_factor`). The beam frame $\mathbf{E}$ has $`\mathbf{e}_1`$ along the chord, of length $l$. The deformational rotations $`\boldsymbol\phi_a`$ and $`\boldsymbol\phi_b`$ are those of $\mathbf{E}^{\mathsf T}\mathbf{R}\mathbf{T}$ at each end. The six basic deformations are

```math
\mathbf{v}=(u,\ \phi_{b1}-\phi_{a1},\ \phi_{a2},\ \phi_{b2},\ \phi_{a3},\ \phi_{b3}),\qquad u=l-L_0\,(1+\varepsilon_{\mathrm{th}})
```

Here $`L_0`$ is the reference length and $`\varepsilon_{\mathrm{th}}`$ is the thermal strain of the segment. Let $\mathbf{q}=\partial\Psi/\partial\mathbf{v}$ be the basic forces, $\Psi$ the segment's energy and $\mathbf{k}$ the basic tangent. The element force and tangent are then

```math
\mathbf{f}=\sum_k q_k\nabla v_k,\qquad \mathbf{K}=\sum_{k,l}k_{kl}\,\nabla v_k\,\nabla v_l^{\mathsf T}+\sum_k q_k\,\nabla^2 v_k
```

The gradients $`\nabla v_k`$ are Battini and Pacoste's $\mathbf{B}$; they are taken with respect to the twelve end increments.

### Equilibrium

The active unknowns $\mathbf{z}$ are the free vertex degrees of freedom and the free masters. Spins are scaled by a rotation length, so every entry of $\mathbf{z}$ is a length. A master is a platen displacement or a component $`H_{ij}`$ of the macroscopic displacement gradient of a periodic cell, $\mathbf{F}=\mathbf{I}+\mathbf{H}$. In a periodic cell, the image end of a segment with shift $\mathbf{t}$ is at $`\mathbf{x}_b+\mathbf{F}\mathbf{t}`$. Equilibrium is

```math
\mathbf{r}(\mathbf{z},\lambda)=\mathbf{f}_{\mathrm{int}}(\mathbf{z})-\lambda\mathbf{P}=\mathbf{0}
```

where $`\mathbf{f}_{\mathrm{int}}`$ is the assembled internal force, $\mathbf{P}$ the reference load and $\lambda$ the load factor. Under arc-length control, the constraint is Crisfield's cylinder:

```math
\|\Delta\mathbf{z}\|^2+\psi^2\Delta\lambda^2\,\mathbf{P}^{\mathsf T}\mathbf{P}=\Delta s^2
```

with scaling $\psi$ and arc length $\Delta s$. For the periodic cell in uniaxial stress (`"mixed"`), the macroscopic stress is $`\bar{\mathbf{P}}=V^{-1}\sum_i\mathbf{f}_i\otimes\mathbf{X}_i`$, summed over the controlled vertices.

### Heat

The thermal network has a station at every vertex of the centerline network, and a segment along every ligament segment and node zone. The resistance of a segment is $`R_e=\int ds/A`$, computed once from its piecewise-linear area $A(\xi)$ and perimeter $P(\xi)$, along with its volume share $`V_i`$ and surface share $`S_i`$ at each end. With heat capacity $`C_i=\rho c_pV_i`$,

```math
C_i\frac{dT_i}{dt}=-\sum_e q_{e,i}-hS_i(T_i-T_\infty)-\epsilon\sigma_{SB}FS_i(T_i^4-T_{\mathrm{env}}^4)+Q_i,\qquad q_{e,a}=\frac{\Phi(T_a)-\Phi(T_b)}{R_e}
```

Here $`\Phi(T)=\int k\,dT`$ is the Kirchhoff transform. It makes the flux exact for steady conduction along a segment without lateral loss, for any $k(T)$ and $A(s)$. The other symbols are the convection coefficient $h$ and ambient temperature $`T_\infty`$, the emissivity $\epsilon$, the Stefan–Boltzmann constant $`\sigma_{SB}`$, an effective view factor $F$ for open cells, and the environment temperature $`T_{\mathrm{env}}`$. The source $`Q_i`$ is the imposed power plus $\beta$ times the segments' plastic power.

## Rate laws, constitutive laws and parameters

**Elastic segments (`"elastic"`).** This is a flexibility-based element, exact for an elastic nonprismatic beam without span loads. The section forces follow from $\mathbf{q}$: the axial force $N$, the torque $T$ and the moments $`M_k(\xi)=(1-\xi)Q_{ak}-\xi Q_{bk}`$. The flexibility is $`\mathbf{F}=\int_0^{L_0}\mathbf{b}^{\mathsf T}\mathbf{C}_s^{-1}\mathbf{b}\,ds`$, with $\mathbf{b}$ the force-interpolation matrix and $`\mathbf{C}_s`$ the section stiffness. Timoshenko beams add a term $`\int ds/(GA_s)\,L_0^{-2}`$ per plane, with $`A_s`$ the shear area. Then $\mathbf{k}=\mathbf{F}^{-1}$ and $\Psi=\tfrac12\mathbf{v}^{\mathsf T}\mathbf{k}\mathbf{v}$ (`flexibility_stiffness`).

**Fiber sections (`"fiber_section"`).** This is a displacement-based Euler–Bernoulli element with fiber sections at Gauss points; the default is 3 Gauss sections per segment. The section is a circle, an ellipse, a Reuleaux triangle or a three-cusp hypocycloid, meshed by Delaunay triangles. The triangle centroids are the fibers $i$, at $`(y_i,z_i)`$ with areas $`A_i`$ (`geometry/representations/ligament_sections.py`); the shear coefficients follow Dong, Alpdogan and Taciroglu. The section strains are $`\varepsilon_0=u/L_0`$, $`\kappa_1=(\phi_{b1}-\phi_{a1})/L_0`$ and $`\kappa_2=-\bigl((6\xi-4)\phi_{a2}+(6\xi-2)\phi_{b2}\bigr)/L_0`$, with $`\kappa_3`$ formed the same way. The strains at fiber $i$ are

```math
\varepsilon_i=\varepsilon_0-z_i\kappa_2+y_i\kappa_3,\qquad \gamma_{xy,i}=-c\,z_i\kappa_1,\qquad \gamma_{xz,i}=c\,y_i\kappa_1
```

where $`c=\sqrt{J/I_p}`$, so that the section has the Saint-Venant stiffness $GJ$. The resultants are $`N=\sum\sigma_iA_i`$, $`T=c\sum(y_i\tau_{xz,i}-z_i\tau_{xy,i})A_i`$, $`M_2=-\sum z_i\sigma_iA_i`$ and $`M_3=\sum y_i\sigma_iA_i`$.

**The fiber law.** Each fiber carries J2 plasticity in the three-component subspace $`\boldsymbol\sigma=(\sigma,\tau_{xy},\tau_{xz})`$, with $`\boldsymbol\sigma=\mathbf{D}(\mathbf{e}-\mathbf{e}_p)`$ and $\mathbf{D}=\mathrm{diag}(E,G,G)$. Let $\mathbf{P}=\mathrm{diag}(1,3,3)$ (a matrix, distinct from the reference load above) and $\mathbf{a}=\boldsymbol\sigma-\boldsymbol\beta$. Then

```math
f=\sqrt{\mathbf{a}^{\mathsf T}\mathbf{P}\mathbf{a}}-\bigl(\sigma_y+R(p)\bigr)\le0,\qquad \dot{\mathbf{e}}_p=\dot\lambda\,\mathbf{n},\quad \mathbf{n}=\frac{\mathbf{P}\mathbf{a}}{\sqrt{\mathbf{a}^{\mathsf T}\mathbf{P}\mathbf{a}}},\qquad \dot{\boldsymbol\beta}=C\,\mathbf{P}^{-1}\mathbf{n}\,\dot\lambda-\gamma\,\boldsymbol\beta\,\dot\lambda
```

Here $`\sigma_y`$ is the yield stress and $\dot\lambda$ the plastic multiplier. The isotropic hardening $R(p)$ is none, linear ($Hp$) or Voce ($Q(1-e^{-bp})$). The backstress is Armstrong–Frederick, with kinematic modulus $C$ and recovery $\gamma$. On a monotonic uniaxial path, the integrated law reproduces $`\sigma(p)=\sigma_y+R(p)+(C/\gamma)(1-e^{-\gamma p})`$ to round-off. Following Harb et al., a ligament's first yield is marked when 5 % of the fibers of a section have yielded.

**Resultant plasticity (`"resultant_plasticity"`).** The fibers are replaced by a convex yield surface in $`(N,T,M_2,M_3)`$. The surface is fitted once per section from its fully plastic states, with normal flow and resultant hardening (El-Tawil and Deierlein; `fit_resultant_surface`). The report gives it as about ten times cheaper than the fiber law.

**Ductile damage.** Each fiber accumulates $`D=\int dp/\varepsilon_f(\eta,T)`$, where $`\eta=\sigma_m/\sigma_{eq}`$ is the stress triaxiality of its three-component state. The fracture strain $`\varepsilon_f`$ is Johnson–Cook's, quasi-static, or Bao and Wierzbicki's locus:

```math
\varepsilon_f=(d_1+d_2\,e^{d_3\eta})(1+d_5T^*),\qquad T^*=\frac{T-T_r}{T_m-T_r}\in[0,1]
```

with $`T_r`$ the reference temperature and $`T_m`$ the melting temperature. At $D=1$ the fiber softens: its stress is scaled by $1-\omega$, with $`\omega=(p-p_d)/\Delta p_f\in[0,1]`$ and $`p_d`$ the value of $p$ at $D=1$. The softening strain is set by a fracture energy per unit area $`G_f`$ and the element length $`l_e`$ (Hillerborg):

```math
\Delta p_f=\frac{2}{\sigma_d}\Bigl(\frac{G_f}{l_e}-\frac{\sigma_d^2}{2E}\Bigr)
```

where $`\sigma_d`$ is the stress at the onset. The report derives this by setting the energy dissipated per unit volume after the onset, $`\sigma_d\Delta p_f/2+\sigma_d^2/(2E)`$, equal to $`G_f/l_e`$. A localized section then dissipates $`G_fA`$ whatever the number of segments.

**Brittle ligaments and nodes.** A brittle segment breaks when

```math
u=\frac{\max(N,0)}{N_c}+\max_{\text{ends}}\sqrt{\Bigl(\frac{M_2}{M_{2c}}\Bigr)^2+\Bigl(\frac{M_3}{M_{3c}}\Bigr)^2}\ \ge1
```

Here $u$ is the utilization (not the axial deformation), and the capacities $`N_c`$, $`M_{2c}`$ and $`M_{3c}`$ are Weibull capacities scaled by $`(V/V_0)^{-1/m}`$, as in the woven model. The stress of a node is $`\sigma_{\mathrm{node}}=|N|/A_n+\sqrt{M_2^2+M_3^2}/S_n`$ at the end of each incident segment. At its strength the node cracks, and its zone's stiffness is scaled by a crack factor. At its separation strength the node splits. The crack plane is normal to the largest end force; the incident ends are grouped by the side their chord leaves on, and the second group gets a copy of the vertex.

**Thermal laws and coupling.** The convection coefficient $h$ is either given or taken from Zukauskas's correlation for a cylinder in crossflow. The Taylor–Quinney fraction is $\beta=0.9$ by default (Taylor and Quinney; option `THERMAL.taylor_quinney`). In the staggered coupling (`solvers/deterministic/nonlinear/ligament_network/thermomechanical_coupling.py`, in the model's `model/` until 1.6.6), the temperatures set four things in every segment: the thermal strain $`\alpha(T-T_0)`$, uniform over the segment at its Simpson mean; the Johnson–Cook temperature; and factors on $E$, $`\sigma_y`$ and the hardening.

**Parameter values.** The materials tables are in `parameters/`. Each row has a value, a unit, a range, a source and a basis (`measured`, `derived` or `assumed`):

| Table | Basis of the rows |
|---|---|
| `aluminum_open_cell_foam_harb_2013.json` | $E=72$ GPa, $\nu=0.33$, $`\sigma_y=103`$ MPa and the 5 % first-yield fiber fraction from Harb et al. 2013, Section 4.1; hardening 0 (assumed perfectly plastic); thermal rows assumed |
| `polyurethane_open_cell_foam_harb_2013.json` | $E=69$ MPa, $\nu=0.49$, $`\sigma_y=60`$ MPa from Harb et al. 2013, Section 4.2; the rest assumed |
| `ti6al4v_slm.json` | $E$, $`\sigma_y`$, $`\sigma_u`$ and elongation from Vrancken et al. 2012 (as-built SLM); linear hardening derived from them; the rest assumed. `APPLICATION.md` notes that these values were entered without the article at hand |
| `stainless_steel_316l_slm.json`, `alsi10mg_slm.json` | every row assumed (handbook values or commonly reported ranges), to be fixed at stage L3 |

The defaults of the failure options in `physics.yaml` are $`d_1=0.3`$, $`d_2=d_3=0`$ and $`G_f=10^4`$ J m$^{-2}$, with damage off by default. The calibrated node-zone factors of the V7 comparison are 0.62 for BCC and 0.47 for the octet; the option's default is 1.0. Sources for $`d_5`$, $`T_m`$, the Weibull modulus $m$ and the node strengths of the printed alloys are not documented.

## Numerical formulation

- **Forces and tangents.** The basic deformations are computed as forward-mode hyper-dual numbers of the twelve end increments, so the gradients and Hessians of the kinematics are exact. The hyper-dual type is in `solvers/deterministic/nonlinear/network_equilibrium/hyper_dual.hpp`; the beam is in `corotational_beam.hpp`, promoted from the woven model in 0.4.24; the kernels are in `solvers/deterministic/nonlinear/ligament_network/ligament_kernels.hpp`.
- **Return mapping.** The fiber law is integrated by closest-point projection, with backward Euler for the flow and the exact exponential integral of the backstress at the step's flow direction. The algorithmic tangent is exact, by the implicit function theorem on the residual (`fiber_plasticity.hpp`, `fiber_response`). Damage is in `ligament_damage.hpp` (`damaged_fiber`).
- **Equilibrium solve.** Each increment is solved by Newton on the manifold of rotations, with Levenberg shifts and an Armijo line search (`newton_equilibrium.hpp`, `solve_on_manifold`). The merit of the line search is the path integral of the residual by the trapezoid rule, because the stored energy of a plastic network is not its incremental potential. Internal variables are committed only at convergence.
- **Load control.** The load is applied by displacement control, load control, or Crisfield's cylindrical arc length (`arc_length.hpp`). The boundary conditions are rigid platens (bonded or frictional), a periodic cell, or a periodic cell in uniaxial stress.
- **Events at frozen load.** After an increment converges, every segment and vertex is checked. The elements whose utilization reaches 1 change state together, the network is solved again at the same $\lambda$, and the check repeats until no element reaches 1. That sequence is one avalanche, recorded with its size, its events and the load drop. An increment is halved when a solve fails or an avalanche exceeds a set size (`lattice_march.hpp`, `LatticeMarch`; Python driver `model/lattice_march.py`). After a node splits, the degrees and connected components are recounted, and a piece cut loose is reported and held.
- **Buckling.** Buckling is not a separate law. It comes from the kinematics, with at least four segments per ligament (the default $`n_e`$ is 4) and the imperfections of the geometry.
- **Step size.** A perfectly plastic network needs small load steps: an increment that crosses many yield events at once can land on another equilibrium branch. This is why the Kelvin case of L7.1 runs in 240 steps.
- **Thermal network.** The thermal network is in `solvers/linear_algebra/thermal_network/thermal_network.hpp` (module `thermal_network_kernels`). It steps by implicit Euler or BDF2, with a Newton solve per step. Every conduction flux enters two stations with opposite signs, so the stored energy changes only by the boundary terms, and the march reports the balance.
- **Coupling modes.** The coupling is `"staggered"` (one thermal step over the time of each mechanical increment, with feedback of the plastic heat and of broken conduction), `"uncoupled"` (the thermal transient first) or `"none"`. A monolithic mode is not built.
- **Geometry from an STL file.** `extract_centerlines` (`geometry/generators/lattice/centerline_extraction.py`) voxelizes the solid at spacing $`h\le d_{\min}/8`$ by the generalized winding number, where $`d_{\min}`$ is the smallest strut diameter. It then takes the exact Euclidean distance transform, thins the voxels by Lee, Kashyap and Chu's algorithm, and builds the graph. Spurs shorter than 1.5 local radii are pruned.
- **Generated lattices.** Generated lattices (`geometry/generators/lattice/lattice_generator.py`) are put in a canonical order (`canonical_topology`, since 0.4.35).
- **The deformed solid.** The solid is meshed by marching cubes on a smooth minimum of the capsule and ball distance fields, or built as a Gmsh Open CASCADE union. Each surface vertex moves with its ligament station:

```math
\mathbf{p}'=(1-w)\bigl(\mathbf{x}_a+\mathbf{Q}_a(\mathbf{p}-\mathbf{X}_a)\bigr)+w\bigl(\mathbf{x}_b+\mathbf{Q}_b(\mathbf{p}-\mathbf{X}_b)\bigr)
```

Here $w$ is a smoothstep weight along the arc and $\mathbf{Q}$ the rigid motions of the chain points. Near nodes the blend uses dual quaternions (`geometry/representations/lattice_deformation.py`, `deform_surface`).

## Verification

The tests and locked references are in `validation/tests/networks/printed_lattice_ligament_network/` (references in `reference/`). The references are locked on macOS arm64. On Linux and Windows, the tests use the bounds of `lock_platform.py` for marching-cubes counts, the CAD volume of L8.4, fitted verdicts and V10's shifts.

| Test | What it checks | Reference |
|---|---|---|
| `test_lattice_generator.py` | coordination numbers per cell type (exact); solid volume within 0.01 % of a voxel count; periodicity; the same seed bit for bit | `lattice_generator_cases.json` |
| `test_centerline_extraction.py` | V10: STL round trip of ten cell types, isomorphic graphs, vertices within $0.46h$, radii within $0.41h$ mean and $1.35h$ max | `centerline_round_trip.json` |
| `test_ligament_sections.py` | $A$, $I$ and $J$ of circle, ellipse and Reuleaux sections against closed forms, $10^{-4}$ at 2000 fibers | `ligament_section_cases.json` |
| `test_ligament_kernels.py` | L4.1 to L4.6: force and tangent against central differences ($10^{-7}$), rigid motions, cantilever $PL^3/3EI$, elastica (Bisshopp and Drucker), twist $TL/GJ$, nonprismatic flexibility | `ligament_kernel_cases.json` |
| `test_ligament_plasticity.py` | L5: return mapping and its tangent; first yield; energy partition | `ligament_kernel_cases.json` |
| `test_ligament_failure.py` | L6.1: the dissipated energy over $`G_fA`$, 0.985 to 0.996 for $`n_e=2`$ to 16; L6.2: the brittle rule; L6.3: valid network after a node split | `lattice_march_cases.json` |
| `test_lattice_march.py` | L7.1: BCC and Kelvin compressed past the peak, no unconverged increment; L7.2: arc length against displacement control ($7\times10^{-11}$ of the peak); L7.3: replay bit for bit | `lattice_march_cases.json` |
| `test_analytic_validation.py` | V1 to V6 and V11: strut tension ($3.2\times10^{-13}$), limit moments, Euler buckling, simple cubic, octet and Kelvin scaling laws, discretization convergence | `analytic_strut_validation.json`, `analytic_lattice_scaling.json`, `analytic_discretization_convergence.json` |
| `test_thermal_network.py`, `test_thermomechanical_coupling.py` | L10: fin (order 2.01; met for $mL\le0.35$, short at $mL=1$); simple cubic conductivity $`k^*/k_s=\rho^*/3`$; $N=-EA\alpha\Delta T$ ($4.5\times10^{-13}$); thermal buckling within 0.32 % at 32 segments; coupling off equal to the uncoupled run, bit for bit; adiabatic energy conservation ($4.2\times10^{-16}$) | `thermal_network_cases.json`, `thermomechanical_coupling_cases.json` |
| `test_lattice_rendering.py` | L8: zero load and rigid motion of the solid; VTKHDF round trip; implicit against CAD solid | `lattice_rendering_cases.json` |
| `test_continuum_comparison.py`, `test_continuum_solid.py` | V7: the network against a continuum J2 solid on MFEM (`solvers/deterministic/pde/elastoplastic/`); stiffness met, the offset stress short for BCC at $`\rho^*=0.20`$ and for the octet | `continuum_comparison.json`, `continuum_solid_cantilever.json` |
| `test_harb_2013_replication.py` | V9: the replication of Harb et al. 2013; V9.3 met, V9.4 and V9.5 met only in a weak reading, V9.1 and V9.2 (energy partition) short | `harb_2013_replication.json` |
| `test_printed_lattice_literature.py` | V8: no case run, no sourced value | `printed_lattice_literature.json` |
| `test_model_skeleton.py`, `test_simulation_driver.py` | the model files, the materials tables, and the driver's reference run | `material_values.json` |

The full acceptance tables, with criteria and measured values, are in `APPLICATION.md` and in `docs/Papers/printed_lattice_ligament_network/report_verification.tex`.

## Assumptions and limits

- **Kinematics.** The kinematics are corotational, with small strains in the element frame. This suits metals, which yield before geometric nonlinearity matters. Geometrically exact beams, needed for polymer lattices, are not built. The fiber and resultant laws are Euler–Bernoulli.
- **Collapse loads.** A displacement-based plastic segment has a linear curvature, so it overestimates a collapse load at first order in $`1/n_e`$ (9 % at four segments).
- **Energy partition.** The corotational tangent has no axial–bending coupling in the element frame. This is the likely reason V9.1 and V9.2 are short.
- **No contact.** There is no contact (stage L7b, decision D4). Compression stops before densification, and broken halves pass through one another.
- **Materials tables.** Most alloy rows and every thermal row are assumed. The tables have no temperature dependence of $E$, $`\sigma_y`$ or the hardening, and the driver's slopes default to 0. Node strengths do not follow the temperature.
- **Coupling.** The coupling is staggered: the plastic heat of an increment enters the next thermal step, which is first order in the time step. The thermal strain is uniform over a segment.
- **Homogenized modulus.** The homogenized modulus is the secant of the first increment. It is elastic only if that increment stays below first yield.
- **Not yet done.** The as-built corrections (L3) and the validation against measured printed lattices (V8) are not done. Absolute stresses of printed lattices are not validated.

## References

1. R. Harb, E. Taciroglu, N. M. Ghoniem, Partitioning of elastic energy in open-cell foams under finite deformations, Acta Mater. 61 (2013) 1454–1468. doi:10.1016/j.actamat.2012.11.022
2. W.-Y. Jang, A. M. Kraynik, S. Kyriakides, On the microstructure of open-cell foams and its effect on elastic properties, Int. J. Solids Struct. 45 (2008) 1845–1875. doi:10.1016/j.ijsolstr.2007.10.008
3. H. X. Zhu, J. R. Hobdell, A. H. Windle, Effects of cell irregularity on the elastic properties of 2D Voronoi honeycombs, J. Mech. Phys. Solids 49 (2001) 857–870. doi:10.1016/S0022-5096(00)00046-6
4. M. A. Crisfield, Non-linear Finite Element Analysis of Solids and Structures, Vol. 2: Advanced Topics, Wiley, 1997, ISBN 0-471-95649-X.
5. J.-M. Battini, C. Pacoste, Co-rotational beam elements with warping effects in instability problems, Comput. Methods Appl. Mech. Eng. 191 (2002) 1755–1789. doi:10.1016/S0045-7825(01)00352-8
6. E. Spacone, F. C. Filippou, F. F. Taucer, Fibre beam–column model for non-linear analysis of R/C frames: Part I. Formulation, Earthquake Eng. Struct. Dyn. 25 (1996) 711–725. doi:10.1002/(SICI)1096-9845(199607)25:7<711::AID-EQE576>3.0.CO;2-9
7. S. B. Dong, C. Alpdogan, E. Taciroglu, Much ado about shear correction factors in Timoshenko beam theory, Int. J. Solids Struct. 47 (2010) 1651–1665. doi:10.1016/j.ijsolstr.2010.02.018
8. C. O. Frederick, P. J. Armstrong, A mathematical representation of the multiaxial Bauschinger effect, Mater. High Temp. 24 (2007) 1–26. doi:10.3184/096034007X207589
9. J. C. Simo, T. J. R. Hughes, Computational Inelasticity, Springer, 1998. doi:10.1007/b98904
10. S. El-Tawil, G. G. Deierlein, Stress-resultant plasticity for frame structures, J. Eng. Mech. 124 (1998) 1360–1370. doi:10.1061/(ASCE)0733-9399(1998)124:12(1360)
11. G. R. Johnson, W. H. Cook, Fracture characteristics of three metals subjected to various strains, strain rates, temperatures and pressures, Eng. Fract. Mech. 21 (1985) 31–48. doi:10.1016/0013-7944(85)90052-9
12. Y. Bao, T. Wierzbicki, On fracture locus in the equivalent strain and stress triaxiality space, Int. J. Mech. Sci. 46 (2004) 81–98. doi:10.1016/j.ijmecsci.2004.02.006
13. A. Hillerborg, M. Modéer, P.-E. Petersson, Analysis of crack formation and crack growth in concrete by means of fracture mechanics and finite elements, Cem. Concr. Res. 6 (1976) 773–781. doi:10.1016/0008-8846(76)90007-7
14. E. Riks, An incremental approach to the solution of snapping and buckling problems, Int. J. Solids Struct. 15 (1979) 529–551. doi:10.1016/0020-7683(79)90081-7
15. M. A. Crisfield, A fast incremental/iterative solution procedure that handles "snap-through", Comput. Struct. 13 (1981) 55–62. doi:10.1016/0045-7949(81)90108-5
16. A. Jacobson, L. Kavan, O. Sorkine-Hornung, Robust inside-outside segmentation using generalized winding numbers, ACM Trans. Graph. 32(4) (2013) 33. doi:10.1145/2461912.2461916
17. T. C. Lee, R. L. Kashyap, C. N. Chu, Building skeleton models via 3-D medial surface/axis thinning algorithms, CVGIP: Graph. Models Image Process. 56 (1994) 462–478. doi:10.1006/cgip.1994.1042
18. W. E. Lorensen, H. E. Cline, Marching cubes: a high resolution 3D surface construction algorithm, ACM SIGGRAPH Comput. Graph. 21(4) (1987) 163–169. doi:10.1145/37402.37422
19. L. Kavan, S. Collins, J. Žára, C. O'Sullivan, Geometric skinning with approximate dual quaternion blending, ACM Trans. Graph. 27(4) (2008) 105. doi:10.1145/1409625.1409627
20. F. P. Incropera, D. P. DeWitt, T. L. Bergman, A. S. Lavine, Fundamentals of Heat and Mass Transfer, 6th ed., Wiley, 2007, ISBN 978-0-471-45728-2.
21. A. Žukauskas, Heat transfer from tubes in crossflow, Adv. Heat Transf. 8 (1972) 93–160. doi:10.1016/S0065-2717(08)70038-8
22. C. Y. Zhao, T. J. Lu, H. P. Hodson, Thermal radiation in ultralight metal foams with open cells, Int. J. Heat Mass Transf. 47 (2004) 2927–2939. doi:10.1016/j.ijheatmasstransfer.2004.03.006
23. G. I. Taylor, H. Quinney, The latent energy remaining in a metal after cold working, Proc. R. Soc. Lond. A 143 (1934) 307–326. doi:10.1098/rspa.1934.0004
24. L. J. Gibson, M. F. Ashby, Cellular Solids: Structure and Properties, 2nd ed., Cambridge University Press, 1997. doi:10.1017/CBO9781139878326
25. V. S. Deshpande, N. A. Fleck, M. F. Ashby, Effective properties of the octet-truss lattice material, J. Mech. Phys. Solids 49 (2001) 1747–1769. doi:10.1016/S0022-5096(01)00010-2
26. H. X. Zhu, J. F. Knott, N. J. Mills, Analysis of the elastic properties of open-cell foams with tetrakaidecahedral cells, J. Mech. Phys. Solids 45 (1997) 319–343. doi:10.1016/S0022-5096(96)00090-7
27. T. J. Lu, H. A. Stone, M. F. Ashby, Heat transfer in open-cell metal foams, Acta Mater. 46 (1998) 3619–3635. doi:10.1016/S1359-6454(98)00031-7

The full list, with the printed-lattice literature for V8, is in `docs/Papers/printed_lattice_ligament_network/report_references.tex`.

Related: [Woven composite damage network](Woven-Composite-Damage-Network.md), [Event-driven march](Event-Driven-March.md), [Conservation laws](Conservation-Laws.md).
