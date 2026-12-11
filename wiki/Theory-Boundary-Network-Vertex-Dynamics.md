# Boundary-network vertex dynamics: theory

The model describes a polycrystal as a network of grain boundaries that migrate under their own line tension (curvature-driven grain growth), optionally with misorientation-dependent boundary energy and mobility, a finite triple-junction mobility, second-phase particles that pin the boundaries, and a stored-energy pressure. It is two-dimensional, in a periodic cell or a box; a three-dimensional network of triangulated sheets was added in stage 6 without the topological transitions a random 3D network needs. Stage 0 of the same model also holds the mean-field grain-size laws. The model's page is [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md); the code is `material_models/networks/polycrystal_boundary_network_vertex_dynamics/`, with the march in `solvers/deterministic/event_driven/vertex_march/` (2D) and `solvers/deterministic/event_driven/surface_march/` (3D).

## State and variables

| Symbol | Meaning |
|---|---|
| $`\mathbf r_i`$ | position of vertex $i$: the continuous state |
| $`s=(t_s,h_s)`$ | a straight segment from tail vertex $`t_s`$ to head vertex $`h_s`$ |
| $`\ell_s`$, $`r_s`$ | the integer labels of the grains on the left and on the right of segment $s$ |
| $L$ | the cycle matrix (segment by grain): $`L_{sg}=+1`$ if $`g=\ell_s`$, $-1$ if $`g=r_s`$ |
| $D$ | the incidence (vertex by segment): $-1$ at the tail, $+1$ at the head |
| $`l_s`$, $`\mathbf n_s`$, $`\mathbf t_{s,i}`$ | length of segment $s$, its unit normal, and the unit vector from vertex $i$ along $s$ |
| $`\theta_g`$, $`c_g`$ | the orientation of grain $g$ (a rotation about the normal of the plane) and its class (stage 2) |
| particle | a disk of radius $r$ at a fixed center, free or holding one vertex (stage 2) |
| $`e_s(g)`$ | stored energy of grain $g$ in units of $\gamma/L$ (stage 5) |

A vertex of degree 2 is *virtual*: it discretizes a curved boundary. A vertex of degree 3 is a triple junction. Fixed vertices (the pinned ends of a test) do not move. The topology is integer data, and every grain is a closed cycle of segments:

```math
D\,L=0
```

at every vertex that is not fixed. This is the engine's `EmbeddedNetwork` with cycles as grains. The conserved quantities are the total area of a periodic cell (to round-off) and the closure $DL=0$ (in integers).

## Governing equations

Every method of the class moves a boundary along its normal at

```math
v_n=M\,\bigl(\gamma K+\Delta e_s-P_Z\bigr)
```

with $M$ the boundary mobility (velocity per pressure), $\gamma$ the boundary energy, $K$ the curvature (of the line in 2D, the sum of the principal curvatures in 3D), $`\Delta e_s`$ the difference of stored energy across the boundary, positive toward the more deformed side, and $`P_Z`$ a pinning pressure. In the vertex model $`P_Z`$ is never imposed: pinning comes from particles as local obstacles.

**Energy and force.** The energy of the network is $`E=\sum_s\gamma_s l_s`$. Its negative gradient at vertex $i$ is the sum of the line tensions of the segments that meet there:

```math
\mathbf f_i=\sum_{s\ni i}\gamma_s\,\mathbf t_{s,i}
```

**Dissipation and drag.** The dissipation of Kawasaki, Nagai and Nakashima integrates $`v_n^2/(2M)`$ along each segment, with $`v_n`$ linear between the ends. Lumped onto the vertices, it gives each vertex the drag of the half segments next to it, and only motion normal to a segment dissipates:

```math
\mathbf D_i=\sum_{s\ni i}\frac{l_s}{2M_s}\,\mathbf n_s\mathbf n_s^{\mathsf T},\qquad \mathbf D_i\,\mathbf v_i=\mathbf f_i
```

At a virtual vertex the two normals are nearly equal and $`\mathbf D_i`$ is nearly singular in the tangential direction, so the isotropic scalar form is used:

```math
\zeta_i=\sum_{s\ni i}\frac{l_s}{2M_s},\qquad \mathbf v_i=\frac{\mathbf f_i}{\zeta_i}
```

