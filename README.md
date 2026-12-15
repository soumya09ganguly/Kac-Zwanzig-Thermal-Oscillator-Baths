# Kac-Zwanzig-Thermal-Oscillator-Baths
**Kac–Zwanzig oscillator-bath simulations**

This project implements the explicitly coupled particle–oscillator Hamiltonian and verifies its numerical dynamics against independent harmonic normal-mode solutions. The C code follows the per-object structs and create–initialize–simulate–destroy organization preferred in the supplied `Dynamics_Spins_Lattice.c` template.

The shared solver lives in `common/`. Stage 1 experiments, raw data, exact references, figures, and movies live in `harmonic_benchmarks/`. Each later damping model has a separate directory. The original supplied sources are reference material; they are not edited by this project.

**Stage 1 is complete and passed.** Start with the [benchmark report](harmonic_benchmarks/STAGE1_REPORT.md), [PDF report](harmonic_benchmarks/STAGE1_REPORT.pdf), [convergence plot](harmonic_benchmarks/figures/timestep_convergence.pdf), and [dynamics movie](harmonic_benchmarks/movies/harmonic_bath_dynamics.mp4). There are seven benchmark cases, 29 primary simulation runs, 12 PDF/PNG figure groups, and a verified 601-frame movie. The [stage certificate](harmonic_benchmarks/STAGE1_CERTIFICATE.json) binds results, source checks, and visual assets.

**Stage 2 is complete: all five validation gates passed.** Read the [Stage 2 report](STAGE2_REPORT.md) or its [PDF](STAGE2_REPORT.pdf) for canonical initialization, finite-bath thermal identities, deterministic exponential convergence, thermal exponential response and the classical-viscous comparison. The [certificate](STAGE2_CERTIFICATE.json) identifies the final accepted runs. New movies show the [exponential oscillator bath](biot_exponential/results/gate3/run_001/movies/exponential_oscillator_dynamics.mp4) and the [thermal ensemble](biot_exponential/thermal/results/run_002/thermal_ensemble.mp4).

A thermal statistical failure exposed correlations in the original realization-stream initialization. The corrected mapping retains the experiment seeds, passes the repeated validations and a [million-realization stream audit](thermal_benchmarks/rng_audit/RNG_INITIALIZATION_AUDIT.md). Failed data, old source snapshots and superseded screening results remain available. Final thermal acceptance uses Gate 1 run 005, Gate 2 run 003 and thermal Gate 4 run 002.

For the physical code, read [the structs](common/include/zwanzig.h) and [forces, energies, and integration](common/src/zwanzig.c). Input/output handling is in [main.c](common/src/main.c). The [benchmark-method note](harmonic_benchmarks/BENCHMARK_METHOD.md) defines the independent references and measured errors.

The working development plan and theory specification are in `docs/`. Stage reports distinguish results already verified from later work.

On Linux or WSL, build and test the C program with:

```sh
make all
make check
```

The C solver requires a C11 compiler and the standard mathematics library. Python is used only for independent reference calculations, orchestration, plotting, and movie creation.

Prepare the isolated analysis environment using the system's Python 3 and pip:

```sh
python3 tools/setup_analysis.py
```

Run the complete first-stage experiment and visualization pipeline with:

```sh
make stage1 WORKERS=6
```

Independent experiments use separate processes. BLAS thread counts are capped per worker to avoid nested oversubscription. Worker count is configurable. All physical quantities are nondimensional; the units and Hamiltonian convention are specified in `docs/THEORY.md`.

The principal outputs are the benchmark summary and tables, exact-versus-C plots, and a finite-bath dynamics movie. Numerical correctness of this finite harmonic system does not by itself establish convergence to a particular continuum damping model or irreversible heat dissipation.

The [approved Stage 2 plan](biot_exponential/STAGE2_DEVELOPMENT_PLAN.md) is retained as the historical plan. [Design findings](docs/STAGE2_DESIGN_FINDINGS.md) explain frequency placement, coupling spectrum, thermal fluctuations and finite-window limits. Gaussian, fractional and the other reserved models remain subsequent separate developments.

Build the new C utilities and reproduce their checks with:

```sh
make -C thermal_benchmarks sampler ensemble test-sampling
.venv/bin/python tools/check_stage2_core.py
```

Gate reports give exact regeneration commands and require new output directories. The final thermal ensemble uses a C response-basis propagator for harmonic linearity, checked against 64 directly evolved C realizations per case. The full initial states, tested-lag results, basis map and complete selected trajectories are retained; total-energy checks in that larger run apply to the direct subset. Numerical, cutoff, frequency-discretization and statistical errors are reported separately.
