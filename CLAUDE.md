# CLAUDE.md — Ship Simulator

This file is the authoritative guide for AI assistants (Claude and others) working
in this repository. Read it fully before writing, editing, or deleting any code.

---

## Project Overview

`shipsimulator` is a **naval/maritime physics simulation** written in Python.
It models the 6-degrees-of-freedom (6-DOF) dynamics of surface vessels operating
in realistic environmental conditions (wind, waves, ocean current). The project
is intended for:

- Research and algorithm prototyping (autopilot, collision avoidance, path planning)
- Training data generation for maritime ML models
- Educational use (understanding ship hydrodynamics)

The simulation runs headlessly (CLI-driven scenarios) with optional 2-D
visualization via Matplotlib.

---

## Tech Stack

| Layer | Tool | Version floor |
|---|---|---|
| Language | Python | 3.11+ |
| Physics / numerics | NumPy, SciPy | latest stable |
| CLI | Typer | latest stable |
| Visualization | Matplotlib | latest stable |
| Testing | pytest, pytest-cov | latest stable |
| Lint + format | Ruff | latest stable |
| Type checking | mypy (strict) | latest stable |
| Package manager | uv | latest stable |

---

## Repository Layout

```
shipsimulator/
├── CLAUDE.md                        ← AI assistant guide (this file)
├── README.md                        ← Human-facing overview
├── pyproject.toml                   ← Project metadata, deps, tool config
├── src/
│   └── shipsimulator/
│       ├── __init__.py
│       ├── core/                    ← Physics engine (no I/O allowed here)
│       │   ├── constants.py         ← Physical constants (g, rho_water, etc.)
│       │   ├── vessel.py            ← VesselState dataclass (pos, vel, heading)
│       │   ├── dynamics.py          ← Equations of motion — 6-DOF ODE
│       │   ├── environment.py       ← Wind, wave, current models
│       │   └── propulsion.py        ← Engine / thruster force models
│       ├── navigation/              ← Autopilot, waypoints, COLREGS avoidance
│       │   ├── autopilot.py
│       │   └── waypoints.py
│       ├── scenarios/               ← Pre-built runnable scenarios
│       │   └── straight_line.py
│       ├── viz/                     ← Visualization helpers (Matplotlib)
│       │   └── plot.py
│       └── cli.py                   ← Typer entry-point: `shipsim run <scenario>`
├── tests/
│   ├── unit/                        ← Pure unit tests (no file I/O, no network)
│   └── integration/                 ← End-to-end scenario tests
└── docs/
    └── physics.md                   ← Governing equations and references
```

---

## Development Setup

```bash
# 1. Install uv (if not already installed)
curl -Ls https://astral.sh/uv/install.sh | sh

# 2. Install all dependencies (creates .venv automatically)
uv sync --dev

# 3. Activate the virtual environment
source .venv/bin/activate

# 4. Verify everything works
pytest
```

---

## Common Commands

```bash
# Run all tests
pytest

# Run tests with coverage report
pytest --cov=shipsimulator --cov-report=term-missing

# Lint (check only)
ruff check .

# Auto-fix lint issues
ruff check --fix .

# Format code
ruff format .

# Type-check
mypy src/

# Run a simulation scenario from the CLI
shipsim run straight_line --duration 600 --dt 0.1

# Run linting + type-check + tests in sequence (pre-commit gate)
ruff check . && ruff format --check . && mypy src/ && pytest
```

---

## Key Conventions

### Units — always SI

All quantities in library code use SI units unless explicitly documented otherwise.

| Quantity | Unit |
|---|---|
| Distance | metres (m) |
| Time | seconds (s) |
| Angle | radians (rad) |
| Speed | m/s |
| Mass | kg |
| Force | N |
| Torque | N·m |
| Pressure | Pa |

Document units in every public function's docstring. Example:

```python
def compute_drag(velocity: np.ndarray, rho: float) -> np.ndarray:
    """
    Compute hydrodynamic drag force.

    Args:
        velocity: Vessel velocity in body frame, shape (3,), units: m/s.
        rho: Water density, units: kg/m³.

    Returns:
        Drag force vector, shape (3,), units: N.
    """
```

