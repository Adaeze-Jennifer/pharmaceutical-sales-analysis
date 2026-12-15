# Pharmaceutical Sales Analysis | Excel 📊
An Excel analysis of pharmaceutical sales across Poland and Germany in 2017 and 2018, built to show which products, countries and months drive revenue and where the business is exposed.

<p align="center">
  <img src="images/pharmaceutical_sales_dashboard.png" width="2000">
</p>

## 📌Highlights
* **Total sales:** **€1,082,060,** up **15.4%** from €502,404 in 2017 to €579,656 in 2018.
* **One product carries the business:** Ribabyclor earns **€234,500,** about **21.7%** of all revenue.
* **Two near-equal markets:** Poland (€545,868) is only slightly ahead of Germany (€536,192).
* **Uneven months:** sales peak in **January** and **October** and fall in **April** and **November.**
* **A product with negative sales:** Immurenol Temarate sits at **-€35,451,** which points to returns, pricing issues or data problems worth investigating.

## 🛠Tools
`Microsoft Excel`(Power Query, PivotTables, charts and KPI cards).

## ❓Business problem
Healthy total sales can hide dependence on a single product, uneven months and weak performers. This project analyses two years of sales and answers three questions for the business:
- Which products and countries drive revenue?
- How does performance change over time?
- Which products perform best and worst?

 ## 🔍Project scope & methodology
 |        **Step**        |                                                                                                 **Details**                                                                                                 |
|:-----------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Business&nbsp;case**     | Understand what drives revenue and where it is at risk, so the business can protect sales and fix weak products.                                                                                            |
| **Stakeholders**       | **Sales / Commercial leadership** (targets and country performance), **Product / Portfolio managers** (range and underperformers), and **Distribution / Supply chain** (availability of key products).      |
| **Measurement&nbsp;plan**  | Track total sales, sales by product and country, yearly and monthly trends, top and bottom products, and Average Selling Price (ASP).                                                                       |
| **Data&nbsp;preparation**  | In Power Query: removed duplicates, handled missing values, corrected data types (dates, currency, numbers), standardised text, trimmed spaces, verified Month and Year, and flagged negative sales values. |
| **Data&nbsp;structure**    | One row per sales transaction, covering distributor, customer, location, channel, product, quantity, price, revenue and sales team.                                                                         |
| **Analysis&nbsp;&amp;&nbsp;visuals** | Five PivotTable analyses, each on its own worksheet with charts or KPI cards, combined into one dashboard. An ASP analysis was added beyond the brief.                                                      |

## 📚Dataset
- **Source:** Brain Pharmacy Dataset (transactional sales data, 2017 to 2018). Add the source link here.
- **Fields:** `Distributor`, `Customer Name`, `City`, `Country`, `Channel`, `Sub-channel`, `Product Name`, `Product Class`, `Quantity`, `Price`, `Sales Revenue`, `Month`, `Year`, `Sales Rep`, `Manager`, `Sales Team`.

## ☑️Business questions answered
- Which products generate the highest total sales?
- Which country performs best?
- How does sales performance change over time?
- What are the top and bottom performing products?
- What is the total sales value across the dataset?
  
## 📈Key Analytical Findings
| S/N |           **Area**          |                                                           **Result**                                                          |
|:---:|:----------------------------|:------------------------------------------------------------------------------------------------------------------------------|
| 1   | **Total sales**             | €1,082,060 across both years                                                                                                  |
| 2   | **Product&nbsp;concentration**   | Ribabyclor: €234,500, about 21.7% of revenue                                                                                  |
| 3   | **Countries**               | Poland €545,868, Germany €536,192                                                                                             |
| 4   | **Yearly trend**            | €502,404 (2017) to €579,656 (2018), +15.4%                                                                                    |
| 5   | **Monthly trend**           | Peaks in January and October, lows in April and November                                                                      |
| 6   | **Top&nbsp;and&nbsp;bottom&nbsp;products** | Best: Ribabyclor (€234,500). Worst: Immurenol Temarate (-€35,451)                                                             |
| 7   | **Pricing vs volume&nbsp;(ASP)** | Some revenue comes from bulk orders of 100 to 500 units at moderate prices, other revenue from 1 to 5 units priced above €700 |

