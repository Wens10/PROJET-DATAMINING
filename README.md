# Groupe Valmont : du revenu à la règle

Projet de fin de module Datamining (B3, ECE Paris), sujet 9.

**Équipe** : Kadidiatou Ibrahima Bagayoko, Aristote Izamo, Anaelle Kamga, Elvis Thym, Wenceslas Bouity

## 1. Contexte

Le Groupe Valmont exploite 32 hôtels de 3 à 5 étoiles en France. La direction veut remplacer l'intuition de son revenue manager par des règles chiffrées : tarification, surréservation, conditions par type de séjour.

## 2. Données et décisions de nettoyage

Les deux fichiers fournis ont été audités dans `notebooks/00_analyse_exploratoire.ipynb`. Le fichier propre commun est `data/clean/valmont_clean.csv` : 800 réservations, 23 colonnes, aucune valeur manquante.

| Constat | Volume | Décision |
| --- | --- | --- |
| Lignes strictement identiques | 140 | Supprimées : le fichier passe de 940 à 800 réservations |
| Nombre de personnes manquant | 20 | Imputé par la médiane du segment déclaré (1 en affaires, 2 en loisir, 11 en groupe), avec une colonne indicatrice |
| Petit-déjeuner manquant | 20 | Modalité « inconnu », avec une colonne indicatrice |
| Séjours de 365 nuits | 3 | Saisie impossible : marqués, exclus des modèles, étudiés en question 9 |
| Prix de la nuit à 0 € | 3 | Tarif non commercial : marqués, exclus de la grille tarifaire, étudiés en question 9 |
| Délai de réservation de 0 jour | 4 | Réservations le jour même, plausibles : conservées |
| Nuitées cumulées inférieures aux nuits du séjour | 78 | 10 % des lignes, trop pour une erreur : la colonne décrit l'historique du client. Conservée |

**Unités vérifiées** : le prix ne varie ni avec le nombre de nuits ni avec la taille des groupes (corrélations de Spearman de −0,02). C'est donc un prix par nuit et par chambre. Les délais ont le même ordre de grandeur sur les quatre canaux (en jours) et les distances à la gare vont de 0,5 à 9,8 km. Aucune conversion n'a été nécessaire.

## 3. Réponses aux neuf questions

Pour chaque question : compréhension, méthode retenue, pourquoi celle-là, vérifications effectuées, résultat chiffré, décision et gain.

### Q1 : Ce qui distingue une réservation annulée d'une réservation honorée

- **Compréhension** : identifier les facteurs qui séparent une réservation annulée d'une réservation honorée afin d'arbitrer entre l'hypothèse du revenue manager (effet des canaux/plateformes) et celle des directeurs d'hôtel (effet de la clientèle loisir).
- **Méthode retenue** : filtrage des 6 anomalies (`flag_anomalie == 0`, soit 794 réservations analysées), calcul des taux d'annulation par variable, tests du khi-deux et V de Cramér sur les variables qualitatives, test de Mann-Whitney sur les variables quantitatives, tableau croisé `canal × segment_declare` et arbre de décision (`max_depth=3`) pour lire les seuils discriminants.
- **Pourquoi celle-là** : les tests d'association et de rang valident statistiquement l'effet réel de chaque variable sans hypothèse de normalité, tandis qu'un arbre de décision peu profond extrait des règles lisibles (facteurs et seuils) sans basculer dans la prédiction pure (traitée en Q5).
- **Vérifications effectuées** : contrôle du périmètre après exclusion des 6 lignes aberrantes (`prix_nul` et `sejour_365_nuits`), vérification des effectifs croisés `canal × segment_declare` et limitation de la profondeur de l'arbre (`max_depth=3`).
- **Résultat chiffré** :
  - **Canal** : aucune association significative avec l'annulation (khi-deux $p = 0,60$, $V = 0,05$) ; le revenue manager a tort.
  - **Segment déclaré** : association significative mais modérée ($V = 0,18$), portée par les segments `loisir` et `groupe` (jusqu'à 36,9 % d'annulation sur `OTA × loisir` contre 6,5 % sur `agence × affaires`) ; les directeurs d'hôtel ont donc en partie raison.
  - **Délai de réservation (`delai_reservation_j`)** : facteur principal identifié par Mann-Whitney (médiane de 52 jours pour les réservations annulées contre 22 jours pour les réservations honorées) et confirmé en tête de l'arbre de décision avec une première coupure sur le délai à **47 jours** et **120 jours**.
