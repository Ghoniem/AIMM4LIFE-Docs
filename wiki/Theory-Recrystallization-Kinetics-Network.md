# Recrystallization kinetics network: theory

The model describes static recrystallization of a deformed volume in the mean field: nuclei appear, grow into the stored energy of the deformed matrix and stop where they meet. It is a deterministic mean-field (MF-DET) network of the engine, built for stage 4 of the grain-growth and recrystallization plan (release 0.4.6) and extended in stage 5 (release 0.4.8) to take the stored energy from another model. The class page is [Polycrystal grain dynamics](Polycrystal-Grain-Dynamics.md). The code is in `material_models/kinetics_and_thermodynamics/recrystallization_kinetics_network/`, and the closed forms it is held to are in the class vocabulary, `vocabulary/recrystallization_kinetics.py`. The stochastic form of the same kinetics is on the lattice model ([Stochastic lattice grain dynamics: theory](Theory-Stochastic-Lattice-Grain-Dynamics.md)).

## State and variables

The network works in $d=2$ (areas) or $d=3$ (volumes). Its state families are:

| State | Symbol | Unit | Present |
|---|---|---|---|
| deformed volume fraction | $`X_d`$ | 1 | always |
| recrystallized volume fraction | $`X_r`$ | 1 | always |
| moments of the extended nuclei, $k=0,\dots,d$ | $`M_k`$ | m$^{k-d}$ | site-saturated and constant-rate nucleation |
| radius of the boundary nuclei (auxiliary variable) | $R$ | m | boundary (Cahn) nucleation |
| dislocation density of the deformed volume | $\rho$ | m$^{-2}$ | with first-order recovery |

The moments describe Avrami's *extended* population: the nuclei counted as if no grain ever met another. With $`R_i`$ the radius of extended nucleus $i$,

```math
M_k=\sum_i R_i^{\,k},\qquad k=0,\dots,d
```

so $`M_0`$ is the number of nuclei per unit area (2D) or volume (3D). The initial state is $`X_d=1`$, $`X_r=0`$, $`M_0=N_0`$ for site saturation and $0$ otherwise, $`M_k=0`$ for $k\ge1$, $R=0$, and $`\rho=\rho_0`$ with recovery (`initial_state` in `material_models/classes/polycrystal_grain_dynamics/kjma_network.py`).

One conservation law is declared, `volume`, with weights $(1,1)$ on $`X_d`$ and $`X_r`$.

## Governing equations

### Extended growth and impingement (KJMA)

Every nucleus grows at the same speed $G$, $`dR_i/dt=G`$. Differentiating the moments gives

```math
\frac{dM_k}{dt}=k\,G\,M_{k-1},\qquad k=1,\dots,d
```

and the extended fraction is

```math
X_\mathrm{ext}=c_d\,M_d,\qquad c_2=\pi,\quad c_3=\tfrac{4\pi}{3}
```

with $`c_d`$ the measure of the unit ball. The transformed volume grows at the extended rate corrected for the part already transformed:

```math
\frac{dX_r}{dt}=-\frac{dX_d}{dt}=X_d\,\frac{dX_\mathrm{ext}}{dt}=X_d\,c_d\,d\,G\,M_{d-1}
```

The factor $`X_d`$ is the Kolmogorov-Johnson-Mehl-Avrami (KJMA) impingement correction for randomly placed nuclei. It integrates to

```math
X_r=1-\exp\!\left(-X_\mathrm{ext}\right)
```

### Nucleation modes

The option `nucleation` takes one of three named values.

- **`site_saturated`**: $`N_0`$ nuclei at $t=0$, no inflow. With $R(t,0)$ the radius at $t$ of a nucleus born at $0$, $`X_\mathrm{ext}=c_d N_0 R(t,0)^d`$. At constant $G$ this is $`c_dN_0(Gt)^d`$, with Avrami exponent $d$.
- **`constant_rate`**: an inflow $\dot N$ into $`M_0`$ (nuclei per unit area or volume per unit time), so

