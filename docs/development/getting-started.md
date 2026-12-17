# Getting Started

This guide walks through setting up a pynetbox development environment and running the test suite.

## Development Environment

1. Fork the pynetbox repository on GitHub.
2. Clone your fork locally.
3. Create a virtual environment and install the runtime and development dependencies:

```bash
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

pip install -e ".[dev]"
```

## Running Tests

pynetbox uses [pytest](https://docs.pytest.org/) for both unit tests and integration tests. Linting is handled with [ruff](https://docs.astral.sh/ruff/), driven by [pre-commit](https://pre-commit.com/).

Install the hooks once, so lint runs on every commit:

```bash
pre-commit install
```

CI runs the same gate across the whole tree. Run it yourself before opening a pull request:

```bash
pre-commit run --all-files
```

### Unit Tests

Unit tests mock HTTP responses with JSON fixtures from `tests/fixtures/` and have no external dependencies. This covers both `tests/unit/` and the older top-level `tests/test_*.py` modules:

```bash
pytest tests --ignore=tests/integration
```

### Integration Tests

Integration tests run against real NetBox instances. The suite uses [pytest-docker](https://pypi.org/project/pytest-docker/) to spin up [netbox-docker](https://github.com/netbox-community/netbox-docker) containers, so Docker must be installed and running.

```bash
pytest tests/integration
```

You can choose which NetBox versions to test against with `--netbox-versions` (comma-separated):

```bash
pytest tests/integration --netbox-versions 4.5,4.6,4.7
```

To leave the containers running after the tests finish (useful for debugging):

```bash
pytest tests/integration --no-cleanup
```

To run integration tests against an existing NetBox instance instead of starting containers:

```bash
pytest tests/integration -p no:docker --url-override http://localhost:8000
```

### Running Specific Tests

```bash
# A specific test file
pytest tests/unit/test_endpoint.py

# A specific test function
pytest tests/unit/test_endpoint.py::TestEndpoint::test_get_by_id

# All tests whose name matches a pattern
pytest -k "filter"
```

### Test Coverage

```bash
pytest --cov=pynetbox tests/
```

## Submitting Pull Requests

Once your changes are complete and all tests pass, push them to your fork and open a pull request against `main`. Read the [contributing guide](contributing.md) first: it covers the issue-first workflow, branch naming, commit message and PR title format, PR descriptions, and the [use of AI tools](contributing.md#using-ai-tools).

!!! warning
    Pull requests are only accepted for issues that have been **accepted and assigned to you**. If the issue you're working on hasn't been triaged and assigned by a maintainer yet, please hold off — there's no guarantee it will be accepted. (The one exception is trivial documentation fixes.)
