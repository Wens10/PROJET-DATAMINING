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
### Q2. Réserver tôt, est-ce un client sûr ?
### Q3. Un prix de nuitée défendable
### Q4. Les périodes où la grille se trompe
### Q5. Prédire l'annulation à la réservation
### Q6. La règle de surréservation par hôtel
### Q7. Les vrais types de séjours

*Wenceslas Bouity, `notebooks/Q7.ipynb`, branche `q7-types-sejours`*

**Compréhension.** Les trois segments déclarés à la réservation (affaires, loisir, groupe) décrivent-ils vraiment la façon dont les clients réservent, et combien de types faut-il distinguer pour piloter une politique commerciale ?

**Méthode.** Classification non supervisée sur les trois variables continues qui décrivent le séjour au moment où il est réservé : nombre de nuits, nombre de personnes, délai de réservation, centrées et réduites pour peser le même poids. Trois exclusions, chacune motivée : le segment déclaré, parce que c'est l'étiquette mise en doute ; l'annulation, parce que c'est un résultat, gardé pour la validation ; le prix de la nuit, parce que 89 % de sa variance vient de la catégorie de l'hôtel (eta² = 0,887) : il décrit l'hôtel, pas le séjour. Le nombre de groupes est fixé par la convergence de quatre critères chiffrés, pas par un seul graphique.

**Choix de k.** Quatre critères construits différemment désignent tous k = 4 : coude de l'inertie (baisse de 300 en passant à 4 groupes, 112 seulement pour le cinquième), silhouette maximale (0,437), Calinski-Harabasz maximal (551), Davies-Bouldin minimal (0,881). Aucun ne désigne 3.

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

**Vérifications.** Jointure contrôlée (794 lignes des deux côtés). Les intervalles de confiance du type le plus sûr et du plus risqué ne se recouvrent pas ; ceux des deux types individuels se recouvrent, et aucune différence de risque n'en est tirée. Le lien entre type et semaine n'est pas significatif (p = 0,094) : c'est écrit comme tel. Le seuil opérationnel de 60 jours est validé sur le fichier. Le gain est assorti d'un seuil de rentabilité calculé.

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
| Court séjour de dernière minute | Rien ne change : annulation gratuite jusqu'à la veille, mise en avant comme argument de vente |
| Long séjour individuel | Tarif dégressif à partir de la 4ᵉ nuit, petit-déjeuner inclus au-delà de 3 nuits. Aucun durcissement |
| Groupe et séminaire | Acompte de 30 % à la réservation, solde et reconfirmation à J-30 |
| Réservation très anticipée | Acompte non remboursable de 30 % **au-delà de 60 jours de délai**, ou tarif flexible plus cher au choix du client |

La règle des 60 jours est directement applicable dans le moteur de réservation : elle couvre 100 % du type, vise 221 réservations qui annulent à 40,3 % contre 20,6 % en deçà, et concentre 43 % du revenu annulé. Pour la semaine, le levier est le volume individuel, pas un changement de mix de clientèle.

**Gain.** Scénario central (la mesure comble la moitié de l'écart avec le long séjour individuel) : **20 réservations sauvées et 11 470 € de revenu chambre récupérés par an** sur le périmètre analysé, soit 10 % du revenu actuellement annulé, ou 14 400 € par tranche de 1 000 réservations. Fourchette de 5 700 € à 22 900 € selon l'efficacité réelle de l'acompte. **Seuil de rentabilité** : la mesure reste gagnante tant qu'elle ne décourage pas plus de 16 % des réservations très anticipées.

**Limites et axes d'amélioration.** Le gain repose sur une hypothèse comportementale : un acompte réduit les annulations. Aucune donnée du fichier ne permet de la tester, d'où la fourchette et le seuil de rentabilité, et un test A/B sur deux mois pour trancher. Les probabilités individuelles de la Q5 permettraient de remplacer le seuil unique de 60 jours par un seuil calibré par hôtel. Le chiffrage ne couvre que le revenu chambre, faute de données sur le prix des services et le coût d'un délogement : il sous-estime donc le gain réel.

### Q9. Les réservations à bloquer

## 4. Synthèse : la nouvelle politique commerciale

À compléter.

## 5. Structure du dépôt et reproduction

- `data/raw/` : fichiers d'origine, jamais modifiés
- `data/clean/` : fichier nettoyé commun
- `notebooks/` : un notebook par bloc de questions
- `slides/` : support de soutenance. `Q7_Q8_soutenance.pptx` couvre les questions 7 et 8, six slides avec notes de présentation

Installation : `pip install -r requirements.txt`