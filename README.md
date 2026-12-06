# Régression linéaire simple : California Housing Dataset

Notebook Jupyter réalisé dans le cadre de la formation Simplon (compétence C8 : paramétrer un service d'intelligence artificielle).

## Objectif

Prédire la valeur médiane des logements (`MedHouseVal`, en centaines de milliers de dollars) à partir d'une seule caractéristique, le revenu médian du quartier (`MedInc`), sur les 20 640 exemples du California Housing Dataset.

## Contenu

Le notebook `regression_lineaire_california.ipynb` suit ces étapes :

1. Importation des librairies
2. Chargement et description des données (`fetch_california_housing()`, `DESCR`)
3. Création des tableaux Numpy `x` (MedInc) et `y` (MedHouseVal)
4. Calcul du coefficient de corrélation
5. Régression linéaire avec `LinearRegression()`
6. Calcul de l'erreur quadratique moyenne et du coefficient de détermination R²
7. Graphique : points, droite de régression et son équation, légendes des axes, RMSE et R² dans le titre

## Résultats

| Mesure | Valeur |
|---|---|
| Corrélation entre x et y | 0,6881 |
| Coefficient directeur | 0,4179 |
| Ordonnée à l'origine | 0,4509 |
| MSE | 0,7011 |
| RMSE | 0,8373 |
| R² | 0,4734 |

## Lancer le notebook

```
pip install numpy matplotlib scikit-learn jupyterlab
python -m jupyterlab regression_lineaire_california.ipynb
```
