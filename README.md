# 🛍️ Customer Shopping Behavior Analysis

## 📌 Project Overview
This project analyzes customer shopping behavior using a transactional dataset of **3,900 purchases** across various product categories. The goal is to uncover insights into spending patterns, customer segmentation, and product preferences to guide strategic business decisions.

The analysis traverses the entire data pipeline: from **data cleaning in Python** to **structured querying in SQL**, and finally, **visualizing actionable insights in Power BI**.

---

## 🛠️ Tech Stack & Workflow
* **Python (Pandas):** Data cleaning, handling missing values (imputation), and feature engineering (creating "Age Groups" and "Purchase Frequency").
* **SQL (PostgreSQL):** Structured data analysis to answer key business questions (e.g., Revenue by Gender, Top Rated Products).
* **Power BI:** Interactive dashboard creation for stakeholder presentation.

---

## 📊 Key Insights & Findings
* **Demographics:** The "Young Adult" age group is the highest revenue contributor ($62k+), and Male customers generate significantly more revenue ($157k) than Female customers ($75k).
* **Subscription Model:** Only **27%** of customers are subscribers, yet they show high retention. There is a massive opportunity to convert the 73% non-subscriber base.
* **Product Trends:** "Clothing" and "Accessories" are the highest volume categories, while **Gloves** and **Sandals** hold the highest customer ratings (>3.8).
* **Shipping:** Customers opting for **Express Shipping** tend to have a higher average basket value ($60.48) compared to Standard Shipping.

---

## 📷 Dashboard Preview
*(Upload your Power BI screenshot here)*
> The interactive dashboard allows users to filter data by Age Group, Gender, and Subscription Status to view real-time revenue shifts.

---

## 📂 Repository Structure
* `data/`: Contains the raw and cleaned CSV datasets.
* `scripts/`: Python scripts for data cleaning and preprocessing.
* `sql_queries/`: SQL scripts used for business analysis.
* `dashboard/`: The Power BI (.pbix) file.
* `presentation/`: Project presentation slides.
