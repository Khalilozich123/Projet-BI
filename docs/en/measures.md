# DAX measures

[Version française](../fr/measures.md) · [Home](../../README.md) · [Data catalog](data-catalog.md)

The model contains 37 measures, all stored in the `_Mesures` table. Measure names are in French, as in the report.

## Sales and profitability

| Measure | Definition |
|---|---|
| `CA` | Revenue, after discount |
| `Coût` | Cost of goods sold |
| `Marge Brute` | Gross margin: revenue minus cost |
| `Taux Marge` | Margin rate: share of revenue kept as margin |
| `Contribution CA %` | Share of revenue within the selection |
| `CA Cumulé %` | Cumulative revenue share, best seller first (Pareto) |

<details>
<summary>DAX formulas</summary>

```dax
CA = SUM(Fact_Sales[Sales Amount])

Coût = SUM(Fact_Sales[Total Product Cost])

Marge Brute = [CA] - [Coût]

Taux Marge = DIVIDE([Marge Brute], [CA])

Contribution CA % = DIVIDE([CA], CALCULATE([CA], ALLSELECTED()))

CA Cumulé % =
    VAR CAProduit = [CA]
    VAR Produits = ADDCOLUMNS(ALLSELECTED(Dim_Product[Product]), "@CA", [CA])
    VAR Cumul = SUMX(FILTER(Produits, [@CA] >= CAProduit), [@CA])
    RETURN IF(NOT ISBLANK(CAProduit), DIVIDE(Cumul, SUMX(Produits, [@CA])))
```

</details>

## Volumes and averages

| Measure | Definition |
|---|---|
| `Quantité` | Units sold |
| `Nb Commandes` | Distinct orders |
| `Nb Lignes` | Order lines |
| `Nb Produits Vendus` | Number of SKUs; see known limitations |
| `Panier Moyen` | Revenue per order |
| `Prix Moyen Pondéré` | Revenue per unit sold |
| `Coût moyen` | Cost per unit sold |
| `Qté Moy / Commande` | Units per order |
| `Marge Moy / Commande` | Margin per order |

<details>
<summary>DAX formulas</summary>

```dax
Quantité = SUM(Fact_Sales[Order Quantity])

Nb Commandes = DISTINCTCOUNT(Fact_Sales[Sales Order])

Nb Lignes = COUNTROWS(Fact_Sales)

Nb Produits Vendus = DISTINCTCOUNT(Dim_Product[SKU])

Panier Moyen = DIVIDE([CA], [Nb Commandes])

Prix Moyen Pondéré = DIVIDE([CA], [Quantité])

Coût moyen = DIVIDE([Coût], [Quantité])

Qté Moy / Commande = DIVIDE([Quantité], [Nb Commandes])

Marge Moy / Commande = DIVIDE([Marge Brute], [Nb Commandes])
```

</details>

## Time intelligence

| Measure | Definition |
|---|---|
| `CA N-1` | Revenue for the same period last year |
| `Croissance CA %` | Year-over-year revenue growth |
| `Marge N-1` | Margin for the same period last year |
| `Croissance Marge %` | Year-over-year margin growth |
| `CA YTD Fiscal` | Revenue to date since 1 July |
| `CA par date de commande` | Revenue by order date |
| `CA par date d'échéance` | Revenue by due date |
| `CA par date d'expédition` | Revenue by ship date |
| `Couleur Croissance` | Formatting colour: red if falling, green otherwise |

<details>
<summary>DAX formulas</summary>

```dax
CA N-1 = CALCULATE([CA], SAMEPERIODLASTYEAR(Dim_Date[Date]))

Croissance CA % = DIVIDE([CA] - [CA N-1], [CA N-1])

Marge N-1 = CALCULATE([Marge Brute], SAMEPERIODLASTYEAR(Dim_Date[Date]))

Croissance Marge % = DIVIDE([Marge Brute] - [Marge N-1], [Marge N-1])

CA YTD Fiscal = TOTALYTD([CA], Dim_Date[Date], "06-30")

CA par date de commande = [CA]

CA par date d'échéance = CALCULATE([CA], USERELATIONSHIP('Dim_Date'[DateKey], 'Fact_Sales'[DueDateKey]))

CA par date d'expédition = CALCULATE([CA], USERELATIONSHIP('Dim_Date'[DateKey], 'Fact_Sales'[ShipDateKey]))

Couleur Croissance = IF([Croissance CA %] < 0, "#D64545", "#2E7D32")
```

</details>

## Customers and channels

| Measure | Definition |
|---|---|
| `Clients Actifs` | Customers who bought (excluding `-1`) |
| `Revendeurs Actifs` | Resellers who bought (excluding `-1`) |
| `Nouveaux Clients` | Customers whose first order falls in the period |
| `Clients Récurrents` | Active customers acquired before the period |
| `CA Internet` | Internet channel revenue |
| `CA Reseller` | Reseller channel revenue |
| `% CA Top 20 clients Internet` | Share of Internet revenue from the top 20% of customers |

