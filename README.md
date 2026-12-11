# ChessPredict

Quel modèle prédit le mieux le vainqueur après 15 coups par joueur ?

![Échiquier et probabilité estimée de victoire des Blancs](partie.gif)

Le pourcentage indique la probabilité de victoire des Blancs selon la régression logistique. Dans [cette partie](https://lichess.org/3acydv1l), elle atteint 54,2 % après le 15e coup des Noirs. Les estimations intermédiaires du GIF sont indicatives.

## Résultats au 15e coup

Les trois modèles comparent les deux camps selon leur classement, la valeur des pièces restantes, le contrôle du centre et le roque. La référence consiste à choisir le joueur le mieux classé.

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
