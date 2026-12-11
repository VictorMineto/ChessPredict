# ChessPredict

**Après dix coups de chaque joueur, peut-on mieux prédire le vainqueur qu’en choisissant simplement le mieux classé ?**

Sur 2 000 parties de test, la régression logistique trouve **35 gagnants de plus**. Le classement reste l’indice le plus utile.

[Lire le notebook pas à pas](ChessPredict.ipynb) · [Rejouer la partie sur Lichess](https://lichess.org/cl62xibr)

![Évolution des chances de victoire des Blancs au fil des dix premiers tours](partie.gif)

Au huitième tour, la dame blanche prend un cavalier en c6. Après dix tours, les Blancs ont quatre points de matériel d’avance. Le modèle leur donne **68,9 % de chances de gagner**. Les Noirs finissent pourtant par l’emporter.

## Ce que le modèle voit

Chaque partie devient une ligne de quatre nombres. Voici celle de l’animation, toujours du point de vue des Blancs.

| Indice | Calcul | Valeur |
|---|---|---:|
| Classement | 1 536 moins 1 514 | +22 |
| Matériel | Un cavalier et un pion d’avance en valeur | +4 |
| Contrôle du centre | Autant de cases centrales attaquées dans chaque camp | 0 |
| Roque | Aucun des deux joueurs n’a roqué | 0 |

La régression apprend un poids pour chaque indice à partir de 8 000 parties. Elle additionne les quatre contributions et une constante, puis transforme ce score en probabilité. La section 5 du notebook refait ce calcul à la main.

## Résultats sur les 2 000 parties suivantes

| Méthode | Gagnants trouvés | Taux de réussite |
|---|---:|---:|
| Choisir le mieux classé | 1 325 | 66,25 % |
| Régression logistique | **1 360** | **68,00 %** |
| Forêt aléatoire | 1 328 | 66,40 % |

Sans les classements, la régression tombe à **56,65 %**. Choisir systématiquement les Blancs donnerait 51,90 %.

![Taux de réussite après chaque tour sur les mêmes parties de test](progression.png)

La courbe verte progresse de 66,45 % à 68 % en dix tours. Chaque point correspond à un modèle entraîné avec les seuls coups déjà joués. L’axe vertical est agrandi pour rendre les petits écarts visibles.

## Essayer soi-même

Le [notebook](ChessPredict.ipynb) contient le code, les explications et les résultats. Pour le modifier, télécharge [le dépôt](https://github.com/VictorMineto/ChessPredict/archive/refs/heads/main.zip), décompresse-le et lance ces commandes depuis son dossier avec Python 3.12.

```bash
python -m pip install -r requirements.txt
python -m jupyter lab ChessPredict.ipynb
```

Pour commencer, remplace `i = 14` par `i = 0` dans la section 5. Essaie de deviner le gagnant à partir des quatre indices avant de regarder le résultat.

## Données et limites

L’échantillon provient de [l’archive Lichess de janvier 2013](https://database.lichess.org/standard/lichess_db_standard_rated_2013-01.pgn.zst), publiée sous [CC0](https://database.lichess.org/). Le fichier fourni contient 10 000 parties tirées au hasard avec la graine 42, puis triées par date de début. Il conserve uniquement les vingt premiers demi-coups, les deux classements, l’identifiant, la date et le résultat.

Les parties nulles et celles terminées avant ou pendant le dixième tour sont exclues. Les probabilités portent donc sur des parties décisives qui dépassent ce stade. Un même joueur peut apparaître dans les deux groupes. Ces scores ne garantissent pas les mêmes performances sur les parties actuelles.
