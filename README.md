# Groupe Valmont : du revenu à la règle

Projet de fin de module Datamining (B3, ECE Paris), sujet 9.

**Équipe** : Kadidiatou Ibrahima Bagayoko (cheffe de projet), Aristote Izamo, Anaelle Tuebou Kamga, Elvis Thym, Wenceslas Bouity

| Membre | Responsabilité | Livrables |
| --- | --- | --- |
| Kadidiatou Ibrahima Bagayoko | Socle commun, prédiction de l'annulation, surréservation, synthèse, coordination | `00_analyse_exploratoire.ipynb`, `Q5.ipynb`, `Q6.ipynb`, section 4 du README |
| Aristote Izamo | Profil des réservations annulées | `Q1.ipynb` |
| Anaelle Tuebou Kamga | Délai et annulation, réservations à bloquer | `Q2.ipynb`, `Q9.ipynb` |
| Elvis Thym | Grille tarifaire et ses erreurs | `Q3.ipynb`, `Q4.ipynb` |
| Wenceslas Bouity | Types de séjours et politique par type | `Q7.ipynb`, `Q8.ipynb` |

Chaque membre a écrit, commité et présente son propre code.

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

**Méthode.** Régression linéaire sur le logarithme du prix de la nuit, avec la catégorie, la ville, le mois (en catégorie) et le week-end : le logarithme rend additifs des effets multiplicatifs, et chaque coefficient se lit directement en pourcentage. Elle est comparée à une forêt aléatoire en validation croisée à 5 plis (`random_state=42`), avec des erreurs calculées en euros. Le segment, le canal et le nombre de personnes sont écartés : ils gagnent au plus 2 € d'erreur et ne sont pas connus au moment de fixer un prix.

**Résultat.** La régression explique 91 % des écarts de prix (R² = 0,914) et se trompe de 19,09 € par nuit en moyenne, soit 12,0 %, contre 21,19 € pour la forêt, qui sur-apprend. Le prix tient en trois leviers : 4 étoiles +54 % et 5 étoiles +223 % par rapport à un 3 étoiles, haute saison (juin, juillet, août, décembre) +23 à +24 %, week-end +14 %. La ville n'a aucun effet une fois la catégorie prise en compte (p = 0,54). Aucun des 32 hôtels n'est systématiquement sur- ou sous-estimé, et la hiérarchie des étoiles est respectée dans les 216 combinaisons ville × mois × nuit.

**Décision.** Valmont affiche le prix de la grille pour chaque demande, avec une tolérance de ±12 %. Tout prix accordé en dessous est justifié par écrit. Juillet passe en tarif de haute saison au même titre que juin, août et décembre.

**Gain.** 16 % des réservations honorées ont été vendues sous le plancher de la grille. Les y ramener rapporterait au plus 2 900 € sur l'échantillon (0,9 % du chiffre d'affaires honoré), en supposant que ces clients auraient réservé quand même. Le gain principal est la cohérence : un prix reproductible et défendable, base de la Q4 et des conditions par type de séjour.

Détail : `notebooks/Q3.ipynb`. Grille exportée : `data/clean/grille_tarifaire.csv` (32 hôtels × 12 mois × semaine ou week-end, soit 768 prix).

### Q4. Les périodes où la grille se trompe

