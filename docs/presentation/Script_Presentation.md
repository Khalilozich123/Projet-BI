# Script de présentation – Projet BI Power BI (X_Sales)

> **Comment utiliser ce script**
> - Le texte en *italique* indique ce qu'il faut **montrer** (slide ou page Power BI).
> - Le texte normal est ce qu'il faut **dire** : il est écrit à l'oral, tu peux le lire ou le reformuler.
> - Les chiffres viennent du rapport et des tableaux de bord. Ceux marqués **[à vérifier]** sont à relire sur le visuel avant de présenter.
> - Durée totale visée : environ 20 minutes (le temps de chaque partie est indiqué).

---

## 0. Introduction (1 min)

*Slide de titre.*

Bonjour à tous. Nous allons vous présenter notre projet de Business Intelligence réalisé avec Power BI.

L'objectif était de partir d'un fichier Excel brut, `X_Sales.xlsx`, qui contient les ventes d'une entreprise de vente de vélos et d'accessoires, et d'arriver à des tableaux de bord qui aident la direction à prendre des décisions.

Le jeu de données contient sept tables : les ventes, les commandes, les produits, les clients, les revendeurs, les territoires et le calendrier. Au total, plus de 121 000 lignes de ventes, pour un chiffre d'affaires d'environ **109,8 millions de dollars**, sur trois années fiscales.

*Slide du plan.*

Notre présentation suit les neuf parties du projet :
1. la préparation des données avec Power Query ;
2. la modélisation en étoile ;
3. les indicateurs en DAX ;
4. puis cinq analyses métier : commerciale et financière, produits, géographie, clients et revendeurs, logistique ;
5. et enfin les tableaux de bord décisionnels.

---

## Partie I – Préparation des données (ETL avec Power Query) (3 min)

### Q1–Q2 : Importation et rôle des tables

*Slide « Les 7 tables » (tableau récapitulatif).*

Nous avons importé les sept tables Excel dans Power Query, puis nous les avons renommées selon leur rôle : `Fact_Sales` pour les ventes, et `Dim_` pour les dimensions.

La table centrale, `Fact_Sales`, contient **121 253 lignes**. Sa granularité est **une ligne de commande** : un produit dans une commande.

Les autres tables décrivent le contexte de la vente : quel produit, quel client ou quel revendeur, quel territoire et quelle date.

### Q3 : Dictionnaire des données

Nous avons documenté chaque colonne dans un dictionnaire des données : son nom, son type, sa description et un exemple. Cela permet à n'importe qui de comprendre le jeu de données sans ouvrir Excel.

### Q4 : Profilage de la qualité

*Slide « Profilage de la qualité ».*

Pour contrôler la qualité, nous avons activé les trois outils de profilage de Power Query : la qualité, la distribution et le profil des colonnes.

Un point important : par défaut, Power Query n'analyse que les **1 000 premières lignes**. Nous avons choisi d'analyser **tout le jeu de données**. Sinon, un problème situé plus loin dans la table, comme des dates d'expédition vides en fin de période, serait resté invisible.

Résultat du profilage :
- aucune erreur dans aucune colonne ;
- toutes les clés primaires sont uniques ;
- la seule colonne avec des vides est la date d'expédition, avec **2 113 lignes**.

### Q5 : Types de données

Nous avons corrigé les types : les clés en nombres entiers, les montants en décimaux, les dates en type Date, et les codes postaux en texte. Les codes postaux canadiens contiennent des lettres, donc un type numérique aurait provoqué des erreurs.

### Q6 : Valeurs manquantes et non applicables

Nous avons distingué deux cas :
- une **valeur manquante**, qui devrait exister ;
- une **valeur non applicable**, qui ne peut pas exister.

Par exemple, une vente Internet n'a pas de revendeur. Sa clé revendeur vaut donc -1, ce qui renvoie à une ligne « [Not Applicable] ». Ce n'est pas une erreur.

Notre règle a été de **ne supprimer aucune ligne**. Toutes ces lignes représentent du chiffre d'affaires réel. Les supprimer aurait faussé le total des ventes.

### Q7 : Doublons

*Slide « Doublons et cohérence ».*

Nous avons vérifié les doublons de deux façons.

D'abord sur les clés : **0 doublon** sur les sept clés primaires.

Ensuite sur le contenu : nous avons trouvé 9 paires de ventes identiques, mais dans des commandes différentes. Ce sont des achats répétés, donc nous les avons conservées.

