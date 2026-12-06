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

**Soutenance** : [slides/Valmont_soutenance.pdf](slides/Valmont_soutenance.pdf)

## En bref, pour la direction

Un quart des réservations s'annulent, soit environ 115 000 € de revenu chambre perdu sur l'année. Ni le canal de vente ni la clientèle loisir ne l'expliquent : c'est le délai entre la réservation et l'arrivée. Nous recommandons quatre règles :

| Règle | Ce qu'elle change | Ce qu'elle rapporte |
| --- | --- | --- |
| Conditions de vente | Acompte de 30 % au-delà de 60 jours, échéancier pour les groupes | 11 500 à 14 500 € par an |
| Surréservation | Un plafond par hôtel, 317 chambres au total | 46 200 € par nuit complète |
| Prix | Une grille de 768 prix, juste à 12 % près | 19 % des réservations seulement avec un prix à vérifier |
| Contrôle | Blocage des dossiers impossibles | 2 à 3 dossiers par mois à examiner |

## Sommaire

- [En bref, pour la direction](#en-bref-pour-la-direction)
- [1. Contexte](#1-contexte)
- [2. Données et décisions de nettoyage](#2-données-et-décisions-de-nettoyage)
- [3. Réponses aux neuf questions](#3-réponses-aux-neuf-questions)
  - [Q1. Ce qui distingue une réservation annulée d'une réservation honorée](#q1-ce-qui-distingue-une-réservation-annulée-dune-réservation-honorée)
  - [Q2. Réserver tôt, est-ce un client sûr ?](#q2-réserver-tôt-est-ce-un-client-sûr-)
  - [Q3. Un prix de nuitée défendable](#q3-un-prix-de-nuitée-défendable)
  - [Q4. Les périodes où la grille se trompe](#q4-les-périodes-où-la-grille-se-trompe)
  - [Q5. Prédire l'annulation à la réservation](#q5-prédire-lannulation-à-la-réservation)
  - [Q6. La règle de surréservation par hôtel](#q6-la-règle-de-surréservation-par-hôtel)
  - [Q7. Les vrais types de séjours](#q7-les-vrais-types-de-séjours)
  - [Q8. Une politique par type de séjour](#q8-une-politique-par-type-de-séjour)
  - [Q9. Les réservations à bloquer](#q9-les-réservations-à-bloquer)
- [4. Synthèse : la nouvelle politique commerciale](#4-synthèse--la-nouvelle-politique-commerciale)
- [5. Structure du dépôt et reproduction](#5-structure-du-dépôt-et-reproduction)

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

### Q1. Ce qui distingue une réservation annulée d'une réservation honorée

*Aristote Izamo, `notebooks/Q1.ipynb`*

**Compréhension.** Identifier les facteurs qui séparent une réservation annulée d'une réservation honorée, pour arbitrer entre l'hypothèse du revenue manager (ce sont les canaux de distribution) et celle des directeurs d'hôtel (c'est la clientèle loisir).

**Méthode.** Sur les 794 réservations retenues, les 6 anomalies du socle étant exclues : taux d'annulation par variable, khi-deux et V de Cramér sur les variables qualitatives, Mann-Whitney sur les quantitatives, tableau croisé canal × segment déclaré, puis arbre de décision de profondeur 3 pour lire les seuils.

**Pourquoi celle-là.** Les tests d'association et de rang mesurent l'effet réel de chaque variable sans supposer la normalité. Un arbre peu profond donne ensuite des règles lisibles, des facteurs et des seuils, sans basculer dans la prédiction, qui est le sujet de la Q5.

**Vérifications.** Périmètre contrôlé après exclusion des 6 lignes aberrantes (prix nul et séjour de 365 nuits). Effectifs des croisements canal × segment vérifiés. Profondeur de l'arbre limitée à 3 pour éviter le surapprentissage.

**Résultat.** Le **canal n'a aucune association significative** avec l'annulation (khi-deux p = 0,60, V = 0,05) : le revenue manager a tort. Le **segment déclaré** est significatif mais modéré (V = 0,18), porté par le loisir et le groupe, jusqu'à 36,9 % d'annulation sur OTA × loisir contre 6,5 % sur agence × affaires : les directeurs d'hôtel ont en partie raison. Le facteur principal est le **délai de réservation**, avec une médiane de 52 jours pour les réservations annulées contre 22 jours pour les honorées (Mann-Whitney) ; c'est lui que l'arbre place en première coupure, à 47 jours puis 120 jours.

**Décision.** Abandonner le ciblage par canal. Concentrer les conditions de sécurisation, acompte, reconfirmation ou politique d'annulation adaptée, sur les réservations au-delà de 47 jours, en priorité au-delà de 120 jours, et en particulier sur les segments loisir et groupe.

**Gain.** Les annulations sont traitées là où elles se produisent, sans freiner la conversion des réservations à court délai ni pénaliser des canaux qui n'y sont pour rien. Le chiffrage en euros de ce levier est porté par les Q2 et Q5, qui travaillent sur la même variable.

**Limites.** Les seuils de 47 et 120 jours sont lus sur un arbre ajusté à une seule année : ils sont indicatifs, et c'est la Q5 qui fixe la valeur retenue par le groupe, 60 jours, à partir d'un modèle calibré. Le fichier ne contenant pas la date d'annulation, rien ne distingue ici une annulation précoce, peu coûteuse, d'une annulation tardive.

Détail : `notebooks/Q1.ipynb`.

### Q2. Réserver tôt, est-ce un client sûr ?

*Anaelle Tuebou Kamga, `notebooks/Q2.ipynb`*

**Compréhension.** Un « client sûr » est un client qui n'annule pas. On mesure le lien entre le délai de réservation et l'annulation, à segment égal : les clients affaires réservent tard et annulent peu, ce qui pourrait fausser la lecture. On travaille sur 794 réservations (les 6 erreurs de saisie du socle sont exclues).

**Méthode.** Taux d'annulation par quintile de délai et test du khi-deux. Test de Mann-Whitney, parce que le délai n'est pas normal. Régression logistique du délai seul, puis avec le segment, puis avec toutes les variables connues à la réservation : c'est le contrôle à segment égal.

**Pourquoi celle-là.** Mann-Whitney ne suppose pas la normalité, que le délai ne respecte pas. Et les trois régressions emboîtées sont exactement ce qui permet de répondre « à segment égal » : si l'effet du délai ne tenait que dans le modèle simple, ce serait un artefact du segment déclaré.

**Vérifications.** Le plus petit effectif attendu du khi-deux est de 39,9, donc la condition est respectée. L'odds ratio du délai est stable dans les trois modèles (1,50, puis 1,42, puis 1,43), avec un intervalle de confiance de 1,24 à 1,65 dans le modèle complet. L'effet se voit aussi dans le seul segment loisir (8 %, puis 43 %).

**Résultat.** C'est l'inverse de l'intuition : 15 % d'annulation à 8 jours ou moins, 43 % au-delà de 73 jours (khi-deux p = 1e-8, Mann-Whitney p = 1e-10). Chaque mois de délai en plus multiplie les chances d'annuler par 1,4. Une fois le délai connu, le segment n'est plus significatif.

**Décision.** Acompte non remboursable de 30 % par défaut au-delà de 60 jours, et tarif flexible en dessous. Le délai devient une variable du modèle d'annulation (Q5) et de la surréservation (Q6).

**Gain.** Au-delà de 60 jours, 40 % des réservations sont annulées contre 21 % en dessous, soit environ 4 000 € de chiffre d'affaires perdu par mois sur l'échantillon. L'acompte en conserverait environ 1 200 € par mois, soit près de 14 500 € par an, sous une hypothèse prudente.

**Limites.** La date d'annulation est inconnue, alors que c'est l'annulation tardive qui coûte. Le seuil et le taux de l'acompte sont à valider avec le revenue manager.

### Q3. Un prix de nuitée défendable

*Elvis Thym, `notebooks/Q3.ipynb`*

**Compréhension.** La direction veut un tarif de nuitée que le revenue manager puisse appliquer et justifier dès qu'une demande arrive, sans rien savoir du client, et cohérent avec l'hôtel et la période.

**Méthode.** Régression linéaire sur le logarithme du prix, avec la catégorie, la ville, le mois en variable catégorielle et le week-end. Le logarithme rend additifs des effets qui sont multiplicatifs, et donne des coefficients qui se lisent directement en pourcentage. Le modèle est comparé à une forêt aléatoire en validation croisée à 5 plis, erreurs calculées en euros. Le segment, le canal et le nombre de personnes sont écartés : leur apport est au plus de 2 €, et ils ne sont pas connus au moment de fixer un prix.

**Pourquoi celle-là.** La forêt aléatoire est à la fois moins précise, 21,19 € d'erreur contre 19,09 €, et sujette au surapprentissage : 13,76 € d'erreur sur les données vues contre 21,19 € sur les autres. Le modèle linéaire sur le log est ici plus juste et, surtout, défendable devant un directeur : chaque effet s'énonce en une phrase.

**Vérifications.** Erreurs mesurées hors échantillon uniquement. Résidus sans structure en fonction du prix prédit. Aucun des 32 hôtels ne présente de biais significatif. La hiérarchie des catégories est respectée dans 216 combinaisons sur 216. Les médianes de la grille sont cohérentes avec les médianes observées.

**Résultat.** Une grille de **768 prix**, soit 32 hôtels × 12 mois × 2 types de nuit, avec une **erreur moyenne de 19,09 € par nuit, soit 12,0 %**. Le prix tient en trois leviers : la catégorie (4 étoiles +54 %, 5 étoiles +223 %), la saison (juin, juillet, août et décembre, +23 à +24 %) et le week-end (+14 %). À catégorie égale, **la ville n'a aucun effet**.

**Décision.** Valmont affiche le prix de la grille pour chaque demande, avec une tolérance de ±12 %. Tout prix accordé en dessous est justifié par écrit. Juillet passe en tarif de haute saison, au même titre que juin, août et décembre.

**Gain.** 16 % des réservations honorées ont été vendues sous le plancher de la grille. Les ramener au plancher vaut au plus **2 900 € sur l'échantillon**, soit 0,9 % du chiffre d'affaires honoré. Le gain principal n'est pas ce montant : c'est de disposer d'un prix reproductible et défendable, qui sert de base à la Q4 et aux conditions par type de séjour de la Q8.

**Limites.** L'erreur moyenne monte à 16,5 % en 3 étoiles (Q4). Un coefficient par hôtel a été testé et écarté : il dégrade l'erreur sur tout l'échantillon (19,45 € contre 19,09 €) et même en 3 étoiles (17,02 % contre 16,45 %). Comme il absorbe déjà toute caractéristique fixe de l'hôtel (taille, distance à la gare), l'imprécision est interne à chaque hôtel : la réduire demandera plus de réservations par hôtel, ou des informations sur la chambre vendue. Le modèle prédit le prix médian d'un profil, puisqu'on repasse du logarithme par l'exponentielle : il est donc légèrement sous la moyenne, et une correction de retransformation, le smearing de Duan, est possible. Enfin la grille reproduit les prix pratiqués, pas le prix optimal : sans données sur la demande refusée, l'élasticité au prix reste hors de portée.

Détail : `notebooks/Q3.ipynb`. Grille livrée : `data/clean/grille_tarifaire.csv`.

### Q4. Les périodes où la grille se trompe

*Elvis Thym, `notebooks/Q4.ipynb`*

**Compréhension.** Savoir sur quels mois la grille de la Q3 peut s'appliquer sans contrôle, et sur lesquels un tarif faux risquerait de passer inaperçu, en particulier en haute saison.

**Méthode.** Prédictions hors échantillon (`cross_val_predict`, les mêmes 5 plis qu'en Q3), pour que chaque réservation soit jugée par un modèle qui ne l'a jamais vue. Pour chaque mois, chaque saison et chaque catégorie : erreur moyenne en euros et en pourcentage, puis biais, c'est-à-dire réel moins prédit, avec un intervalle de confiance à 95 %.

**Pourquoi celle-là.** Avec 54 à 87 réservations par mois, une moyenne seule ne distingue pas une vraie dérive d'un écart dû au hasard. C'est l'intervalle de confiance qui tranche, et c'est lui qui permet de conclure qu'aucun mois n'est réellement biaisé.

**Vérifications.** L'erreur globale est identique à celle de la Q3, 19,09 € et 12,0 %, ce qui valide la cohérence des deux notebooks. Les effectifs sont affichés à côté de chaque erreur. Le seuil de classement a été écrit avant de classer, puis testé en sensibilité de 10 % à 15 %.

**Résultat.** **6 mois fiables** (mars, juillet, août, octobre, novembre, décembre), **6 mois imprécis** (janvier, février, avril, mai, juin, septembre, de 12,1 % à 14,1 % d'erreur) et **0 mois biaisé**. En haute saison, seul juin dépasse la tolérance. L'écart décisif n'est d'ailleurs pas le mois mais la catégorie : **16,5 % d'erreur en 3 étoiles contre 7,4 % en 5 étoiles**.

**Décision.** Pas de correction automatique, puisque aucun biais n'est significatif : corriger reviendrait à corriger du bruit. Validation manuelle par le revenue manager des prix **3 étoiles** sur les six mois imprécis, juin en priorité. Application directe de la grille partout ailleurs, notamment en 4 et 5 étoiles toute l'année, et sur juillet, août et décembre.

**Gain.** Le contrôle manuel est concentré là où il sert : il porte sur **19 % des réservations** au lieu de la totalité. Les 81 % restants, dont toute la haute saison en 4 et 5 étoiles, sont tarifés automatiquement avec une erreur connue.

**Limites.** Les cases mois × catégorie sont petites, de 13 à 39 réservations : le classement de chaque case reste fragile et sera à refaire avec une année de données de plus. L'imprécision des 3 étoiles n'est expliquée par aucune variable actuelle ; ce n'est pas un écart de niveau entre hôtels, puisqu'un coefficient par hôtel, testé en Q3, ne la réduit pas (17,02 % contre 16,45 % en 3 étoiles). Le seuil de 12 % est un choix métier, à valider avec le revenue manager.

Détail : `notebooks/Q4.ipynb`.

### Q5. Prédire l'annulation à la réservation

*Kadidiatou Ibrahima Bagayoko, `notebooks/Q5.ipynb`*

**Compréhension.** La direction veut savoir, dès la réservation, si celle-ci risque d'être annulée, pour décider combien de chambres elle peut revendre et sur quelles réservations agir.

**Méthode.** Quatre modèles de classification vus en cours, régression logistique, kNN, arbre de décision et forêt aléatoire, comparés en validation croisée stratifiée à 5 plis, toute la préparation des données étant placée dans le pipeline pour éviter la moindre fuite. Mesures retenues : AUC et score de Brier, parce que la justesse est trompeuse ici, 74 % sans rien apprendre. Réglage du k du kNN et de la profondeur de l'arbre par validation croisée, puis test de parcimonie.

**Pourquoi celle-là.** Le modèle retenu est une **régression logistique sur le seul délai de réservation**. Il est à la fois le plus performant, AUC de 0,652 contre 0,609 à 0,633 pour les modèles à 16 variables, et le plus simple à expliquer : ici, ajouter des variables dégrade le résultat au lieu de l'améliorer.

**Vérifications.** Comparaison systématique au modèle naïf. Écarts entre modèles mis en regard de leur variation d'un pli à l'autre, pour ne pas conclure sur du bruit. Probabilités calculées hors échantillon. Calibration globale exacte, 26,1 % prédit contre 26,1 % observé, et bonne sur les groupes les plus risqués. Rapport de cotes cohérent avec celui de la Q2.

**Résultat.** Chaque mois d'avance multiplie la cote d'annulation par 1,5. Le risque passe de **16 % pour une réservation de dernière minute à 39 % à 90 jours et 68 % à 180 jours**. Au seuil de 30 %, le modèle alerte 27 % des réservations et anticipe 41 % des annulations, avec une précision de 40 % contre 26 % au hasard.

**Décision.** Un risque de 30 % correspond à un délai de **61 jours**. Règle pour le moteur de réservation : au-delà de 60 jours avant l'arrivée, tarif avec acompte. Les probabilités par réservation alimentent la règle de surréservation de la Q6.

**Gain.** Les annulations anticipées par l'alerte représentent 47 700 € de chiffre d'affaires, soit 41 % du chiffre d'affaires annulé de l'échantillon. Un acompte de 30 % sur ces réservations en conserverait environ **14 300 €, soit près de 1 200 € par mois** sur les 12 mois couverts. L'estimation est prudente : un acompte dissuade aussi une partie des annulations.

**Limites.** Une AUC de 0,65 reste modeste : le modèle estime un risque moyen par groupe de réservations, pas le comportement d'un client donné. Deux données l'amélioreraient nettement, la date exacte de l'annulation, pour isoler les annulations tardives qui sont les seules vraiment coûteuses, et l'historique d'annulation de chaque client.

Détail : `notebooks/Q5.ipynb`. Probabilités exportées : `data/clean/proba_annulation.csv`.

### Q6. La règle de surréservation par hôtel

*Kadidiatou Ibrahima Bagayoko, `notebooks/Q6.ipynb`*

**Compréhension.** Combien de chambres chaque hôtel peut-il vendre au-delà de sa capacité pour compenser les annulations, sans exposer ses clients à un refus à l'arrivée, qui coûte bien plus cher qu'une chambre vide ?

**Méthode.** Taux d'annulation de chaque hôtel issu du modèle de la Q5. Pour un hôtel de C chambres qui en vend C + k, le nombre de clients présents suit une loi binomiale. On retient le plus grand k tel que la probabilité de refuser au moins un client reste sous le seuil donné par les coûts : 1 / (1 + 4) = 20 %, un refus coûtant 4 fois le prix de la nuit. Seules les annulations tardives laissent une chambre vide : on en retient prudemment 25 %.

**Pourquoi celle-là.** La loi binomiale donne le risque exact, sans simulation, et le seuil de 20 % se déduit directement du rapport de coûts au lieu d'être choisi à la main.

**Vérifications.** Les écarts de taux bruts entre hôtels, de 7 % à 50 %, sont exactement ceux que produirait le hasard : écart-type observé de 0,087 contre 0,088 attendu. Les taux bruts n'ont donc pas été utilisés, car ils auraient fait surréserver sur du bruit. Sensibilité testée sur le coût d'un refus, 2, 4 ou 8 fois le prix, et sur la part d'annulations tardives, 25 %, 50 % ou 100 %. Bilan calculé en espérance exacte avec la loi binomiale.

**Résultat.** **317 chambres surréservables sur 6 003**, soit 5,3 % de la capacité, de 2 chambres (3,2 %) à 22 chambres (6,5 %) selon l'hôtel. Les grands hôtels, et ceux dont la clientèle réserve loin, peuvent surréserver davantage.

**Décision.** Chaque hôtel applique son propre plafond de surréservation (`data/clean/regle_surreservation.csv`), révisé dès que Valmont enregistrera la date des annulations.

**Gain.** Sur une nuit où les 32 hôtels sont complets en réservations, la règle récupère **286 des 389 chambres** laissées vides par les annulations tardives, pour environ 10 clients refusés sur l'ensemble du groupe : **46 200 € de gain net par nuit complète**, coût des refus déduit. C'est un plancher, fondé sur l'hypothèse prudente de 25 % d'annulations tardives.

**Limites.** Le résultat dépend surtout de la part d'annulations tardives : selon qu'elle vaut 25 %, 50 % ou 100 %, la surréservation possible passe de 5 % à 12 %, puis à 31 % de la capacité. Le fichier ne contenant pas la date d'annulation, l'enregistrer est la première amélioration à mener. Le gain annuel demande en outre le nombre de nuits complètes de chaque hôtel.

Détail : `notebooks/Q6.ipynb`.

### Q7. Les vrais types de séjours

*Wenceslas Bouity, `notebooks/Q7.ipynb`*

**Compréhension.** Les trois segments déclarés à la réservation (affaires, loisir, groupe) décrivent-ils vraiment la façon dont les clients réservent, et combien de types faut-il distinguer pour piloter une politique commerciale ?

**Méthode.** Classification non supervisée sur les trois variables continues qui décrivent le séjour au moment où il est réservé : nombre de nuits, nombre de personnes, délai de réservation, centrées et réduites pour peser le même poids. Trois exclusions, chacune motivée : le segment déclaré, parce que c'est l'étiquette mise en doute ; l'annulation, parce que c'est un résultat, gardé pour la validation ; le prix de la nuit, parce que 89 % de sa variance vient de la catégorie de l'hôtel (eta² = 0,887) : il décrit l'hôtel, pas le séjour. Le nombre de groupes est fixé par la convergence de deux critères chiffrés puis confirmé par une épreuve de stabilité, pas choisi à l'œil sur un seul graphique.

**Pourquoi celle-là.** K-means convient à trois variables numériques continues, et le centre de chaque groupe se lit directement en nuits, en personnes et en jours : c'est une typologie qu'un hôtelier peut appliquer à la main. Pour le nombre de groupes, le coude juge la compacité et la silhouette la séparation ; deux critères qui ne mesurent pas la même chose valent mieux qu'une seule courbe.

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

*Wenceslas Bouity, `notebooks/Q8.ipynb`*

**Compréhension.** Pour chacun des quatre types identifiés en Q7 : ce qu'il rapporte, ce qu'il coûte en annulations, quand il remplit l'hôtel, et la condition de vente à lui appliquer. Plus la question posée par la direction : qui remplit les nuits de semaine ?

**Méthode.** Profil chiffré de chaque type sur les variables laissées hors de la classification en Q7 : prix, annulation, services, semaine. C'est précisément parce qu'elles n'ont pas servi à construire les types qu'elles peuvent les décrire sans circularité. Le revenu potentiel (prix de la nuit × nombre de nuits) est décomposé en revenu réalisé et revenu annulé, pour hiérarchiser les types par leur coût réel en euros et non par leur taux. Chaque écart est testé avant d'être interprété : intervalles de Wilson sur les taux d'annulation, khi-deux sur la semaine et les services, correction de Bonferroni sur les comparaisons deux à deux.

**Pourquoi celle-là.** Décrire les types par les variables écartées en Q7 est la seule façon d'éviter la circularité : elles n'ont pas servi à construire les groupes, elles peuvent donc les juger. Et la conversion en euros est indispensable, parce qu'un taux d'annulation élevé sur un petit panier coûte moins cher qu'un taux moyen sur un gros.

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

*Anaelle Tuebou Kamga, `notebooks/Q9.ipynb`*

**Compréhension.** Il faut séparer les réservations impossibles (erreurs de saisie), à bloquer, des réservations rares mais réelles, à ne pas perdre. Le problème est non supervisé.

**Méthode.** Quatre règles métier : plus de 30 nuits, prix nul, prix à plus de 50 % de la médiane de sa catégorie et de sa saison, plus de 4 personnes hors groupe. Puis DBSCAN sur les variables standardisées (nuits, personnes, écart de prix, délai), avec les points de bruit (-1) comme atypiques. On choisit min_samples = 8, et eps = 1,0 au coude de la courbe des distances au 8e voisin.

**Pourquoi celle-là.** Le problème est non supervisé : aucune ligne n'est étiquetée « erreur de saisie ». DBSCAN convient parce qu'il ne demande pas le nombre de groupes à l'avance et qu'il isole explicitement le bruit, qui est précisément ce qu'on cherche. Les quatre règles métier restent nécessaires à côté : elles sont auditables et opposables, là où un point de bruit ne se justifie pas devant un directeur d'hôtel.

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

```
data/raw/      fichiers d'origine, jamais modifiés
data/clean/    fichier propre commun et les quatre livrables exportés par les notebooks
notebooks/     le socle commun, puis un notebook par question
slides/        Valmont_soutenance.pdf, le deck de soutenance (18 slides), et les figures
```

**Les quatre fichiers produits par les notebooks** et consommés par les autres :

| Fichier | Produit par | Consommé par |
| --- | --- | --- |
| `data/clean/valmont_clean.csv` | `00_analyse_exploratoire.ipynb` | toutes les questions |
| `data/clean/grille_tarifaire.csv` | `Q3.ipynb` | Q4 |
| `data/clean/proba_annulation.csv` | `Q5.ipynb` | Q6 |
| `data/clean/q7_types_sejours.csv` | `Q7.ipynb` | Q8 |
| `data/clean/regle_surreservation.csv` | `Q6.ipynb` | synthèse |

**Reproduire les résultats**

```bash
python -m venv .venv
.venv/Scripts/activate        # sous Linux ou macOS : source .venv/bin/activate
pip install -r requirements.txt
```

Puis, dans VS Code ou Jupyter, avec le noyau `.venv` : **Restart and Run All** sur
`00_analyse_exploratoire.ipynb` d'abord, puis sur les notebooks de question.

L'ordre compte à trois endroits seulement, à cause des fichiers du tableau ci-dessus :
**00 avant tout le reste**, **Q3 avant Q4**, **Q5 avant Q6** et **Q7 avant Q8**. Les autres
questions sont indépendantes et peuvent être relancées dans n'importe quel ordre.

Tous les tirages aléatoires sont fixés par `random_state = 42` : une relance complète redonne
exactement les chiffres de ce README. `requirements-lock.txt` contient les versions exactes
utilisées, si une relance devait donner autre chose.
