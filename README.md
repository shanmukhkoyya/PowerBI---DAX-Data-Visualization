# Sales performance in Power BI

[Project report (PDF)](docs/Project_Report.pdf) · [Power BI file](Power%20BI%20Assignment%20%E2%80%93%20DAX%20%26%20Data%20Visualization.pbix) · [Desktop test checklist](docs/TECHNICAL_REVIEW.md)

## What the data shows

The embedded order details contain **1,500 lines** with total sales of **431,502** and profit of **23,955**. That gives an overall margin of **5.55%**. This project uses the full embedded sample. The separate sales modelling project uses a smaller extract.

## Checks against the embedded data

These reference values were calculated with Pandas from tables extracted with PBIXRay. Use them to check the report with all filters cleared.

| Measure | Reference value | How to check |
|---|---:|---|
| total | 1,500 | Count order lines, including repeated order IDs |
| Average Profit Delhi | 43.31 | Join on Order ID, filter City to Delhi and average line profit |
| Profit Margin | 5.55% | Divide total profit by total sales |
| Minimum Target | 9,000 | Find the smallest value in the target column |
| Year-to-Date (YTD) Sales | 158,800 | Sum sales in 2019 through the last order date in the sample |

The model also lists an entry named `average profit`. Its expression was unavailable in the extracted metadata. Check the definition in Power BI Desktop before relying on it.

## Model and report review

The saved page contains five cards and eight supporting visuals. The model has two many-to-one date relationships and two many-to-many relationships. The Order ID relationship filters in both directions. The Category relationship between order details and sales targets filters in one direction.

Before publishing a filtered result, compare category totals with the overall target and check that the same target is counted only once per month and category. In Power BI Desktop, test a year change, multiple categories and a selection with no sales. The reference values above do not verify interactive DAX behaviour.

[Conceptual report illustration](images/project-overview.svg)