Nous avons aussi trouvé des noms de clients identiques avec des identifiants différents : ce sont des homonymes. Et des produits présents plusieurs fois : c'est l'historique des prix.

Notre conclusion : un doublon se juge sur la clé et sur le sens métier, pas sur la ressemblance des valeurs.

### Q8 : Cohérence des montants

Nous avons recalculé chaque montant ligne par ligne : quantité × prix, quantité × coût, et montant après remise.

Tout est cohérent, sauf **3 282 lignes**, toutes dans le canal Reseller. Leur montant facturé contient une remise, mais la colonne « remise » de la source vaut toujours zéro : la remise n'a simplement pas été saisie.

Nous avons donc ajouté une colonne **Real Discount %** qui recalcule la vraie remise à partir des montants.

### Q9 : Cohérence des dates

Nous avons transformé les clés de date, par exemple `20170702`, en vraies dates. Puis nous avons créé trois colonnes pour la logistique : le délai d'expédition, le statut (expédiée ou non) et le retard.

Résultats :
- aucune incohérence chronologique ;
- l'expédition a toujours lieu à J+7 et l'échéance à J+10 ;
- les 2 113 lignes sans date d'expédition sont toutes des commandes des 7 derniers jours (du 9 au 15 juin 2020). Elles n'étaient tout simplement pas encore expédiées.

Nous avons aussi noté que FY2018 et FY2019 sont des années complètes, que FY2020 s'arrête au 15 juin 2020, et que FY2021 ne contient aucune vente.

### Q10 : Documentation

Chaque étape Power Query porte un nom explicite en français, et un tableau du rapport justifie chaque transformation.

**Transition :** Les données sont maintenant propres et fiables. Passons à leur organisation dans un modèle.

---

## Partie II – Modélisation décisionnelle (2 min 30)

*Montrer la vue Modèle dans Power BI.*

### Q11–Q12 : Processus métier, faits et dimensions

Le jeu de données décrit un seul processus métier : **la vente**, avec deux canaux. Internet, où un client particulier achète, et Reseller, où un revendeur achète.

Les deux canaux ont les mêmes mesures et la même granularité. Une seule table de faits suffit donc, et le canal devient un simple attribut d'analyse.

La table de faits est `Fact_Sales`. Les dimensions sont le produit, le client, le revendeur, le territoire et la date.

### Q13–Q14 : Clés et intégrité référentielle

Chaque dimension a une clé primaire, et la table de faits contient les clés étrangères correspondantes.

Nous avons vérifié l'intégrité référentielle avec une requête DAX : **0 clé orpheline**. Chaque vente est bien rattachée à un produit, un client ou revendeur, un territoire et une date.

### Q15–Q16 : Schéma en étoile et relations

Le modèle est un **schéma en étoile** : la table de faits au centre, les dimensions autour. Toutes les relations sont de type **un-à-plusieurs**, avec un **filtrage unique**, de la dimension vers les faits.

### Q17–Q18 : La dimension Date

La table Date est **marquée comme table de dates**. C'est indispensable pour les calculs d'année précédente et de cumul annuel.

L'année fiscale commence en **juillet**. Nous avons donc ajouté un numéro de mois fiscal pour que les mois s'affichent dans le bon ordre, et créé la hiérarchie **Année fiscale → Trimestre → Mois → Date**.

La table de ventes contient trois dates : commande, échéance et expédition. La relation avec la date de commande est **active**. Les deux autres sont **inactives** et activées à la demande dans une mesure, avec la fonction `USERELATIONSHIP`. C'est ce qu'on appelle une dimension à rôles multiples.

### Q19–Q20 : Hiérarchies et justification

Nous avons créé deux autres hiérarchies :
- **Catégorie → Sous-catégorie → Modèle → Produit** ;
- **Groupe → Pays → Région**.

Pourquoi ce modèle ?
- Il est simple : les mesures DAX restent courtes.
- Il est fiable : un seul chemin entre deux tables, donc aucun résultat ambigu.
- Il est performant : le moteur de Power BI compresse très bien ce type de modèle.

**Transition :** Avec ce modèle, nous pouvons maintenant calculer nos indicateurs.

---

## Partie III – Indicateurs DAX (2 min)

*Montrer la table `_Mesures` dans le volet Données.*

