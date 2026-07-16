---
title: Prefer Testing Public APIs
impact: HIGH
impactDescription: keeps tests decoupled from implementation details
tags: tests, public-api, encapsulation, private-methods, python
---

## Prefer Testing Public APIs

Test through public interfaces. Do not call private helpers (`_name`, `__name`) directly, even though Python lets you.

### Problem: Testing Private Methods Directly

**Incorrect:**

```python
def test_validate_quantity_negative_raises(self):
    # Reaching into a private helper — breaks on any refactor
    with self.assertRaises(ValueError):
        self.service._validate_quantity(-1)

def test_mangled_helper(self):
    # Even worse: bypassing name mangling
    self.service._OrderService__recalculate()
```

**Correct:**

```python
def test_create_order_negative_quantity_raises_value_error(self):
    # The private validation is exercised through the public entry point
    request = OrderRequest(product_id="product-1", quantity=-1)

    with self.assertRaises(ValueError):
        self.service.create_order(request)
```

### Covering Private Logic

Every path through a private method is reachable via some input to a public method — find those inputs and write the tests at the public level. If a private method has paths that NO public input can reach, that is dead code; flag it to the user instead of testing it.

### When Private Logic Deserves Direct Tests

If a private helper is complex enough that testing it through the public API is impractical, that is a design signal: the helper probably wants to be a public function of its own module/class. Suggest the refactor to the user — do not test the private method as-is.

### What Counts as Public

- Module-level functions and classes not prefixed with `_`
- Names listed in `__all__`
- Methods without a leading underscore

Testing at this level means refactors of internals never break tests, and tests document the actual contract users rely on.
