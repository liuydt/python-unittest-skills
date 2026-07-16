---
title: Mocking Rules (unittest.mock)
impact: HIGH
impactDescription: ensures correct, safe mocking with patch targets and specs
tags: python, tests, unittest-mock, patch, spec, autospec
---

## Mocking Rules (unittest.mock)

Use `unittest.mock` to isolate the system under test. Mock external dependencies, never the SUT itself, and never simple value objects.

### Rule 1: Patch Where the Name Is USED, Not Where It Is Defined

The single most common mocking bug in Python.

**Incorrect:**

```python
# order_service.py does: from payments import charge
@patch("payments.charge")  # WRONG — order_service already holds its own reference
def test_process_payment(self, mock_charge): ...
```

**Correct:**

```python
@patch("myapp.order_service.charge")  # patch the name in the module under test
def test_process_payment_valid_order_charges_total(self, mock_charge): ...
```

### Rule 2: Always Use spec (Prefer autospec)

Bare `Mock()` accepts any attribute and any call signature — typos pass silently.

**Incorrect:**

```python
repo = Mock()
repo.find_by_idd.return_value = order  # typo passes silently, test proves nothing
```

**Correct:**

```python
repo = Mock(spec=OrderRepository)          # attribute typos now raise AttributeError

@patch("myapp.order_service.OrderRepository", autospec=True)  # also checks signatures
def test_create_order_valid_request_saves(self, mock_repo_cls): ...
```

### Rule 3: Prefer Constructor Injection Over patch

If the SUT receives collaborators via `__init__`, pass mocks directly — no patching needed:

```python
def setUp(self):
    self.repository = Mock(spec=OrderRepository)
    self.payment_gateway = Mock(spec=PaymentGateway)
    self.service = OrderService(self.repository, self.payment_gateway)
```

Reserve `patch()` for module-level dependencies the SUT imports itself (`datetime`, `uuid`, `requests`, module singletons).

### Rule 4: Choose the Right patch Form

```python
# Decorator — mock used throughout the test (note: decorators apply bottom-up,
# so parameters arrive in reverse order of the decorators)
@patch("myapp.order_service.uuid4")
@patch("myapp.order_service.datetime")
def test_x(self, mock_datetime, mock_uuid4): ...

# Context manager — mock needed for part of the test
with patch("myapp.order_service.datetime") as mock_datetime:
    mock_datetime.now.return_value = fixed_now
    actual = self.service.create_order(request)

# patch.object — patching an attribute on an object you hold
with patch.object(self.service, "_clock") as mock_clock: ...
```

Never patch manually with assignment (`module.func = Mock()`) — cleanup is not guaranteed on failure.

### Rule 5: Stubbing Behavior

```python
mock_repo.find_by_id.return_value = order              # fixed return
mock_gateway.charge.side_effect = PaymentError("declined")  # raise
mock_repo.find_by_id.side_effect = [None, order]       # sequence across calls
mock_repo.save.side_effect = lambda o: replace(o, id="order-1")  # computed (use sparingly)
```

### Rule 6: Never Mock

- The system under test (or any of its methods) — if you must, the class needs splitting
- Simple value objects (dataclasses, namedtuples, enums) — construct real ones
- The Python standard containers (`list`, `dict`) — use real ones
- Types you don't own at deep levels — wrap third-party clients behind your own adapter and mock the adapter

### Rule 7: Clean Up Global State

`patch` as decorator/context manager cleans up automatically. For anything else use `addCleanup`:

```python
patcher = patch("myapp.config.settings")
mock_settings = patcher.start()
self.addCleanup(patcher.stop)   # runs even if the test fails
```
