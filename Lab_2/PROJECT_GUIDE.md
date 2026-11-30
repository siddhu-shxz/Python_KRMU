# Project Guide — Student & Business Data Processing System

## Purpose

The application reduces manual spreadsheet work by loading student and sales records, cleaning common data-quality problems, analysing the records and producing repeatable text/CSV reports.

## Processing workflow

1. **Load:** read student, sales and department CSV files into Pandas DataFrames. Display shape, column names, data types and sample rows.
2. **Inspect:** count missing values and identify data-quality issues.
3. **Clean:** convert numeric columns, standardise text, flag out-of-range values, remove exact duplicates and duplicate IDs, then fill or drop missing values according to the configured strategy. The original input files are preserved.
4. **Process collections:** convert records into a list of dictionaries; use tuples for fixed subject names, sets for unique values and set operations, and dictionaries for frequency counts.
5. **Analyse with Pandas:** filter, sort, rank, group and aggregate student and sales data. Create frequency tables, cross-tabs, grade bands, a pivot table and a department lookup merge.
6. **Analyse with NumPy:** calculate descriptive statistics and use vectorized operations for totals, averages, pass/fail labels, normalization, ranking and grace marks.
7. **Report:** generate student, sales and data-quality reports and export selected tables as CSV files.
8. **Verify:** run the automated test suite and review `tests/test_log.md`.

## Main modules inside `main.py`

| Function | Responsibility |
|---|---|
| `load_csv()` | Load a CSV and handle missing/empty files |
| `missing_report()` | Count missing values by column |
| `clean_data()` | Clean a copy of a DataFrame and return a cleaning log |
| `count_frequency()` / `unique_values()` | Demonstrate dictionary and set operations |
| `filter_data()` / `sort_data()` | Filter and sort records |
| `group_summary()` | Aggregate student data by selected columns |
| `numpy_statistics()` | Calculate NumPy descriptive statistics |
| `assign_grades()` | Add total, average, percentage, grade, result and rank |
| `student_report()` | Build the student performance report |
| `sales_report()` | Build the sales summary and monthly trend |
| `quality_report()` | Summarise detected data-quality issues and fixes |
| `main()` | Run the complete application pipeline |

## Expected output files

- `output/student_report.txt`: student summary, department results, top/bottom students, grade distribution and attendance concerns.
- `output/sales_report.txt`: order count, revenue, average order value, region/category revenue, monthly trend and product performance.
- `output/quality_report.txt`: missing values, duplicates, invalid values and cleaning actions for both datasets.
- `output/*.csv`: department summary, top-five student table and sales aggregation.
- `tests/test_log.md`: test inputs, expected results, actual results and pass/fail status.

## Test result

The bundled test suite contains 28 tests. It checks the required project workflow and adds independent checks for exact median filling, sales calculations, NumPy statistics, protection of existing input files and safe normalization of constant-valued columns. Run `python tests/run_tests.py` to reproduce the results.