**Méthode.** Prédictions hors échantillon (`cross_val_predict`, mêmes 5 plis qu'en Q3) : chaque réservation est jugée par un modèle qui ne l'a pas vue. Pour chaque mois, saison et catégorie : erreur moyenne en euros et en pourcentage, et biais (prix réel moins prix prédit) avec un intervalle de confiance à 95 %, pour séparer une vraie dérive d'un écart dû au hasard. Seuil écrit avant de classer : un mois est fiable si son erreur ne dépasse pas 12 %, la tolérance annoncée en Q3.

**Résultat.** Aucun mois n'est biaisé : les 12 intervalles de confiance contiennent 0. La grille se trompe en précision, pas en sens : de 9,6 % d'erreur en juillet à 14,1 % en avril. Six mois sont fiables (mars, juillet, août, octobre, novembre, décembre) et six sont imprécis (janvier, février, avril, mai, juin, septembre). En haute saison, seul juin dépasse la tolérance (12,7 %). L'erreur vient du 3 étoiles (16,5 %), pas du 5 étoiles (7,4 %).

**Décision.** Aucune correction automatique : il n'y a pas de biais à corriger. Validation manuelle par le revenue manager des prix 3 étoiles sur les six mois imprécis, juin en priorité. Application directe de la grille partout ailleurs, dont les 4 et 5 étoiles toute l'année.

**Gain.** Le contrôle manuel porte sur 19 % des réservations au lieu de toutes. Les 81 % restants, dont toute la haute saison en 4 et 5 étoiles, sont tarifés automatiquement avec une erreur connue.

Détail : `notebooks/Q4.ipynb`.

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

*Wenceslas Bouity, `notebooks/Q7.ipynb`, branche `q7-types-sejours`*

**Compréhension.** Les trois segments déclarés à la réservation (affaires, loisir, groupe) décrivent-ils vraiment la façon dont les clients réservent, et combien de types faut-il distinguer pour piloter une politique commerciale ?

**Méthode.** Classification non supervisée sur les trois variables continues qui décrivent le séjour au moment où il est réservé : nombre de nuits, nombre de personnes, délai de réservation, centrées et réduites pour peser le même poids. Trois exclusions, chacune motivée : le segment déclaré, parce que c'est l'étiquette mise en doute ; l'annulation, parce que c'est un résultat, gardé pour la validation ; le prix de la nuit, parce que 89 % de sa variance vient de la catégorie de l'hôtel (eta² = 0,887) : il décrit l'hôtel, pas le séjour. Le nombre de groupes est fixé par la convergence de deux critères chiffrés puis confirmé par une épreuve de stabilité, pas choisi à l'œil sur un seul graphique.

**Choix de k.** Deux critères qui ne mesurent pas la même chose désignent le même k = 4 : le coude de l'inertie, qui juge la compacité des groupes (baisse de 300 en passant à 4 groupes, 112 seulement pour le cinquième), et la silhouette, qui juge leur séparation (maximale à 0,437, contre 0,418 à k = 3). Ni l'un ni l'autre ne désigne 3. À k = 4, le plus petit type compte encore 126 réservations, assez pour porter une condition commerciale. La stabilité tranche ensuite.

**Vérifications.** Stabilité : sur 50 sous-échantillons de 80 %, la partition est reconstruite à ARI 0,972, et c'est le seul k dont le pire tirage reste au-dessus de 0,93. Les trois variables séparent toutes les groupes (Kruskal-Wallis, p < 10⁻⁸⁰) et aucune silhouette de groupe n'est sous 0,27. Les variables écartées ne cachaient pas de typologie : prix p = 0,30, week-end p = 0,09, petit-déjeuner p = 0,19, canal p = 0,30.

**Résultat.** **Valmont a quatre types de séjours, pas trois.**

| Type | Réservations | Personnes | Nuits | Délai médian | Annulation |
| --- | ---: | ---: | ---: | ---: | ---: |
| Court séjour de dernière minute | 363 (46 %) | 1,3 | 2,1 | 13 j | **18,7 %** |
| Long séjour individuel | 171 (22 %) | 1,8 | 4,9 | 25 j | 22,8 % |
| Groupe et séminaire | 134 (17 %) | 11,5 | 2,3 | 55 j | 33,6 % |
| Réservation très anticipée | 126 (16 %) | 2,7 | 3,3 | **96 j** | **43,7 %** |

Le quatrième type n'existe pas dans la typologie actuelle : il est dilué dans le segment « loisir », dont il porte pourtant le risque le plus élevé. L'accord entre les deux typologies n'est que de 0,37 (ARI) : 28 % des réservations du premier type sont déclarées « loisir » alors qu'elles se comportent comme des réservations d'affaires.

**Décision.** Remplacer le segment déclaré par ces quatre types comme clé de segmentation dans l'outil de réservation. Le type se calcule dès la réservation à partir de trois champs déjà saisis, sans collecte nouvelle.

**Gain.** La segmentation ne rapporte rien par elle-même, elle rend une décision possible : les quatre types étalent le risque d'annulation sur 25 points (18,7 % à 43,7 %) contre 17 points pour les trois segments déclarés, soit 47 % de pouvoir de séparation en plus sur la variable qui décide du revenu perdu. Le chiffrage est en Q8.

**Limites et axes d'amélioration.** La frontière entre court et long séjour individuel est une convention de découpage : elle tombe entre 3 et 4 nuits, là où la durée des séjours forme un continuum sans creux. Elle ne touche pas les deux types à forte annulation, qui sont nettement séparés. Un historique client plus riche permettrait de distinguer, parmi les réservations très anticipées, celles qui annulent de celles qui tiennent. Un modèle de mélange gaussien donnerait une probabilité d'appartenance, utile pour les cas frontières.

**Fichier produit.** `data/clean/q7_types_sejours.csv` : le type de chacune des 794 réservations analysées, pour que la Q8 et la synthèse repartent de la même affectation sans relancer K-means.

### Q8. Une politique par type de séjour

*Wenceslas Bouity, `notebooks/Q8.ipynb`, branche `q8-politiques`*

**Compréhension.** Pour chacun des quatre types identifiés en Q7 : ce qu'il rapporte, ce qu'il coûte en annulations, quand il remplit l'hôtel, et la condition de vente à lui appliquer. Plus la question posée par la direction : qui remplit les nuits de semaine ?

**Méthode.** Profil chiffré de chaque type sur les variables laissées hors de la classification en Q7 : prix, annulation, services, semaine. C'est précisément parce qu'elles n'ont pas servi à construire les types qu'elles peuvent les décrire sans circularité. Le revenu potentiel (prix de la nuit × nombre de nuits) est décomposé en revenu réalisé et revenu annulé, pour hiérarchiser les types par leur coût réel en euros et non par leur taux. Chaque écart est testé avant d'être interprété : intervalles de Wilson sur les taux d'annulation, khi-deux sur la semaine et les services, correction de Bonferroni sur les comparaisons deux à deux.

**Vérifications.** Jointure contrôlée (794 lignes des deux côtés). Les intervalles de confiance du type le plus sûr et du plus risqué ne se recouvrent pas ; ceux des deux types individuels se recouvrent, et aucune différence de risque n'en est tirée. Le lien entre type et semaine n'est pas significatif (p = 0,094) : c'est écrit comme tel. Le seuil opérationnel est validé sur le fichier : au-delà de 60 jours, 217 réservations visées, 39,6 % d'annulation contre 21,0 % à 60 jours ou moins. Le gain est assorti d'un seuil de rentabilité calculé.

**Résultat.**

| Type | Part | Panier | Annulation | Part du revenu annulé | Annulé par réservation |
| --- | ---: | ---: | ---: | ---: | ---: |
| Court séjour de dernière minute | 46 % | 415 € | 18,7 % | 26 % | 83 € |
| Long séjour individuel | 22 % | **965 €** | 22,8 % | 28 % | 190 € |
| Groupe et séminaire | 17 % | 441 € | 33,6 % | 16 % | 135 € |
| Réservation très anticipée | 16 % | 631 € | **43,7 %** | **30 %** | **275 €** |

25,4 % du revenu chambre potentiel part en annulation (115 279 € sur 454 228 €). **Qui remplit la semaine** : aucun type ne s'y distingue significativement ; en volume, les deux types individuels fournissent **68 % des 1 617 nuitées de semaine**, les groupes seulement 14 % malgré 77 % de leurs nuits en semaine.

**Décision.** Quatre conditions de vente, dont deux seulement durcissent quelque chose, et qui ne touchent que 33 % des réservations :

| Type | Condition proposée |
| --- | --- |
| Court séjour de dernière minute | Rien ne change pour les séjours réservés 60 jours ou moins à l'avance : annulation gratuite jusqu'à la veille, mise en avant comme argument de vente |
| Long séjour individuel | Tarif dégressif à partir de la 4ᵉ nuit, petit-déjeuner inclus au-delà de 3 nuits. Aucun durcissement en deçà de 60 jours de délai |
| Groupe et séminaire | Acompte de 30 % à la réservation, solde et reconfirmation à J-30 |
| Réservation très anticipée | Acompte non remboursable de 30 % **au-delà de 60 jours de délai**, ou tarif flexible plus cher au choix du client |

La règle des 60 jours est directement applicable dans le moteur de réservation. Prise au sens strict, **au-delà de 60 jours** comme en Q2, en Q5 et dans la synthèse, elle couvre 125 des 126 réservations très anticipées, soit 99 % du type, et vise 217 réservations qui annulent à **39,6 % contre 21,0 % à 60 jours ou moins**, en concentrant 42 % du revenu annulé. Elle attrape au passage 58 groupes et 34 séjours individuels réservés très tôt, 24 longs et 10 courts : ceux-là paient l'acompte comme les autres. Pour la semaine, le levier est le volume individuel, pas un changement de mix de clientèle.

**Gain.** Scénario central (la mesure comble la moitié de l'écart avec le long séjour individuel) : **20 réservations sauvées et 11 470 € de revenu chambre récupérés par an** sur le périmètre analysé, soit 10 % du revenu actuellement annulé, ou 14 400 € par tranche de 1 000 réservations. Fourchette de 5 700 € à 22 900 € selon l'efficacité réelle de l'acompte. **Seuil de rentabilité** : la mesure reste gagnante tant qu'elle ne décourage pas plus de 16 % des réservations très anticipées.

**Limites et axes d'amélioration.** Le gain repose sur une hypothèse comportementale : un acompte réduit les annulations. Aucune donnée du fichier ne permet de la tester, d'où la fourchette et le seuil de rentabilité, et un test A/B sur deux mois pour trancher. Les probabilités individuelles de la Q5 permettraient de remplacer le seuil unique de 60 jours par un seuil calibré par hôtel. Le chiffrage ne couvre que le revenu chambre, faute de données sur le prix des services et le coût d'un délogement : il sous-estime donc le gain réel.

### Q9. Les réservations à bloquer
**Compréhension.** Il faut séparer les réservations impossibles (erreurs de saisie), à bloquer, des réservations rares mais réelles, à ne pas perdre. Le problème est non supervisé.

**Méthode.** Quatre règles métier : plus de 30 nuits, prix nul, prix à plus de 50 % de la médiane de sa catégorie et de sa saison, plus de 4 personnes hors groupe. Puis DBSCAN sur les variables standardisées (nuits, personnes, écart de prix, délai), avec les points de bruit (-1) comme atypiques. On choisit min_samples = 8, et eps = 1,0 au coude de la courbe des distances au 8e voisin.

**Vérifications.** R1 et R2 retrouvent exactement les 6 anomalies du socle. DBSCAN les classe aussi toutes les 6 en bruit, et le reste vrai pour eps entre 0,8 et 1,2. Les dossiers signalés par DBSCAN seul sont des réservations très anticipées, souvent des groupes, donc des clients réels.

**Résultat.** 6 dossiers à bloquer (0,5 par mois) et 25 à vérifier (2,1 par mois), soit 3,9 % des réservations.

**Décision.** Blocage automatique seulement pour plus de 30 nuits ou un prix à 0 €. Vérification manuelle sous 24 h pour le reste, sans jamais bloquer sur DBSCAN seul.

**Gain.** La charge est faible (environ 2 à 3 dossiers par mois). La grille tarifaire et la surréservation sont protégées des lignes impossibles. Les dossiers vérifiés, qui s'annulent à 40 % contre 26 %, peuvent recevoir un acompte.

**Limites.** Les dossiers sont comptés par mois de séjour, car la date de réservation n'est pas connue. Les seuils des règles sont à valider avec les directeurs d'hôtel.
## 4. Synthèse : la nouvelle politique commerciale

Les neuf questions aboutissent à une seule chaîne de décision, appliquée à chaque demande de réservation, dans cet ordre.

| Étape | Règle | Questions | Outil livré |
| --- | --- | --- | --- |
| 1. Contrôler | Blocage automatique au-delà de 30 nuits ou pour un prix à 0 €, vérification sous 24 h des autres dossiers atypiques | Q9 | Règles métier et DBSCAN |
| 2. Fixer le prix | Prix de la grille avec une tolérance de ±12 %, validation manuelle des 3 étoiles sur les six mois imprécis, juin en priorité | Q3, Q4 | `grille_tarifaire.csv` |
| 3. Fixer les conditions | Acompte non remboursable de 30 % au-delà de 60 jours de délai, échéancier et reconfirmation pour les groupes, aucune contrainte nouvelle pour les séjours individuels réservés 60 jours ou moins à l'avance | Q1, Q2, Q5, Q7, Q8 | `proba_annulation.csv`, `q7_types_sejours.csv` |
| 4. Remplir l'hôtel | Surréservation plafonnée hôtel par hôtel : 317 chambres au total, soit 5,3 % de la capacité | Q6 | `regle_surreservation.csv` |

**Un seuil confirmé par trois méthodes indépendantes.** Le seuil de 60 jours n'est pas un choix arbitraire. Les taux observés le font apparaître (Q2 : 40 % d'annulation au-delà contre 21 % en dessous). Le modèle prédictif le retrouve (Q5 : le risque atteint 30 % à 61 jours). Les types de séjours le confirment (Q8 : il couvre 125 des 126 réservations très anticipées, le type qui annule le plus). À l'inverse, le canal de vente n'a aucun lien avec l'annulation (Q1 : p = 0,60). La règle porte donc sur le délai, pas sur le canal.

**Ce que la politique rapporte**

| Mesure | Gain estimé | Source |
| --- | --- | --- |
| Acompte au-delà de 60 jours | 11 500 à 14 500 € par an, dans une fourchette de 5 700 à 22 900 € selon l'effet réel de l'acompte | Q2, Q5 et Q8 chiffrent la même mesure par trois méthodes : les montants ne s'additionnent pas |
| Prix plancher de la grille | Au plus 2 900 € sur l'échantillon (0,9 % du chiffre d'affaires honoré) | Q3 |
| Surréservation | 46 200 € de gain net par nuit où le groupe est complet | Q6 |
| Contrôle ciblé | 2 à 3 dossiers par mois à examiner, et une validation manuelle des prix limitée à 19 % des réservations | Q4, Q9 |

**Limites communes et prochaines étapes**

1. Enregistrer la date de chaque annulation. C'est la donnée qui manque aux questions 2, 5 et 6 : selon la part d'annulations tardives, la surréservation possible varie de 5 % à 31 % de la capacité.
2. Tester l'acompte sur deux mois (test A/B) avant de le généraliser. Son effet sur les annulations reste une hypothèse, d'où la fourchette de gain.
3. Refaire les analyses sur un second exercice. Les résultats reposent sur une seule année de 794 réservations.

**En une phrase** : Valmont remplace l'intuition par quatre règles simples (contrôler, tarifer, conditionner, surréserver), chacune justifiée par les données et applicable dès demain dans le moteur de réservation.

## 5. Structure du dépôt et reproduction

- `data/raw/` : fichiers d'origine, jamais modifiés
- `data/clean/` : fichier nettoyé commun
- `notebooks/` : un notebook par bloc de questions
- `slides/` : support de soutenance. `Valmont_soutenance.pptx` est le deck unifié du groupe, des questions 1 à 9 et la synthèse, avec son export `Valmont_soutenance.pdf` et les figures sous `slides/figures/`

Installation : `pip install -r requirements.txt`