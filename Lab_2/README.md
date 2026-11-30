# Student & Business Data Processing and Reporting System

A console-based Python project that processes student-performance and business-sales datasets using **Python collections, NumPy and Pandas**. It demonstrates data loading, cleaning, validation, filtering, sorting, grouping, numerical analysis and report generation.

## 1. Requirements

- Python 3.8 or newer
- NumPy
- Pandas

Install dependencies from the project folder:

```bash
python -m pip install -r requirements.txt
```

Or install directly:

```bash
python -m pip install numpy pandas
```

## 2. Run the project

**Windows:** double-click `run_project.bat`, or open a terminal in this folder and run:

```bash
python main.py
```

The program reads the CSV files in `data/`, cleans copies of the data, performs the analysis and writes reports to `output/`.

## 3. Run the tests

Windows: double-click `run_tests.bat`, or run:

```bash
python tests/run_tests.py
```

The test runner contains 28 requirement-based and additional independent checks. The current bundled test log records **28 passed, 0 failed**. Run the test command again after changing the code to refresh `tests/test_log.md`.

## 4. Important data-safety behaviour

- Cleaning always works on a DataFrame copy; it does not edit the source DataFrame.
- The setup function creates sample CSV files **only when they are missing**. It will not silently overwrite CSV files you have edited.
- If you intentionally want to recreate every bundled sample CSV, run this from a Python prompt in the project folder:

  ```python
  import main
  main.create_data_files(force=True)
  ```

  This deliberately replaces the sample files in `data/`.
- Project paths are resolved relative to `main.py`, so the project can be launched from another working directory.

## 5. Project structure

```text
python-lab-2-student_data_processing--main/
|-- main.py                 Main application and analysis functions
|-- requirements.txt        Python dependencies
|-- run_project.bat         Windows launcher
|-- run_tests.bat            Windows test launcher
|-- README.md               Setup and usage instructions
|-- PROJECT_GUIDE.md        Workflow and module explanation
|-- data/
|   |-- students_dirty.csv  Student data with test issues
|   |-- students_clean.csv  Cleaned sample student data
|   |-- sales_dirty.csv     Sales data with test issues
|   |-- sales_clean.csv     Cleaned sample sales data
|   |-- departments.csv     Department/HOD/building lookup
|   |-- empty.csv           Empty-file test input
|   |-- single_row.csv      Single-row edge case
|   `-- identical_rows.csv  Duplicate-row edge case
|-- output/
|   |-- student_report.txt
|   |-- sales_report.txt
|   |-- quality_report.txt
|   |-- full_run_output.txt
|   `-- CSV summary tables
`-- tests/
    |-- run_tests.py
    `-- test_log.md
```

## 6. Features demonstrated

- **Python collections:** lists of dictionaries, tuples, sets, dictionary frequency counters, set operations and `sorted()` with a lambda.
- **Data cleaning:** missing values, invalid marks/quantities, exact duplicates, duplicate IDs, inconsistent text, configurable numeric fill strategy and text strategy.
- **Filtering:** single conditions, AND/OR conditions, `isin()` and sales filters.
- **Sorting:** single/multiple columns, top N, bottom N and ranking.
- **Pandas analysis:** `groupby()`, `agg()`, `pivot_table()`, `crosstab()`, `value_counts()`, `Series`, `merge()`, `map()` and derived columns.
- **NumPy:** array attributes, mean, median, standard deviation, variance, min/max, percentiles, axis operations, boolean masking, min-max normalization, `where()`, `argsort()` and `clip()`.
- **Reports:** student performance, business sales and data quality reports, plus CSV exports.
- **Error handling:** missing files, empty files, empty results and common data conversion issues.

## 7. Configurable settings

At the beginning of `main.py`:

- `PASS_MARK`: minimum mark required in each subject (default 35).
- `ATTENDANCE_LIMIT`: attendance threshold for concerns (default 75%).
- `NUM_STRATEGY`: numeric missing-value strategy (`mean`, `median` or `zero`).
- `TEXT_STRATEGY`: text missing-value strategy (`Unknown` or `drop`).

## 8. Troubleshooting

**`ModuleNotFoundError: No module named 'numpy'` or `pandas`:** run `python -m pip install -r requirements.txt` using the same Python interpreter that runs the project.

**The command `python` is not recognised on Windows:** try `py main.py` and `py -m pip install -r requirements.txt`.

**A CSV is missing:** restore the required CSV in `data/`; running the application creates any missing sample files without replacing existing ones.
