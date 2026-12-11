# ChessPredict

Après dix coups de chaque joueur, la position sur l’échiquier aide-t-elle à prédire le vainqueur ?

Sur 2 000 parties de test, la régression logistique trouve **35 gagnants de plus** qu’en choisissant systématiquement le joueur le mieux classé.

![Défense scandinave et évolution de la probabilité de victoire des Blancs](partie.gif)

Au huitième coup, la dame blanche prend un cavalier en c6. Deux coups plus tard, le modèle estime les chances de victoire des Blancs à 68,9 %. [Les Noirs remportent pourtant la partie.](https://lichess.org/cl62xibr)

## Résultats

Le modèle compare le classement des joueurs, la valeur de leurs pièces, leur contrôle du centre et le roque de chaque camp.

| Méthode | Gagnants bien prédits | Taux de réussite |
|---|---:|---:|
| Joueur le mieux classé | 1 325 | 66,25 % |
| Forêt aléatoire | 1 328 | 66,40 % |
| Régression logistique | **1 360** | **68,00 %** |

Sans les classements, la régression tombe à **56,65 %**. La position apporte donc un complément d’information, mais le niveau des joueurs reste l’indice le plus utile.

![Taux de réussite après chaque coup, de 66,45 % à 68 %](progression.png)

## Données et code

Les 10 000 parties proviennent de [Lichess](https://database.lichess.org/) (janvier 2013, CC0). Seules les parties décisives ayant dépassé dix coups par joueur sont retenues. Les 8 000 premières servent à l’entraînement et les 2 000 suivantes au test.

[Notebook avec les résultats](ChessPredict.ipynb) · [Données](parties.csv.gz)

```bash
python -m pip install -r requirements.txt
python -m jupyter lab ChessPredict.ipynb
```
