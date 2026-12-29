# Expense Tracker

A menu-driven expense tracker that saves every expense to a CSV file, shows totals by category and by month, and imports a messy file while reporting every row it skips and why.

**Built for:** Workora Python Development, Task 2 (Expense Tracker with CSV Files)

![The tool running in a terminal](screenshot.png)

## What it does

- Adds an expense (date, category, amount, note) and saves it to expenses.csv with the csv module
- Loads the file at start-up, so earlier expenses are kept
- Shows totals by category and by month, with each one's share
- Reads amounts such as Rs 1,580 and dates in three formats
- Fixes misspelt categories such as Fod and Travl
- Imports a messy file, skips bad rows and copies, and reports how many were skipped and why

## Run it

1. Install Python 3.10 or newer.
2. Import the practice file: `python tracker.py --import data/python_expenses_messy_v1.csv`.
3. See the totals: `python tracker.py --totals`.
4. Use the menu to add your own expenses: `python tracker.py`.
5. Run the checks: `python check.py`.


## How I checked it

I tested the project using the provided automated checker.

- All 15 out of 15 automated checks passed.
- Tested adding a new expense.
- Tested displaying the last 10 expenses.
- Tested category-wise and month-wise totals.
- Tested importing the messy CSV file.
- Checked that importing the same file again does not create duplicate entries.

## Screenshots

Screenshots of the expense tracker menu and expense totals can be added here to demonstrate the working project.

## Sample data

The practice CSV file contained 237 rows.

- 217 rows were successfully imported.
- 20 rows were skipped.
- 11 rows had blank amounts.
- 5 rows had invalid amounts (N/A).
- 4 rows were duplicate entries.

The imported expenses totalled Rs 236,905.

## What this project taught me

Through this project, I learned how to work with Python functions, CSV files, loops, conditions and input validation. I also learned how to clean messy data, handle invalid records and calculate totals using Python. Testing this project helped me understand how to build a practical application and improve its reliability.

