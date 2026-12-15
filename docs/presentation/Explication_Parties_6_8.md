# Explication des parties VI et VIII – Projet BI X_Sales

Ce document explique ce qui a été fait dans Power BI pour les parties VI (géographie) et VIII (logistique) :
- **où** trouver chaque visuel ;
- **comment** il est construit : champs et mesures DAX ;
- **ce qu'il faut répondre** à chaque question.

> Fichier à ouvrir : `powerbi/Sales_Analytics.pbip`.
> - Si un bandeau jaune « calculated columns need to be refreshed » apparaît, cliquer sur **Refresh now**.
> - Les mêmes analyses sont reprises dans les tableaux de bord de la partie IX (Dashboard 3 et 5).

| Partie | Page Power BI | Questions | Visuels |
|---|---|---|---|
| VI – Géographie | **Page 3 - Géographie** | Q63 à Q71 | 9 visuels |
| VIII – Logistique | **Page 4 - Logistique** | Q83 à Q91 | 9 visuels |

---

## Partie VI – Analyse géographique (Page 3 - Géographie)

### Principe
Toute l'analyse géographique utilise la table **`Dim_SalesTerritory`** (Group → Country → Region), et non les villes de `Dim_Customer` ou `Dim_Reseller`. Raisons :
- c'est le **territoire commercial** auquel la vente est rattachée ;
- c'est la seule géographie commune aux deux canaux, Internet et Reseller.

Pour que la carte fonctionne, la colonne `Country` a reçu la **catégorie de données « Pays/Région »** (Data category = Country). Power BI sait ainsi qu'il s'agit de pays et les place sur la carte.

### Mesure ajoutée pour cette partie
```
Couleur Croissance = IF([Croissance CA %] < 0, "#D64545", "#2E7D32")
```
Elle renvoie **rouge** si la croissance est négative, sinon **vert**. Elle sert de couleur de police dans la matrice Q68 : mise en forme conditionnelle → Couleur de police → « Valeur du champ ».

Les autres mesures utilisées (`CA`, `Marge Brute`, `Taux Marge`, `Croissance CA %`) viennent de la partie III.

### Les 9 visuels
| Question | Visuel | Construction |
|---|---|---|
| Q63 – Pays au plus fort CA | Barres horizontales | Axe : Country ; Valeur : CA (tri décroissant) |
| Q64 – Meilleurs territoires | Matrice | Lignes : Region ; Valeurs : CA, Marge Brute, Taux Marge, Croissance CA % |
| Q65 – Répartition par groupe | Anneau | Légende : Group ; Valeur : CA |
| Q66 – Meilleur taux de marge | Barres horizontales | Axe : Country ; Valeur : Taux Marge |
| Q67 – Évolution par pays | Courbes | Axe : Fiscal Year ; Légende : Country ; Valeur : CA. Filtre : FY2018 à FY2020 |
| Q68 – Territoires en baisse | Matrice | Lignes : Region ; Colonnes : Fiscal Year ; Valeur : Croissance CA %, en rouge si négative. Filtre : FY2019 et FY2020 |
| Q69 – Pays × catégorie | Matrice | Lignes : Country ; Colonnes : Category ; Valeur : CA |
| Q70 – Canaux par territoire | Barres empilées | Axe : Region ; Légende : Channel ; Valeur : CA |
| Q71 – Carte interactive | Carte (Map) | Emplacement : Country ; Taille des bulles : CA |

**Pourquoi filtrer les années ?**
- **FY2021 ne contient aucune vente.** Sans filtre, toutes les courbes chutent à zéro à la fin.
- **Q68** compare chaque année à la précédente. FY2018 n'a pas d'année précédente, donc on affiche seulement FY2019 et FY2020.

### Réponses à donner
- **Q63 :** les **États-Unis** sont de loin le premier pays en CA, devant le Canada, l'Australie, le Royaume-Uni, la France et l'Allemagne.
- **Q64 :** le meilleur territoire est le **Southwest** (environ **24,2 M$**), suivi du Canada et du Northwest (environ 16 M$ chacun).
- **Q65 :** l'**Amérique du Nord** représente la grande majorité du CA, devant l'Europe et le Pacifique.
- **Q66 :** le classement est presque inversé. L'**Australie** a le meilleur taux de marge (environ **33 %**), puis l'Allemagne et le Royaume-Uni. Le Canada a le plus faible.
  - *Explication :* ces pays vendent surtout par **Internet**, le canal le plus rentable. Les États-Unis et le Canada vendent surtout par les **revendeurs**, avec une marge presque nulle.