```math
X_\mathrm{ext}(t)=c_d\,\dot N\int_0^t R(t,t')^d\,dt'
```

  where $`R(t,t')=\int_{t'}^{t}G\,dt''`$ is the radius at $t$ of a nucleus born at $t'$. At constant $G$, $`X_\mathrm{ext}=c_d\dot N G^d t^{d+1}/(d+1)`$, with exponent $d+1$.
- **`boundary`**: Cahn's site-saturated nucleation on the prior grain boundaries. The boundaries are planes of area $`S_V`$ per unit volume (3D) or lines of length $`L_A`$ per unit area (2D), written $S$ below; they carry $`n_s`$ nuclei per unit boundary area (3D) or length (2D). A boundary at distance $y$ from a point covers it, in extended measure, by

```math
Y(y)=\begin{cases}\pi\,n_s\,(R^2-y^2) & (3\mathrm{D})\\[2pt] 2\,n_s\sqrt{R^2-y^2} & (2\mathrm{D})\end{cases}\qquad y\lt R
```

  and

```math
X_\mathrm{ext}=2S\int_0^R\left(1-e^{-Y(y)}\right)dy,\qquad X_r=1-e^{-X_\mathrm{ext}}
```

  At early times $1-e^{-Y}\approx Y$ and $`X_\mathrm{ext}`$ tends to the random site-saturated law with $`N_0=S\,n_s`$. At late times $`X_\mathrm{ext}\to 2SR`$, the growth of slabs from saturated boundaries (exponent 1). In this mode the moments are replaced by the single radius $R$, an auxiliary variable with $dR/dt=G$, and the conversion runs at $`X_d\,dX_\mathrm{ext}/dt`$ with

```math
\frac{dX_\mathrm{ext}}{dt}=2S\,G\int_0^R e^{-Y(y)}\,\frac{\partial Y}{\partial R}\,dy,\qquad
\frac{\partial Y}{\partial R}=\begin{cases}2\pi n_s R & (3\mathrm{D})\\[2pt] \dfrac{2n_sR}{\sqrt{R^2-y^2}} & (2\mathrm{D})\end{cases}
```

  The integrand vanishes at $y=R$ in 3D and is integrable in 2D, so the moving upper limit adds nothing (`cahn_extended_rate`).

### Boundary speed

The speed $G$ has three sources, which are exclusive.

- **Constant**: $G$ is the parameter `growth_speed`.
- **First-order recovery** (`recovery=True`, task 4.2). The dislocation density of the deformed volume relaxes as

```math
\frac{d\rho}{dt}=-\frac{\rho-\rho_\infty}{\tau},\qquad \rho(t)=\rho_\infty+(\rho_0-\rho_\infty)\,e^{-t/\tau}
```

  with $`\rho_\infty`$ the recovered level and $\tau$ the time constant. The stored energy per volume is $`e_s=\alpha\mu b^2\rho`$ ($\alpha$ a coefficient, $\mu$ the shear modulus, $b$ the Burgers vector magnitude; `vocabulary.grain_boundary_laws.StoredEnergy`), and the boundary speed is $`G=M\,e_s=M\alpha\mu b^2\rho`$ with $M$ the boundary mobility. A nucleus born at $t'$ then has the radius

```math
R(t,t')=M\alpha\mu b^2\left[\rho_\infty\,(t-t')+(\rho_0-\rho_\infty)\,\tau\left(e^{-t'/\tau}-e^{-t/\tau}\right)\right]
```

- **A given stored-energy history** (`stored_energy_history=(times, e_s)`, stage 5, task 5.3): $`G(t)=M\,e_s(t)`$, with $`e_s`$ piecewise linear in time and held at its end values outside the given times. Then $`R(t,t')=M\,[I(t)-I(t')]`$, with $I$ the exact integral of $`e_s`$.

## Rate laws, constitutive laws and parameters

