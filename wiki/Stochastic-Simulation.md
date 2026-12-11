# Stochastic simulation

The stochastic formulation (PR–STOCH) compiles a declared network into a continuous-time Markov jump process on integer counts $`\mathbf{X} = \Omega\,\mathbf{c}`$, with $\Omega$ the system size. Each transition member is a channel $j$ with a change vector $`\boldsymbol\nu_j`$ and a propensity $`a_j(\mathbf{X})`$. This page describes the two solvers that sample the process. The formulation itself is on [Stochastic-Formulation](Stochastic-Formulation.md), and its relation to the rate equations on [From-the-Master-Equation-to-the-Mean-Field](From-the-Master-Equation-to-the-Mean-Field.md).

Both solvers advance all trajectories of an ensemble together, as rows of one array, and report densities $\mathbf{X}/\Omega$.

## Gillespie's direct method

**What it is for.** Exact sample paths: every event is simulated.

**Algorithm.** From the state $\mathbf{X}$ at time $t$, with $`a_0 = \sum_j a_j`$:

1. Draw the waiting time $\Delta t$ from the exponential distribution of rate $`a_0`$.
2. Draw the channel $j$ with probability $`a_j/a_0`$.
3. Set $t \leftarrow t + \Delta t$ and $`\mathbf{X} \leftarrow \mathbf{X} + \boldsymbol\nu_j`$.

**Output times.** A waiting time that would pass the next output time is discarded. The state is recorded at the output time and a new waiting time is drawn from there. The exponential distribution has no memory, so this is exact. It also makes the method exact for kernels that are constant between output times (rates tabulated by period).

**Kernels that vary in time.** By default (`time_dependence="held"`) a kernel that varies inside an output interval is held at its value at the last event. With `time_dependence="integrated"` the waiting time solves $`\int a_0(\mathbf{X}, s)\,ds = E`$ along time, to the relative tolerance `clock_tolerance`, using the event clock of the [hybrid solver](Hybrid-Execution.md). This is exact for any kernel continuous in time. The default stays `"held"` because the locked references were made with it. On a pulsed inflow the held ensemble is off by 12 standard errors and the integrated one by 1.6.

**Error.** None beyond sampling error. The cost is one iteration per event: 8,102 events per trajectory for the linear chain at $\Omega = 100$, 80 for the coagulation of 100 particles.

## Tau-leaping

**What it is for.** Many events per step, when single events are too many to follow.

**Algorithm.** Over a leap $\tau$ the propensities are frozen. Channel $j$ fires $`K_j`$ times and

```math
\mathbf{X} \leftarrow \mathbf{X} + \sum_j K_j\,\boldsymbol\nu_j .
```

How $`K_j`$ is drawn is the option `leap`:

| `leap` | Draw |
|---|---|
| `"poisson"` | $`K_j \sim \text{Poisson}(a_j\tau)`$ for every channel |
| `"binomial"` (default) | $`K_j \sim \text{Binomial}(N_j, p_j)`$ for a channel that consumes reactants; Poisson for a channel without reactants (an inflow) |

In the binomial leap, $`N_j`$ is the number of times the channel's reactants allow it to fire, so no channel can overdraw its own reactants. The probability is:

- **first-order channel** ($`a_j = k X`$, $`N_j = X`$): $`p_j = 1 - e^{-k\tau}`$. Each unit reacts independently, and this is the exact probability over the leap;
- **otherwise**: $`p_j = \min(1, a_j\tau/N_j)`$, whose mean $`a_j\tau`$ is that of the Poisson leap.

A leap that would still make a population negative (two channels draining one state) is rejected and retried with half the step, for the whole ensemble, up to `max_halvings` (60) times.

**Choosing the leap.** In order of precedence:

1. `tau`: a number, or a function `tau(t)`. The leap is then fixed.
2. Otherwise the bound of Cao, Gillespie and Petzold (2006), with the parameter `epsilon` (default 0.03):

```math
\tau = \min_i \left\{ \frac{\max(\epsilon X_i/g_i,\,1)}{\lvert\mu_i\rvert},\; \frac{\max(\epsilon X_i/g_i,\,1)^2}{\sigma_i^2} \right\},
\qquad \mu_i = \sum_j \nu_{ij}\,a_j, \quad \sigma_i^2 = \sum_j \nu_{ij}^2\,a_j .
```

