# NextGen-learners-internship
# Week 01: Data Cleaning (Office Sales)

Cleaning an office sales dataset with Python and pandas, documented step by step in a Jupyter notebook.

## Dataset

- **Input:** `Office_Sales_Report.xlsx` (sheet `Orders`)
- **Size:** 9,994 rows, 21 columns
- **Contents:** order, customer, location, product, sales, discount and profit details for US orders (2018 to 2021)

## Issues Found

| Issue | Fix |
|---|---|
| Order Date and Ship Date stored as numbers | Converted to datetime |
| 257 product names with extra spaces | Removed extra spaces |
| 11 missing postal codes (Burlington, Vermont) | Filled with `05401` (assumed main ZIP code) |
| Leading zeros missing from postal codes | Padded to 5 digits |
| 1 duplicate record (identical except Row ID) | Removed |

Column names were also standardized to lowercase with underscores.

## Result

9,993 rows and 21 columns, with no missing values and no duplicates.

## Files

| File | Description |
|---|---|
| `Week01_data_cleaning_shahzadi.ipynb` | Cleaning notebook with explanations and outputs |
| `sales_cleaned.csv` | Cleaned dataset |

## How to Run

1. Install the libraries:
   ```bash
   pip install pandas openpyxl jupyter
   ```
2. Place `Office_Sales_Report.xlsx` in the same folder as the notebook.
3. Open the notebook and select **Run All**:
   ```bash
   jupyter notebook Week01_data_cleaning_shahzadi.ipynb
   ```

## Tools

Python, pandas, openpyxl, Jupyter Notebook

## Author

**Shahzadi Bughio**
[LinkedIn](https://www.linkedin.com/in/shahzadi123) | [GitHub](https://github.com/shahzadiarbab45-del)
