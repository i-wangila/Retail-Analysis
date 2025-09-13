# Analyzing Retail Data with Pandas and Matplotlib

## Description
This project demonstrates how to load, clean, analyze, and visualize a retail transactions dataset using Python. The analysis uses the **pandas** library for data manipulation and **matplotlib** & **seaborn** for visualization.

The main objectives are:
- Load and explore the dataset.
- Perform basic data analysis.
- Create meaningful visualizations.
- Draw insights from the data.

---

## Dataset
- The dataset is a retail sales CSV file (`data.csv`) containing the following columns:
  - `InvoiceNo` — Transaction ID
  - `StockCode` — Product code
  - `Description` — Product name
  - `Quantity` — Number of items purchased
  - `InvoiceDate` — Date and time of purchase
  - `UnitPrice` — Price per item
  - `CustomerID` — Buyer ID
  - `Country` — Buyer’s country

---

## Requirements
- Python 3.x
- Libraries:
  - pandas
  - matplotlib
  - seaborn

Install libraries via pip if needed:

```bash
pip install pandas matplotlib seaborn
Instructions
Open the notebook analysis.ipynb in VS Code or Jupyter Notebook.

Run all cells sequentially to:

Load and clean the dataset.

Explore basic statistics and groupings.

Generate visualizations:

Monthly sales trend (line chart)

Top 10 countries by sales (bar chart)

Distribution of unit prices (histogram)

Quantity vs total amount (scatter plot)

Observe printed outputs and plots for insights.

Observations & Insights
The United Kingdom dominates total sales.

A few customers contribute disproportionately to revenue.

Bulk orders are visible with high quantities.

Most products have low unit prices; expensive items are rare.

Author
Isaac Wabwile
