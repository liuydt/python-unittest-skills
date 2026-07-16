---
title: JSON Serialization in Tests
impact: HIGH
impactDescription: prevents test fragility and ensures explicit test data
tags: python, tests, json, serialization, literals
---

## JSON Serialization in Tests

Use explicit JSON/dict literals instead of runtime serialization so tests are deterministic and clearly show the expected data.

### Rules

- **DO NOT** build expected values by serializing objects at test runtime (`json.dumps(obj.__dict__)`, `dataclasses.asdict(expected)`, `expected_model.model_dump_json()`)
- You **MUST** write explicit literals in stubs and assertions

**Incorrect:**

```python
def test_create_user_valid_request_returns_201(self):
    # Runtime serialization — fragile, hides the expected wire format
    request = UserRequest(name="John", email="john@test.com")
    request_json = json.dumps(dataclasses.asdict(request))

    response = self.client.post("/users", data=request_json,
                                content_type="application/json")
    self.assertEqual(response.status_code, 201)

def test_get_user_existing_id_returns_user(self):
    expected_user = User("1", "John")
    # Comparing two serializations proves nothing about the format
    self.assertEqual(json.dumps(actual.__dict__), json.dumps(expected_user.__dict__))
```

**Correct:**

```python
def test_create_user_valid_request_returns_201(self):
    # Explicit literal — the wire format is visible in the test
    request_json = '{"name": "John", "email": "john@test.com"}'

    response = self.client.post("/users", data=request_json,
                                content_type="application/json")

    self.assertEqual(response.status_code, 201)

def test_get_user_existing_id_returns_user_json(self):
    self.user_service.find_by_id.return_value = User(id="1", name="John")

    response = self.client.get("/users/1")

    # Parse the ACTUAL response, assert against a literal dict
    actual_body = json.loads(response.data)
    expected_body = {"id": "1", "name": "John"}
    self.assertEqual(actual_body, expected_body)
```

### Stubbing External API Responses

```python
def test_fetch_data_valid_response_parses_correctly(self):
    # Explicit stub payload — exactly what the real API would return
    self.mock_response.json.return_value = {
        "status": "success",
        "data": {"value": 42},
    }
    mock_get.return_value = self.mock_response
    ...
```

### Acceptable Use of json.loads on the ACTUAL Side

Parsing the actual response with `json.loads` and comparing to a literal dict is preferred over raw string comparison — it is whitespace/key-order insensitive while keeping the expected value explicit.

### Benefits

1. **Readability** — expected data visible directly in the test
2. **Determinism** — no dependency on serializer configuration or key ordering
3. **Contract coverage** — field names in the wire format are actually asserted; a renamed field breaks the test as it should
