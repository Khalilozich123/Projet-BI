# Sales Analytics with Power BI

[Version française](README.fr.md)

A Power BI project that turns three years of bicycle sales data into five dashboards for decision-making. It covers the full chain: data preparation, star schema, DAX measures, business analysis and reporting.

Academic Business Intelligence project, ENSA Al Hoceima.

![Executive dashboard, filtered on FY2020](docs/images/dashboard-executive.png)

## Key findings

| All years (July 2017 – June 2020) | Value |
|---|---:|
| Revenue | $109.81M |
| Gross margin | $12.55M (11.43%) |
| Orders | 31,455 |
| Order lines | 121,253 |

- **Resellers bring the revenue, Internet brings the profit.** Resellers make 73% of revenue at a 0.58% margin; Internet sales make 27% at a 41% margin.
- **Revenue more than doubled in two years**, from $23.9M in FY2018 to $51.9M in FY2020, while the margin rate slipped from 12.7% to 11.2%.
- **Bikes make 86% of revenue.** Accessories make only 1.2%, but at a margin close to 50%.
- **33 products sell at a loss overall**, costing about $648K in margin.

## Dashboards

| Dashboard | Audience | Content |
|---|---|---|
| Executive | Senior management | Revenue, margin, growth, channels, regions |
| Product & Profitability | Product managers | Categories, top products, loss-making products, Pareto |
| Geographic | Regional managers | Sales map, countries, territories, margin by country |
| Customer & Reseller | Sales and marketing | Segments, new and returning customers, top resellers |
| Logistics | Logistics managers | Shipping times, deadlines, missing ship dates |

![Logistics dashboard, filtered on FY2020](docs/images/dashboard-logistics.png)

The report also contains the detailed analysis pages the dashboards are based on.

## Data model

A star schema with one fact table and five dimensions. `Dim_Date` has three relationships to the fact table; only the order date is active.

```mermaid
erDiagram
    Dim_Product ||--o{ Fact_Sales : ProductKey
    Dim_Customer ||--o{ Fact_Sales : CustomerKey
    Dim_Reseller ||--o{ Fact_Sales : ResellerKey
    Dim_SalesTerritory ||--o{ Fact_Sales : SalesTerritoryKey
    Dim_Date ||--o{ Fact_Sales : "OrderDateKey (active), DueDateKey, ShipDateKey"
```

Every table, column and quality check is described in the [data catalog](docs/en/data-catalog.md). The 37 measures and their formulas are in [DAX measures](docs/en/measures.md).

## Getting started

You need Windows and [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), April 2026 or later.

1. Clone the repository:

   ```bash
   git clone https://github.com/Khalilozich123/Projet-BI.git
   ```

2. Open `powerbi/Sales_Analytics.pbip`. The report opens with its data already loaded.
3. Only if you want to refresh the data: go to **Home → Transform data → Data source settings → Change Source** and select your local copy of `data/raw/X_Sales.xlsx`. The path stored in the project belongs to a team member's computer.

The dashboards open filtered on FY2020. Set **Fiscal Year** to **All** to see the totals above.

## Repository structure

```text
├── data/raw/              Source file (X_Sales.xlsx)
├── powerbi/
│   ├── Sales_Analytics.pbip           Project to open
│   ├── Sales_Analytics.Report/        Pages and visuals
│   ├── Sales_Analytics.SemanticModel/ Tables, relationships, measures
│   └── archive/                       Earlier versions (.pbix)
└── docs/
    ├── en/, fr/           Data catalog and DAX measures
    ├── project/           Assignment brief and project plan
    ├── report/            Written report
    ├── presentation/      Presentation script and explanations
    └── images/            Screenshots
```

The report content, the written report and the presentation documents are in French.

## Documentation

- [Data catalog](docs/en/data-catalog.md)
- [DAX measures and known limitations](docs/en/measures.md)
- [Contributing](CONTRIBUTING.md)
- [Changelog](CHANGELOG.md)
- [Assignment brief](docs/project/Cahier_des_charges.pdf) (French)
- [Written report](docs/report/Rapport_Projet_BI.pdf) (French)

## Team

- Khalil Hamimid ([Khalilozich123](https://github.com/Khalilozich123))
- [meryemzr01](https://github.com/meryemzr01)
- [ily25-11](https://github.com/ily25-11)
