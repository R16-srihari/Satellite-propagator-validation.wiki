This document consolidates the repository's end-to-end usage and module details.

## 1. End-to-End Program: leo_simulator.py

### 1.1 What It Does

`leo_simulator.py` is the primary simulation pipeline. It:

- Loads orbit summary parameters (defaults or STK_input/Satellite1.opm when available)
- Builds the propagated initial state directly from OPM Cartesian fields (`X`, `Y`, `Z`, `X_DOT`, `Y_DOT`, `Z_DOT`) when present
- Uses Keplerian-to-ECI conversion only as a fallback initialization path when OPM Cartesian fields are unavailable
- Integrates trajectory over 24 hours using a selectable propagation scheme (`pd853` or `symplectic`)
- Exports Cartesian states, orbital elements, and conservation metrics to CSV
- Runs validation routines (energy, angular momentum, analytical comparison)
- Produces conservation plots using analytical-state baselines for error visualization
- Mirrors terminal logs to per-integrator logs in `output/<integrator>/terminal_log.txt`

### 1.2 Python Run CLI Modes (`leo_simulator.py`)

This script provides three execution modes:

- Script execution:

```bash
python leo_simulator.py
```

- Script execution with explicit integrator:

```bash
python leo_simulator.py --integrator symplectic
```

- Module execution:

```bash
python -m leo_simulator
```

- Module execution with explicit integrator:

```bash
python -m leo_simulator --integrator pd853
```

- Programmatic execution:

```bash
python -c "from leo_simulator import run_simulation; run_simulation()"
```

- Programmatic execution with explicit integrator argument list:

```bash
python -c "from leo_simulator import run_simulation; run_simulation(['--integrator', 'symplectic'])"
```

The default integrator is `pd853` when `--integrator` is not provided.
All three modes run the same simulation workflow and write outputs to `output/<integrator>/`.

### 1.3 Validation Plot Workflow

`validation/compare_analytical.py` provides two entry points:

- `compare_analytical(...)` — reports scalar and vector statistics (mean/max absolute and relative error) for position, velocity, specific orbital energy, and specific angular momentum magnitude, and writes `analytical_comparison.csv` to the integrator output folder.
- `create_comparison_plots(...)` — builds a validation dashboard that quantifies the deviation of the propagated (integrator) trajectory from **two references**: the analytical two-body solution and the **STK simulation results** (`STK_input/Satellite1_Results.csv`, the trajectory produced by the STK simulation). It writes a set of PNG plots and error CSVs under `output/<integrator>/STKcomparison/`.

The plot set is generated automatically by `leo_simulator.py` after each run and is also available as a standalone command:

```bash
python -m validation.compare_analytical --show
```

The CLI defaults point `--output-dir` at the repository `output/` directory and `--integrator` at `pd853`, so by default artifacts land in `output/pd853/STKcomparison/`. Use the optional flags to target a different integrator run, STK results file, or OPM orbit file:

```bash
python -m validation.compare_analytical \
  --output-dir output \
  --integrator symplectic \
  --stk-csv STK_input/Satellite1_Results.csv \
  --orbit STK_input/Satellite1.opm \
  --show
```

> **Note:** The default paths `STK_input/Satellite1_Results.csv` and `STK_input/Satellite1.opm` refer to files that are **gitignored** and must be placed manually in `STK_input/` before running. See §5.1 for details.

Artifacts written to `output/<integrator>/STKcomparison/` (the integrator and the STK simulation results, each compared against the analytical reference):

- `comparison_errors.csv` — integrator-vs-analytical error time series (position, velocity, angular momentum, energy)
- `stk_comparison_errors.csv` — STK-vs-analytical error time series (only when the STK CSV is available)
- PNG plots: `x_position_error.png`, `y_position_error.png`, `z_position_error.png`, `position_error.png`, `vx_error.png`, `vy_error.png`, `vz_error.png`, `velocity_error.png`, `angular_momentum_error.png`, `energy_error.png`

