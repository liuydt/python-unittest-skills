---
title: Test Case Generation Strategy
impact: HIGH
impactDescription: ensures comprehensive coverage without redundant tests
tags: tests, test-cases, strategy, coverage, branches, python
---

## Test Case Generation Strategy

Apply strict INCLUDE/EXCLUDE criteria to generate meaningful test cases that cover all code branches without redundancy.

### INCLUDE:
- Each distinct code branch and outcome (success paths, error handling)
- Each unique return value or exception the method can produce
- For HTTP handlers: separate cases for status 400, 401, 403 (never merge these)
- Use concrete status codes only
- **Validation constraints**: Generate NEGATIVE test cases for each explicit validation (e.g., `raise ValueError` guards, pydantic/dataclass validators, custom `validate_*` functions) — invalid input that should fail validation
- **Custom validators**: Generate test cases that trigger validation failure

### EXCLUDE:
- Duplicate scenarios with same observable result
- Collection size variations (1, 2, 3 elements) unless code has EXPLICIT size-dependent logic
- Speculative cases (exotic Unicode, massive payloads) unless code explicitly handles them
- `None` arguments unless the parameter is typed `Optional[...]` / `| None` or the code explicitly checks for `None`
- Multiple tests for same exception type

**Incorrect:**

```python
# Merging different HTTP status codes
def test_get_user_invalid_request_returns_4xx(self): ...

# Testing collection sizes without explicit size logic
def test_process_items_one_item_success(self): ...
def test_process_items_two_items_success(self): ...
def test_process_items_three_items_success(self): ...

# Testing None without an Optional type hint or explicit None check
def test_calculate_none_input_raises_error(self): ...
```

**Correct:**

```python
# Separate tests for each HTTP status
def test_get_user_invalid_input_returns_400(self): ...
def test_get_user_unauthenticated_returns_401(self): ...
def test_get_user_forbidden_returns_403(self): ...

# Single test for collection processing (no size-dependent logic)
def test_process_items_valid_list_returns_processed_result(self): ...

# Only test None if the parameter is Optional or explicitly checked
def test_calculate_optional_input_none_returns_default(self): ...
```

### CRITICAL: Private/Protected Methods

When a method calls private methods (`_helper`, `__helper`), cover ALL their execution paths indirectly via different inputs to the public method. Do NOT call private methods directly in tests.

### Decision Strategy

Before adding each test case, ask:
1. Does it trigger a DIFFERENT code branch? If no -> skip
2. Does it produce a DIFFERENT observable outcome? If no -> skip
3. Does the code EXPLICITLY check this condition? If no -> skip

**FORBIDDEN:** Using "2xx", "4xx", "5xx" instead of concrete status codes (200, 400, 401, 403, 500).
