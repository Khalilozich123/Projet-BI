# Mesures DAX

[English version](../en/measures.md) · [Accueil](../../README.fr.md) · [Catalogue de données](data-catalog.md)

Le modèle contient 37 mesures, toutes dans la table `_Mesures`.

## Ventes et rentabilité

| Mesure | Définition |
|---|---|
| `CA` | Chiffre d'affaires, après remise |
| `Coût` | Coût des produits vendus |
| `Marge Brute` | CA moins coût |
| `Taux Marge` | Part du CA conservée en marge |
| `Contribution CA %` | Part du CA dans la sélection |
| `CA Cumulé %` | Part cumulée du CA, du produit le plus vendu au moins vendu (Pareto) |

<details>
<summary>Formules DAX</summary>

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

## Volumes et moyennes

| Mesure | Définition |
|---|---|
| `Quantité` | Unités vendues |
| `Nb Commandes` | Commandes distinctes |
| `Nb Lignes` | Lignes de commande |
| `Nb Produits Vendus` | Nombre de SKU ; voir les limites connues |
| `Panier Moyen` | CA par commande |
| `Prix Moyen Pondéré` | CA par unité vendue |
| `Coût moyen` | Coût par unité vendue |
| `Qté Moy / Commande` | Unités par commande |
| `Marge Moy / Commande` | Marge par commande |

<details>
<summary>Formules DAX</summary>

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

## Analyse temporelle

| Mesure | Définition |
|---|---|
| `CA N-1` | CA de la même période un an plus tôt |
| `Croissance CA %` | Évolution du CA sur un an |
| `Marge N-1` | Marge de la même période un an plus tôt |
| `Croissance Marge %` | Évolution de la marge sur un an |
| `CA YTD Fiscal` | CA cumulé depuis le 1er juillet |
| `CA par date de commande` | CA selon la date de commande |
| `CA par date d'échéance` | CA selon la date d'échéance |
| `CA par date d'expédition` | CA selon la date d'expédition |
| `Couleur Croissance` | Couleur de mise en forme : rouge si baisse, vert sinon |

<details>
<summary>Formules DAX</summary>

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

## Clients et canaux

| Mesure | Définition |
|---|---|
| `Clients Actifs` | Clients ayant acheté (hors `-1`) |
| `Revendeurs Actifs` | Revendeurs ayant acheté (hors `-1`) |
| `Nouveaux Clients` | Clients dont la première commande est dans la période |
| `Clients Récurrents` | Clients actifs déjà clients avant la période |
| `CA Internet` | CA du canal Internet |
| `CA Reseller` | CA du canal Reseller |
| `% CA Top 20 clients Internet` | Part du CA Internet faite par les 20 % meilleurs clients |

<details>
<summary>Formules DAX</summary>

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

## Logistique

| Mesure | Définition |
|---|---|
| `Délai Expédition Moyen` | Jours moyens entre commande et expédition |
| `Nb Lignes Expédiées` | Lignes ayant une date d'expédition |
| `% Respect Échéance` | Part des lignes expédiées à temps |
| `% Commandes avec expédition complète` | Commandes dont toutes les lignes sont expédiées |
| `% Commandes avec ligne non expédiée` | Commandes avec au moins une ligne non expédiée |
| `CA sans date d'expédition` | CA des lignes non expédiées |

<details>
<summary>Formules DAX</summary>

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

## Limites connues

- **`Nb Produits Vendus`** compte tous les SKU du catalogue (295), et non les produits réellement vendus (266). La mesure ne réagit pas aux filtres d'année, de canal ou de territoire.
- **`Croissance CA %`** affiche 0 % quand aucune année n'est sélectionnée, car la période précédente couvre alors tout le CA. Il faut choisir une année fiscale.
- **FY2020 s'arrête au 15 juin 2020.** Les comparaisons avec FY2019 portent donc sur une année incomplète.
