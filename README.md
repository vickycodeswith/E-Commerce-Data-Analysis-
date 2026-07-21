# 🛒 E-Commerce Data Analysis

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Jupyter Notebook](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)](https://jupyter.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458?logo=pandas&logoColor=white)](https://pandas.pydata.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Charts-4C72B0)](https://seaborn.pydata.org/)

An exploratory data analysis project built using the **Sample Superstore** dataset.  
The project examines sales, profit, customer segments, product categories, regions, shipping modes, and order trends using Python.

---

## 📌 Project Overview

E-commerce businesses generate large amounts of transactional data. Analyzing this data helps identify:

- Best-performing product categories
- High-revenue regions and states
- Profitable and loss-making products
- Customer segment performance
- Sales and profit trends over time
- The effect of discounts on profitability
- Shipping-mode and regional patterns

This repository contains a Jupyter Notebook with the complete analysis and the CSV dataset used in the project.

---

## 🎯 Project Objectives

The main objectives of this project are:

1. Load and understand the Superstore dataset
2. Clean and prepare the data for analysis
3. Explore sales, profit, quantity, and discount patterns
4. Compare performance across regions and customer segments
5. Identify profitable and loss-making products
6. Analyze category and sub-category performance
7. Visualize business trends using charts
8. Generate useful business recommendations

---

## ✨ Key Features

- Data loading and inspection
- Missing-value and duplicate analysis
- Date-column conversion
- Descriptive statistical analysis
- Sales and profit analysis
- Region-wise performance analysis
- State-wise and city-wise analysis
- Category and sub-category analysis
- Customer-segment analysis
- Discount-versus-profit analysis
- Shipping-mode analysis
- Time-based trend analysis
- Business insight generation
- Data visualization using Matplotlib and Seaborn

---

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| Programming Language | Python |
| Data Analysis | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |
| Dataset Format | CSV |
| Version Control | Git and GitHub |

---

## 📂 Repository Structure

```text
E-Commerce-Data-Analysis-/
│
├── Ecommerce Data Analysis.ipynb
├── Sample - Superstore.csv
└── README.md
```

### File Description

| File | Description |
|---|---|
| `Ecommerce Data Analysis.ipynb` | Main notebook containing data cleaning, analysis, visualizations, and business insights |
| `Sample - Superstore.csv` | Dataset used for the analysis |
| `README.md` | Project documentation |

---

## 📊 Dataset Description

The project uses the **Sample Superstore** dataset, which contains order-level information for an e-commerce business.

Common columns in the dataset include:

| Column | Description |
|---|---|
| `Row ID` | Unique row identifier |
| `Order ID` | Unique order identifier |
| `Order Date` | Date when the order was placed |
| `Ship Date` | Date when the order was shipped |
| `Ship Mode` | Shipping method used |
| `Customer ID` | Unique customer identifier |
| `Customer Name` | Name of the customer |
| `Segment` | Customer segment |
| `Country` | Customer country |
| `City` | Customer city |
| `State` | Customer state |
| `Postal Code` | Postal code |
| `Region` | Business region |
| `Product ID` | Unique product identifier |
| `Category` | Main product category |
| `Sub-Category` | Product sub-category |
| `Product Name` | Product name |
| `Sales` | Revenue generated |
| `Quantity` | Number of units sold |
| `Discount` | Discount applied |
| `Profit` | Profit or loss from the order |

---

## 🔍 Analysis Workflow

```text
Superstore CSV Dataset
          │
          ▼
Import Required Libraries
          │
          ▼
Load and Inspect Data
          │
          ▼
Handle Missing and Duplicate Values
          │
          ▼
Convert Date Columns
          │
          ▼
Exploratory Data Analysis
          │
          ▼
Sales and Profit Analysis
          │
          ▼
Category and Regional Analysis
          │
          ▼
Create Visualizations
          │
          ▼
Generate Business Insights
```

---

## 🧹 Data Cleaning

Typical preprocessing steps used in this project include:

- Checking dataset dimensions
- Reviewing column names and data types
- Finding missing values
- Detecting duplicate records
- Converting order and shipping dates to datetime format
- Creating time-based columns such as year and month
- Checking invalid or inconsistent numerical values

### Example

```python
import pandas as pd

df = pd.read_csv("Sample - Superstore.csv")

print(df.head())
print(df.shape)
print(df.info())
print(df.isnull().sum())
print(df.duplicated().sum())
```

### Date Conversion

```python
df["Order Date"] = pd.to_datetime(df["Order Date"])
df["Ship Date"] = pd.to_datetime(df["Ship Date"])

df["Order Year"] = df["Order Date"].dt.year
df["Order Month"] = df["Order Date"].dt.month_name()
```

---

## 📈 Exploratory Data Analysis

### 1. Overall Business Performance

Key performance indicators can include:

```python
total_sales = df["Sales"].sum()
total_profit = df["Profit"].sum()
total_orders = df["Order ID"].nunique()
total_customers = df["Customer ID"].nunique()
total_quantity = df["Quantity"].sum()
```

These values help evaluate the overall scale and profitability of the business.

---

### 2. Category Analysis

This section compares sales and profit across product categories.

```python
category_analysis = (
    df.groupby("Category")[["Sales", "Profit"]]
    .sum()
    .sort_values("Sales", ascending=False)
)

print(category_analysis)
```

Questions answered:

- Which category generates the highest sales?
- Which category produces the highest profit?
- Is any category generating revenue but low profit?

---

### 3. Sub-Category Analysis

Sub-category analysis helps identify high-performing and loss-making product groups.

```python
subcategory_analysis = (
    df.groupby("Sub-Category")[["Sales", "Profit"]]
    .sum()
    .sort_values("Profit", ascending=False)
)

print(subcategory_analysis)
```

Questions answered:

- Which sub-category is the most profitable?
- Which sub-category creates the largest loss?
- Which products may require pricing or discount changes?

---

### 4. Regional Analysis

```python
regional_analysis = (
    df.groupby("Region")[["Sales", "Profit"]]
    .sum()
    .sort_values("Sales", ascending=False)
)

print(regional_analysis)
```

Questions answered:

- Which region generates the highest revenue?
- Which region has the strongest profitability?
- Which region needs business improvement?

---

### 5. Customer Segment Analysis

```python
segment_analysis = (
    df.groupby("Segment")[["Sales", "Profit"]]
    .sum()
    .sort_values("Sales", ascending=False)
)

print(segment_analysis)
```

This helps compare the performance of customer groups such as:

- Consumer
- Corporate
- Home Office

---

### 6. Discount and Profit Analysis

```python
discount_profit = (
    df.groupby("Discount")[["Sales", "Profit"]]
    .sum()
    .reset_index()
)
```

This analysis helps determine whether higher discounts are associated with lower profits or financial losses.

---

### 7. Time-Series Analysis

```python
monthly_sales = (
    df.set_index("Order Date")
    .resample("M")["Sales"]
    .sum()
)
```

Questions answered:

- Are sales increasing over time?
- Which months have the highest revenue?
- Is there any seasonal sales pattern?

---

## 📊 Example Visualizations

### Sales by Category

```python
import matplotlib.pyplot as plt
import seaborn as sns

category_sales = (
    df.groupby("Category")["Sales"]
    .sum()
    .sort_values(ascending=False)
)

plt.figure(figsize=(8, 5))
category_sales.plot(kind="bar")
plt.title("Sales by Product Category")
plt.xlabel("Category")
plt.ylabel("Sales")
plt.xticks(rotation=0)
plt.tight_layout()
plt.show()
```

### Profit by Sub-Category

```python
subcategory_profit = (
    df.groupby("Sub-Category")["Profit"]
    .sum()
    .sort_values()
)

plt.figure(figsize=(10, 6))
subcategory_profit.plot(kind="barh")
plt.title("Profit by Product Sub-Category")
plt.xlabel("Profit")
plt.ylabel("Sub-Category")
plt.tight_layout()
plt.show()
```

### Discount vs Profit

```python
plt.figure(figsize=(8, 5))
sns.scatterplot(data=df, x="Discount", y="Profit")
plt.title("Discount vs Profit")
plt.xlabel("Discount")
plt.ylabel("Profit")
plt.tight_layout()
plt.show()
```

---

## 💡 Business Questions

This project can answer questions such as:

- Which region produces the highest sales and profit?
- Which category is the most profitable?
- Which sub-category causes the highest loss?
- Which states need improvement?
- Which customer segment contributes the most revenue?
- How do discounts affect profitability?
- Which shipping mode is used most frequently?
- What months generate the highest sales?
- Which products should receive more marketing attention?
- Which loss-making products require pricing changes?

---

## 🧠 Possible Business Recommendations

Based on the analysis, recommendations may include:

- Reduce excessive discounts on loss-making products
- Focus marketing efforts on profitable categories
- Improve pricing strategies for weak sub-categories
- Strengthen operations in low-performing regions
- Promote high-profit products to valuable customer segments
- Review shipping costs for low-margin orders
- Use seasonal trends for inventory and campaign planning
- Monitor products with high sales but negative profit

> Final recommendations should be based on the actual outputs generated in the notebook.

---

## 💻 Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/vickycodeswith/E-Commerce-Data-Analysis-.git
cd -- E-Commerce-Data-Analysis-
```

### 2. Create a Virtual Environment

#### Windows

```bash
python -m venv venv
venv\Scripts\activate
```

#### macOS or Linux

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Required Libraries

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

You can also create a `requirements.txt` file containing:

```text
pandas
numpy
matplotlib
seaborn
jupyter
```

Then install the dependencies:

```bash
pip install -r requirements.txt
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Ecommerce Data Analysis.ipynb
```

Run all cells from top to bottom.

---

## 📸 Add Project Screenshots

Create a folder called `screenshots`:

```text
screenshots/
├── sales-by-category.png
├── profit-by-subcategory.png
├── sales-by-region.png
├── discount-vs-profit.png
└── monthly-sales-trend.png
```

Then add the screenshots to this README:

```markdown
![Sales by Category](screenshots/sales-by-category.png)

![Profit by Sub-Category](screenshots/profit-by-subcategory.png)

![Monthly Sales Trend](screenshots/monthly-sales-trend.png)
```

---

## 🚀 Future Improvements

- Build an interactive Streamlit dashboard
- Create a Power BI dashboard
- Add sales forecasting
- Perform customer segmentation using clustering
- Add RFM customer analysis
- Create product-level profitability reports
- Add automated data-quality checks
- Build a downloadable business report
- Add filters for category, region, year, and segment
- Add a `requirements.txt` file
- Add project screenshots
- Deploy the dashboard online

---

## 🤝 Contributing

Contributions and suggestions are welcome.

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature/improvement
```

3. Commit your changes

```bash
git commit -m "Improve e-commerce data analysis"
```

4. Push your branch

```bash
git push origin feature/improvement
```

5. Open a Pull Request

---

## 👨‍💻 Author

**Nitesh Kumar Yadav**

- GitHub: [@vickycodeswith](https://github.com/vickycodeswith)
- Repository: [E-Commerce Data Analysis](https://github.com/vickycodeswith/E-Commerce-Data-Analysis-)

---

## ⭐ Support

If you found this project useful, please give the repository a ⭐.

---

## 📄 License

This project is created for educational and portfolio purposes.

You may add an MIT License if you want others to reuse or contribute to the project.