- **Q67 :** les ventes augmentent dans tous les pays de FY2018 à FY2020. Attention, FY2020 s'arrête au 15/06/2020.
- **Q68 :** lire la matrice. Les cellules **en rouge** sont les territoires et années en baisse. *(À vérifier sur le visuel avant la présentation.)*
- **Q69 :** les **vélos (Bikes)** sont la première catégorie dans tous les pays.
- **Q70 :** en Amérique du Nord, le CA vient surtout des **revendeurs**. En Europe et en Australie, la part d'**Internet** est plus forte. Cela rejoint la Q66.
- **Q71 :** la carte résume tout : la taille de chaque bulle est proportionnelle au CA du pays. *La carte a besoin d'une connexion internet pour afficher son fond.*

---

## Partie VIII – Analyse logistique (Page 4 - Logistique)

### Principe
Les colonnes logistiques ont été préparées dans **Power Query** (partie I), dans `Fact_Sales` :
- `OrderDate`, `DueDate`, `ShipDate` : de vraies dates construites à partir des clés `AAAAMMJJ` ;
- `Ship Lead Days` : délai en jours, ShipDate − OrderDate ;
- `Shipping Status` : « Expédiée » ou « Non expédiée » ;
- `Shipped Late` : vrai si ShipDate > DueDate.

### Mesures utilisées
```
Délai Expédition Moyen = AVERAGE(Fact_Sales[Ship Lead Days])
Nb Lignes Expédiées    = CALCULATE(COUNTROWS(Fact_Sales), NOT ISBLANK(Fact_Sales[ShipDate]))
% Respect Échéance     = DIVIDE(lignes expédiées et non en retard, [Nb Lignes Expédiées])
```
**`% Commandes avec ligne non expédiée`** compte les commandes (`Sales Order`) dont **au moins une ligne** n'a pas de ShipDate, puis divise par le nombre total de commandes.

### Les 9 visuels
| Question | Visuel | Construction |
|---|---|---|
| Q83 – Délai moyen | Carte KPI | Délai Expédition Moyen |
| Q84 – Distribution des délais | Histogramme | Axe : Ship Lead Days ; Valeur : Nb Lignes Expédiées |
| Q85 – Dates manquantes | Carte KPI + anneau | % Commandes avec ligne non expédiée ; anneau Shipping Status × Nb Lignes |
| Q86 – Respect des échéances | Carte KPI | % Respect Échéance |
| Q87 – Par territoire | Barres | Axe : Region ; Valeur : Délai Expédition Moyen |
| Q88 – Par canal | Colonnes | Axe : Channel ; Valeur : Délai Expédition Moyen |
| Q89 – Par catégorie | Colonnes | Axe : Category ; Valeur : Délai Expédition Moyen |
| Q90 – Dans le temps | Courbe | Axe : Month ; Valeur : Délai Expédition Moyen |

### Réponses à donner
- **Q83 :** le délai moyen entre commande et expédition est de **7 jours**.
- **Q84 :** l'histogramme n'a qu'**une seule barre** : **toutes** les lignes sont expédiées exactement à J+7.
- **Q85 :**
  - **1,63 %** des commandes ont au moins une ligne sans date d'expédition, soit **2 113 lignes**, **513 commandes** et environ **1,28 M$** de CA ;
  - ce sont **les commandes des 9 au 15 juin 2020**, les derniers jours des données, pas encore expédiées à la date d'extraction ;
  - ce n'est pas une erreur de saisie.
- **Q86 :** **100 %** des lignes expédiées l'ont été avant l'échéance : l'échéance est toujours à J+10 et l'expédition toujours à J+7.
- **Q87 à Q90 :** tous les graphiques sont **plats**, à 7 jours partout, quel que soit le territoire, le canal, la catégorie ou le mois.

> **Important – si on vous demande « pourquoi les graphes ne bougent pas avec les filtres ? »**
> Ce n'est pas un bug, c'est un **résultat**. Le délai vaut 7 jours sur **toutes** les lignes, donc la moyenne vaut 7 quel que soit le filtre. Un délai parfaitement constant montre que les dates d'expédition sont **calculées automatiquement** (date de commande + 7), et non enregistrées au moment réel de l'envoi. Le contrôle `Controle_Chronologie` de la partie I le prouve : 0 ligne avec un délai différent de 7 jours, 0 échéance différente de 10 jours.

- **Q91 – Recommandations :**
  1. enregistrer la **date réelle** d'expédition, au moment de l'envoi ;
  2. rendre la saisie de la date d'expédition **obligatoire** ;
  3. mettre en place des **contrôles de cohérence** automatiques, comme les requêtes de contrôle de la partie I ;
  4. créer des **alertes** pour les commandes proches de leur échéance et toujours non expédiées.

  Avec de vraies dates, les graphiques Q87–Q90 deviendraient utiles pour repérer les territoires ou catégories lents.

---

## Résumé en 2 phrases
1. **Géographie :** les États-Unis et l'Amérique du Nord font le volume, mais les pays orientés Internet (Australie, Europe) ont les meilleures marges.
2. **Logistique :** le délai est toujours de 7 jours et les échéances sont toujours respectées. Cela révèle des dates d'expédition générées automatiquement : la recommandation principale est d'enregistrer les vraies dates.