Here $`g_i`$ is the highest order of a channel that consumes state $i$; it is $`2 + 1/(X_i - 1)`$ when that channel consumes $i$ twice, and 1 for a state no channel consumes. The bound keeps the change of every propensity over a leap to about a fraction $\epsilon$. The minimum is also taken over the trajectories, because the ensemble shares one time grid. `max_tau` caps the result. A leap never passes an output time.

## Leap bias and sampling error

A tau-leaping ensemble has two errors of different origin.

- **Sampling error** falls as $1/\sqrt{n}$ with the number of trajectories $n$.
- **Leap bias** is the error of the frozen propensities. It is first order in $\tau$: for fixed $\tau$ the mean of the method is the explicit Euler approximation of the mean of the jump process. More trajectories do not reduce it.

`TauLeaping.expected_path(system, initial, times)` separates the two. It runs the leap recursion with every random draw replaced by its expectation ($`a_j\tau`$, or $`N_j p_j`$ for a binomial channel), from $`\Omega\,\mathbf{c}(0)`$ without rounding, with the same leaps.

| Compare | Measures |
|---|---|
| the ensemble mean with the expected path | sampling error (and terms of order $1/\Omega$) |
| the expected path with the mean-field solution | leap bias, free of sampling error |

For a linear network the expected path is exactly the ensemble mean.

## Branching probabilities

A jump changes every population by an integer. A transition member whose product coefficients are not integers is admitted in one case: every coefficient is in $`(0, 1]`$ and they sum to 1. The coefficients are then branching probabilities. The member becomes one channel per product, each with the member's propensity times its coefficient. This is exact thinning of a Poisson process, and it leaves the mean field unchanged. Any other non-integer stoichiometry is refused.

## Conservation

Each conservation law keeps its accumulator, and every event adds $`\mathbf{w}\cdot\boldsymbol\nu_j`$ to it. The residual $`\mathbf{w}\cdot\mathbf{X}(t) - \mathbf{w}\cdot\mathbf{X}(0) - A_w(t)`$ is exactly zero along every trajectory, for both solvers.

## Exact references

Two benchmarks have exact stochastic solutions, computed from their master equations with `scipy.sparse.linalg.expm_multiply`.

**Reversible association, $A + B \rightleftharpoons C$** (`reversible_association.master_equation`). With $`a = a_0\Omega`$ and $`b = b_0\Omega`$, the count $x$ of C is a birth–death chain on $0 \ldots \min(a, b)$:

```math
x \to x + 1 \ \text{at}\ \frac{k_f (a - x)(b - x)}{\Omega},
\qquad
x \to x - 1 \ \text{at}\ k_r\,x .
```

**Constant-kernel coagulation** (`constant_kernel_coagulation.cluster_number_master_equation`). In the Marcus–Lushnikov process every pair of the $M$ clusters merges at the same rate, so $M$ is a pure-death chain from $`M = \nu_0\Omega`$:

```math
M \to M - 1 \ \text{at}\ \frac{\alpha\,M(M - 1)}{\Omega} .
```

As $\Omega \to \infty$, $`E[M]/\Omega`$ tends to Smoluchowski's total number.

The linear chain has a third exact reference: its counts are Poisson distributed (Jahnke and Huisinga 2007).

## Measured results

Measured with the Python specifications in ENNDS, from `docs/Papers/stochastic_dynamics/results.json` of the ENNDS repository (regenerated by its `make_figures.py`). The solvers moved to AIMMS unchanged, and their inherited tests run here unchanged.