Toutes les mesures sont regroupées dans une table dédiée, `_Mesures`, pour les retrouver facilement.

Nous les avons construites en couches : d'abord les mesures de base, puis des mesures qui réutilisent les premières.

**Mesures de base :**
- **CA** : la somme du montant des ventes, soit environ **109,8 M$** ;
- **Coût** : la somme du coût des produits ;
- **Marge brute** = CA − Coût, soit **12,55 M$** ;
- **Taux de marge** = Marge / CA, soit **11,43 %** ;
- **Quantité**, **Nombre de commandes** (environ **31 000**) et **Nombre de lignes**.

**Mesures de moyenne :**
- **Panier moyen** = CA / nombre de commandes, environ **3 490 $** ;
- **Prix moyen pondéré** = CA / quantité ;
- **Clients actifs** et **Revendeurs actifs**, en excluant la clé -1.

**Mesures temporelles :**
- **CA N-1**, avec `SAMEPERIODLASTYEAR` ;
- **Croissance du CA** = (CA − CA N-1) / CA N-1 ;
- **CA cumulé de l'année fiscale**, avec `TOTALYTD` et une fin d'année au 30 juin.

**Mesures logistiques :**
- **Délai moyen d'expédition** ;
- **% de commandes avec au moins une ligne non expédiée** ;
- **% de lignes expédiées avant l'échéance**.

Pour chaque indicateur, nous avons vérifié le résultat. Par exemple, le CA total dans Power BI est bien égal à la somme de la colonne dans Excel.

**Transition :** Ces indicateurs servent maintenant à répondre aux questions métier.

---

## Partie IV – Performance commerciale et financière (2 min)

*Montrer la page d'analyse Partie IV ou le Dashboard 1 – Executive.*

**Évolution du chiffre d'affaires.** Le CA augmente fortement chaque année :
- environ **23,9 M$** en FY2018 ;
- **34,1 M$** en FY2019, soit environ **+43 %** ;
- **51,9 M$** en FY2020, soit environ **+52 %**.

Attention : FY2020 s'arrête au 15 juin, donc sa croissance réelle est même un peu sous-estimée.

**Saisonnalité.** La matrice mois × année montre les mois les plus forts : **[à vérifier sur le visuel]**.

**Marge.** Le taux de marge global est de **11,43 %**. Le graphique CA / coût montre que le coût suit le CA de près : la marge est faible en proportion.

**Canaux.** C'est le point le plus important de cette partie :
- le canal **Reseller** fait environ **73 %** du CA (80,5 M$), mais avec une marge quasi nulle, environ **0,6 %** ;
- le canal **Internet** ne fait que **27 %** du CA (29,4 M$), mais avec une marge d'environ **41 %**.

Autrement dit, les revendeurs font le volume, et Internet fait la rentabilité.

**Panier moyen.** Il est beaucoup plus élevé chez les revendeurs, environ 21 000 $, que chez les clients Internet, environ 1 060 $ : les revendeurs achètent en gros.

---

## Partie V – Produits et rentabilité (2 min)

*Montrer le Dashboard 2 – Product & Profitability.*

**Catégories.** Le treemap montre que les **vélos (Bikes)** représentent la très grande majorité du CA. Les accessoires et les vêtements pèsent peu.

**Top produits.** Le Top 10 par CA est dominé par les modèles **Mountain-200**.

**Coûts et marges.** Le graphique par catégorie compare le coût et la marge. Pour les vélos, le coût représente presque tout le CA.

**Produits non rentables.** Le tableau filtré sur une marge négative montre les produits vendus à perte, par exemple certains modèles **Touring-1000** et **Road-650**. Cela rejoint la Partie I, où nous avions trouvé environ **18 % de lignes vendues à perte**, surtout dans le canal Reseller à cause des remises.

**Analyse de Pareto.** La courbe du CA cumulé montre qu'un petit nombre de produits fait l'essentiel du chiffre d'affaires. Nous avons créé pour cela une mesure **CA Cumulé %**.

**Prix vs coût.** Le nuage de points place chaque produit selon son prix moyen et son coût moyen. Les produits loin au-dessus de la diagonale sont les plus rentables.

**Recommandation.** Mettre en avant les produits à fort volume **et** à bonne marge, et revoir le prix ou les remises des produits vendus à perte.

---

## Partie VI – Analyse géographique (2 min)

