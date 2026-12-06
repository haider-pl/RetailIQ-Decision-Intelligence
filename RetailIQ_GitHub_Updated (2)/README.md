# RETAIL IQ | Profitability & Decision Intelligence

**From data to insights. From insights to decisions.**

![Power BI](https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811) ![DAX](https://img.shields.io/badge/DAX-Financial%20Modeling-7938EB) ![Status](https://img.shields.io/badge/Status-Release%20validation-orange)

[Explore the interactive report](https://app.powerbi.com/links/H2lfcSkpRG?ctid=1b53364a-25a3-43d2-91b6-60882b1e45bf&pbi_source=linkShare&bookmarkGuid=9788d67f-9147-40e7-95cc-92e7f29d821f) (access permissions may apply).

## Business objective

Retail IQ is an independent Power BI portfolio project designed to help retail managers monitor performance, diagnose profit leakage, prioritize product and market opportunities, and evaluate alternative business strategies before implementation.

## Key findings

| Metric | Reported value |
|---|---:|
| Sales | $12.64M |
| Net profit | $1.47M |
| Profit margin | 11.61% |
| Gross loss | $920.65K |
| Loss-making sales rate | 19.69% |
| Customer retention | 95.13% |

The report attributes 90.4% of gross losses to transactions with discounts of at least 30%. Furniture accounts for approximately $370.2K of gross losses. A hypothetical 10% gross-loss reduction represents $92.1K in potential recovery, not guaranteed savings. These are reported snapshot values, not independently recalculated results.

## Dashboard walkthrough

### Executive Command Center

Monitor financial KPIs, sales trends, category mix, market growth and segment profitability.

![Executive Command Center](assets/01-executive.png)

### Profit Leakage Analysis

Investigate discount exposure, loss concentration, market-category heatmaps and recovery priorities.

![Profit Leakage Analysis](assets/02-profit-leakage.png)

### Product Intelligence

Compare product profitability, portfolio positioning, discount exposure and management priorities.

![Product Intelligence](assets/03-product.png)

### Customer & Market Decision Center

Explore retention, customer value, market risk and growth opportunities.

![Customer & Market Decision Center](assets/04-customer-market.png)

### Scenario & Strategic Decision Lab

Adjust discount, cost and volume assumptions; compare profit, sensitivity, impact bridge and stress scenarios. The action center prioritizes modeled opportunities.

![Scenario & Strategic Decision Lab](assets/05-scenario.png)

## Technical architecture

Power Query → dimensional model → DAX measures → interactive visuals → decision-support panels.

- Power BI Desktop, Power Query, DAX, HTML/CSS and SVG assets.
- FactSales with customer, product, date, returns and region-manager dimensions.
- 177 measures in the main measures table; disconnected what-if parameters and stress scenarios.
- Filter-responsive management narratives and custom Midnight Violet interface.

See [semantic model](docs/model.md) and [release validation](docs/validation.md).

## Reproduce the report

Install Power BI Desktop, obtain the reviewed template and licensed source files, configure the data connections and refresh. See [template instructions](powerbi/README.md). The source repository URL and licence remain to be confirmed.

## Limitations

This project uses historical retail data for demonstration. Observed associations do not establish causation; simulations are assumption-based, not forecasts. The screenshots are taken from the supplied PDF export; known reconciliation issues are documented in the validation checklist. The template and raw data are withheld pending release and privacy checks.
