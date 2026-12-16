# Retail Sales & Profitability Analysis

![Project Status](https://img.shields.io/badge/Status-Completed-success)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![Google Sheets](https://img.shields.io/badge/Dashboard-Google%20Sheets-green)

## Project Overview

This project explores retail sales transaction data to evaluate business performance, identify profitability trends, understand customer purchasing behaviour, and uncover opportunities for improving business performance.

The analysis was performed using Python and its data analysis libraries, while Google Sheets was used to develop an interactive business intelligence dashboard.

## Python Analysis

[View the complete Python analysis notebook](notebooks/Retail_Sales_Profitability_Analysis_Final_Public.ipynb)

## Project Objectives

- Analyze overall sales and profitability.
- Identify high-performing and loss-making products.
- Evaluate product category and subcategory performance.
- Investigate the relationship between discounts and profitability.
- Compare regional and customer segment performance.
- Analyze repeat customer purchasing behaviour.
- Develop an interactive dashboard for business reporting.

## Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data analysis |
| Google Colab | Notebook development |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| Google Sheets | Interactive dashboard |
| Pivot Tables & Slicers | Interactive business reporting |

## Repository Structure

```text
retail-sales-profitability-analysis/
│
├── notebooks/
│   ├── Retail_Sales_Profitability_Analysis_Final_Public.ipynb
│   └── README.md
│
├── dashboards/
│   └── screenshots/
│       ├── README.md
│       ├── retail_sales_dashboard_overview.png
│       ├── regional_analysis.png
│       ├── category_analysis.png
│       ├── subcategory_analysis.png
│       ├── customer_segment_analysis.png
│       └── customer_product_analysis.png
│
├── reports/
│   └── Retail_Sales_Profitability_Portfolio_Presentation.pptx
│
├── README.md
└── .gitignore
```

*The dashboard screenshots and project presentation
are included in this repository.

The original raw dataset is intentionally excluded.*

## Key Performance Indicators

The completed-period analysis (January 2023 – November 2026) produced the following results:

| KPI | Result |
|---|---:|
| Total Sales | $2,241,359.32 |
| Total Profit | $283,640.99 |
| Profit Margin | 12.65% |
| Total Orders | 4,875 |
| Unique Customers | 804 |
| Average Order Value | $459.77 |

## Key Business Findings

### Regional Performance
- West generated the highest total sales and profit.
- East was the second-largest contributor to sales and profit.
- Central had the lowest regional profit margin.

### Product Performance
- Technology generated the highest category sales and total profit.
- Office Supplies achieved the highest category profit margin.
- Copiers generated the highest subcategory profit.
- Tables recorded the largest subcategory loss.

### Customer Analysis
- 784 of 804 customers were classified as repeat customers.
- Repeat customers contributed the majority of sales and profit.
- Consumer generated the highest total sales and profit.
- Home Office achieved the highest customer-segment profit margin.

### Sales and Profitability
- Monthly sales and profit demonstrated a positive Pearson correlation of approximately 0.722.
- Higher sales did not always translate into proportionally higher profitability.
- Discounting and product mix were investigated as potential profitability factors.

## Business Recommendations

1. Review discount policies to protect product profitability.
2. Investigate loss-making products and subcategories.
3. Monitor regional profitability, particularly in the Central region.
4. Maintain focus on profitable product categories and subcategories.
5. Strengthen customer relationships and encourage repeat purchasing.
6. Monitor sales and profitability through regular dashboard reporting.

## Interactive Dashboard

[View Interactive Dashboard](https://docs.google.com/spreadsheets/d/1XG2CB9XQ4zPHEJCOCYaEItQXNfRfrKkY0sZuz6zJ5lQ/edit?usp=sharing)

The Google Sheets dashboard includes:

- KPI cards for key business metrics.
- Monthly sales and profit trends.
- Regional performance analysis.
- Product category and subcategory analysis.
- Customer segment comparisons.
- Top and bottom performing products.
- Interactive filters for Region, Category, Customer Segment and Order Date.

## Dashboard Screenshots

### 1. Complete Dashboard Overview

![Retail Sales Dashboard Overview](dashboards/screenshots/retail_sales_dashboard_overview.png)

### 2. Regional Performance Analysis

![Regional Analysis](dashboards/screenshots/regional_analysis.png)

### 3. Product Category Performance

![Category Analysis](dashboards/screenshots/category_analysis.png)

### 4. Product Subcategory Performance

![Subcategory Analysis](dashboards/screenshots/subcategory_analysis.png)

### 5. Customer Segment Analysis

![Customer Segment Analysis](dashboards/screenshots/customer_segment_analysis.png)

### 6. Customer and Product Performance

![Customer Product Analysis](dashboards/screenshots/customer_product_analysis.png)

## Data and Reproducibility

The original dataset is not included in this repository.

The analysis requires the original Excel workbook containing
the `Original_Data` worksheet.

To reproduce the analysis:

1. Obtain the source Excel dataset.
2. Place it in your Google Drive project folder.
3. Update the `DATA_PATH` variable in the notebook.
4. Mount Google Drive if running in Google Colab.
5. Execute the notebook cells sequentially.

The principal analysis covers January 2023
through November 2026.

December 2026 is excluded because it represents
an incomplete reporting period.

## Project Presentation

Explore the complete project presentation covering
the methodology, analysis, key findings and
business recommendations.

[View Project Presentation](reports/Retail_Sales_Profitability_Portfolio_Presentation.pptx)

## Conclusion

This project demonstrates how retail transaction data can be transformed into actionable business insights through exploratory data analysis, statistical analysis and interactive visualization.

It highlights the importance of evaluating profitability alongside revenue, examining product performance, understanding customer purchasing behaviour and monitoring business performance across multiple dimensions.

---

---

**Project:** Retail Sales & Profitability Analysis

**Author:** Vimal Amoo Lal

**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn and Google Sheets
