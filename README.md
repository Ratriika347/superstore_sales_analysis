# Superstore Sales Analysis & Dashboard

Analysis of 9,994 order lines (5,009 orders, 793 customers, 2014–2017) from a US office-supplies retailer, using Python for the analysis and Tableau and Power BI for the dashboards. The main question: **sales are growing, so where is profit being lost?**

**Live dashboard:** [Tableau Public](https://public.tableau.com/app/profile/ratri.ika/viz/Superstore_17797177103360/Dashboard1) · **Case study:** [ratriika347.github.io/projects/superstore.html](https://ratriika347.github.io/projects/superstore.html)

![Tableau performance summary](dashboard/tableau_summary.jpg)

## Key findings

| | Finding |
|---|---|
| **Growth** | Sales total **$2.30M** with **$286K** profit (12.5% margin). Yearly sales rose from $484K (2014) to $733K (2017). |
| **Discounts** | Lines discounted **above 30%** (11.7% of lines) lost **$125K**. Without them, profit would have been $411K, about 44% higher. |
| **Furniture** | Margin of only **2.5%**, against about 17% for Technology and Office Supplies. Tables lost $17.7K and Bookcases $3.5K. |
| **States** | Five of the ten largest states (Texas, Ohio, Pennsylvania, Illinois, Florida) **run at a loss**. Their average discount is **34.3%**, against **4.0%** in the profitable large states. Texas alone lost $25.7K. |
| **Customers** | The top customer by sales ($25.0K) generated a **$1,981 loss**. |
| **Segments** | Consumer brings 51% of sales and 47% of profit; Standard Class handles about 60% of orders. |

## Recommendations

1. **Cap discounts at 20%** without manager approval, starting with Furniture and the five loss-making states. Every discount band above 20% loses money.
2. **Stop deep discounts on Tables and Bookcases.** Both are profitable at full price (+$13.3K and +$6.1K) but lose $27.3K and $10.5K above a 30% discount.
3. **Track margin, not just sales,** by state and category in the dashboard, with discount targets for the Central region (7.9% margin, 24% average discount).
4. **Check large customers' margins** before agreeing special prices.

## Approach

1. **Business questions:** overall performance, most and least profitable categories, regions and states, valuable customers, effect of discounts.
2. **Data checks:** no missing values or duplicates; dates converted; 1,871 lines (18.7%) with negative profit kept on purpose, since they explain the losses.
3. **Analysis in Python:** trends over time, category and sub-category profit and margin, segments, top customers and products, discount bands, ship modes, states. Orders are counted as unique Order IDs, because one order can contain several product lines.
4. **Dashboards:** a two-page Tableau dashboard (performance summary; product and regional analysis) with filters for year, region, category and segment, and a Power BI version with KPI cards and drill-downs. Both use the dataset the notebook exports.

![Tableau product and regional analysis](dashboard/tableau_product.jpg)

## Project structure

```
superstore-project/
├── data/Superstore.csv                          # source data
├── notebook/
│   ├── superstore_sales_analysis.ipynb          # full analysis
│   └── superstore_dashboard.csv                 # dataset exported for Power BI
├── dashboard/
│   ├── Superstore Sales Dashboard.pbix          # Power BI file
│   ├── tableau_summary.jpg                      # Tableau screenshots
│   └── tableau_product.jpg
└── README.md
```

## How to run

```bash
git clone https://github.com/Ratriika347/superstore_sales_analysis.git
cd superstore_sales_analysis
pip install pandas numpy matplotlib seaborn jupyter
cd notebook
jupyter notebook superstore_sales_analysis.ipynb
```

Run all cells from the top. The Tableau dashboard is online (link above); the Power BI version is `dashboard/Superstore Sales Dashboard.pbix`.

## Tools

Python (pandas, NumPy, Matplotlib, seaborn), Jupyter Notebook, Tableau, Power BI Desktop.

## Data source

Sample Superstore dataset (Kaggle).

---

Ratri Ika Sulfiani · [Portfolio](https://ratriika347.github.io) · [LinkedIn](https://linkedin.com/in/ratriika)
