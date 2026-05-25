## Customer Behavior Analytics Pipeline

## Project Overview
This represents an end-to-end Data Analytics project showcasing skills in **SQL**, **Python**, and **Power BI**. 
The project analyzes a retail company's sales data to extract meaningful business insights regarding customer behavior, revenue by categories, age demographics, and the impact of subscriptions.

## Tech Stack & Tools
* **Data Processing & EDA:** Python (Pandas, NumPy)
* **Data Visualization:** Python (Matplotlib, Seaborn), Power BI
* **Database Management & Querying:** SQL
* **Version Control:** Git & GitHub

## Power BI Dashboard Details
The interactive **Customer Behavior Dashboard** provides a comprehensive view of sales performance and customer metrics:

**Key Performance Indicators (KPIs):**
* **Number of Customers:** Tracks the total customer base.
* **Average Purchase Amount:** Monitors the average transaction value.
* **Average Review Rating:** Gauges customer satisfaction.

**Key Visualizations:**
* **% of Customers by Subscription Status:** A donut chart showing the breakdown of subscribed vs. non-subscribed customers.
* **Revenue & Sales by Category:** Column charts comparing revenue and total sales volume across categories like Accessories, Clothing, Footwear, and Outerwear.
* **Revenue & Sales by Age Group:** Bar charts breaking down revenue and sales by age demographics (Young Adult, Adult, Middle-aged, Senior).

**Interactive Filters (Slicers):**
* Subscription Status (Yes / No)
* Gender (Male / Female)
* Category (Accessories, Clothing, Footwear, Outerwear)
* Shipping Type (2-Day Shipping, Express, Free Shipping, Next Day Air, Standard, Store Pickup)

## Project Structure
```text
.
├── Python/
│   └── data_cleaning_eda.py               # Python script for ETL & EDA
├── SQL Query/
│   └── (SQL scripts)                      # Complex analytical SQL queries
├── customer_behavior_dashboard.pbix       # Interactive Power BI Dashboard
├── project_report.md                      # Detailed final analysis report
└── README.md                              # This file
```

## How to Run This Project Locally
1. Clone this repository: `git clone <your-repo-link>`
2. Run the Python analysis: `cd Python && python data_cleaning_eda.py`
3. Execute the SQL scripts in your preferred SQL client against the generated data.
4. Open the Power BI `customer_behavior_dashboard.pbix` file to view and interact with the final dashboard.