*Montrer la Page 3 – Géographie ou le Dashboard 3 – Geographic.*

**Pays (Q63).** Les **États-Unis** sont de loin le premier pays en CA, devant le Canada, l'Australie, le Royaume-Uni, la France et l'Allemagne.

**Territoires (Q64).** Le meilleur territoire est le **Southwest** (environ **24,2 M$**), puis le Canada et le Northwest (environ **16 M$** chacun).

**Groupes (Q65).** L'**Amérique du Nord** domine largement, devant l'Europe et le Pacifique.

**Taux de marge (Q66).** Le classement est presque inversé : l'**Australie** a le meilleur taux de marge (environ **33 %**), suivie de l'Allemagne et du Royaume-Uni. Le **Canada** a le plus faible.

L'explication : ces pays vendent surtout par Internet, le canal le plus rentable. Les États-Unis et le Canada vendent surtout par les revendeurs.

**Évolution (Q67).** Les ventes augmentent dans tous les pays de FY2018 à FY2020.

**Baisses (Q68).** La matrice de croissance colore en rouge les territoires en baisse : **[à vérifier sur le visuel]**.

**Catégories par pays (Q69).** Les vélos sont la première catégorie dans tous les pays.

**Canaux par territoire (Q70).** En Amérique du Nord, le CA vient surtout des revendeurs. En Europe et en Australie, la part d'Internet est plus forte.

**Carte (Q71).** La carte interactive résume tout cela : la taille des bulles est proportionnelle au CA.

---

## Partie VII – Clients et revendeurs (2 min)

*Montrer la page Customer & Reseller Analysis ou le Dashboard 4.*

**Top clients (Q72–Q73).** Nous avons classé les dix meilleurs clients, par CA et par nombre de commandes.

**Pareto clients (Q74).** Les **20 % meilleurs clients Internet** font environ **66 %** du CA Internet. Une petite partie de la clientèle porte donc l'essentiel des ventes.

**Segmentation (Q75).** Nous avons créé une segmentation simplifiée, à partir du nombre de commandes et du CA de chaque client :
- **Champion fidèle** : plus de 2 commandes et un CA élevé ;
- **Fidèle à développer** : plus de 2 commandes ;
- **Forte valeur à fidéliser** : un CA élevé ;
- **Achat occasionnel** : tous les autres.

La grande majorité des clients, environ **72 %**, sont des acheteurs occasionnels **[à vérifier]**.

**Nouveaux vs récurrents (Q76–Q77).** Le graphique de fidélisation montre l'évolution des nouveaux clients et des clients récurrents par année. Il y a environ **18 000 clients actifs** au total.

**Revendeurs (Q78–Q80).** Il y a **635 revendeurs actifs**. Par type :
- les **Warehouse** (entrepôts) font le plus gros CA, environ 38,7 M$, avec une marge légèrement négative ;
- les **Value Added Resellers** suivent avec environ 35 M$ ;
- les **Specialty Bike Shops** pèsent moins, environ 6,8 M$.

**Comparaison des canaux (Q81).** Le tableau compare Internet et Reseller : CA, quantité, taux de marge et panier moyen. Il confirme la Partie IV : le volume chez les revendeurs, la marge sur Internet.

**Synthèse (Q82).** Les segments à potentiel sont :
- les clients « Forte valeur » qui n'achètent qu'une fois, à faire revenir ;
- les « Fidèles à développer », à faire monter en panier.

---

## Partie VIII – Logistique (1 min 30)

*Montrer la Page 4 – Logistique ou le Dashboard 5 – Logistics.*

**Délai moyen (Q83).** Le délai moyen entre la commande et l'expédition est de **7 jours**.

**Distribution (Q84).** L'histogramme n'a qu'**une seule barre** : toutes les lignes sont expédiées exactement à J+7.

**Dates manquantes (Q85).** **1,63 %** des commandes ont au moins une ligne sans date d'expédition, ce qui représente environ **1,28 M$** de CA. Ce sont les commandes des 7 derniers jours, pas encore expédiées.

**Respect des échéances (Q86).** **100 %** des lignes expédiées l'ont été avant l'échéance, puisque l'échéance est à J+10 et l'expédition à J+7.

**Par territoire, canal, catégorie et dans le temps (Q87–Q90).** Tous les graphiques sont plats : le délai ne varie selon aucun critère.

