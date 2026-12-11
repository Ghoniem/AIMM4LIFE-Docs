# Woven composite damage network: theory

The model describes a tensile coupon of plain-weave carbon cloth (Fuel Cell Earth CC6, PAN fibers) coated with graphite by solar methane pyrolysis: the whole tensile stress–strain curve (toe, lock-up, load drops, peak and tail) and the conductivity against strain, from one network of elements that carries the mechanics and the conduction over one damage state. It has two paths: the legacy two-dimensional slice ported from Fisher's `fnet` (the default), and the three-dimensional textile path of stages W1 to W9 and F1 to F10 (releases 0.4.11 to 0.4.22). The model page is [Woven composite damage network](Woven-Composite-Damage-Network.md); the code is in `material_models/networks/woven_carbon_composite_damage_network/`. This page follows the paper `docs/Papers/woven_carbon_composite_damage_network/woven_carbon_composite_damage_network.tex` (the slice) and the report `woven_network_report.tex` with `report_theory.tex` (the 3D path).

## State and variables

**The slice.** $`n_c`$ warp tows cross the width; each is a chain of $`n_x+1`$ vertices at its crossovers with the weft, at $`x_{j,i}=i\,p`$, $`z_{j,i}=(-1)^{i+j}a`$, with $p$ the crossover spacing and $a$ the crimp half-amplitude ($x$ along the warp and the load, $z$ through the thickness). Two element families share one damage state:

| Element | Damage states | Damage variables |
|---|---|---|
| axial element (a tow segment: fiber core and graphite shell in parallel, with a slack) | intact; shell cracked; core broken (on the pull-out law); pulled out (reached continuously, no flag) | $`d_s`$, $`d_f\in\{0,1\}`$ |
| crossover element (normal spring, saturating shear spring, and in a fraction $`f_b`$ a graphite bridge) | bridge intact; bridge ruptured | $`d_g\in\{0,1\}`$ |

The unknowns that are not populations are the positions $X$ of the free vertices; they have no rate and minimize the energy at each damage state. The conduction problem has one temperature per vertex.

**The 3D path.** A textile is its yarn families (section shape, width $w$, height $h$, spacing), its architecture and its plies (`geometry/generators/textile/textile_spec.py`). The midline network (`geometry/representations/midline_network.py`) places a vertex at every crossing and $n$ more between crossings, each with a material frame; every vertex has three translations and three rotations. Edges are yarn segments, crossings, hinges (the crossing angle) and ply contacts, with closed-form section properties ($A$, $`I_2`$, $`I_3`$, $J$, and the contact area $`w_aw_b/\sin\theta`$ of two crossing strips). Each beam and cohesive edge carries a stiffness factor $`s\in[0,1]`$ and an effective utilization $\tilde u$; viscoelastic edges carry Prony branch variables $`q_i^v`$; the electric and thermal fields add a potential $`\phi_i`$ and a temperature $`T_i`$ per vertex.

**Conserved** (`model_card.yaml`): the element count across damage states, the thermal energy of the declared conduction network, and the fiber count of the declared bundle:

```math
N_{\rm intact}+N_{\rm cracked}+N_{\rm broken}=N_{\rm axial},\qquad N^{\rm bridge}_{\rm intact}+N^{\rm bridge}_{\rm ruptured}=N_{\rm bridges}.
```

## Governing equations

### The slice

**Axial element.** With $\ell$ the current length, $`L_0`$ the reference length and $s$ the slack (a fraction of $`L_0`$):

```math
\varepsilon=\frac{\ell-L_0(1+s)}{L_0},\qquad EA=(1-d_f)\,EA_f+(1-d_s)\,EA_s,\qquad
N=\begin{cases}EA\,\varepsilon, & \varepsilon\gt 0\\ \kappa\,EA\,\varepsilon, & \varepsilon\le0\end{cases}
```

with $`EA_f=E_f\,n\,\pi r_f^2`$, $`EA_s=E_s\,n\,\pi[(r_f+t_g)^2-r_f^2]`$ for a tow of $n$ filaments of radius $`r_f`$ coated to the thickness $`t_g`$, and $\kappa=0.02$ (an unsupported tow buckles). The element is a bar between two moving vertices, so the toe of the curve is the straightening of a zig-zag line, not a fitted modulus.

**Pull-out.** When the core breaks, the length $`\ell_{\rm fail}`$ is stored and the element follows a frictional law in the opening $`\delta=\ell-\ell_{\rm fail}`$:

```math
N=\begin{cases}P_0, & \delta\le0\\ P_0\,(1-\delta/L_{\rm emb}), & 0\lt \delta\lt L_{\rm emb}\\ 0, & \delta\ge L_{\rm emb}\end{cases}
\qquad P_0=\phi_e\,n\,2\pi r_f\,\tau_r\,L_{\rm emb}
```

