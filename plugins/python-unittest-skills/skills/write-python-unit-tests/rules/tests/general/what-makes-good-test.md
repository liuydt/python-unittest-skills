---
title: What Makes a Good Test
impact: HIGH
impactDescription: defines core qualities that every test should have
tags: tests, quality, clarity, completeness, conciseness, resilience, python
---

## What Makes a Good Test

Every good test should have four qualities: Clarity, Completeness, Conciseness, and Resilience.

### 1. Clarity

A test should be easy to read and understand at a glance.

**Signs of clarity:**
- Test name describes the scenario
- Given-When-Then structure is obvious
- No need to look elsewhere to understand the test

**Incorrect:**

```python
def test_1(self):
    x = self.svc.process(get_data())
    self.assertTrue(x.is_valid)
```

**Correct:**

```python
def test_process_valid_input_returns_valid_result(self):
    # Given
    input_data = self._create_valid_input()

    # When
    actual_result = self.service.process(input_data)

    # Then
    self.assertTrue(actual_result.is_valid)
```

### 2. Completeness

A test should contain all information needed to understand it without looking elsewhere.

**Incorrect:**

```python
# Relies on module-level constants and setUp state defined far away
def test_calculation(self):
    self.assertEqual(self.calculator.calculate(), EXPECTED_VALUE)
```

**Correct:**

```python
def test_calculate_two_line_items_returns_sum(self):
    # Given — everything needed is visible here
    calculator = Calculator(items=[LineItem(price=10), LineItem(price=5)])

    # When
    actual_total = calculator.calculate()

    # Then
    self.assertEqual(actual_total, 15)
```

### 3. Conciseness

A test should contain no irrelevant information. Hide unimportant details in helpers.

**Incorrect:**

```python
def test_calculate_total_returns_sum(self):
    # Noise: none of these constructor details matter to this test
    cart = ShoppingCart(
        rounding=DefaultRoundingStrategy(),
        label="unused",
        mode=Mode.NORMAL,
        gift_wrap=False,
        express=False,
        timezone="UTC",
        coupon=None,
    )
    ...
```

**Correct:**

```python
def test_calculate_total_returns_sum(self):
    cart = self._new_shopping_cart()

    actual_total = cart.calculate_total(
        self._item_with_price(10),
        self._item_with_price(5),
    )

    self.assertEqual(actual_total, 15)
```

### 4. Resilience

A test should only fail when the behavior it tests actually breaks — not when unrelated implementation details change.

**Signs of fragility to avoid:**
- Asserting on exact log formatting when only the event matters
- Asserting call order of independent collaborators
- Comparing full object `repr()` strings instead of the relevant fields
- Depending on dict ordering, wall-clock time, or randomness

**Incorrect:**

```python
# Breaks if an unrelated field is added to the dataclass repr
self.assertEqual(str(actual_order), "Order(id='1', product='A', qty=5, priority=0)")
```

**Correct:**

```python
# Asserts only the fields this behavior affects
self.assertEqual(actual_order.product, "A")
self.assertEqual(actual_order.qty, 5)
```
