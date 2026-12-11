# E-Commerce Sales Analytics — End-to-End Portfolio Project

## Project overview
This project demonstrates an e-commerce analytics workflow using Excel, Python, Pandas, Jupyter Notebook, and an interactive HTML dashboard.

- Source dataset: 500 rows × 10 columns
- Fields: Order_ID, Order_Date, Customer_ID, Customer_Name, Product, Category, Quantity, Unit_Price, Sales_Amount, Payment_Method
- Dashboard: interactive date/category/payment filters, KPI cards, monthly revenue trend, category performance, top products, payment mix, units by category, transaction table, and filtered CSV export.

## Repository structure
```text
├── data/
│   ├── ecommerce_sales_dirty_practice_500_rows.xlsx
│   └── ecommerce_sales_analysis_clean_500_rows.xlsx
├── notebooks/
│   └── Ecommerce_Sales_Data_Cleaning_and_Audit.ipynb
├── dashboard/
│   └── ecommerce_sales_intelligence_dashboard.html
├── images/
│   └── linkedin_thumbnail.png
└── README.md
```

## Tools
- Microsoft Excel
- Python
- Pandas and NumPy
- Jupyter Notebook
- HTML, CSS, JavaScript
- Chart.js

## Dashboard metrics
The supplied clean workbook contains 500 rows, 10 columns, zero missing cells, and zero exact duplicate rows. The dashboard is built from this supplied clean workbook.

Reported metrics from that workbook:
- Total Revenue: 61,964.20 (currency is not specified in the source)
- Total Orders: 500 distinct Order_IDs
- Units Sold: 1,450
- Average Order Value: 123.93
- Unique Customers: 174

Profit, profit margin, geography, and year-over-year growth are not reported because the supplied fields do not include cost/profit, location, or prior-year data.

## Data lineage and quality note
The dirty workbook and the supplied clean workbook were compared before publishing this project. They have the same row/column shape, but the supplied clean workbook is not a directly reproducible cleaned copy of the dirty workbook: multiple business fields differ across many rows (including all 500 Unit_Price values and 499 Order_Date values in a positional comparison).

For transparency, the notebook:
1. Inspects the dirty source.
2. Profiles missing values and duplicates.
3. Standardizes known text variants.
4. Converts date and numeric columns.
5. Flags missing, negative, extreme, and revenue-mismatch records.
6. Removes only exact duplicate rows from a review output.
7. Audits the supplied clean workbook against the dirty source.
8. Exports a review dataset and an exceptions report.

The notebook intentionally does not invent missing customer or transaction values, and it does not claim that the supplied clean workbook was produced by the notebook. Confirm exceptions and reconcile the two workbooks with the original business source before using the data for financial decisions.

## How to run
1. Download or clone this repository.
2. Keep both Excel workbooks in the same folder as the notebook, or update `DATA_DIR`.
3. Install dependencies:
   ```bash
   pip install pandas numpy openpyxl jupyter
   ```
4. Open Jupyter:
   ```bash
   jupyter notebook
   ```
5. Run `Ecommerce_Sales_Data_Cleaning_and_Audit.ipynb` from top to bottom.
6. Open `ecommerce_sales_intelligence_dashboard.html` in a modern browser. Internet access is required for the Chart.js CDN used by this version.

## Limitations
- The HTML dashboard currently embeds the supplied clean dataset; it is not connected to a live database.
- The dashboard uses browser-side calculations and filters.
- Currency is not specified in the source data, so values are shown without a currency symbol.
- Profit and profit margin are unavailable from the provided columns.

## Author
Muhammad Umair Khan

> Portfolio project for demonstrating data inspection, data-quality auditing, analytical reporting, and dashboard development.
