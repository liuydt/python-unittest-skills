---
title: Only Verify Relevant Method Arguments
impact: HIGH
impactDescription: keeps tests resilient by verifying only arguments relevant to the behavior
tags: tests, mocks, verification, arguments, python, unittest-mock
---

## Only Verify Relevant Method Arguments

When verifying calls on mocks, assert only the arguments that are relevant to the behavior under test. Use `mock.ANY` for arguments the test does not care about.

### Problem: Over-Specified Verification

**Incorrect:**

```python
def test_display_greeting_render_user_name(self):
    self.user_prefs.get_name.return_value = "Fake User"

    self.service.display_greeting()

    # Over-specified: font and size are irrelevant to this behavior,
    # and changing them would break this test for no good reason
    self.mock_screen.display.assert_called_once_with("Fake User", "sans serif", 12)
```

**Correct:**

```python
from unittest import mock

def test_display_greeting_renders_user_name(self):
    self.user_prefs.get_name.return_value = "Fake User"

    self.service.display_greeting()

    # Only the name matters for THIS behavior
    self.mock_screen.display.assert_called_once_with("Fake User", mock.ANY, mock.ANY)
```

And test the other behavior separately with its own relevant arguments:

```python
def test_display_greeting_renders_in_configured_font(self):
    self.user_prefs.get_font.return_value = "monospace"
    self.user_prefs.get_size.return_value = 14

    self.service.display_greeting()

    self.mock_screen.display.assert_called_once_with(mock.ANY, "monospace", 14)
```

### Balance: Don't Under-Specify Either

`mock.ANY` for EVERY argument means the test verifies nothing about the data:

```python
# Verifies only that save() was called — says nothing about what was saved
self.mock_repository.save.assert_called_once_with(mock.ANY)
```

If the saved object's content IS the behavior, capture it via `call_args` and assert the relevant fields (see `argument-matching.md` in the Python rules).

### Guidelines

1. Each argument assertion should trace to the behavior in the test name
2. Use `mock.ANY` for arguments controlled by other tests
3. Verify only state-changing calls (`save`, `send`, `delete`) — do not `assert_called` on pure query/getter methods; assert on the returned result instead
