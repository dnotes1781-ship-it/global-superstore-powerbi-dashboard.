# Global Superstore Sales Dashboard | Power BI

An interactive, one-page Power BI dashboard that analyses four years of global retail sales. It tracks sales, profit, units, orders and customers, and breaks them down by month, product category, market and region, with a year slicer that filters the whole page.

![Dashboard preview](images/dashboard.png)

---

## Table of contents
1. [Business questions](#business-questions)
2. [Dataset](#dataset)
3. [Dashboard features](#dashboard-features)
4. [Key insights](#key-insights)
5. [Tools and skills](#tools-and-skills)
6. [Project structure](#project-structure)
7. [How to use](#how-to-use)
8. [Design decisions](#design-decisions)
9. [Limitations and next steps](#limitations-and-next-steps)
10. [Author](#author)

---

## Business questions
- How have sales and profit changed from 2011 to 2014?
- Which categories, sub-categories, markets and regions drive the most sales and profit?
- Are there seasonal patterns across the months of the year?
- Where do high sales fail to turn into profit?

## Dataset
The report uses the Global Superstore dataset, loaded into three tables.

| Table | Rows | Description |
|---|---|---|
| `Orders` | 51,290 | One row per order line: dates, ship mode, customer, segment, location, market, region, category, sub-category, sales, quantity, discount, profit, shipping cost, order priority |
| `People` | 13 | Regional manager for each region |
| `Returns` | 1,173 | Returned orders by Order ID and market |

Date range: January 2011 to December 2014. Totals: **25,035 orders**, **1,590 customers**, **7 markets**, **13 regions**, **3 categories**, **17 sub-categories**.

## Dashboard features
| Visual | What it shows |
|---|---|
| KPI cards | Total Sales, Total Profit, Units Sold, Orders (distinct) and Customers (distinct) |
| Year slicer | Filters every visual by 2011, 2012, 2013 or 2014 |
| Monthly Sales by Year | Line chart that compares seasonality across years |
| Sales by Category | Donut chart: Technology, Furniture, Office Supplies |
| Sales by Sub-Category | Ranked bar chart of all 17 sub-categories |
| Profit by Market | Column chart across 7 markets |
| Sales by Region | Ranked bar chart across 13 regions |

## Key insights
**Growth**
- Total sales are **12.64M** and total profit is **1.47M**, a margin of about **11.6%**.
- Sales grew every year, from **2.26M in 2011 to 4.30M in 2014** (up about 90%). Profit grew from 0.25M to 0.50M.
- The profit margin stayed steady at roughly 11-12% each year, so growth came from volume rather than better margins.

**Seasonality**
- Sales are lowest in February and rise through the year. **November and December are the strongest months**, with September to December well above the first half.

**Products**
- **Technology** has the highest sales (4.74M) and profit (0.66M).
- **Furniture** is the second-largest category by sales (4.11M) but earns only 0.29M profit, the lowest margin (about 7%).
- **Phones** lead sales (1.71M). **Copiers** earn the most profit (0.26M).
- **Tables** lose money overall (about -64K profit).

**Geography**
- **APAC** is the top market for both sales (3.59M) and profit (0.44M), followed by EU and US.
- **Central** is the top region by sales (2.82M).
- **Southeast Asia** has high sales (0.88M) but almost no profit (about 18K), so it deserves a closer look at discounts and shipping cost.

**Returns** (analysed outside the dashboard)
- About **4.7%** of orders (1,172 of 25,035) appear in the Returns table.

## Tools and skills
- **Power BI Desktop:** report design, visuals, slicers and formatting
- **Data modelling:** multi-table model (Orders, People, Returns)
- **Visual design:** custom dark theme, consistent containers, colour palette
- **Data storytelling:** KPI-first layout with drill-down by time, product and geography

## Project structure
```
.
├── DA_proj1.pbix        # Power BI report
├── images/
│   └── dashboard.png    # Dashboard screenshot used in this README
└── README.md
```

## How to use
1. On this repository page, click the green **Code** button, then **Download ZIP**, and extract it.
2. Open `DA_proj1.pbix` in **Power BI Desktop** (free, Windows).
3. Open the **Sales Dashboard** page.
4. Click a year in the **Select Year** slicer to filter the page. Click it again to clear the filter and see all years.
5. Click a bar, column or donut slice to cross-filter the other visuals.

## Design decisions
- **Layout:** KPIs first, then trend, then breakdowns, so the page reads from the big picture down to detail.
- **Canvas:** 1200 x 800 px, matching the 3:2 background image so nothing stretches or crops.
- **Performance:** the background image was reduced from 7937 x 5291 px (29 MB) to 2400 x 1600 px, which keeps the file small and the report fast.
- **Consistency:** every visual uses the same dark, semi-transparent, rounded container with white text.
- **Colour:** blue for sales, teal for profit and a warm accent for category contrast, all with enough contrast on the dark background.

## Limitations and next steps
- The `Returns` table has no relationship to `Orders`, so returns do not respond to the year slicer. Next step: relate `Orders[Order ID]` to `Returns[Order ID]` and add a return-rate KPI.
- Add DAX measures for profit margin, year-over-year growth and average order value.
- Add a map visual for sales and profit by country.
- Add Market, Segment and Category slicers, plus a drill-through page for each region.
- Publish to Power BI Service for sharing.

## Author
**Dhruvi**
BTech student in AI & Data Science
- GitHub: [dnotes1781-ship-it](https://github.com/dnotes1781-ship-it)
- LinkedIn: [Dhruvi Soni](https://www.linkedin.com/in/dhruvi-soni-b77a242a6/)

---
If you like this project, please give it a star.
