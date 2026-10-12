# Development Guide

## 1. Purpose

This guide describes the initial development workflow for AEGIS.

The instructions target Windows PowerShell and Python. Other operating systems may require small adjustments.

## 2. Prerequisites

Install the following tools:

- Git.
- Python 3.10 or a compatible version satisfying the project's Python requirement.
- A terminal such as PowerShell.
- A code editor.
- Internet access for obtaining project dependencies.

The project uses Python packaging metadata in `pyproject.toml`.

Development tooling currently includes:

- pytest for testing.
- Ruff for linting and formatting.

## 3. Clone the Repository

Clone the repository and enter the project directory:

    git clone https://github.com/aayush-borse/aegis.git
    cd aegis

## 4. Create a Virtual Environment

On Windows PowerShell:

    py -3.10 -m venv .venv

Activate it:

    .\.venv\Scripts\Activate.ps1

If PowerShell blocks activation, use an approved environment-specific workaround or invoke the environment's Python executable directly.

Verify the Python version:

    python --version

## 5. Install Development Dependencies

Install the project in editable mode with development dependencies:

    python -m pip install --upgrade pip
    python -m pip install -e ".[dev]"

Editable installation allows source changes to be reflected without reinstalling the project after every modification.

## 6. Run Tests

Execute the test suite:

    python -m pytest

The test suite should validate expected behavior, error conditions, and important invariants.

A successful test run only establishes that the included tests passed. It does not prove complete security or correctness outside the tested cases.

## 7. Run Code Quality Checks

Run Ruff linting:

    python -m ruff check .

Check formatting:

    python -m ruff format --check .

If formatting changes are necessary:

    python -m ruff format .

Review the resulting changes before committing.

## 8. Development Workflow

For each change:

1. Understand the behavior or requirement being addressed.
2. Identify the component responsible.
3. Define expected behavior and relevant failure cases.
4. Implement a focused change.
5. Add or update tests.
6. Run the relevant tests.
7. Run the full test suite and quality checks when appropriate.
8. Review the diff.
9. Update documentation if behavior or interfaces changed.
10. Commit the change with a clear message.

## 9. Testing Expectations

Tests should cover normal behavior, edge cases, and failure conditions.

For filesystem-related components, tests should prefer temporary directories rather than modifying real project files.

Tests should be deterministic and should not depend on external services unless explicitly designed as integration tests.

Where external dependencies or vulnerability data are involved, tests should distinguish mocked behavior from real integration behavior.

## 10. Coding Conventions

AEGIS follows the conventions configured in `pyproject.toml`.

Current expectations include:

- Python 3.10 compatibility.
- Consistent formatting.
- Ruff linting.
- Explicit error handling.
- Clear module and function responsibilities.
- Type annotations where they improve clarity.
- Tests for meaningful behavior.
- Documentation for public interfaces and important design decisions.

Avoid introducing abstractions that do not solve a demonstrated problem.

## 11. Git Workflow

Before starting work:

    git status
    git pull

Create a focused branch for substantial changes:

    git switch -c feat/manifest-parser

After implementation:

    python -m pytest
    python -m ruff check .
    python -m ruff format --check .
    git diff

Stage and commit only the intended files:

    git add src tests
    git commit -m "Add dependency manifest parser"

Push the branch:

    git push -u origin feat/manifest-parser

Use a pull request when collaborating or when review is appropriate.

The branch name and commit message above are examples.

## 12. Documentation Expectations

Documentation should reflect the actual implementation.

When a change affects component responsibilities, data flow, safety assumptions, or significant technical choices, update the relevant documentation.

Significant architectural decisions should be recorded with their context, alternatives, trade-offs, and consequences.

## 13. Security Expectations

Do not execute untrusted project code on the assumption that a virtual environment provides complete isolation.

Before introducing automated installation or command execution, consider filesystem access, credentials, network access, process permissions, resource consumption, and cleanup.

Never commit credentials, access tokens, private keys, or local environment files.

## 14. Troubleshooting

### Python is not recognized

Verify that Python is installed and available through the Python launcher or PATH.

### pytest cannot import the package

Confirm that the virtual environment is active and that the project was installed in editable mode.

### Ruff is not recognized

Invoke it through the active Python environment:

    python -m ruff check .

### Tests behave differently across environments

Check the Python version, dependency versions, environment variables, filesystem assumptions, and any external services used by the tests.

## 15. Contribution Standard

A contribution should be understandable, testable, reviewable, and consistent with the project's scope.

Prefer small changes with explicit behavior over large changes that combine unrelated responsibilities.

Correctness and transparent evidence take priority over adding features quickly.