For two segments that turn by $\varphi$, $`\lvert\mathbf f_i\rvert=2\gamma\sin(\varphi/2)`$ and $`v_i=M\gamma\,2\sin(\varphi/2)/\bigl((l_1+l_2)/2\bigr)`$, the discrete $M\gamma\kappa$; on a regular $N$-gon of circumradius $R$ it is $M\gamma/R$ exactly, for every $N$.

At a triple junction $j$ the tensor is solved (option `junction_drag="normal_projected"`, the default), with a finite triple-junction mobility $`M_{tj}`$ in series:

```math
\bigl(\mathbf D_j+M_{tj}^{-1}\mathbf I\bigr)\,\mathbf v_j=\mathbf f_j
```

$`M_{tj}^{-1}=0`$ by default (infinitely mobile junctions). If the smallest eigenvalue of $`\mathbf D_j`$ falls below 1 % of the mean (nearly collinear arms), the solver falls back to the isotropic drag. The option `"isotropic"` uses the scalar drag at junctions too. The stage-1 report explains why the projection matters: with the isotropic drag the junction angles depart from $120^\circ$ by $O(h)$ and the von Neumann–Mullins rate converges only at first order in the segment length $h$; with the projected drag it converges at second order.

**Stored-energy pressure (stage 5).** A segment between grains $L$ (left) and $R$ (right) carries the pressure $`p_s=e_s(R)-e_s(L)`$, a force $`p_sl_s`$ along its normal lumped half to each end vertex, so that $v=M(\gamma\kappa+p)$ and a flat boundary moves at $v=Mp$.

**Exact consequences used as benchmarks.** With isotropic $\gamma$ and $M$ and no stored energy or pinning:

```math
R^2=R_0^2-2(d-1)\,M\gamma\,t,\qquad \frac{dA}{dt}=\frac{\pi}{3}\,M\gamma\,(n-6)
```

the shrinking circle ($d=2$) or sphere ($d=3$), and the von Neumann–Mullins rate of an $n$-sided 2D grain with junctions at $120^\circ$. In 3D a grain changes its volume by the MacPherson–Srolovitz relation

```math
\frac{dV}{dt}=-2\pi M\gamma\Bigl(\mathcal L-\frac{\mathcal E}{6}\Bigr),\qquad \mathcal L=\frac{1}{2\pi}\sum_i e_i\alpha_i
```

with $\mathcal L$ the mean width, $\mathcal E$ the total length of the grain's triple lines, and the sum over the edges of a piecewise-flat surface of length $`e_i`$ and exterior dihedral angle $`\alpha_i`$. Triple lines are at $120^\circ$ and quadruple points at $\arccos(-1/3)=109.47^\circ$.

**Results derived in the stage-2 report.** At rest the three tensions of a junction close a triangle, so the dihedral angle $`\varphi_i`$ opposite boundary $i$ obeys Young's law

```math
\cos\varphi_i=\frac{\gamma_i^2-\gamma_j^2-\gamma_k^2}{2\gamma_j\gamma_k}
```

and a junction with three fixed ends rests at the weighted Fermat point. A grain $a$ of $n$ sides whose boundaries all have energy $g\gamma$ and mobility $fM$, among grains of energy $\gamma$, has the interior angle $\varphi(g)=2\arccos\bigl(1/(2g)\bigr)$ for $`g\gt \tfrac12`$, and changes its area at

```math
\frac{dA_a}{dt}=-fgM\gamma\,\bigl[2\pi-n\bigl(\pi-\varphi(g)\bigr)\bigr],\qquad n_c(g)=\frac{2\pi}{\pi-\varphi(g)}
```

so it grows when $`n\gt n_c(g)`$. For $g\le\tfrac12$ no junction equilibrium exists and the grain wets the matrix boundaries. For the "star grain" (a regular $n$-gon whose corners are triple junctions joined to fixed ends by radial arms), the junction-limited rate is $`dR/dt=-M_j\gamma\bigl(2\sin(\pi/n)-1\bigr)`$, and the boundary- and junction-limited asymptotes cross at

```math
\Lambda^*=\frac{(\pi/3)(6-n)}{2c_n\bigl(2\sin(\pi/n)-1\bigr)},\qquad c_n=\frac n2\sin\frac{2\pi}{n},\qquad \Lambda=\frac{M_jR}{M}
```

($`\Lambda^*=1.652`$, 1.264, 1.254 for $n=3,4,5$). Zener's argument written in two dimensions gives $`R_{\lim}=\pi r/(4f\sin\Phi_c)`$ for disks of radius $r$ and area fraction $f$ with release angle $`\Phi_c`$.

