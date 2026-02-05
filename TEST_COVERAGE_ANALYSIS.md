# Test Coverage Analysis

## Executive Summary

The codebase currently has **zero test coverage**. There are no unit tests, integration
tests, or any testing framework configured. The files named `supreme_test.py` and
`supreme_test_multiprocess.py` are functional implementation files, not test suites.

There is no `requirements.txt`, `setup.py`, `pytest.ini`, or CI/CD configuration.

---

## Current State

| Metric                  | Value         |
|-------------------------|---------------|
| Source files            | 4             |
| Total lines of code     | ~1,032        |
| Test files              | 0             |
| Test coverage           | 0%            |
| Testing framework       | None          |
| CI/CD pipeline          | None          |

### Source Files

| File                           | Lines | Description                          |
|--------------------------------|-------|--------------------------------------|
| `store_info.py`                | 52    | Data model classes (Payment, Order)  |
| `gui.py`                       | 489   | Tkinter GUI application              |
| `supreme_test.py`              | 143   | Initial bot implementation           |
| `supreme_test_multiprocess.py` | 348   | Multiprocess bot implementation      |

---

## Known Bugs Found During Analysis

These bugs were identified through static analysis and would be caught by even basic
unit tests:

### 1. `store_info.py:31` - Wrong variable assignment in `Order_info.__init__`

```python
# BUG: color is assigned the value of `size` instead of `color`
self._color = size  # should be: self._color = color
```

The `color` parameter is accepted but never stored. The `size` parameter is also
accepted but never stored. This means `Order_info` objects have incorrect color data
and lose the size entirely.

### 2. `supreme_test.py:29` - Undefined variable `s`

```python
type += s  # should be: type += "s"
```

The variable `s` is not defined. This will raise a `NameError` at runtime.

### 3. `supreme_test.py:57` - Missing `self.` prefix

```python
chooseCategory(self._requests[key][0])  # should be: self.chooseCategory(...)
```

### 4. `gui.py:322` and `gui.py:450` - Identity comparison with string literal

```python
parameters[param] is ""  # should be: parameters[param] == ""
```

Using `is` to compare strings checks identity, not equality. This is unreliable and
produces a `SyntaxWarning` in Python 3.8+.

### 5. `supreme_test_multiprocess.py:220` - Undefined variable `elems`

```python
self._elems = self._driver.find_elements_by_class_name('inner-article')
for elem in elems:  # should be: for elem in self._elems:
```

### 6. `gui.py:326` - Incorrect `Payment_info` instantiation

```python
self.payments.append(Payment_info(*parameters))
```

`parameters` is a dict, so `*parameters` unpacks its **keys** (strings like "name",
"email", etc.), not its **values**. This should be `Payment_info(*parameters.values())`.

---

## Recommended Test Coverage Areas

### Priority 1: Data Model Unit Tests (`store_info.py`)

**Why:** This is the simplest, most testable code with zero external dependencies. Tests
here would have already caught Bug #1.

**What to test:**
- `Payment_info.__init__` - Verify all 13 fields are stored correctly
- `Payment_info.__str__` - Verify format is `"Name 1234"` (name + last 4 of card)
- `Payment_info.make_list` - Verify it returns all 13 fields in correct order
- `Order_info.__init__` - Verify all fields are stored correctly (will catch the
  color/size bug)
- `Order_info.get_type`, `get_name`, `get_quantity` - Verify correct return values
- `Order_info.is_active` - Verify default state is `False`
- `Order_info.set_quantity` - Verify quantity is updated
- `Order_info.make_list` - Verify list output matches stored data
- **Edge cases:** Empty strings, very long strings, special characters in names,
  numeric strings for card numbers

**Estimated effort:** Low. Pure Python classes, no mocking required.

### Priority 2: `chooseCategory` URL Mapping Logic

