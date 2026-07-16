---
name: plan-python-test-cases
description: "Use when the user asks to analyze Python code for test coverage, list what test cases are needed, plan tests, or review testing strategy — WITHOUT generating actual test code. Make sure to use this skill whenever the user wants a test plan, coverage analysis, or a list of scenarios to test for a Python function, class, or module."
allowed-tools: Read, Glob, Grep
---

# Plan Python Test Cases Skill

You will analyze Python code and generate a list of test cases that should be written for a given function/class, targeting the standard library `unittest` framework. This skill outputs test case descriptions only — it does NOT generate actual test code.

**Target to analyze:** $ARGUMENTS

## Quality Standards

- Take your time to analyze the code thoroughly before listing test cases.
- Quality is more important than speed — read all relevant source files and rules carefully.
- Do not skip reading the dependency modules. Understanding the full context produces better test cases.

---

## Instructions

### Step 1: Read Rules and Analyze Context

1. **Read the rules** from `./rules/general/` directory (see Rules Reference below)
2. **Read the target** source file/class/function specified above
3. **Read dependencies**: Follow imports to read dataclasses, models, enums, custom exceptions, and other types referenced by the target (as specified in `code-context-analysis` rule)
4. **Check for existing tests**: Search for `tests/test_{module_name}.py`, `test_{module_name}.py`, or `{module_name}_test.py` (as specified in `existing-test-awareness` rule) — if found, read it fully and focus only on behaviors not yet covered

### Step 2: Generate Test Cases

1. Analyze ALL code branches, including:
   - Success paths
   - Error/exception paths
   - Validation logic (explicit `raise` guards, validators)
   - Private methods (`_helper`) called by the target — covered indirectly via public inputs
   - Auth/permission decorators (if present)
2. Apply the INCLUDE/EXCLUDE rules strictly
3. Output the list of test cases in the specified format
4. Do NOT generate actual test code — only the test case descriptions

---

## Output Format

For each test case, provide:

```
## Test Cases for {ClassName}.{method_name}

### 1. {test_method_name}
- **Given:** {preconditions/input state}
- **When:** {action being tested}
- **Then:** {expected outcome}
- **Code branch:** {which code path this covers}

### 2. {test_method_name}
...
```

### Naming Convention
Test method name format: `test_{tested_method}_{given_state}_{expected_outcome}` (snake_case)

Examples:
- `test_calculate_total_valid_products_returns_sum`
- `test_calculate_total_empty_list_raises_value_error`
- `test_get_user_unauthorized_returns_401`
- `test_get_user_forbidden_returns_403`

---

## Troubleshooting

### Target file not found
If the specified target does not exist, inform the user with the exact path you searched and ask for clarification.

### Non-Python target
If the target code is not Python, inform the user that this skill analyzes Python code for unittest-style test cases only.

### All behaviors already covered
If the existing test file already covers all identified behaviors, output a summary stating that coverage is complete. List what is already tested. Do not invent additional test cases to justify the analysis.

---

## Example

```
User says: "/plan-python-test-cases src/myapp/services/order_service.py"

Step 1: Agent reads rules, reads order_service.py, reads order_request.py,
        order.py (dependencies), checks for existing tests/test_order_service.py.

Step 2: Agent outputs:

## Test Cases for OrderService.create_order

### 1. test_create_order_valid_request_saves_and_returns_order
- **Given:** Valid OrderRequest with product_id "product-1" and quantity 5
- **When:** create_order is called
- **Then:** Order is saved to repository and returned with generated ID
- **Code branch:** Success path

### 2. test_create_order_missing_product_id_raises_value_error
- **Given:** OrderRequest with product_id set to None
- **When:** create_order is called
- **Then:** ValueError is raised
- **Code branch:** Validation — product_id check
...
```

---

## Rules Reference

**CRITICAL: You MUST read and apply all rules from the following files before generating test cases:**

> **Maintenance note:** General rules in `./rules/general/` are shared with the `write-python-unit-tests` skill (which has copies in `rules/tests/general/`). When updating rules, keep both locations in sync.

### General Rules (Always Apply)
- `./rules/general/test-case-generation-strategy.md` - INCLUDE/EXCLUDE criteria for test cases
- `./rules/general/naming-conventions.md` - Test naming format
- `./rules/general/general-principles.md` - Core testing principles
- `./rules/general/what-makes-good-test.md` - Clarity, Completeness, Conciseness, Resilience
- `./rules/general/keep-tests-focused.md` - One scenario per test
- `./rules/general/test-behaviors-not-methods.md` - Separate tests for behaviors
- `./rules/general/prefer-public-apis.md` - Test public APIs over private methods
- `./rules/general/cleanly-create-test-data.md` - Use helpers and factories for test data
- `./rules/general/keep-cause-effect-clear.md` - Effects follow causes immediately
- `./rules/general/no-logic-in-tests.md` - KISS > DRY, avoid logic in assertions
- `./rules/general/technology-stack-detection.md` - Detect project layout and conventions
- `./rules/general/verify-relevant-arguments-only.md` - Only verify relevant mock arguments
- `./rules/general/existing-test-awareness.md` - Check for existing tests, avoid duplicates
- `./rules/general/code-context-analysis.md` - Read dependencies before analyzing
