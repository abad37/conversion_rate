# 🏆 Challenge Taux de Conversion — Machine Learning (Certification)

Ce projet a été réalisé dans le cadre de ma certification Data Science.  
Il s’agit d’un challenge de type **Kaggle**, où l’objectif est de prédire si un visiteur d’un site web s’abonnera à une newsletter, en maximisant la **F1-score**.

---

## 📂 Structure du projet

- `02-Conversion_rate_challenge_FR_v2.ipynb` → Notebook principal (EDA, preprocessing, modèles, optimisation, soumission)
- `data_train.csv` → Données d’entraînement (avec la cible)
- `data_test.csv` → Données de test (sans la cible, utilisée pour soumission)
- `submission_xxx.csv` → Exemple(s) de fichier(s) de soumission générés
- `requirements.txt` → Liste des dépendances Python
- `README.md` → Ce fichier

---

## 🚀 Étapes principales

1. **Exploration & Prétraitement**
   - Analyse des données (valeurs manquantes, types, balance des classes)
   - Encodage des variables catégorielles (One-Hot)
   - Normalisation des variables numériques
   - Gestion du déséquilibre des classes via `class_weight` et **SMOTE**

2. **Modélisation**
   - Régression Logistique
   - Random Forest
   - Gradient Boosting
   - XGBoost (si disponible)
   - Optimisation par **RandomizedSearchCV**
   - Ajustement du **seuil de décision** pour maximiser la F1-score
   - **Stacking** des meilleurs modèles

3. **Évaluation**
   - Métriques : F1, précision, rappel, exactitude, ROC-AUC
   - Matrice de confusion
   - Importance des variables par permutation

4. **Soumission**
   - Génération d’un fichier `submission.csv` au format attendu :
     ```
     Id,Prediction
     1,0
     2,1
     3,0
     ```
   - Utilisé pour la notation externe et la construction d’un leaderboard.

---

## 📊 Résultats

- **F1-score optimisée** grâce à l’ajustement du seuil
- Variables clés identifiées : (à compléter selon ton dataset → ex. `device`, `country`, `time_on_page`)
- Recommandations business possibles :
  - Améliorer l’UX mobile si les utilisateurs mobiles convertissent plus
  - Travailler le contenu pour augmenter le temps passé sur le site
  - Optimiser les sources d’acquisition performantes

---

## ⚙️ Installation

Cloner le dépôt :
```bash
git clone https://github.com/ton-compte/conversion-challenge.git
cd conversion-challenge