**Why:** The `chooseCategory` method in both `supreme_test.py` and
`supreme_test_multiprocess.py` contains pure logic for mapping category names to URLs.
This can be tested without a browser by extracting the mapping or mocking the driver.

**What to test:**
- Each category type maps to the correct URL (jackets, shirts, tops, sweaters, etc.)
- The "s" suffix logic works correctly (e.g., "jacket" becomes "jackets")
- Types already ending in "s" are not double-suffixed
- Edge cases: unknown types, empty strings, mixed case input
- The `tops/sweaters` compound type handling

**Estimated effort:** Low-Medium. Requires either refactoring into a pure function or
mocking `self._driver`.

### Priority 3: CSV Parsing (`get_request` in `supreme_test_multiprocess.py`)

**Why:** This is a critical data ingestion path. Malformed CSV data could cause silent
failures throughout the purchase flow.

**What to test:**
- Valid CSV with all columns (Name, Type, Color, Size, Number) is parsed correctly
- The `_requests` dict is structured as `{name: [type, color, size, number, index]}`
- Multiprocessing arrays (`_mp_request_status`, `_mp_request_inv`) are sized correctly
- Values are properly stripped and lowercased
- Edge cases: CSV with extra whitespace, missing columns, empty rows, duplicate names,
  special characters

**Estimated effort:** Medium. Requires creating test CSV fixtures. The
`supreme_test.py` version reads lazily from a `DictReader` which may have issues with
the file handle being closed.

### Priority 4: GUI Input Validation (`gui.py`)

**Why:** The `save_payment` and `_save_order` methods contain validation logic with
existing bugs (identity comparison with `is ""`). User-facing input handling is a
common source of errors.

**What to test:**
- `save_payment` rejects empty required fields
- `save_payment` correctly creates a `Payment_info` object from form data
- `_save_order` rejects missing size, type, name, color, or quantity
- `_save_order` correctly creates an `Order_info` object
- `clear_inputs` resets all Entry widgets
- `_clear_inputs` resets all Order form widgets

**Estimated effort:** Medium-High. Requires Tkinter test infrastructure (creating a
root window in test setup, injecting values into Entry widgets).

### Priority 5: `ProductBot` Selenium Interaction Logic

**Why:** The add-to-cart and checkout flow is the core functionality. While full
end-to-end Selenium tests are expensive, mocking the WebDriver can validate the
orchestration logic.

**What to test (with mocked WebDriver):**
- `add_to_cart` navigates to URL only if not already there
- `add_to_cart` calls `select_size` then clicks commit and checkout buttons
- `select_size` skips selection when size is empty string
- `select_size` selects by visible text when size is provided
- `checkout` navigates to checkout URL if not already there
- `fill_payment` sends correct data to correct form fields in correct order
- `fill_payment` skips optional `billing_address_2` when empty
- `close` calls `quit()` (not `close()`) on the driver

**Estimated effort:** Medium-High. Requires mocking Selenium's WebDriver, Select,
WebDriverWait, and element objects.

### Priority 6: Multiprocessing Coordination

**Why:** Race conditions and shared-state bugs in multiprocessing code are difficult to
debug without tests.

**What to test:**
- `create_drone` decrements inventory correctly
- `create_drone` sets inventory to 0 after completing all purchases
- `create_drone` retries on exceptions
- Shared `mp_request_status` and `mp_request_inv` arrays are updated correctly across
  processes
- Payment selection alternation logic (`payment_selection % len(self._payment)`)

**Estimated effort:** High. Multiprocessing tests require careful synchronization and
may have non-deterministic behavior.

---

## Recommended Testing Infrastructure

### 1. Add `pytest` as the test framework

```
pip install pytest pytest-cov
```

### 2. Create a project structure

```
Bot_Project/
  src/
    store_info.py
    gui.py
    supreme_bot.py
    supreme_bot_multiprocess.py
  tests/
    __init__.py
    test_store_info.py
    test_category_mapping.py
    test_csv_parsing.py
    test_gui_validation.py
    test_product_bot.py
    test_multiprocessing.py
    fixtures/
      valid_orders.csv
      malformed_orders.csv
  requirements.txt
  pytest.ini
```

