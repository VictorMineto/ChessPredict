# ChessPredict

Quel modèle prédit le mieux le vainqueur après 15 coups par joueur ?

![Échiquier et probabilité estimée de victoire des Blancs](partie.gif)

## Comment fonctionne le modèle ?

La régression logistique compare les Blancs et les Noirs en tenant compte du classement, de la valeur des pièces restantes, du contrôle du centre et du roque. À partir des parties d’entraînement, elle apprend le poids de chaque critère. Elle combine ensuite ces écarts en un score qu’elle transforme en probabilité de victoire des Blancs. Au-dessus de 50 %, elle prédit une victoire des Blancs.

Dans [la partie du GIF](https://lichess.org/3acydv1l), les Blancs ont 46 points de classement de moins. Après 1. e4 e5, les trois autres critères sont à égalité, d’où une estimation de **47,9 %**. Au 15e coup, leur avantage matériel et leur meilleur contrôle du centre font passer cette estimation à **54,2 %**.

Seules les positions après le 15e coup des Noirs ont servi à entraîner et à tester le modèle. Les estimations précédentes sont indicatives.

## Résultats au 15e coup

Les trois modèles utilisent les mêmes critères. La règle de référence choisit le joueur le mieux classé.

| Méthode | Gagnants trouvés sur 1 891 | Taux de réussite |
|---|---:|---:|
| Régression logistique | **1 292** | **68,32 %** |
| Arbre de décision | 1 287 | 68,06 % |
| Forêt aléatoire | 1 269 | 67,11 % |
| Classement seul | 1 255 | 66,37 % |

La régression logistique trouve 37 gagnants de plus que la règle de référence. Seules cinq prédictions correctes la séparent de l’arbre de décision sur cet échantillon.

## Données

Les 9 386 parties de [Lichess](https://database.lichess.org/) (janvier 2013, CC0) ont toutes dépassé 15 coups par joueur et se sont terminées par une victoire. Les 7 495 premières servent à l’entraînement et les 1 891 suivantes au test.

[Notebook et résultats](ChessPredict.ipynb) · [Données](parties.csv.gz)

```bash
python -m pip install -r requirements.txt
python -m jupyter lab ChessPredict.ipynb
```