### NumPy array shape conventions

| Variable | Shape | Notes |
|---|---|---|
| Position (x, y, z) | `(3,)` | Earth-fixed NED frame |
| Velocity (u, v, w) | `(3,)` | Body-fixed frame |
| Euler angles (φ, θ, ψ) | `(3,)` | roll, pitch, yaw |
| Angular velocity (p, q, r) | `(3,)` | Body-fixed frame |
| Full state vector | `(12,)` | pos + vel + angles + ang_vel |
| Time series of states | `(N, 12)` | N time steps |

### No I/O in `core/`

The `core/` package must be pure physics — no `print()`, no file reads/writes,
no network calls. Use `logging` at `DEBUG` level if tracing is needed.

### Type annotations — mandatory on all public symbols

```python
# Good
def integrate(state: np.ndarray, dt: float) -> np.ndarray: ...

# Bad — missing annotations
def integrate(state, dt): ...
```

### Physical constants live in one place

Add constants to `src/shipsimulator/core/constants.py` only. Never hardcode
physical constants (e.g. `9.81`, `1025.0`) inline in other modules.

```python
# constants.py
GRAVITY: float = 9.80665       # m/s²
RHO_SEAWATER: float = 1025.0   # kg/m³ (15 °C, 35 ppt)
RHO_AIR: float = 1.225         # kg/m³ (15 °C, sea level)
```

### Logging

```python
import logging
logger = logging.getLogger(__name__)

# Use, never print()
logger.debug("State at t=%.2f: %s", t, state)
```

---

## Testing Conventions

- **Unit tests** live in `tests/unit/` and mirror the `src/` layout.
- **Integration tests** live in `tests/integration/` and run full scenarios.
- Use `pytest.mark.parametrize` for physics edge cases (zero wind, extreme angles, etc.).
- All tests must be deterministic — seed any RNG with a fixed value.
- Aim for >90 % line coverage on `core/`.

Example test pattern:

```python
import numpy as np
import pytest
from shipsimulator.core.dynamics import compute_acceleration

@pytest.mark.parametrize("speed,expected_sign", [
    (np.array([5.0, 0.0, 0.0]), -1),   # forward motion → drag opposes
    (np.array([-5.0, 0.0, 0.0]), +1),  # reverse motion → drag opposes
])
def test_drag_opposes_motion(speed, expected_sign):
    acc = compute_acceleration(speed, ...)
    assert np.sign(acc[0]) == expected_sign
```

---

## Commit Message Style

Use **Conventional Commits** format:

```
<type>(<scope>): <short summary>

[optional body]
```

| Type | When to use |
|---|---|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `test` | Adding or fixing tests |
| `refactor` | Refactoring without behaviour change |
| `docs` | Documentation only |
| `chore` | Build scripts, CI, tooling |
| `perf` | Performance improvement |

Examples:
```
feat(dynamics): add Coriolis force to 6-DOF equations
fix(propulsion): clamp thrust to [0, max_thrust] range
test(environment): parametrize wind model for calm/storm conditions
```

---

## AI Assistant Guidelines

### Before writing any code

1. Read all files in `src/shipsimulator/core/` to understand existing physics models.
2. Check `constants.py` before introducing any numeric literal.
3. Search for existing utilities with `grep` or `Glob` before creating new helpers.
4. Understand the array shape conventions above — wrong shapes cause silent errors.

### What you can do autonomously

- Add/edit source files and tests.
- Run `ruff`, `mypy`, and `pytest` to verify changes.
- Create new scenario files under `scenarios/`.

### Always confirm with the user before

- Changing or removing physical constants.
- Modifying the public API of `VesselState` or the core ODE interface.
- Adding new runtime dependencies (edit `pyproject.toml`).
- Pushing commits or opening pull requests.
- Deleting any file.

### Physics correctness

- Cite the source (textbook, paper, standard) for every new physical model added.
- Add the reference to `docs/physics.md`.
- Never silently drop terms from governing equations for simplicity without a comment.

### Do not

- Introduce `print()` statements in library code.
- Hardcode physical constants inline.
- Skip type annotations on new public functions.
- Add features not requested in the current task.
