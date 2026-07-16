---
title: Don't Put Logic in Tests
impact: HIGH
impactDescription: prevents bugs in tests and makes expected values obvious
tags: tests, simplicity, kiss, no-logic, readability, python
---

## Don't Put Logic in Tests

Tests should be straightforward with no conditional logic, loops, or computed expected values. Keep expected values explicit and literal.

### KISS > DRY in Tests

Simplicity is more important than avoiding duplication in tests.

### Problem: Logic Hides Bugs

**Incorrect:**

```python
def test_get_photos_page_url(self):
    base_url = "http://photos.example.com/"
    url_builder = UrlBuilder(base_url)

    photos_page_url = url_builder.get_photos_page_url()

    # Bug hidden by concatenation: results in ".../u/0/photos" with a double slash
    self.assertEqual(photos_page_url, base_url + "/u/0/photos")
```

**Correct:**

```python
def test_get_photos_page_url_happy_path(self):
    url_builder = UrlBuilder("http://photos.example.com/")

    actual_url = url_builder.get_photos_page_url()

    # Explicit literal — the double-slash bug would be obvious here
    self.assertEqual(actual_url, "http://photos.example.com/u/0/photos")
```

### Avoid These Patterns in Tests

**Incorrect:**

```python
# Loops in tests
for user in users:
    self.assertTrue(user.is_active)

# Conditionals in tests
if response.ok:
    self.assertIsNotNone(response.body)

# Computed expected values
expected_total = sum(p.price for p in products)  # re-implements production logic!
self.assertEqual(actual_total, expected_total)

# String building for expected values
expected_message = f"Hello, {name}!"
self.assertEqual(actual_message, expected_message)
```

**Correct:**

```python
# Assert on the collection directly with literal expectations
self.assertEqual(actual_active_flags, [True, True, True])

# Assert both status and body unconditionally
self.assertEqual(response.status_code, 200)
self.assertIsNotNone(response.body)

# Literal expected value
self.assertEqual(actual_total, 150.0)

# Literal expected string
self.assertEqual(actual_message, "Hello, John!")
```

### Note on Parameterization

`unittest`'s `subTest` is acceptable for genuinely identical behavior across a small table of literal inputs/outputs — the inputs and expected outputs must still be literals, never computed:

```python
def test_normalize_country_code_known_aliases_returns_iso(self):
    cases = [("UK", "GB"), ("uk", "GB"), ("gb", "GB")]
    for raw, expected in cases:
        with self.subTest(raw=raw):
            self.assertEqual(normalize_country_code(raw), expected)
```

Do NOT use `subTest` to merge different code branches into one test — different branches get their own test methods.
