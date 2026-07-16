---
title: Web Handler / API Test Rules
impact: HIGH
impactDescription: ensures correct isolated web-layer testing with framework test clients
tags: python, tests, web, api, flask, django, fastapi, unittest
---

## Web Handler / API Test Rules

Test HTTP handlers (views, routes, endpoints) through the framework's test client with the service layer mocked. Keep handler tests focused on HTTP concerns: routing, request validation, serialization, and status codes.

### Test Setup

Use the framework's in-process test client — never a real running server or real network.

**FORBIDDEN:** hitting a live server with `requests`/`urllib` in unit tests.

**Flask:**

```python
import unittest
from unittest.mock import patch

from myapp.app import create_app


class TestUserRoutes(unittest.TestCase):

    def setUp(self):
        self.app = create_app(testing=True)
        self.client = self.app.test_client()

    @patch("myapp.routes.users.user_service")
    def test_get_user_existing_id_returns_200_with_user(self, mock_service):
        # Given
        mock_service.find_by_id.return_value = User(id="1", name="John",
                                                    email="john@test.com")

        # When
        response = self.client.get("/api/users/1")

        # Then
        self.assertEqual(response.status_code, 200)
        actual_body = response.get_json()
        self.assertEqual(actual_body["id"], "1")
        self.assertEqual(actual_body["name"], "John")
        self.assertEqual(actual_body["email"], "john@test.com")
```

**FastAPI** (TestClient with dependency overrides):

```python
from fastapi.testclient import TestClient
from myapp.main import app
from myapp.dependencies import get_user_service


class TestUserRoutes(unittest.TestCase):

    def setUp(self):
        self.mock_service = Mock(spec=UserService)
        app.dependency_overrides[get_user_service] = lambda: self.mock_service
        self.addCleanup(app.dependency_overrides.clear)
        self.client = TestClient(app)
```

**Django** (`SimpleTestCase` when no DB is touched; `django.test.TestCase` only if the handler genuinely needs the ORM):

```python
from django.test import SimpleTestCase


class TestUserViews(SimpleTestCase):

    @patch("myapp.views.user_service")
    def test_get_user_existing_id_returns_200(self, mock_service):
        mock_service.find_by_id.return_value = User(id="1", name="John")

        response = self.client.get("/api/users/1")

        self.assertEqual(response.status_code, 200)
```

### What to Test in Handlers

1. **Routing**: correct URL, HTTP method, content type
2. **Request validation**: invalid bodies/params return 400/422 (use the framework's actual code — FastAPI validation returns 422)
3. **Status codes**: 200, 201, 400, 401, 403, 404 — separate test per code, concrete codes only
4. **Response body**: parse JSON and assert against literal dicts
5. **Path/query parameter binding**
6. **Exception mapping**: service exceptions translate to the right HTTP responses

### Request Validation Testing

```python
def test_create_user_blank_name_returns_400(self):
    request_json = '{"name": "", "email": "john@test.com"}'

    response = self.client.post("/api/users", data=request_json,
                                content_type="application/json")

    self.assertEqual(response.status_code, 400)

def test_create_user_invalid_email_returns_400(self):
    request_json = '{"name": "John", "email": "not-an-email"}'

    response = self.client.post("/api/users", data=request_json,
                                content_type="application/json")

    self.assertEqual(response.status_code, 400)
```

### Authentication / Authorization Testing

When routes are protected, write separate tests per outcome:

```python
def test_delete_user_admin_role_returns_204(self):
    response = self.client.delete("/api/admin/users/1",
                                  headers=self._auth_header(role="admin"))
    self.assertEqual(response.status_code, 204)

def test_delete_user_user_role_returns_403(self):
    response = self.client.delete("/api/admin/users/1",
                                  headers=self._auth_header(role="user"))
    self.assertEqual(response.status_code, 403)

def test_delete_user_unauthenticated_returns_401(self):
    response = self.client.delete("/api/admin/users/1")
    self.assertEqual(response.status_code, 401)
```

### Service Exception Handling

```python
@patch("myapp.routes.users.user_service")
def test_get_user_non_existent_id_returns_404(self, mock_service):
    # Given
    mock_service.find_by_id.side_effect = UserNotFoundError("999")

    # When
    response = self.client.get("/api/users/999")

    # Then
    self.assertEqual(response.status_code, 404)
```
