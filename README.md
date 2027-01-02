# Python Kenya Basics (Week 4)

Introductory Python practice from my 180-day Data Analytics roadmap, applied to real Kenyan county data from Project 2 (Kenya Primary School Enrolment 2014).

![Python setup and first code](images/python-setup-hello.png)

## Setup
- **Python version:** `3.14.2` (kernel selected in Jupyter; `ipykernel` & `notebook` installed)
- **VS Code extensions:** Python (`ms-python.python`) & Jupyter (Microsoft)
- **How to open and run:** Open the `python-kenya-basics` folder in VS Code, open `week4_python_basics.ipynb`, confirm the top-right kernel is `Python 3.14.2`, and press the Play icon (`▷`) on each cell.

## What I practised
- `print()` output and `+` vs. comma spacing
- Variables (20+ variables across `str`, `int`, `float`, `bool`, and calculated results)
- Checking data types with `type()`
- Assignment (`=`) vs. comparison (`==`, `>`)
- Rounding display decimals with `round(value, 3)`
- **Nyeri 2014 Excel-to-Python cross-check:** Boys `1.136`, Girls `1.233`, Total `1.182`, Gap `0.097` (exact match with Project 2 dashboard)

  ![Nyeri 2014 cross-check](images/nyeri-check.png)

## Errors I hit and what each taught me
- `SyntaxError: unterminated string literal` → missing closing quote on a string
- `NameError: name 'Print' is not defined` → Python is strictly case-sensitive (unlike Excel)
- `NameError: name 'string' is not defined` → built-in check is `type()`, and the text type name is `str`
- `TypeError` on `'National index: ' + 0.647` → Python won't silently convert numbers to text with `+` (use a comma in `print()`)
- `SyntaxError: invalid decimal literal` on `2nd_county` → variable names can't start with a digit
- `SyntaxError: invalid syntax` on `my city` → no spaces in variable names (use underscores)
- `SyntaxError: invalid syntax` on `class` → `class` is a reserved Python keyword
- No error, but a trap: `County = 'Kwale'` then `print(county)` still ran, because `county` (a different variable) was left in memory from an earlier cell

## What I can do now
- Set up a Jupyter notebook in VS Code and manage kernels
- Store, check, and calculate real county-level indicators using Python variables and operators
- Predict errors, read Python error messages, and cross-check Excel dashboard numbers in code

## Day 23: Lists & Loops
Notebook: [day23-lists-loops.ipynb](day23-lists-loops.ipynb)

- Practised indexing, `len()`, duplicates, break-it error drills (`IndexError`, `IndentationError`, `SyntaxError`), and apostrophe handling (`Murang'a`).
- Verified Excel vs. Python checks: 10 `"K"` counties (counter loop + collector list) and 8 `"M"` counties (written from a blank cell).
- Completed Project 2 stretches: 7 Join retention indexes (`Sum: 5.031`, `Mean: 0.719`) and 14 negative-gap counties via parallel lists (`range(len(...))`).

![Loop output listing the 10 K counties](images/k-loop-output.png)

### Reviewer Follow-up & Data Cleaning
- Practiced indexing, slicing, `.remove()`, `zip()`, and `for` loops with `if`/`elif` conditions on Kenyan county data.
- Cleaned a messy county list (`raw = [" Kisumu", "kiambu", "Kitui ", "KILIFI", "Kisumu", "Busia", ""]`) using `.strip().upper()` to standardize spacing and case before filtering:
  - K county entries: **5** (`KISUMU`, `KIAMBU`, `KITUI`, `KILIFI`, `KISUMU`)
  - Unique K counties: **4** (`KISUMU`, `KIAMBU`, `KITUI`, `KILIFI`)
  - Blank entries flagged for clarification: **1**
- Built and debugged an independent cleaning loop from scratch on a new `"N"` county list (`NYERI`, `NAIROBI`, `NAKURU`, 1 blank).
- **Interpretation (Join retention indexes):** The 7-county mean (`0.719`) hides a wide spread from **Busia (`0.488`)** to **Kiambu (`1.032`)**, a gap of `0.544`. Removing Kiambu drops the mean of the other 6 counties to **`0.667`**, and the table alone doesn't explain the underlying causes of dropout or school-level access.
- Confirmed `day23-lists-loops.ipynb` passes **Restart and Run All** cleanly.

