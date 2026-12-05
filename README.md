# README.MD

## (1) PROJECT TITLE
**Personal Ledger for Expenses and Income (P.L.E.I.)**, version 0.1

## (2) PROJECT DESCRIPTION
P.L.E.I. is a CLI-application written in Python for tracking personal expenses and income and turning them into financial reports. It was built for IT121AL - Computer Programming 2, specifically for the Capstone Project assignment.

The program is made of two tools that work together:

1. The Income and Expense Tracker (IET) lets a user record expenses and income, attach receipts and comments, search and filter the history, manage the lists of categories, and export the records.
2. The Financial Report Generator (FRG) reads the records saved by the IET, lets the user pick a date range, and builds a financial report with the total income, total expenses, whether the period was a gain or a loss, and pie charts of where the money went and came from. Reports can be saved, exported as JSON, and the charts exported as PNG images.

Both tools are started from one main menu. All records are stored permanently in JSON files, so they are still there after the program is closed and reopened. While the program is running, each transaction, receipt, report, and chart is represented by a Python object.

The project demonstrates OOP design (an abstract Transaction class with Expense and Income subclasses, a Receipt class, a Filter class, a TransactionHistory class, a FinancialReport class, and a PieChart class), file persistence via JSON, data visualization with matplotlib, and data validation and exception handling with custom exceptions.

## (3) FEATURES
### Main Menu (cli_app.py)
##### (1) Guided Walkthrough
Takes a first-time user through the whole process in order: record transactions in the IET, then build, view, and save a report in the FRG. It checks that there is data before the report step.

##### (2) Income and Expense Tracker
Opens the IET menu (see below). Choosing Exit inside it returns to the main menu.

##### (3) Financial Report Generator
Opens the FRG menu (see below). Choosing Exit inside it returns to the main menu.

##### (4) Help & Tips
Shows where the data is saved and a few tips on using the program.

##### (5) Exit
Exits the program.

A dashboard at the top of the main menu always shows how many expenses, income records, and saved reports exist, with the total income, total expenses, and net balance.

### Income and Expense Tracker (IET)
##### (1) Add Transaction
Asks whether the transaction is an income or an expense, then asks for each field (name, amount, mode of payment, category, and quantity for expenses) and re-asks until the value is valid. A receipt (organization and address) and any number of comments can be attached. The transaction is saved immediately and given an ID (INC-0001 for income, EXP-0001 for expenses).

##### (2) Remove Transaction
Finds a transaction by ID, shows it, asks for y/n confirmation, then removes it and saves.

##### (3) Show Transaction History
Shows every transaction, sorted by time, with the total count.

##### (4) Search Transactions by ID
Finds a transaction by its ID (not case sensitive) and shows the details, or a clear message if there is no such ID.

##### (5) Search Transactions by Name
Shows all transactions whose name contains the typed text (not case sensitive).

##### (6) Filter Transactions
Asks about each filter in turn: income or expense, category, mode of payment, time range, and amount range. Any filter can be skipped, and either side of a range can be left open. Only the transactions that match every chosen filter are shown.

##### (7) Export Transactions
Writes the expenses and the income to their own JSON files and reports how many of each were written. A file is only created if it has at least one record.

##### (8) Add a Category
Adds a new expense category or income category. Categories are saved in their own JSON files.

##### (9) Delete a Category
Deletes an expense or income category, but only if no transaction is using it.

##### (10) Exit
Returns to the main menu.

### Financial Report Generator (FRG)
##### (1) Generate Financial Report
Asks for a start date and an end date (the whole of the end date counts), plus an optional description for the expenses and for the income. Builds the report from the transactions in that range and shows a transaction summary table followed by the report.

##### (2) View Current Report
Shows the report that was generated most recently.

##### (3) View Pie Chart
Lists the charts of the current report and shows the chosen one in a window. The charts are expenses by category, expenses by mode of payment, and income by category.

##### (4) Save / Export Current Report
Saves the report to the report history JSON file, exports it as its own JSON file, or exports all of its pie charts as PNG images.

