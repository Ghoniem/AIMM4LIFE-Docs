# Dislocation dynamics: domain decomposition

`material_models/microstructure/discrete_DD/` (AIMMS-DD)

AIMMS-DD can divide its force evaluation among domains. The segments are split by recursive bisection of equal
work. Each domain evaluates the Peach–Koehler force on its own segments with a ghost layer of sources one force
cutoff thick. The shares are then gathered and assembled on the vertices. The domains run in one of two ways:

- as threads of one process, in the Python module, through `MARCH.domains`;
- as MPI ranks, in the standalone executable `dislocation_dynamics_march`, when the build finds MPI.

This is item S6 (distributed memory, stage B7) of the
completion and scale plan.
It came into AIMMS in Version 0.4.3 with the discrete DD of ENNDS 10.14.4 (ENNDS-DD). For the model,
see [Dislocation Dynamics](Dislocation-Dynamics.md); for the GPU work, see
[Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md).

## What is divided, and what is not

The graph is **replicated**: every rank holds the whole network and marches it in the same deterministic order.
Only the cost of the near-field force sum is distributed. A network of 1e6 segments is some hundred megabytes of
arrays (`model/domain_decomposition.h`). The march, the reactions, the remeshing and the records stay whole on
every rank.

| Step | What happens | Where |
|---|---|---|
| Work | The work of a segment is its quadrature points: `min(force_max_intervals, max(1, ceil(L / a)))` intervals times the Gauss nodes, for a segment of length `L` and core width `a` | `segment_work` |
| Partition | Recursive bisection: the segments split along the axis of the largest extent of their midpoints, at the point where the cumulative work matches each side's share of domains; then each side again | `recursive_bisection` |
| Ghost layer | The box of a domain's owned segments, grown by `force_distance_cutoff` on every side. Every segment that overlaps it is a ghost source | `domain_segment_shares` |
| Local evaluation | The owned segments and the ghosts, in ascending global order. Each owned segment yields its share: 6 doubles, the force on its tail and on its head. The ghosts' own forces are dropped | `domain_segment_shares` |
| Exchange | Every rank contributes its shares, and every rank receives all of them in rank order (`MessageLayer::allgather`) | `distributed_nodal_forces` |
| Assembly | The shares are summed onto the vertices in segment order. Every rank ends with the same forces | `distributed_nodal_forces` |
| Migration and rebalancing | The decomposition is remade when the segment count changes, when the number of domains changes, and every `domain_rebalance_every` evaluations. A segment that has moved belongs to the domain its midpoint falls in at the next partition | `GlideSolver` (`glide_march.cpp`) |

The only data exchanged between domains are the per-segment force shares. Positions, the graph and the
decomposition are not sent: each rank computes them itself from the replicated network.

## The message layer

`model/message_layer.h` has one interface (`rank`, `size`, `allgather`, `barrier`) and two implementations. The
solver sees the interface alone.

| Layer | Where | How it exchanges |
|---|---|---|
| threads (`run_on_threads`) | Built everywhere: the Python module and the executable without MPI | Shared memory. Each rank's OpenMP teams are limited to the machine's processors divided by the ranks, so that the threads together use the processors once |
| MPI (`message_layer_mpi.cpp`) | Compiled into `dislocation_dynamics_march` only, when MPI is found | `MPI_Allgather` of the counts, then `MPI_Allgatherv` of the doubles, on `MPI_COMM_WORLD` |

The Python extension never links MPI.

## In the Python module: `MARCH.domains`

| Option | Default | Meaning |
|---|---|---|
| `MARCH.domains` | `1` | The number of domains. `1` is every earlier run. Above 1, the domains run as threads of this process |
| `MARCH.domain_rebalance_every` | `1` | The number of force evaluations between partitions (the partition is also remade whenever the graph changes) |

Both are declared in `physics.yaml` and `simulation_driver.DEFAULTS`, and passed to `glide_controls.GlideControls`.
The driver refuses these cases (`ValueError`):

- a value that is not a positive integer;
- `domains > 1` without `force_distance_cutoff`, because the ghost layer needs it;
- `domains > 1` with a far field.

