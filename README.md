# Python-capstone
# Personal Expense & Budget Tracker

## 1. Introduction
The Personal Expense & Budget Tracker is a Python-based command-line application designed to manage daily expenses and monitor budgets. It allows users to add, view, update, delete, and search expense records.

The application also provides spending reports and graphical visualisations to help users understand their spending habits.

## 2. Project Objectives
- Manage daily expenses efficiently.
- Organise expenses into different categories.
- Track monthly category-wise budgets.
- Store expense records using JSON.
- Export expense data into CSV format.
- Analyse spending patterns using Pandas.
- Generate charts using Matplotlib.
- Handle invalid inputs and exceptions.

## 3. Technologies Used
- **Python** – Main programming language.
- **JSON** – Data storage.
- **CSV** – Data export.
- **Pandas** – Data analysis.
- **Matplotlib** – Data visualisation.
- **Datetime** – Date validation and timestamps.

## 4. Main Features

1. Add New Expense
2. View All Expenses
3. Update Expense
4. Delete Expense
5. Search Expenses
6. View Spending Report
7. Generate Charts
8. Input Validation
9. Exception Handling
10. Automated Testing
11. JSON Backup and Recovery
12. CSV Export

## 5. Expense Categories
- Food
- Travel
- Study
- Bills
- Shopping

## 6. Payment Modes
- UPI
- Cash
- Card

## 7. Project Phases

**Phase 1: Planning and Data Storage**
- Expense data structure.
- Categories and budget rules.
- JSON and CSV storage.
- Command-line reports.

**Phase 2: Expense Management**
- Add, view, update and delete expenses.
- Search functionality.
- Input validation.
- File persistence.

**Phase 3: Data Analysis and Visualisation**
- Spending analysis using Pandas.
- Category-wise spending analysis.
- Payment-mode analysis.
- Budget comparison charts.
- Cumulative spending chart.

**Phase 4: Testing and Exception Handling**
- Valid input testing.
- Invalid input testing.
- Boundary value testing.
- Exception handling.
- Automated test cases.

## 8. Generated Files
- `expenses.json`
- `expenses.bak.json`
- `expenses_export.csv`
- `chart_spending_by_category.png`
- `chart_spending_by_payment_mode.png`
- `chart_budget_vs_actual.png`
- `chart_cumulative_spending.png`

## 9. Installation and Execution

Install the required libraries:

```bash
pip install pandas matplotlib
```

Run the application:

```bash
python expense_tracker.py
```

Run automated tests:

```bash
python expense_tracker.py --test
```

Run the demonstration:

```bash
python expense_tracker.py --demo
```

## 10. Conclusion

The Personal Expense & Budget Tracker is a practical Python project that combines expense management, file handling, data analysis, visualisation and testing. It helps users maintain organised financial records and understand their spending patterns.

This project demonstrates the practical application of Python programming and data-handling concepts.
