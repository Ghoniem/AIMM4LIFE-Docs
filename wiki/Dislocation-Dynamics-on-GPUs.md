# Dislocation dynamics on GPUs

`material_models/microstructure/discrete_DD/` (AIMMS-DD)

AIMMS-DD runs its force evaluation, its velocity solve and step arithmetic, its reactions, its image stress and its
forest on a Kokkos execution space. That space can be a host space (Serial, Threads, OpenMP) or a CUDA device. The
GPU program came into AIMMS in Version 0.4.3 with the discrete DD of ENNDS 10.14.4 (ENNDS-DD), where
it was planned and measured as work packages WP1 to WP10. Nothing in its kernels, parameters or locks changed in the
move. This page covers the plan, what each work package moved to the device, how a run chooses its space, how AIMMS
builds it, the measurements as recorded, and the tests. For the model itself, see
[Dislocation Dynamics](Dislocation-Dynamics.md).

**Status in one line.** WP1, WP3, WP4, WP5, WP6 and WP7 were compiled with `nvcc` and measured on a Colab A100. WP2
is host code, measured on a desktop. WP8, WP9 and WP10 have been checked on host spaces only: their A100 notebooks
are written, but no GPU number is recorded for them yet.

## The plans

| Document | Date | What it holds |
|---|---|---|
| `GPU_A100_Acceleration_Plan.md` | 2026-10-15 | The cost of a pillar step on the desktop, Phase 0 (where every part of a step goes), Phase 1 (measure the force kernel on an A100 before porting more), and the first phases 2 to 6 |
| `GPU_Maximum_Acceleration_Plan.md` | 2026-10-16 | Written from the Phase 1 measurements. It replaces section 3 of the first plan from Phase 2 on with the target of a device-resident step and work packages WP1 to WP10, and each package has its "Done" note |
| `GPU_A100_Agent_Instructions.md` | | The common rules every package follows (section 1) |
| `gpu_measurements/` | 2026-10-15 to 21 | One folder per phase or package (`phase0`, `phase1`, `wp1` to `wp10`): a `README.md` that reads the numbers, the JSON records, and the `a100_*.md` tables written by the notebooks |

Phase 1 found why the device gained so little. The device force kernel was already 17 to 87 times faster than 10 to
12 CPU threads, but three quarters of a device force call was host work: the lists, the quadrature points, the
layout and the upload. The kernel was 1.5 % of a device pillar step. The maximum-acceleration plan therefore sets
this target: the network lives on the device for the whole step, and the host only rewrites the graph (junctions,
annihilation, remeshing, surface topology).

