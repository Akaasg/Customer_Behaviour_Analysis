🛍️ Customer Shopping Behaviour Analysis

📌 Project Overview

This project analyzes customer shopping behaviour using Python, MySQL, and Power BI. It covers the complete data analytics workflow, including data cleaning, exploratory data analysis (EDA), SQL querying, and interactive dashboard creation. The goal is to extract meaningful business insights from customer purchasing patterns and present them through a professional dashboard.

---

 📂 Dataset

- **Dataset Name:** Customer Shopping Behaviour Dataset
- **Format:** CSV
- **Records:** 3,900
- **Features:** 18+

The dataset contains information about:

- Customer ID
- Age
- Gender
- Category
- Item Purchased
- Purchase Amount
- Review Rating
- Subscription Status
- Discount Applied
- Shipping Type
- Previous Purchases
- Payment Method
- Location
- Season
- Promo Code Used
- Frequency of Purchases

---

🛠️ Tools & Technologies

- Python
- Pandas
- NumPy
- Jupyter Notebook / VS Code
- MySQL
- SQL
- Power BI
- Git & GitHub

---

📊 Project Workflow

1. Data Loading

- Loaded the CSV dataset using Pandas.
- Examined the dataset structure.
- Checked data types and basic statistics.

 2. Exploratory Data Analysis (EDA)

- Inspected dataset shape and columns.
- Identified missing values.
- Analyzed customer demographics.
- Explored purchase behaviour and review ratings.

 3. Data Cleaning

- Filled missing Review Rating values using the median within each product category.
- Renamed column names to snake_case.
- Removed unnecessary columns.
- Created new features:
  - Age Group
  - Purchase Frequency (Days)
 4. SQL Analysis

Imported the cleaned dataset into MySQL and performed business analysis using SQL.

Sample business questions:

- Total revenue by gender
- Average purchase amount
- Top-rated products
- Revenue by category
- Subscription analysis
- Discount analysis
- Customer segmentation
- Repeat customer analysis
- Revenue by age group

 5. Dashboard Development

Created an interactive Power BI dashboard featuring:

- Total Customers
- Average Purchase Amount
- Average Review Rating
- Revenue by Category
- Revenue by Age Group
- Subscription Distribution
- Sales by Age Group

Interactive slicers:

- Gender
- Subscription Status
- Category
- Shipping Type

---

 📈 Key Insights

- Clothing category generated the highest revenue.
- Most customers were non-subscribers.
- Middle-aged customers contributed the highest sales.
- Discount campaigns influenced purchasing behavior.
- Subscription status showed differences in customer spending patterns.

---

 📷 Dashboard

The dashboard provides interactive visualizations for business users to explore customer purchasing trends and make data-driven decisions.

---

 🚀 How to Run

 Clone the repository

```bash
git clone https://github.com/your-username/customer-shopping-behavior-analysis.git
```

 Install required libraries

```bash
pip install pandas numpy matplotlib seaborn sqlalchemy pymysql
```

 Run the project

1. Open the Jupyter Notebook or VS Code.
2. Load the dataset.
3. Execute the notebook cells.
4. Import the cleaned dataset into MySQL.
5. Run the SQL queries.
6. Connect Power BI to MySQL.
7. Open the Power BI report to explore the dashboard.

---

 📁 Project Structure

```
Customer-Shopping-Behavior-Analysis/
│
├── Dataset/
│   └── customer_shopping_behavior.csv
│
├── Notebook/
│   └── Customer_Shopping_Behavior_Analysis.ipynb
│
├── SQL/
│   └── customer_analysis_queries.sql
│
├── Dashboard/
│   └── Customer_Behavior_Dashboard.pbix
│
├── Images/
│   └── dashboard.png
│
└── README.md
```

---

 🎯 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- SQL Query Writing
- Business Analytics
- Data Visualization
- Dashboard Design
- Power BI
- Python Programming
- MySQL

---

 📬 Contact

**Akash**

- GitHub: https://github.com/Akaasg
- LinkedIn: https://www.linkedin.com/in/akash-m-275726307/

---

⭐ If you found this project useful, consider giving it a star!
