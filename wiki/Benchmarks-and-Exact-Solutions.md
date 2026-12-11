# Benchmarks and exact solutions

`validation/benchmarks/` holds small problems with known answers. They belong to no field and are what the engine's tests compare with. This page lists every module: its network, its exact solution, what it tests, and the measured errors.

| Module | Formulation tested | Exact solution |
|---|---|---|
| [`linear_chain`](#linear_chain) | MF–DET, PR–STOCH | two exponentials; Poisson counts |
| [`reversible_association`](#reversible_association) | MF–DET, PR–STOCH | a logistic-type closed form; a finite master equation |
| [`constant_kernel_coagulation`](#constant_kernel_coagulation) | MF–DET, PR–STOCH | Smoluchowski (1917); a pure-death master equation |
| [`auxiliary_variable_decay`](#auxiliary_variable_decay) | MF–DET with auxiliary variables | a Gaussian and an error function |
| [`discrete_markov_chain`](#discrete_markov_chain) | discrete-time map | matrix powers |
| [`steady_reaction_diffusion`](#steady_reaction_diffusion) | SP–DET, quasi-steady solver, operator splitting | a slab profile; a quadratic field; a splitting recursion |

Unless stated, the deterministic errors below are with `StiffOdeIntegration(rtol=1e-11, atol=1e-14)`, as the tests run them. The error of a family is $\max\lvert\text{computed} - \text{exact}\rvert / \max\lvert\text{exact}\rvert$ over 41 output times. Numbers marked *measured here* were obtained by running the benchmark for this page; the others are recorded in `README.md` or in the tests.

## `linear_chain`

**Network.** $\varnothing \to A \to B \to \varnothing$: one inflow, one conversion, one outflow. Parameters $`k_{in} = 3`$, $`k_1 = 2`$, $`k_{out} = 0.5`$; $A(0) = B(0) = 0$; to $t = 10$. The conservation law is the total $A + B$, which the inflow and the outflow change.

**Equations and solution.**

```math
\frac{dA}{dt} = k_{in} - k_1 A, \qquad \frac{dB}{dt} = k_1 A - k_{out} B ,
```

```math
A(t) = \frac{k_{in}}{k_1}\left(1 - e^{-k_1 t}\right), \qquad
B(t) = \frac{k_{in}}{k_{out}}\left[1 - \frac{k_{out}\,e^{-k_1 t} - k_1\,e^{-k_{out} t}}{k_{out} - k_1}\right] .
```

**What it tests.** The three open and first-order kinds, and the accumulator of an open conservation law: its residual is not trivially zero, because the total changes.

**Measured.**

| Quantity | Result |
|---|---|
| error of $A$ and $B$ | $\le 1.4\times10^{-10}$ (README); $1.1\times10^{-10}$ and $1.0\times10^{-10}$ *measured here* |
| conservation residual, analytic Jacobian | about $10^{-15}$; $1.4\times10^{-15}$ *measured here* (the test allows $10^{-13}$) |
| conservation residual, finite-difference Jacobian | $2.2\times10^{-13}$ *measured here* (the test allows $10^{-11}$) |
| accumulator gap at the default `rtol = 1e-8` | the test allows $10^{-10}$ |
| stochastic: counts against the Poisson law, $\Omega = 100$ | means within 2.3 standard errors; χ² $p \ge 0.84$; residual exactly 0 |

## `reversible_association`

**Network.** $A + B \rightleftharpoons C$: one interaction and its reverse conversion, closed. Parameters $`k_f = 1.5`$, $`k_r = 0.4`$, $`a_0 = 2`$, $`b_0 = 1`$, $C(0) = 0$; to $t = 5$. Two conservation laws: $A + C$ and $B + C$.

**Equations and solution.** With $x = C$:

```math
\frac{dx}{dt} = k_f (a_0 - x)(b_0 - x) - k_r x = k_f (x - r_1)(x - r_2) ,
```

```math
x(t) = \frac{r_1 r_2\left(1 - e^{-\kappa t}\right)}{r_2 - r_1 e^{-\kappa t}}, \qquad \kappa = k_f (r_2 - r_1) ,
```

where $`r_1 \lt  r_2`$ are the roots of $`k_f x^2 - (k_f (a_0 + b_0) + k_r)\,x + k_f a_0 b_0`$. Then $`A = a_0 - x`$ and $`B = b_0 - x`$.

**Exact stochastic solution.** `master_equation(t, system_size)`: the count of C is a birth–death chain; see [Stochastic-Simulation](Stochastic-Simulation.md).

**What it tests.** A second-order interaction, a closed system with two structural laws, and the nonlinear mean-field limit.

**Measured.**

| Quantity | Result |
|---|---|
| error of $A$, $B$, $C$ | $\le 1.4\times10^{-10}$ |
| conservation residuals | $\le 1.3\times10^{-15}$ |
| stochastic, $\Omega = 20$ | mean within 2.6 standard errors; χ² $p = 0.83$ |
| $\Omega \times$ (exact stochastic mean − mean field), $\Omega = 10$ to $10^4$ | 0.0848 to 0.0842: the bias is $O(1/\Omega)$ |
| tau-leaping with fixed $\tau$, $\Omega = 50$ | bias ratio 1.97, 1.93, 2.05 per halving of $\tau$ |

## `constant_kernel_coagulation`

**Network.** Sizes 1 to $N = 200$. One transition family: each unordered pair $i \le j$ is a member, $`X_i + X_j \to X_{i+j}`$. The kernel is $2\alpha$ for $`i \lt  j`$ and $\alpha$ for $i = j$, because $`X_i + X_i`$ consumes two particles. Members with $`i + j \gt  N`$ have no product state and are excluded when the network is built. The conservation law is the mass $`\sum k\,\nu_k`$. Parameters $\alpha = 0.5$, $`\nu_0 = 1`$; monodisperse start $`\nu_1(0) = \nu_0`$; to $t = 4T$.

**Equations and solution** (Smoluchowski 1917, Eqs. 22 to 24). With the coagulation time $`T = 1/(\alpha\nu_0)`$:

```math
\frac{1}{2\alpha}\frac{d\nu_k}{dt} = \frac12 \sum_{i + j = k} \nu_i \nu_j - \nu_k \sum_{j} \nu_j ,
```

```math
\sum_k \nu_k = \frac{\nu_0}{1 + t/T}, \qquad
\nu_k = \nu_0\,\frac{(t/T)^{k-1}}{(1 + t/T)^{k+1}} .
```

Landmarks (p. 146 of the paper): $`\nu_1(T) = \nu_0/4`$; $`\nu_k`$ has its maximum $`4\nu_0 (k-1)^{k-1}/(k+1)^{k+1}`$ at $t = (k-1)T/2$, so $`\nu_2`$ peaks at $`4\nu_0/27`$ at $T/2$.

**Truncation.** With $N = 200$ the truncated tail at $t = 4T$ is below $`10^{-19}\nu_0`$, so the solution of the infinite system applies.

**Exact stochastic solution.** `cluster_number_master_equation(t, system_size)`: the number of clusters of the Marcus–Lushnikov process is a pure-death chain; see [Stochastic-Simulation](Stochastic-Simulation.md).

**What it tests.** A vectorized transition family of 10,000 members, two reactants drawn from one family, exclusion of inadmissible members, and a weighted conservation law.

**Measured.**

| Quantity | Result |
|---|---|
| error of $`\nu_k`$ | $`1.2\times10^{-10}\,\nu_0`$ |
| error of $\sum\nu$ (Eq. 23) | $2.2\times10^{-10}$ |
| mass residual | $9\times10^{-16}$ (analytic Jacobian); $2.2\times10^{-13}$ with finite differences, *measured here* |
| landmarks of p. 146, $k$ = 2 to 5 | to $10^{-8}$ relative |
| exclusion, sizes 1 to 10 | 25 members kept, 30 excluded: exact |
| stochastic, 100 particles | number of clusters within 1.9 standard errors, χ² $p \ge 0.57$; mass exact; $`\nu_1`$ to $`\nu_4`$ within $`5.3\times10^{-3}\,\nu_0`$ |
| $\Omega \times$ bias of the mean number, $\Omega = 10$ to $10^4$ | 0.3676 to 0.3307 |

## `auxiliary_variable_decay`

**Network.** One population $A$ with an outflow, and two auxiliary variables: $s$, which grows at the constant rate $r$ and multiplies the outflow rate, and $x$, the time integral of $A$. So a rate law reads an auxiliary variable, and an auxiliary rate reads a population. Parameters $k = 0.8$, $r = 1.5$, $`A_0 = 2`$; to $t = 3$. The total $A$ is a declared conservation law that the outflow changes.

**Equations and solution.**

```math
\frac{dA}{dt} = -k\,s\,A, \qquad \frac{ds}{dt} = r, \qquad \frac{dx}{dt} = A ,
```

```math
s(t) = r t, \qquad
A(t) = A_0\,e^{-k r t^2/2}, \qquad
x(t) = A_0 \sqrt{\frac{\pi}{2 k r}}\;\text{erf}\!\left(t\sqrt{\frac{k r}{2}}\right) .
```

**What it tests.** Auxiliary variables in MF–DET: their place after the accumulators in the state vector, the finite-difference Jacobian on the declared sparsity ([Jacobians](Jacobians.md)), and the accumulator with auxiliary variables present.

**Measured** (*measured here*; the test allows $10^{-9}$ and $10^{-11}$).

| Quantity | Result |
|---|---|
| error of $A$ | $8.4\times10^{-11}$ |
| error of $s$ | $4.9\times10^{-16}$ |
| error of $x$ | $6.8\times10^{-11}$ |
| conservation residual | $8.9\times10^{-16}$ |

## `discrete_markov_chain`

**Network.** Four states and two row-stochastic matrices $`\mathbf{T}_1`$ and $`\mathbf{T}_2`$, declared as two conversion families. The off-diagonal entries are the kernels; the diagonal is implied by the row sums. The map applies $`\mathbf{T}_1`$ and then $`\mathbf{T}_2`$ as two substeps. 40 steps from $`\mathbf{y}_0 = (0.4, 0.3, 0.2, 0.1)`$. The total is conserved.

**Exact solution.**

```math
\mathbf{y}_{n+1} = \mathbf{T}_2^{\mathsf T}\left(\mathbf{T}_1^{\mathsf T}\,\mathbf{y}_n\right), \qquad
\mathbf{y}_n = \left((\mathbf{T}_1 \mathbf{T}_2)^{\mathsf T}\right)^n \mathbf{y}_0 .
```

**What it tests.** The discrete-time formulation ([Discrete-Time-Formulation](Discrete-Time-Formulation.md)): each substep is the exact update of its group of families, and the order of the substeps matters.

**Measured.**

| Quantity | Result |
|---|---|
| $`\max\lvert\mathbf{y}_n - \text{exact}\rvert`$, $n = 0 \ldots 40$ | $1.7\times10^{-16}$ *measured here* (the test allows $10^{-14}$) |
| conservation residual | $4.4\times10^{-16}$ *measured here* |
| swapped order against $`((\mathbf{T}_2\mathbf{T}_1)^{\mathsf T})^n\,\mathbf{y}_0`$ | $\le 10^{-14}$; and it differs from the original order by more than $10^{-3}$ after one step |

## `steady_reaction_diffusion`

This module has no network of its own. It holds three analytic answers for SP–DET, the quasi-steady solver and the march.

### Slab with a linear sink

On $0 \le x \le L$, with zero flux on the other faces:

```math
D\,u'' - k\,u + g = 0, \qquad u(0) = u(L) = 0 ,
```

```math
u(x) = \frac{g}{k}\left[1 - \frac{\cosh\big(\lambda (x - L/2)\big)}{\cosh(\lambda L/2)}\right], \qquad \lambda = \sqrt{k/D} .
```

The net production $`\int (g - k u)\,dV`$ leaves through the two faces. Per unit face area it is

```math
2 D\,\lvert u'(0)\rvert = \frac{2 g}{\lambda}\tanh\!\left(\frac{\lambda L}{2}\right) .
```

**What it tests.** Convergence of quadratic elements, and the two measures of boundary outflow ([Finite-Elements](Finite-Elements.md)).

| Quantity ($D = 1$, $k = 4$, $g = 1$, $L = 1$; "fourteen_point") | Result |
|---|---|
| $L^2$ error with 8, 16, 32 cells along $x$ | $2.0\times10^{-6}$, $2.7\times10^{-7}$, $3.6\times10^{-8}$ *measured here* |
| observed order | 2.88, 2.91 *measured here* (the test requires $\ge 2.85$): third order |
| outflow from the net production | to $10^{-7}$ (README); $2.5\times10^{-9}$ *measured here* |
| outflow from the direct surface integral | $1.2\times10^{-4}$ *measured here* (the test allows $2\times10^{-4}$) |

### Quadratic manufactured solution

```math
u(\mathbf{x}) = 1 + \mathbf{x}\cdot\mathbf{a} + \mathbf{x}\cdot\mathbf{B}\,\mathbf{x}, \qquad
-\nabla\cdot(\mathbf{D}\nabla u) + k\,u = f, \qquad f = -2\,\text{tr}(\mathbf{D}\mathbf{B}) + k\,u(\mathbf{x}) ,
```

with $\mathbf{B}$ symmetric and $\mathbf{D}$ a full anisotropic tensor. Quadratic elements reproduce $u$ exactly when the integrals are exact.

**What it tests.** Assembly with an anisotropic tensor and exact quadrature. **Measured:** nodal error $10^{-12}$; the Newton iteration takes at most 2 steps, as it must for a linear problem.

### Fast–slow relaxation

A fast field relaxes to $`u^{*} = a\,v`$; the slow state obeys $`dv/dt = -b\,u`$. The quasi-steady system and the Lie-split march give

```math
v(t) = v_0\,e^{-a b t}, \qquad v_n = v_0\,(1 - a\,b\,\tau)^n .
```

**What it tests.** `OperatorSplitMarch` ([Operator-Splitting](Operator-Splitting.md)). **Measured:** the march equals the recursion to $10^{-14}$ relative, and its error against the exponential has the ratio 2.0 on halving the substep (first order).

## Other exact checks in the tests

These use the benchmarks' machinery but are defined in the test files.

| Check | Where | Result |
|---|---|---|
| quadrature rules against the exact integrals of barycentric monomials | `test_reaction_diffusion_equations.py` | $\le 10^{-13}$ to the stated degree |
| well-mixed limit: an open association network on a mesh against its MF–DET steady state | the same file | $10^{-10}$, with zero-flux and with fixed boundaries |
| an epidemic network whose rate law reads whole families, against the final-size equation | `test_mean_field_rate_equations.py` | $10^{-6}$ relative; residual $\le 10^{-12}$ |
| the equal-load-sharing fiber bundle against Daniels' law (1945) | the woven composite's `test_bundle_and_conduction_networks.py` | discrete-time map: $3\times10^{-16}$ to $10^{-15}$ of the peak; rate equations: $2.9\times10^{-12}$ |

## Why the conservation residual is at round-off

The residual of a linear invariant is pure floating-point error. Backward differentiation with an exact Jacobian keeps $`\mathbf{w}\cdot\mathbf{c} - A_w`$ constant in exact arithmetic. In floating point each LU solve adds an error of the order of round-off times the condition number, and a finite-difference Jacobian adds one of the order of round-off divided by the difference step. The tests therefore allow $10^{-13}$ with the analytic Jacobian and $10^{-11}$ with finite differences. See [Conservation-Laws](Conservation-Laws.md).

## In the code

Every module has `declare_network(...)` (except `steady_reaction_diffusion`), its parameters as a `ParameterTable`, and `analytic_solution(...)`.

| File | Extra functions |
|---|---|
| `validation/benchmarks/linear_chain.py` | |
| `validation/benchmarks/reversible_association.py` | `initial_populations`, `master_equation` |
| `validation/benchmarks/constant_kernel_coagulation.py` | `coagulation_time`, `total_number`, `maximum`, `cluster_number_master_equation` |
| `validation/benchmarks/auxiliary_variable_decay.py` | `initial_populations` |
| `validation/benchmarks/discrete_markov_chain.py` | `SUBSTEPS` |
| `validation/benchmarks/steady_reaction_diffusion.py` | `slab_profile`, `slab_outflow_per_area`, `quadratic_solution`, `quadratic_forcing`, `split_relaxation`, `quasi_steady_relaxation` |
| `validation/benchmarks/embedded_rotation.py` | a rigid rotation of a triangular `EmbeddedNetwork`, with an analytic coordinate solution |
| `validation/benchmarks/coupling/overhead.py` | the overhead budget of the internal interfaces (0.4.0): a port read, an adapter, the schedule per coupling step; no analytic answer, a measured bound (see [Internal-Interfaces](Internal-Interfaces.md)) |

## Tested by

| Test file | Benchmarks |
|---|---|
| `validation/tests/test_benchmarks.py` | the chain, the association and the coagulation, with both Jacobians; Smoluchowski's landmarks; exclusion; the accumulator |
| `validation/tests/test_auxiliary_variables.py` | `auxiliary_variable_decay` |
| `validation/tests/test_discrete_time_map.py` | `discrete_markov_chain` |
| `validation/tests/test_reaction_diffusion_equations.py` | `steady_reaction_diffusion` |
| `validation/tests/test_stochastic_jump_process.py` | the three networks as jump processes |
| `validation/tests/test_embedded_network.py`, `validation/tests/test_event_driven_march.py` | `embedded_rotation` |
| `validation/tests/interfaces/test_coupling_overhead.py` | `coupling/overhead` |

Each test writes a report with its comparison table and figures; see [Validation-and-Reports](Validation-and-Reports.md).

## Read more

- [Stiff-Integration](Stiff-Integration.md), [Stochastic-Simulation](Stochastic-Simulation.md), [Finite-Elements](Finite-Elements.md), [Operator-Splitting](Operator-Splitting.md).
- H. Bateman, "Solution of a system of differential equations occurring in the theory of radioactive transformations," *Proceedings of the Cambridge Philosophical Society* 15 (1910) 423–427.
- M. von Smoluchowski, "Versuch einer mathematischen Theorie der Koagulationskinetik kolloider Lösungen," *Zeitschrift für Physikalische Chemie* 92 (1917) 129–168.
- A. H. Marcus, "Stochastic coalescence," *Technometrics* 10 (1968) 133–143; A. A. Lushnikov, "Coagulation in finite systems," *Journal of Colloid and Interface Science* 65 (1978) 276.
- H. E. Daniels, "The statistical theory of the strength of bundles of threads. I," *Proceedings of the Royal Society of London A* 183 (1945) 405–435.