Ce n'est pas un bug, c'est un résultat. Un délai parfaitement constant indique que les dates d'expédition sont **calculées automatiquement**, et non enregistrées au moment réel de l'expédition.

**Recommandations (Q91) :**
1. enregistrer la **date réelle** d'expédition, saisie au moment de l'envoi ;
2. rendre cette saisie **obligatoire** ;
3. mettre en place des **contrôles de cohérence**, comme ceux de notre Partie I ;
4. créer des **alertes** pour les commandes proches de leur échéance et non expédiées.

---

## Partie IX – Tableaux de bord décisionnels (2 min + démo)

*Montrer le Dashboard 1 – Executive et faire une petite démo.*

Pour finir, nous avons regroupé nos analyses dans **cinq tableaux de bord**, chacun destiné à un public précis :

| Tableau de bord | Public | Contenu |
|---|---|---|
| **Executive** | Direction générale | KPI, évolution du CA, marge, croissance, canaux |
| **Product & Profitability** | Responsables produits | Catégories, Top 10, coûts et marges, produits non rentables, Pareto |
| **Geographic** | Responsables territoriaux | Carte, pays, territoires, rentabilité, évolution |
| **Customer & Reseller** | Direction commerciale | Segmentation, fidélisation, revendeurs, canaux, panier |
| **Logistics** | Responsables logistiques | Délais, distribution, échéances, dates manquantes, territoires |

Tous les tableaux de bord suivent la même structure :
- un **bandeau** avec le titre et des **boutons de navigation** entre les pages ;
- trois **filtres synchronisés** : année fiscale, canal et groupe géographique ;
- une ligne de **cartes KPI** ;
- six graphiques.

**Démo suggérée (30 secondes) :**
1. Sur Executive, choisir **FY2019** dans le filtre Année fiscale : les KPI changent, et la croissance s'affiche (environ +43 %).
2. Choisir le canal **Internet** : le taux de marge monte à environ 41 %.
3. Faire **Ctrl + clic** sur le bouton « Géographie » : on change de page, et les filtres restent appliqués.

---

## Conclusion (1 min)

Pour conclure, ce projet nous a permis de suivre toute la chaîne de la Business Intelligence :
- **préparer** des données brutes, en contrôlant leur qualité sans perdre d'information ;
- les **modéliser** dans un schéma en étoile fiable ;
- **calculer** des indicateurs avec DAX ;
- et les **présenter** dans des tableaux de bord adaptés à chaque décideur.

Les trois messages clés pour l'entreprise sont :
1. **Le CA progresse fortement**, de 24 à 52 M$ en trois ans.
2. **Les revendeurs font le volume, Internet fait la marge.** Il faut revoir la politique de remises des revendeurs.
3. **La qualité des données logistiques doit être améliorée.** Il faut enregistrer les vraies dates d'expédition.

Merci pour votre attention. Nous sommes prêts à répondre à vos questions.

---

## Annexe – Questions probables et réponses

**Pourquoi ne pas avoir supprimé les lignes avec des clés -1 ou sans date d'expédition ?**
Ce sont de vraies ventes. Les supprimer aurait fait baisser le CA et faussé toutes les analyses. Les clés -1 renvoient à une ligne « Not Applicable », et les dates vides correspondent à des commandes pas encore expédiées.

**Pourquoi un schéma en étoile plutôt qu'un modèle en flocon ?**
Il est plus simple et plus rapide. Les filtres n'ont qu'un seul chemin, et les mesures DAX restent courtes.

**Pourquoi des relations inactives pour les dates ?**
Power BI n'accepte qu'une seule relation active entre deux tables. On active les relations d'échéance et d'expédition à la demande, avec `USERELATIONSHIP`, sans dupliquer la table Date.

**Pourquoi le taux de marge Reseller est-il si faible ?**
À cause des remises accordées aux revendeurs, de 2 à 40 % sur 3 282 lignes, et de nombreuses ventes à perte, environ 18 % des lignes.

**Pourquoi la croissance affiche 0 % sans filtre ?**
La croissance compare une période à la même période de l'année précédente. Sans année sélectionnée, il n'y a pas de période de comparaison claire. Il faut choisir une année fiscale.

**Les données sont-elles réelles ?**
Non. Le délai constant de 7 jours et l'échéance à 10 jours montrent que ce sont des données synthétiques, de type AdventureWorks. Notre démarche reste valable pour des données réelles.