The acceptance rule for every package: the default path stays bit-identical (the application's tests). The device
path meets the parity criterion that WP1 settled. Where a package runs on Kokkos, the Serial backend is
bit-identical. Each package carries a table of seconds per call and per step for the GPU reference states, with the
GPU name, the CUDA version and the flags. No GPU result is claimed that a session did not produce.

## The work packages

| Package | What moved to the device | Option (default first) | Where it was checked |
|---|---|---|---|
| WP1, parity | Nothing moved. WP1 found the cause of the Phase 1 gap: a CMake defect meant `-fmad=false` never reached a compiler, so "build B" was the default build. Without fused multiply-add, the device forces equal the native forces to the bit. It also added `fused_multiply_add` to `kokkos_execution_report()` | `GSD_KOKKOS_DEVICE_ARITHMETIC` = `parity` (`-fmad=false`) \| `fused` | A100 |
| WP2, host fixes | Host code only. The quadrature points are counted and written in place. A per-thread workspace is kept between calls. The step field at the quadrature points (`force_point_stress`) is sized once | none (always on) | desktop, no GPU |
| WP3, device-resident state | The positions, edges, Burgers vectors, quadrature layout, source lists and line forces are kept as Kokkos views between calls. Only what changed is sent, through page-locked memory | always on under `kokkos_device` | A100 |
| WP4, lists and points | The cell grid, source lists, graded levels, quadrature points and assembly onto the vertices. The host sends positions and receives nodal forces | `GSD_DEVICE_FORCE_LAYOUT` = `device` \| `host` | A100 (in the WP6 record) |
| WP5, field inside the kernel | The kernel interpolates the vertices' image and step stress (9 doubles a vertex) to its own quadrature points | `GSD_DEVICE_POINT_FIELD` = `vertices` \| `points` | A100 (in the WP6 record) |
| WP6, the flow | The nodal velocity solve: the kink-pair BCC screw law with the capture angle and the non-Schmid terms, the linear law, the cylinder's surface, the smoothing, the speed limit and the power. Also the Heun stage updates, the row maxima and the swept flux. The positions come back once per stage | `GSD_DEVICE_FLOW` = `host` \| `device`; `GSD_DEVICE_FLOW_MATH` = `host` \| `device` | A100 |
| WP7, reactions | The line stress at the nucleation sites. The collision candidates, filtered for `find_collisions` by the host's first tests with a margin; the host keeps the exact tests and the rewrites. Team-based force lists | `GSD_DEVICE_REACT` (or `GSD_DEVICE_SITE_STRESS`, `GSD_DEVICE_COLLISIONS`) = `host` \| `device` \| `check`; `GSD_DEVICE_FORCE_LISTS` = `automatic` \| `segment` \| `team` | A100 |
| WP8, the forest | The periodic near field with the smooth kernel (`model/smooth_kernel.h`, exact or tabulated). A deterministic `gather` deposit of the spectral clouds in the native order, with no atomics. The grid is kept on its space between calls | `GSD_DEVICE_PERIODIC_NEAR_FIELD` = `host` \| `device`; `GSD_SPECTRAL_DEPOSITION` = `colored` \| `atomic` \| `gather`; `GSD_DEVICE_SPECTRAL` = `device` \| `host` | host spaces only |
| WP9, throughput | No kernel moved. `studies/concurrent_pillar_runs.py` starts N pillar runs as separate processes, each with its own threads, CPU set and device configuration. GPU sharing (CUDA MPS, `KOKKOS_DEVICE_ID`, `CUDA_VISIBLE_DEVICES`) is set by recorded options | launcher options (`--mps off \| start \| external`, ...) | host spaces only |
| WP10, image stress | The dislocations' stress at the boundary element centroids (tractions). The Somigliana stress of the boundary solution at the vertices, the sites and the load field (constant elements, dense form). The analytic half-space image. The dense back-substitution stays on the host | `GSD_DEVICE_IMAGE` (or `_TRACTIONS`, `_STRESS`, `_HALF_SPACE`) = `host` \| `device` \| `check` | host spaces only |

Where the code is:

- The force kernel: `model/kokkos/nodal_force_device.cpp`, with the arrays it keeps in `model/kokkos/device_resident.h`.
- The flow: `model/device_flow.h`, `model/glide_march_device_flow.cpp` and `model/kokkos/device_flow.cpp`.
- The reactions: `model/device_react.h/.cpp` and `model/kokkos/device_react_kernels.cpp`.
- The image stress: `model/device_image.h/.cpp` and `model/kokkos/device_image_kernels.cpp`.
- The far fields: `model/kokkos/spectral_far_field_device.cpp` and `far_field_device.cpp`.
- The march's operations and contact search, steps K3 and K4 of the Kokkos engine: `model/kokkos/march_vector_operations.cpp`, `contact_search_device.cpp` and `short_range_force_device.cpp`.

Each option is a named string. It is read from the environment when the module loads
(`compiled_kernels._apply_device_choices`) or set by `compiled_kernels.set_device_flow`, `set_device_flow_math`,
`set_device_react`, `set_device_force_lists`, `set_device_force_layout`, `set_device_point_field`,
`set_device_periodic_near_field`, `set_device_spectral`, `set_spectral_execution` and `set_device_image`. The options
apply under `MARCH.execution = "kokkos_device"` only, and every default leaves the earlier paths unchanged. What the
device flow does not take runs on the host path, and `GlideSolver.device_flow_reason()` says why. The cases are:

- periodic cells;
- domain decomposition;
- the multipole far field;
- inclusions;
- anisotropic elasticity;
- the Galerkin solve;
- the two-clock march;
- subcycling;
- the implicit short-range step.

The measurement scripts run named configurations, listed in `studies/device_flow_parity.py` (`CASES`): `native`,
`wp4_wp5`, `wp6`, `wp6_device_math`, `wp7`, `wp7_check`, `wp6_wp7`, `wp10`, `wp10_check` and `wp6_wp7_wp10`.

## Choosing an execution space in a run

Two options of the `MARCH` section (`physics.yaml`, `simulation_driver.DEFAULTS`) choose the space:

| Option | Values | Default | Meaning |
|---|---|---|---|
| `MARCH.execution` | `native`, `kokkos`, `kokkos_device` | `native` | `native`: the code's own loops under OpenMP. `kokkos`: the same loops on Kokkos's default host space. `kokkos_device`: as `kokkos`, with the force quadrature (and the device work packages) in device form on Kokkos's default execution space |
| `MARCH.execution_space` | `null`, `serial`, `openmp`, `threads`, `cuda` | `null` | A space by name, checked against what the build holds. `null` leaves Kokkos's defaults |

`compiled_kernels.validate_execution_space` refuses each of these, with a message that lists the spaces the build
holds:

- an unknown name;
- any space under `native`;
- any space on a build without Kokkos;
- a space the build does not hold (`cuda` on a CPU build raises and never falls back);
- `cuda` under `kokkos`, since only `kokkos_device` runs the device-form kernels.

`simulation_driver.run` calls `compiled_kernels.set_execution(execution, threads, space)` and writes
`execution_description()` into the run's provenance (`computational.kokkos_execution`). That record holds the
execution, the space chosen, the Kokkos version, the spaces built and the thread counts. Kokkos takes its thread
count when it first starts and keeps it for the life of the process. The pillar study takes the same choices as
`--execution` and `--execution-space` (`studies/micropillar_avalanches.py`).

```python
from material_models.microstructure.discrete_DD.model import simulation_driver as driver
cfg = driver.configure("closed_source", MARCH={"execution": "kokkos_device", "execution_space": "cuda"})
```

On a host space all three executions give identical bits. The one known exception is `energy_rate`, the power
summed by a Kokkos reduction, which differs from the native sum by 1e-15 to 4e-15 relative on threaded spaces. With
WP6's device flow it is summed in the native order. On a CUDA device built with the parity arithmetic, the forces
and (with WP6's law math on the host) the 200-step pillar marches equal the native ones in every array (see below).

## How AIMMS builds it

The default build has no Kokkos. Kokkos is optional in `backend/libraries/manifest.yaml`:

- version `4.7.01`, with a pinned SHA-256;
- license `Apache-2.0 WITH LLVM-exception`, linked statically;
- backends chosen from `serial`, `openmp`, `threads`, `cuda`, `hip` and `sycl`.

AIMMS-DD names only the first four. See [Third-Party Libraries](Third-Party-Libraries.md).

1. **`GSD_KOKKOS_BACKENDS`** names the spaces, for example `serial,openmp`, `serial,threads` (Visual C++) or
   `serial,openmp,cuda`. `model/application_paths.py` reads it into `KOKKOS_BACKENDS` and passes it to the
   `CompiledProgram` (`kokkos_backends=...`) and to CMake (`-DENNDS_KOKKOS_BACKENDS=...`). If the build directory
   was configured for other backends, it is configured again.
2. **The compiled-solver bridge** (`solvers/compiled_solver_bridge`, [Compiled Kernels](Compiled-Kernels.md)) finds an
   installed Kokkos or builds one. The search covers `KOKKOS_DIR` or `Kokkos_ROOT`, the per-user cache
   `~/.aimms/libraries` (`AIMMS_CACHE`), the legacy `~/.gsd/libraries` and a `Libraries/` folder. If none holds it,
   the bridge downloads the pinned release, checks its SHA-256 and builds a static library into
   `kokkos-4.7.01-<sorted backends>[-<toolchain>]`. By hand: `python -m aimms.platform.compiled_solver_bridge build-library
   kokkos --backends serial,threads`. In `model/CMakeLists.txt`, `aimms_find_or_fetch(kokkos REQUIRED)` runs only
   when backends are named. Kokkos 4.7 or later is required.
3. **The compiler** comes from `default_toolchain(KOKKOS_BACKENDS)`. That is Clang on every machine (clang-cl on
   Windows, `clang++` elsewhere), or CMake's default when Clang is absent. A CUDA build keeps the compiler that
   Kokkos's launcher drives: `nvcc` with its host compiler. `GSD_CXX_COMPILER` names another compiler (`default`
   for CMake's own). Visual C++ has OpenMP 2.0 and Kokkos needs 3.0, so on Windows use `threads`, or clang-cl for
   `openmp`.
4. **The device arithmetic.** `GSD_KOKKOS_DEVICE_ARITHMETIC` maps to `ENNDS_KOKKOS_DEVICE_ARITHMETIC`. It is
   `parity` by default, which adds `-fmad=false` to a CUDA build: the author's decision of 2026-10-16, after WP1.
   `fused` keeps nvcc's default. `GSD_KOKKOS_CXX_FLAGS` adds options; they are set with `target_compile_options`
   on both targets, which is the WP1 repair. A CUDA build turns off link-time optimization (GCC LTO made the
   nvcc-compiled units collide on Colab).
5. **`GSD_ENABLE_CUDA=1`** (`ENNDS_ENABLE_CUDA`) builds the separate `model/cuda/` kernels. Today that is only the
   device report of step G0 (`device_report.cu`, compiled with `-fmad=false`), and it needs an NVIDIA toolchain.

```bash
GSD_KOKKOS_BACKENDS=serial,openmp,cuda python -c "from material_models.microstructure.discrete_DD.model import application_paths; application_paths.build()"
```

The host builds compile without contraction (`-ffp-contract=off`, `/fp:precise`). This is what lets the device form
give the native bits on a host space.

## Measurements

Every number below is copied from the record named in its row and was measured only on the machine named there.
The desktop and Mac timings were taken while other processes loaded the machine, and their READMEs say not to read
a host speedup from them. The parity results do not depend on the load.

### Phase 0: where a step goes (desktop, no GPU)

2026-10-15, 24-core desktop, Visual C++ build, 10 OpenMP threads, 10-minute runs from the reference states with the
settings of the profile run p2 (`gpu_measurements/phase0/README.md`).

| | pillar 900 K | pillar 300 K | pillar 2.5 µm, 900 K | copper forest 1e12 m^-2 |
|---|---|---|---|---|
| s / step | 0.440 | 0.972 | 0.589 | 21.09 |
| forces, share of the step | 64.9 % | 71.8 % | 54.2 % | 99.8 % |
| step field at the quadrature points (`force_point_stress`) | 21.5 % | 18.8 % | 19.3 % | |
| force evaluation alone, 10 threads (s) | 0.1212 | 0.3042 | 0.0823 | 10.5183 |

The "march bookkeeping" that the first plan could not attribute turned out to be `force_point_stress`. The slip
steps' field is interpolated to every force quadrature point (330,952 points for the 900 K pillar), three times a
step, in a vector that grows nine doubles at a time.

### Phase 1: the force kernel on an A100

2026-10-16, 12:33 to 14:00 UTC, Colab Pro+ (`gpu_measurements/phase1/README.md`, record
`a100_profile_20261016_123316.json` and `.md`). The setup:

- an NVIDIA A100-SXM4-80GB, CUDA 13.0, g++ 13.3.0;
- 12 threads of an Intel Xeon at 2.20 GHz;
- Kokkos 4.7.1 with `serial,openmp,cuda`;
- commit `2070131` of ENNDS `main`.

Seconds per force call, best of five:

| State | Segments | Cutoff | Native, Colab CPU | Device call | Kernel | Device against native, relative |
|---|---|---|---|---|---|---|
| pillar_900K | 2,062 | 800 b | 0.1151 | 0.0728 | 0.0014 | 3.7e-07 |
| pillar_900K | 2,062 | all pairs | 0.5697 | 0.1677 | 0.0325 | 1.2e-06 |
| pillar_300K | 3,213 | 800 b | 0.2340 | 0.1179 | 0.0057 | 7.5e-08 |
| pillar_2500nm_900K | 2,467 | 800 b | 0.0596 | 0.0430 | 0.0004 | 7.4e-12 |
| loops_20000 | 20,034 | 800 b | 1.4273 | 0.7316 | 0.0210 | 1.0e-05 |
| forest_copper_1e12 | 2,335 | periodic | 8.7760 | 41.2541 | | 1.1e-17 |

Whole steps: the 900 K pillar took 0.2944 s natively and 0.2454 s under `kokkos_device`. The 300 K pillar took 0.7491
and 0.5231 s, and the 2.5 µm pillar 0.3292 and 0.2863 s. The forest regressed, from 17.61 to 82.49 s, because the
colored spectral deposit gave the A100 one thread per grid slab. A Colab Tesla T4 ran the first Kokkos CUDA check on
2026-10-15 (`studies/colab_kokkos_cuda_check_record.json`: 16 passed, 1 failed, 2 skipped).

### WP1: parity (A100)

The host half ran on the desktop on 2026-10-16, with no GPU (`gpu_measurements/wp1/README.md`). It found that the
kernel uses only +, −, ×, / and sqrt, so math-library rounding cannot be the cause. It also found the CMake defect:
the A100 "build B" with `-fmad=false` had been the default build. The device half is
`gpu_parity_20261016_181822.md`, recorded at 18:18 UTC on the A100-SXM4-80GB with CUDA 13.0, commit `1706ac77`.
Under build B: 19 tests passed and 3 were skipped.

| Build | Fused multiply-add | pillar_900K | pillar_300K | pillar_2500nm_900K | loops_20000 |
|---|---|---|---|---|---|
| A, default | True | 3.65e-07 | 7.49e-08 | 7.37e-12 | 1.01e-05 |
| B, `-fmad=false` | False | 0 (identical bits) | 0 | 0 | 0 |

This record is why `parity` is the default device arithmetic.

### WP2: host fixes (desktop, no GPU)

2026-10-16, 24-core desktop, 10 OpenMP threads, 300 steps per state, round 2 (`gpu_measurements/wp2/README.md`).
Seconds per step:

| State | Visual C++, before | Visual C++, after | clang-cl, after |
|---|---|---|---|
| pillar_900K | 0.662 | 0.388 | 0.283 |
| pillar_300K | 1.443 | 0.705 | 0.621 |
| pillar_2500nm_900K | 0.547 | 0.359 | 0.267 |

The step field at the quadrature points fell from 0.10 to 0.25 s a step to 0.008 to 0.018 s. Every force array and
every array of the 300-step trajectories is byte for byte the same before and after, and the clang-cl build gives
the same bits as Visual C++. This measurement led to Clang as the module's default compiler.

### WP3: device-resident state (A100)

2026-10-16, 22:09 UTC, A100-SXM4-80GB, CUDA 13.0, `-fmad=false`, 12 CPU threads (`gpu_measurements/wp3/README.md`).
Milliseconds per force call, best of five. Every device row has identical bits.

| State | Native | Device, before | Device, after |
|---|---|---|---|
| pillar_900K, 800 b | 87.6 | 49.4 | 30.1 |
| pillar_900K, all pairs | 574.2 | 171.0 | 83.5 |
| pillar_300K | 237.5 | 120.5 | 64.9 |
| pillar_2500nm_900K | 60.9 | 45.2 | 29.8 |
| loops_20000 | 1380.6 | 742.2 | 133.8 |

Over 200 whole steps under `kokkos_device`, the 300 K pillar went from 0.5326 to 0.4190 s a step and the 900 K
pillar from 0.2138 to 0.2114 s. In a march the layout changes at nearly every call, so the step gains less than the
call.

### WP4 and WP5: lists, points and the field from the vertices (A100)

Record `gpu_measurements/wp6/a100_wp6_20261017_100950.md`: 2026-10-17, 10:09 UTC, A100-SXM4-80GB, CUDA 13.0,
`-fmad=false`, branch `gpu/wp6-device-flow` at `feda8ed7`, configuration `wp4_wp5` (the device flow off). Read in
`gpu_measurements/wp4/README.md` and `wp5/README.md`.

| State | Force call, native (ms) | Force call, device (ms) | Up / down per call | Step, native (s) | Step, device (s) |
|---|---|---|---|---|---|
| pillar_900K | 81.08 | 6.17 | 0.05 / 0.05 MB | 0.2598 | 0.0439 |
| pillar_900K, every pair | 614.26 | 40.34 | 0.05 / 0.05 MB | | |
| pillar_300K | 212.27 | 12.50 | 0.08 / 0.08 MB | 0.5745 | 0.0755 |
| pillar_2500nm_900K | 55.81 | 6.88 | 0.06 / 0.06 MB | 0.2743 | 0.1086 |
| loops_20000 | 1108.73 | 26.65 | 0.48 / 0.48 MB | | |

The forces are identical to the bit. The marches equal native in every array but `trajectory.npz:energy_rate`.

### WP6 and WP7: the flow and the reactions (A100)

The first A100 run of WP6, on 2026-10-17 at 10:09 UTC (record above), **failed parity**. After 200 steps the
positions were 6.3e-5 (900 K), 3.0e-13 (300 K) and 9.8e-6 (2.5 µm) of the largest coordinate away from native. The
cause is the kink-pair law's `exp` and `pow`, whose CUDA implementations are not correctly rounded. Since then the
law is evaluated on the host by default (`GSD_DEVICE_FLOW_MATH=host`).

The second run is in the WP7 record, `gpu_measurements/wp7/a100_wp7_20261017_225718.md`: 2026-10-17, 22:57 UTC,
A100-SXM4-80GB, CUDA 13.0, `-fmad=false`, branch `gpu/wp7-react-on-device` at `b33634af`. 56 tests passed and 4
were skipped. Seconds per step over 200 steps from each reference state:

| State | native | wp4_wp5 | wp6 | wp7 | wp6_wp7 | wp6_wp7 against native |
|---|---|---|---|---|---|---|
| pillar_900K | 0.2601 | 0.0442 | 0.0439 | 0.0306 | 0.0295 | equal in every array |
| pillar_300K | 0.5770 | 0.0755 | 0.0748 | 0.0528 | 0.0517 | equal in every array |
| pillar_2500nm_900K | 0.2747 | 0.1093 | 0.1081 | 0.0609 | 0.0609 | equal in every array |

From these rows, `wp6_wp7` takes a step 8.8 (900 K), 11.2 (300 K) and 4.5 (2.5 µm) times faster than the A100
session's own 12 CPU threads. These ratios are computed here from the record. With the law on the device
(`wp6_device_math`) the marches still depart from native, and this stays open. `wp7_check` found 0 mismatches of the
site stress and of the collision candidates. WP7 took the react phase of the 900 K pillar from 29 to 16 ms. Force
calls (segment lists): 900 K 81.99 ms native against 6.23 ms on the device, and 20,000 loops 1,112.34 against 31.80
ms, with identical bits for segment and team lists alike.

### WP8, WP9, WP10: host spaces only

All three were measured on 2026-10-21 on the author's Mac (Apple M3, 8 cores), under heavy load from other
processes, with no GPU.

- **WP8** (`gpu_measurements/wp8/README.md`). 200-step forest marches from `forest_copper_1e12` ran with the near
  field on the device and the `gather` deposit, on Threads and on Serial. They equal the native march in all 47
  arrays compared. The force call equals native to the bit, with both the exact and the tabulated kernel. On a host
  space the device near field is slower than the host loop (6.3 to 7.5 s against 3.95 s, exact), so the default
  stays `host`. WP8's kernels have not been compiled with `nvcc`.
- **WP9** (`gpu_measurements/wp9/README.md`). Native `pillar_900K` runs, one thread each, 100 steps, two rounds:
  - one run alone: 0.690 steps per second;
  - two at once: 1.145 summed (a gain of 1.67);
  - three at once: 1.455 summed (a gain of 2.12).

  Every concurrent run equals its lone run to the bit. The README calls this a check of the method, not of the
  machine's capacity.
- **WP10** (`gpu_measurements/wp10/README.md`). A 900 K pillar image update took 1.17 s natively on 3 threads: 80 %
  the Somigliana stress at the vertices, 19 % the tractions and 0.9 % the back-substitution. With the half-space
  image the image parts were 91 % of a 4.37 s step. The 200-step marches with the image stress equal native in every
  array on Serial, and in every array but `energy_rate` on Threads, with the half-space image too. WP10's kernels
  have not been compiled with `nvcc`.

The A100 sections of the WP8, WP9 and WP10 READMEs are placeholders. The plan's A100 estimates for them (a forest step
from 17.6 s to 1 to 2 s; 3 to 4 pillar runs per A100) are estimates, not yet tested.

## The GPU reference states

`simulations/campaign_results/gpu_reference_states/` (its
README)
holds the states every phase is measured on. They are tracked so that a Colab clone has them, and the tests read
them.

| State | What it is | Segments |
|---|---|---|
| `pillar_900K` | tungsten pillar, 1.0 × 3.0 µm at 900 K (restart `step_061500` of a calibration run) | 2,062 |
| `pillar_300K` | the same pillar at 300 K (step 37,600) | 3,213 |
| `pillar_2500nm_900K` | a pillar of the experiments' size, 2.5 × 7.5 µm at 900 K, made in Phase 0 as a timing load case | 2,467 |
| `forest_copper_1e12` | copper forest at 1e12 m^-2 in a periodic cell (restart `step_018630` of the flow-stress run) | 2,335 |
| `loops_20000` | random glide loops in a BCC crystal; a force case only | 20,034 |

Each state has three files:

- `<state>.npz`: the whole configuration (`compiled_march.save_network`).
- `<state>_settings.json`: the options of the run that goes on from it.
- `<state>_forces.npz`: the arrays of the state's first force evaluation (`GlideSolver.force_inputs`), so the
  kernel can be timed alone.

`studies/gpu_profile.py` (`forces` and `steps`) reads them.

## The Colab notebooks

All of them are under `material_models/microstructure/discrete_DD/studies/`. They clone AIMMS
(`https://github.com/Ghoniem/AIMMS.git`) with a Colab secret `AIMMS_TOKEN` that is read at run time. Each builds
one module with `GSD_KOKKOS_BACKENDS=serial,openmp,cuda` and the parity arithmetic, runs the tests and the
measurements, and pushes or offers its records.

| Notebook | Measures |
|---|---|
| `colab_cuda_check.ipynb` | step G0: the `GSD_ENABLE_CUDA` build and its device report |
| `colab_kokkos_cuda_check.ipynb` | the first Kokkos CUDA build and tests (Tesla T4, 2026-10-15) |
| `colab_a100_profile.ipynb` | Phase 1: forces and steps, native against `kokkos_device` (sections 4 and 5 are the comparison the packages repeat) |
| `colab_gpu_parity.ipynb` | WP1: build A against build B, `gpu_parity_check.py` on the four force states |
| `colab_a100_wp4_wp5.ipynb`, `colab_a100_wp6.ipynb`, `colab_a100_wp7.ipynb` | WP4 to WP7 |
| `colab_a100_wp8.ipynb`, `colab_a100_wp9.ipynb`, `colab_a100_wp10.ipynb` | WP8 to WP10; **not yet run** |

The supporting scripts are in the same folder:

- `gpu_profile.py`: the force and step timings;
- `gpu_parity_check.py`: the double-double reference of WP1;
- `device_flow_parity.py`: the 200-step marches of the pillars, every array compared;
- `device_flow_diagnosis.py`: the single-evaluation check of WP6;
- `device_forest_parity.py`: the forest marches;
- `concurrent_pillar_runs.py`: WP9;
- `image_device_profile.py`: WP10.

New runs write to the user's projects folder (`<projects>/scratch/discrete_DD/runs`), not into the repository.

## What is checked on host spaces only

- WP8, WP9 and WP10: all their parity results are on Serial, Threads or OpenMP.
- The device-math variant of WP6 (`GSD_DEVICE_FLOW_MATH=device`): it is measured on the A100, but it does not keep
  the native bits there. It is open.
- The `fused` device arithmetic: it is held by a tolerance (1e-12 relative on the forces in
  `test_force_kernel_on_a_device_is_within_the_parity_tolerance`), not by bits. Its criterion for long runs is the
  author's decision.
- The test runs of release 0.4.3 in AIMMS: they used a Kokkos build with the Serial and OpenMP spaces on macOS
  arm64 (`CHANGELOG.md`, [0.4.3]). The A100 records above were produced in ENNDS before the migration.

## The tests

All in `validation/tests/microstructure/discrete_DD/`. They are skipped without Kokkos (or without the CUDA
kernels for `test_cuda_kernels.py`), and they compare bits on a host space or on a device that does not fuse.

| Test module | What it holds |
|---|---|
| `test_kokkos_execution.py` | K0 and K1: the execution report and an exact reduction. Forces and a 120-step march through `kokkos` and `kokkos_device` equal native to the bit. The device parity tests: `test_force_kernel_on_a_device_is_within_the_parity_tolerance` and `test_device_that_does_not_fuse_reproduces_the_native_forces_to_the_last_bit`. The WP1 CMake rules: `test_kokkos_compiler_flags_reach_the_targets` and `test_cuda_device_arithmetic_is_the_parity_one_by_default`. WP3's kept state |
| `test_kokkos_execution_space.py` | K4: every refusal of `MARCH.execution_space`, a reduction run in the chosen space, whole marches under each held space, and provenance |
| `test_kokkos_march_operations.py` | K3: the march's vector operations, velocity solves, contact search and short-range force on Kokkos against the host loops |
| `test_kokkos_spectral_far_field.py` | K2: the spectral far field on Kokkos; Serial to the bit, threaded spaces to 1e-12 |
| `test_device_force_layout.py` | WP4: the device lists and points equal the host's entry for entry |
| `test_device_point_field.py` | WP5: the field interpolated from the vertices |
| `test_device_flow.py` | WP6: the device velocity solve and Heun step against the native march |
| `test_device_react.py` | WP7: candidate lists, `find_collisions`, the site stress and the team lists |
| `test_device_forest.py` | WP8: the gather deposit, the device near field (exact and tabulated) and a 40-step periodic march |
| `test_concurrent_pillar_runs.py` | WP9: concurrent runs equal lone runs |
| `test_device_image.py` | WP10: tractions, Somigliana stress, half space, `check`, declined cases and a 16-step march (the 10-step reference march with `GSD_DEVICE_IMAGE_LONG=1`) |
| `test_cuda_kernels.py` | G0: the CUDA device is found and computes in double precision (`GSD_ENABLE_CUDA=1` builds only) |

Phase 1's A100 session also ran `test_compiled_kernels.py` and `test_force_distance_cutoff.py` on the device build.
For how test outcomes are reported, see
[Validation and Reports](Validation-and-Reports.md); for locks, see Locked References.

## See also

- [Dislocation Dynamics](Dislocation-Dynamics.md)
- [Dislocation Dynamics Domain Decomposition](Dislocation-Dynamics-Domain-Decomposition.md)
- [Dislocation Dynamics Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md)
- [Dislocation Dynamics Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md)
- [Compiled Kernels](Compiled-Kernels.md), [Third-Party Libraries](Third-Party-Libraries.md), [Solvers](Solvers.md), [Installation](Installation.md)
