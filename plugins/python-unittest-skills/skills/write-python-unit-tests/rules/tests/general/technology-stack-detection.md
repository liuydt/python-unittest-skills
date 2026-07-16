---
title: Technology Stack Detection
impact: MEDIUM
impactDescription: ensures tests use correct project layout and conventions
tags: tests, technology, detection, python, unittest, conventions
---

## Technology Stack Detection

Before writing tests, detect the Python project's layout, dependencies, and test conventions.

### Project File Detection

| File | Meaning |
|------|---------|
| `pyproject.toml` | Modern Python project — check `[project.dependencies]`, `[tool.*]` sections |
| `setup.py` / `setup.cfg` | Legacy packaging — check `install_requires` |
| `requirements.txt` / `requirements-dev.txt` | Pinned dependencies |
| `Pipfile` / `poetry.lock` / `uv.lock` | Pipenv / Poetry / uv managed project |
| `tox.ini` / `noxfile.py` | Multi-environment test runner configuration |
| `manage.py` | Django project |
| `conftest.py` | pytest is in use in the project (see note below) |

### Test Framework: unittest

This skill generates tests using the **standard library `unittest`** framework:
- Test classes extend `unittest.TestCase`
- Assertions use `self.assertEqual`, `self.assertTrue`, `self.assertRaises`, etc.
- Mocking uses `unittest.mock` (`Mock`, `MagicMock`, `patch`)
- Tests run via `python -m unittest`

**Note:** If the project clearly uses pytest (a `conftest.py` with fixtures, `pytest` in dependencies, existing `pytest`-style tests), inform the user that this skill targets `unittest` and confirm before proceeding. `unittest`-style tests are still runnable by pytest, so generating `unittest.TestCase` classes is safe in mixed projects.

### Test File Locations

| Layout | Test Location |
|--------|---------------|
| `src/` layout (`src/mypackage/...`) | `tests/test_<module_name>.py` at project root |
| Flat layout (`mypackage/...`) | `tests/test_<module_name>.py` at project root |
| Existing per-package tests (`mypackage/tests/`) | Follow the existing convention |
| Django app | `<app>/tests/test_<module>.py` or `<app>/tests.py` (follow project convention) |

Mirror the source package structure inside `tests/` when the project already does so (e.g., `src/myapp/services/order.py` -> `tests/services/test_order.py`).

### Import Path Verification

Before writing tests, confirm how the target module is imported:
1. Check existing tests for their import style (`from myapp.services import order_service`)
2. For `src/` layouts, the package name (not `src`) is the import root
3. Ensure `tests/` directories have `__init__.py` only if the project convention requires it

### Apply Automatically

1. Match the project's existing test file locations and naming
2. Match the Python version features used in the codebase (e.g., don't use `match` statements if the project targets 3.9)
3. Use only `unittest` and `unittest.mock` from the standard library — do not introduce new test dependencies
