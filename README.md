# ChessPredict

Quel modèle prédit le mieux le vainqueur après 15 coups par joueur ?

![Échiquier et probabilité estimée de victoire des Blancs](partie.gif)

## Calcul de la probabilité de victoire

Le vecteur $x$ regroupe les écarts de classement, de matériel, de contrôle du centre et de roque, calculés dans le sens Blancs moins Noirs. La régression logistique apprend un poids par variable et une constante $b$.

$$
s = w^\top x + b
\qquad
P(\text{victoire des Blancs}\mid x)=\frac{1}{1+e^{-s}}
$$

La sigmoïde transforme le score $s$ en probabilité. Un score positif favorise les Blancs, un score négatif favorise les Noirs. Un score nul donne des chances égales aux deux camps.

Seule la prédiction au 15e coup a été évaluée. Les valeurs intermédiaires du GIF sont indicatives.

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
