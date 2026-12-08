# CellProfiler Development Guide for AI Agents

## General Concepts

- A **CellProfiler Module** is not a python module meant to be importable, but rather an instance of the **Module** class, forming a unit of a **CellProfiler Pipeline** (like a node in a DAG) that takes inputs of images, objects, or measurements from previous **CellProfiler Modules**, and produces outputs of images, objects, and/or measurements for subsequent **CellProfiler Modules**.
- A **CellProfiler Module** has parameters/settings that affect how it operates on inputs.

## Build/Test Commands
```bash
# Install dependencies (use pixi)
pixi install -e dev

# Activate virtual environment
pixi shell -e dev # also does install if necessary

# Run tests
pixi run -e dev pytest tests/frontend tests/core tests/library  # All tests
pixi run -e dev pytest tests/frontend/modules/test_align.py  # Single test file
pixi run -e dev pytest tests/core -k "test_pipeline" -v  # Pattern match tests

# Run CellProfiler
pixi run -e dev cp
```

## Project Structure
- `src/frontend` - Code for `cellprofiler`; frontend package contianing code related to the CellProfiler GUI (using `wxPython`) and CLI, as well as code for CellProfiler modules.
    - `src/frontend/cellprofiler/modules` - CellProfiler modules for each module and, its settings, and lifecylcle methods (e.g. `run`).
      - The mathematical and image processing logic is currently in progress of being moved to the `cellprofiler_library` subpackage.
- `src/subpackages/core` - Code for `cellprofiler_core`; the core package acting as the engine for CellProfiler, which contains the pipeline system (which sets up and runs modules), the measurements, the image readers, the concurrency system (threading and multiprocessing), workspace, image set classes, utilities, and more.
- `src/subpackages/library` - Code for `cellprofiler_library`; an in-progress package containing all of the mathematical and image processing logic for modules to use.
- `distribution` - Scripts, assets, and configuration files for bundling the application for distribution to macOS, linux, windows, and docker.
- `tests/frontend` - Unit and integration tests for frontend code, `cellprofiler`.
- `tests/core` - Unit and integration tests for `cellprofiler_core`.
- `tests/library` - Unit and integration tests for `cellprofiler_library`.
- Ignore the following folders and files:
  * `.pixi/`
  * `.git/`
  * `pixi.lock`
  * `flake.lock`
  * `flike.nix`
  * `nix/`
  * `scripts/`
  * `.vscode/`
  * `.pytest_cache/`
  * `**/*.egg-info/`
  * `**/__pyacache__/`

## Code Style Guidelines
- Python >=3.11 supported (pixi pins 3.14), type hints encouraged but not enforced
- Use existing imports: numpy, scipy, scikit-image, matplotlib, wxPython
- Follow module patterns in src/frontend/cellprofiler/modules/
- Error handling: Use logging.Logger, avoid bare exceptions
- No code comments unless explicitly requested
- Naming: snake_case for functions/variables, PascalCase for classes
- Lint and format with ruff, configured in `ruff.toml`: `pixi run lint` (add `--fix` to autofix) and `pixi run fmt`
- Install the git pre-commit hooks once with `pixi run hooks`
- Discouraged from using pip, uv, conda, mamba, etc; only pixi
