This document consolidates the repository's end-to-end usage and module details.

## 1. End-to-End Program: leo_simulator.py

### 1.1 What It Does

`leo_simulator.py` is the primary simulation pipeline. It:

- Loads orbit summary parameters (defaults or STK_input/Satellite1.opm when available)
- Builds the propagated initial state directly from OPM Cartesian fields (`X`, `Y`, `Z`, `X_DOT`, `Y_DOT`, `Z_DOT`) when present
- Uses Keplerian-to-ECI conversion only as a fallback initialization path when OPM Cartesian fields are unavailable
- Integrates trajectory over 24 hours using a selectable propagation scheme (`rk78` or `symplectic`)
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
python -m leo_simulator --integrator rk78
```

- Programmatic execution:

```bash
python -c "from leo_simulator import run_simulation; run_simulation()"
```

- Programmatic execution with explicit integrator argument list:

```bash
python -c "from leo_simulator import run_simulation; run_simulation(['--integrator', 'symplectic'])"
```

The default integrator is `rk78` when `--integrator` is not provided.
All three modes run the same simulation workflow and write outputs to `output/<integrator>/`.

### 1.3 Generated Outputs

- `output/<integrator>/orbit_cartesian.csv`
- `output/<integrator>/orbit_elements.csv`
- `output/<integrator>/orbit_energy.csv`
 - `output/<integrator>/orbit_angular_momentum.csv`  
- `output/<integrator>/energy_conservation.csv`
- `output/<integrator>/angular_momentum_conservation.csv`
- `output/<integrator>/analytical_comparison.csv`
- `output/<integrator>/energy_vs_time.png`
- `output/<integrator>/angular_momentum_vs_time.png`
- `output/<integrator>/terminal_log.txt`
- `output/terminal_log.txt` (root pointer file indicating latest integrator-specific log)

Notes on exports and validation input:
- The export step now resamples the integrator outputs onto a uniform fixed-time grid (default 10 s) before writing CSVs. The export uses a shape-preserving non-linear interpolator to avoid flattening non-linear orbital motion.
- The resampling step is interactive at export time: the user is prompted for the export grid step in seconds (press Enter to accept the default 10 s).
- Validation routines (`validation/*`) prefer the exported CSV artifacts when present. `leo_simulator.py` reads the exported `orbit_cartesian.csv` after export and passes that fixed-grid `t,y` to the validators so validation runs against the exported, uniformly-gridded dataset.

## 2. STK Post-Processing Program: STK_output_energy_angular_momentum_errors.py

#### 2.1 What It Does

This script reads an STK results CSV (default: `STK_input/Satellite1_Results.csv`) and extracts:

- `Delaunay_G (km^2/sec)` (specific angular momentum proxy)
- `Semi-major Axis (km)`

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

### 3.7 `src/rk78_integrate.py`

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

Standalone fixed-step Velocity Verlet (symplectic leapfrog) integrator used for the `--integrator symplectic` propagation pathway.

Key details:

- Method: kick-drift-kick Velocity Verlet update
- Intended state layout: even-sized `[r, v]` state vector (for this project: `[x, y, z, vx, vy, vz]`)
- Output behavior: returns states exactly at requested `t_eval` times
- Option handling: uses `SymplecticStep` when provided; otherwise falls back to `InternalStep` / `InitialStep`
- Return contract: `(t_eval, y_out, stats)` where `stats` includes accepted/rejected step counters, function evaluations, final time/state, and first accepted step metadata for consistent reporting with RK78 path

## 4. Validation Module Documentation (validation/)

### 4.1 `validation/energy_check.py`

Computes and reports conservation performance:

- Specific orbital energy drift relative to the initial numerical state
- Specific angular momentum drift relative to the initial numerical state
- Prints analytical expected specific energy from orbit parameters for comparison
- Writes `energy_conservation.csv` and `angular_momentum_conservation.csv`

Behavior update: when present, `validation/energy_check.py` will read `orbit_energy.csv` and/or `orbit_angular_momentum.csv` from the run output folder and use those exported series for checks; otherwise it falls back to computing the same metrics from the provided integrator arrays.

### 4.2 `validation/compare_analytical.py`

Compares numerical trajectory with the analytical two-body reference, reporting position error (max/mean/RMS), relative error, and period sanity checks. Outputs `analytical_comparison.csv`.

Behavior update: `compare_analytical.py` will use `orbit_cartesian.csv` from the output folder when present (positions + velocities if available) for analytical position comparisons; otherwise it uses the arrays passed by the caller.

### 4.3 `validation/plot_conservation.py`

Generates diagnostic plots of energy and angular momentum vs. time, including zoomed error panels against the analytical value reference line. Outputs PNGs under `output/`.

Behavior update: `plot_conservation.py` will read `orbit_energy.csv` and `orbit_angular_momentum.csv` when both are available and plot those exported series; if not present it computes energy and |h| from the provided `y_matrix`.

## 5. Data and Artifact Notes

### 5.1 STK input data

`STK_input/Satellite1_Results.csv` is intentionally not tracked in git. Maintain canonical STK input as a release asset using `scripts/update_release_asset.sh` or `scripts/update_release_asset.ps1`.

### 5.2 Runtime output

Simulation artifacts are written to `output/<integrator>/` by default, where `<integrator>` is `rk78` or `symplectic`.
The root `output/terminal_log.txt` is retained as a pointer to the latest integrator-specific log.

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