##### (5) View Saved Reports
Shows a table of the saved reports with their total income, total expenses, and result.

##### (6) Reload IET Transaction Data
Reads the latest IET data again and clears the current report.

##### (7) Exit
Returns to the main menu.

### Other Features/Operations
1. Persistence of Data across Sessions: Every successful add, remove, and category change in the IET is saved immediately.
2. Input Validation: Every field is checked as it is typed, so a typo does not force retyping everything. Amounts must be greater than 0, quantities must be whole numbers of at least 1, modes of payment and categories must be valid, and timestamps may not include a time zone.
3. Safer Saving: JSON files are written through a temporary file and then swapped in, so a failed save cannot damage the real file.
4. Protection against Damaged Data: If a data file in the IET cannot be read, the program tells the user, continues with no records from that file, and refuses to save so the file cannot be overwritten.
5. Undo on Failed Save: If a save fails, the change (add, remove, or category change) is undone in memory.
6. Read-only FRG: The FRG only reads the IET files and never changes them. A bad record is skipped with a warning instead of stopping the report.
7. Duplicate Protection: A transaction ID that already exists is rejected, and a category that already exists cannot be added again.
8. Error Handling: Expected problems (invalid input, invalid files, files that cannot be written) produce clear messages instead of tracebacks.
9. Cancel with Ctrl+C: Pressing Ctrl+C during an action returns to the menu without crashing.
10. Colored Terminal Output: The main menu uses colors and boxes. Set the NO_COLOR environment variable to turn the colors off.

## (4) REQUIREMENTS
1. Python 3.10 or newer (the program uses match statements and the "X | None" type syntax).
2. matplotlib (the only external package, used by the FRG to draw pie charts).
3. A terminal. A graphical desktop is also needed if the pie charts are to be shown in a window (exporting them as PNG files does not need a window).
4. Git, only if the project is cloned from a repository.

The other modules used (json, os, sys, tempfile, datetime, pathlib, abc, math, dataclasses, importlib, functools, typing) are part of Python and do not need to be installed.

## (5) INSTALLATION
1. Clone the repository (or download it as a ZIP file and extract it):

```
git clone [REPOSITORY URL]
cd PLEI
```

2. Check that the Python version is 3.10 or newer:

```
python --version
```

3. Install matplotlib:

```
python -m pip install matplotlib
```

Windows users can skip step 3, because run.bat installs matplotlib automatically the first time it is run if it is missing.

Do not move or rename the folders (see the Project Structure section). The program finds its folders by their names.

## (6) HOW TO RUN
All of the commands below are run from the main folder, which holds cli_app.py, main.py, and run.bat.

### Option A: Windows (easiest)
Double-click run.bat, or run it from a terminal:

```
cd main
run.bat
```

It checks that Python is installed, installs matplotlib if it is missing, and then starts the program.

### Option B: Any operating system
```
cd main
python cli_app.py
```

### Option C: Plain menu (no colors or dashboard)
```
cd main
python main.py
```

### Running one tool by itself
Each tool can also be started on its own from its own folder, for example for testing:

```
cd income_expense_tracker
python iet_main.py
```

```
cd fin_report_generator
python frg_main.py
```

### How to Start from Scratch
Delete the contents of (or delete) the JSON files in income_expense_tracker/iet_json_files and fin_report_generator/frg_json_files, then run the program. It starts with no records and creates each file when the first record is saved. Categories are kept in income_expense_tracker/custom_categories, and are deleted in the same way.

## (7) HOW TO USE
### Recommended First Run
1. Run the program and choose [1] Guided walkthrough, or follow the steps below by hand.
2. Choose [2] Income and Expense Tracker.
3. Choose [8] Add a Category first. Choose 1 for expense categories or 2 for income categories, and type a category (for example groceries, food, utilities, transportation for expenses, and salary, gifts for income). Transactions cannot be added until at least one category exists for their kind.
4. Choose [1] Add Transaction. Choose 1 for income or 2 for expense, then answer the prompts.
5. Choose [10] Exit to return to the main menu, then choose [3] Financial Report Generator.
6. Choose [1] Generate Financial Report, type a start date and an end date (YYYY-MM-DD) that include the transactions, and read the report.
7. Choose [3] View Pie Chart to see a chart. Close the chart window to return to the menu.
8. Choose [4] Save / Export Current Report to keep the report.

