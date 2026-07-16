---
title: Keep Cause and Effect Clear
impact: HIGH
impactDescription: ensures tests are self-contained and easy to understand
tags: tests, readability, cause-effect, self-contained, python
---

## Keep Cause and Effect Clear

Write tests where the effects immediately follow the causes. Avoid relying on distant setup code.

### Problem: Hidden Setup

When meaningful setup lives in `setUp()` far from the test, the test cannot be understood without scrolling.

**Incorrect:**

```python
class TestCounter(unittest.TestCase):
    def setUp(self):
        self.counter = Counter()
        self.counter.increment("key1", 8)
        self.counter.increment("key2", 100)
        self.counter.increment("key1", 0)
        self.counter.increment("key1", 1)

    # ... 200 lines later ...

    def test_increment_existing_key(self):
        # Where does 9 come from? Have to scroll up to find out!
        self.assertEqual(self.counter.get("key1"), 9)
```

**Correct:**

```python
class TestCounter(unittest.TestCase):
    def setUp(self):
        self.counter = Counter()  # only neutral construction in setUp

    def test_increment_new_key_sets_value(self):
        # Cause and effect are together
        self.counter.increment("key2", 100)

        self.assertEqual(self.counter.get("key2"), 100)

    def test_increment_existing_key_adds_to_value(self):
        # Clear cause-effect relationship
        self.counter.increment("key1", 8)
        self.counter.increment("key1", 1)

        self.assertEqual(self.counter.get("key1"), 9)
```

### What Belongs in setUp()

- Constructing the system under test and its mock collaborators in a neutral state
- Infrastructure that is identical and behavior-irrelevant for every test

### What Belongs in the Test Method

- Any state or stubbing that the assertion depends on (`mock.return_value`, data the expected value is derived from)
- Anything a reader must see to understand why the expected value is what it is

### Rule of Thumb

If deleting a line from `setUp()` would change a test's expected value, that line belongs in the test itself.
