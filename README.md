# Dagster GCP Pipeline Simple

A minimal repo demonstrating a Dagster pipeline with GCP-related integrations, including Snowflake, MongoDB, and dlt integrations.

## Project Structure

```
dagster-gcp-pipeline-simple/
├── dagster_gcp_pipeline/    # Main package
│   ├── __init__.py
│   ├── definitions.py       # Dagster code location definitions
│   └── defs/               # Additional definitions
├── Makefile                # Common development tasks
├── pyproject.toml          # Project configuration and dependencies
└── README.md
```

## Clone the repo

```sh
git clone git@github.com:Siqi-Hu/dagster-gcp-pipeline-simple.git
cd dagster-gcp-pipeline-simple
```

## Prerequisites

- Python 3.13 or newer (see `pyproject.toml`)
- `uv` (required for dependency management)
- `make` (for running common tasks)

## Quick Start

For first-time setup with all dependencies and pre-commit hooks:

```sh
make setup
```

This will install all dependencies (including dev tools) and configure pre-commit hooks.

## Setup Options

### Option 1: Using Makefile (Recommended)

View all available commands:

```sh
make help
```

Install dependencies:

```sh
make dev-install    # Install all dependencies including dev tools
make install        # Install production dependencies only
```

### Option 2: Manual Setup with uv

1. Create virtual environment and install all dependencies:

```sh
uv venv --python 3.13
uv sync --all-groups
```

2. Install production dependencies only:

```sh
uv venv --python 3.13
uv sync --no-dev
```

### Option 3: Plain virtualenv + pip

If you prefer not to use `uv`:

```sh
python3 -m venv .venv
source .venv/bin/activate
pip install -e .
```

## Development

### Start the Dagster UI

Once dependencies are installed, start the local Dagster UI:

```sh
uv run dagster dev
```

Or use the CLI shorthand:

```sh
uv run dg dev
```

The UI will be available at `http://localhost:3000`.

### Code Quality

Run pre-commit hooks on all files:

```sh
make pre-commit
```

### Clean Up

Remove cache and temporary files:

```sh
make clean
```

## Project Dependencies

### Runtime Dependencies
- `dagster` - Core Dagster framework
- `dagster-cloud` - Dagster Cloud integration
- `dagster-embedded-elt` - Embedded ELT capabilities
- `dagster-snowflake` - Snowflake integration
- `dlt[snowflake]` - Data load tool with Snowflake support
- `pymongo` - MongoDB driver
- `scikit-learn` - Machine learning library

### Development Dependencies
- `dagster-webserver` - Local Dagster UI
- `dagster-dg-cli` - Dagster CLI tools
- `pytest` - Testing framework
- `ruff` - Fast Python linter and formatter
- `pre-commit` - Git pre-commit hooks

## Quick Checks

- Verify Python version: `python --version` (should be >= 3.13)
- Verify `dg` CLI is available: `uv run dg --version`
- List all make commands: `make help`

## Troubleshooting

- **Virtual environment not active**: Prefix commands with `uv run` or activate with `source .venv/bin/activate`
- **Port in use**: If the UI doesn't start, check for other services on port 3000
- **Missing dependencies**: Run `make setup` or `make dev-install` to reinstall
- **Pre-commit issues**: Ensure hooks are installed with `uv run pre-commit install`
