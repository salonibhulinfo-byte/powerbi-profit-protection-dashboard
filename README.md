# Power BI Profit Protection Dashboard

**By Saloni Bhul** — Profit Protection Data Specialist | MSc Data Science
LinkedIn: https://www.linkedin.com/in/saloni-bhul-b7842b187

> **Synthetic data disclaimer:** All data in this repo is generated sample data for portfolio demonstration. No employer, customer or confidential data is used. Dashboard image is a labelled mockup, not a Power BI screenshot.

## Business problem
Retail profit-protection teams need one view of stock loss, damages, audit exceptions and investigations to prioritise stores/ships and actions.

## Data model (star schema)
Fact table from `data/sample_data.csv` joined to dim_date, dim_location and dim_category/supplier. See `docs/data-model.md`.

## Report pages
Overview KPIs; Loss by location/category; Damages & write-offs; Audit exceptions; Investigation tracker

## Visuals
KPI cards, bar/column, line trend, matrix heatmap, slicers (date, location, category), drill-through to location

## Key DAX measures
See `dax/measures.dax`.

## Power Query steps
Import CSV, promote headers, set types, trim text, remove blanks/duplicates, split fact/dimensions, add date table. See `power-query/queries.m`.

## Insights (from synthetic data)
Loss concentrated in few locations/categories; damages spike after delivery days; repeat audit exceptions predict loss; open investigations ageing needs escalation.

## How to rebuild in Power BI Desktop
1. Get Data > Text/CSV > `data/sample_data.csv`
2. Transform data using steps in `power-query/queries.m`
3. Create date table, relationships (single-direction, dimension to fact)
4. Add measures from `dax/measures.dax`
5. Build pages/visuals listed above, add slicers and drill-through
6. Format: KPI cards top, consistent colours, data labels, titles with units (£, %)

## Skills demonstrated
Power BI, DAX, Power Query, star schema, data modelling, profit protection analytics, Excel