### Things to Know When Typing
1. Valid modes of payment: cash, credit, debit, qrph, paypal, venmo.
2. Amounts are in pesos (P). For an expense, the total is the amount multiplied by the quantity.
3. Dates in the FRG use YYYY-MM-DD. Dates in the IET filter use YYYY-MM-DD HH:MM.
4. Categories, modes of payment, and IDs are not case sensitive.
5. In prompts that say "(Enter to skip)", pressing Enter leaves that value out.
6. Press Ctrl+C at any prompt to cancel the current action and return to the menu.
7. Choose Exit inside a tool to go back to the main menu. Changes are saved as they are made, so nothing extra is needed before exiting.

### Where the Files Are Saved
All data files are read from and written to folders next to the program files, no matter which folder the program is started from.

| What | Where |
| --- | --- |
| Expenses | income_expense_tracker/iet_json_files/expenses.json |
| Income | income_expense_tracker/iet_json_files/income.json |
| Exported transactions | income_expense_tracker/iet_json_files/exported_expense_data.json and exported_income_data.json |
| Expense and income categories | income_expense_tracker/custom_categories/ |
| Saved reports | fin_report_generator/frg_json_files/financial_reports.json |
| Exported reports and chart images | fin_report_generator/frg_exports/ |

### How the Two Tools Work Together
The IET saves every change to its JSON files, and the FRG reads those files each time it starts. If the IET is used while the FRG is already open, choose [6] Reload IET Transaction Data in the FRG to get the latest records. Reloading clears the current report.

## (8) PROJECT STRUCTURE
```
PLEI/
├── main/
│   ├── cli_app.py
│   ├── main.py
│   ├── run.bat
│   └── notes
├── income_expense_tracker/
│   ├── iet_main.py
│   ├── transaction.py
│   ├── receipt.py
│   ├── filter.py
│   ├── transaction_history.py
│   ├── iet_json_files/
│   ├── custom_categories/
│   └── receipt_images/
├── fin_report_generator/
│   ├── frg_main.py
│   ├── financial_report.py
│   ├── pie_chart.py
│   ├── frg_json_files/
│   └── frg_exports/
└── general_purpose_functions/
    ├── id_generator.py
    └── custom_exceptions.py
```

### main/
##### ├── cli_app.py
The recommended way to start the program. Contains CommandPromptApp, which shows the colored main menu with the dashboard, the guided walkthrough, and the help screen. It reuses main.py to start each tool.

##### ├── main.py
The plain way to start the program. Works out the root folder, sets up the import paths, and contains ProgramManager, which shows a simple menu and starts the IET or the FRG. Each tool is only imported when it is chosen, so a problem in one does not stop the other.

##### ├── run.bat
A Windows launcher that checks for Python, installs matplotlib if needed, and runs cli_app.py.

##### └── notes
A small text file of the ID formats used by the program (INC-0000, EXP-0000, REC-0000).

### income_expense_tracker/
##### ├── iet_main.py
Contains IncomeExpenseTrackerManager, which shows the IET menu and handles all user input and output.

##### ├── transaction.py
Contains the abstract Transaction class and its subclasses Expense and Income. They store and validate one transaction's data, keep their own list of valid categories, and convert between objects and dictionaries. Also contains the list of valid modes of payment and the custom errors InvalidCategoryError and InvalidPaymentMethodError.

##### ├── receipt.py
Contains the Receipt class (organization, address, amount, and timestamp) and the shared helper functions for reading and writing JSON files (read_json_list and write_json_list), along with the DataFileError exception.

##### ├── filter.py
Contains the Filter class, which checks whether a transaction matches a subclass, category, mode of payment, time range, and amount range.