with $`\tau_r`$ the residual frictional shear stress, $`L_{\rm emb}`$ the embedded length and $`\phi_e`$ the engaged fraction of the filament surface. The softening branch has the tangent $`-P_0/L_{\rm emb}`$, which makes the tangent indefinite.

**Crossover element.** With $`g_z`$ and $`g_x`$ the changes of the relative position of its two vertices, $`b\in\{0,1\}`$ marking a bridge:

```math
k_n=k_{\rm weft}+(1-d_g)\,b\,k_{bn},\qquad k_s=k_{\rm shear}+(1-d_g)\,b\,k_{bs},\qquad \tau=\tau_{\rm slip}\,[1+2(1-d_g)\,b],
```

```math
F_n=k_n\,g_z,\qquad F_s=\tau\tanh\left(\frac{k_s\,g_x}{\tau}\right),\qquad
\mathcal E=\tfrac12k_ng_z^2+\frac{\tau^2}{k_s}\ln\cosh\left(\frac{k_sg_x}{\tau}\right).
```

The shear law is a Coulomb law smoothed over the length $`\tau/k_s`$; the normal spring is linear in both directions (no unilateral contact).

**Damage.** An element changes state when its utilization reaches 1 at equilibrium, with $`\varepsilon_+=\max(\varepsilon,0)`$:

```math
u_s=\frac{\varepsilon_+}{\varepsilon_{c,s}},\qquad u_f=\frac{\varepsilon_+}{\varepsilon_{c,f}},\qquad u_g=\frac{\sqrt{F_n^2+(\beta F_s)^2}}{t_c},
```

with $`\varepsilon_{c,s}`$, $`\varepsilon_{c,f}`$ the element's shell and core failure strains, $`t_c`$ the bridge strength and $\beta$ the weight of shear. $`u_s\ge1`$ cracks the shell, $`u_f\ge1`$ breaks the core and the shell with it, $`u_g\ge1`$ ruptures the bridge; all conversions are irreversible.

**Equilibrium and stress.** At a grip displacement $U$ and frozen damage, with $F$ the reaction at the driven grip, $W$ the simulated width and $t$ the cloth thickness:

```math
\frac{\partial E}{\partial X}\left(X;\,U,\ \text{damage}\right)=0,\qquad \sigma=\frac{F}{W\,t}.
```

**Conduction.** One conductance per element at the current damage:

```math
\begin{gathered}
G_{\rm axial}=\begin{cases}\left[(1-\phi_fd_f)\,k_fA_f+(1-\phi_sd_s)\,k_sA_s\right]/L_0, & \text{core not broken}\\ G_{\rm gap}, & \text{core broken}\end{cases} \\
G_{\rm cross}=h_0\left(\frac{p_N}{p_{\rm ref}}\right)^{n_h}A_c+(1-\phi_gd_g)\,b\,G_b+G_{\rm pore},
\end{gathered}
```

with $`p_N=|F_n|`$ the junction force of the last equilibrium solve. The conductances weight a graph Laplacian; with a hot and a cold set held at 1 and 0, $Q$ is the heat flow and

```math
k_{\rm axial}=\frac{Q\,L_g}{W\,t\,\Delta T}\ \text{(grip to grip)},\qquad k_{\rm cross}=\frac{Q\,W}{L_g\,t\,\Delta T}\ \text{(first tow to last tow)},
```

with $`L_g`$ the gauge length.

**Declared to the engine** (`model/network_declaration.py`). The equal-load-sharing fiber bundle in strain, one conversion `intact` → `broken` with the Weibull hazard:

```math
h(\varepsilon)=\frac{m}{\varepsilon_0}\left(\frac{\varepsilon}{\varepsilon_0}\right)^{m-1},\qquad
\frac{dN_{\rm intact}}{d\varepsilon}=-h(\varepsilon)\,N_{\rm intact},\qquad
\sigma=E\,\varepsilon\,\exp\left[-(\varepsilon/\varepsilon_0)^m\right]
```

