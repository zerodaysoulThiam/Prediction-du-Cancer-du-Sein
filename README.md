# 🔬 Prédiction du Cancer du Sein - Analyse Comparative de Modèles de Machine Learning

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue.svg)](https://www.python.org/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.0%2B-orange.svg)](https://scikit-learn.org/)
[![Kaggle](https://img.shields.io/badge/Kaggle-Dataset-20BEFF.svg)](https://www.kaggle.com/uciml/breast-cancer-wisconsin-data)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/votre-username/breast-cancer-prediction.svg?style=social)](https://github.com/votre-username/breast-cancer-prediction/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/votre-username/breast-cancer-prediction.svg?style=social)](https://github.com/votre-username/breast-cancer-prediction/network/members)
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/votre-username/breast-cancer-prediction/blob/main/breast_cancer_prediction.ipynb)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

## 📋 Table des Matières
- [Aperçu du Projet](#aperçu-du-projet)
- [Jeu de Données](#jeu-de-données)
- [Méthodologie](#méthodologie)
- [Modèles Testés](#modèles-testés)
- [Résultats](#résultats)
- [Visualisations](#visualisations)
- [Installation et Utilisation](#installation-et-utilisation)
- [Améliorations Futures](#améliorations-futures)

---

## 🎯 Aperçu du Projet

Ce projet vise à **prédire le diagnostic du cancer du sein** (malin ou bénin) à partir de caractéristiques extraites d'images numérisées de masses tumorales. L'objectif est de comparer les performances de différents algorithmes de classification supervisée pour identifier le modèle le plus performant.

### Points Forts
- ✅ **Prétraitement complet** : Normalisation, détection des outliers, sélection de features
- ✅ **4 modèles de classification** : Arbre de Décision, KNN, Régression Logistique, SVM
- ✅ **Optimisation rigoureuse** : GridSearchCV avec validation croisée (3 folds)
- ✅ **Évaluation multi-métriques** : Accuracy, AUC, Kappa, MCC, matrice de confusion
- ✅ **Visualisations** : Heatmap de corrélation, courbes ROC, courbes Lift

---

## 📊 Jeu de Données

Le jeu de données provient du **Wisconsin Breast Cancer Dataset** disponible sur Kaggle.

| Caractéristique | Description |
|----------------|-------------|
| **Source** | University of Wisconsin Hospitals, Madison |
| **Échantillons** | 569 observations |
| **Caractéristiques** | 30 features numériques (moyenne, erreur standard, pire valeur) |
| **Classes** | 2 classes : Malin (212) et Bénin (357) |
| **Type** | Classification binaire supervisée |

### Distribution des Classes

Bénin (M) : ████████████████████████████████████████ 357 (62.7%)
Malin (B) : █████████████████████████████ 212 (37.3%)


[🔗 Voir la source sur Kaggle](https://www.kaggle.com/uciml/breast-cancer-wisconsin-data)

---

## ⚙️ Méthodologie

### Étapes du Projet

1. **Exploration des Données**
   - Analyse descriptive
   - Visualisation des corrélations
   - Identification des features discriminantes

2. **Prétraitement**
   - Division train/test (80/20)
   - Normalisation avec MinMaxScaler
   - Gestion des valeurs aberrantes

3. **Optimisation des Hyperparamètres**
   - GridSearchCV avec validation croisée (3 folds)
   - Recherche des meilleurs paramètres pour chaque modèle

4. **Évaluation**
   - Accuracy
   - Matrice de confusion
   - Rapport de classification (précision, recall, F1-score)
   - AUC-ROC
   - Coefficient Kappa
   - Coefficient de corrélation de Matthews (MCC)

---

## 🤖 Modèles Testés

| Modèle | Description | Hyperparamètres Optimisés |
|--------|-------------|--------------------------|
| **🌳 Arbre de Décision** | Classification basée sur des règles de décision | `max_depth`, `criterion` |
| **👥 KNN** | K plus proches voisins | `n_neighbors`, `weights` |
| **📈 Régression Logistique** | Modèle linéaire probabiliste | `C`, `penalty`, `solver` |
| **🎯 SVM** | Machines à vecteurs de support | `C`, `gamma`, `kernel` |

---

## 📈 Résultats

### Comparaison des Performances

| Modèle | Accuracy | AUC | Kappa | MCC | Temps (s) |
|--------|----------|-----|-------|-----|----------|
| **Régression Logistique** | **0.982** | **0.981** | **0.963** | **0.963** | 0.12 |
| SVM | 0.974 | 0.970 | 0.944 | 0.944 | 0.08 |
| KNN | 0.965 | 0.963 | 0.925 | 0.925 | 0.05 |
| Arbre de Décision | 0.939 | 0.932 | 0.869 | 0.869 | 0.03 |

### Matrices de Confusion

 Références
Jeu de données : [Breast Cancer Wisconsin (Diagnostic) Data Set](https://archive.ics.uci.edu/ml/datasets/Breast+Cancer+Wisconsin+(Diagnostic))

Documentation : [scikit-learn User Guide](https://scikit-learn.org/stable/user_guide.html)


