# Binary-collision cascades: theory

The model follows energetic ions that strike a solid surface, such as hydrogen isotopes, helium, argon or tungsten on tungsten, in the binary collision approximation (BCA). It gives the deposition profile of the ions, the primary damage (vacancies, interstitials, replacements and, for tungsten, in-cascade clusters), reflection, transmission through a layered target, and sputtering. The model is described on [Plasma-material interaction](Plasma-Material-Interaction.md). Its code is `material_models/transport/binary_collision_cascades/`. The physics core is header-only C++ in `aimms/physics/radiation_transport/binary_collision/physics/`, a history-for-history port of RustBCA v3.0.0. The design and the equations are in the plan `docs/development_plans/plasma_material_interaction/ion_material_collision_plan.tex` (Part I). Where the code departs from the plan, `PLAN.md` of the model records why, and this page gives the form the code uses.

## State and variables

The formulation is PT-STOCH: independent histories, one per incident ion, aggregated into expectations per incident ion. There is no network of populations. Each history has the following state.

| Variable | Meaning |
|---|---|
| $E$, $\mathbf{x}$, $\hat{\mathbf{u}}$ | energy, position and unit direction of each moving particle (the ion or a recoil); $x$ is the depth, with the solid at $`x\gt 0`$ |
| a per-history stack | the recoils still to follow, last in, first out |
| fate | reflected (left at the top), stopped, or transmitted (left through the bottom of a layered target) |
| per-history account | nuclear, electronic and surface energy; displaced atoms, interstitials, replacements, sputtered atoms |