The transitions of `kjma_network` are:

| Transition | Kind | Kernel | Rate law |
|---|---|---|---|
| `nucleation` (`constant_rate` only) | inflow into $`M_0`$ | $\dot N$ | 1 |
| `growth_of_moment_k`, $k=1..d$ | inflow into $`M_k`$, reads $`M_{k-1}`$ (and $\rho$) as modifiers | $G$, or $M\alpha\mu b^2$ with recovery, or $M$ with a history | $`k\,M_{k-1}`$ times $1$, $\rho$ or $`e_s(t)`$ |
| `impingement` | conversion $`X_d\to X_r`$, reads $`M_{d-1}`$ (and $\rho$) | as above | $`c_d\,d\,X_d\,M_{d-1}`$ times the same factor; in `boundary` mode $`X_d\,dX_\mathrm{ext}/dt`$ from Cahn's rate, reading the auxiliary $R$ |
| `recovery` (with recovery) | outflow of $\rho$ | $1/\tau$ | mass action |
| `recovered_level` (with recovery) | inflow into $\rho$ | $`\rho_\infty/\tau`$ | 1 |

Growth creates moment without consuming it, so it is an inflow whose law reads $`M_{k-1}`$ through a modifier (see [Rate laws](Rate-Laws.md), "Modifiers as catalytic states"). Every kernel states its unit; the engine checks the mass-action ones (nucleation, recovery).

Parameters (`parameters/*.json`; which are required depends on the options, and `_check` refuses a missing one or a wrong unit):

| Name | Symbol | Unit | `benchmark_units` | Needed for |
|---|---|---|---|---|
| `growth_speed` | $G$ | m s$^{-1}$ | 1.0 | constant speed |
| `nucleation_rate` | $\dot N$ | m$^{-d}$ s$^{-1}$ | 1.0 | `constant_rate` |
| `boundary_density` | $`L_A`$ or $`S_V`$ | m$^{-1}$ | 1.0 | `boundary` |
| `boundary_site_density` | $`n_s`$ | m$^{-(d-1)}$ | 2.0 | `boundary` |
| `boundary_mobility` | $M$ | m$^4$ J$^{-1}$ s$^{-1}$ | 1.0 | recovery or a history |
| `recovery_time` | $\tau$ | s | 2.0 | recovery |
| `final_dislocation_density` | $`\rho_\infty`$ | m$^{-2}$ | 0.25 | recovery |
| `stored_energy_coefficient`, `shear_modulus`, `burgers_vector` | $\alpha$, $\mu$, $b$ | 1, Pa, m | 1.0 each | recovery |

The values of `benchmark_units.json` are benchmark units, not a material: $G=1$, so lengths are in an arbitrary unit and time in units of length$/G$; with recovery $`M\alpha\mu b^2\rho_0=1`$ at the start. The initial data of the benchmarks are $`N_0=0.1`$ and $`\rho_0=1`$. `annealing_example.json` holds only $M=2.0\times10^{-16}$ m$^4$ J$^{-1}$ s$^{-1}$, chosen so that $10^{15}$ m$^{-3}$ site-saturated nuclei transform about half the volume within the $3.6\times10^6$ s of the material point's anneal; its source states it is illustrative and not calibrated for any material.

With a history, $`e_s(t)`$ comes from the material-point dislocation-density law annealed at zero stress (`interfaces/internal/participants.AnnealedMaterialPoint`) through the adapter `density_history_to_stored_energy` and the typed port `stored_energy_history/1` (`ports.yaml`). For EUROFER 97 at 823 K the model's `APPLICATION.md` records a stored energy falling from $5.6\times10^5$ to $1.4\times10^5$ J m$^{-3}$ in $3.6\times10^6$ s, far from first order. See [Dislocation-density viscoplasticity: theory](Theory-Dislocation-Density-Viscoplasticity.md) for the producer.

## Numerical formulation