![Part C loop output](images/part-c-output.png)

## Day 24: Conditions, Functions & Data Quality Checks (`day24-conditions-functions.ipynb`)

**Recall & Guided Practice:**
- Cold cleaning loop (`towns` + `litres`) using `zip(..., strict=True)`, `.strip().title()`, and `set()` → `Thika 500`, `Thika 250` (`2` valid records, `{'Thika'}`).
- Confirmed `=` assigns values vs. `==` compares values (`True`/`False`), and `x = print("hi")` stores `None`.
- Tested `depth_band(depth, limit=100)` edge cases (`100` → `"shallow"`, `101` → `"deep"`, `depth_band(80, limit=50)` → `"deep"`) and confirmed swapping `return` for `print()` leaves `label = None`.

**5 Reusable Functions Built & Tested:**
- `is_safe_ph(ph)`: returns `True` for `6.5 <= ph <= 8.5` (inclusive). Tested `6.4` (`False`), `6.5` (`True`), `8.5` (`True`), `8.6` (`False`).
- `classify_county(pop)`: returns `"Urban"` (`>= 1,500,000`), `"Semi-Urban"` (`700,000`–`1,499,999`), or `"Rural"` (`< 700,000`). Tested boundaries `699999`, `700000`, `1499999`, and `1500000`.
- `classify_retention(r)`: labels Join retention indexes as `"low"` (`< 0.6`), `"medium"` (`0.6`–`< 0.8`), or `"high"` (`>= 0.8`). Counts across the 7 Join counties (`[0.599, 0.488, 0.840, 0.759, 0.631, 1.032, 0.682]`): **Low: 2, Medium: 3, High: 2**.
- `gap(boys, girls)`: returns `round(girls - boys, 3)` using general parameters inside the function. Verified on Nyeri (`1.136`, `1.233` → **`0.097`**).
- `classify_yield(y)`: checks missing (`None` or `""`) **before** converting numeric text with `float()`, then flags negative values as `"invalid"`, `0` as `"dry"`, and positive values as `"working"`. On `[12, 0, -1, None, "7", 15.5, ""]`: **Missing: 2, Invalid: 1, Dry: 1, Working: 3**.

**Break-It Checks (commented out for clean Restart and Run All):**
- Function with no `return` (`test()`) → returns `None`.
- Calling `classify_field()` with no argument → `TypeError: classify_field() missing 1 required positional argument: 'f'`.
- Comparing `"7" > 0` → `TypeError: '>' not supported between instances of 'str' and 'int'`.

**Key Finding (Client Data Quality Note):**
In the 7-record borehole sample, only `3` records are working (`12`, `"7"`, `15.5`), while `2` are missing (`None` and `""`), `1` is invalid (`-1`), and `1` is dry (`0`). Both missing entries and the negative yield need client verification, and the `"7"` record should be standardized from text to a numeric type to prevent downstream errors.

![Day 24 Part C output](images/day24-part-c-output.png)

## Day 25: Dictionaries, County Totals & Rejected Rows
- Practiced dictionary lookups, `.get()` defaults, `.items()` / `.values()` loops, counting/totalling patterns, and handling missing data.
- **Key findings:**
  - Across the 7 Project 2 Join counties, **Kiambu** had the highest retention index (`1.032`) and **Busia** had the lowest (`0.488`).
  - On the messy delivery records, accepted totals summed to **113 litres** (`Nyeri: 65`, `Kitui: 18`, `Busia: 30`), but **Busia's total is incomplete** because one Busia row had missing (`None`) litres.
- **Rejection rules (Part C):**
  - Clean county names with `.strip().title()`.
  - Reject empty county names (`missing county`), `None` litres (`missing litres`), and litres `<= 0` (`non-positive litres`).
  - Log rejected rows with their reasons instead of defaulting missing values to `0`.

![Day 25 Part C county totals](images/day25-county-totals.png)