- **Décision** : abandonner le ciblage par canal de distribution et concentrer les conditions de sécurisation (acompte, confirmation ou politique d'annulation adaptée) sur les réservations anticipées au-delà de **47 jours** (et en priorité au-dessus de **120 jours**), en particulier sur les segments `loisir` et `groupe`.
- **Gain** : réduction ciblée des annulations tardives sur les dossiers réellement à risque sans freiner la conversion des réservations à court délai ni pénaliser les canaux fiables.
### Q2. Réserver tôt, est-ce un client sûr ?
**Compréhension.** Un « client sûr » est un client qui n'annule pas. On mesure le lien entre le délai de réservation et l'annulation, à segment égal : les clients affaires réservent tard et annulent peu, ce qui pourrait fausser la lecture. On travaille sur 794 réservations (les 6 erreurs de saisie du socle sont exclues).

**Méthode.** Taux d'annulation par quintile de délai et test du khi-deux. Test de Mann-Whitney, parce que le délai n'est pas normal. Régression logistique du délai seul, puis avec le segment, puis avec toutes les variables connues à la réservation : c'est le contrôle à segment égal.

**Vérifications.** Le plus petit effectif attendu du khi-deux est de 39,9, donc la condition est respectée. L'odds ratio du délai est stable dans les trois modèles (1,50, puis 1,42, puis 1,43), avec un intervalle de confiance de 1,24 à 1,65 dans le modèle complet. L'effet se voit aussi dans le seul segment loisir (8 %, puis 43 %).

**Résultat.** C'est l'inverse de l'intuition : 15 % d'annulation à 8 jours ou moins, 43 % au-delà de 73 jours (khi-deux p = 1e-8, Mann-Whitney p = 1e-10). Chaque mois de délai en plus multiplie les chances d'annuler par 1,4. Une fois le délai connu, le segment n'est plus significatif.

**Décision.** Acompte non remboursable de 30 % par défaut au-delà de 60 jours, et tarif flexible en dessous. Le délai devient une variable du modèle d'annulation (Q5) et de la surréservation (Q6).

**Gain.** Au-delà de 60 jours, 40 % des réservations sont annulées contre 21 % en dessous, soit environ 4 000 € de chiffre d'affaires perdu par mois sur l'échantillon. L'acompte en conserverait environ 1 200 € par mois, soit près de 14 500 € par an, sous une hypothèse prudente.

**Limites.** La date d'annulation est inconnue, alors que c'est l'annulation tardive qui coûte. Le seuil et le taux de l'acompte sont à valider avec le revenue manager.
### Q3. Un prix de nuitée défendable
### Q4. Les périodes où la grille se trompe
### Q5. Prédire l'annulation à la réservation

**Méthode.** Quatre modèles du cours (régression logistique, kNN, arbre de décision, forêt aléatoire) comparés en validation croisée stratifiée à 5 plis, mesurés par l'AUC et le score de Brier (la justesse est trompeuse : 74 % sans rien apprendre). Réglage du kNN et de l'arbre par validation croisée, puis test de parcimonie.

**Résultat.** Le délai de réservation seul prédit le mieux (AUC de 0,652, contre 0,609 à 0,633 pour les modèles à 16 variables). Chaque mois d'avance multiplie la cote d'annulation par 1,5. Probabilités bien calibrées hors échantillon (26,1 % prédit contre 26,1 % observé).

**Décision.** Un risque de 30 % correspond à 61 jours : au-delà de 60 jours avant l'arrivée, tarif avec acompte. Ce seuil rejoint ceux des questions 2 et 8.

**Gain.** Environ 14 300 € conservés sur l'échantillon, soit près de 1 200 € par mois, avec un acompte de 30 % sur les réservations alertées.

Détail : `notebooks/Q5.ipynb`. Probabilités exportées : `data/clean/proba_annulation.csv`.

### Q6. La règle de surréservation par hôtel

**Méthode.** Taux d'annulation de chaque hôtel issu du modèle de la question 5, puis règle par la loi binomiale : on retient le plus grand nombre de chambres vendues en plus tel que le risque de refuser au moins un client reste sous 20 % (un refus coûte 4 fois le prix de la nuit). Hypothèse prudente : 25 % des annulations sont tardives.

**Vérification clé.** Les écarts de taux bruts entre hôtels (de 7 % à 50 %) sont exactement ceux du hasard (écart-type de 0,087 observé contre 0,088 attendu) : surréserver sur les taux bruts reviendrait à parier sur du bruit.

**Résultat.** 317 chambres surréservables sur 6 003 (5,3 % de la capacité), de 2 à 22 chambres selon l'hôtel. La part d'annulations tardives pèse bien plus que le coût d'un refus : de 25 % à 100 % d'annulations tardives, la surréservation possible passe de 5 % à 31 %.

**Décision et gain.** Un plafond par hôtel (`data/clean/regle_surreservation.csv`). Sur une nuit complète, 286 des 389 chambres laissées vides sont récupérées, pour environ 10 clients refusés sur le groupe : gain net de 46 200 €. Première amélioration : enregistrer la date de chaque annulation.

Détail : `notebooks/Q6.ipynb`.

### Q7. Les vrais types de séjours
### Q8. Une politique par type de séjour
### Q9. Les réservations à bloquer
**Compréhension.** Il faut séparer les réservations impossibles (erreurs de saisie), à bloquer, des réservations rares mais réelles, à ne pas perdre. Le problème est non supervisé.

**Méthode.** Quatre règles métier : plus de 30 nuits, prix nul, prix à plus de 50 % de la médiane de sa catégorie et de sa saison, plus de 4 personnes hors groupe. Puis DBSCAN sur les variables standardisées (nuits, personnes, écart de prix, délai), avec les points de bruit (-1) comme atypiques. On choisit min_samples = 8, et eps = 1,0 au coude de la courbe des distances au 8e voisin.

**Vérifications.** R1 et R2 retrouvent exactement les 6 anomalies du socle. DBSCAN les classe aussi toutes les 6 en bruit, et le reste vrai pour eps entre 0,8 et 1,2. Les dossiers signalés par DBSCAN seul sont des réservations très anticipées, souvent des groupes, donc des clients réels.

**Résultat.** 6 dossiers à bloquer (0,5 par mois) et 25 à vérifier (2,1 par mois), soit 3,9 % des réservations.

**Décision.** Blocage automatique seulement pour plus de 30 nuits ou un prix à 0 €. Vérification manuelle sous 24 h pour le reste, sans jamais bloquer sur DBSCAN seul.

**Gain.** La charge est faible (environ 2 à 3 dossiers par mois). La grille tarifaire et la surréservation sont protégées des lignes impossibles. Les dossiers vérifiés, qui s'annulent à 40 % contre 26 %, peuvent recevoir un acompte.

**Limites.** Les dossiers sont comptés par mois de séjour, car la date de réservation n'est pas connue. Les seuils des règles sont à valider avec les directeurs d'hôtel.
## 4. Synthèse : la nouvelle politique commerciale

À compléter.

## 5. Structure du dépôt et reproduction

- `data/raw/` : fichiers d'origine, jamais modifiés
- `data/clean/` : fichier nettoyé commun
- `notebooks/` : un notebook par bloc de questions
- `slides/` : support de soutenance en PDF

Installation : `pip install -r requirements.txt`