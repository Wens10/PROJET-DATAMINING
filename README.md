# Groupe Valmont : du revenu à la règle

Projet de fin de module Datamining (B3, ECE Paris), sujet 9.

**Équipe** : Kadidiatou Ibrahima Bagayoko, Aristote Izamo, Anaelle Tuebou Kamga, Elvis Thym, Wenceslas Bouity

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
### Q3. Un prix de nuitée défendable
### Q4. Les périodes où la grille se trompe
### Q5. Prédire l'annulation à la réservation
### Q6. La règle de surréservation par hôtel
### Q7. Les vrais types de séjours
### Q8. Une politique par type de séjour
### Q9. Les réservations à bloquer

## 4. Synthèse : la nouvelle politique commerciale

À compléter.

## 5. Structure du dépôt et reproduction

- `data/raw/` : fichiers d'origine, jamais modifiés
- `data/clean/` : fichier nettoyé commun
- `notebooks/` : un notebook par bloc de questions
- `slides/` : support de soutenance en PDF

Installation : `pip install -r requirements.txt`