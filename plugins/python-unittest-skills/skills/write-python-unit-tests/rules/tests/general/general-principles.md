---
title: General Test Principles
impact: HIGH
impactDescription: ensures tests are maintainable, reliable, and focused on behavior
tags: tests, principles, patterns, best-practices, python
---

## General Test Principles

Follow these core principles for writing effective, maintainable tests.

### 1. Use Given-When-Then / Arrange-Act-Assert Pattern

Structure every test with clear sections for setup, action, and verification.

**Incorrect:**

```python
def test_calculate_total(self):
    result = self.service.calculate_total()
    self.assertEqual(result, 150.0)
    self.repository.find_all.assert_called_once()
```

**Correct:**

```python
def test_calculate_total_valid_products_returns_sum(self):
    # Given
    product1 = Product(name="A", price=50.0)
    product2 = Product(name="B", price=100.0)
    self.repository.find_all.return_value = [product1, product2]

    # When
    actual_total = self.service.calculate_total()

    # Then
    expected_total = 150.0
    self.assertEqual(actual_total, expected_total)
```

### 2. Use "actual" and "expected" Prefixes

Clearly distinguish between expected and actual values for better readability.

**Incorrect:**

```python
result = service.get_user(user_id)
self.assertEqual(result.name, name)
```

**Correct:**

```python
actual_user = service.get_user(user_id)
expected_name = "John Doe"
self.assertEqual(actual_user.name, expected_name)
```

### 3. Focus on Behavior, Not Implementation

Test externally visible effects, not internal implementation details.

**Incorrect:**

```python
# Testing implementation details
def test_calculate_total_uses_sum_builtin(self):
    ...  # verifying internal use of sum()
```

**Correct:**

```python
# Testing behavior
def test_calculate_total_large_dataset_returns_correct_sum(self):
    ...  # verifying the result, not how it's computed
```

### 4. Keep Tests Deterministic and Simple

Tests must produce the same result every time. Control time, randomness, and environment.

**Incorrect:**

```python
def test_create_order_sets_timestamp(self):
    order = self.service.create_order()
    # Flaky: depends on wall-clock time at execution
    self.assertAlmostEqual(order.timestamp, datetime.now(), delta=timedelta(seconds=1))
```

**Correct:**

```python
def test_create_order_sets_timestamp(self):
    # Given
    fixed_now = datetime(2024, 1, 1, tzinfo=timezone.utc)
    with patch("myapp.order_service.datetime") as mock_datetime:
        mock_datetime.now.return_value = fixed_now

        # When
        actual_order = self.service.create_order()

    # Then
    self.assertEqual(actual_order.timestamp, fixed_now)
```

### 5. Verify Only Relevant Outputs and Interactions

Don't overuse mocks. Never mock the system under test or simple value objects.

**Incorrect:**

```python
# Over-mocking a simple value object
def test_process_order(self):
    mock_product = Mock()
    mock_product.price = 100.0
    mock_product.name = "Test"
    ...
```

**Correct:**

```python
# Use real objects for simple value objects
def test_process_order_valid_product_calculates_total(self):
    # Given
    product = Product(name="Test", price=100.0)  # real object

    # When
    actual_result = self.service.process_order(product)

    # Then
    self.assertEqual(actual_result.total, 100.0)
```

### 6. Use Helpers to Remove Duplication

Extract common setup logic into helper functions.

**Incorrect:**

```python
def test_one(self):
    user = User()
    user.name = "John"
    user.email = "john@test.com"
    user.role = Role.ADMIN
    ...

def test_two(self):
    user = User()
    user.name = "Jane"
    user.email = "jane@test.com"
    user.role = Role.USER
    ...
```

**Correct:**

```python
def test_one(self):
    user = self._create_user("John", "john@test.com", Role.ADMIN)
    ...

def test_two(self):
    user = self._create_user("Jane", "jane@test.com", Role.USER)
    ...

def _create_user(self, name, email, role):
    user = User()
    user.name = name
    user.email = email
    user.role = role
    return user
```
