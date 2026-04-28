# 📊 Customer Shopping Behavior Analysis

## 📌 Project Overview
This project analyzes customer shopping behavior to uncover spending patterns, customer segments, and product preferences using 3,900 transactions. The insights help businesses make data-driven strategic decisions related to marketing, subscriptions, and product positioning.

---

## 📂 Dataset Summary

- Total Transactions: 3,900  
- Number of Columns: 18  
- Locations Covered: 50  
- Missing Values: 37 (in Review Rating column)  

### Dataset Includes:
- Customer demographics  
- Purchase details  
- Product categories  
- Discounts and shipping types  
- Customer behavior metrics  

---

## 🛠️ Tools & Technologies Used

- Python (Pandas, NumPy)
- SQL (PostgreSQL)
- Power BI
- Jupyter Notebook

---

## 🔄 Project Workflow

### 1️⃣ Data Preparation (Python)

- Imported dataset using pandas  
- Explored dataset using:
  - df.info()
  - df.describe()
- Handled missing values:
  - Imputed missing Review Rating using median per product category
- Created new features:
  - age_group bins  
  - purchase_frequency_days  
- Removed redundant column:
  - promo_code_used  
- Loaded cleaned dataset into PostgreSQL for SQL analysis  

---

### 2️⃣ SQL Analysis

Performed SQL queries to analyze:

- Revenue by gender  
- Discount usage trends  
- Customer segmentation  
- Subscription behavior  
- Product-level insights  

---

### 3️⃣ Power BI Dashboard

Created an interactive dashboard with:

- Total Customers KPI: 3.9K  
- Average Purchase Amount: $59.8  
- Interactive Filters:
  - Gender  
  - Age Group  
  - Subscription Status  

### Visualizations Include:

- Category spending  
- Customer distribution  
- Subscription percentage  

---

## 📊 Key Insights

### 💰 Revenue Trends

- Male customers generated 2.1× more revenue than female customers  
- Male Revenue: $157,890  
- Female Revenue: $75,191  

---

### 🎯 Discount & Shipping Insights

- 839 customers used discounts but still spent above average  
- Minimal difference between shipping types:
  - Express: $60.48  
  - Standard: $58.46  
- Top-rated products:
  - Gloves  
  - Sandals  
  - Boots  

---

### 🧑‍🤝‍🧑 Customer Segmentation

- Loyal Customers: 3,116  
- Returning Customers: 701  
- New Customers: 83  

Customers with more than 5 purchases showed strong subscription correlation.

---

### 📈 Subscription Analysis

- Non-subscribers generated $170K revenue  
- Subscribers generated $62K revenue  
- Average purchase value remained similar across both groups  

---

## 📊 Business Recommendations

- Boost Subscriptions  
  Offer exclusive benefits to increase subscriber adoption.

- Loyalty Programs  
  Reward repeat buyers to retain loyal customers.

- Review Discount Policies  
  Balance promotional discounts with profit margins.

- Product Positioning  
  Promote top-rated and frequently purchased products.

- Targeted Marketing  
  Focus campaigns on high-revenue customer groups.

---

## 📁 Project Structure
Customer-Shopping-Behavior-Analysis/

├── customer_behavior_analysis.py.ipynb
├── customer_behavior_analysis_sql.sql
├── customer_behavior_dashboard.pbix
├── customer_behavior_ppt.pdf
├── dataset/
│ └── cuatomer_behavior_analysis.csv
│
└── README.md


---

## ▶️ How to Run the Project
Step 2 — Run Jupyter Notebook
jupyter notebook

Open:

customer_behavior_analysis.py.ipynb
Step 3 — Run SQL Queries

Load cleaned dataset into PostgreSQL, then execute:

customer_behavior_analysis_sql.sql
Step 4 — Open Power BI Dashboard

Open:

customer_behavior_dashboard.pbix

📌 Future Improvements

Add machine learning models for customer prediction
Implement recommendation system
Automate ETL pipeline
Deploy dashboard to cloud


👤 Author
Kuruva Purushotham
Data Analyst | Python | SQL | Power BI
GitHub:https://github.com/Ram-Sitha/Customer_Behvaiour_Analysis
LinkedIn:www.linkedin.com/in/kurva-ramanjaneyulu-data-analyst
