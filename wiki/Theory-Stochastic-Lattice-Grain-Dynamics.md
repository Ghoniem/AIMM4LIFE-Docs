# Stochastic lattice grain dynamics: theory

The model represents a polycrystal as a label per site of a periodic square (2D) or simple cubic (3D) lattice and evolves it as a jump process of single-site flips (Potts and kinetic Monte Carlo) with rates in physical time. It is the second independent method for curvature-driven grain growth beside the boundary-network vertex model (stage 3 of the grain-growth and recrystallization plan, release 0.2.5), and it carries the lattice recrystallization of stage 4 (release 0.4.6). For the driver, options and records see [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md). The code is in `material_models/continua/polycrystal_stochastic_lattice_dynamics/`, and the two marches are in `solvers/stochastic/monte_carlo/lattice_march/`.

## State and variables

| Symbol | Meaning |
|---|---|
| $`q_i`$ | the grain label of site $i$; sites are numbered in C order of the array shape |
| $`e_i`$ | the stored energy of site $i$, in units of the bond energy $J$ |
| $\mathcal N(i)$ | the neighbor shell of site $i$, one of `first`, `second`, `third` |
| $c(q)$ | the orientation class of label $q$ (one class per orientation; all labels in one class without classes) |
| $s(q)$ | the stored energy of grain $q$ |
| $Q$ | the number of labels |

The three shells and their colorings (used by the colored update):

| Shell | 2D neighbors | 3D neighbors | Colors (2D; 3D) |
|---|---|---|---|
| `first` | 4: $(\pm1,0)$ | 6: $(\pm1,0,0)$ | 2; 2 |
| `second` | 8: adds $(\pm1,\pm1)$ | 18: adds $(\pm1,\pm1,0)$ | 4; 8 |
| `third` | 12: adds $(\pm2,0)$ | 26: adds $(\pm1,\pm1,\pm1)$ | 9; 8 |

Grain boundaries are not objects of the state: they are the bonds between sites of unlike labels. The topology (sides, faces, contacts) is always measured with the first shell, whatever shell the dynamics use (`postprocessing/lattice_grain_measures.py`).

**Conserved quantities** (`APPLICATION.md`): the number of sites; with stored energy, the energy left equals the stored energy of the unswept sites exactly.

## Governing equations

### Energy

The energy is the Potts Hamiltonian with class-dependent bond energies and a stored energy per site:

```math
H=\frac12\sum_i\sum_{j\in\mathcal N(i)}J(q_i,q_j)+\sum_i e_i,\qquad J(q,q)=0,\qquad J(q,q')=J\,E_{c(q)c(q')}
```

with $E$ a symmetric $K\times K$ table over the $K$ orientation classes ($E\equiv1$ without classes). The factor $\tfrac12$ cancels the double count of each bond. A flip of site $i$ from $q$ to $q'$ changes the energy by

```math
\Delta H=\sum_{j\in\mathcal N(i)}\bigl[J(q',q_j)-J(q,q_j)\bigr]+\bigl(s(q')-e_i\bigr)
```

Without classes and stored energy this is $`\Delta H=J\,(n_q-n_{q'})`$, with $`n_q`$ the number of neighbors of site $i$ that carry label $q$. When grain $q'$ takes a site over, the site's stored energy becomes $s(q')$: a moving boundary removes the stored dislocations it sweeps (Raabe's rule, as stated in the plan). With $`e_i=s(q_i)`$ everywhere the stored energy is a function of the state and the flips are symmetric.

### The jump process

