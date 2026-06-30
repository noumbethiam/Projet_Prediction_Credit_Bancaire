# Prédiction d'Acceptation de Crédit Bancaire

## Description du Projet

Ce projet vise à **prédire l'acceptation ou le refus d'une demande de crédit bancaire** à partir de caractéristiques socio‑économiques et financières.  
L'objectif est de construire un modèle de classification robuste (Régression Logistique) pour aider à la prise de décision en matière d'octroi de crédit.

Le notebook suit une méthodologie complète de Data Science : analyse exploratoire, prétraitement des données, modélisation, évaluation des performances et interprétation du modèle.

## Jeu de Données

- **Source :** `Credit_Approval_Renomme.csv` (adapté du célèbre dataset UCI Credit Approval)
- **Taille :** 690 lignes, 16 colonnes
- **Types de variables :**
  - **Numériques :** `Age`, `Montant_Dette`, `Revenu`, `Nombre_Credits`, `Duree_Emploi`, `Capital`.
  - **Catégorielles :** `Genre`, `Statut_Client`, `Situation_Familiale`, `Profession`, `Niveau_Risque`, `Historique_Credit`, `Garant`, `Proprietaire`, `Nationalite`.
- **Variable cible :** `Decision_Credit` (`+` = Accepté, `-` = Refusé).

## Méthodologie et Pipeline

Le traitement des données et la modélisation ont suivi les étapes suivantes :

1. **Analyse Exploratoire (EDA)** :
   - Visualisation automatique des distributions (histogrammes, boxplots) pour les variables numériques.
   - Analyse des fréquences et des relations avec la cible pour les variables catégorielles.

2. **Prétraitement (Preprocessing)** :
   - Remplacement des valeurs manquantes encodées par `?` en `NaN`.
   - Conversion des colonnes en types appropriés (float, int).
   - Imputation des valeurs manquantes :
     - **Numériques :** Médiane.
     - **Catégorielles :** Mode.
   - Encodage des variables catégorielles en variables indicatrices (One-Hot Encoding avec `drop_first=True`).
   - Standardisation des variables numériques via `StandardScaler`.

3. **Modélisation** :
   - **Modèle :** Régression Logistique (`sklearn.linear_model.LogisticRegression`).
   - Split des données : 80% entraînement / 20% test.

4. **Évaluation** :
   - **Accuracy :** ~89,7% (train) / ~82,6% (test).
   - **Matrice de confusion** et **Rapport de classification** (Précision, Recall, F1-score).
   - **Courbe ROC** et **AUC** pour évaluer le pouvoir discriminant du modèle.

5. **Interprétation** :
   - Analyse des coefficients du modèle pour identifier les variables les plus influentes.
   - *Principaux facteurs positifs :* `Historique_Credit_t` (bon historique), `Capital`, `Revenu`.
   - *Principaux facteurs négatifs :* `Montant_Dette`, `Duree_Emploi` (chômage), `Niveau_Risque_z`.

6. **Prédiction sur un nouveau client** :
   - Simulation d’un nouveau profil client pour tester la logique métier du modèle.

## Résultats et Performances

- **Accuracy (Test) :** 82.6 %
- **AUC (ROC) :** ~0.89 (excellent pouvoir séparateur)
- Le modèle est capable de distinguer efficacement les bons des mauvais payeurs.

## Technologies Utilisées

- **Langage :** Python 3
- **Librairies principales :**
  - `pandas` & `numpy` (manipulation de données)
  - `matplotlib` & `seaborn` (visualisation)
  - `scikit-learn` (prétraitement, modélisation, évaluation)

**Auteur :** Noumbé Khary SAMB THIAM
**Mail:** sambnoumbekhary@gmail.com
**Date :** Juin 2026