| Test | Setting | Result |
|---|---|---|
| Linear chain, direct method | $\Omega = 100$, 2,000 trajectories | means within 2.3 standard errors; χ² $p = 0.98$ (A) and $0.84$ (B) against the Poisson law; conservation residual exactly 0 |
| Reversible association, direct method | $\Omega = 20$, 4,000 trajectories | mean within 2.6 standard errors of the master equation; χ² $p = 0.83$ |
| Mean-field limit, exact means | $\Omega = 10$ to $10^4$ | $\Omega \times$ bias goes from 0.0848 to 0.0842 (association) and from 0.3676 to 0.3307 (coagulation): the bias falls as $1/\Omega$ |
| Tau-leaping, fixed $\tau$ = 0.2, 0.1, 0.05, 0.025 | association, $\Omega = 50$, 40,000 trajectories per leap | bias 2.07, 1.05, 0.54, 0.26 molecules; ratios 1.97, 1.93, 2.05 per halving; the bias follows $`10.4\,\tau`$ |
| Direct method, same case | | bias $-0.057$ molecules, within its sampling error |
| Coagulation, direct method | 100 particles, 1,000 trajectories | number of clusters within 1.2 standard errors; χ² $p = 0.57$; mass residual 0; $`\nu_1`$ to $`\nu_4`$ within $`5.3\times10^{-3}\,\nu_0`$ of Smoluchowski's solution |
| Coagulation, tau-leaping, `epsilon = 0.03` | 300 trajectories | 270 leaps, 23 halvings; number of clusters within 1.9 standard errors; χ² $p = 0.88$ |
| Genealogy network, 1650–1800, tau-leaping | 300 trajectories per rule | 7,950 leaps, the same as the frozen study's own code; leap bias $8.8\times10^{-5}$ in the total population; two-sample $\lvert z\rvert \le 1.5$ against the frozen ensemble |

**A bias that was found and removed.** With the Euler probability $`p_j = k_j\tau`$ for first-order losses, the outflows of the genealogy network removed a fraction of about $`k_j\tau/2`$ too many persons per leap. After 150 years the total population was $6\times10^{-4}$ too low. The exact probability $1 - e^{-k\tau}$ removes it. The expected path separates a bias of this kind from the sampling error.

## Python specifications and C++ production solvers

The two Python solvers above, inherited from ENNDS, are the **executable specifications and locked references** of the methods. Since 0.3.0 each has a C++17 production solver beside it, held to the specification statistically.

| File | Contents |
|---|---|
| `aimms/engine/formulation/stochastic_jump_process.py` (engine) | `StochasticJumpProcess(system_size)`; channels, propensities, branching |
| `solvers/stochastic/gillespie/gillespie_direct.py` | `GillespieDirect(seed)`: the specification |
| `solvers/stochastic/gillespie/solver.py` | `GillespieSolver`, registry name `stochastic.gillespie`: the contract over `GillespieDirect`; its first `advance` is `GillespieDirect(seed).ensemble(...)` draw for draw |
| `solvers/stochastic/gillespie/compiled/gillespie_direct.hpp`, `compiled_solver.py` | the C++ solver (header only, `aimms::solvers::Solver`), pybind11 module `gillespie_direct_kernels`; `CompiledGillespieSolver`, registry name `stochastic.gillespie.compiled` |
| `solvers/stochastic/tau_leaping/tau_leaping.py` | `TauLeaping(tau, epsilon, max_tau, leap, max_halvings, seed)`; `expected_path`: the specification |
| `solvers/stochastic/tau_leaping/solver.py` | `TauLeapingSolver`, registry name `stochastic.tau_leaping` |
| `solvers/stochastic/tau_leaping/compiled/tau_leaping.hpp`, `compiled_solver.py` | the C++ solver, module `tau_leaping_kernels`; `CompiledTauLeapingSolver`, registry name `stochastic.tau_leaping.compiled` |
| `solvers/stochastic/common/event_simulation.py` | `EventSimulation` (the base class), `EnsembleRecord`: `mean`, `variance`, `standard_error`, `counts()` |
| `solvers/stochastic/common/include/aimms/stochastic/` | the C++ jump-process tables (`jump_process.hpp`), the exact binomial, Poisson and exponential samplers (`random_variates.hpp`), the ensemble bindings |

