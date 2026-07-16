---
title: Code Context Analysis
impact: HIGH
impactDescription: prevents wrong test data and incorrect assumptions about dependencies
tags: tests, context, dependencies, analysis, python
---

## Code Context Analysis

Read the full context of the target code before writing test cases. Never guess constructors, fields, or behavior.

### Read the Target Completely

- The whole module, not just the target function/class
- All branches, including early returns, exception handlers, and `else` clauses
- Decorators on the target (`@property`, `@lru_cache`, `@retry`, framework decorators) — they change observable behavior

### Follow the Imports

For every type the target touches, read its definition:
- **DTOs / dataclasses / pydantic models** — exact field names, types, defaults, validators
- **Enums** — exact member names and values
- **Custom exceptions** — constructor signature and inheritance
- **Collaborator classes** — the signatures of the methods that will be mocked (needed for `spec=` and correct `assert_called_with`)

**Why this matters:**

```python
# Guessed test data — will fail at runtime:
order = Order("order-1", "product-1", 5)

# Actual dataclass requires keywords and has different fields:
@dataclass
class Order:
    order_id: str
    line_items: list[LineItem]
    status: OrderStatus = OrderStatus.NEW
```

### Check Module-Level State

Note anything that affects test isolation:
- Module-level singletons, caches, or registries (may need resetting between tests)
- Environment variable reads (`os.environ`) at import time vs call time
- Module-level clients (`requests.Session()`, DB engines) that must be patched

### Trace Where Names Are Used, Not Defined

For patching, record the module where the target LOOKS UP each dependency (e.g., `myapp.order_service.requests`), not where it is defined (`requests`). This determines the correct `patch()` target string.

### Output of This Analysis

Before generating test cases you should know:
1. Every branch of the target and what triggers it
2. Exact constructor signatures for all test data
3. The correct patch target string for every dependency to mock
4. Which exceptions are raised where, with which messages
