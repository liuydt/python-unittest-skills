---
title: Python unittest Test Template
impact: HIGH
impactDescription: ensures consistent test structure and prevents slow or fragile setups
tags: python, tests, template, unittest, structure
---

## Python unittest Test Template

Use the standard library `unittest` with consistent structure. Keep unit tests fast, isolated, and free of real I/O.

### FORBIDDEN in Unit Tests

- **FORBIDDEN**: real network calls, real database connections, real filesystem writes (use `unittest.mock`, in-memory objects, or `tempfile` only when file behavior IS the target)
- **FORBIDDEN**: starting application frameworks (full Django/Flask app boot, containers) for a unit test
- **FORBIDDEN**: `time.sleep()` for synchronization
- **FORBIDDEN**: test interdependence — every test must pass when run alone and in any order
- **FORBIDDEN**: introducing new test dependencies (pytest plugins, faker, freezegun) unless the project already uses them

**Incorrect:**

```python
class TestCalculatorService(unittest.TestCase):
    def test_calculate_valid_input_returns_result(self):
        # Real dependency wiring — slow, fragile, not a unit test
        db = create_engine(os.environ["DATABASE_URL"])
        service = CalculatorService(RateRepository(db))
        ...
```

**Correct:**

```python
import unittest
from unittest.mock import Mock

from myapp.services.calculator_service import CalculatorService


class TestCalculatorService(unittest.TestCase):

    def setUp(self):
        self.rate_repository = Mock(spec=RateRepository)
        self.service = CalculatorService(rate_repository=self.rate_repository)

    def test_calculate_valid_input_returns_result(self):
        # Given
        self.rate_repository.get_rate.return_value = 10

        # When
        actual_result = self.service.calculate(5)

        # Then
        expected_result = 15
        self.assertEqual(actual_result, expected_result)

    def test_calculate_negative_input_raises_value_error(self):
        # Given-When-Then
        with self.assertRaises(ValueError) as ctx:
            self.service.calculate(-1)

        self.assertEqual(str(ctx.exception), "Input must be positive")


if __name__ == "__main__":
    unittest.main()
```

### Basic Template Structure

```python
"""Tests for {package}.{module}."""
import unittest
from unittest.mock import Mock, patch

from {package}.{module} import {TestedClass}


class Test{TestedClass}(unittest.TestCase):

    def setUp(self):
        # Neutral construction of SUT + mock collaborators only
        ...

    def test_{tested_method}_{given_state}_{expected_outcome}(self):
        # Given
        # When
        # Then
        ...


if __name__ == "__main__":
    unittest.main()
```

### Assertion Reference

Prefer the specific assertion — it produces the best failure message:

| Instead of | Use |
|------------|-----|
| `assertTrue(a == b)` | `assertEqual(a, b)` |
| `assertTrue(a is None)` | `assertIsNone(a)` |
| `assertTrue(x in y)` | `assertIn(x, y)` |
| `assertTrue(isinstance(a, B))` | `assertIsInstance(a, B)` |
| `assertEqual(len(x), 0)` | `assertEqual(x, [])` (shows contents on failure) |
| try/except + fail() | `assertRaises` / `assertRaisesRegex` context manager |
| comparing floats with `assertEqual` | `assertAlmostEqual(a, b, places=...)` |

### Key Points

1. File `tests/test_{module_name}.py`, class `Test{ClassName}`, methods `test_{method}_{state}_{outcome}`
2. `setUp` builds the SUT with mocked collaborators; behavior-relevant stubbing stays inside each test
3. Follow Given-When-Then with comments
4. Always include the `if __name__ == "__main__": unittest.main()` block
5. Use `tearDown`/`addCleanup` to undo any global state a test must touch
