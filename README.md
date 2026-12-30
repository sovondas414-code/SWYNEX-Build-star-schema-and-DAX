# SWYNEX-Build-star-schema-and-DAX

## Input
practice-data.csv (fictional practice data, 160 rows, 1 Jan to 30 May 2026)

## Workflow
CSV > Power Query (data types) > Sales fact table > DimDate and DimProduct
> relationships > DAX measures > validation

## Setup
1. Open Star Schema and Dax.pbix in Power BI Desktop.
2. If the file path differs: Transform data > Data source settings > Change source.
3. Click Refresh.

## Model
Sales (fact), DimDate and DimProduct (dimensions).
One-to-many relationships, single filter direction.

## Assumptions
- price and cost are per unit.
- Sales = units x price; Profit = units x (price - cost).
- DimDate covers the full year 2026.
- DimProduct is derived from the sales data; no synthetic inputs were added.

## Validation
See the validation table and screenshots.

## Limitations
- Data covers January to May only; there is no prior year for comparison.
- Product has no attributes such as category.
- Region stays in the fact table (no region dimension).
- Profit excludes anything not in the file, such as tax, discounts or overheads.
