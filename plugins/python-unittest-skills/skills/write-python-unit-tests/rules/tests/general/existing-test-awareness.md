---
title: Existing Test Awareness
impact: HIGH
impactDescription: prevents duplicate tests and keeps generated tests consistent with the project
tags: tests, existing-tests, conventions, duplicates, python
---

## Existing Test Awareness

Before generating tests, check whether tests for the target already exist and learn the project's conventions.

### Step 1: Find Existing Tests for the Target

Search for the target module's test file:
- `tests/test_{module_name}.py`
- `test_{module_name}.py` (any directory)
- `{module_name}_test.py`
- Grep for `import {module_name}` or `from {package} import {ClassName}` inside test directories

### Step 2: If a Test File Exists

1. **Read it fully** before writing anything
2. **Add missing tests to the existing file** — do NOT create a duplicate test file
3. **List which behaviors are already covered** and generate cases only for uncovered behaviors
4. **Match its style exactly**: assertion style, helper naming, setUp usage, mock patterns
5. Do not rename, reorder, or "improve" existing tests unless asked

### Step 3: If No Test File Exists

Scan 2-3 neighboring test files in the project to learn conventions:
- Test directory layout and file naming
- How the project imports the code under test
- How mocks are created (`patch` decorator vs context manager vs `setUp`)
- Whether tests use type hints, docstrings, base test classes

Follow what you find. Consistency with the project beats the generic template.

### Never Duplicate Coverage

Before adding a test case, check if an existing test already covers the same code branch with the same observable outcome — even if it is named differently. If coverage already exists, skip the case and note it in your summary.
