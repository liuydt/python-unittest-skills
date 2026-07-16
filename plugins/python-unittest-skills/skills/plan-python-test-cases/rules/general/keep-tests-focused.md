---
title: Keep Tests Focused
impact: HIGH
impactDescription: ensures each test verifies one specific scenario for clear failure messages
tags: tests, focused, single-scenario, single-assertion, python
---

## Keep Tests Focused

Each test should exercise one specific scenario. Multiple scenarios in one test make failures hard to diagnose.

### Problem: Multiple Scenarios in One Test

**Incorrect:**

```python
def test_withdraw_from_account(self):
    self.account.deposit(usd(5))

    # Scenario 1: withdraw within balance
    self.assertEqual(self.account.withdraw(usd(5)), Result.OK)

    # Scenario 2: withdraw over balance
    self.assertEqual(self.account.withdraw(usd(1)), Result.REJECTED)

    # Scenario 3: withdraw with overdraft
    self.account.set_overdraft_limit(usd(1))
    self.assertEqual(self.account.withdraw(usd(1)), Result.OK)
    # This tests three scenarios, not one!
```

**Correct:**

```python
def test_withdraw_within_balance_succeeds(self):
    self._deposit_and_settle(usd(5))

    self.assertEqual(self.account.withdraw(usd(5)), Result.OK)

def test_withdraw_over_balance_is_rejected(self):
    self._deposit_and_settle(usd(5))

    self.assertEqual(self.account.withdraw(usd(6)), Result.REJECTED)

def test_withdraw_within_overdraft_limit_succeeds(self):
    self._deposit_and_settle(usd(5))
    self.account.set_overdraft_limit(usd(1))

    self.assertEqual(self.account.withdraw(usd(6)), Result.OK)
```

### Multiple Assertions Are Fine — For One Scenario

A focused test may have several assertions as long as they verify facets of the SAME behavior:

```python
def test_create_order_valid_request_returns_populated_order(self):
    actual_order = self.service.create_order(OrderRequest("product-1", 5))

    # All assertions describe the single "order created" outcome
    self.assertEqual(actual_order.product_id, "product-1")
    self.assertEqual(actual_order.quantity, 5)
    self.assertEqual(actual_order.status, OrderStatus.NEW)
```

### Benefits

1. **Failure messages point at exactly one broken behavior**
2. **Later scenarios aren't skipped** when an earlier assertion fails
3. **Tests stay independent** — no scenario depends on state left by a previous one
