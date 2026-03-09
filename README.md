# 🛒 Customer Shopping Behavior Analysis

## 📌 Overview

This project analyzes **customer shopping behavior** to understand purchasing patterns, product preferences, and factors influencing buying decisions.
The analysis was performed using **Python for data processing, PostgreSQL for querying, and Power BI for interactive visualization**.

The goal of this project is to demonstrate a **complete data analytics workflow**, starting from raw data to insights and business recommendations.

---

## 📊 Dataset

The dataset contains customer demographics, purchase information, and shopping behavior.

**Dataset Summary**

* Rows: **3,900**
* Columns: **18**

**Key Features**

* **Customer Information**

  * Age
  * Gender
  * Location
  * Subscription Status

* **Purchase Details**

  * Item Purchased
  * Category
  * Purchase Amount
  * Season
  * Size
  * Color

* **Shopping Behavior**

  * Discount Applied
  * Promo Code Used
  * Previous Purchases
  * Frequency of Purchases
  * Review Rating
  * Shipping Type

**Data Quality Issue**

* 37 missing values in the **Review Rating** column.

---

## 🛠 Tools & Technologies

The following tools were used in this project:

* **Python**

  * Pandas
  * NumPy
  * Matplotlib
  * Seaborn
* **PostgreSQL Server**
* **SQL**
* **Power BI**
* **Gamma AI** (for presentation creation)
* **Jupyter Notebook**

---

## 🔄 Project Workflow

### 1️⃣ Data Loading

* Imported dataset into **Python (Pandas)**.
* Inspected dataset structure and column types.

### 2️⃣ Data Cleaning

* Checked for missing values.
* Handled missing data in **Review Rating**.
* Corrected inconsistent values and data types.

### 3️⃣ Exploratory Data Analysis (EDA)

* Analyzed:

  * Customer demographics
  * Product categories
  * Purchase amount distribution
  * Seasonal trends
* Created visualizations to identify patterns.

### 4️⃣ SQL Analysis

git clone https://github.com/Rudreshwarlodhi220-tech/customer-shopping-analysis.git

* Total revenue analysis
* Category-wise sales
* Customer purchase frequency
* Discount impact on purchases

### 5️⃣ Power BI Dashboard

An interactive dashboard was built to visualize:

* Total Sales
* Category-wise purchases
* Customer demographics
* Seasonal sales trends
* Discount vs Purchase behavior

### 6️⃣ Reporting & Presentation

* A **project report** was created summarizing findings.
* A **PowerPoint presentation** was generated using **Gamma AI** for clear communication of insights.

---

## 📈 Dashboard

The Power BI dashboard provides interactive visual insights including:

* Sales by product category
* Customer demographics analysis
* Seasonal purchasing trends
* Discount impact on customer purchases
* Purchase frequency patterns

![Power BI Dashboard](dashboard/dashboard_screenshot.png)

---

## 🔍 Key Insights / Results

- Clothing and Accessories categories generated the highest sales.
- Most purchases occur during the Winter and Summer seasons.
- Customers who used promo codes showed higher purchase frequency.
- Repeat customers contribute significantly to total revenue.
---

## ▶️ How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/your-Rudreshwarlodhi220-tech/customer-shopping-analysis.git
```

2. Navigate to the project folder

```bash
cd customer-shopping-analysis
```

3. Install required Python libraries

```bash
pip install pandas numpy matplotlib seaborn psycopg2
```

4. Run the Jupyter Notebook

```bash
jupyter notebook
```

5. Open the **Power BI file (.pbix)** to view the dashboard.

---

## 📂 Project Structure

```
Customer-Shopping-Analysis
│
├── data
│   └── shopping_data.csv
│
├── notebooks
│   └── data_analysis.ipynb
│
├── sql
│   └── analysis_queries.sql
│
├── dashboard
│   ├── powerbi_dashboard.pbix
│   └── dashboard_screenshot.png
│
├── report
│   └── project_report.pdf
│
└── README.md
```

---

## 👤 Author

**Rudreshwar Lodhi**

Aspiring **Data Analyst** passionate about transforming raw data into insights using **Python, SQL, and Power BI**.

GitHub: https://github.com/Rudreshwarlodhi220-tech
---

