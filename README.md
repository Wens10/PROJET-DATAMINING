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

### Q1. Ce qui distingue une réservation annulée d'une réservation honorée

- **Compréhension** : identifier les facteurs associés aux annulations pour départager les pistes évoquées par le revenue manager (canaux/plateformes) et les directeurs d'hôtel (clientèle loisir).
- **Méthode retenue** : filtrage des 6 lignes aberrantes (`flag_anomalie == 0`, soit 794 réservations conservées), calcul des taux d'annulation par variable, tests du khi-deux et V de Cramér sur les variables qualitatives, test de Mann-Whitney sur les variables numériques, tableau croisé `canal × segment_declare` et arbre de décision (`max_depth=3`) pour lire les règles principales.
- **Pourquoi celle-là** : les taux descriptifs et le croisement `canal × segment_declare` montrent où se concentre le risque, les tests valident si les écarts sont statistiquement marqués et leur ampleur réelle, et l'arbre de décision de profondeur limitée offre une lecture directe des seuils et facteurs sans basculer dans la modélisation prédictive (réservée à la Q5).
- **Vérifications effectuées** : contrôle du périmètre après exclusion des 6 anomalies (`prix_nul` et `sejour_365_nuits`), vérification des effectifs par case du croisement `canal × segment_declare` et contrôle de la profondeur de l'arbre (`max_depth=3`) pour éviter le surapprentissage.
- **Résultat chiffré** : taux d'annulation global de `[X,X %]` ; associations qualitatives les plus nettes sur `[variable]` ($\chi^2 = [...]$, $p = [...]$, $V = [...]$, ex. `canal` et `segment_declare`) ; écart numérique sur `[variable]` (Mann-Whitney $U = [...]$, $p = [...]$, médianes `[...]` vs `[...]`) ; pic dans le tableau `canal × segment_declare` sur `[canal] × [segment]` à `[Y,Y %]` contre `[Z,Z %]` sur `[canal] × [segment]`.
- **Décision** : appliquer des mesures ciblées (conditions d'acompte ou de modification, confirmation en amont) sur les combinaisons `canal × segment` et profils mis en avant par l'arbre de décision, plutôt qu'une règle unique sur tout le portefeuille.
- **Gain** : réduction ciblée des annulations sur les segments/canaux les plus exposés tout en préservant la fluidité de réservation sur les profils stables.
- **Limites** : analyse explicative sur données historiques (pas de prédiction à la réservation comme en Q5) et sensibilité possible aux effectifs réduits sur certaines cases croisées.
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