### 3. Add `requirements.txt`

```
selenium
beautifulsoup4
lxml
pytest
pytest-cov
```

### 4. Add `pytest.ini`

```ini
[pytest]
testpaths = tests
python_files = test_*.py
python_functions = test_*
```

### 5. Add a CI pipeline (e.g., GitHub Actions)

A basic workflow that runs `pytest --cov` on every push and pull request.

---

## Suggested First Test File: `test_store_info.py`

A starting point for the lowest-effort, highest-value tests:

```python
import pytest
from store_info import Payment_info, Order_info


class TestPaymentInfo:
    def test_init_stores_all_fields(self):
        p = Payment_info("John", "j@e.com", "555-1234", "123 Main",
                         "Apt 1", "90210", "LA", "CA", "USA",
                         "4111111111111111", "12", "2025", "123")
        assert p._name == "John"
        assert p._email == "j@e.com"
        assert p._card_num == "4111111111111111"
        assert p._ccv == "123"

    def test_str_shows_name_and_last_four(self):
        p = Payment_info("John", "j@e.com", "555-1234", "123 Main",
                         "Apt 1", "90210", "LA", "CA", "USA",
                         "4111111111111111", "12", "2025", "123")
        assert str(p) == "John 1111"

    def test_make_list_returns_all_fields_in_order(self):
        args = ["John", "j@e.com", "555-1234", "123 Main", "Apt 1",
                "90210", "LA", "CA", "USA", "4111111111111111",
                "12", "2025", "123"]
        p = Payment_info(*args)
        assert p.make_list() == args


class TestOrderInfo:
    def test_init_stores_fields_correctly(self):
        o = Order_info("hoodie", "jackets", "red", "Large", 2)
        assert o._name == "hoodie"
        assert o._type == "jackets"
        # BUG: This test will FAIL, exposing the color/size assignment bug
        # at store_info.py:31 where self._color = size instead of color
        assert o._color == "red"

    def test_get_type(self):
        o = Order_info("hoodie", "jackets", "red", "L", 2)
        assert o.get_type() == "jackets"

    def test_get_name(self):
        o = Order_info("hoodie", "jackets", "red", "L", 2)
        assert o.get_name() == "hoodie"

    def test_get_quantity(self):
        o = Order_info("hoodie", "jackets", "red", "L", 2)
        assert o.get_quantity() == 2

    def test_is_active_defaults_false(self):
        o = Order_info("hoodie", "jackets", "red", "L", 2)
        assert o.is_active() is False

    def test_set_quantity(self):
        o = Order_info("hoodie", "jackets", "red", "L", 2)
        o.set_quantity(5)
        assert o.get_quantity() == 5

    def test_make_list(self):
        o = Order_info("hoodie", "jackets", "red", "L", 2)
        result = o.make_list()
        assert result[0] == "hoodie"
        assert result[1] == "jackets"
        # BUG: result[2] will be "L" instead of "red" due to bug
        assert result[3] == 2
```

---

## Summary of Priorities

| Priority | Area                        | Effort | Impact | Bugs Found |
|----------|-----------------------------|--------|--------|------------|
| P1       | Data models (`store_info`)  | Low    | High   | 1 bug      |
| P2       | Category URL mapping        | Low    | Medium | 1 bug      |
| P3       | CSV parsing                 | Medium | High   | Potential  |
| P4       | GUI input validation        | Medium | Medium | 2 bugs     |
| P5       | Product bot orchestration   | High   | High   | 1 bug      |
| P6       | Multiprocessing coordination| High   | Medium | 1 bug      |

Starting with P1 and P2 will yield immediate value with minimal effort, catching
existing bugs and providing a foundation for expanding test coverage.