Each error plot overlays the integrator curve with the STK curve (dashed) when STK data is available. STK velocity is read directly from the `Vx (km/sec)`, `Vy (km/sec)`, `Vz (km/sec)` columns, so the velocity-error plots include the STK reference whenever those columns are present.

Interpretation guidance:
- Small, bounded curves indicate good agreement and stable conservation.
- Growing or oscillatory trends indicate drift, phase error, or numerical instability.

Assumptions:
- STK uses `Delaunay_G` as the specific angular momentum magnitude and `Semimajor_Axis` to compute `ε = -μ/(2a)`.
- Integrator values use `h = r × v` and `ε = v²/2 − μ/r`.
- All time axes are seconds from the OPM epoch (`t = 0` at the OPM epoch).
- `μ = constants().mu_earth = 3.986004418e14 m^3/s^2`.

A separate **comparative** workflow overlays the `pd853` and `symplectic` error curves against each other. See §4.4 (`validation/comparative_plots.py`) for the overlay/report generator and §4.5 (`validation/compare_integrators.py`) for the standalone orchestrator CLI.

### 1.4 Generated Outputs

Integrator output directory (`output/<integrator>/`):

- `orbit_cartesian.csv`
- `orbit_elements.csv`
- `orbit_energy.csv`
- `orbit_angular_momentum.csv`
- `analytical_comparison.csv`
- `energy_error.png`
- `angular_momentum_error.png`
- `terminal_log.txt`

Validation plot directory (`output/<integrator>/STKcomparison/`) — comparison against the STK simulation results and the analytical reference:

- `comparison_errors.csv`
- `stk_comparison_errors.csv` (only when the STK CSV is available)
- `x_position_error.png`, `y_position_error.png`, `z_position_error.png`, `position_error.png`
- `vx_error.png`, `vy_error.png`, `vz_error.png`, `velocity_error.png`
- `angular_momentum_error.png`, `energy_error.png`

Root pointer file:

- `output/terminal_log.txt` (root pointer file indicating latest integrator-specific log)

Notes on exports and validation input:
- The export step now resamples the integrator outputs onto a uniform fixed-time grid (default 10 s) before writing CSVs. The export uses a shape-preserving non-linear interpolator (PCHIP) to avoid flattening non-linear orbital motion.
- The resampling step is interactive in `leo_simulator.py` before integration: the user is prompted for the export grid step in seconds (press Enter to accept the default 10 s).
- Validation routines (`validation/*`) prefer the exported CSV artifacts when present. `leo_simulator.py` reads the exported `orbit_cartesian.csv` after export and passes that fixed-grid `t,y` to the validators so validation runs against the exported, uniformly-gridded dataset.

## 2. STK Post-Processing Program: STK_output_energy_angular_momentum_errors.py

#### 2.1 What It Does

This script reads an STK results CSV (default: `STK_input/Satellite1_Results.csv`) and extracts:

- `Delaunay_G (km^2/sec)` (specific angular momentum proxy)
- `Semimajor_Axis (km)`

