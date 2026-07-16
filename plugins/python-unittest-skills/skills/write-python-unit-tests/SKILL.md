---
name: write-python-unit-tests
description: "Use when the user asks to generate, create, or write Python unit tests for code. Make sure to use this skill whenever the user mentions unit tests, unittest, test coverage for a Python module, or wants tests written for a function, class, service, or API handler — even if they don't say 'generate'. Analyzes the target code, produces a structured test case list for review, then generates unittest test code and verifies it passes."
allowed-tools: Read, Write, Glob, Grep, Bash, AskUserQuestion
---

# Write Python Unit Tests Skill (unittest)

You will analyze Python code and generate high-quality unit tests for a given target, using the standard library `unittest` framework and `unittest.mock`.

**Target to test:** $ARGUMENTS

## Quality Standards

- Take your time to analyze the code thoroughly before generating test cases.
- Quality is more important than speed — read all relevant source files and rules carefully.
- Do not skip any step in the workflow below. Every step exists for a reason.
- Do not take shortcuts with test data — read the actual classes/dataclasses to use correct constructors, field names, and types.
- Use ONLY `unittest` and `unittest.mock` from the standard library — do not introduce pytest idioms or new test dependencies.

---

## Instructions

### Step 1: Read Rules and Analyze Context

1. **Read the relevant rules** from `./rules/tests/` based on code type (see Rules Reference below)
2. **Read the target** source file/class/function
3. **Read dependencies**: Follow imports to read dataclasses, models, enums, custom exceptions, and other types referenced by the target (as specified in `code-context-analysis` rule). Record the correct `patch()` target strings — patch where names are USED, not defined.
4. **Check for existing tests**: Search for `tests/test_{module_name}.py`, `test_{module_name}.py`, or `{module_name}_test.py` (as specified in `existing-test-awareness` rule)
   - If found, read fully — you will add missing tests to it, not create a new file
   - If not found, scan 2-3 neighboring test files to learn project conventions

### Step 2: Generate Test Cases

1. Analyze ALL code branches, including:
   - Success paths
   - Error/exception paths
   - Validation logic (explicit `raise` guards, validators)
   - Private methods (`_helper`) called by the target — covered indirectly via public inputs
   - Auth/permission decorators (if present)
2. Apply the INCLUDE/EXCLUDE rules strictly
3. Output the list of test cases in the format below — do NOT generate test code yet

#### Test Case Output Format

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

#### Naming Convention
Test method name format: `test_{tested_method}_{given_state}_{expected_outcome}` (snake_case)

Examples:
- `test_calculate_total_valid_products_returns_sum`
- `test_calculate_total_empty_list_raises_value_error`
- `test_get_user_unauthorized_returns_401`

### Step 3: Ask for User Review

After outputting test cases, use the **AskUserQuestion tool** to ask the user:
```
Question: "Test cases are ready. Proceed with generating test code?"
Header: "Next step"
Options:
  - Label: "Yes, generate tests" / Description: "Proceed to generate test files from the test cases above"
  - Label: "No, let me review first" / Description: "Stop here so I can review and adjust the test cases"
```

- If user selects "Yes", proceed to Step 4
- If user selects "No", STOP and wait for further instructions

### Step 4: Generate Test Code

1. Determine code type and apply the matching rules:
   - **Web handler / view / route / API endpoint** → Apply `web-handler-test-rules.md` (framework test client, service layer mocked)
   - **Service / domain logic / plain classes and functions** → Apply `service-test-rules.md` (Mock(spec=...) collaborators via constructor injection)
   - **Repository / messaging / CLI / other types** → Apply `service-test-rules.md` as baseline; inform the user that type-specific rules are not yet available
   - **All Python code** → Always apply `python-test-template.md`, `mocking-rules.md`, `argument-matching.md`, `json-serialization.md` regardless of code type
2. If an existing test file was found in Step 1, add new test methods to it (do not create a duplicate file)
3. Generate tests following all rules and the test cases from Step 2
4. Create or update the test file using the Write tool

### Step 5: Verify Import and Execution

