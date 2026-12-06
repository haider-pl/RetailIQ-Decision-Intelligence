# Semantic model

FactSales is connected to DimCustomer, DimProduct, DimDate, DimReturns and DimRegionManager, plus an automatic date table. The main `_Measures` table contains 177 measures.

## Relationships

| From | To |
|---|---|
| FactSales[ship_date] | LocalDateTable_b7e57977-ecc3-47f8-910d-4e6af867414a[Date] |
| FactSales[region] | DimRegionManager[Region] |
| FactSales[customer_id] | DimCustomer[customer_id] |
| FactSales[order_date] | DimDate[Date] |
| FactSales[ProductKey] | DimProduct[ProductKey] |
| FactSales[OrderMarketKey] | DimReturns[OrderMarketKey] |

## Scenario parameters

Discount Reduction %, Sales Volume Change %, Lab Cost Adjustment, Lab Discount Sensitivity, Lab Profit Bridge and Lab Risk Scenarios support the simulation workflow. Legacy scenario tables and measures are also present.