It computes specific orbital energy using `epsilon = -mu / (2a)` (where `mu` is Earth's gravitational parameter) and generates:

- Angular momentum error plot (`h - mean(h)`)
- Energy error plot (`epsilon - mean(epsilon)`)
- Optional CSV of time, angular momentum, and computed energy

### 2.2 CLI Interface

Run help:

```bash
python STK_output_energy_angular_momentum_errors.py --help
```

Supported options include positional `csv_path` and flags `--output-h`, `--output-e`, `--output-csv`, and `--show`.

## 3. Core Module Documentation (src/)

### 3.1 `src/constants.py`

Defines immutable physical and mathematical constants via a `Constants` dataclass and factory, including Earth's gravitational parameter and unit conversions.

### 3.2 `src/orbital_parameters.py`

Builds an `OrbitParameters` dataclass from defaults or an OPM file. In the current main branch it prefers OPM Cartesian state parsing and computes derived quantities from that state (`a`, `e`, `i`, `Ω`, `ω`, `ν`, period, specific energy, angular momentum). It also provides a helper to read OPM Cartesian vectors for direct propagation initialization.

### 3.3 `src/gravity_ode.py`

Defines the two-body state derivative for `[x,y,z,vx,vy,vz]` → `[vx,vy,vz,ax,ay,az]` with central gravity acceleration.

### 3.4 `src/eci_from_keplerian.py`

Converts Keplerian elements to ECI Cartesian vectors by computing perifocal position/velocity and applying rotation sequence (RAAN, inclination, argument of perigee). In the current simulation flow this is primarily used as a fallback initializer and by analytical-reference utilities.

### 3.5 `src/keplerian_from_eci.py`

Converts ECI Cartesian state back to Keplerian elements, computing semi-major axis, eccentricity, inclination, RAAN, argument of perigee, and true anomaly with numerical safeguards for edge cases.

### 3.6 `src/analytical_solution.py`

Computes a reference Keplerian state at a requested time. Uses a circular-orbit shortcut when applicable, or solves Kepler's equation for elliptic cases and converts to ECI.

### 3.7 `src/pd853_integrate.py`

Adaptive DOP853-coefficient RK7(8)-style integrator with embedded error control and adaptive step-size selection.

Key implementation details in the current `main` branch:

- Uses `scipy.integrate._ivp.dop853_coefficients` as the tableau source (`A`, `B`, `C`, `E5`, `E3`, `N_STAGES`).
- Integrates exactly at requested `t_eval` output times by clamping each internal step to the next output time.
- Validates inputs: `t_eval` must be strictly monotonic with at least two points and nonzero span; `MaxStep` and optional requested step must be positive.
- Supports step options: `RelTol`, `AbsTol`, `MaxStep`, and requested first/internal step via `InternalStep` (fallback aliases: `InitialStep`, then `FirstStep`).
- Uses blended embedded error norm from `E5` and `E3` with safety-factor adaptation (`SAFETY=0.9`, min/max growth factors `0.2/2.0`).
- Returns `(t_eval, y_out, stats)` where `stats` includes `accepted_steps`, `rejected_steps`, `function_evaluations`, `final_time`, `final_state`, `first_attempt_error_norm`, and `first_accepted_step`.

### 3.8 `src/export_results.py`

Creates simulation result artifacts: Cartesian history CSV, Keplerian elements CSV (via `keplerian_from_eci`), energy and angular momentum time series CSVs, and console summaries.

Changes (recent):
- Resamples the integrator output onto a uniform grid prior to writing CSVs (default 10 s step). The interpolator used is shape-preserving (PCHIP) to retain non-linear trajectory features.
- Writes an additional `orbit_angular_momentum.csv` containing the angular momentum vector components (`hx,hy,hz`), magnitude `h_mag`, and relative/absolute deviations.

### 3.9 `src/symplectic_integrate.py`

Implicit Gauss–Legendre symplectic integrator used for the `--integrator symplectic` propagation pathway. This is a fully-implicit Runge–Kutta collocation method that is symplectic for Hamiltonian systems (including the two-body problem) and achieves order 8 using s=4 stages.

**Method**

- **Butcher tableau**: s=4 Gauss–Legendre collocation (order 2s = 8). Nodes `c` are Legendre quadrature points shifted from [-1, 1] to [0, 1]; weights `b` are the corresponding quadrature weights; the RK matrix `A` is obtained by integrating the Lagrange basis polynomials from 0 to each `c_i`.
- **Nonlinear solve**: At each step, the stage derivatives `K_i` are solved via SciPy's `scipy.optimize.root` using the MINPACK `hybr` (modified Powell hybrid) method. The system of `s × (2d)` equations is packed into a single residual vector; the Jacobian is not supplied explicitly (approximated internally by `hybr`).
- **Warm start**: The converged `K` from the previous accepted step is used as the initial guess for the next step's nonlinear solve. If that solve fails, the integrator retries with a fallback initial guess built from the RHS evaluated at the current state.
- **Tolerance control**: The solver tolerance is configurable via the `GaussLegendreTol` option (default `1e-14`). Additional `hybr`-specific options `GaussLegendreMaxFEV` and `GaussLegendreXtol` are also exposed.
- **RHS specialization**: The integrator uses an internal two-body RHS (`_two_body_rhs`) built from `_acceleration` with the gravitational parameter `mu` from options (defaults to `constants().mu_earth`). The `fun` parameter is accepted for API compatibility but is not used; the integrator is specialized to central-body gravity.

**State layout and step control**

- **State vector**: Even-sized `[r, v]` layout — `[x, y, z, vx, vy, vz]` for this project. The dimension `d` is inferred as `y.size // 2`.
- **Fixed step size**: Determined from options, checked in order `SymplecticStep` → `InternalStep` → `InitialStep`, defaulting to 1.0 s. The step size is held constant across the integration.
- **Output behavior**: Returns states exactly at requested `t_eval` times by clamping the final step of each output interval to land on the next output time.
- **Direction handling**: Automatically detects forward or backward integration from the sign of `t_eval[-1] - t_eval[0]`.

**Return contract**

`(t_eval, y_out, stats)` where `stats` is a `SymplecticStats` dataclass with:

| Field | Description |
|---|---|
| `accepted_steps` | Number of successful Gauss–Legendre steps taken |
| `rejected_steps` | Always 0 (step rejection is not implemented for the implicit solver) |
| `function_evaluations` | Total RHS evaluations during nonlinear solves |
| `final_time` | Time reached at end of integration |
| `final_state` | State vector at final time |
| `first_attempt_error_norm` | Always `NaN` (not applicable to the implicit solver) |
| `first_accepted_step` | Magnitude of the first completed step (seconds) |

The `SymplecticStats` structure mirrors PD853's stats interface for consistent downstream reporting.

**Symplecticity and conservation properties**

As a Gauss–Legendre Runge–Kutta method, the integrator is symplectic for Hamiltonian systems and exactly conserves quadratic first integrals (including angular momentum components in the two-body problem). It is not energy-preserving exactly (unlike, e.g., a projection method), but owing to its high order and symplectic nature, energy drift is bounded over long integration intervals — a key advantage over non-symplectic methods for orbital dynamics.

## 4. Validation Module Documentation (validation/)

### 4.1 Conservation error series (energy and angular momentum)

Specific orbital energy and angular-momentum error series are generated at export time and consumed by the validation routines:

- `src/export_results.py` writes `orbit_energy.csv` and `orbit_angular_momentum.csv` with columns `time_s`, the conserved quantity, and the absolute/relative deviations (`dE_abs`, `dE_rel`, `dH_abs`, `dH_rel`).
- `compare_analytical()` reads those CSV error columns to report scalar conservation statistics.
- `plot_conservation()` (see 4.3) reads the same exported series to produce `energy_error.png` and `angular_momentum_error.png`.

### 4.2 `validation/compare_analytical.py`

Provides two comparison paths against the analytical two-body reference:

- `compare_analytical(t_vector, y_matrix, orbit_params, output_dir)` — prints scalar and vector error statistics and writes `analytical_comparison.csv`. It treats the exported CSVs as the source of truth and reads `orbit_cartesian.csv`, `orbit_energy.csv`, and `orbit_angular_momentum.csv` from the output folder, requiring identical row counts across the three files.

- `create_comparison_plots(output_dir, orbit_params, integrator='pd853', stk_csv=None, show=False)` — creates the validation plot set under `output/<integrator>/STKcomparison/`, comparing the integrator output against the **STK simulation results** (`stk_csv`, default `STK_input/Satellite1_Results.csv`) and the analytical reference:
  - Computes integrator-vs-analytical errors for position, velocity, specific angular momentum, and specific orbital energy from `orbit_cartesian.csv`.
  - Loads the STK reference CSV via `_load_stk_reference` (defaults to `STK_input/Satellite1_Results.csv`), converting km/seconds units to SI and using a case-insensitive column lookup. Position, velocity, `Delaunay_G`, and `Semimajor_Axis` columns are consumed when present; km-units values are converted to meters.
  - Interpolates the analytical reference onto the STK time grid and writes `stk_comparison_errors.csv` with STK-vs-analytical errors.
  - Writes PNG error plots for the x/y/z position components, position magnitude, vx/vy/vz velocity components, velocity magnitude, |h|, and specific energy, each overlaid with the STK curve (dashed) when STK data is available.
  - Parses the OPM file (`--orbit`, default `STK_input/Satellite1.opm`) via `_load_orbit_from_opm` to build the `OrbitParameters` baseline; falls back to `orbital_parameters(verbose=False)` if the file is missing.

### 4.3 `validation/plot_conservation.py`

Generates diagnostic single-panel error plots of specific orbital energy and specific angular momentum vs. time against the analytical-value baselines. Outputs `energy_error.png` and `angular_momentum_error.png` under `output/<integrator>/`.

Behavior update: `plot_conservation.py` will read `orbit_energy.csv` and `orbit_angular_momentum.csv` when both are available and plot the exported `dE_abs`/`dH_abs` error series; if not present it computes energy and |h| from the provided `y_matrix`.

### 4.4 `validation/comparative_plots.py`

Generates **side-by-side comparison plots** between the `pd853` and `symplectic` integrators by overlaying their conservation-error curves against the analytical two-body reference. The module reads the `analytical_comparison.csv` files produced by `compare_analytical()` for each integrator and writes all results to `output/comparison/`.

Public entry point:

- `create_comparative_plots(pd853_dir, symplectic_dir, output_dir=None, orbit_params=None, show=False, log_scale=True)` — returns the comparative output directory path (`Path`).
  - Loads `analytical_comparison.csv` from each integrator directory (raises `FileNotFoundError` if either is missing, prompting you to run `compare_analytical()` first).
  - If the two integrators share the same time grid, the curves are overlaid directly; otherwise both datasets are interpolated (`np.interp`) onto the union time grid before plotting.
  - Builds four magnitude overlay plots (position `||r||`, velocity `||v||`, angular momentum `|h|`, specific energy) and two three-panel component overlay plots (position `x/y/z`, velocity `vx/vy/vz`).
  - When `log_scale=True` (default), the magnitude and component plots use a symmetric-log (`symlog`, `linthresh=1e-15`) y-axis so that very small errors stay visible across the full dynamic range.
  - Drops the first data point of every series before plotting so the `t = 0` transient does not dominate the comparison.
  - Writes `summary_statistics.csv` with `integrator`, `metric`, `unit`, `max_abs`, `mean_abs`, and `rms` columns for both integrators.
  - When `orbit_params` is supplied, also writes a Markdown `comparison_report.md` (orbit-parameter header, methodology, RMS summary table, detailed max/mean/RMS table, per-metric winner, and generated-plot listing).
  - `output_dir` defaults to `<parent of pd853_dir>/comparison`, i.e. `output/comparison`.

Metrics compared (integrator-vs-analytical):

| Metric | CSV column in `analytical_comparison.csv` | Unit |
|---|---|---|
| Position error \|\|r\|\| | `r_error_norm_m` | m |
| Position relative error | `r_error_rel` | 1 |
| Velocity error \|\|v\|\| | `v_error_norm_ms` | m/s |
| Velocity relative error | `v_error_rel` | 1 |
| Angular momentum error \|h\| | `\|h\|_error_m2s` | m^2/s |
| Angular momentum relative error | `\|h\|_error_rel` | 1 |
| Energy error | `energy_error_Jkg` | J/kg |
| Energy relative error | `energy_error_rel` | 1 |

Curve styling: `pd853` is drawn as a solid blue line and `symplectic` as a dashed orange line.

Artifacts written to `output/comparison/`:

- `comparative_position_error.png`
- `comparative_velocity_error.png`
- `comparative_angular_momentum_error.png`
- `comparative_energy_error.png`
- `comparative_position_components.png` (x/y/z three-panel overlay)
- `comparative_velocity_components.png` (vx/vy/vz three-panel overlay)
- `summary_statistics.csv`
- `comparison_report.md` (only when `orbit_params` is provided)

### 4.5 `validation/compare_integrators.py`

Standalone orchestrator that runs the **full** comparison pipeline for both integrators in one shot. It reuses `_load_orbit_from_opm`, `compare_analytical()`, and `create_comparison_plots()` from `validation.compare_analytical` plus `create_comparative_plots()` from `validation.comparative_plots`, and inserts the repository root into `sys.path` so it can be launched either as a script or as a module.

Execution phases (`run_comparison(orbit_path, output_dir, comparison_dir=None, show=False) -> Path`):

1. **Phase 0** — Load orbit parameters from the OPM file (`_load_orbit_from_opm`).
2. **Phase 1** — For each integrator (`pd853` and `symplectic`): run `compare_analytical()` to (re)generate `analytical_comparison.csv`, then `create_comparison_plots()` to (re)generate the individual `output/<integrator>/STKcomparison/` plots (each integrator compared against the STK simulation results and the analytical reference).
3. **Phase 2** — Run `create_comparative_plots()` with `log_scale=True` to overlay both integrators' error curves into `output/comparison/` and emit the summary report.
4. **Phase 3** — Print the list of generated comparative outputs.

CLI flags (`_parse_args`):

| Flag | Default | Description |
|---|---|---|
| `--show` | off | Display generated plots interactively |
| `--output-dir` | `<repo>/output` | Base output directory containing the `pd853/` and `symplectic/` sub-directories |
| `--orbit` | `<repo>/STK_input/Satellite1.opm` | Path to the OPM file |
| `--comparison-dir` | `<output-dir>/comparison` | Output directory for the comparative overlay plots |

Example invocations:

```bash
python -m validation.compare_integrators
python -m validation.compare_integrators --show
python validation/compare_integrators.py --output-dir output
python -m validation.compare_integrators --output-dir output --orbit STK_input/Satellite1.opm --comparison-dir output/comparison
```

> **Note:** This workflow assumes both integrator runs already exist under `output/<integrator>/` (i.e. that `python leo_simulator.py` and `python leo_simulator.py --integrator symplectic` have been executed). It regenerates the per-integrator `analytical_comparison.csv` files from the exported CSVs before building the overlays.

## 5. Data and Artifact Notes

### 5.1 STK input data

> **Important:** Both `STK_input/Satellite1.opm` and `STK_input/Satellite1_Results.csv` are **gitignored** (explicitly listed in `.gitignore`). They are not tracked in version control.

You must place these files manually in the `STK_input/` directory before running the simulation:
- `Satellite1.opm` — Orbit Parameter Message file containing initial Cartesian state (`X`, `Y`, `Z`, `X_DOT`, `Y_DOT`, `Z_DOT`) and Keplerian elements
- `Satellite1_Results.csv` — STK-generated trajectory results with position, velocity, and orbital elements

Example files with the expected format are provided in the repository as `Satellite1.opm.example` and `Satellite1_Results.csv.example` (these *are* tracked in git).

### 5.2 Runtime output

Simulation artifacts are written to `output/<integrator>/` by default, where `<integrator>` is `pd853` or `symplectic`.
The root `output/terminal_log.txt` is retained as a pointer to the latest integrator-specific log.
The comparative integrator workflow (§4.4–§4.5) writes its overlay plots, `summary_statistics.csv`, and `comparison_report.md` to `output/comparison/`.

### 5.3 Typical Workflows (quick commands)

Run the complete simulation and validation:

```bash
python leo_simulator.py
```

Run with the symplectic integrator:

```bash
python leo_simulator.py --integrator symplectic
```

Generate STK conservation error figures from default input:

```bash
python STK_output_energy_angular_momentum_errors.py
```

Use a custom STK file and show plots interactively:

```bash
python STK_output_energy_angular_momentum_errors.py /absolute/path/to/Satellite1_Results.csv --show
```

Run the full `pd853`-vs-`symplectic` comparative analysis (regenerates the per-integrator comparisons and writes overlays plus a summary report to `output/comparison/`):

```bash
python -m validation.compare_integrators
```

Run the same comparative analysis and display the overlay plots interactively:

```bash
python -m validation.compare_integrators --show
```
