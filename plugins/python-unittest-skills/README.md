# Python Unit Test Skills

A collection of AI agent skills for generating high-quality Python unit tests with the standard library **`unittest`** framework and **`unittest.mock`**. These skills encode battle-tested testing principles (largely adapted from Google's Testing on the Toilet series) with Python-specific rules for mocking, patching, logging verification, and web handler testing.

Ported from the Java-oriented [unit-tests-skills](https://github.com/clear-solutions/unit-tests-skills) (JUnit 5 / Mockito / AssertJ) to Python / unittest.

## Available Skills

| Skill | Command | Description |
|-------|---------|-------------|
| Generate Tests | `/write-python-unit-tests <target>` | Full workflow: analyzes code, outputs test cases for review, then generates `unittest` test code and verifies it imports and passes. |
| Generate Test Cases | `/plan-python-test-cases <target>` | Analysis only: outputs a structured list of test cases in Given-When-Then format without generating code. |

## Usage

### Generate Tests (Primary Skill)

```
/write-python-unit-tests src/myapp/services/order_service.py
```

This single command handles the full workflow:
1. Analyzes the source code and outputs a structured list of test cases
2. Asks you to review the test cases before proceeding
3. Generates the actual test files (`unittest.TestCase` classes)
4. Verifies the tests import and pass (`python -m py_compile`, `python -m unittest`)

### Analyze Test Coverage Only

```
/plan-python-test-cases src/myapp/services/order_service.py
```

## Testing Principles

### General Rules (Language-Agnostic, Python Examples)

| Rule | Description |
|------|-------------|
| **Test Case Strategy** | Strict INCLUDE/EXCLUDE criteria — test each code branch, not collection sizes |
| **Naming Conventions** | `test_{method}_{state}_{outcome}` snake_case format |
| **Given-When-Then** | Clear structure with `actual_`/`expected_` prefixes |
| **Keep Tests Focused** | One scenario per test, single responsibility |
| **Test Behaviors** | Test what it does, not how it's implemented |
| **No Logic in Tests** | KISS > DRY — literal expected values, no loops/conditionals |
| **Clean Test Data** | Keyword-default factory helpers, never rely on hidden defaults |
| **Cause-Effect Clarity** | Behavior-relevant setup belongs in the test, not in distant `setUp()` |
| **Public APIs First** | Never call `_private` helpers directly |
| **Verify Relevant Args** | `mock.ANY` for irrelevant arguments; never verify pure query methods |

### Python-Specific Rules

- `unittest.TestCase` + `unittest.mock` only — no new test dependencies
- **Patch where names are USED**, not where they are defined
- Always `Mock(spec=...)` / `autospec=True` — bare mocks hide typos
- Prefer constructor injection of mocks over `patch()`
- Inspect `call_args` for DTOs instead of `assert_called_once_with(mock.ANY)`
- Explicit JSON/dict literals — never build expected values with `json.dumps(obj)` at runtime
- `assertLogs` for logging, `redirect_stdout` for prints — never reassign `sys.stdout`
- **FORBIDDEN in unit tests:** real network/DB/filesystem, framework boot, `time.sleep`, test interdependence
- Web handlers tested through framework test clients (Flask / FastAPI / Django) with services mocked

## Project Structure

```
skills/
├── plan-python-test-cases/
│   ├── SKILL.md
│   └── rules/general/
└── write-python-unit-tests/
    ├── SKILL.md
    └── rules/tests/
        ├── general/
        ├── python/unit/
        └── post-generation/
```

## Test Case Generation Strategy

### INCLUDE
- Each distinct code branch and outcome
- Each unique return value or exception
- Separate cases for HTTP 400, 401, 403 (never merge)
- Negative test cases for each explicit validation
- All paths through private methods (via the public API)

### EXCLUDE
- Duplicate scenarios with same observable result
- Collection size variations (1, 2, 3 items) unless code has explicit size logic
- Speculative cases (exotic Unicode, massive payloads) unless explicitly handled
- `None` arguments unless the parameter is `Optional` or explicitly checked
- Multiple tests for the same exception type

## Example Output

### Test Cases
```
## Test Cases for OrderService.calculate_total

### 1. test_calculate_total_valid_products_returns_sum
- **Given:** List with products priced at 50.0 and 100.0
- **When:** calculate_total() is called
- **Then:** Returns 150.0
- **Code branch:** Happy path

### 2. test_calculate_total_empty_list_raises_value_error
- **Given:** Empty product list
- **When:** calculate_total() is called
- **Then:** Raises ValueError
- **Code branch:** Validation — empty input
```

### Generated Test
```python
import unittest
from unittest.mock import Mock

from myapp.services.order_service import OrderService
from myapp.repositories.product_repository import ProductRepository
from myapp.models import Product


class TestOrderService(unittest.TestCase):

    def setUp(self):
        self.product_repository = Mock(spec=ProductRepository)
        self.order_service = OrderService(product_repository=self.product_repository)

    def test_calculate_total_valid_products_returns_sum(self):
        # Given
        product1 = Product(name="A", price=50.0)
        product2 = Product(name="B", price=100.0)
        self.product_repository.find_all.return_value = [product1, product2]

        # When
        actual_total = self.order_service.calculate_total()

        # Then
        expected_total = 150.0
        self.assertEqual(actual_total, expected_total)

    def test_calculate_total_empty_list_raises_value_error(self):
        # Given
        self.product_repository.find_all.return_value = []

        # When-Then
        with self.assertRaises(ValueError):
            self.order_service.calculate_total()


if __name__ == "__main__":
    unittest.main()
```

## AGENTS.md Snippet

For agents that rely on `AGENTS.md` for persistent context, add the snippet from [`templates/AGENTS-SNIPPET.md`](templates/AGENTS-SNIPPET.md) to your project's `AGENTS.md`.

## Contributing / Maintenance

- General rules live in **two** places (one copy per skill): `skills/write-python-unit-tests/rules/tests/general/` and `skills/plan-python-test-cases/rules/general/`. Keep them in sync.
- Python-specific rules go in `skills/write-python-unit-tests/rules/tests/python/unit/`.