<details>
<summary>DAX formulas</summary>

```dax
Clients Actifs =
    CALCULATE(
        DISTINCTCOUNT(Fact_Sales[CustomerKey]),
        Fact_Sales[CustomerKey] <> -1
    )

Revendeurs Actifs =
    CALCULATE(
        DISTINCTCOUNT(Fact_Sales[ResellerKey]),
        Fact_Sales[ResellerKey] <> -1
    )

Nouveaux Clients =
    VAR DatesVisibles = VALUES(Dim_Date[Date])
    VAR ClientsCourants =
        FILTER(
            VALUES(Dim_Customer[CustomerKey]),
            NOT ISBLANK(Dim_Customer[CustomerKey])
                && Dim_Customer[CustomerKey] > 0
                && CALCULATE([CA]) > 0
        )
    RETURN
        COUNTROWS(
            FILTER(
                ClientsCourants,
                VAR PremiereCommande = CALCULATE(MIN(Fact_Sales[OrderDate]), REMOVEFILTERS(Dim_Date))
                RETURN NOT ISBLANK(PremiereCommande) && CONTAINS(DatesVisibles, Dim_Date[Date], PremiereCommande)
            )
        )

Clients Récurrents = [Clients Actifs] - [Nouveaux Clients]

CA Internet = CALCULATE([CA], KEEPFILTERS(Fact_Sales[Channel] = "Internet"))

CA Reseller = CALCULATE([CA], KEEPFILTERS(Fact_Sales[Channel] = "Reseller"))

% CA Top 20 clients Internet =
    VAR ClientsInternet =
        FILTER(
            ADDCOLUMNS(
                VALUES(Dim_Customer[CustomerKey]),
                "@CA", CALCULATE([CA], KEEPFILTERS(Fact_Sales[Channel] = "Internet"))
            ),
            NOT ISBLANK(Dim_Customer[CustomerKey])
                && Dim_Customer[CustomerKey] > 0
                && [@CA] > 0
        )
    VAR NombreTop = ROUNDUP(COUNTROWS(ClientsInternet) * 0.2, 0)
    VAR CATop = SUMX(TOPN(NombreTop, ClientsInternet, [@CA], DESC), [@CA])
    VAR CATotal = CALCULATE(
        [CA],
        REMOVEFILTERS(Dim_Customer),
        Fact_Sales[CustomerKey] > 0,
        Fact_Sales[Channel] = "Internet"
    )
    RETURN DIVIDE(CATop, CATotal)
```

</details>

## Logistics

| Measure | Definition |
|---|---|
| `Délai Expédition Moyen` | Average days from order to shipment |
| `Nb Lignes Expédiées` | Order lines with a ship date |
| `% Respect Échéance` | Share of shipped lines that were on time |
| `% Commandes avec expédition complète` | Orders with every line shipped |
| `% Commandes avec ligne non expédiée` | Orders with at least one unshipped line |
| `CA sans date d'expédition` | Revenue from unshipped lines |

<details>
<summary>DAX formulas</summary>

```dax
Délai Expédition Moyen = AVERAGE(Fact_Sales[Ship Lead Days])

Nb Lignes Expédiées = CALCULATE(COUNTROWS(Fact_Sales), NOT ISBLANK(Fact_Sales[ShipDate]))

% Respect Échéance =
    DIVIDE(
        CALCULATE(COUNTROWS(Fact_Sales), NOT ISBLANK(Fact_Sales[ShipDate]), Fact_Sales[Shipped Late] = FALSE()),
        [Nb Lignes Expédiées]
    )

% Commandes avec expédition complète =
    VAR CommandesCompletes =
        COUNTROWS(
            FILTER(
                VALUES(Fact_Sales[Sales Order]),
                CALCULATE(
                    COUNTROWS(Fact_Sales),
                    Fact_Sales[ShipDate] = BLANK()
                ) = 0
            )
        )
    RETURN
        DIVIDE(CommandesCompletes, [Nb Commandes])

% Commandes avec ligne non expédiée =
    VAR CommandesIncompletes =
        COUNTROWS(
            FILTER(
                VALUES(Fact_Sales[Sales Order]),
                CALCULATE(
                    COUNTROWS(Fact_Sales),
                    Fact_Sales[ShipDate] = BLANK()
                ) > 0
            )
        )
    RETURN
        DIVIDE(CommandesIncompletes, [Nb Commandes])

CA sans date d'expédition = CALCULATE([CA], Fact_Sales[ShipDateKey] = BLANK())
```

</details>

## Known limitations

- **`Nb Produits Vendus`** counts every SKU in the catalogue (295), not the products actually sold (266). It does not respond to year, channel or territory filters.
- **`Croissance CA %`** shows 0% when no year is selected, because the prior period then covers all revenue. Select a fiscal year to read it.
- **FY2020 ends on 15 June 2020**, so comparisons with FY2019 involve an incomplete year.