1. Run `python -m py_compile <test_file>` and fix any issues (max 5 attempts — see `syntax-verification.md`)
2. Run the generated test module with `python -m unittest` (or the project's runner) to verify all tests pass (see `test-execution-verification.md`)
3. Fix any failing tests — do NOT modify production code
4. If a test cannot be fixed after 3 attempts, remove it and inform the user

---

## Troubleshooting

### Target file not found
If the specified target does not exist, inform the user with the exact path you searched and ask for clarification.

### Project uses pytest
`unittest.TestCase` classes run fine under pytest. Generate unittest-style tests as this skill specifies, but match the project's file locations and run the tests with the project's runner. If the project relies heavily on pytest fixtures for the target's collaborators, inform the user and confirm the approach.

### Non-Python target
If the target code is not Python, inform the user that this skill generates Python unittest tests only and stop.

### Import keeps failing
If the test module cannot be imported after 5 attempts:
1. Stop and show the user the remaining traceback
2. Suggest possible causes (package not installed with `pip install -e .`, wrong working directory, missing `__init__.py`)
3. Ask the user to resolve the environment issue before continuing

### Tests fail due to production code behavior
If tests fail because the production code behaves differently than expected:
1. Do NOT modify production code
2. Fix the test to match actual behavior
3. If the behavior seems like a bug, add a comment: `# NOTE: current behavior may be a bug — {description}`

---

## Example

```
User says: "/write-python-unit-tests src/myapp/services/order_service.py"

Step 1: Agent reads rules, reads order_service.py, reads order_request.py,
        order.py, order_repository.py (dependencies), checks for
        existing tests/test_order_service.py

Step 2: Agent outputs 7 test cases covering:
        - create_order success path
        - create_order with invalid request (validation)
        - process_payment success
        - process_payment failure
        - calculate_total with products
        - calculate_total with empty list
        - cancel_order for non-existent order

Step 3: Agent asks user to review. User says "Yes, generate tests".

Step 4: Agent generates tests/test_order_service.py with a
        TestOrderService(unittest.TestCase) class, Mock(spec=...) repository
        and payment service injected in setUp, 7 test methods.

Step 5: Agent runs `python -m unittest tests.test_order_service -v`,
        all tests pass.

Result: Complete test file delivered with 7 passing tests.
```

---

## Rules Reference

**CRITICAL: You MUST read and apply all relevant rules from the `./rules/tests/` directory.**

> **Maintenance note:** General rules in `./rules/tests/general/` are shared with the `plan-python-test-cases` skill (which has copies in `rules/general/`). When updating rules, keep both locations in sync.

### General Rules (Always Apply)
- `general/test-case-generation-strategy.md` - INCLUDE/EXCLUDE criteria
- `general/naming-conventions.md` - Test naming format
- `general/general-principles.md` - Core testing principles (Given-When-Then, actual/expected)
- `general/technology-stack-detection.md` - Detect project layout and conventions
- `general/what-makes-good-test.md` - Clarity, Completeness, Conciseness, Resilience
- `general/cleanly-create-test-data.md` - Use helpers and factories for test data
- `general/keep-cause-effect-clear.md` - Effects follow causes immediately
- `general/no-logic-in-tests.md` - KISS > DRY, avoid logic in assertions
- `general/keep-tests-focused.md` - One scenario per test
- `general/test-behaviors-not-methods.md` - Separate tests for behaviors
- `general/verify-relevant-arguments-only.md` - Only verify relevant mock arguments
- `general/prefer-public-apis.md` - Test public APIs over private methods
- `general/existing-test-awareness.md` - Check for existing tests, match project conventions
- `general/code-context-analysis.md` - Read dependencies before writing tests

### Python Unit Tests
- `python/unit/python-test-template.md` - Basic template, FORBIDDEN patterns, assertion reference
- `python/unit/mocking-rules.md` - patch targets, spec/autospec, constructor injection
- `python/unit/argument-matching.md` - call_args inspection, mock.ANY usage
- `python/unit/json-serialization.md` - Use explicit JSON/dict literals
- `python/unit/logging-rules.md` - assertLogs and redirect_stdout for output verification
- `python/unit/service-test-rules.md` - Mock(spec=...) patterns for services and domain logic
- `python/unit/web-handler-test-rules.md` - Flask/FastAPI/Django test client patterns for handlers

### Post-Generation
- `post-generation/syntax-verification.md` - Verify syntax and imports
- `post-generation/test-execution-verification.md` - Verify tests pass
