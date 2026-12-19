# Facteurs du recours aux soins : régression de Poisson et binomiale négative

Projet académique (Master Statistique appliquée aux vivants, CIPMA). Le nombre de visites chez le médecin est une variable de comptage, souvent plus dispersée que ne l'admet la loi de Poisson. Le projet présente le cadre théorique du modèle de Poisson et de ses extensions (quasi-Poisson, binomiale négative), puis les applique à un jeu de données de santé.

## Données

Jeu `rwm1984` du package R `COUNT` : registre allemand de réforme de santé, année 1984, 3 874 individus de 25 à 64 ans (Hilbe et Greene, 2008).

- variable à expliquer : `docvis`, nombre de visites chez le médecin dans l'année
- variables explicatives : `hospvis` (jours d'hospitalisation), `age`, `outwork` (sans emploi), `female`, `kids` (enfants), `hhninc` (revenu du ménage), ainsi que `married`, `educ` et `self` dans les modèles complets

Les observations nulles, très nombreuses, ont été retirées pour adapter les données aux modèles de Poisson et binomial négatif : il reste 2 296 observations, dont 80 % servent à l'ajustement (graine 123). Les résultats portent donc sur les personnes ayant consulté au moins une fois.

## Démarche

1. Modèle de Poisson (lien logarithmique, maximum de vraisemblance) et test de surdispersion
2. Modèle quasi-Poisson : paramètre de dispersion, écarts-types corrigés
3. Modèle binomial négatif complet, puis modèle réduit retenu d'après l'AIC
4. Validation : résidus de Pearson, test de la déviance, test du rapport de vraisemblance
5. Interprétation en rapports de taux d'incidence

## Résultats principaux

- ratio de dispersion du modèle de Poisson : 9,3 (hypothèse d'équidispersion rejetée)
- ratio de dispersion de la binomiale négative : 1,43 (p = 0,26)
- chaque jour d'hospitalisation multiplie le nombre attendu de visites par 1,33 (IC à 95 % : 1,24 à 1,44)
- sans emploi : × 1,15 ; femmes : × 1,14 ; revenu du ménage : × 0,93 ; enfants : non significatif au seuil de 5 % (p = 0,058)

![Coefficients du modèle binomial négatif réduit](images/comptage-coefficients.png)

![Comparaison des trois modèles](images/comptage-comparaison-modeles.png)

## Reproduire l'analyse

Packages R : `tidyverse`, `AER`, `skimr`, `COUNT`, `MASS`, `performance`, `gtsummary`, `ggstats`.

Ouvrir `regression_comptage.Rmd` dans RStudio et le knitter. Le document écrit quelques fichiers `.txt` de sorties dans le dossier courant.

## Pour aller plus loin

Conserver les zéros et comparer la binomiale négative à un modèle zéro-inflaté ou hurdle.
