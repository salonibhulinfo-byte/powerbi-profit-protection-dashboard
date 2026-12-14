# Data model — Power BI Profit Protection Dashboard

Star schema: fact table (grain: one row per date/location/category or delivery line) with dim_date, dim_location, dim_category/supplier.

Columns: date, location, category, sales_gbp, stock_loss_gbp, damages_gbp, audit_exceptions, investigation_status, days_open

Relationships: dimensions 1-to-many fact, single direction. Mark dim_date as date table. Hide keys, format currency £ and percentages, add descriptions to measures.
