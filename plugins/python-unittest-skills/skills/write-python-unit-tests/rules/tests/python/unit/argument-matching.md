---
title: Argument Matching and Call Verification
impact: HIGH
impactDescription: ensures meaningful verification of method arguments
tags: python, tests, unittest-mock, call-args, verification
---

## Argument Matching and Call Verification

Verify the actual arguments passed to mocks instead of only checking that a call happened. Inspect `call_args` for DTOs/model objects; reserve `mock.ANY` for irrelevant arguments.

### Rules

- **Do NOT** verify calls involving DTO/model objects with `mock.ANY` when the object's content IS the behavior
- Capture the real argument via `call_args` and assert the relevant fields

**Incorrect:**

```python
def test_create_order_valid_request_calls_repository(self):
    self.service.create_order(OrderRequest("product-1", 5))

    # Only proves save() was called — not WHAT was saved
    self.repository.save.assert_called_once_with(mock.ANY)

def test_send_notification_valid_user_sends_email(self):
    self.service.notify_user(user)

    # Hides what's actually being sent
    self.email_service.send.assert_called_once()
```

**Correct:**

```python
def test_create_order_valid_request_saves_correct_order(self):
    # Given
    request = OrderRequest(product_id="product-1", quantity=5)

    # When
    self.service.create_order(request)

    # Then
    self.repository.save.assert_called_once()
    actual_order = self.repository.save.call_args.args[0]
    self.assertEqual(actual_order.product_id, "product-1")
    self.assertEqual(actual_order.quantity, 5)

def test_send_notification_valid_user_sends_correct_email(self):
    # Given
    user = User(email="john@test.com", name="John")

    # When
    self.service.notify_user(user)

    # Then
    self.email_service.send.assert_called_once()
    actual_message = self.email_service.send.call_args.args[0]
    self.assertEqual(actual_message.to, "john@test.com")
    self.assertIn("John", actual_message.subject)
```

### When Exact Matching Is Better

If the argument is a simple value or an object with proper `__eq__` (dataclasses), assert the full call directly — it reads best:

```python
self.payment_gateway.charge.assert_called_once_with("order-123", 500.0)

# dataclass with __eq__ — construct the literal expected object
expected_order = Order(product_id="product-1", quantity=5, status=OrderStatus.NEW)
self.repository.save.assert_called_once_with(expected_order)
```

### When mock.ANY Is Acceptable

Use `mock.ANY` only for:
- Arguments irrelevant to the behavior under test (verified by another test)
- Values you cannot know (auto-generated IDs) — but prefer patching the generator instead

```python
# OK — timestamp is irrelevant to this behavior
self.audit_log.record.assert_called_once_with("ORDER_CREATED", mock.ANY)
```

### Verification Reference

```python
mock_x.assert_called_once_with(a, b)     # exactly one call, with these args
mock_x.assert_called_with(a, b)          # LAST call had these args
mock_x.assert_not_called()               # never called
mock_x.assert_any_call(a)                # at least one call matched
self.assertEqual(mock_x.call_count, 2)   # exact call count

# Multiple calls in order
mock_x.assert_has_calls([call("first"), call("second")])

# All captured calls (equivalent of getAllValues)
all_saved = [c.args[0] for c in self.repository.save.call_args_list]
self.assertEqual(len(all_saved), 2)
```

### Do Not Verify Query Methods

Verify only state-changing calls (`save`, `send`, `delete`, `publish`). For pure queries (`find_by_id`, `get_rate`), assert on the RESULT the SUT produced with the stubbed value — not that the query was called.