The ENNDS paths (`graph_state_dynamics/solver/stochastic_simulation/...`) are alias shims of these modules, and `from aimms.engine import GillespieDirect, TauLeaping` (or the shim's `graph_state_dynamics`) still works.

**How the C++ solvers are held.** The two implementations draw from different generators: NumPy's PCG64 in Python; one `std::mt19937_64` per trajectory in C++, seeded by SplitMix64 from the base seed (the seed of every trajectory is in `statistics()["seeds"]`). They are therefore compared statistically: the propensities are equal bit for bit, the ensembles meet the exact master-equation solutions below and the specification's own ensembles within declared tolerances, conservation is exact, and fixed-seed C++ counts are locked in `validation/tests/solvers/stochastic/reference/`. As in the specification, the C++ tau-leaping ensemble shares one time grid and one leap.

**What the C++ solvers cover.** Mass-action channels with kernels constant in time, and for tau-leaping a numeric `tau` or the bound. A system they cannot compile is refused at `bind` (`AdmissibilityError`); the Python specification solves it, including `time_dependence="integrated"`, a callable `tau(t)` and `expected_path`.

```python
from aimms.methods.stochastic.gillespie import CompiledGillespieSolver

solver = CompiledGillespieSolver().configure({"seed": 7, "trajectories": 1000, "output_times": times})
solver.bind(system, initial_densities, times[0]).advance(times[-1])
record = solver.ensemble_record()          # EnsembleRecord: samples (times, trajectories, unknowns)
```

`CompiledGillespieSolver.module()` builds `compiled/` through the compiled-solver bridge into the per-user cache (`~/.aimms/builds/solvers_stochastic_gillespie`; tau-leaping likewise); without CMake or a C++ compiler the registry lists the compiled variants as unavailable and their tests skip with the bridge's reason.

**A known property of tau-leaping** (both implementations): at small counts the bound is floored at one unit of change, $`\max(\epsilon X_i/g_i, 1)`$, so `epsilon` stops controlling the leap. Against the exact master equation of the reversible association at $\Omega = 20$ the bias is several standard errors of 4,000 trajectories at early times. Neither the inherited tests nor the new ones hold tau-leaping to that solution; they hold it to the linear chain's Poisson law, to the coagulation master equation, and to the specification.

Notes:

- A run is reproducible from its `seed`.
- Before every run the engine checks that the rate laws evaluate stacked trajectories row by row. A custom rate law must index state arrays with `[..., k]`.
- The formulation refuses auxiliary variables.
- No material model of AIMMS runs these solvers in production yet; the woven-composite model uses `GillespieDirect` for a verification network. The stochastic lattice of grain growth uses its own C++ kinetic Monte Carlo march (`solvers/stochastic/monte_carlo/lattice_march/`, [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md)).

## Tested by

- `validation/tests/test_stochastic_jump_process.py` (inherited, unchanged): propensities, branching channels, the Poisson law of the linear chain, the master equation of the association, the mean-field limit, coagulation with both solvers, the first-order bias of the leap, reproducibility, and the expected path.
- `validation/tests/solvers/stochastic/`: `test_stochastic_module_identity.py` (old and new paths are the same modules), `test_stochastic_contract_adapters.py` (the contract equals the legacy ensembles draw for draw), `test_stochastic_compiled_solvers.py` (the C++ solvers against the specification and the exact solutions).

The genealogy row of the table above is an ENNDS application; its test is in ENNDS, not in AIMMS.

## Read more

- The paper of the measured results: `docs/Papers/stochastic_dynamics/` in ENNDS.
- `solvers/stochastic/gillespie/README.md`, `solvers/stochastic/tau_leaping/README.md` and their `PLAN.md`.
- [Benchmarks-and-Exact-Solutions](Benchmarks-and-Exact-Solutions.md), [Hybrid-Execution](Hybrid-Execution.md), [Solvers](Solvers.md).
- D. T. Gillespie, "A general method for numerically simulating the stochastic time evolution of coupled chemical reactions," *Journal of Computational Physics* 22 (1976) 403–434.
- D. T. Gillespie, "Exact stochastic simulation of coupled chemical reactions," *The Journal of Physical Chemistry* 81 (1977) 2340–2361.
- D. T. Gillespie, "Approximate accelerated stochastic simulation of chemically reacting systems," *The Journal of Chemical Physics* 115 (2001) 1716–1733.
- Y. Cao, D. T. Gillespie and L. R. Petzold, "Efficient step size selection for the tau-leaping simulation method," *The Journal of Chemical Physics* 124 (2006) 044109.
- A. Chatterjee, D. G. Vlachos and M. A. Katsoulakis, "Binomial distribution based τ-leap accelerated stochastic simulation," *The Journal of Chemical Physics* 122 (2005) 024112.
- T. Tian and K. Burrage, "Binomial leap methods for simulating stochastic chemical kinetics," *The Journal of Chemical Physics* 121 (2004) 10356–10364.
- A. H. Marcus, "Stochastic coalescence," *Technometrics* 10 (1968) 133–143.
- A. A. Lushnikov, "Coagulation in finite systems," *Journal of Colloid and Interface Science* 65 (1978) 276.
- T. Jahnke and W. Huisinga, "Solving the chemical master equation for monomolecular reaction systems analytically," *Journal of Mathematical Biology* 54 (2007) 1–26.