<details>
<Summary><Strong>See the Charts</Strong></Summary>

### Country Performance
![Country Performance](images/01_country_performance.png)

### Yearly Sales Trend
![Yearly Sales Trend](images/02_yearly_sales_trend.png)

## Monthly Sales Trend
![Monthly Sales Trend](images/03_monthly_sales_trend.png)

## Product Performance
![Product Performance](images/04_product_performance.png)
  
</details>

## 📊Insights & Business Implications
- **Revenue depends heavily on one product.** If Ribabyclor's supply, price or demand changes, total sales move with it.
- **Growth is uneven.** Sales rose year on year, but they are concentrated in certain months, which could reflect promotions, bulk distributor orders or seasonal demand.
- **Both markets are stable but similar.** Poland and Germany contribute almost the same amount, so neither shows a clear lead to build on.
- **Revenue comes from two routes:** high volume at lower prices, and low volume at premium prices. Negative quantities in the data show returns or adjustments, so price and volume need to be read together.

## 💡Recommendations
- **Revenue depends heavily on one product.** If Ribabyclor's supply, price or demand changes, total sales move with it.
- **Growth is uneven.** Sales rose year on year, but they are concentrated in certain months, which could reflect promotions, bulk distributor orders or seasonal demand.
- **Both markets are stable but similar.** Poland and Germany contribute almost the same amount, so neither shows a clear lead to build on.
- **Revenue comes from two routes:** high volume at lower prices, and low volume at premium prices. Negative quantities in the data show returns or adjustments, so price and volume need to be read together.

## ⚠️Limitations
>[!Note]
>Two years of data cannot confirm seasonality, so the monthly pattern may not repeat.
>
>The cause of the negative sales values (returns, pricing or data entry) is not confirmed from the data.
>
>The data covers two countries only, so findings do not describe the wider market.
>
>ASP is a descriptive measure of the pricing and volume mix, not a test of what drives sales.

## 📊Dashboard features
A single-page dashboard that brings all five analyses together:
- **KPI cards:** total sales, Average Selling Price (ASP) and the lowest-performing product
- **Top 10 products** by sales (bar chart)
- **Country performance:** Poland vs Germany (column chart)
- **Sales trend:** yearly and monthly line charts (Area & Line charts respectively)

## 📂Repository Structure

```text
├── images/
│   ├── 01_country_performance.png
│   ├── 02_yearly_sales_trend.png
│   ├── 03_monthly_sales_trend.png
│   ├── 04_product_performance.png
│   └── dashboard_screenshot.png
├── project files/
│   └── pharmaceutical_sales_analysis.xlsx
└── README.md
```

## 📒Project File
| File / Folder | Description |
| :--- | :--- |
| **[pharmaceutical_sales_analysis.xlsx](https://github.com/Adaeze-Jennifer/pharmaceutical-sales-analysis/blob/main/project%20files/pharmaceutical_sales_analysis.xlsx)** | Complete Excel workbook including data cleaning (Power Query), PivotTable analysis, and the final single-page dashboard. |
| **[images/](https://github.com/Adaeze-Jennifer/pharmaceutical-sales-analysis/tree/main/images)** | Folder containing all 4 individual chart visuals (`01`–`04`) plus the full dashboard screenshot. |
| **[pharmaceutical_sales_dashboard.png](https://github.com/Adaeze-Jennifer/pharmaceutical-sales-analysis/blob/main/images/pharmaceutical_sales_dashboard.png)** | Snapshot of the final single-page dashboard highlighting key KPIs and performance metrics. |
| **[README.md](#top)** | Executive summary, methodology, key findings, business implications, and recommendations. |

### 👤 Contact & Connection
> **Name** Adaeze Jennifer Onuigbo
> 
> **Role** Data Analyst & Business Intelligence Analyst
> 
> **Connect** [Email](mailto:adaezeonuigbo15@gmail.com) | [LinkedIn](https://www.linkedin.com/in/adaezeonuigbo) | [GitHub](https://github.com/Adaeze-Jennifer) |

[_Back to Top_](#top)
