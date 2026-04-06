# Customer Behavior analysis

📊 Customer Shopping Behavior Analysis
📌 Project Overview

This project focuses on analyzing customer shopping behavior using transactional data from approximately 3,900 purchases across different product categories. The main objective is to extract meaningful insights related to customer spending patterns, product preferences, and subscription behavior to support better business decision-making.

📂 Dataset Information
Total Records: 3,900
Total Columns: 18
🔹 Data Types:
Numerical: Age, Annual Income, Purchase Amount, Spending Score
Categorical: Gender, Product Category, Payment Method
Date/Time: Purchase Date
🔹 Key Features:
Customer ID
Gender
Age
Annual Income
Spending Score
Product Category
Purchase Amount
Payment Method
Shopping Location
Date of Purchase
🔍 Exploratory Data Analysis (EDA)

EDA was performed using Python to understand the dataset:

Imported data using pandas
Used .info() and .describe() for initial exploration
Handled missing values (imputed using median values)
Removed redundant columns (e.g., promo_code_used)
Ensured data consistency
Integrated cleaned data with PostgreSQL
🛢️ SQL Analysis

Performed advanced analysis using PostgreSQL:

Revenue comparison by gender
Identification of high-spending discount users
Top-rated products analysis
Shipping type comparison (Standard vs Express)
Subscribers vs non-subscribers analysis
Discount-dependent products
Customer segmentation (New, Returning, Loyal)
Top products per category
Repeat buyers & subscription behavior
Revenue contribution by age group
📊 Dashboard (Power BI)

An interactive dashboard was created in Power BI to visualize:

Customer segments
Revenue trends
Product performance
Purchase behavior
💡 Business Insights & Recommendations
Enhance subscription plans with exclusive benefits
Introduce loyalty programs for repeat customers
Optimize discount strategies
Promote top-performing products
Focus marketing on high-value customer segments
🛠️ Tech Stack
Python (Pandas, NumPy, Matplotlib, Seaborn)
SQL (PostgreSQL)
Power BI
📁 Project Structure
├── data/              # Dataset files (CSV)
├── eda/               # Data analysis notebooks
├── sql/               # SQL queries
├── dashboard/         # Power BI dashboard file
├── ppt/               # Project presentation
└── README.md          # Project documentation
🚀 How to Use
Clone the repository
Open Jupyter Notebook for EDA
Run SQL queries in PostgreSQL
Open Power BI file to explore dashboard
📌 Conclusion

This project demonstrates how data analysis and visualization can help businesses understand customer behavior and improve decision-making strategies.