**Three-dimensional network (stage 6).** Every face of an engine two-complex (`aimms/engine/network/two_complex.py`, boundary operators $`\partial_1`$, $`\partial_2`$, $`\partial_3`$ with $`\partial_1\partial_2=0`$ and $`\partial_2\partial_3=0`$) becomes a sheet of triangles. The force on a node is the area gradient and the drag is lumped:

```math
\mathbf F_i=-\gamma\sum_t\nabla_iA_t,\qquad \nabla_aA=\tfrac12\,\hat{\mathbf n}\times(\mathbf x_c-\mathbf x_b),\qquad w_i=\tfrac13\sum_tA_t,\qquad \mathbf v_i=\frac{M\mathbf F_i}{w_i}
```

Inside a sheet this is the cotangent Laplacian over the barycentric area, the discrete $M\gamma K\hat{\mathbf n}$. A face node keeps only its normal motion, and a line node only its motion normal to the line.

## Rate laws, constitutive laws and parameters

**Misorientation (stage 2).** Each grain carries a tilt orientation $`\theta_g`$. With a rotation period $P$ ($90^\circ$ for the four-fold $`[001]`$ axis of a cubic crystal, $60^\circ$ for the hexagonal $c$ axis),

```math
d=\lvert\theta_i-\theta_j\rvert \bmod P,\qquad \Delta\theta_{ij}=\min(d,\,P-d)\in[0,P/2]
```

Each segment between grains $i$ and $j$ then carries

```math
\gamma_s=\gamma\,e(\Delta\theta_{ij})\,E_{c_ic_j},\qquad M_s=M\,m(\Delta\theta_{ij})\,B_{c_ic_j}
```

with $\gamma$, $M$ the high-angle values and $E$, $B$ symmetric tables of factors over the grain classes (one class with factor 1 by default). The laws come from the class vocabulary (`vocabulary/grain_boundary_laws.py`):

```math
\begin{gathered}
e=\begin{cases}u(1-\ln u), & u=\Delta\theta/\theta_m\lt 1\\ 1, & u\ge 1\end{cases}\qquad\text{(Read–Shockley)}, \\
m=1-\exp\bigl[-B(\Delta\theta/\theta_c)^{\eta}\bigr]\qquad\text{(Humphreys)}
\end{gathered}
```

The temperature enters through the Arrhenius factor $`M=M_0\exp(-Q_m/k_BT)`$. Floors on $e$ and $m$ (`energy_floor`, `mobility_floor`) keep every boundary finite; a vanishing $`\gamma_s`$ or $`M_s`$ is refused. The energy depends on the two grains only, not on the inclination, so the Herring torque is zero and the junction angles follow from force balance alone.

**Particles (stage 2).** A particle catches the first segment that reaches its disk (the segment is split at the point nearest the center and the new vertex pinned) and releases the vertex when

```math
\lvert\mathbf f\rvert\gt F_c=2\bar\gamma\sin\Phi_c
```

with $\bar\gamma$ the mean energy of the vertex's segments: the unpinning condition of Weygand, Bréchet and Lépinoux. A particle holds at most one vertex; a released particle catches nothing until no segment is within $r$; a T1 or T2 of a pinned vertex frees the particle at once.

**Parameter values.** No material is represented. Benchmark units are used throughout:

| Parameter | Value | Source (as given in the parameter files) |
|---|---|---|
| $\gamma$, $M$ | 1, 1 | benchmark unit (`parameters/benchmark_units.json`) |
| $\alpha$ (Burke–Turnbull, Hillert) | 0.5 | Part I of the plan, Eq. th_hillert, as used by Fadaei Chatroudi et al. (2024) |
| $f$, $r$ (Zener network) | 0.1, 1 | benchmark values |
| $`\gamma_m`$, $`M_0`$ | 1, 1 | benchmark unit (`parameters/misorientation_benchmark.json`) |
| $`\theta_m`$ | $15^\circ$ | Part I, Eq. th_rs |
| $B$, $\eta$, $`\theta_c`$ | 5, 4, $15^\circ$ | Part I, Eq. th_mtheta (Després et al. 2020) |
| $`Q_m`$ | 0 eV | benchmark value, so $M$ does not depend on temperature |
| energy and mobility floors | 0.05 in the anisotropic studies and lock (driver default); 0 elsewhere | choice of stage 2 |
| release angle $`\Phi_c`$ | $60^\circ$ (30, 45, $75^\circ$ in one series) | choice of the V2.3 study |

