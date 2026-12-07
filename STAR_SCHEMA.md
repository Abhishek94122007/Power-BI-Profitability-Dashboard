# Star schema and relationships

## Tables
- **FactSales** (rename imported `Sales` to `FactSales` if preferred): one row per sales transaction.
- **DimProduct** (`Products`): one row per product.
- **DimRegion** (`Regions`): one row per region.
- **DimCustomer** (`Customers`): one row per customer.
- **DimDate**: one row per calendar date (DAX calculated table).
- **RegionalTargets**: annual region-level target fact table (a second fact table at a different grain).

## Relationships (single direction, dimensions filter facts)
- Products[ProductID] 1 → * Sales[ProductID]
- Regions[RegionID] 1 → * Sales[RegionID]
- Customers[CustomerID] 1 → * Sales[CustomerID]
- DimDate[Date] 1 → * Sales[OrderDate]
- Regions[RegionID] 1 → * RegionalTargets[RegionID]

For annual targets, create `TargetDate = DATE(RegionalTargets[Year],1,1)` in Power Query or DAX and relate DimDate[Date] to RegionalTargets[TargetDate] only if you need year context. Alternatively use a separate Year dimension. Avoid a many-to-many relationship.

## Model diagram
```text
DimProduct ─┐
DimRegion  ─┼──> FactSales <── DimCustomer
DimDate    ─┘
    │
    └────────> RegionalTargets (Year + Region grain)
```

Use 1:* cardinality, single-direction filtering, and hide technical key columns from report view.
