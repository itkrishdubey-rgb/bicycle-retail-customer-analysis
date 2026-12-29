# Bicycle Retail Customer Analysis (Excel)

**Who buys from the bicycle retailer, where the revenue comes from, and which brands make the most money?**

![Excel](https://img.shields.io/badge/Excel-XLOOKUP%20%7C%20PivotTables%20%7C%20Slicers-217346)

## Business problem
A bicycle retailer in Australia has its transaction, customer demographic and customer address data in three separate sheets. The business wants one clean view of sales by state, brand, customer segment and month, so it can decide where to focus marketing.

## Data
Bicycle retail dataset (Sprocket Central, KPMG virtual internship data) with 3 tables:
- `Transactions`: 20,000 orders (product, brand, list price, standard cost, date)
- `CustomerDemographic`: about 4,000 customers (gender, age, job industry, wealth segment)
- `CustomerAddress`: about 4,000 customers (state, postcode)

## Approach
1. **Cleaning:** removed 375 cancelled orders, fixed gender typos, replaced "n/a" industries and blank job titles with "Unknown", fixed spelling errors, standardised state names, and removed a corrupted column.
2. **Master table:** merged the 3 tables into one table of **19,625 orders** using **XLOOKUP** with **IFNA** for missing matches; added Profit, Transaction Month and Age Group columns.
3. **Q&A sheet:** answered key business questions with formulas (SUMIFS, COUNTIFS, AVERAGEIFS).
4. **PivotTables and charts:** revenue by state, brand, wealth segment, gender, age group, job industry and month.
5. **Interactive dashboard** with slicers for State, Gender and Wealth Segment.

## Dashboard
![Dashboard](images/dashboard.jpg)

## Key findings
| Finding | Number |
|---|---|
| Total revenue | **$21.74M** |
| Total profit | **$10.83M** |
| Orders | **19,625** from **3,493 customers** |
| Average order value | **\$1,108** |
| New South Wales share of revenue | **53%** ($11.53M) |
| Customers with more than 5 purchases | **1,719 (49%)** |
| WeareA2B vs Norco margin | **66% vs 33%** |

- **New South Wales brings more than half of all revenue**, ahead of Victoria ($5.50M) and Queensland ($4.68M).
- **Solex is the top brand by revenue ($4.45M)**, but **WeareA2B earns the highest margin (66%)**, twice Norco's (33%).
- **Mass Customers bring half of the revenue ($10.93M)**; High Net Worth and Affluent customers bring about a quarter each.
- Customers aged **45–54** are the biggest age group by revenue ($7.32M).
- Monthly revenue is steady (about $1.7M–1.9M each month), with no strong seasonality.

## Recommendations
1. **Protect and grow New South Wales**, and test targeted campaigns in Victoria and Queensland.
2. **Promote high-margin brands** (WeareA2B, Solex, Trek) in marketing and in-store placement.
3. **Loyalty offers for the 49% of customers with 5+ purchases**, the most valuable base.

## Repository structure
```
bicycle-retail-customer-analysis/
├── workbook/Bicycle_Retail_Analysis.xlsx   full project: cleaned tables, master table, Q&A, pivots, dashboard
├── data/Retail_Bicycle_Dataset_Raw.xlsx     original raw data
└── images/dashboard.jpg                     dashboard screenshot
```
Open the workbook in Excel and go to the **Dashboard** sheet. Use the slicers to filter.

---
**Krish Pravin Dubey** · B.Sc. IT (2027) · Data Analytics Portfolio
[Portfolio](https://working-thorn-e3a.notion.site/Krish-Dubey-Data-Analytics-Portfolio-41096e3daed5812092cbe73fb5ba5fa4) · [LinkedIn](https://www.linkedin.com/in/krishpravindubey) · [GitHub](https://github.com/itkrishdubey-rgb)
