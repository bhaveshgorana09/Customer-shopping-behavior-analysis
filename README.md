# Customer-shopping-behavior-analysis
'A retail company aims to understand customer purchasing patterns to improve sales, engagement, and loyalty using data-driven insights'
# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview
This project focuses on analyzing customer shopping behavior using transactional retail data. The goal is to uncover insights into purchasing patterns, customer segments, and key factors influencing buying decisions to improve sales, customer engagement, and long-term loyalty.

---

## 🎯 Business Problem
A retail company wants to understand changing customer purchase patterns across demographics, product categories, and sales channels. The objective is to identify key drivers such as discounts, reviews, and subscriptions that influence purchasing behavior and repeat buying.

---

## 📊 Dataset Summary
- **Total Records:** 3,900 transactions  
- **Total Features:** 18 columns  
- **Key Data Includes:**
  - Customer demographics (Age, Gender, Location, Subscription Status)
  - Purchase details (Item, Category, Amount, Season, Size, Color)
  - Behavioral data (Discounts, Previous Purchases, Frequency, Ratings, Shipping Type)

- **Missing Values:** 37 values in `review_rating` column (handled during preprocessing)

---

## 🛠️ Tools & Technologies
- **Python:** Data cleaning and preprocessing (Pandas, NumPy)
- **SQL (PostgreSQL):** Data analysis and business queries
- **Power BI:** Interactive dashboard and visualization
- **Excel:** Initial data handling

---

## 🔄 Project Workflow

### 1️⃣ Data Preparation (Python)
- Loaded dataset using Pandas  
- Handled missing values using median imputation  
- Standardized column names (snake_case)  
- Created new features:
  - `age_group`
  - `purchase_frequency_days`  
- Removed redundant columns  
- Exported cleaned data to PostgreSQL  

---

### 2️⃣ Data Analysis (SQL)
Performed business-driven analysis using SQL:

- Revenue analysis by gender  
- High-spending discount users  
- Top-rated products  
- Shipping type comparison  
- Subscribers vs non-subscribers analysis  
- Discount-dependent products  
- Customer segmentation:
  - New
  - Returning
  - Loyal  
- Top products per category  
- Repeat buyers vs subscription trends  
- Revenue contribution by age group  

---

### 3️⃣ Dashboard (Power BI)
## 🖼️ Dashboard Preview
<img width="1415" height="791" alt="image" src="https://github.com/user-attachments/assets/22c51c22-fbcd-4138-98db-561f0d8d3107" />

Developed an interactive dashboard to visualize:
- Sales trends  
- Customer segments  
- Product performance  
- Subscription insights  
- Discount impact  

---

## 📈 Key Insights
- Discounts significantly influence purchasing decisions  
- Loyal customers contribute a large portion of revenue  
- Subscribers tend to spend more than non-subscribers  
- Certain product categories dominate seasonal sales  
- Express shipping users often have higher purchase values  

---

## 💡 Business Recommendations
- Introduce customer loyalty programs  
- Optimize discount strategies to balance revenue and margins  
- Target high-value customer segments  
- Promote top-rated and best-selling products  
- Encourage subscription-based benefits  

---

## 👨‍💻 Author

**Bhavesh Gorana**  
🎓 B.Tech Data Science (3rd Year)  
📊 Aspiring Data Analyst  

🔗 LinkedIn: https://www.linkedin.com/in/bhavesh-gorana-80544a291/
💻 GitHub: https://github.com/bhaveshgorana09  

