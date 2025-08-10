# 📊 Global E-Commerce Sales – Messy Dataset (Power BI Practice)

## 📌 Overview

This repository contains a **realistic, messy dataset** designed for practicing **Power BI** data cleaning, transformation, and analysis.
It simulates a global e-commerce sales environment, with:

* Missing values
* Duplicate records
* Inconsistent formatting
* Mixed data types

## 📂 Dataset Details

**File Name:** `global_ecommerce_sales_messy_dataset.csv`
**Rows:** ~5,350
**Columns:** 10

| Column Name | Description |
| ------------- | ------------------------------------------------------------------------- |
| Order ID | Unique transaction identifier (may contain duplicates for practice) |
| Order Date | Date of purchase |
| Employee | Sales representative handling the order |
| Country | Country of the customer |
| Product | Name of the product |
| Category | Product category |
| Quantity | Units sold |
| Unit Price | Price per unit |
| Total Sales | Total value of the order (Quantity × Unit Price) |
| Sales Channel | Channel through which the sale was made (Online, Retail, Wholesale, etc.) |

---

## 🛠 Data Issues Introduced

* **5% Missing Values** in key fields.
* **7% Duplicates** to simulate redundancy.
* **Random casing** in text columns.
* **Extra spaces** in text values.
* **Shuffled row order** to avoid sequential bias.

---

## 🎯 Learning Objectives

By working with this dataset in **Power BI**, I learned how to:


1. Remove null values in critical fields.
2. Delete duplicates based on `Order ID` + `Product`.
3. Trim extra spaces from text columns.
4. Apply **proper casing** to all text columns.
5. Set correct **data types** for each field.
6. Create DAX measures for KPIs like:

   * Total Sales
   * Order Count
   * Average Order Value
   * Total Quantity
7. Build a clean, interactive **Power BI dashboard**.

---

## 💡 Example Business Questions

Here are 10 example problems which is solved after cleaning the data:

1. What is the **total sales** across all countries?
2. Which **country** generated the highest revenue?
3. Who are the **top-performing employees** by sales value?
4. Which **product category** is the most profitable?
5. What is the **average order value** across channels?
6. How do **sales trends** change over time?
7. Which **sales channel** contributes most to revenue?
8. What are the **top-selling products** by quantity?
9. How many **unique orders** were placed?
10. Are there any **seasonal patterns** in sales?

---

## 📊 Data Cleaning Steps

1. **Load Data** into Power BI.
2. **Open Power Query** (`Transform Data`).
3. **Remove Null Values**:

   * Select columns → `Remove Rows` → `Remove Blank Rows`.
4. **Remove Duplicates**:

   * Select `Order ID` + `Product` → `Remove Duplicates`.
5. **Trim & Clean Text**:

   * Transform tab → `Format` → `Trim` + `Clean` + `Capitalize Each Word`.
6. **Set Data Types**:

   * Order ID → Whole Number
   * Order Date → Date/Time
   * Quantity → Whole Number
   * Unit Price, Total Sales → Decimal Number
   * Text fields → Text
7. **Close & Apply** changes.



Do you want me to make that enhanced version with **badges and visuals** so your repo stands out?
