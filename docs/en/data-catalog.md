# Data catalog

[Version française](../fr/data-catalog.md) · [Home](../../README.md) · [DAX measures](measures.md)

This catalog describes every table and column in the Power BI model, along with the data quality checks performed.

## Source

| Item | Value |
|---|---|
| File | [`data/raw/X_Sales.xlsx`](../../data/raw/X_Sales.xlsx) (7 Excel tables) |
| Sales period | 2017-07-01 to 2020-06-15 |
| Currency | dollar ($) |
| Loading | Import mode, through Power Query |

## Overview

| Table | Role | Rows | Grain |
|---|---|---:|---|
| [Fact_Sales](#fact_sales) | Sales fact table | 121,253 | 1 row = 1 product within 1 order |
| [Dim_Product](#dim_product) | Product catalogue | 397 | 1 row = 1 version of a product; 295 distinct SKUs |
| [Dim_Customer](#dim_customer) | Individual customers (Internet channel) | 18,485 | 1 row = 1 customer; 18,484 customers plus the `-1` member |
| [Dim_Reseller](#dim_reseller) | Resellers (Reseller channel) | 702 | 1 row = 1 reseller; 701 resellers plus the `-1` member |
| [Dim_SalesTerritory](#dim_salesterritory) | Sales territories | 11 | 1 row = 1 region |
| [Dim_Date](#dim_date) | Fiscal calendar, 2017-07-01 to 2021-06-30 | 1,461 | 1 row = 1 day |

The source table `SalesOrder` (channel and order number) is merged into `Fact_Sales` and is not loaded separately. The `_Mesures` table only holds the [DAX measures](measures.md).

## Tables and columns

**Key / origin** column: `PK` = primary key, `FK` = foreign key, `PQ` = column added in Power Query, `DAX` = calculated column. Blank means the column comes from the source file.

### Fact_Sales

Sales fact table. 1 row = 1 product within 1 order.

| Column | Type | Key / origin | Description | Example or values |
|---|---|---|---|---|
| `SalesOrderLineKey` | Integer | PK | Unique order line identifier | 71942002 |
| `ResellerKey` | Integer | FK → Dim_Reseller | Reseller; `-1` for Internet sales | 171 |
| `CustomerKey` | Integer | FK → Dim_Customer | Customer; `-1` for Reseller sales | 20241 |
| `ProductKey` | Integer | FK → Dim_Product | Product (version valid at sale time) | 481 |
| `OrderDateKey` | Integer | FK → Dim_Date (active) | Order date (YYYYMMDD) | 20200615 |
| `DueDateKey` | Integer | FK → Dim_Date (inactive) | Due date (YYYYMMDD) | 20200625 |
| `ShipDateKey` | Integer | FK → Dim_Date (inactive) | Ship date (YYYYMMDD); empty if not shipped (2,113 rows) | 20200614 |
| `SalesTerritoryKey` | Integer | FK → Dim_SalesTerritory | Sales territory | 1 – 10 |
| `Order Quantity` | Integer |  | Quantity ordered | 1 – 44 |
| `Unit Price` | Currency ($) |  | Unit selling price | 1.33 – 3578.27 |
| `Extended Amount` | Currency ($) |  | Quantity × unit price, before discount | 1.37 – 30992.91 |
| `Unit Price Discount Pct` | Percentage |  | Recorded discount; 0 on every row, use `Real Discount %` instead | 0 |
| `Product Standard Cost` | Currency ($) |  | Unit standard cost | 0.86 – 2171.29 |
| `Total Product Cost` | Currency ($) |  | Quantity × standard cost | 0.86 – 38530.39 |
| `Sales Amount` | Currency ($) |  | Invoiced amount, after discount (basis of revenue) | 1.37 – 27893.62 |
| `Real Discount %` | Percentage | PQ | Actual discount: `1 − Sales Amount ÷ Extended Amount` | 0 – 0.40 |
| `OrderDate` | Date | PQ | Order date, converted from its key | 2020-06-15 |
| `DueDate` | Date | PQ | Due date, converted from its key | 2020-06-25 |
| `ShipDate` | Date | PQ | Ship date, converted from its key | 2020-06-14 |
| `Ship Lead Days` | Integer | PQ | Days between order and shipment (always 7) | 7 |
| `Shipping Status` | Text | PQ | Shipping status (shipped / not shipped) | Expédiée, Non expédiée |
| `Shipped Late` | Boolean | PQ | True if shipped after the due date; empty if not shipped | FALSE |
| `Channel` | Text | PQ | Sales channel (from the SalesOrder table) | Internet, Reseller |
| `Sales Order` | Text | PQ | Order number (from the SalesOrder table) | SO71942 |

### Dim_Product

Product catalogue. 1 row = 1 version of a product; 295 distinct SKUs.

| Column | Type | Key / origin | Description | Example or values |
|---|---|---|---|---|
| `ProductKey` | Integer | PK | Surrogate key | 408 |
| `SKU` | Text |  | Product reference; repeated when a product has several versions | HB-R956 |
| `Product` | Text |  | Product name | HL Road Handlebars |
| `Standard Cost` | Currency ($) |  | Standard cost | 0.86 – 2171.29 |
| `Color` | Text |  | Colour; `NA` = no colour | Black, Red, Silver, `NA`… |
| `List Price` | Currency ($) |  | List price | 2.29 – 3578.27 |
| `Model` | Text |  | Model (119 values) | HL Road Handlebars |
| `Subcategory` | Text |  | Subcategory (37 values) | Handlebars |
| `Category` | Text |  | Category | Bikes, Components, Clothing, Accessories |

### Dim_Customer

Individual customers (Internet channel). 1 row = 1 customer; 18,484 customers plus the `-1` member.

| Column | Type | Key / origin | Description | Example or values |
|---|---|---|---|---|
| `CustomerKey` | Integer | PK | Surrogate key | 20241 |
| `Customer ID` | Text |  | Business identifier | AW00020241 |
| `Customer` | Text |  | Customer name | Cesar Mehta |
| `City` | Text |  | City | Seattle |
| `State-Province` | Text |  | State or province | Georgia |
| `Country-Region` | Text |  | Country | Australia, Canada, France, Germany, United Kingdom, United States |
| `Postal Code` | Text |  | Postal code (text: some are alphanumeric) | 30253 |
| `Commandes à vie` | Integer | DAX | Customer's total number of orders | 3 |
| `Client` | Text | DAX | Customer name, followed by the ID when the name is shared | Jordan Turner (AW00011420) |
| `CA à vie` | Currency ($) | DAX | Customer's total revenue | 2511.26 |
| `Customer Segment` | Text | DAX | Customer segment (rules below) | Champion fidèle |

**`Customer Segment` rules** (evaluated in this order):

| Value in the model | Meaning | Orders | Lifetime revenue |
|---|---|---|---|
| Inactif | Inactive | 0 | – |
| Champion fidèle | Loyal champion | more than 2 | at least $2,511.26 |
| Fidèle à développer | Loyal, to grow | more than 2 | under $2,511.26 |
| Forte valeur à fidéliser | High value, to retain | 1 or 2 | at least $2,511.26 |
| Achat occasionnel | Occasional buyer | 1 or 2 | under $2,511.26 |

### Dim_Reseller

Resellers (Reseller channel). 1 row = 1 reseller; 701 resellers plus the `-1` member.

| Column | Type | Key / origin | Description | Example or values |
|---|---|---|---|---|
| `ResellerKey` | Integer | PK | Surrogate key | 351 |
| `Reseller ID` | Text |  | Business identifier | AW00000351 |
| `Business Type` | Text |  | Reseller type | Specialty Bike Shop, Value Added Reseller, Warehouse |
| `Reseller` | Text |  | Reseller name | Acclaimed Bicycle Company |
| `City` | Text |  | City | Seattle |
| `State-Province` | Text |  | State or province | Georgia |
| `Country-Region` | Text |  | Country | Australia, Canada, France, Germany, United Kingdom, United States |
| `Postal Code` | Text |  | Postal code (text: some are alphanumeric) | 30253 |

### Dim_SalesTerritory

Sales territories. 1 row = 1 region.

| Column | Type | Key / origin | Description | Example or values |
|---|---|---|---|---|
| `SalesTerritoryKey` | Integer | PK | Surrogate key | 1 – 11 |
| `Region` | Text |  | Region | Northwest, France, Canada… |
| `Country` | Text |  | Country | United States, France… |
| `Group` | Text |  | Geographic group | North America, Europe, Pacific, Corporate HQ |

### Dim_Date

Fiscal calendar, 2017-07-01 to 2021-06-30. 1 row = 1 day.

| Column | Type | Key / origin | Description | Example or values |
|---|---|---|---|---|
| `DateKey` | Integer | PK | Date key (YYYYMMDD) | 20190701 |
| `Date` | Date |  | Date | 2019-07-01 |
| `Fiscal Year` | Text |  | Fiscal year, 1 July to 30 June | FY2018 – FY2021 |
| `Fiscal Quarter` | Text |  | Fiscal quarter | FY2020 Q1 |
| `Month` | Text |  | Month | 2019 Jul |
| `Full Date` | Text |  | Date as text | 2019 Jul, 01 |
| `MonthKey` | Integer |  | Month sort key (YYYYMM) | 201907 |
| `Fiscal Month Number` | Calculated | DAX | Fiscal month number (July = 1) | 1 – 12 |
| `Fiscal Quarter Number` | Calculated | DAX | Fiscal quarter number | 1 – 4 |
| `Month Name` | Calculated | DAX | Short month name | Jul |
| `Fiscal Month Order` | Calculated | DAX | Sort order for `Month Name` | 1 – 12 |

## Relationships

All relationships are many-to-one and filter from the dimension to the fact table.

| From `Fact_Sales` | To | State |
|---|---|---|
| `ProductKey` | `Dim_Product[ProductKey]` | Active |
| `CustomerKey` | `Dim_Customer[CustomerKey]` | Active |
| `ResellerKey` | `Dim_Reseller[ResellerKey]` | Active |
| `SalesTerritoryKey` | `Dim_SalesTerritory[SalesTerritoryKey]` | Active |
| `OrderDateKey` | `Dim_Date[DateKey]` | Active |
| `DueDateKey` | `Dim_Date[DateKey]` | Inactive |
| `ShipDateKey` | `Dim_Date[DateKey]` | Inactive |

Measures activate the two inactive relationships with `USERELATIONSHIP`.

### Hierarchies

- `Hiérarchie Fiscale` (fiscal): Fiscal Year → Fiscal Quarter → Month → Date
- `Hiérarchie Produit` (product): Category → Subcategory → Model → Product
- `Hiérarchie Territoire` (territory): Group → Country → Region

## Data quality

Seven Power Query queries (group "Controles qualite", not loaded into the model) check the data.

| Query | Check | Result | Decision |
|---|---|---|---|
| `Controle_Doublons_Cles` | Key uniqueness | 0 duplicates across the 7 primary keys | No action |
| `Controle_Doublons_Metier` | Identical rows apart from the key | 9 pairs, in different orders | Kept: genuine repeat purchases |
| `Controle_Coherence_Montants` | Recomputed amounts, negative margins | 0 gaps on quantity, price and cost; 21,829 loss-making lines (18%) | Kept, then analysed |
| `Controle_Remises_Reelles` | Discounts missing from the recorded % | 3,282 lines, all Reseller (≈ $527,508) | `Real Discount %` column added |
| `Controle_Chronologie` | Date order, late shipments | 0 inconsistencies, 0 late | No action |
| `Controle_ShipDate_Manquantes` | Empty ship dates | 2,113 lines, 513 orders, 9 to 15 June 2020 | "Non expédiée" (not shipped) status |
| `Controle_Couverture_Fiscale` | Complete years | FY2018 and FY2019 complete, FY2020 partial, FY2021 has no sales | Account for it when comparing years |

### The `-1` member

An Internet sale has no reseller (`ResellerKey = -1`, 60,398 rows) and a Reseller sale has no individual customer (`CustomerKey = -1`, 60,855 rows). These keys point to a `[Not Applicable]` row in the dimension: they are not errors, and no sale is orphaned.
