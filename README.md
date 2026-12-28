# Retail Sales & Customer Performance Analysis

## Project summary
Analyze retail transactions to understand sales trends, product performance, customer purchasing patterns, and regional results.

## Important data note
The included dataset is **synthetic sample data generated for practice**. It is not real company data. Replace it with mentor-provided or approved public data before claiming real business findings.

## Tools
Python, Pandas, SQLite SQL, Excel, Power BI, Matplotlib, Seaborn, GitHub.

## Folder structure
- `data/` raw and cleaned CSV files plus Excel workbook
- `notebooks/` Python analysis notebook
- `sql/` SQL queries
- `dashboard/` Power BI DAX, build guide, HTML preview
- `reports/` final report and 7-slide presentation
- `charts/` exported charts

## Main KPIs
- Total Revenue = SUM(Quantity × Unit_Price)
- Total Orders = distinct count of Order_ID
- Average Order Value = Total Revenue / Total Orders
- Units Sold = SUM(Quantity)
- Repeat Customers = customers with more than one distinct order

## Run the notebook
Open `notebooks/retail_sales_analysis.ipynb` in Jupyter Notebook or Google Colab. Update the CSV path if you upload the files separately.

## SQL
Import `data/retail_sales_cleaned.csv` into SQLite as `retail_sales`, then run `sql/retail_analysis_queries.sql`.

## Power BI
Follow `dashboard/Power_BI_Build_Guide.txt` and add measures from `dashboard/Power_BI_DAX_Measures.txt`. The HTML file is only a preview; it is not a Power BI `.pbix` file.

## Limitations
No cost, discount, returns, or marketing-spend fields are supplied. Therefore profit, margin, return rate, and causal claims are not calculated.
