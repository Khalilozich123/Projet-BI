# Catalogue de données

[English version](../en/data-catalog.md) · [Accueil](../../README.fr.md) · [Mesures DAX](measures.md)

Ce catalogue décrit chaque table et chaque colonne du modèle Power BI, ainsi que les contrôles de qualité effectués.

## Source

| Élément | Valeur |
|---|---|
| Fichier | [`data/raw/X_Sales.xlsx`](../../data/raw/X_Sales.xlsx) (7 tables Excel) |
| Période des ventes | du 01/07/2017 au 15/06/2020 |
| Devise | dollar ($) |
| Chargement | mode Import, via Power Query |

## Vue d'ensemble

| Table | Rôle | Lignes | Grain |
|---|---|---:|---|
| [Fact_Sales](#fact_sales) | Table de faits des ventes | 121 253 | 1 ligne = 1 produit dans 1 commande |
| [Dim_Product](#dim_product) | Catalogue des produits | 397 | 1 ligne = 1 version d'un produit ; 295 SKU distincts |
| [Dim_Customer](#dim_customer) | Clients particuliers (canal Internet) | 18 485 | 1 ligne = 1 client ; 18 484 clients et le membre `-1` |
| [Dim_Reseller](#dim_reseller) | Revendeurs (canal Reseller) | 702 | 1 ligne = 1 revendeur ; 701 revendeurs et le membre `-1` |
| [Dim_SalesTerritory](#dim_salesterritory) | Territoires de vente | 11 | 1 ligne = 1 région |
| [Dim_Date](#dim_date) | Calendrier fiscal, du 01/07/2017 au 30/06/2021 | 1 461 | 1 ligne = 1 jour |

La table source `SalesOrder` (canal et numéro de commande) est fusionnée dans `Fact_Sales` et n'est pas chargée séparément. La table `_Mesures` ne contient que les [mesures DAX](measures.md).

## Tables et colonnes

Colonne **Clé / origine** : `PK` = clé primaire, `FK` = clé étrangère, `PQ` = colonne ajoutée dans Power Query, `DAX` = colonne calculée. Sans mention, la colonne vient du fichier source.

### Fact_Sales

Table de faits des ventes. 1 ligne = 1 produit dans 1 commande.

| Colonne | Type | Clé / origine | Description | Exemple ou valeurs |
|---|---|---|---|---|
| `SalesOrderLineKey` | Entier | PK | Identifiant unique de la ligne de commande | 71942002 |
| `ResellerKey` | Entier | FK → Dim_Reseller | Revendeur ; `-1` pour les ventes Internet | 171 |
| `CustomerKey` | Entier | FK → Dim_Customer | Client ; `-1` pour les ventes Reseller | 20241 |
| `ProductKey` | Entier | FK → Dim_Product | Produit (version en vigueur à la vente) | 481 |
| `OrderDateKey` | Entier | FK → Dim_Date (active) | Date de commande (AAAAMMJJ) | 20200615 |
| `DueDateKey` | Entier | FK → Dim_Date (inactive) | Date d'échéance (AAAAMMJJ) | 20200625 |
| `ShipDateKey` | Entier | FK → Dim_Date (inactive) | Date d'expédition (AAAAMMJJ) ; vide si non expédiée (2 113 lignes) | 20200614 |
| `SalesTerritoryKey` | Entier | FK → Dim_SalesTerritory | Territoire de vente | 1 – 10 |
| `Order Quantity` | Entier |  | Quantité commandée | 1 – 44 |
| `Unit Price` | Montant ($) |  | Prix de vente unitaire | 1.33 – 3578.27 |
| `Extended Amount` | Montant ($) |  | Quantité × prix unitaire, avant remise | 1.37 – 30992.91 |
| `Unit Price Discount Pct` | Pourcentage |  | Remise saisie ; vaut 0 sur toutes les lignes, utiliser `Real Discount %` | 0 |
| `Product Standard Cost` | Montant ($) |  | Coût standard unitaire | 0.86 – 2171.29 |
| `Total Product Cost` | Montant ($) |  | Quantité × coût standard | 0.86 – 38530.39 |
| `Sales Amount` | Montant ($) |  | Montant facturé, après remise (base du CA) | 1.37 – 27893.62 |
| `Real Discount %` | Pourcentage | PQ | Remise réelle : `1 − Sales Amount ÷ Extended Amount` | 0 – 0.40 |
| `OrderDate` | Date | PQ | Date de commande, convertie depuis la clé | 2020-06-15 |
| `DueDate` | Date | PQ | Date d'échéance, convertie depuis la clé | 2020-06-25 |
| `ShipDate` | Date | PQ | Date d'expédition, convertie depuis la clé | 2020-06-14 |
| `Ship Lead Days` | Entier | PQ | Jours entre commande et expédition (toujours 7) | 7 |
| `Shipping Status` | Texte | PQ | Statut d'expédition | Expédiée, Non expédiée |
| `Shipped Late` | Booléen | PQ | Vrai si expédiée après l'échéance ; vide si non expédiée | FALSE |
| `Channel` | Texte | PQ | Canal de vente (issu de la table SalesOrder) | Internet, Reseller |
| `Sales Order` | Texte | PQ | Numéro de commande (issu de la table SalesOrder) | SO71942 |

### Dim_Product

Catalogue des produits. 1 ligne = 1 version d'un produit ; 295 SKU distincts.

| Colonne | Type | Clé / origine | Description | Exemple ou valeurs |
|---|---|---|---|---|
| `ProductKey` | Entier | PK | Clé technique | 408 |
| `SKU` | Texte |  | Référence du produit ; répétée quand le produit a plusieurs versions | HB-R956 |
| `Product` | Texte |  | Nom du produit | HL Road Handlebars |
| `Standard Cost` | Montant ($) |  | Coût standard | 0.86 – 2171.29 |
| `Color` | Texte |  | Couleur ; `NA` = sans couleur | Black, Red, Silver, `NA`… |
| `List Price` | Montant ($) |  | Prix catalogue | 2.29 – 3578.27 |
| `Model` | Texte |  | Modèle (119 valeurs) | HL Road Handlebars |
| `Subcategory` | Texte |  | Sous-catégorie (37 valeurs) | Handlebars |
| `Category` | Texte |  | Catégorie | Bikes, Components, Clothing, Accessories |

### Dim_Customer

Clients particuliers (canal Internet). 1 ligne = 1 client ; 18 484 clients et le membre `-1`.

| Colonne | Type | Clé / origine | Description | Exemple ou valeurs |
|---|---|---|---|---|
| `CustomerKey` | Entier | PK | Clé technique | 20241 |
| `Customer ID` | Texte |  | Identifiant métier | AW00020241 |
| `Customer` | Texte |  | Nom du client | Cesar Mehta |
| `City` | Texte |  | Ville | Seattle |
| `State-Province` | Texte |  | État ou province | Georgia |
| `Country-Region` | Texte |  | Pays | Australia, Canada, France, Germany, United Kingdom, United States |
| `Postal Code` | Texte |  | Code postal (texte : certains sont alphanumériques) | 30253 |
| `Commandes à vie` | Entier | DAX | Nombre total de commandes du client | 3 |
| `Client` | Texte | DAX | Nom du client, suivi de son identifiant s'il a un homonyme | Jordan Turner (AW00011420) |
| `CA à vie` | Montant ($) | DAX | CA total du client | 2511.26 |
| `Customer Segment` | Texte | DAX | Segment client (règles ci-dessous) | Champion fidèle |

**Règles de `Customer Segment`** (évaluées dans cet ordre) :

| Segment | Commandes | CA à vie |
|---|---|---|
| Inactif | 0 | – |
| Champion fidèle | plus de 2 | au moins 2 511,26 $ |
| Fidèle à développer | plus de 2 | moins de 2 511,26 $ |
| Forte valeur à fidéliser | 1 ou 2 | au moins 2 511,26 $ |
| Achat occasionnel | 1 ou 2 | moins de 2 511,26 $ |

### Dim_Reseller

Revendeurs (canal Reseller). 1 ligne = 1 revendeur ; 701 revendeurs et le membre `-1`.

| Colonne | Type | Clé / origine | Description | Exemple ou valeurs |
|---|---|---|---|---|
| `ResellerKey` | Entier | PK | Clé technique | 351 |
| `Reseller ID` | Texte |  | Identifiant métier | AW00000351 |
| `Business Type` | Texte |  | Type de revendeur | Specialty Bike Shop, Value Added Reseller, Warehouse |
| `Reseller` | Texte |  | Nom du revendeur | Acclaimed Bicycle Company |
| `City` | Texte |  | Ville | Seattle |
| `State-Province` | Texte |  | État ou province | Georgia |
| `Country-Region` | Texte |  | Pays | Australia, Canada, France, Germany, United Kingdom, United States |
| `Postal Code` | Texte |  | Code postal (texte : certains sont alphanumériques) | 30253 |

### Dim_SalesTerritory

Territoires de vente. 1 ligne = 1 région.

| Colonne | Type | Clé / origine | Description | Exemple ou valeurs |
|---|---|---|---|---|
| `SalesTerritoryKey` | Entier | PK | Clé technique | 1 – 11 |
| `Region` | Texte |  | Région | Northwest, France, Canada… |
| `Country` | Texte |  | Pays | United States, France… |
| `Group` | Texte |  | Groupe géographique | North America, Europe, Pacific, Corporate HQ |

### Dim_Date

Calendrier fiscal, du 01/07/2017 au 30/06/2021. 1 ligne = 1 jour.

| Colonne | Type | Clé / origine | Description | Exemple ou valeurs |
|---|---|---|---|---|
| `DateKey` | Entier | PK | Clé de date (AAAAMMJJ) | 20190701 |
| `Date` | Date |  | Date | 2019-07-01 |
| `Fiscal Year` | Texte |  | Année fiscale, du 1er juillet au 30 juin | FY2018 – FY2021 |
| `Fiscal Quarter` | Texte |  | Trimestre fiscal | FY2020 Q1 |
| `Month` | Texte |  | Mois | 2019 Jul |
| `Full Date` | Texte |  | Date en texte | 2019 Jul, 01 |
| `MonthKey` | Entier |  | Clé de tri du mois (AAAAMM) | 201907 |
| `Fiscal Month Number` | Calculé | DAX | Rang du mois fiscal (juillet = 1) | 1 – 12 |
| `Fiscal Quarter Number` | Calculé | DAX | Rang du trimestre fiscal | 1 – 4 |
| `Month Name` | Calculé | DAX | Nom court du mois | Jul |
| `Fiscal Month Order` | Calculé | DAX | Ordre de tri de `Month Name` | 1 – 12 |

## Relations

Toutes les relations sont de type plusieurs-à-un, avec un filtrage de la dimension vers la table de faits.

| Depuis `Fact_Sales` | Vers | État |
|---|---|---|
| `ProductKey` | `Dim_Product[ProductKey]` | Active |
| `CustomerKey` | `Dim_Customer[CustomerKey]` | Active |
| `ResellerKey` | `Dim_Reseller[ResellerKey]` | Active |
| `SalesTerritoryKey` | `Dim_SalesTerritory[SalesTerritoryKey]` | Active |
| `OrderDateKey` | `Dim_Date[DateKey]` | Active |
| `DueDateKey` | `Dim_Date[DateKey]` | Inactive |
| `ShipDateKey` | `Dim_Date[DateKey]` | Inactive |

Les deux relations inactives sont activées dans les mesures par `USERELATIONSHIP`.

### Hiérarchies

- `Hiérarchie Fiscale` : Fiscal Year → Fiscal Quarter → Month → Date
- `Hiérarchie Produit` : Category → Subcategory → Model → Product
- `Hiérarchie Territoire` : Group → Country → Region

## Qualité des données

Sept requêtes Power Query (groupe « Controles qualite », non chargées dans le modèle) vérifient les données.

| Requête | Vérification | Résultat | Décision |
|---|---|---|---|
| `Controle_Doublons_Cles` | Unicité des clés | 0 doublon sur les 7 clés primaires | Aucune action |
| `Controle_Doublons_Metier` | Lignes identiques hors clé | 9 paires, dans des commandes différentes | Conservées : vrais achats répétés |
| `Controle_Coherence_Montants` | Recalcul des montants, marges négatives | 0 écart sur quantité, prix et coût ; 21 829 lignes à perte (18 %) | Conservées, puis analysées |
| `Controle_Remises_Reelles` | Remises absentes du % saisi | 3 282 lignes, toutes Reseller (≈ 527 508 $) | Colonne `Real Discount %` ajoutée |
| `Controle_Chronologie` | Ordre des dates, retards | 0 incohérence, 0 retard | Aucune action |
| `Controle_ShipDate_Manquantes` | Dates d'expédition vides | 2 113 lignes, 513 commandes, du 09 au 15/06/2020 | Statut « Non expédiée » |
| `Controle_Couverture_Fiscale` | Années complètes | FY2018 et FY2019 complètes, FY2020 partielle, FY2021 sans vente | À prendre en compte dans les comparaisons |

### Le membre `-1`

Une vente Internet n'a pas de revendeur (`ResellerKey = -1`, 60 398 lignes) et une vente Reseller n'a pas de client particulier (`CustomerKey = -1`, 60 855 lignes). Ces clés pointent vers une ligne `[Not Applicable]` de la dimension : ce ne sont pas des erreurs, et aucune vente n'est orpheline.