The network is formulated by the engine's mean-field rate equations, $d\mathbf{y}/dt=\mathbf{S}\mathbf{J}$, with one accumulator for the `volume` law (see [Conservation laws](Conservation-Laws.md)). In `boundary` mode the radius $R$ is an auxiliary variable integrated with the populations; the plain mean-field formulation carries it, and the Jacobian is then by finite differences on the declared sparsity. The rate laws supply no analytic derivatives.

The system is integrated by the engine's `StiffOdeIntegration`, variable-order BDF (`solvers/deterministic/ode/bdf/backward_differentiation.py`, default backend `scipy_bdf`), at rtol $10^{-10}$ and atol $10^{-14}$ by default (`SOLVER` in `model/simulation_driver.py` and `physics.yaml`). The model has no compiled code: `build()` returns no executables.

The closed forms against which the network is checked are evaluated in the vocabulary:

- Cahn's integrals by 96-point Gauss-Legendre quadrature on $`[0,R]`$, with the substitution $y=R\sin\varphi$ in 2D to remove the square-root singularity at $y=R$;
- the constant-rate integral by Simpson's rule on an odd number of points per time when $G$ varies, and by its closed form when $G$ is constant;
- $1-e^{-x}$ as `-expm1(-x)`.

The Avrami exponent of a curve is the least-squares slope $n$ of $\ln(-\ln(1-X))$ against $\ln t$ for $X$ in a window, by default $`0.05\lt X\lt 0.95`$ (`avrami_exponent`).

`simulations/run_simulation.ipynb` runs the network in the eight sections common to every model's notebook; the logic is in `model/simulation_driver.py` (`NETWORK`, `INITIAL`, `SOLVER`, `MATERIAL`, `PARAMETER_OVERRIDES`, `OUTPUT`). Each run's `summary.json` holds its largest error against the closed form, the volume residual and the Avrami exponent.

## Verification

Network tests, `validation/tests/kinetics_and_thermodynamics/recrystallization_kinetics_network/test_kjma_network.py`. Every run uses rtol $10^{-10}$, atol $10^{-14}$, and is held to $10^{-8}$ (one hundred times the relative tolerance) against the vocabulary's closed forms.

| Test | Case | Criterion | Measured |
|---|---|---|---|
| `test_the_network_equals_the_closed_form` | V4.3: KJMA site-saturated and constant-rate, Cahn, each with and without recovery, 2D and 3D (twelve runs) | $10^{-8}$ | largest error $8.2\times10^{-10}$ |
| `test_avrami_exponents` | V4.1 site saturation: exponent $d$; V4.2 constant rate: $d+1$ | 0.05 | within $10^{-6}$ |
| `test_the_conversion_conserves_the_volume` | V4.5: $`X_d+X_r=1`$ | round-off | at most $1.3\times10^{-15}$ |
| `test_recovery_lowers_the_driving_pressure` | V4.6: $\rho(t)$ against the analytic relaxation; the excess driving pressure falls to $1/e$ in one $\tau$ | $10^{-8}$; $1/e$ to $10^{-3}$ | met |
| `test_a_given_stored_energy_history_drives_the_boundaries` | every nucleation mode with a piecewise-linear $`e_s(t)`$, against $`R=M[I(t)-I(t')]`$ | $10^{-8}$ | $1.0\times10^{-9}$ (`APPLICATION.md`) |
| `test_bad_inputs_raise`, `test_history_and_first_order_recovery_are_exclusive` | refused options and parameters | | |

Vocabulary tests, `validation/tests/polycrystal_grain_dynamics/vocabulary/test_recrystallization_kinetics.py`:

