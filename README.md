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