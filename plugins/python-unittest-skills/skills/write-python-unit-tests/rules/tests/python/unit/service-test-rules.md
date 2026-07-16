---
title: Domain and Service Unit Test Rules
impact: HIGH
impactDescription: ensures fast, isolated unit tests for business logic
tags: python, tests, unit, domain, service, unittest-mock
---

## Domain and Service Unit Test Rules

Test services and domain logic with mocked collaborators. Keep tests fast and isolated.

### Rules

- Build the SUT in `setUp` with `Mock(spec=...)` collaborators injected via the constructor
- Do NOT start frameworks, databases, or containers for unit tests
- Mock external dependencies, not the system under test
- Never mock simple value objects — construct real ones

**Incorrect:**

```python
# Real infrastructure in a unit test — slow and flaky
class TestOrderService(unittest.TestCase):
    def setUp(self):
        engine = create_engine("postgresql://localhost/test")
        self.service = OrderService(OrderRepository(engine))

# Mocking value objects — unnecessary
def test_process_order_valid_order_calculates_correctly(self):
    mock_product = Mock()
    mock_product.price = 100.0
    mock_product.name = "Test"
    ...
```

**Correct:**

```python
import unittest
from unittest.mock import Mock, call

from myapp.services.order_service import OrderService
from myapp.repositories.order_repository import OrderRepository
from myapp.services.payment_service import PaymentService
from myapp.models import Order, OrderRequest
from myapp.exceptions import PaymentError


class TestOrderService(unittest.TestCase):

    def setUp(self):
        self.order_repository = Mock(spec=OrderRepository)
        self.payment_service = Mock(spec=PaymentService)
        self.service = OrderService(
            order_repository=self.order_repository,
            payment_service=self.payment_service,
        )

    def test_create_order_valid_request_saves_and_returns_order(self):
        # Given
        request = OrderRequest(product_id="product-1", quantity=5)
        saved_order = Order(order_id="order-123", product_id="product-1", quantity=5)
        self.order_repository.save.return_value = saved_order

        # When
        actual_order = self.service.create_order(request)

        # Then
        self.assertEqual(actual_order.order_id, "order-123")
        captured_order = self.order_repository.save.call_args.args[0]
        self.assertEqual(captured_order.product_id, "product-1")
        self.assertEqual(captured_order.quantity, 5)

    def test_process_payment_valid_order_charges_total(self):
        # Given
        order = Order(order_id="order-123", product_id="product-1",
                      quantity=5, total=500.0)
        self.payment_service.charge.return_value = True

        # When
        actual_result = self.service.process_payment(order)

        # Then
        self.assertTrue(actual_result)
        self.payment_service.charge.assert_called_once_with("order-123", 500.0)

    def test_process_payment_gateway_declines_raises_payment_error(self):
        # Given
        order = Order(order_id="order-123", product_id="product-1",
                      quantity=5, total=500.0)
        self.payment_service.charge.side_effect = PaymentError("declined")

        # When-Then
        with self.assertRaises(PaymentError):
            self.service.process_payment(order)
```

### Module-Level Dependencies

When the service imports module-level functions (`datetime.now`, `uuid4`, module singletons) rather than receiving them, patch them in the SERVICE's namespace:

```python
@patch("myapp.services.order_service.uuid4")
def test_create_order_generates_id(self, mock_uuid4):
    mock_uuid4.return_value = UUID("12345678-1234-5678-1234-567812345678")
    ...
```

### Pure Domain Logic Needs No Mocks

If the target has no collaborators (pure functions, dataclass methods), test it directly with real objects — mocks would only add noise:

```python
def test_line_item_total_quantity_times_price_returns_product(self):
    item = LineItem(price=10.0, quantity=3)

    self.assertEqual(item.total(), 30.0)
```