| Test | What it checks |
|---|---|
| `test_cahn_integral_against_adaptive_quadrature` | the Gauss-Legendre Cahn integral against SciPy's `quad`, to $10^{-13}$ relative |
| `test_cahn_rate_is_the_derivative_of_the_fraction` | `cahn_extended_rate` against a central difference, to $10^{-8}$ |
| `test_cahn_limits` | the early random-law limit (to $10^{-3}$) and the late slab limit $2SR$ (to $10^{-4}$) |
| `test_constant_rate_closed_form_and_quadrature_agree` | Simpson's rule against $`c_d\dot NG^dt^{d+1}/(d+1)`$, to $10^{-12}$ |
| `test_avrami_fit_returns_the_exponent_of_an_exact_curve` | the fitted exponent of an exact curve, to $10^{-10}$ |
| `test_recovered_radius_is_the_integral_of_the_speed` | $R(t,t')$ against the integral of $M\alpha\mu b^2\rho$, to $10^{-12}$ |

Coupling test, `test_an_annealed_material_point_drives_the_recrystallization_network` in `validation/tests/interfaces/test_grain_growth_couplings.py`: the network driven by the annealed material point through the adapter equals the network run alone on the same $`e_s(t)`$ bit for bit; the stored energy at the start and end of the anneal is recorded.

Reference run: `simulations/reference_output/kjma_reference/` (2D site saturation to $t=3$), within $5.3\times10^{-10}$ of KJMA; the notebook is exercised by `validation/tests/test_simulation_notebooks.py`.

The lattice forms of V4.1, V4.2 and V4.4 (random and clustered nucleation) are recorded with the stochastic lattice model, not here.

## Assumptions and limits

- The growth speed is the same for every nucleus and every direction (the KJMA assumptions of the plan).
- KJMA impingement assumes randomly placed nuclei. Cahn's law is for site-saturated nucleation on boundary planes (lines in 2D) of random position.
- Recovery is first order with one time constant, or a given stored-energy history; the two are exclusive. Nucleation does not depend on the stored energy.
- The network carries volume fractions and moments, not grains: it gives no grain-size distribution and no topology.
- No material is represented by the benchmark parameters, and the annealing example's mobility is illustrative, not calibrated (`model_card.yaml`: "validity: benchmark units").
- The network conserves only the volume, $`X_d+X_r=1`$; the moments and the dislocation density are not conserved.

## References

From `docs/Papers/polycrystal_grain_dynamics/references.tex` and the plan's `bibliography.tex`:

- M. Avrami, "Kinetics of phase change. I. General theory", *J. Chem. Phys.* 7 (1939) 1103-1112, doi:10.1063/1.1750380.
- M. Avrami, "Kinetics of phase change. II. Transformation-time relations for random distribution of nuclei", *J. Chem. Phys.* 8 (1940) 212-224, doi:10.1063/1.1750631.
- M. Avrami, "Granulation, phase change, and microstructure. Kinetics of phase change. III", *J. Chem. Phys.* 9 (1941) 177-184, doi:10.1063/1.1750872.
- J. W. Cahn, "The kinetics of grain boundary nucleated reactions", *Acta Metall.* 4 (1956) 449-459, doi:10.1016/0001-6160(56)90041-4.
- F. J. Humphreys, M. Hatherly, *Recrystallization and Related Annealing Phenomena*, 2nd ed., Elsevier (2004), doi:10.1016/b978-0-08-044164-1.x5000-2.
- M. Tomellini, M. Fanfoni, "Connection between phantom and spatial correlation in the Kolmogorov-Johnson-Mehl-Avrami-model: A brief review", *Physica A* 590 (2021) 126748, doi:10.1016/j.physa.2021.126748.

The original papers of Kolmogorov and of Johnson and Mehl are not in either bibliography.

## Read more

- The class paper, "Recrystallization kinetics (stage 4)" in `theory.tex` and "Stages 4 and 5" in `verification.tex`.
- The plan, Part II, stage 4 (tasks 4.1 to 4.4, V4.1 to V4.6) in `sections/part2_plan.tex`.
- The model's `APPLICATION.md`.
- The tungsten anneal built on this network: [Tungsten recrystallization: theory](Theory-Tungsten-Recrystallization.md).