The solver also refuses a decomposed evaluation with an image or step field ("the domain decomposition takes a
uniform applied stress without an image or step field") and with the multipole far field. The device flow of the GPU
work does not take it either (`GlideSolver.device_flow_reason()`: "the domain decomposition is not in the device
flow"). In short, domains are for an open-space network under a uniform applied stress with a force cutoff. The
driver does not start MPI ranks: those belong to the executable.

```python
from material_models.microstructure.discrete_DD.model import simulation_driver as driver
cfg = driver.configure("closed_source", MARCH={"steps": 10, "domains": 2, "force_distance_cutoff": 50.})
result = driver.run(cfg, None, verbose=False)
```

`solver.state()` reports the decomposition: `domain_work` (per domain), `domain_evaluations`, `domain_owned` and
`domain_ghosts`.

## MPI: an optional system library

MPI is registered in `backend/libraries/manifest.yaml` as the entry `mpi`, by the author's decision of 2026-10-22
for release 0.4.3:

| Field | Value |
|---|---|
| `version` | `system` (the machine's own implementation) |
| `kind`, `linkage`, `optional` | `system`, `dynamic`, `true` |
| `license` | `BSD-3-Clause-Open-MPI`. MPICH is under its own permissive notice (SPDX `mpich2`) and Microsoft MPI under MIT; none is GPL or LGPL |
| `hints` | `MPI_HOME`, `MPIEXEC_EXECUTABLE` |
| `components` | `material_models/microstructure/discrete_DD` (march executable only) |
| license texts | `backend/libraries/licenses/mpi.txt` (Open MPI's and MPICH's) |

AIMMS never downloads or builds MPI. `model/CMakeLists.txt` calls `aimms_find_or_fetch(mpi OPTIONAL)`, which uses
CMake's `FindMPI` (`find_package(MPI QUIET COMPONENTS CXX)` in `backend/libraries/FindOrFetch.cmake`).

- **Found:** `AIMMS_MPI_FOUND` is set and the executable links `MPI::MPI_CXX`, compiles `message_layer_mpi.cpp` and
  defines `DISLOCATION_DYNAMICS_HAVE_MPI=1`. CMake prints "MPI found: the march executable runs under mpirun".
- **Not found:** the configure goes on and prints "MPI not used: the march executable runs its domains as threads".

The CMake option `DISLOCATION_DYNAMICS_USE_MPI` is `ON` by default; setting it to `OFF` skips the lookup. Install Open
MPI or MPICH on Linux and macOS, or Microsoft MPI on Windows, and the next configure finds it. See
[Third-Party Libraries](Third-Party-Libraries.md).

## Building and running the executable

`dislocation_dynamics_march` is a target of the same CMake project as the Python module, so
`application_paths.build()` builds both through the compiled-solver bridge ([Compiled Kernels](Compiled-Kernels.md)).
`application_paths.executable_file("dislocation_dynamics_march")` finds it under the model's `build/` (or
`build/Release/`). By hand:

```bash
cmake -S material_models/microstructure/discrete_DD/model -B material_models/microstructure/discrete_DD/build -DPython_EXECUTABLE=<python>
cmake --build material_models/microstructure/discrete_DD/build --config Release
```

The executable reads one input file and writes one output file: `dislocation_dynamics_march <input> <output>`. Both
are a tagged binary form that begins with the magic `ENNDSDD1`. Python writes and reads them:

```python
from material_models.microstructure.discrete_DD.model import compiled_march
compiled_march.write_march_input("input.bin", network, crystal, mobility, controls, end_time=1e9, domains=1)
out = compiled_march.run_march_executable("input.bin", "output.bin", processes=2, timeout=600)
out["positions"], out["steps"], out["ranks"], out["domain_evaluations"]
```

- `processes > 1` runs `mpirun -np <processes> --oversubscribe dislocation_dynamics_march ...`. It needs `mpirun`
  (or `mpiexec`) on the path and an executable built with MPI.
- With MPI, the number of domains is the number of ranks. The input's `domains` must equal it or be 1. On one
  process, or without MPI, the input's `domains` run as threads.
- Rank 0 writes the output (`compiled_march.read_march_output`): the network's arrays, the time and steps, the event
  counts, `seconds`, `ranks`, `domain_evaluations`, `domain_owned`, `domain_ghosts`, `domain_seconds` and
  `layer_code` (1 for the MPI layer).
- The executable runs the open-space march with no free surface or periodic cell. It takes isotropic elasticity,
  the viscous-drag law and a uniform applied stress. Its string options are the march's defaults (Frank's criterion,
  the nodal velocity solve, swept contacts, classified junction mobility, bound-arm holds and zipping), and
  `write_march_input` raises a `ValueError` naming any other.

## Checkpoint and restart

`GlideSolver.checkpoint()` and `restore()`, with `compiled_march.save_checkpoint(path, solver)` and
`load_checkpoint(path, solver)`, save the network and the march state between steps in one `.npz` file. A solver made
from the same inputs and continued from the checkpoint reproduces the uninterrupted march to the bit. The plan's
validation column names `test_checkpoint_restart.py`; that check is in `test_domain_decomposition.py`.

## Determinism and parity with the single-domain run

A segment's share is its own quadrature against its sources in ascending global order, whichever domain holds it.
So:

- **Between numbers of domains** the forces are identical to the bit.
- **Against the single-domain kernel** they differ by round-off only. The assembly sums the shares in segment order,
  where `nodal_forces` accumulates point by point; the association of the sum differs. They are held to 1e-12
  relative.
- **A march** on several domains therefore follows the single-domain march within the tie tolerance of a trajectory,
  held to 1e-6 relative, and it agrees in its vertex and segment counts.
- **MPI ranks and threads** with the same decomposition give identical bits.

## Measured scaling

**None is recorded.** The S6 targets of the plan are:

- 1e6 segments on one node;
- weak-scaling efficiency of at least 0.8 up to 64 processes;
- strong-scaling efficiency of at least 0.6 at 1e6 segments.

The plan's status of 2026-10-21 lists them as not measured, and `APPLICATION.md` says they "need a cluster and were
not measured". The only number about balance is a test bound: the work imbalance of the bisection, the largest
domain's work over the mean less one, stays below 0.15 for 2, 3, 4 and 7 domains on 4,000 random segments.

## The tests

`validation/tests/microstructure/discrete_DD/test_domain_decomposition.py`:

| Test | What it holds |
|---|---|
| `test_recursive_bisection_divides_the_work_equally_and_the_forces_do_not_depend_on_the_domains` | 4,000 segments on 2, 3, 4 and 7 domains: work imbalance below 0.15, owned and ghost segments present, velocities within 1e-12 relative of the single-domain kernel, and identical to the bit between 3, 4, 7 and 2 domains |
| `test_a_march_on_domains_follows_the_single_domain_march_and_rebalances` | 40 steps on 3 domains against 1: positions within 1e-6 relative, equal vertex and segment counts, at least 80 decomposed evaluations |
| `test_a_restart_from_a_checkpoint_reproduces_the_uninterrupted_march_to_the_bit` | 30 steps, restarted at step 12, equal to the uninterrupted 30 to the bit |
| `test_one_process_of_the_executable_equals_the_module_to_the_bit` | 25 steps of the executable on one process equal the module's march to the bit. The same input with 3 domains as threads is within 1e-6. Skipped if the executable is not built |
| `test_two_mpi_ranks_equal_one_process` | Two MPI ranks against one process: within 1e-6, the same steps, `layer_code` 1. Two ranks against two domains as threads: identical to the bit. Skipped without `mpirun`, or if the executable was built without MPI |
| `test_the_driver_validates_the_domain_options` | The default is 1; the refusals above; a driver run on 2 domains against 1, 10 steps, within 1e-8 absolute |

The MPI test needs `mpirun` and an MPI build, so it is skipped on a machine without them. The 0.4.3 records in
`CHANGELOG.md` do not say whether it ran. See [Validation and Reports](Validation-and-Reports.md) and

## See also

- [Dislocation Dynamics](Dislocation-Dynamics.md)
- [Dislocation Dynamics on GPUs](Dislocation-Dynamics-on-GPUs.md)
- [Dislocation Dynamics Junctions and Phase F](Dislocation-Dynamics-Junctions-and-Phase-F.md)
- [Dislocation Dynamics Pillars and Zirconium](Dislocation-Dynamics-Pillars-and-Zirconium.md)
- [Third-Party Libraries](Third-Party-Libraries.md), [Compiled Kernels](Compiled-Kernels.md), [Solvers](Solvers.md), [Installation](Installation.md)