A flip $(i,q')$ is a channel of a continuous-time jump process on the label map. Its rate is a site mobility times the fraction of attempts that the energy change lets through:

```math
w(i\to q')=\nu\;m(q,q')\;p(q'\mid i)\;A(\Delta H)
```

with $\nu$ the attempt frequency of a site (the unit of time), $`m(q,q')=M_{c(q)c(q')}`$ the relative mobility of the boundary the flip moves (1 without classes), $p$ the proposal weight and $A$ the acceptance. The probability $P(s,t)$ of label map $s$ then obeys the master equation with generator $G$ built from these rates; the model does not form $G$ except in the $3\times3$ verification cases (V3.1).

### Detailed balance

With a symmetric mobility table and symmetric proposals, every acceptance below satisfies $A(\Delta)/A(-\Delta)=e^{-\Delta/kT}$, so

```math
\frac{w(s\to s')}{w(s'\to s)}=\exp\!\left[-\frac{H(s')-H(s)}{kT}\right]
```

for every pair of states that both have the channel. With `all_labels` every channel has its reverse and the Boltzmann distribution $\pi\propto e^{-H/kT}$ is stationary. With `neighbor_labels` the reverse of a flip is missing when the old label no longer appears among the site's neighbors (a single-site island): the pairs that exist obey the ratio, but $\pi$ is not stationary.

### The shrinking grain and the physical clock

One grain of radius $R$ in a matrix shrinks by the continuum law

```math
R^2=R_0^2-2(d-1)\,M\gamma\,t
```

with $d$ the dimension, $M$ the boundary mobility and $\gamma$ the boundary energy. The lattice's reduced mobility $`k=(M\gamma)_{\mathrm{lattice}}`$, in sites$^2$ per unit of lattice time, is measured from this law (V3.3). A lattice of spacing $a$ then moves boundaries at $`k\,a^2\nu`$ per unit curvature, and equating this to the physical $M\gamma$ gives the clock

```math
\nu=\frac{M\gamma}{k\,a^2},\qquad t_{\mathrm s}=\frac{t_{\mathrm{lattice}}}{\nu}
```

Monte Carlo steps are never the clock. $M(T)$ comes from the class vocabulary's Arrhenius law at the physical temperature and $\gamma$ is its high-angle energy (`model/physical_time.py`).

## Rate laws, constitutive laws and parameters

**Acceptances.** Three, by name, each obeying detailed balance with respect to $e^{-H/kT}$:

```math
A_{\mathrm{metropolis}}=\min\bigl(1,e^{-\Delta/kT}\bigr),\qquad
A_{\mathrm{glauber}}=\frac{1}{1+e^{\Delta/kT}},\qquad
A_{\mathrm{symmetric}}=e^{-\Delta/2kT}
```

At $kT=0$ Metropolis accepts $\Delta\le0$ and Glauber accepts $`\Delta\lt 0`$ and half of $\Delta=0$. $kT$ is the lattice temperature in units of $J$ (option `LATTICE.temperature`, default 0.5): a numerical parameter that roughens boundaries and reduces lattice anisotropy, not the physical temperature, which enters through the mobility.

**Proposals.** `neighbor_labels` gives weight 1 to each distinct label held by a neighbor: only boundary sites have channels, and grains neither nucleate nor coalesce. `all_labels` gives weight $1/(Q-1)$ to each of the other labels (the $Q$-state Potts model). The labels absent from the neighborhood all have $`\Delta H=J\,n_q`$, so they form one composite channel of weight $`(Q-1-d_i)/(Q-1)`$, with $`d_i`$ the number of distinct unlike neighbor labels; when it fires, one of them is drawn uniformly by rejection (Hassold and Holm).

**Site fields from the vocabulary** (`model/site_fields.py`, task 3.5). The tables come from `material_models/classes/polycrystal_grain_dynamics/vocabulary/`, so no law is written twice:

| Table | Law |
|---|---|
| $`\theta_{ab}`$ | disorientation angle of each class pair from `misorientation_angle` (cubic or hexagonal symmetry) |
| $`E_{ab}=\gamma(\theta_{ab})/\gamma_m`$ | Read–Shockley boundary energy, normalized by the high-angle value $`\gamma_m`$ |
| $`M_{ab}=M(\theta_{ab},T)/M_{\max}`$ | Arrhenius mobility with Humphreys's low-angle factor, normalized |
| $s(q)$ | stored energy $\alpha\mu b^2\rho$ of each grain, converted to units of $J$ per site |

Two grains of one class have $\theta=0$ and zero boundary energy, so where they touch they act as one grain.

**Boundary energy from bond counting.** A stored energy needs $J$ in joules. At $kT=0$ a flat boundary of unit normal $\mathbf n$ cuts

```math
g(\mathbf n)=\sum_{\mathbf d\in\mathcal N,\ \mathbf n\cdot\mathbf d\gt 0}\mathbf n\cdot\mathbf d
```

bonds per site area, so $\gamma=J\bar g/a^{d-1}$ with $\bar g$ the mean over inclinations, and a site's stored energy in units of $J$ is $`e_s\,a\,\bar g/\gamma`$. For the first square shell $g=\lvert\cos\theta\rvert+\lvert\sin\theta\rvert$, $\bar g=4/\pi$ and $`g_{\max}/g_{\min}=\sqrt2`$. This is the $T=0$ estimate; the plan's stage 5 (V5.1) is to replace it by a flat-boundary calibration.

**Parameter files.**

- `parameters/benchmark_units.json`: $\gamma=1$, $M=1$, $a=1$ ("benchmark unit"; no material is represented).
- `parameters/lattice_mobility_calibration.json`: the measured reduced mobilities $k$ with their standard errors, one entry per (dimension, shell, $kT$, rate law, proposal, march), written by the lock script from the V3.3 shrinking-grain runs (Metropolis, `neighbor_labels`; eight seeds each). For example the 2D first shell at $kT=0$ gives $k=0.632\pm0.008$ and the 2D second shell at $kT=0$ gives $k=1.255\pm0.011$. A setting without an entry has no clock in seconds.

**Recrystallization (stage 4, `model/recrystallization.py`).** One-site nuclei are placed in a deformed map of prior grains with stored energy $H$. Two classes, deformed and recrystallized, with $m(\text{deformed},\text{deformed})=0$ (prior boundaries do not move), $m(\text{deformed},\text{recrystallized})=1$, and $m(\text{recrystallized},\text{recrystallized})$ set by the option `coarsening` (0 by default). A one-site nucleus grows at $kT=0$ only if $`H\gt (z-2)J`$, with $z$ the size of the shell (6 J in the 2D second shell, 16 J in 3D); `run` refuses a smaller $H$ at $kT=0$. Nucleation is `site_saturated` or `constant_rate` (Poisson draws at the start of each segment, each segment a restart of the Markov march); placement is `random` or `boundaries`.

## Numerical formulation

The kernels are C++ (`model/site_lattice.*`, `model/flip_rates.*`, `model/portable_arithmetic.*`), compiled with the marches into the pybind11 module `lattice_dynamics_kernels` through the compiled-solver bridge or the CMake option `AIMMS_BUILD_STOCHASTIC_LATTICE`.

### Residence-time march (`residence_time_march.*`, task 3.2)

Each site carries its activity $`a_i=\sum_{q'}w(i\to q')`$, and $`A=\sum_i a_i`$. One event:

1. **Waiting time.** One uniform $`u_0`$ gives $`E=-\log(1-u_0)`$ and the next event at $t+E/A$. A waiting time that passes the requested end time is discarded, the clock is set to the end time, and the next call draws afresh. This is the draw order of the engine's `GillespieDirect`, exact by memorylessness.
2. **Composition.** Sites are grouped by the binary exponent of their activity: group $g$ holds $`2^{g-1}\lt a_i\le2^g`$ (from `frexp`). One uniform $`u_1A`$ picks the group by a scan of the nonempty groups (Slepoy, Thompson and Plimpton).
3. **Rejection.** A member is drawn uniformly ($`u_2`$) and accepted if $`u_3\,2^g\le a_i`$; the acceptance is above $\tfrac12$, so the expected cost per event does not depend on the number of sites.
4. **Channel.** One uniform $`u_4a_i`$ picks the site's channel in the order of the shell's offsets.
5. **Update.** The label and stored energy of the site change; the activities of the site and its $z$ neighbors are recomputed and moved between groups.

The group sums are updated incrementally and summed again from their members every 65 536 events, to bound round-off.

### Colored update (`colored_sweep.*`, task 3.3)

No two sites of one color are neighbors. The generator is split by color, $`L=\sum_c L_c`$, and one sweep of duration $\Delta t$ applies the Lie–Trotter product

```math
e^{\Delta t\,L_0}\,e^{\Delta t\,L_1}\cdots
```

Under $`L_c`$ the sites of color $c$ evolve independently with their channels fixed, so in the pass of color $c$ a site of activity $a$ fires with the exact probability $1-e^{-a\Delta t}$ and picks its channel in proportion to the rates. The splitting error is first order in $\Delta t$ (option `MARCH.time_step`, default 0.1 in units of $1/\nu$). The pass over a color is an OpenMP loop. The $k$-th draw of site $i$ in sweep $s$ is a three-round splitmix64 hash of $(\text{seed},s,4i+k)$, so a run is bit-identical for any number of threads and any schedule. Each axis must be divisible by the color period.

### Hybrid mode (task 3.4)

`interior="frozen"` gives no channel to a site whose neighbors all carry its label. With `neighbor_labels` an interior site has no channel anyway, so the frozen interior gives the same bits; with `all_labels` it is an approximation whose own master equation is checked exactly (a V3.1 case).

### Portable arithmetic

The generator is splitmix64 with uniforms $`(x\gg11)\,2^{-53}`$. $\exp$ and $\log$ are written with IEEE additions, multiplications and divisions only (Cody–Waite reduction and a degree-13 Taylor polynomial; $`2\,\mathrm{atanh}`$ of $f/(2+f)$ to $s^{23}$), within $2.2\times10^{-16}$ relative of the library functions. No `std::` distribution and no library $\exp$ or $\log$ is in a locked path; the build passes `-ffp-contract=off` (MSVC `/fp:precise`), and tables given to a locked run are dyadic. The locked runs therefore repeat to the bit on Linux, macOS and Windows.

## Verification

Tests are in `validation/tests/continua/polycrystal_stochastic_lattice_dynamics/`; records are in its `reference/` folder, written by `scripts/lock_lattice_references.py`. Every compiled test skips when the solver is not built.

| Test | What it checks | Measured (report) |
|---|---|---|
| `test_master_equation_against_the_ensemble` (`test_master_equation.py`) | V3.1: the exact master equation of periodic $3\times3$ lattices ($2^9$ or $3^9$ states, built in NumPy, no code shared with C++) against $10^5$ C++ runs, five cases, Pearson $\chi^2$ at 1 % | $p=0.43$ to 0.97 |
| `test_detailed_balance_of_the_flip_rates` (same file) | V3.2: every paired rate ratio against $e^{-\Delta H/kT}$; Boltzmann stationary with `all_labels` | $2.2\times10^{-16}$; $3\times10^{-18}$ |
| `test_locked_run`, `test_lock_manifest_names_a_clean_commit` (`test_locked_runs.py`) | eleven locked runs (`reference/lattice_locks.npz`): both marches, 2D and 3D, every shell, the three rate laws, the composite channel, the frozen interior, classes with stored energy; labels, event and rejection counts, flips and random state exactly, energies to $10^{-12}$ | bit-identical on three platforms |
| `test_colored_update_is_independent_of_the_thread_count`, `test_resum_keeps_the_running_activity_exact_to_round_off` (same file) | V3.7 thread independence; the running activity against a fresh sum to $10^{-10}$ | identical on 1, 2, 4 threads |
| `test_hybrid_mode.py` | the frozen interior with `neighbor_labels` changes nothing; with `all_labels` it is recorded | |
| `test_shrinking_grain_is_linear_and_within_the_anisotropy_band`, `test_calibration_file_equals_the_record`, `test_one_shrinking_case_reruns_to_the_record` (`test_recorded_studies.py`) | V3.3 (`reference/shrinking_grain.json`): $R^2(t)$ residual within 3 % of $`R_0^2`$, slope inside the lattice-anisotropy band; the calibration file equals the record | $\le1.7$ % (2D), $\le0.8$ % (3D); 128/128 in band |
| `test_colored_update_converges_at_first_order` (same file) | V3.3: colored update against the residence-time march (`reference/shrinking_colored.json`) | excess ratio 0.49 on halving $\Delta t$ |
| `test_normal_growth_window_and_fits_follow_the_fixed_criterion`, `test_normal_growth_exponent` (same file) | V3.4 (`reference/normal_growth.json`): 2D $2048^2$ and 3D $256^3$, three seeds, against $0.49\pm0.02$ and $0.48\pm0.04$ | log–log 0.463 to 0.477 (2D), 0.465 to 0.468 (3D); short by its rule |
| `test_lattice_pinning_trend_is_recorded`, `test_vertex_comparison_is_recorded`, `test_parallel_update_is_reproducible_and_its_scaling_recorded` (same file) | V3.5, V3.6, V3.7 records | see [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md) |
| `test_recrystallization.py` | stage 4: volume kept, seed reproduction, boundary nuclei placement, the $`H\gt (z-2)J`$ refusal, KJMA with the lattice's own growth law, V4.1, V4.2, V4.4 records (`reference/recrystallization_kinetics.json`) | |

Tolerances of the recorded studies (author decision, 2026-10-22): windows exactly, float measures and log–log exponents to $10^{-9}$, the V3.4 offset-power exponent (an iterative fit) to $10^{-4}$ of each fit's standard error. `AIMMS_LATTICE_FULL=1` reruns the shrinking-grain calibration of one setting (`test_full_rerun_of_a_calibration_setting`). Nothing is compared with experiment.

## Assumptions and limits

- Square and simple cubic lattices only (no triangular, fcc or random grid); periodic boundaries only.
- The physical clock rests on the shrinking-grain calibration of each setting; settings without a calibration have no clock in seconds. The colored update's rate depends on its time step and has no calibration in the file.
- The stored-energy conversion to units of $J$ is the $T=0$ bond-counting estimate, not a flat-boundary calibration.
- `all_labels` takes neither orientation classes nor stored energy. With `neighbor_labels` single-site islands have no reverse flip, so the Boltzmann distribution is not stationary.
- The colored update is first order in its time step (Lie–Trotter).
- V3.4 is short by its rule in both dimensions; the report states that longer windows (about $512^3$ sites in 3D) would be needed.
- The excess of $`\sigma_n`$ (the spread of the number of sides) over the vertex model in V3.6, 0.09 to 0.10, has no established cause.
- In recrystallization the prior boundaries are frozen: recovery and grain growth of the deformed state are not part of the model. The Avrami exponents above $d$ come from the lattice's own (Eden-like) growth law, not from a failure of KJMA (`APPLICATION.md`).
- A resumed normal-growth run is statistically, not bitwise, equal to an uninterrupted one.
- The model holds verbatim copies of the vertex model's `grain_statistics.py` and `self_similarity.py`; their promotion to the class tier is open.
- The form of the offset power law used in the V3.4 fits is not written out in the report or the model's documents (it is in the copied `self_similarity.py`).

## References

From `docs/Papers/polycrystal_stochastic_lattice_dynamics/stochastic_lattice_grain_growth.bib`:

- P. S. Sahni, G. S. Grest, M. P. Anderson, D. J. Srolovitz, "Kinetics of the Q-state Potts model in two dimensions", *Phys. Rev. Lett.* 50 (1983) 263–266, doi:10.1103/physrevlett.50.263.
- M. P. Anderson, D. J. Srolovitz, G. S. Grest, P. S. Sahni, "Computer simulation of grain growth-I. Kinetics", *Acta Metall.* 32 (1984) 783–791, doi:10.1016/0001-6160(84)90151-2.
- D. J. Srolovitz, M. P. Anderson, P. S. Sahni, G. S. Grest, "Computer simulation of grain growth-II. Grain size distribution, topology, and local dynamics", *Acta Metall.* 32 (1984) 793–802, doi:10.1016/0001-6160(84)90152-4.
- G. S. Grest, M. P. Anderson, D. J. Srolovitz, "Domain-growth kinetics for the Q-state Potts model in two and three dimensions", *Phys. Rev. B* 38 (1988) 4752–4760, doi:10.1103/physrevb.38.4752.
- M. P. Anderson, G. S. Grest, D. J. Srolovitz, "Computer simulation of normal grain growth in three dimensions", *Philos. Mag. B* 59 (1989) 293–329, doi:10.1080/13642818908220181.
- E. A. Holm, J. A. Glazier, D. J. Srolovitz, G. S. Grest, "Effects of lattice anisotropy and temperature on domain growth in the two-dimensional Potts model", *Phys. Rev. A* 43 (1991) 2662–2668, doi:10.1103/physreva.43.2662.
- A. B. Bortz, M. H. Kalos, J. L. Lebowitz, "A new algorithm for Monte Carlo simulation of Ising spin systems", *J. Comput. Phys.* 17 (1975) 10–18, doi:10.1016/0021-9991(75)90060-1.
- G. N. Hassold, E. A. Holm, "A fast serial algorithm for the finite temperature quenched Potts model", *Comput. Phys.* 7 (1993) 97–107, doi:10.1063/1.168481.
- A. Slepoy, A. P. Thompson, S. J. Plimpton, "A constant-time kinetic Monte Carlo algorithm for simulation of large biochemical reaction networks", *J. Chem. Phys.* 128 (2008) 205101, doi:10.1063/1.2919546.
- J. Mitchell et al., "Parallel simulation via SPPARKS of on-lattice kinetic and Metropolis Monte Carlo models for materials processing", *Modelling Simul. Mater. Sci. Eng.* 31 (2023) 055001, doi:10.1088/1361-651x/accc4b.
- D. T. Gillespie, "A general method for numerically simulating the stochastic time evolution of coupled chemical reactions", *J. Comput. Phys.* 22 (1976) 403–434, doi:10.1016/0021-9991(76)90041-3.
- D. Raabe, "Scaling Monte Carlo kinetics of the Potts model using rate theory", *Acta Mater.* 48 (2000) 1617–1628, doi:10.1016/s1359-6454(99)00451-6.
- W. W. Mullins, "Two-dimensional motion of idealized grain boundaries", *J. Appl. Phys.* 27 (1956) 900–904, doi:10.1063/1.1722511.

Report: `docs/Papers/polycrystal_stochastic_lattice_dynamics/`. Class theory: "Stochastic lattice dynamics (stage 3)" in `docs/Papers/polycrystal_grain_dynamics/theory.tex`; plan: `docs/development_plans/grain_growth_and_recrystallization/sections/part1_lattice.tex`.
