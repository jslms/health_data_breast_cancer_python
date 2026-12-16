# Classification du Cancer du Sein avec Python

## Contexte
Le cancer du sein est l'un des cancers les plus fréquents chez la femme. Un diagnostic précoce et fiable est crucial. Ce projet utilise un dataset médical (Wisconsin Breast Cancer Dataset) pour :
1. Explorer les caractéristiques des tumeurs (analyse exploratoire).
2. Construire un modèle de Machine Learning capable de prédire si une tumeur est **maligne** ou **bénigne**.

## Données
- **Source** : `sklearn.datasets.load_breast_cancer` (Wisconsin Breast Cancer Dataset)
- **Taille** : 569 échantillons, 30 variables (rayon, texture, périmètre, etc.)
- **Cible** : 0 = Malin, 1 = Bénin

## Outils utilisés
- **Python** (pandas, numpy, matplotlib, seaborn)
- **scikit-learn** (DecisionTreeClassifier, train_test_split, metrics)
- **Google Colab** & **GitHub**

## Résultats clés
1. **Analyse exploratoire** : Les tumeurs malignes ont tendance à avoir un rayon moyen et un périmètre plus élevés.
2. **Corrélations** : Les variables `mean radius`, `mean perimeter` et `mean area` sont fortement corrélées entre elles et avec le diagnostic.
3. **Modèle** : Un arbre de décision (profondeur max = 4) atteint une **précision (accuracy) de 94,74 %** sur les données de test.

## 🖼️ Visualisations

### Nuage de points : Rayon vs Texture
![Scatter plot](images/nuage_de_points.png)

### Matrice de corrélation
![Correlation matrix](images/matrice_correlation.png)

### Matrice de confusion
![Confusion matrix](images/matrice_de_confusion.png)

## 🚀 Comment exécuter ce projet
1. Ouvrir le notebook `01_analyse_cancer_sein.ipynb` dans Google Colab ou Jupyter.
2. Exécuter les cellules dans l'ordre.
3. Le dataset est chargé automatiquement via `scikit-learn`, aucune installation supplémentaire n'est nécessaire.

## ⚠️ Limites
- Le dataset est relativement petit (569 échantillons) et issu d'une seule région (Wisconsin).
- Le modèle est un arbre de décision simple, sans validation croisée ni optimisation des hyperparamètres.
- Ce projet est à but pédagogique et ne remplace pas un diagnostic médical professionnel.
