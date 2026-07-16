---
title: Test Behaviors, Not Methods
impact: HIGH
impactDescription: produces one test per behavior instead of one bloated test per method
tags: tests, behaviors, methods, granularity, python
---

## Test Behaviors, Not Methods

One production method often implements several behaviors. Write a separate test for each behavior, not one test per method.

### Problem: One Test Per Method

**Incorrect:**

```python
def test_display_transaction_results(self):
    # One method, one giant test covering every side effect
    self.service.display_transaction_results(user, transaction)

    self.assertIn("You bought 1 item", self.ui.get_text())
    self.assertIn("Your balance is low", self.ui.get_text())
    self.mock_audit_log.record.assert_called_once()
```

**Correct:**

```python
def test_display_transaction_results_purchase_shows_item_count(self):
    self.service.display_transaction_results(user, transaction)

    self.assertIn("You bought 1 item", self.ui.get_text())

def test_display_transaction_results_low_balance_shows_warning(self):
    self.service.display_transaction_results(self._user_with_low_balance(), transaction)

    self.assertIn("Your balance is low", self.ui.get_text())

def test_display_transaction_results_any_transaction_records_audit_entry(self):
    self.service.display_transaction_results(user, transaction)

    self.mock_audit_log.record.assert_called_once()
```

### How to Identify Behaviors

A behavior is a Given-When-Then triple. Ask:
- What distinct outcomes can this method produce?
- Which conditions (inputs, states) trigger each outcome?
- Which side effects happen independently of others?

Each distinct (condition -> outcome) pair is a behavior and gets its own test.

### Benefits

1. **Adding a behavior adds a test** — existing tests never grow
2. **A failing test names the exact broken behavior**
3. **Tests survive refactoring** — moving logic between methods doesn't break behavior-named tests