(Daniels' law). Steady conduction as paired conversions: a site of capacity $`C_i`$ has the population $`U_i=C_iT_i`$, and an element of conductance $G$ is the pair $i\to j$ at $`(G/C_i)U_i`$ and $j\to i$ at $`(G/C_j)U_j`$, whose net flow is $`G(T_i-T_j)`$.

### The 3D path

**Edge kernels** (`model/edge_kernels/edge_kernels.hpp`). Each kernel is one energy $E(\mathbf y)$ of the twelve increments of its two vertices (translations $`\mathbf u_a,\mathbf u_b`$, spins $`\boldsymbol\theta_a,\boldsymbol\theta_b`$). A spin moves a rotation as $\mathbf R(\boldsymbol\theta)=(\mathbf I+\mathbf S+\mathbf S^2/2)\mathbf R$ with $`\mathbf S=[\boldsymbol\theta]_\times`$, equal to $\exp(\mathbf S)\mathbf R$ to second order.

*Corotational beam.* The chord gives $`\mathbf e_1`$; each end's deformational rotation $`\mathbf R_d=\mathbf E^{\mathsf T}\mathbf R\mathbf T`$ has the rotation vector $`\boldsymbol\phi=(\arcsin s/s)\,\mathbf w`$, with $\mathbf w$ the axial vector of its skew part and $s=|\mathbf w|$. With $`u=l-L_0(1+\varepsilon_{\rm th})`$ ($l$ the chord length, $`\varepsilon_{\rm th}`$ the thermal strain):

```math
E=\frac{EA}{2L_0}u^2+\frac{GJ}{2L_0}(\phi_{b1}-\phi_{a1})^2+\frac{2EI_3}{L_0}\left(\phi_{a3}^2+\phi_{a3}\phi_{b3}+\phi_{b3}^2\right)+\frac{2EI_2}{L_0}\left(\phi_{a2}^2+\phi_{a2}\phi_{b2}+\phi_{b2}^2\right).
```

A tow has $`EA=E_fA_f`$ and the bending and torsion of filaments that slide on one another, $`EI=n_fE_f\pi r_f^4/4`$, $`GJ=n_fG_f\pi r_f^4/2`$.

*Frictional pull-out* (`KERNELS.pullout = "frictional"`). With $`c=2\pi r\tau_f`$, $`u=\delta-\delta_0`$ ($`\delta_0`$ the slip at which the edge started) and an elastic stick over $`u_s`$:

```math
P(u)=c\,L_e\,\mathrm{clip}(u/u_s,-1,1)\quad(u\lt u_s),\qquad P(u)=c\,\left(L_e-(u-u_s)\right)\quad(u_s\le u\le u_s+L_e),
```

zero beyond. The default for the slice keeps the source law above.

*Crossover.* The gap $`\mathbf g=\mathbf F(\mathbf x_b-\mathbf x_a)-\mathbf c_0`$; a normal law (linear, contact, or Hertz $`E=\tfrac25k_n(-g_n)^{5/2}`$) and the smoothed Coulomb shear $`E_s=(\tau^2/k_s)\log\cosh(k_sg_t/\tau)`$ with smoothing length $`\ell_s=\tau/k_s`$. *Hinge*: $E=C(-\log\cos x)$, $`x=(\gamma-\gamma_0)\pi/2\gamma_{\rm lock}`$, which stiffens to lock-up. *Cohesive contact*: $`E=A[\tfrac12K_n\langle g_n\rangle^2+\tfrac12K_t|\mathbf g_t|^2]`$, with $`K_c`$ in compression and the penalty $`K=E_3/h`$. *Maxwell branch*: $`E=\mathbf h\cdot(\mathbf q-\mathbf q_n)+\tfrac12k|\mathbf q-\mathbf q_n|^2`$.

**Graceful failure** (`failure_laws.py`). For a beam,

```math
\tilde u=\frac1s\left(\frac{\max(N,0)}{N_c}+\max_{\rm ends}\sqrt{(M_2/M_{2c})^2+(M_3/M_{3c})^2}\right),\qquad N_c=EA\,\varepsilon_c,\quad M_c=EI\,\varepsilon_c/r_f;
```

for a cohesive contact, the opening $`\sqrt{\langle g_n\rangle^2+|\mathbf g_t|^2}`$ over the onset opening. Three responses: *brittle* ($s=0$ at $\tilde u\ge1$; a broken beam becomes a pull-out edge); *progressive*, $\kappa=\max(\kappa,\tilde u)$, $`s=(\kappa_u-\kappa)/((\kappa_u-1)\kappa)`$; *sawtooth*, $N$ teeth firing at $`\kappa_k=1+(\kappa_u'-1)k/N`$ with secant $`s_k=(1-k/N)/\kappa_k`$, and $`\kappa_u'`$ chosen so that the teeth dissipate $`G_fA`$ exactly (the crack band):

```math
\sum_k\kappa_k^2(s_k-s_{k+1})=\kappa_u,\qquad \kappa_u=\frac{2G_fE}{f_t^2L},
```

with $`G_f`$ the fracture energy, $`f_t`$ the strength and $L$ the element length. $`\kappa_u\le1`$ means an element longer than its band allows.

**Electric field** (`electric_laws.py`). Kirchhoff's law $\mathbf L(\mathbf g)\boldsymbol\phi=\mathbf s$ on the free nodes; along a yarn $`G=s(A_f/\rho_f+A_c/\rho_c)/l`$; at a crossover in contact, Holm's constriction with the Hertz radius,

```math
G=2a\sigma_t,\qquad a=\left(\frac{3PR}{4E^*}\right)^{1/3},\qquad E^*=\frac{E_2}{2(1-\nu^2)},\qquad P=p_0A_c-k_ng_n;
```

a separated contact is open or tunnels by Simmons' low-voltage law. The damage variable is $`D_R=1-R_0/R`$. The report does not define $`\sigma_t`$, $R$, $`p_0`$ and the subscript $c$ of this law beyond these formulas.

**Thermal field** (`thermal_coupling.py`). A core conducts $`(1-\phi_f(1-s))k_fA_f/l`$, a shell $`(1-\phi_s(1-s))k_sA_s/l`$, a crossover $`h_0(P/p_{\rm ref})^{0.95}A`$; capacities $\rho c$ at the vertices; each beam carries the thermal strain $`\alpha(T-T_{\rm sf})`$, and Joule heat $g\Delta\phi^2$ is shared by an edge's two nodes. One backward-Euler step of the monolithic coupling solves

```math
\begin{gathered}
\sum_eg_e(T)(\phi_i-\phi_j)=0, \\
g_e(T)=\frac{g_{0e}}{1+\alpha(\bar T_e-T_0)}, \\
C_i\frac{T_i-T_i^n}{\Delta t}+\sum_ek_e(T_i-T_j)-\frac12\sum_{e\ni i}g_e(T)\Delta\phi_e^2=0.
\end{gathered}
```

**Graphite shell** (`shell_stresses.py`). A fiber in its shell is a concentric cylinder in generalized plane strain, $`u_r=Ar+B/r`$, $`\varepsilon_{zz}=\varepsilon_0`$ in each transversely isotropic phase, with $`\sigma_{rr}=C_{11}\varepsilon_{rr}+C_{12}\varepsilon_{\theta\theta}+C_{13}\varepsilon_0-\beta_t\Delta T`$ and $`\sigma_{zz}=C_{13}(\varepsilon_{rr}+\varepsilon_{\theta\theta})+C_{33}\varepsilon_0-\beta_z\Delta T`$; interface continuity, a free outer surface and no axial force fix the four constants.

**Viscoelasticity** (`viscoelastic.py`). $`Q=K_\infty q+\sum_iK_i(q-q_i^v)`$, $`\dot q_i^v=(q-q_i^v)/\tau_i`$, each $`\tau_i`$ shifted by WLF or Arrhenius factors.

**Reconstruction** (`geometry/representations/textile_geometry.py`, `deformed`). A yarn station $\mathbf p$ between vertices $a$, $b$ follows both rigid motions blended by a smoothstep $w$ of its arc position: $`\mathbf p'=(1-w)(\mathbf x_a+\mathbf Q_a(\mathbf p-\mathbf X_a))+w(\mathbf x_b+\mathbf Q_b(\mathbf p-\mathbf X_b))`$.

## Rate laws, constitutive laws and parameters

The damage conversions have no rate: they are triggered by thresholds at equilibrium. Failure strains are Weibull-distributed with weakest-link scaling to the element length $L$ (`strength_statistics.py`):

```math
\varepsilon_c=\varepsilon_0\left(\frac{L_{\rm ref}}{L}\right)^{1/m}\left[-\ln(1-u)\right]^{1/m},
```

with $u=\Phi(Y)$ the normal distribution function of a Gaussian field of separable exponential covariance $\exp(-|\Delta|/\xi)$, so the marginal is Weibull with correlation length $\xi$ (in elements). Bridges are placed where a second field of correlation length $`\xi_b`$ falls below $`f_b`$; their strength is Weibull ($`t_{c0}`$, $`m_g`$) without length scaling.

Defaults of the slice (`coupon_parameters.py`; the paper's tables). They are the source's nominal values, chosen so the response falls inside the article's ranges, and are not measurements.

| Symbol | Code name | Default | Symbol | Code name | Default |
|---|---|---|---|---|---|
| $`r_f`$ | `fiber.r_f` | 4.35e-6 m | $`k_{\rm weft}`$ | `bridge.k_weft` | 4.0e4 N/m |
| $n$ | `fiber.n_filaments` | 1000 | $`k_{\rm shear}`$ | `bridge.k_shear` | 2.5e5 N/m |
| $`E_f`$ | `fiber.E_f` | 230 GPa | $`\tau_{\rm slip}`$ | `bridge.tau_slip` | 6.0 N |
| $`E_s`$ | `fiber.E_s` | 25 GPa | $`f_b`$ | `bridge.f_b` | 0.06 |
| $`t_g`$ | `fiber.t_g` | 1.5e-6 m | $`\xi_b`$ | `bridge.xi_b` | 3.0 |
| $`\varepsilon_{f0}`$, $`m_f`$ | `fiber.eps_f0`, `fiber.m_f` | 0.0152, 5.0 | $`k_{bn}`$, $`k_{bs}`$ | `bridge.k_bridge_n`, `_s` | 2.2e5, 1.1e6 N/m |
| $`\varepsilon_{s0}`$, $`m_s`$ | `fiber.eps_s0`, `fiber.m_s` | 0.0035, 3.0 | $`t_{c0}`$, $`m_g`$ | `bridge.t_c0`, `bridge.m_g` | 9.0 N, 4.0 |
| $`L_{\rm ref}`$ | `fiber.L0_ref` | 0.025 m | $\beta$ | `bridge.beta_mixed` | 1.0 |
| $\bar s$, $`c_s`$ | `fiber.slack_mean`, `..._coefficient_of_variation` | 0.0015, 0.6 (Gamma) | $`\xi_f`$ | `bridge.xi_f` | 2.0 |
| $`\tau_r`$ | `fiber.tau_r` | 12 MPa | $`k_f`$, $`k_s`$ | `thermal.k_f_axial`, `k_s_axial` | 10, 180 W/m/K |
| $`L_{\rm emb}`$ | `fiber.L_emb` | 0.8e-3 m | $`\phi_f`$, $`\phi_s`$, $`\phi_g`$ | `thermal.phi_*` | 0.85, 0.70, 0.95 |
| $`\phi_e`$ | `fiber.pullout_engaged_fraction` | 0.20 | $`h_0`$, $`p_{\rm ref}`$ | `thermal.h0`, `p_ref` | 2.0e3 W/m²/K, 5.0 N |
| $`n_c`$, $`n_x`$ | `weave.n_chains`, `n_cells` | 15, 48 | $`A_c`$, $`n_h`$ | `thermal.A_contact`, `contact_exponent` | 1.0e-6 m², 0.95 |
| $p$, $a$ | `weave.pitch`, `crimp_amplitude` | 1.7e-3, 0.20e-3 m | $`G_{\rm bridge}`$ | `thermal.G_bridge` | 2.0e-3 W/K |
| $t$ | `weave.thickness` | 0.889e-3 m | $`G_{\rm pore}`$, $`G_{\rm gap}`$ | `thermal.G_pore`, `G_gap` | 1.0e-3, 4.0e-5 W/K |

The *reference material* is the source notebook's: these defaults with 2100 filaments per tow (preset `reference`). The preset `calibrated` uses `parameters/calibrated_parameters.json`, where `studies/calibration_against_hironimus_2026.py` fitted `fiber.n_filaments`, `fiber.eps_f0`, `bridge.k_weft` and `weave.crimp_amplitude` per specimen to the low- and high-strain moduli, strength and strain at the peak of the eight specimens of Table 3 of Heronimus et al. (2026) (`data/hironimus_2026_measurements.json`). The parameters of the 3D path's electric, viscoelastic and oxidation laws are not tabulated in the sources; `model_card.yaml` states that no electrical data exist for the coupons and that the Prony terms are illustrative (no rate data). The oxidation law (F10) is listed as built but its equations are not written in the report's theory section.

## Numerical formulation

**Slice equilibrium** (`model/network_equilibrium.py`). Newton on the analytic sparse tangent; an axial element's tangent is

```math
K_e=\frac{dN}{d\ell}\,\mathbf n\otimes\mathbf n+\frac{N}{\ell}\left(\mathbf I-\mathbf n\otimes\mathbf n\right),
```

and a crossover's is $`k_n`$ in $z$ and $`k_s\,\mathrm{sech}^2(k_sg_x/\tau)`$ in $x$. Convergence at a largest residual below $`10^{-7}(\max EA_f+1\ \mathrm N)`$; Levenberg shifts with factors $10^{-6}$, $10^{-3}$, $10^{-1}$, 1 when the direction is not a descent direction; Armijo backtracking (at most 30 halvings, constant $10^{-4}$); a second stop when the predicted decrease is below $10^{-10}$ of the energy; at most 60 iterations, then SciPy's L-BFGS for at most 600, after which the solve is recorded as unconverged.

**Event-driven march** (`model/event_driven_march.py`, on `solvers.deterministic.event_driven.EventDrivenMarch`). The strain $`U/L_g`$ rises in equal increments; at each: equilibrium, utilizations, conversion of every element with utilization $\ge1$, and equilibrium again at the same $U$ until none converts (an avalanche, capped at `max_avalanche` = 400 passes). The march stops when the force falls below 6 % of its peak. Conduction is probed every `probe_every`-th increment by a linear solve of the Laplacian (`model/heat_conduction.py`), without acting back on the mechanics.

**Declared networks.** The bundle runs by the engine's stiff integrator in strain (MF–DET), by `MapIteration` in discrete strain steps, and by `GillespieDirect` in the Weibull exposure $`(\varepsilon/\varepsilon_0)^m`$; declared conduction by `QuasiSteadyField`.

**3D path.** Forces and tangents are exact derivatives through a second-order forward-mode number (`hyper_dual.hpp`). Equilibrium is `newton_equilibrium.hpp` in `solvers/deterministic/nonlinear/network_equilibrium/` (with `corotational_beam.hpp`): Newton with Levenberg shifts $`\lambda\in\{0,10^{-6},10^{-3},10^{-1},1\}`$, Armijo backtracking, convergence at $`\|\mathbf g\|_\infty\lt 10^{-7}(EA_f+1)`$ or $`|\mathbf d\cdot\mathbf g|\lt 10^{-10}|E|`$, L-BFGS when it stalls, $\mathbf L\mathbf D\mathbf L^{\mathsf T}$ with a cached analysis or pivoting LU for an indefinite tangent (Eigen), rotations updated by the exact exponential (Rodrigues). A failed solve restarts from the last converged state in $2,4,\dots$ sub-steps at frozen damage. Marches (`spatial_coupon.hpp`): fixed increments with avalanches at frozen grip; extremal driving, the grip at which the largest $\tilde u$ over its threshold is 1, by regula falsi (Illinois) to $10^{-9}$; force control; and time steps cut at an event's crossing time. Prony branches are updated exactly for $q$ linear in a step,

```math
Q_i^{n+1}=e^{-\Delta t/\tau_i}Q_i^n+\gamma_iK_i(q^{n+1}-q^n),\qquad \gamma_i=\frac{\tau_i}{\Delta t}\left(1-e^{-\Delta t/\tau_i}\right),
```

as the Maxwell kernel with $`\mathbf h=e^{-\Delta t/\tau_i}\mathbf Q_i^n`$, $`k=\gamma_iK_i`$. Conduction (`network_laplacian.hpp`) solves $`\mathbf L_{ff}\boldsymbol\phi_f=\mathbf s_f-\mathbf L_{fh}\boldsymbol\phi_h`$ by $\mathbf L\mathbf D\mathbf L^{\mathsf T}$, backward Euler for transients, and the coupled fields by Newton on $`[\boldsymbol\phi;\mathbf T]`$ with the exact Jacobian (`joule_newton`), staggered, iterated or monolithic, the mechanics iterated within the step. Energy books close $`W_{\rm ext}=U_{\rm stored}+D_{\rm fric}+D_{\rm frac}+D_{\rm rel}`$ at each damage change.

## Verification

Tests are in `validation/tests/networks/woven_carbon_composite_damage_network/`; locked references in its `reference/` (`tensile_runs.npz`, `studies.npz`, `edge_kernels_cases.json`, `failure_laws_bars.json`, `spatial_coupon_seed0.json`, `spatial_coupon_w4_seed0.json`, `reference_manifest.json`).

| Test | What it checks |
|---|---|
| `test_woven_composite_damage_network.py` | the 24 tests of the frozen source |
| `test_fisher_migration.py` | the source's six verification errors (G1, G2, S1, T1, T2, V2) against locked values; the recorded runs `baseline`, `default-seed0`, `fine-seed10` in every response measure and solver count; the 24-coupon ensemble and the bridge sweep |
| `test_bundle_and_conduction_networks.py` | the declared bundle against Daniels' law by the map (3e-16 to 1e-15 of the peak), by the rate equations (2.9e-12) and as a jump process; declared conduction against series, parallel and bar solutions and against the model's solver |
| `test_calibration.py`, `test_simulation_driver.py` | the data file, targets and stored fit; the smoke preset against the locked run and studies |
| `test_edge_kernels.py`, `test_compiled_march.py`, `test_spatial_coupon.py` (the report also names a `test_geometry_reconstruction.py`, which is not in the folder) | kernel forces and tangents against central differences; cantilever $PL^3/3EI$, the elastica, a twisted bar $TL/GJ$; the legacy runs through the C++ march to their first unconverged solve ($10^{-9}$); reconstruction at zero load |
| `test_failure_laws.py` | the sawtooth dissipating $`G_fA`$; bars of 1 to 16 edges with one weak; edge count; energy books |
| `test_analytic_limits.py`, `test_electric_field.py`, `test_tow_subnetwork.py` | slack spring, bundle with slack, chain of bundles, crimp interchange; lattice resistances (Cserti), bond percolation at $p=1/2$, four probes, Joule-heated chain, Kron reduction; tow limits and the condensed tow |
| `test_thermal_coupling.py`, `test_viscoelastic.py`, `test_avalanche_statistics.py`, `test_contact_friction.py`, `test_homogenization.py`, `test_oxidation.py`, `test_shell_stresses.py` | staggered, iterated and monolithic coupling; Prony relaxation; burst sequences and the exponent 5/2; friction smoothing; balanced-weave moduli and the COMSOL/UMAT tables; carbon conservation and recession; shell stresses with identical phases |

Comparison tolerances: round-off (1e-12 relative) on the locking machine (`locking_machine.py`); elsewhere, or with `GSD_REFERENCE_TOLERANT=1`, 1e-4 relative up to the first unconverged solve. Off macOS arm64 the W5a trace is compared to 1e-6 up to the first unconverged solve, and F1 allows 3 unconverged solves per run. Criteria the report records as short: the tenfold speed (3.9 times), the F1 trace (1.3e-6 against 1e-6), the F9 constrained limit (4.5 %) and V14 (not run).

## Assumptions and limits

- The slice is two-dimensional; weft tows appear only as junction stiffness, and a whole tow is one element, so the bridge fraction cannot change its strength.
- The slice's post-peak equilibrium is not converged with the default pull-out law (in `fine-seed10`, 73 of 263 solves; the first at strain 0.0369 against a peak at 0.0358); `KERNELS.pullout = "frictional"` converges it on the reference machine, but that path is not robust to round-off.
- The strength scatters 12 to 14 % over seeds; quote it from the ensemble.
- The avalanche count depends on the increment, because all elements at or above capacity convert together.
- The slice's thermal mode is uncoupled (no thermal strain, heat source or cooldown stress).
- The stress uses the nominal area $`W\,t`$; the article uses the solid section, and the two differ by $`p\,t/2(A_f+A_s)`$ (7.0 for the default material, 3.3 for the reference), so the fitted `fiber.n_filaments` is an effective count. One fitted set per specimen; it does not carry to the larger coupon unchanged.
- 3D path (`model_card.yaml`): corotational Euler–Bernoulli beams, small strains and large rotations, one beam per tow; the crack band needs $`\kappa_u\gt 1`$ (a carbon tow at the coupon's element lengths has $`\kappa_u\approx10^{-4}`$ and fails brittle); pull-out with a rigid matrix; thermal strain axial only; electric, rate and thermal results are predictions with no data to compare.

## References

- B. T. Heronimus, R. X. Castillo Castañaza, T. S. Fisher, Strength characterization of solar-synthesized cylindrical graphite carbon–carbon composites, Surf. Coat. Technol. 521 (2026) 133100. doi:10.1016/j.surfcoat.2025.133100
- H. Daniels, The statistical theory of the strength of bundles of threads. I, Proc. R. Soc. Lond. A 183 (1945) 405–435. doi:10.1098/rspa.1945.0011
- W. Weibull, A statistical distribution function of wide applicability, J. Appl. Mech. 18 (1951) 293–297. doi:10.1115/1.4010337
- A. S. Watson, R. L. Smith, An examination of statistical theories for fibrous materials in the light of experimental data, J. Mater. Sci. (1985). doi:10.1007/bf00545193
- F. Peirce, The geometry of cloth structure, J. Text. Inst. Trans. 28 (1937) T45–T96. doi:10.1080/19447023708658809
- S. Lomov, G. Huysmans, Y. Luo, R. Parnas, Textile composites: modelling strategies, Compos. A 32 (2001) 1379–1394. doi:10.1016/s1359-835x(01)00038-0
- M. Sherburn, Geometric and mechanical modelling of textiles, PhD thesis, University of Nottingham (2007). https://eprints.nottingham.ac.uk/10303/
- M. A. Crisfield, A consistent co-rotational formulation for non-linear, three-dimensional, beam-elements, Comput. Methods Appl. Mech. Eng. 81 (1990) 131–150. doi:10.1016/0045-7825(90)90106-v
- J. Battini, C. Pacoste, Co-rotational beam elements with warping effects in instability problems, Comput. Methods Appl. Mech. Eng. 191 (2002) 1755–1789. doi:10.1016/S0045-7825(01)00352-8
- J. Hutchinson, H. Jensen, Models of fiber debonding and pullout in brittle composites with friction, Mech. Mater. 9 (1990) 139–163. doi:10.1016/0167-6636(90)90037-G
- A. Kelly, W. Tyson, Tensile properties of fibre-reinforced metals: copper/tungsten and copper/molybdenum, J. Mech. Phys. Solids 13 (1965) 329–350. doi:10.1016/0022-5096(65)90035-9
- P. Wriggers, Computational Contact Mechanics, Springer (2006). doi:10.1007/978-3-540-32609-0
- K. L. Johnson, Contact Mechanics, Cambridge University Press (1985). doi:10.1017/CBO9781139171731
- A. Turon, C. Dávila, P. Camanho, J. Costa, An engineering solution for mesh size effects in the simulation of delamination using cohesive zone models, Eng. Fract. Mech. 74 (2007) 1665–1682. doi:10.1016/j.engfracmech.2006.08.025
- Z. Bažant, B. Oh, Crack band theory for fracture of concrete, Matér. Constr. 16 (1983) 155–177. doi:10.1007/bf02486267
- A. Hillerborg, M. Modéer, P. Petersson, Analysis of crack formation and crack growth in concrete by means of fracture mechanics and finite elements, Cem. Concr. Res. 6 (1976) 773–781. doi:10.1016/0008-8846(76)90007-7
- J. G. Rots, S. Invernizzi, Regularized sequentially linear saw-tooth softening model, Int. J. Numer. Anal. Methods Geomech. 28 (2004) 821–856. doi:10.1002/nag.371
- R. Holm, Electric Contacts, Springer, 4th ed. (1967). doi:10.1007/978-3-662-06688-1
- J. Simmons, Generalized formula for the electric tunnel effect between similar electrodes separated by a thin insulating film, J. Appl. Phys. 34 (1963) 1793–1803. doi:10.1063/1.1702682
- K. Schulte, C. Baron, Load and failure analyses of CFRP laminates by means of electrical resistivity measurements, Compos. Sci. Technol. 36 (1989) 63–76. doi:10.1016/0266-3538(89)90016-X
- J. Abry, In situ detection of damage in CFRP laminates by electrical resistance measurements, Compos. Sci. Technol. 59 (1999) 925–935. doi:10.1016/S0266-3538(98)00132-8
- D. Chung, Self-monitoring structural materials, Mater. Sci. Eng. R 22 (1998) 57–78. doi:10.1016/S0927-796X(97)00021-1
- M. Cooper, B. Mikic, M. Yovanovich, Thermal contact conductance, Int. J. Heat Mass Transfer 12 (1969) 279–300. doi:10.1016/0017-9310(69)90011-8
- M. Bahrami, J. Culham, M. Yovanovich, G. Schneider, Review of thermal joint resistance models for nonconforming rough surfaces, Appl. Mech. Rev. 59 (2006) 1–12. doi:10.1115/1.2110231
- M. Williams, R. Landel, J. Ferry, The temperature dependence of relaxation mechanisms in amorphous polymers and other glass-forming liquids, J. Am. Chem. Soc. 77 (1955) 3701–3707. doi:10.1021/ja01619a008
- J. C. Simo, T. J. R. Hughes, Computational Inelasticity, Springer (1998). doi:10.1007/b98904
- F. R. K. Chung, Spectral Graph Theory, American Mathematical Society (1997).
- G. Strang, A framework for equilibrium equations, SIAM Rev. (1988). doi:10.1137/1030048
- F. Dörfler, F. Bullo, Kron reduction of graphs with applications to electrical networks, IEEE Trans. Circuits Syst. I 60 (2013) 150–163. doi:10.1109/TCSI.2012.2215780
- J. Nocedal, S. J. Wright, Numerical Optimization, Springer, 2nd ed. (2006). doi:10.1007/978-0-387-40065-5
- D. Liu, J. Nocedal, On the limited memory BFGS method for large scale optimization, Math. Program. 45 (1989) 503–528. doi:10.1007/bf01589116
- R. H. Byrd, P. Lu, J. Nocedal, C. Zhu, A limited memory algorithm for bound constrained optimization, SIAM J. Sci. Comput. (1995). doi:10.1137/0916069
- P. Virtanen et al., SciPy 1.0: fundamental algorithms for scientific computing in Python, Nat. Methods (2020). doi:10.1038/s41592-019-0686-2
- P. Hemmer, A. Hansen, The distribution of simultaneous fiber failures in fiber bundles, J. Appl. Mech. 59 (1992) 909–914. doi:10.1115/1.2894060
- D. Harlow, S. Phoenix, The chain-of-bundles probability model for the strength of fibrous materials I, J. Compos. Mater. 12 (1978) 195–214. doi:10.1177/002199837801200207
- J. Cserti, Application of the lattice Green's function for calculating the resistance of an infinite network of resistors, Am. J. Phys. 68 (2000) 896–906. doi:10.1119/1.1285881
- S. Kirkpatrick, Percolation and conduction, Rev. Mod. Phys. 45 (1973) 574–588. doi:10.1103/revmodphys.45.574
- K. Bisshopp, D. Drucker, Large deflection of cantilever beams, Q. Appl. Math. 3 (1945) 272–275. doi:10.1090/qam/13360
- G. Guennebaud, B. Jacob, and others, Eigen v3 (2010). https://eigen.tuxfamily.org