##### ├── transaction_history.py
Contains TransactionHistory (the collection of transactions, JSON loading and saving, searching, filtering, and exporting) and the custom exceptions DuplicateTransactionError and TransactionNotFoundError.

##### ├── iet_json_files/
Holds the saved expenses and income, and the exported files.

##### ├── custom_categories/
Holds the saved lists of expense categories and income categories.

##### └── receipt_images/
A folder for receipt images. The current version of the code does not use it.

### fin_report_generator/
##### ├── frg_main.py
Contains FinancialReportManager, which shows the FRG menu and handles all user input and output. Also contains TransactionRecord, a small read-only object that wraps each valid record read from the IET files, so the FRG never imports the IET classes.

##### ├── financial_report.py
Contains the FinancialReport class, which keeps the transactions inside the date range, calculates the totals and the gain or loss, holds the pie charts, and saves or exports itself as JSON.

##### ├── pie_chart.py
Contains the PieChart class, which works out the percentages of a category or mode of payment and draws, shows, and exports the chart with matplotlib. Also contains the shared JSON helper functions and DataFileError of the FRG, and a small test (pie_chart_test) that draws sample charts.

##### ├── frg_json_files/
Holds the saved reports.

##### └── frg_exports/
Holds exported report JSON files and chart PNG images. It is created the first time something is exported.

### general_purpose_functions/
##### ├── id_generator.py
Contains id_generator(), which reads the saved records and returns the next ID for a kind of record (INC, EXP, REC, FIN, or PIE followed by a four-digit number).

##### └── custom_exceptions.py
Contains the custom exceptions InvalidCategory and InvalidIDType.

### Other Files
Folders named __pycache__ are created automatically by Python and can be ignored. A file named tempCodeRunnerFile.py, if present, is left behind by the VS Code Code Runner extension and can be deleted.

## (9) TESTING
The program was tested manually by running it and entering both valid and invalid input. There are no automated unit tests. The one test inside the code is pie_chart_test() in pie_chart.py, which draws a sample expense chart and a sample income chart from stand-in data without needing any IET data:

```
cd fin_report_generator
python pie_chart.py
```

### Manual Test Cases

### T1: - Add a Transaction 
Expected Result: - Transaction is successfully added to transaction history.

Observed Result: - Transaction is successfully added to transaction history.

#### PASS

### T2: - Delete a Transaction
Expected Result: - Transaction is successfully removed from transaction history.

Observed Result: - Transaction is successfully removed from transaction history.

#### PASS


### T3: -  Search for a Transaction by ID
Expected Result: - The correct transaction is displayed.

Observed Result: - The correct transaction is displayed.


#### PASS


### T4: - Add a Valid Expense Category
Expected Result: - Expense category is successfully added to list of valid categories.

Observed Result: - Expense category is successfully added to list of valid categories.

#### PASS


### T5: - Display Transactions after Applying the Filter
Expected Result: - Only the right transactions are shown after applying the filter.

Observed Result: - Only the right transactions are shown after applying the filter.

#### PASS


### T6: - Export Transaction History to JSON
Expected Result: - Transaction history is successfully exported in the right format.

Observed Result: - Transaction history is successfully exported in the right format.

#### PASS


### T7: - Generate Financial Report
Expected Result: - A financial report is successfully created with correct accurate details.

Observed Result: - A financial report is successfully created with correct accurate details.

#### PASS


### T8: - View Pie Chart
Expected Result: - Pie Chart is displayed successfully without issues.

Observed Result: - Pie Chart is displayed successfully without issues.

#### PASS


### T9: - Export a Financial Report
Expected Result: - Financial Report is exported successfully in the correct format.

Observed Result: - Financial Report is exported successfully in the correct format.

#### PASS


### T10: - Enter invalid menu choices
Expected Result: - Input is rejected.

Observed Result: - Input is rejected.

#### PASS


## (10) SAMPLE CREDENTIALS
Not applicable. The program has no login, accounts, or passwords, and is used by one person on one computer.

Sample data for trying the program out:

| Kind | Name | Amount | Mode of Payment | Category | Quantity |
| --- | --- | --- | --- | --- | --- |
| Expense | Supermarket | 450.00 | cash | groceries | 1 |
| Expense | AngryBee | 150.00 | credit | food | 1 |
| Expense | Electric Bill | 450.00 | debit | utilities | 1 |
| Expense | FX Ride | 40.00 | cash | transportation | 2 |
| Income | Salary | 20000.00 | debit | salary | none |
| Income | Gift | 1000.00 | cash | gifts | none |

Add the categories groceries, food, utilities, and transportation (expense), and salary and gifts (income) with option 8 before adding the transactions. Then generate a report from the first of the current month to today.

## (11) AI USAGE DISCLOSURE
We used an AI assistant (Claude, by Anthropic) as a learning aid and tool for this project. We used it for learning more about matplotlib, sys, os, datetime, and pathlib modules. We also utilized it for bug fixing and suggestions for refactoring certain inefficiencies within the code. Otherwise, we wrote the code via our own knowledge, class resources, and Google searches. All AI output was checked and understood before it was used.

## (12) KNOWN LIMITATIONS
1. One user at a time - There is no protection against two copies of the program running at once.
2. The whole file is rewritten on every change - This is fine for personal use but would become slow with a very large number of transactions.
3. A damaged data file must be repaired outside the program - One invalid record in expenses.json or income.json makes the IET refuse the whole file and block saving. This is deliberate to avoid data loss, but there is no repair tool in the program. An empty (0 byte) file is also treated as damaged.
4. The FRG skips bad records instead of refusing them - It shows a warning for each skipped record, so a report built from a damaged file may leave out transactions.
5. Transactions cannot be edited - To correct a transaction, it must be removed and added again.
6. Transaction IDs can be reused - The next ID is the highest saved number plus one, so removing the newest transaction frees its ID for the next one.
7. Receipt IDs and chart IDs are not unique - Receipts are saved inside their transaction and charts inside their report, and the ID generator only looks at separate receipt and chart files that the program does not write. Because of this, new receipts and new pie charts may all be given the same ID (REC-0001 and PIE-0001).
8. Categories cannot be deleted while in use - To delete one, every transaction that uses it must be removed first. There is also no way to rename a category.
9. The amount filter uses the amount of one item - For an expense, the IET amount filter compares the unit amount and not the amount multiplied by the quantity.
10. Reports are chosen by whole days - The FRG report range is a start date and an end date, with no time of day.
11. Pie charts need a display - Viewing a chart opens a window, so it will not work on a computer without a graphical desktop. Exporting the charts as PNG files may still work. Charts with many categories can look crowded.
12. Display issues - The report and summary tables are not wrapped, so long names are cut off in the tables and may wrap on a narrow terminal. The colors and symbols of the main menu depend on the terminal supporting them.
13. Exports are not written safely in all cases - Exported PNG charts are written directly to their file, so an interrupted export could leave an incomplete image. The JSON files are not affected.
14. Peso only - All amounts are shown with the peso sign (P) and there is no currency setting.
15. Manual testing only - The tests in Section 9 were run by hand. There are no automated unit tests.
16. No built-in backup or undo - A removed transaction cannot be restored from inside the program.

## (13) AUTHORS
- [BEE BERNARDO] - [Front-End Developer / Technical Documentarian]
- [ISABEL LLANES] - [Front End Developer / Technical Documentarian]
- [GABRIEL POLINAR] - [Back End Developer / Technical Documentarian]
- [NATHAN SECJADAS] - [Back End Developer / Project Lead / Integrator]
- [RAFFY VERGARA] - [Back End Developer / Integration Lead / Technical Documentarian]

*A note: while Llanes and Bernardo do not show up as contributors in the GitHub proper, they did contribute code, and other members just put them into the repository; Vergara for Llanes' Code and Secjadas for Bernardo's code. Please take a look at the commits to see where this was accomplished. 


Course: IT121AL - Computer Programming 2
Instructor: Mr. Joel Ballesteros
