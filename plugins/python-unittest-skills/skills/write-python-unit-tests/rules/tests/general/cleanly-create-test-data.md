---
title: Cleanly Create Test Data
impact: HIGH
impactDescription: improves test readability and maintainability through clean data setup
tags: tests, test-data, helpers, factories, readability, python
---

## Cleanly Create Test Data

Use helper functions and factory patterns to create test data cleanly. Avoid cluttering tests with irrelevant details, and never rely on hidden defaults.

### Use Helper Functions

Helper functions hide irrelevant details and make tests easier to read.

**Incorrect:**

```python
def test_calculate_total_multiple_items_happy_path(self):
    shopping_cart = ShoppingCart(DefaultRoundingStrategy(),
                                 "unused", Mode.NORMAL, False, False, "UTC", None)
    total_price = shopping_cart.calculate_total(
        new_item_1(),
        new_item_2(),
        new_item_3(),
    )
    self.assertEqual(total_price, 25)  # Where did this number come from?
```

**Correct:**

```python
def test_calculate_total_multiple_items_happy_path(self):
    shopping_cart = self._new_shopping_cart()

    actual_total = shopping_cart.calculate_total(
        self._new_item_with_price(10),
        self._new_item_with_price(10),
        self._new_item_with_price(5),
    )

    expected_total = 25
    self.assertEqual(actual_total, expected_total)
```

### Use Factory Helpers with Keyword Defaults

When helpers grow many parameters, use keyword arguments with sensible defaults so each test overrides only what matters.

**Incorrect:**

```python
# Positional helper parameters become unreadable
small = new_company(2, 2, None, CompanyType.PUBLIC)
privately_owned = new_company(None, None, None, CompanyType.PRIVATE)
bankrupt = new_company(None, None, PAST_DATE, CompanyType.PUBLIC)
```

**Correct:**

```python
def _new_company(self, *, employees=10, board_members=3,
                 bankruptcy_date=None, company_type=CompanyType.PUBLIC):
    return Company(employees=employees, board_members=board_members,
                   bankruptcy_date=bankruptcy_date, company_type=company_type)

# Each test states only the relevant detail
small = self._new_company(employees=2, board_members=2)
privately_owned = self._new_company(company_type=CompanyType.PRIVATE)
bankrupt = self._new_company(bankruptcy_date=PAST_DATE)
```

For dataclasses, `dataclasses.replace(base_instance, field=value)` is an idiomatic way to derive variants from a valid base object.

### Never Rely on Implicit Defaults for Asserted Values

If a test asserts on a value, that value must be set explicitly in the test (or its named helper). Do not assert against a constructor default — a change to the default would silently change what the test means.

**Incorrect:**

```python
user = User()  # relies on User defaulting role to "viewer"
self.assertEqual(service.describe(user), "viewer access")
```

**Correct:**

```python
user = self._create_user(role="viewer")
self.assertEqual(service.describe(user), "viewer access")
```
