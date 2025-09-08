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