Lengths are in units with a mean initial grain area of 1 (or in grain spacings, or the star grain's circumradius), and time in length$^2/(M\gamma)$.

**Mean-field laws (stage 0).** `model/mean_field_grain_growth.py` declares three laws as engine networks (MF–DET) with a population `grains`:

- Burke–Turnbull: $d\langle R\rangle/dt=\alpha(d-1)M\gamma/\langle R\rangle$, so $`\langle R\rangle^2-R_0^2=2(d-1)\alpha M\gamma t`$; grains leave by an outflow with kernel $\alpha(d-1)M\gamma$ and rate law $dN/R^2$.
- Hillert: size classes $`R_k=(k+\tfrac12)\Delta R`$ are states; growth and shrinkage are conversions with kernel $\alpha M\gamma/\Delta R$ and upwind laws $`N_k\max(1/R_{cr}-1/R_{k+1/2},0)`$ and $`N_{k+1}\max(1/R_{k+1/2}-1/R_{cr},0)`$, with $`R_{cr}=\sum NR^{d-1}/\sum NR^{d-2}`$ read from the whole family.
- Zener: $`d\langle R\rangle/dt=M\bigl(\alpha(d-1)\gamma/\langle R\rangle-P_Z\bigr)`$ with $`P_Z=3f\gamma/(2r)`$, so $`\langle R\rangle\to R_{\lim}=2\alpha(d-1)r/(3f)`$.

## Numerical formulation

**Formulation.** PT–DET for the vertex march (stages 1, 2, 5, 6); MF–DET for the stage-0 laws, integrated by the engine. The C++ physics kernels are in `model/` (`boundary_network.*`, `vertex_velocity.*`, `boundary_properties.*`, `particle_pinning.*`, `boundary_area_velocity.h`), exposed by the pybind11 module `vertex_dynamics_kernels` (`model/vertex_dynamics_bindings.cpp`), built by the compiled-solver bridge or by `AIMMS_BUILD_VERTEX_DYNAMICS`.

**Adaptive Heun march** (`solvers/deterministic/event_driven/vertex_march/vertex_march.cpp`). The engine's `AdaptiveHeun` is Python and cannot be called from the C++ march, so the same scheme is written there:

```math
\mathbf r^*=\mathbf r+\Delta t\,\mathbf v(\mathbf r),\qquad \mathbf r\leftarrow\mathbf r+\tfrac12\Delta t\,\bigl(\mathbf v+\mathbf v^*\bigr),\qquad e=\tfrac12\Delta t\max_i\lvert\mathbf v_i^*-\mathbf v_i\rvert
```

A step is accepted when $e\le\mathrm{tol}$ (a length). The next step is $`\Delta t\min(2,\,0.9\sqrt{\mathrm{tol}/e})`$; a rejected step shrinks by $`\max(0.2,\,0.9\sqrt{\mathrm{tol}/e})`$. The step is also limited by a largest vertex displacement (default 0.05), by a largest relative change of any segment (one quarter, after Weygand et al.), and, with particles, by half the particle radius, so that no boundary passes a particle between capture checks. `advance_to` lands exactly on requested times. In a periodic cell every difference of positions is a minimum-image chord and positions are wrapped after each step. The march raises an error describing the shortest segment when 1000 steps in a row fall below $10^{-10}$.

**Topological events** (`topological_events.*`), applied after every accepted step; each rewrites integer arrays only, and the closure of every vertex it touched is checked in integers:

- **T1** (neighbor switch): a segment between two triple junctions shorter than $`\ell_{T1}`$ is replaced by a perpendicular segment of length $`\ell_{\mathrm{new}}`$ through its midpoint; the two grains it separated lose a side each, the other two gain one. No T1 is made when the two end grains coincide, when a separated grain has three sides or fewer, or when an outer segment returns to the other end (T2 resolves these first). The option `t1_same_grain="pinch"` (release 0.2.4) removes the short boundaries a wetting grain makes between two of its own junctions.
- **T2** (grain removal): a grain with at most two sides, a triangle of area below $`A_{\min}`$ or with a junction-to-junction segment below $`\ell_{T1}`$, or an island of area below $`A_{\min}`$ is removed; its $k$ junctions merge at its centroid. Grains are removed fewest sides first, then smallest area. Since release 0.4.5 a grain of area below $`-A_{\min}`$ is exempt as the unbounded matrix only in an open network, not in a periodic cell.
- **Remeshing**: a segment longer than $`\ell_{\max}=h`$ is split; a virtual vertex next to a segment shorter than $`\ell_{\min}`$ is removed unless the merge would exceed $h$.

The default lengths scale with the boundary spacing $h$: $`\ell_{T1}=h/5`$, $`\ell_{\mathrm{new}}=2h/5`$, $`A_{\min}=(h/5)^2`$, $`\ell_{\min}=h/3`$. The stage-1 report states that the literature gives no thresholds, so these are choices of the implementation.

**3D march** (`solvers/deterministic/event_driven/surface_march/`): Heun at $`\Delta t=c\,h_{\min}^2/(M\gamma)`$; between steps, tangential smoothing, Delaunay edge flips inside sheets, edge splits and collapses under a link condition, and removal of a vanishing grain of at most four sheets. The measures $\mathcal L$, $\mathcal E$, $V$ and $`dV/dt=\sum_tA_t\,\hat{\mathbf n}_t\cdot\bar{\mathbf v}_t`$ are exact sums over the mesh.

**Pre- and post-processing** (Python): Voronoi and Laguerre tessellations in 2D and 3D (`model/polycrystal_tessellation.py`, the power diagram as the dual of the regular triangulation from Qhull, a log-normal size option by Newton iteration on the Laguerre weights), the measurement library `postprocessing/grain_statistics.py`, and the self-similarity criterion of V1.7 (`postprocessing/self_similarity.py`), fixed before the large runs were analyzed.

## Verification

Tests are in `validation/tests/networks/polycrystal_boundary_network_vertex_dynamics/`; the vocabulary tests (V0.1, V0.2) in `validation/tests/polycrystal_grain_dynamics/vocabulary/test_grain_boundary_vocabulary.py`. The compiled tests skip when the solver is not built; `AIMMS_VERTEX_FULL=1` adds the longer cases.

| Test file | What it checks | Recorded result |
|---|---|---|
| `test_polycrystal_tessellation.py` | V0.3: areas sum to the domain, $DL=0$, box cells are clipped Voronoi cells; lock `reference/tessellation_cases.npz` in a canonical vertex order | exact |
| `test_mean_field_grain_growth.py` | V0.4 Burke–Turnbull against its closed form, V0.5 Hillert's distribution, the Zener network; lock `reference/mean_field_cases.npz` within 200 integrator tolerances | closed form to $5\times10^{-11}$ |
| `test_grain_statistics.py` | the measurement library (mean width of a cube, Aboav–Weaire, growth-exponent fit) | |
| `test_vertex_dynamics.py` | V1.1 shrinking 100-gon; V1.2 triple junction at $120^\circ$; V1.3 von Neumann–Mullins on a perturbed 144-grain lattice, second order; V1.4 total area; V1.5 $DL=0$ after every event; V1.6 time-step order; V1.7 normal growth; lock `reference/vertex_march_voronoi_200.npz` | $1.4\times10^{-10}$; $5.1\times10^{-5}$ degree; 0.23 % at $h=0.05$; $1.3\times10^{-15}$; 0 violations; 3.31 and 1.94; V1.7 short by its fixed rule |
| `test_boundary_anisotropy.py` | V2.1 Young's angles and the anisotropic von Neumann–Mullins rate; kernel laws equal the vocabulary; tilt misorientation equals the quaternion disorientation; lock `reference/anisotropic_march_voronoi_200.npz`; task 2.4 study record | $2.1\times10^{-4}$ degree; 0.13 % |
| `test_junction_mobility.py` | V2.2 boundary- against junction-controlled shrinkage of the star grain; lock `reference/junction_mobility_star.json`; study `junction_mobility_study.json` | collapse 0.5 % ($n=4$), 0.02 % ($n=5$), 29 % ($n=3$) |
| `test_particle_pinning.py` | release at the critical force; pinned-network invariants; V2.3 study `zener_pinning_study.json`; lock `reference/pinned_march_voronoi_200.npz` | $b=0.497\pm0.005$, $p=0.915\pm0.012$, release exponent $1.44\pm0.18$ |
| `test_abnormal_growth.py` | the critical sides and the wetting threshold $g=\tfrac12$; the pinch event; V2.4 study `abnormal_growth_study.json` | runaway in 4 of 4 cases below $g=\tfrac12$, 0 of 10 above at $f=1$ |
| `test_stored_energy.py` | V5.1 a grain in a deformed matrix, V5.4 Bailey–Hirsch bulging, V5.5 energy bookkeeping | $5.0\times10^{-5}$ and $1.3\times10^{-5}$; sagitta 0.3998 against 0.4000; $7.7\times10^{-9}$ |
| `test_surface_network.py` | V6.1 shrinking sphere, the mesh measures, Kelvin-mesh closure and volumes, removal of a vanished grain, the stop with its reason when an I–H transition is needed; record `reference/surface_network_benchmarks.json` | V6.1 0.42 % and 0.11 %; V6.3 and V6.4 short (first order in $h$) |
| `test_simulation_notebook.py` | the notebook and the published reference run | |

**How the march locks compare.** Integer outcomes (grains present, sides, numbers of T1 and T2 events, the T2 records) exactly; final areas and T2 removal times within a factor of the march tolerance (200, or 400 for the anisotropic lock). The factor comes from the measured global error of each run against the same run at a $10^3$ times smaller tolerance, and a test checks that the error stays within half the factor. The vertex numbering, segment arrays and event order are not compared, because they change wherever two platforms' step sequences part. The build uses `-ffp-contract=off` (MSVC `/fp:precise`). The study records (`reference/*_study.json`, `normal_growth_10000.json`, `growth_40k.json`) are recomputed by the tests; the task-2.4 offset-power exponent is held to $3\times10^{-6}$, the windows exactly and the log-log fits to $10^{-9}$ (author decision of 2026-10-22).

## Assumptions and limits

- Benchmark units only; nothing is compared with experiment.
- The lumped dissipation is the diagonal (row-summed) form of the Kawasaki system; the coupled sparse solve is not implemented. The fallback to the isotropic drag at nearly collinear junctions is first order where it acts.
- The event lengths are implementation choices tied to $h$, and the rules for T1 refusals and T2 order were made for this code, not taken from a source.
- V1.7 (normal-growth exponent $0.5\pm0.02$) is short by its fixed rule: one of three $4\times10^4$-grain seeds had no self-similar window, and the exponents were 0.454/0.486 and 0.485/0.545 (log-log/offset). The growth itself is parabolic ($d\langle A\rangle/dt$ constant at 1.11 to 1.12); the report attributes the shortfall to the window statistics and the fit form, not the discretization.
- Tilt boundaries about one axis; no inclination dependence, hence no Herring torque and no faceting.
- Particles are point obstacles with the release angle as an input (the $90^\circ$ limit of a disk cannot be reached), one vertex per particle, freed by any T1 or T2 of its vertex (46 to 71 % of captures end that way, the likely reason the release-force exponent is short of the 2.8 relayed from Weygand et al.); particles do not coarsen.
- The anisotropic normal-growth runs reach no self-similar window from $10^4$ grains. The failed case of task 2.4 runs to its end since release 0.4.5, but its record has not been retaken.
- The 3D network: the I–H transitions (a triple line or a triangular face shrinking to zero) are not implemented, so a random 3D network does not yet coarsen; V6.3 (Kelvin angles) and V6.4 (MacPherson–Srolovitz) converge only at first order in $h$.
- Serial C++; no OpenMP.
- The comparisons with published simulations use the numbers relayed by Part I of the plan; the stage-2 report states that those papers were not read.

## References

From `docs/Papers/polycrystal_boundary_network_vertex_dynamics/anisotropy_junction_mobility_and_pinning.bib` and `docs/Papers/polycrystal_grain_dynamics/references.tex`:

- K. Kawasaki, T. Nagai, K. Nakashima, "Vertex models for two-dimensional grain growth", *Philos. Mag. B* 60 (1989) 399–421, doi:10.1080/13642818908205916.
- W. W. Mullins, "Two-dimensional motion of idealized grain boundaries", *J. Appl. Phys.* 27 (1956) 900–904, doi:10.1063/1.1722511.
- D. Weygand, Y. Bréchet, J. Lépinoux, "A vertex dynamics simulation of grain growth in two dimensions", *Philos. Mag. B* 78 (1998) 329–352, doi:10.1080/13642819808206731.
- D. Weygand, Y. Bréchet, J. Lépinoux, "Zener pinning and grain growth: a two-dimensional vertex computer simulation", *Acta Mater.* 47 (1999) 961–970, doi:10.1016/s1359-6454(98)00383-8.
- J. Lépinoux, D. Weygand, M. Verdier, "Modeling grain growth and related phenomena with vertex dynamics", *C. R. Physique* 11 (2010) 265–273, doi:10.1016/j.crhy.2010.07.015.
- W. T. Read, W. Shockley, "Dislocation models of crystal grain boundaries", *Phys. Rev.* 78 (1950) 275–289, doi:10.1103/physrev.78.275.
- F. J. Humphreys, "A unified theory of recovery, recrystallization and grain growth, based on the stability and growth of cellular microstructures. I. The basic model", *Acta Mater.* 45 (1997) 4231–4240, doi:10.1016/S1359-6454(97)00070-0.
- A. Després, M. Greenwood, C. W. Sinclair, "A mean-field model of static recrystallization considering orientation spreads and their time-evolution", *Acta Mater.* 199 (2020) 116–128, doi:10.1016/j.actamat.2020.08.013.
- U. Czubayko, V. G. Sursaeva, G. Gottstein, L. S. Shvindlerman, "Influence of triple junctions on grain boundary motion", *Acta Mater.* 46 (1998) 5863–5871, doi:10.1016/s1359-6454(98)00241-9.
- G. Gottstein, L. S. Shvindlerman, "Triple junction drag and grain growth in 2D polycrystals", *Acta Mater.* 50 (2002) 703–713, doi:10.1016/s1359-6454(01)00391-3.
- E. Gamsjäger, D. M. Ogris, J. Svoboda, "Kinetics of grain boundary networks controlled by triple junction and grain boundary mobility", *Metals* 8 (2018) 977, doi:10.3390/met8120977.
- L. A. Barrales Mora, "2D vertex modeling for the simulation of grain growth and related phenomena", *Math. Comput. Simul.* 80 (2010) 1411–1427, doi:10.1016/j.matcom.2009.08.005.
- J. E. Burke, D. Turnbull, "Recrystallization and grain growth", *Prog. Met. Phys.* 3 (1952) 220–292, doi:10.1016/0502-8205(52)90009-9.
- M. Hillert, "On the theory of normal and abnormal grain growth", *Acta Metall.* 13 (1965) 227–238, doi:10.1016/0001-6160(65)90200-2.
- F. J. Humphreys, M. Hatherly, *Recrystallization and Related Annealing Phenomena*, 2nd ed., Elsevier (2004), doi:10.1016/b978-0-08-044164-1.x5000-2.
- J. K. Mason, E. A. Lazar, R. D. MacPherson, D. J. Srolovitz, "Geometric and topological properties of the canonical grain-growth microstructure", *Phys. Rev. E* 92 (2015) 063308, doi:10.1103/physreve.92.063308.
- J. E. Bailey, P. B. Hirsch, "The recrystallization process in some polycrystalline metals", *Proc. R. Soc. Lond. A* 267 (1962) 11–30, doi:10.1098/rspa.1962.0080.
- C. McElfresh, J. Marian, "Initial grain orientation controls static recrystallization outcomes in cold-worked iron: insight from coupled crystal plasticity/vertex dynamics modeling", *Acta Mater.* 245 (2023) 118631, doi:10.1016/j.actamat.2022.118631.
- R. D. MacPherson, D. J. Srolovitz, "The von Neumann relation generalized to coarsening of three-dimensional microstructures", *Nature* 446 (2007) 1053–1055, doi:10.1038/nature05745.
- E. A. Lazar, J. K. Mason, R. D. MacPherson, D. J. Srolovitz, "A more accurate three-dimensional grain growth algorithm", *Acta Mater.* 59 (2011) 6837–6847, doi:10.1016/j.actamat.2011.07.052.
- U. Pinkall, K. Polthier, "Computing discrete minimal surfaces and their conjugates", *Exp. Math.* 2 (1993) 15–36, doi:10.1080/10586458.1993.10504266.
- J. E. Taylor, "The structure of singularities in soap-bubble-like and soap-film-like minimal surfaces", *Ann. Math.* 103 (1976) 489–539, doi:10.2307/1970949.

Reports: `docs/Papers/polycrystal_boundary_network_vertex_dynamics/grain_boundary_benchmarks.pdf` (stage 0), `two_dimensional_vertex_dynamics.pdf` (stage 1), `anisotropy_junction_mobility_and_pinning.pdf` (stage 2); the class paper `docs/Papers/polycrystal_grain_dynamics/` (theory of stages 5 and 6).
