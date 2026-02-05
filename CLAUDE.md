# CLAUDE.md

## Project Overview

Supreme New York automated purchasing bot. Uses Selenium WebDriver to search for products on Supreme's website, match items by keyword/color/size, and complete purchases automatically. Supports concurrent purchases via Python multiprocessing and provides a Tkinter-based GUI for managing payment profiles and orders.

## Repository Structure

```
Bot_Project/
├── README.md                       # High-level bot workflow outline
├── gui.py                          # Tkinter GUI for payment profiles and order management
├── store_info.py                   # Data classes (Payment_info, Order_info)
├── supreme_test.py                 # Basic single-process bot (incomplete)
└── supreme_test_multiprocess.py    # Production multiprocess bot implementation
```

## Key Files

### `store_info.py`
Data models for the project:
- **`Payment_info`** — Stores billing address, contact info, and credit card details. Has `make_list()` for serialization.
- **`Order_info`** — Stores product search criteria (keyword, clothing type, color, size, quantity). Tracks `_active_state`.

### `supreme_test_multiprocess.py`
The main bot implementation. Contains:
- **`SupremeBot`** — Reads CSV orders, navigates Supreme categories, finds products by keyword/color, and spawns subprocesses for purchasing.
- **`ProductBot`** — Handles individual product purchase: add-to-cart, size selection, checkout, and payment form filling.
- **`create_drone()`** — Top-level function used as a multiprocessing target. Retries purchases based on inventory tracking arrays.

### `supreme_test.py`
Earlier/simpler bot implementation. Mostly incomplete stubs. Superseded by `supreme_test_multiprocess.py`.

### `gui.py`
Tkinter GUI with three window classes:
- **`Window`** — Main application window. Manages active/inactive payment profile lists and orders. Black background with red border styling.
- **`Payment_GUI`** — Form for entering billing and credit card information.
- **`Order_GUI`** — Form for creating purchase orders with size/type/keyword selection.

## Tech Stack

- **Language:** Python 3
- **Browser automation:** Selenium WebDriver (Firefox / GeckoDriver)
- **HTML parsing:** BeautifulSoup + lxml
- **GUI:** Tkinter (stdlib)
- **Concurrency:** `multiprocessing` (stdlib)
- **Config format:** CSV files for order data

There is no `requirements.txt`. External dependencies that must be installed manually:
```
selenium
beautifulsoup4
lxml
```

## Coding Conventions

- **Classes:** PascalCase (`SupremeBot`, `ProductBot`, `Payment_info`, `Order_info`)
- **Methods/variables:** snake_case (`add_to_cart`, `fill_payment`, `_active_state`)
- **Private members:** Underscore prefix (`_name`, `_card_num`, `_init_window()`)
- **GUI inheritance:** Window classes extend `tk.Frame`
- **Error handling:** Try-except blocks with `traceback.print_exc()`; broad exception catching is common
- **Delays:** Hard-coded `time.sleep()` calls (0.12s–2s) for page load timing

## Product Categories

The bot maps these clothing types to Supreme URL paths:
`jackets`, `shirts`, `tops_sweaters`, `sweatshirts`, `t-shirts`, `pants`, `hats`, `bags`, `accessories`, `shoes`, `skate`

## CSV Order Format

Orders are read from CSV with columns: `Name, Type, Color, Size, Number`
- **Name** — Product keyword to search for
- **Type** — Clothing category (must match one of the supported types above)
- **Color** — Color variant to select
- **Size** — Size to select (S/M/L/XL or empty string to skip size selection)
- **Number** — Quantity / retry count

## Known Issues and Technical Debt

1. **Deprecated Selenium API** — Uses `find_element_by_*` methods which are removed in Selenium 4+. These need to be updated to `find_element(By.ID, ...)` style.
2. **Windows-only paths** — Firefox binary path is hardcoded to `C:\\Program Files\\Mozilla Firefox\\firefox.exe`.
3. **Incomplete code** — `supreme_test.py` has many stub methods. `gui.py` debug pane is stubbed out. `Payment_info.is_active()` is not implemented.
4. **GUI not integrated** — The GUI (`gui.py`) is not wired to launch the bot from `supreme_test_multiprocess.py`.
5. **No dependency management** — Missing `requirements.txt` or equivalent.
6. **Magic numbers** — Hard-coded sleep durations and timeout values scattered throughout.

## Development Notes

- The project is in active development. The author noted the code "is a bit messy" and plans to clean it up.
- `supreme_test_multiprocess.py` is the most complete and functional file — treat it as the primary bot implementation.
- `supreme_test.py` is legacy/experimental — avoid building on it unless refactoring.
- The headless mode environment variable `MOZ_HEADLESS` is set at module level in the bot files.
