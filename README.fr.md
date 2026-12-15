# Analyse des ventes avec Power BI

[English version](README.md)

Un projet Power BI qui transforme trois ans de ventes de vélos en cinq tableaux de bord d'aide à la décision. Il couvre toute la chaîne : préparation des données, schéma en étoile, mesures DAX, analyses métier et restitution.

Projet académique de Business Intelligence, ENSA Al Hoceima.

![Tableau de bord Executive, filtré sur FY2020](docs/images/dashboard-executive.png)

## Résultats clés

| Toutes années (juillet 2017 – juin 2020) | Valeur |
|---|---:|
| Chiffre d'affaires | 109,81 M$ |
| Marge brute | 12,55 M$ (11,43 %) |
| Commandes | 31 455 |
| Lignes de commande | 121 253 |

- **Les revendeurs font le chiffre, Internet fait la marge.** Les revendeurs réalisent 73 % du CA avec 0,58 % de marge ; Internet en réalise 27 % avec 41 % de marge.
- **Le CA a plus que doublé en deux ans**, de 23,9 M$ en FY2018 à 51,9 M$ en FY2020, mais le taux de marge est passé de 12,7 % à 11,2 %.
- **Les vélos font 86 % du CA.** Les accessoires n'en font que 1,2 %, mais avec une marge proche de 50 %.
- **33 produits sont vendus à perte au total**, soit environ 648 K$ de marge perdue.

## Tableaux de bord

| Tableau de bord | Public | Contenu |
|---|---|---|
| Executive | Direction générale | CA, marge, croissance, canaux, zones |
| Product & Profitability | Responsables produits | Catégories, meilleurs produits, produits à perte, Pareto |
| Geographic | Responsables régionaux | Carte des ventes, pays, territoires, marge par pays |
| Customer & Reseller | Commercial et marketing | Segments, clients nouveaux et récurrents, meilleurs revendeurs |
| Logistics | Responsables logistiques | Délais, échéances, dates d'expédition manquantes |

![Tableau de bord Logistics, filtré sur FY2020](docs/images/dashboard-logistics.png)

Le rapport contient aussi les pages d'analyse détaillée sur lesquelles s'appuient les tableaux de bord.

## Modèle de données

Un schéma en étoile avec une table de faits et cinq dimensions. `Dim_Date` a trois relations avec la table de faits ; seule la date de commande est active.

```mermaid
erDiagram
    Dim_Product ||--o{ Fact_Sales : ProductKey
    Dim_Customer ||--o{ Fact_Sales : CustomerKey
    Dim_Reseller ||--o{ Fact_Sales : ResellerKey
    Dim_SalesTerritory ||--o{ Fact_Sales : SalesTerritoryKey
    Dim_Date ||--o{ Fact_Sales : "OrderDateKey (active), DueDateKey, ShipDateKey"
```

Chaque table, colonne et contrôle de qualité est décrit dans le [catalogue de données](docs/fr/data-catalog.md). Les 37 mesures et leurs formules sont dans [Mesures DAX](docs/fr/measures.md).

## Démarrage

Il faut Windows et [Power BI Desktop](https://www.microsoft.com/power-platform/products/power-bi/desktop), version d'avril 2026 ou plus récente.

1. Cloner le dépôt :

   ```bash
   git clone https://github.com/Khalilozich123/Projet-BI.git
   ```

2. Ouvrir `powerbi/Sales_Analytics.pbip`. Le rapport s'ouvre avec ses données déjà chargées.
3. Seulement pour actualiser les données : aller dans **Accueil → Transformer les données → Paramètres de la source de données → Changer la source** et choisir votre copie de `data/raw/X_Sales.xlsx`. Le chemin enregistré dans le projet est celui du poste d'un membre de l'équipe.

Les tableaux de bord s'ouvrent filtrés sur FY2020. Mettre **Fiscal Year** sur **All** pour retrouver les totaux ci-dessus.

## Organisation du dépôt

```text
├── data/raw/              Fichier source (X_Sales.xlsx)
├── powerbi/
│   ├── Sales_Analytics.pbip           Projet à ouvrir
│   ├── Sales_Analytics.Report/        Pages et visuels
│   ├── Sales_Analytics.SemanticModel/ Tables, relations, mesures
│   └── archive/                       Versions précédentes (.pbix)
└── docs/
    ├── en/, fr/           Catalogue de données et mesures DAX
    ├── project/           Cahier des charges et plan de réalisation
    ├── report/            Rapport écrit
    ├── presentation/      Script de présentation et explications
    └── images/            Captures d'écran
```

## Documentation

- [Catalogue de données](docs/fr/data-catalog.md)
- [Mesures DAX et limites connues](docs/fr/measures.md)
- [Contribuer](CONTRIBUTING.md#français)
- [Historique des versions](CHANGELOG.md) (en anglais)
- [Cahier des charges](docs/project/Cahier_des_charges.pdf)
- [Rapport écrit](docs/report/Rapport_Projet_BI.pdf)

## Équipe

- Khalil Hamimid ([Khalilozich123](https://github.com/Khalilozich123))
- [meryemzr01](https://github.com/meryemzr01)
- [ily25-11](https://github.com/ily25-11)
