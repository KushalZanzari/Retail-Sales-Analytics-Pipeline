## Customer Shopping Trends 

##  Project Overview
This represents an end-to-end Data Analytics project showcasing skills in **SQL**, **Python**, and **Power BI**. 
The project analyzes a fictional retail company's sales data to extract meaningful business insights regarding revenue, profit margins, regional performance, and the impact of discounts.

##  Tech Stack & Tools
* **Data Processing & EDA:** Python (Pandas, NumPy)
* **Data Visualization:** Python (Matplotlib, Seaborn), Power BI
* **Database Management & Querying:** SQL (MySQL/PostgreSQL compatible)
* **Version Control:** Git & GitHub

##  Project Structure
```text
.
├── data/
│   ├── sales_data.csv             # Raw dataset
│   ├── sales_data_cleaned.csv     # Cleaned dataset (generated via Python)
│   └── summary_statistics.csv     # Aggregate stats (generated via Python)
├── sql/
│   ├── 01_create_tables.sql       # DDL schema definition
│   └── 02_data_analysis.sql       # Complex analytical SQL queries
├── python/
│   ├── data_cleaning_eda.py       # Python script for ETL & EDA
│   └── visualizations/            # Auto-generated plots from Python
├── power_bi/                      # User existing Power BI files go here!
├── project_report.md              # Detailed final analysis report
├── requirements.txt               # Python package dependencies
└── README.md                      # This file
```

##  Key Business Insights Discovered
1. **Discounting Strategy Flaw**: Higher discounts (above 20%) severely cannibalize profits without a proportionate increase in sales volume.
2. **Category Stars**: The 'Technology' category drives the highest profit margins despite having lower order volume than 'Office Supplies'.
3. **Regional Weakness**: Specific sub-regions consistently underperform, identifying clear expansion or consolidation targets.

*(Check the `project_report.md` for the full detailed analysis).*

##  How to Run This Project Local
1. Clone this repository: `git clone <your-repo-link>`
2. Install Python dependencies: `pip install -r requirements.txt`
3. Run the Python analysis: `cd python && python data_cleaning_eda.py`
4. Run the SQL scripts in your preferred SQL client against the generated clean CSV data.
5. Open the Power BI `.pbix` file to view the final dashboard.
