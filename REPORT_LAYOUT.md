# Report layout and visual configuration

## Page 1 – Executive Overview
1. KPI cards: Total Revenue, Total Cost, Gross Profit, Profit Margin %.
2. Line chart: DimDate[YearMonth] vs Total Revenue and Gross Profit.
3. Bar chart: Products[Category] vs Gross Profit.
4. Matrix: Region → Product with Revenue, Cost, Gross Profit, Profit Margin %.
5. Slicers: Year, Region, Category, Customer Segment.

## Page 2 – Product Profitability
- Bar chart: ProductName by Gross Profit.
- Scatter: Total Revenue (X), Profit Margin % (Y), ProductName as details.
- Matrix: Category/Subcategory/ProductName with Revenue, Cost and Margin.
- Slicers: Year, Category, Region.

## Page 3 – Regional Performance
- Map (or Azure Maps): Regions[City] or Regions[State], bubble size = Total Revenue.
- Clustered column: Region vs Revenue and Revenue Target.
- KPI cards: Target Variance and Target Achievement %.
- Slicers: Year and Region.

## Page 4 – Monthly Trends
- Line chart: YearMonth vs Revenue, Cost and Gross Profit.
- Column chart: YearMonth vs Profit Margin %.
- Slicers: Year, Region, Category.

## Interactions
- Use Format → Edit interactions to confirm charts cross-filter/highlight as intended.
- Sort DimDate[Month] by MonthNo when using Month alone; prefer YearMonth for multi-year trends.
- Set currency formatting on revenue/cost/profit measures and percentage formatting on margin/growth.
- Add descriptive titles, alt text, and tooltip pages where useful.
