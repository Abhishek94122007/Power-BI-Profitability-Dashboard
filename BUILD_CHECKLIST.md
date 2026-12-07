# Build and evaluation checklist

- [ ] Import all five CSV tables in Power Query.
- [ ] Verify data types and remove blank rows.
- [ ] Create dimensions/facts and relationships in Model view.
- [ ] Create and mark DimDate as the Date table.
- [ ] Add all DAX measures and format currency/percentages.
- [ ] Build at least five visuals with cross-filtering.
- [ ] Create RegionalUser role and apply dynamic RLS.
- [ ] Test `analyst.west@example.com` and `manager@example.com` using View as.
- [ ] Save the report as `Profitability_Dashboard.pbix`.
- [ ] Capture screenshots of model view, report pages, and RLS test for submission.

## Expected sanity checks
- Gross Profit = Total Revenue - Total Cost.
- Profit Margin % = Gross Profit / Total Revenue.
- Target Variance = Total Revenue - Revenue Target.
- RegionalUser for `analyst.west@example.com` should only see West.
- `manager@example.com` should see all five regions.
