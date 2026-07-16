---
title: Logging Output Verification
impact: MEDIUM
impactDescription: enables testing of log output and console messages
tags: python, tests, logging, assertLogs, stdout, stderr
---

## Logging Output Verification

Use `assertLogs` for the `logging` module and `contextlib.redirect_stdout` for raw prints. Never manually reassign `sys.stdout`.

### Rules

- For `logging`-based output, use `self.assertLogs(logger, level)`
- For `print()` output, use `contextlib.redirect_stdout` / `redirect_stderr` with `io.StringIO`
- Assert on the message content that matters, not full formatting

**Incorrect:**

```python
def test_process_order_success_logs_message(self):
    self.order_service.process_order(order)
    # No way to verify logs

# Manual stdout swap — leaks state if the test fails before restore
def test_process_order_success_prints_message(self):
    out = io.StringIO()
    sys.stdout = out
    self.order_service.process_order(order)
    self.assertIn("Order processed", out.getvalue())
    sys.stdout = sys.__stdout__  # skipped on failure!
```

**Correct:**

```python
import io
import unittest
from contextlib import redirect_stdout


class TestOrderService(unittest.TestCase):

    def test_process_order_success_logs_order_id(self):
        # Given
        order = Order(order_id="order-123", product_id="product-1")

        # When-Then
        with self.assertLogs("myapp.order_service", level="INFO") as captured:
            self.order_service.process_order(order)

        self.assertIn("Processing order: order-123", captured.output[0])

    def test_process_order_invalid_order_logs_error(self):
        # Given
        invalid_order = Order(order_id=None, product_id="product-1")

        # When-Then
        with self.assertLogs("myapp.order_service", level="ERROR") as captured:
            with self.assertRaises(ValueError):
                self.order_service.process_order(invalid_order)

        self.assertTrue(any("Invalid order" in line for line in captured.output))

    def test_report_summary_prints_totals(self):
        # print()-based output
        buffer = io.StringIO()

        with redirect_stdout(buffer):
            self.report_service.print_summary()

        self.assertIn("Total orders: 3", buffer.getvalue())
```

### assertLogs Reference

```python
with self.assertLogs("myapp.service") as captured:   # default level: INFO
    ...

captured.output    # list of formatted strings, e.g. ["INFO:myapp.service:msg"]
captured.records   # list of LogRecord objects — use for levelname, args, exc_info

self.assertEqual(captured.records[0].levelname, "WARNING")
self.assertEqual(len(captured.records), 1)   # message emitted exactly once

# Asserting NO logs are emitted (Python 3.10+)
with self.assertNoLogs("myapp.service", level="WARNING"):
    self.cache_service.get_data(key)  # second call — cache hit, no warning
```

### Use Cases

1. **Verifying important events are logged** (audit trails, error reporting)
2. **Cache behavior** — verify "loading from source" is logged exactly once across two calls
3. **Error logging** — verify errors are logged alongside the raised exception
4. **Silence** — verify hot paths do NOT log at warning level