The target is amorphous and laterally uniform. It is either semi-infinite (one element or compound below $x=0$) or a stack of up to 16 layers (RustBCA's Mesh1D), each with its own densities, concentrations and stopping correction. Compounds (WC, WO3) take each element's number density from the formula and the mass density, $`n_i=\nu_i\rho N_A/M`$, with $`\nu_i`$ the atoms of element $i$ in the formula and $M$ the formula mass (`parameters/compounds.json`).

The outputs are per incident ion: the reflection coefficients $`R_N`$ and $`R_E`$, the transmission, the mean range $`R_p`$ and its straggling $`\Delta R_p`$, the sputtering yield $Y$, depth profiles of stopped ions, vacancies (by depth of origin), interstitials and the energy given to recoils, NRT and arc-dpa displacements, and, with the cluster model, the surviving Frenkel pairs and their clusters. The depth record is published as the port `implantation_source/1` (`ports.yaml`); `surface_response/1` is declared and not yet published. With `OUTPUT.trajectories` n > 0 (2.1.41) a run also keeps the 3D paths of its first n histories, the ion's and every recoil's: `trajectories.vtp` (shown by Results > ParaView), `trajectories.npz` and `figures/trajectories_3d.png`.

## Governing equations

**Interatomic potential.** Two nuclei of charges $`Z_1e`$ and $`Z_2e`$ at distance $r$ interact through a screened Coulomb potential

```math
V(r)=\frac{Z_1Z_2e^2}{4\pi\varepsilon_0\,r}\,\phi\!\left(\frac{r}{a}\right),\qquad \phi(x)=\sum_k c_k\,e^{-d_kx}
```

with $a$ the screening length: Firsov's for the Molière, Kr-C and Lenz-Jensen potentials and the universal length for ZBL,

```math
a_F=\frac{0.8853\,a_0}{\left(Z_1^{1/2}+Z_2^{1/2}\right)^{2/3}},\qquad a_U=\frac{0.8854\,a_0}{Z_1^{0.23}+Z_2^{0.23}}
```

where $`a_0`$ is the Bohr radius. The coefficients $`c_k,d_k`$ are those of RustBCA v3.0.0 (Molière $c=(0.35,0.55,0.10)$, $d=(0.3,1.2,6.0)$; Kr-C and ZBL as in the plan). `coulomb` ($\phi=1$) is the unscreened case used for the Rutherford test.

**Scattering integral.** For a projectile of mass $`M_1`$ and energy $E$ on a target atom of mass $`M_2`$ at rest, the center-of-mass energy is $`E_c=EM_2/(M_1+M_2)`$ and the center-of-mass deflection at impact parameter $p$ is

```math
\Theta=\pi-2p\int_{r_0}^{\infty}\frac{dr}{r^2\,g(r)},\qquad g(r)=\sqrt{1-\frac{V(r)}{E_c}-\frac{p^2}{r^2}}
```

with $`r_0`$, the distance of closest approach, the largest root of $g(r)=0$. The reduced energy is

```math
\varepsilon=\frac{a\,E_c}{Z_1Z_2e^2/(4\pi\varepsilon_0)}
```

**Kinematics.** The target atom receives

```math
T=\gamma E\sin^2\frac{\Theta}{2},\qquad \gamma=\frac{4M_1M_2}{(M_1+M_2)^2}
```

The projectile is deflected in the laboratory frame by $`\psi=\mathrm{atan2}(\sin\Theta,\,M_1/M_2+\cos\Theta)`$ and the recoil leaves at $`\mathrm{atan2}(\sin\Theta,\,1-\cos\Theta)=(\pi-\Theta)/2`$ to the projectile's direction, on the opposite azimuth. The asymptotic correction of the path is RustBCA's, $`x_0\,a\sin(\Theta/2)`$ with $`x_0=r_0/a`$ (the plan's time-integral form is not used; `PLAN.md`, B1).

**Free flight.** In a target of atomic density $n$, the liquid (amorphous) model takes the flight $\ell=n^{-1/3}$ and impact parameters

```math
p_k=p_{\max}\sqrt{U+k},\qquad p_{\max}=\frac{\ell}{\sqrt\pi}
```

with $U$ uniform in $`(0,1]`$ and $k$ the order of a weak simultaneous collision ($k=0$ for the strong one). The first step of a history is $\ell U$ (an atomically rough surface). The gaseous model draws $\ell$ times $-\ln U$. The collision partner's species is drawn by concentration at the partner's site.

**Electronic stopping.** The stopping cross section per target atom at low energy is Lindhard-Scharff's,

```math
S_{LS}=1.212\,\frac{Z_1^{7/6}Z_2}{\left(Z_1^{2/3}+Z_2^{2/3}\right)^{3/2}}\sqrt{\frac{E}{M_1}}\ \ \mathrm{eV\,\mathring{A}^2}
```

with $E$ in eV and $`M_1`$ in u, multiplied by a correction $`c_k`$ per target. At high energy it is Bethe-Bloch's $`S_B`$ with Biersack and Varelas's empirical mean excitation energy and shell term, and the `interpolated` mode joins the two as $`1/S_e=1/S_B+1/(c_kS_{LS})`$. The loss of one step is applied in one of four modes: nonlocal, $`\Delta E_e=\ell\sum_i n_iS_i`$ along the flight; local (Oen and Robinson), at each strong collision,

```math
\Delta E_{OR}=\frac{d_1^2}{2\pi a^2}\,S_e\,e^{-d_1x_0}
```

with $`d_1`$ the smallest exponent of the screening function ($`d_1=0.3`$ for Molière gives the plan's $0.045/\pi$); equipartition, half of each; and interpolated, nonlocal with the interpolated $`S_e`$.

**Surface barrier.** With the planar barrier, an atom inside moving toward the surface with energy $E$ at angle $\chi$ to the normal escapes if $`E\cos^2\chi\gt E_s`$ and leaves with

```math
E'=E-E_s,\qquad \cos\chi'=\sqrt{\frac{E\cos^2\chi-E_s}{E-E_s}}
```

otherwise it is reflected specularly. An incoming ion gains $`E_s`$ along the normal, $`E'=E+E_s`$, $`\cos\chi'=\sqrt{(E\cos^2\chi+E_s)/(E+E_s)}`$. With the isotropic barrier an atom escapes if $`E\gt E_s`$ and leaves with $`E-E_s`$ without refraction. The barrier plane sits at $x=-w$, $w=2n^{-1/3}/\sqrt\pi$. For compounds, $`E_s`$ is the target's, the atom's own, or an average (`surface_binding`: `target`, `individual`, `average`).

**The cascade.** Every collision partner starts at its site with $`T-E_b`$ ($`E_b`$ the bulk binding energy) and is pushed onto the history's stack when its energy exceeds its cutoff $`E_c`$. A partner with $`T\gt E_d`$ is displaced and leaves a vacancy; a displaced atom ends as an interstitial where it stops, sputtered if it crosses the top surface, or (with `replacement = "trim"`, off by default) a replacement: a mover left below $`E_d`$ by displacing an atom of its own element takes that atom's site. A particle stops when $`E\lt E_c`$.

**Conservation.** Every incident ion is reflected, stopped or transmitted, so reflected + deposited + transmitted = histories (`model_card.yaml`). In every history each displaced atom is an interstitial, sputtered or a replacement, and the energy is accounted for (nuclear, electronic, surface and residual).

## Rate laws, constitutive laws and parameters

**Quick damage estimates** (`physics/damage.hpp`). Each primary recoil of energy $T$ and of the target's own kind ($`A_1=A_2`$) has the damage energy of Lindhard's partition in Robinson's fit,

```math
T_{\mathrm{dam}}=\frac{T}{1+k_d\,g(\varepsilon_d)},\qquad \varepsilon_d=\frac{T}{E_L},\qquad g(\varepsilon)=3.4008\,\varepsilon^{1/6}+0.40244\,\varepsilon^{3/4}+\varepsilon
```

```math
E_L=30.724\,Z^2\left(2Z^{2/3}\right)^{1/2}\frac{A_1+A_2}{A_2}\ \mathrm{eV}=86.9\,Z^{7/3}\ \mathrm{eV},\qquad k_d=0.1337\,Z^{1/6}\left(\frac{Z}{A}\right)^{1/2}
```

The factor $`(A_1+A_2)/A_2=2`$ is missing from the plan's $`E_L`$; the code uses Robinson's general form (`PLAN.md`, B4). The NRT displacements and the arc-dpa of Nordlund et al. are

```math
N_d^{NRT}=\begin{cases}0,&T_{\mathrm{dam}}\lt E_d\\ 1,&E_d\le T_{\mathrm{dam}}\lt 2E_d/0.8\\ 0.8\,T_{\mathrm{dam}}/(2E_d),&T_{\mathrm{dam}}\ge 2E_d/0.8\end{cases}\qquad
\xi=\frac{1-c}{(2E_d/0.8)^b}\,T_{\mathrm{dam}}^{\,b}+c
```

with $`N_d^{arc}=\xi N_d^{NRT}`$ above $`2E_d/0.8`$. Each formula takes the $`E_d`$ it is defined with: NRT and the full cascade use 90 eV for W (the table's value, attributed to ASTM E521 and marked "recalled"); arc-dpa uses 70 eV with $b=-0.56\pm0.02$, $c=0.12\pm0.01$ (Nordlund et al. 2018, Table 1).

**In-cascade clusters of W** (`physics/cascade_clusters.hpp`, `parameters/cascade_clusters.json`, decision D5; option `DAMAGE.cluster_model = "tungsten_md"`). A BCA cascade has no thermal spike, so the surviving defects of each W primary are drawn from MD laws, all in the damage energy $`\epsilon=T_{\mathrm{dam}}`$ in keV:

- survival (Setyawan et al. 2015): $`\bar N_F=2.21\,\epsilon^{0.74}`$ below $\mu=36.3$ keV and $`0.257\,\epsilon^{1.335}`$ above, zero below the potential's $`E_d=122.6`$ eV; $`N_F`$ is $`\bar N_F`$ rounded at random to an integer of the same mean;
- sizes (Sand et al. 2013): the $`N_F`$ interstitials, then the $`N_F`$ vacancies, are drawn into clusters of size $n$ with probability $n^{-S}/H(m)$, $S=1.63$, $`1\le n\le m=\min(n^*,\text{defects left})`$, $`n^*=\max\left(1,\lfloor n_{fr}(\epsilon/E_{fr})^{2/3}\rfloor\right)`$, $`n_{fr}=1450`$, $H(m)$ the normalizing sum, until each kind holds $`N_F`$;
- subcascades (De Backer et al. 2016): above $`E_{fr}=160`$ keV a primary splits into $`\nu=2(\epsilon/E_{fr})^P`$ subcascades ($P=1$, rounded at random), with energies drawn from $D(\varepsilon)\propto\varepsilon^{-Q(E)}$ on $`(0,E_{fr}]`$, $Q$ linear in $\log E$ from 0.68 at 300 keV to 0.93 at 3 MeV.

The vacancy law is Sand et al.'s assumption (no fitted vacancy law exists), and the construction as printed places only $2E(1-Q)/(2-Q)$ of a primary's energy in subcascades; both are followed as published and stated in `PLAN.md` (B9).

**Element data** (`parameters/elements.json`, decision D4; since 2.0.86 each material datum is a record of the materials store, `data/materials/<material>/records/<property>/binary_collision.yaml`, which the row names by its address). Every row has a value, unit, range, source and basis. For W: $Z=74$, $M=183.84$ u, $n=6.306\times10^{28}$ m$^{-3}$ (from 19.25 g cm$^{-3}$), $`E_s=8.79`$ eV (sublimation energy as tabulated by Eckstein, recalled), $`E_b=0`$ (RustBCA's convention), $`E_c=3`$ eV (RustBCA), $`E_d=90`$ eV, $`c_k=1`$ (uncalibrated Lindhard-Scharff; calibration is open decision D3). The table also holds C and O as targets and H, D, T, He, Ar, Cu and W as projectiles, and the Yamamura parameters of the reference sputtering law. A case may override an element's $`E_s`$, $`E_b`$, $`E_c`$ or $`E_d`$ (`Case.element_overrides`).

**Default physics** (`model/case_description.py`, class `Physics`): potential `kr_c`, scattering integral `mendenhall_weller`, Newton root finder (tolerance $10^{-6}$ on the squared step, 100 iterations), stopping `nonlocal`, flight `liquid`, no high-energy free flight, weak collision order 0, barrier `planar`, surface binding `target`, bulk binding `individual`, recoils tracked, replacement `none`.

## Numerical formulation

Each history is a Monte Carlo march (`physics/transport.hpp`, after RustBCA's `bca.rs`, `particle.rs`, `material.rs`, `geometry.rs`). One step: draw the collision geometry (an azimuth per collision, the free path and the impact parameters, or Biersack and Haggmark's high-energy flight); place the partner and draw its species; collide (`physics/scattering.hpp`) when the partner is in the solid; advance by $\ell$ plus the change of the asymptotic deflection; apply the electronic loss (`physics/stopping.hpp`); test the boundary (left below $x=-10w$, stopped if $`E\lt E_c`$, refracted or reflected at the barrier); push recoils.

The closest approach solves $x-\phi(x)/\varepsilon-\beta^2/x=0$ in reduced units $`x=r_0/a`$, $\beta=p/a$, by Newton's method from Mendenhall and Weller's guess ($`\varepsilon\gt 5`$) or from $\beta$. The deflection is computed by one of four rules: Mendenhall and Weller's four-point rule (the default), $N$-point Gauss-Mehler with RustBCA's nodes $\cos((2i-1)\pi/(4N))$, five-point Gauss-Legendre after $u\to1-u^2$, or Biersack and Haggmark's magic formula in RustBCA's form, $`\Delta=AG(R_0-B)/(1+G)`$, $`G=(C_5+\varepsilon)/(C_4+\varepsilon)\,(\sqrt{1+A^2}-A)`$, which differs from the plan's form (`PLAN.md`, B1) and is undefined for Lenz-Jensen and Coulomb.

Random numbers come from Philox-4x32-10 (`solvers/stochastic/common/include/aimms/stochastic/philox.hpp`), keyed by (seed, history), with stream 0 for the transport, 1 for the source and 2 for the clusters, so history $k$ of a seed is the same on every backend. The backends are serial, OpenMP (blocks of consecutive histories joined in order) and Kokkos (a history-based and an event-based kernel; Serial, OpenMP, Threads and CUDA spaces). Tallies are integers and 64-bit fixed point at $10^{-6}$ eV, so their sums do not depend on order (`physics/tallies.hpp`). The source (`physics/source.hpp`) draws species mixtures, mono, tabulated or sheath-Maxwellian energies (normal part $\mathrm{Exp}(kT)$ plus the sheath shift, tangential part $\mathrm{Exp}(kT)$, $`\cos\theta=\sqrt{(E_n+\text{shift})/E}`$), fixed, cosine ($\cos\theta=\sqrt{u}$) or tabulated angles, and point, Gaussian or top-hat spots.

The driver (`model/simulation_driver.py`, `model/transport_runner.py`) maps a case onto the compiled module and reduces the per-history rows to the summary. Without recoils the histories are independent and the error of a mean is the standard error over histories; $`\Delta R_p`$ has the error $s/\sqrt{2(n-1)}$. RustBCA, which does not tie a displacement to its history, runs in 20 batches for cascade comparisons.

## Verification

Tests are in `validation/tests/transport/binary_collision_cascades/` (locks in `reference/`) and `validation/tests/solvers/stochastic/test_binary_collision_*.py` (lock `validation/tests/solvers/stochastic/reference/binary_collision_kernel_cases.json`). Comparisons with RustBCA v3.0.0 follow the plan's family rule: each mean within three combined standard errors (the failures within the 99.9 % binomial bound), KS and AD at 1 %, and none grossly off.

| Test | Checks | Lock |
|---|---|---|
| `test_binary_collision_kernels.py`, `test_rustbca_kernel_comparison.py` | Rutherford to $10^{-10}$; Mendenhall-Weller, Gauss-Mehler and magic equal to RustBCA's kernel to round-off; every integral within its stated accuracy of a converged Gauss-Mehler; energy and momentum to $10^{-12}$; Philox known answers | `binary_collision_kernel_cases.json`, `rustbca_kernel_comparison.json` |
| `test_binary_collision_transport.py`, `test_rustbca_transport_comparison.py` | stopping laws against closed forms ($10^{-13}$); the stopping-only march against its recursion; 100 transport cases | `rustbca_transport_comparison.json` |
| `test_binary_collision_surface.py`, `test_rustbca_reflection_comparison.py` | barriers against their closed forms; 455 reflection cases; $`R_N`$ against Thomas, Janev and Smith within its stated 30 % (D at 30 and 100 keV outside, stated) | `rustbca_reflection_comparison.json` |
| `test_binary_collision_cascade.py`, `test_rustbca_cascade_comparison.py` | exact vacancy balance; energy to $10^{-12}$; NRT and arc-dpa against closed forms ($10^{-14}$); 23 cascade cases | `rustbca_cascade_comparison.json` |
| `test_rustbca_sputtering_comparison.py`, `test_sputtering_laws_and_experiments.py` | 120 sputtering cases; Thompson's peak; W self-sputtering against Hechtl et al. and Wu and Hechtl; D on W within 30 % of the revised Bohdansky fit (IPP 9/82) from $`1.5E_{th}`$ | `rustbca_sputtering_comparison.json`, `sputtering_experiments.json` |
| `test_binary_collision_openmp.py`, `test_binary_collision_kokkos.py` | bit-identical to serial; tallies equal to their recount | |
| `test_binary_collision_sources.py`, `test_rustbca_geometry_comparison.py` | drawn source laws, spot translation, lateral symmetry; 22 oblique and layered cases | `rustbca_geometry_comparison.json` |
| `test_cascade_clusters.py` | sizes against $n^{-S}$ by chi-square; equal vacancy and interstitial content per primary; mean pairs Setyawan's law to $10^{-13}$; the port record round-trips; the 3.4 MeV Cu-on-W damage source | `cu_on_w_damage_source.json` |
| `test_simulation_driver.py`, `test_case_description.py`, `test_material_data.py`, `test_rustbca_harness.py` | the driver's histories equal the runner's; every CPU backend the same run; case and table validation; the base cases | `rustbca_base_cases.json` |

The reference run (He at 3 keV on W, with recoils) is in `simulations/reference_output/he_on_w_3kev/`.

## Assumptions and limits

- The BCA itself: one collision partner at a time (weak simultaneous collisions optional), elastic collisions with electronic loss treated separately, straight flights between collisions. It is accurate above some tens of eV for W under hydrogen isotopes and helium; comparisons near threshold are stated as such.
- Targets are amorphous (no channeling), laterally uniform and static: no change of composition with fluence (stage B11). Bounded 2D and 3D geometries are not built.
- Potentials are purely repulsive; attractive-repulsive potentials are stage B12.
- Electronic stopping is uncalibrated Lindhard-Scharff ($`c_k=1`$, decision D3); the 3.4 MeV Cu-on-W range is shorter than SRIM's damage profile suggests.
- Several table values are marked "recalled" (since 2.0.86 their store records carry the tag `recall`, the author's decision of 2026-12-11) and are to be checked against their sources (W's $`E_s`$ and $`E_d`$, the compound densities). C and O have no displacement energy yet, so compounds are not in the cascade comparisons.
- The cluster model is that of pure W from MD papers that leave parts open (vacancy size law, prefactor, cut-off, $P$, $Q(E)$); it starts at 0.5 keV, below the energy of most light-ion primaries.
- TRIM's replacement rule is an option whose exact statement is to be checked against the SRIM book; RustBCA's deep-recoil suppression is not implemented.
- A recoil that overflows a lane's stack ends its history incomplete. The CUDA backend is checked on Colab only.

## References

- J. T. Drobny, D. Curreli, RustBCA: a high-performance binary-collision-approximation code for ion-material interactions, J. Open Source Softw. 6 (2021) 3298. doi:[10.21105/joss.03298](https://doi.org/10.21105/joss.03298)
- RustBCA documentation, the lcpp-org/RustBCA wiki on GitHub (https://github.com/lcpp-org/RustBCA/wiki), read 2026-10-24; no DOI.
- M. T. Robinson, I. M. Torrens, Computer simulation of atomic-displacement cascades in solids in the binary-collision approximation, Phys. Rev. B 9 (1974) 5008. doi:[10.1103/PhysRevB.9.5008](https://doi.org/10.1103/PhysRevB.9.5008)
- W. Eckstein, Computer Simulation of Ion-Solid Interactions, Springer, 1991. doi:[10.1007/978-3-642-73513-4](https://doi.org/10.1007/978-3-642-73513-4)
- J. P. Biersack, L. G. Haggmark, A Monte Carlo computer program for the transport of energetic ions in amorphous targets, Nucl. Instrum. Methods 174 (1980) 257. doi:[10.1016/0029-554X(80)90440-1](https://doi.org/10.1016/0029-554X(80)90440-1)
- J. P. Biersack, J. F. Ziegler, Refined universal potentials in atomic collisions, Nucl. Instrum. Methods 194 (1982) 93. doi:[10.1016/0029-554X(82)90496-7](https://doi.org/10.1016/0029-554X(82)90496-7)
- G. Molière, Theorie der Streuung schneller geladener Teilchen I, Z. Naturforsch. A 2 (1947) 133. doi:[10.1515/zna-1947-0302](https://doi.org/10.1515/zna-1947-0302)
- W. D. Wilson, L. G. Haggmark, J. P. Biersack, Calculations of nuclear stopping, ranges, and straggling in the low-energy region, Phys. Rev. B 15 (1977) 2458. doi:[10.1103/PhysRevB.15.2458](https://doi.org/10.1103/PhysRevB.15.2458)
- M. H. Mendenhall, R. A. Weller, Algorithms for the rapid computation of classical cross sections for screened Coulomb collisions, Nucl. Instrum. Methods Phys. Res. B 58 (1991) 11. doi:[10.1016/0168-583X(91)95672-Z](https://doi.org/10.1016/0168-583X(91)95672-Z)
- M. H. Mendenhall, R. A. Weller, An algorithm for computing screened Coulomb scattering in Geant4, Nucl. Instrum. Methods Phys. Res. B 227 (2005) 420. doi:[10.1016/j.nimb.2004.08.014](https://doi.org/10.1016/j.nimb.2004.08.014)
- J. Lindhard, M. Scharff, Energy dissipation by ions in the keV region, Phys. Rev. 124 (1961) 128. doi:[10.1103/PhysRev.124.128](https://doi.org/10.1103/PhysRev.124.128)
- O. S. Oen, M. T. Robinson, Computer studies of the reflection of light ions from solids, Nucl. Instrum. Methods 132 (1976) 647. doi:[10.1016/0029-554X(76)90806-5](https://doi.org/10.1016/0029-554X(76)90806-5)
- M. J. Norgett, M. T. Robinson, I. M. Torrens, A proposed method of calculating displacement dose rates, Nucl. Eng. Des. 33 (1975) 50. doi:[10.1016/0029-5493(75)90035-7](https://doi.org/10.1016/0029-5493(75)90035-7)
- M. T. Robinson, Basic physics of radiation damage production, J. Nucl. Mater. 216 (1994) 1. doi:[10.1016/0022-3115(94)90003-5](https://doi.org/10.1016/0022-3115(94)90003-5)
- K. Nordlund et al., Improving atomic displacement and replacement calculations with physically realistic damage models, Nat. Commun. 9 (2018) 1084. doi:[10.1038/s41467-018-03415-5](https://doi.org/10.1038/s41467-018-03415-5)
- R. E. Stoller et al., On the use of SRIM for computing radiation damage exposure, Nucl. Instrum. Methods Phys. Res. B 310 (2013) 75. doi:[10.1016/j.nimb.2013.05.008](https://doi.org/10.1016/j.nimb.2013.05.008)
- A. E. Sand, S. L. Dudarev, K. Nordlund, High-energy collision cascades in tungsten: dislocation loops structure and clustering scaling laws, EPL 103 (2013) 46003. doi:[10.1209/0295-5075/103/46003](https://doi.org/10.1209/0295-5075/103/46003)
- W. Setyawan et al., Cascade morphology transition in bcc metals, J. Phys.: Condens. Matter 27 (2015) 225402. doi:[10.1088/0953-8984/27/22/225402](https://doi.org/10.1088/0953-8984/27/22/225402)
- A. De Backer et al., Subcascade formation and defect cluster size scaling in high-energy collision events in metals, EPL 115 (2016) 26001. doi:[10.1209/0295-5075/115/26001](https://doi.org/10.1209/0295-5075/115/26001)
- A. De Backer et al., Primary damage in tungsten using the binary collision approximation, molecular dynamic simulations and the density functional theory, Phys. Scr. T167 (2016) 014018. doi:[10.1088/0031-8949/T167/1/014018](https://doi.org/10.1088/0031-8949/T167/1/014018)
- E. W. Thomas, R. K. Janev, J. Smith, Scaling of particle reflection coefficients, Nucl. Instrum. Methods Phys. Res. B 69 (1992) 427. doi:[10.1016/0168-583X(92)95298-6](https://doi.org/10.1016/0168-583X(92)95298-6)
- P. Sigmund, Theory of sputtering. I, Phys. Rev. 184 (1969) 383. doi:[10.1103/PhysRev.184.383](https://doi.org/10.1103/PhysRev.184.383)
- M. W. Thompson, II. The energy spectrum of ejected atoms during the high energy sputtering of gold, Philos. Mag. 18 (1968) 377. doi:[10.1080/14786436808227358](https://doi.org/10.1080/14786436808227358)
- J. Bohdansky, A universal relation for the sputtering yield of monatomic solids at normal ion incidence, Nucl. Instrum. Methods Phys. Res. B 2 (1984) 587. doi:[10.1016/0168-583X(84)90271-4](https://doi.org/10.1016/0168-583X(84)90271-4)
- Y. Yamamura, H. Tawara, Energy dependence of ion-induced sputtering yields from monatomic solids at normal incidence, At. Data Nucl. Data Tables 62 (1996) 149. doi:[10.1006/adnd.1996.0005](https://doi.org/10.1006/adnd.1996.0005)
- W. Eckstein, R. Preuss, New fit formulae for the sputtering yield, J. Nucl. Mater. 320 (2003) 209. doi:[10.1016/S0022-3115(03)00192-2](https://doi.org/10.1016/S0022-3115(03)00192-2)
- W. Eckstein, C. Garcia-Rosales, J. Roth, W. Ottenberger, Sputtering Data, report IPP 9/82 (1993); cited in `PLAN.md` (B5) without a DOI.
- J. K. Salmon, M. A. Moraes, R. O. Dror, D. E. Shaw, Parallel random numbers: as easy as 1, 2, 3, SC11, ACM, 2011. doi:[10.1145/2063384.2063405](https://doi.org/10.1145/2063384.2063405)
