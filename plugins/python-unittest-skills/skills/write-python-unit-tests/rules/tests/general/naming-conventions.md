---
title: Test Naming Conventions
impact: HIGH
impactDescription: ensures consistent, readable test names that describe behavior
tags: tests, naming, conventions, readability, python
---

## Test Naming Conventions

Use consistent naming patterns that clearly describe the test scenario and expected outcome.

### Test File Naming

- `tests/test_<module_name>.py` — mirrors the source module name (e.g., `order_service.py` -> `tests/test_order_service.py`)

### Test Class Naming

- `Test<TestedClass>` extending `unittest.TestCase` (e.g., `class TestOrderService(unittest.TestCase):`)
- When a module has free functions rather than classes, group by behavior: `class TestCalculateTotal(unittest.TestCase):`

### Test Method Naming

Format: `test_{tested_method}_{given_state}_{expected_outcome}` (snake_case)

**Incorrect:**

```python
# Too vague
def test_calculate(self): ...

# No outcome described
def test_calculate_total_valid_products(self): ...

# Implementation details instead of behavior
def test_calculate_total_uses_list_comprehension_returns_sum(self): ...
```

**Correct:**

```python
# Clear state and outcome
def test_calculate_total_valid_products_returns_sum(self): ...

def test_calculate_total_empty_list_raises_value_error(self): ...

def test_get_user_unauthorized_returns_401(self): ...

def test_get_user_forbidden_returns_403(self): ...

def test_save_order_valid_order_persists_to_repository(self): ...

def test_delete_user_non_existent_id_raises_not_found_error(self): ...
```

### Naming Guidelines

1. **Be specific about the state/condition** - "valid_products" not "good_input"
2. **Be specific about the outcome** - "returns_401" not "fails"
3. **Use domain language** - "unauthorized" not "no_token"
4. **Avoid technical jargon** - describe behavior, not implementation
5. **Every test method MUST start with `test_`** - unittest discovery requires it
