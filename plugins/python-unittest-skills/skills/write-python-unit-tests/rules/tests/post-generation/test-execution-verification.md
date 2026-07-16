---
title: Post-Generation Test Execution Verification
impact: HIGH
impactDescription: ensures generated tests actually pass, not just import
tags: python, tests, execution, verification, unittest
---

## Post-Generation Test Execution Verification

After tests import successfully, run them and verify they pass. Tests that import but fail are not deliverable.

### Process

1. **Run only the generated test module** (not the entire suite):

```bash
# By module path (preferred, from project root)
python -m unittest tests.test_order_service -v

# By file via discovery
python -m unittest discover -s tests -p "test_order_service.py" -v

# A single test class or method while fixing
python -m unittest tests.test_order_service.TestOrderService.test_create_order_valid_request_saves_and_returns_order
```

If the project uses a specific runner (`tox`, `make test`, `manage.py test` for Django), use the project's runner scoped to the new module.

2. **If any test fails:**
   - Read the failure output carefully
   - Identify the root cause (wrong expected value, incorrect patch target, missing stub, wrong assumption about behavior)
   - Fix the test — do NOT change the production code
   - Re-run to verify the fix
   - Repeat (max 3 fix attempts per failing test)

3. **If a test cannot be fixed after 3 attempts:**
   - Remove the failing test method
   - Add a `# TODO:` comment explaining what was intended and why it failed
   - Inform the user about the removed test

### Common Failure Causes and Fixes

**Wrong expected value:**
```text
AssertionError: 'John' != 'John Doe'
```
Re-read the production code and match the ACTUAL behavior — don't guess.

**Mock leaking through an un-stubbed call:**
```text
AssertionError: <Mock id='...'> != 150.0
```
The SUT called a mock method you didn't stub; the default `Mock` return propagated. Stub every collaborator call on the tested code path.

**Patch target string wrong (test passes vacuously or real call happens):**
Verify the patch string points at the module UNDER TEST's reference to the name.

**StopIteration from side_effect list:**
The SUT called the mock more times than the `side_effect` list provides — count actual calls on the code path.

**Assertion on call that used keyword args:**
```text
AssertionError: expected call not found. Expected: charge('order-123', 500.0)  Actual: charge(order_id='order-123', amount=500.0)
```
Match the assertion to how the SUT actually calls it (`call_args.kwargs`), or assert with the same keywords.

### IMPORTANT

- Never deliver tests that fail. Passing tests are the minimum bar.
- Do NOT modify production code to make tests pass. Fix the tests instead.
- If the production code has a bug, the test should document the CURRENT behavior with a comment: `# NOTE: current behavior may be a bug — {description}`.
