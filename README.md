
# 📊 Retail Sales Analysis

### Transforming Retail Data into Actionable Business Insights

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

---

## 📌 Project Overview

This project performs an end-to-end exploratory data
analysis of a retail sales dataset to identify revenue
trends, customer purchasing behavior, product performance
and spending patterns.

The objective is to transform raw transactional data into
meaningful business insights using Python, statistical
analysis and data visualization.

---

## 🎯 Business Objectives

- Analyze overall retail sales performance.
- Identify the highest revenue-generating product categories.
- Understand customer purchasing and spending patterns.
- Evaluate monthly revenue trends.
- Analyze customer demographics.
- Examine relationships between product price, quantity
  and transaction value.
- Generate insights to support business decision-making.

---

## 📈 Key Performance Indicators

| Metric | Value |
|--------|-------|
| Total Revenue | 456,000 |
| Total Transactions | 1,000 |
| Total Units Sold | 2,514 |
| Average Transaction Value | 456 |
| Product Categories | 3 |
| Missing Values | 0 |
| Duplicate Records | 0 |

---

## 📂 Dataset Description

The dataset consists of 1,000 retail transactions
and 9 attributes.

| Attribute | Description |
|-----------|-------------|
| Transaction ID | Unique transaction identifier |
| Date | Date of purchase |
| Customer ID | Customer identifier |
| Gender | Customer gender |
| Age | Customer age |
| Product Category | Beauty, Clothing or Electronics |
| Quantity | Number of units purchased |
| Price per Unit | Price of an individual product |
| Total Amount | Total transaction value |

---

## ⚙️ Project Workflow

```mermaid
flowchart TD
    A[Raw Retail Dataset] --> B[Data Loading]
    B --> C[Data Cleaning and Validation]
    C --> D[Data Preprocessing]
    D --> E[Exploratory Data Analysis]
    E --> F[Statistical Analysis]
    F --> G[Data Visualization]
    G --> H[Business Insights]
```

---

## 🧹 Data Cleaning and Preprocessing

- Loaded the dataset using Pandas.
- Examined dataset dimensions and data types.
- Checked for missing values.
- Checked for duplicate records.
- Converted the Date column into datetime format.
- Generated descriptive statistics.
- Created customer age groups for demographic analysis.
- Prepared data for visualization and aggregation.

---

## 🔍 Exploratory Data Analysis

The following analyses were performed:

- Revenue by product category
- Revenue by gender
- Monthly revenue trends
- Customer distribution by age group
- Average spending by age group
- Correlation between numerical variables
- Quantity versus total transaction amount
- Price per unit versus total transaction amount
- Revenue by gender and product category
- Highest-spending customers
- Product category transaction frequency

---
## 📊 Data Visualizations

### 1. Revenue by Product Category

![Category Revenue](retail_visualizations/visualizations/category_revenue.png)

### 2. Monthly Revenue Trends

![Monthly Revenue](retail_visualizations/visualizations/monthly_revenue.png)

### 3. Correlation Analysis

![Correlation Heatmap](retail_visualizations/visualizations/correlation_heatmap.png)

### 4. Customer Distribution by Age Group

![Customer Age Groups](retail_visualizations/visualizations/customer_age_groups.png)

### 5. Average Spending by Age Group

![Average Spending](retail_visualizations/visualizations/average_spending.png)

### 6. Revenue by Gender and Product Category

![Gender Category Revenue](retail_visualizations/visualizations/gender_category_revenue.png)

---
## 📊 Revenue Analysis

| Product Category | Revenue | Revenue Share | Transactions |
|------------------|---------|---------------|--------------|
| Electronics | 156,905 | 34.41% | 342 |
| Clothing | 155,580 | 34.12% | 351 |
| Beauty | 143,515 | 31.47% | 307 |
| **Total** | **456,000** | **100%** | **1,000** |

---

## 💡 Key Business Insights

### Product Performance

- Electronics generated the highest revenue,
  contributing 34.41% of total sales.
- Clothing recorded the highest transaction frequency,
  with 351 transactions.
- Beauty contributed 31.47% of total revenue.
- Revenue distribution was relatively balanced across
  the three product categories.

### Customer Spending Behavior

- Female customers had an average transaction value
  of 456.55.
- Male customers had an average transaction value
  of 455.43.
- Average spending was nearly identical across genders.

### Correlation Analysis

- Price per Unit and Total Amount showed a strong
  positive correlation of approximately 0.852.
- Quantity and Total Amount showed a positive
  correlation of approximately 0.374.
- Age had a very weak negative correlation with
  Total Amount.

### Business Recommendations

- Evaluate inventory availability for high-revenue
  Electronics products.
- Maintain sufficient Clothing inventory due to its
  high transaction frequency.
- Investigate monthly revenue fluctuations to identify
  potential seasonal opportunities.
- Explore customer purchasing patterns before designing
  targeted marketing campaigns.

---

## 🛠️ Tools and Technologies

| Technology | Purpose |
|------------|---------|
| Python | Programming and data analysis |
| Pandas | Data manipulation and aggregation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Jupyter Notebook | Interactive analysis |

---

## 📁 Project Structure

```text
retail-sales-analysis/
│
├── retail_visualizations/
│   └── visualizations/
│       ├── average_spending.png
│       ├── category_revenue.png
│       ├── correlation_heatmap.png
│       ├── customer_age_groups.png
│       ├── gender_category_revenue.png
│       └── monthly_revenue.png
│
├── retail_sales_analysis.ipynb
├── retail_sales_dataset.csv
├── requirements.txt
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/rakshawaniskncoe/retail-sales-analysis.git
```

### 2. Navigate to the project directory

```bash
cd retail-sales-analysis
```

### 3. Install the required dependencies

```bash
pip install -r requirements.txt
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Run the analysis

Open `retail_sales_analysis.ipynb` and execute all cells.

---

## 🔮 Future Enhancements

- Integrate MySQL for database-driven analysis.
- Develop an interactive sales dashboard.
- Explore customer segmentation using clustering.
- Implement sales forecasting using Machine Learning.

---

## 📝 Conclusion

This project demonstrates the practical application
of Python, exploratory data analysis, statistical
analysis and data visualization to a retail business
problem.

The analysis identifies product performance, customer
spending patterns and revenue trends that can support
informed business decisions.

---

## 👩‍💻 Author

**Raksha Wani**

Final-Year Computer Engineering Student | Aspiring AI/ML Engineer

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/rakshawaniskncoe)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:rakshawani.skn.comp@gmail.com)

---

⭐ If you find this project useful, consider starring the repository.
