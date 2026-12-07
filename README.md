# Interactive Profitability Dashboard – Power BI Project

## What's included
- `data/`: five related CSV datasets (Sales, Products, Regions, Customers, RegionalTargets)
- `power_query/`: Power Query M examples for importing and shaping source tables
- `dax/`: core DAX measures
- `security/`: dynamic row-level security role expression and test guide
- `docs/`: star-schema model and report build guide

> This package is a Power BI implementation kit, not a native `.pbix` file. A `.pbix` must be authored and saved in Power BI Desktop. The included files let you build the report without inventing data or DAX.

## Requirements
- Power BI Desktop (free)
- No external database required; the supplied CSV files are the sample source system.

## Quick start
1. Extract the ZIP.
2. Open Power BI Desktop → **Get data → Text/CSV**.
3. Import all five CSV files from `data/`.
4. In Power Query, set data types:
   - Sales[OrderDate] = Date
   - IDs = Whole Number (SalesID remains Text)
   - Quantity = Whole Number
   - UnitPrice, UnitCost, Revenue, Cost, DiscountPct, RevenueTarget = Decimal Number
5. Create the relationships listed in `docs/STAR_SCHEMA.md`.
6. Create a Date table using the DAX in `dax/Measures.dax` and mark it as the date table.
7. Add the measures from `dax/Measures.dax`.
8. Create the visuals listed in `docs/REPORT_LAYOUT.md`.
9. Add the dynamic RLS role from `security/Dynamic_RLS.dax` and test it using **Modeling → View as**.

## Data notes
The data is synthetic and intended for learning/demo use. Sales cover 2024–2025. Revenue and cost are provided in the fact table for transparent reconciliation. RegionalTargets contains annual targets by region.

## Suggested report pages
- Executive Overview
- Product Profitability
- Regional Performance
- Monthly Trends

## Important
- The sample RLS uses a `UserRegionAccess` table. Create it from the example in `security/UserRegionAccess.csv`, relate it to Regions, and configure the role as documented.
- Do not publish sensitive real customer data to a public workspace.
