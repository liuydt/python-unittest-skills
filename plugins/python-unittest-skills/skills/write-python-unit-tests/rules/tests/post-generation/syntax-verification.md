---
title: Post-Generation Syntax and Import Verification
impact: HIGH
impactDescription: ensures generated tests parse and import successfully before delivery
tags: python, tests, syntax, imports, verification
---

## Post-Generation Syntax and Import Verification

Python has no compile step, but generated tests must still be verified to parse and import cleanly before running them. Fix any issues before completing the task.

### Verification Commands

| Check | Command |
|-------|---------|
| Syntax | `python -m py_compile tests/test_order_service.py` |
| Imports + collection | `python -m unittest discover -s tests -p "test_order_service.py" --locals -k nothing_matches` or simply attempt the run (next rule) |
| Import in isolation | `python -c "import tests.test_order_service"` (from project root) |

The fastest reliable check is to let `unittest` load the module — import errors surface immediately as module-level failures.

### Process

1. **Create the test file** in the correct location
2. **Run** `python -m py_compile <test_file>` — catches syntax errors
3. **Attempt test discovery/execution** — catches import errors
4. **If it fails:**
   - Read the traceback bottom-up
   - Fix the issue (see common issues below)
   - Re-run
5. **Repeat until clean** (max 5 attempts)

### Common Issues and Fixes

**ModuleNotFoundError for the code under test:**
```text
ModuleNotFoundError: No module named 'myapp'
```
- Run from the project root, not from inside `tests/`
- For src layouts: ensure the package is installed (`pip install -e .`) or the runner is configured for it — check how EXISTING tests are run (tox.ini, Makefile, CI config) and use the same invocation
- Do not "fix" this with `sys.path.insert` hacks unless the project already uses that pattern

**Wrong patch target:**
```text
AttributeError: <module 'myapp.order_service'> does not have the attribute 'charge'
```
- The name is imported/used under a different name in the module — re-read the target module's imports and patch the name as it appears there

**ImportError from missing test-time dependency:**
- Do not add new dependencies — restructure the test to use only `unittest`/`unittest.mock`, or ask the user

**IndentationError / SyntaxError:**
- Check for mixed tabs/spaces and unclosed brackets; match the project's Python version (walrus, `match`, `X | None` all have version floors)

### Verification Checklist

- [ ] Test file is in the correct directory with `test_` prefix
- [ ] `python -m py_compile` succeeds
- [ ] The module imports without error from the project root
- [ ] Imports reference real names (verified against source, not guessed)

**IMPORTANT:** Never deliver tests that don't import. Always verify before completing the task.
