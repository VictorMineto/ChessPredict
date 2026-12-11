# ChessPredict

Quel modèle prédit le mieux le vainqueur après 15 coups par joueur ?

![Échiquier et probabilité estimée de victoire des Blancs](partie.gif)

## Calcul de la probabilité de victoire

La régression logistique estime la probabilité que les Blancs gagnent une partie décisive. Elle calcule un score $s$ puis lui applique la fonction sigmoïde.

$$
s = b + w^\top x
\qquad
P(\text{victoire des Blancs}\mid x)=\frac{1}{1+e^{-s}}
$$

Les quatre composantes de $x$ sont calculées en soustrayant la valeur des Noirs à celle des Blancs. Les coefficients appris sur les 7 495 parties d’entraînement sont arrondis ici.

| Variable | Écart au 15e coup du [GIF](https://lichess.org/3acydv1l) | Poids | Contribution au score |
|---|---:|---:|---:|
| Classement | −46 | 0,004518 | −0,2078 |
| Matériel | +1 point | 0,187531 | +0,1875 |
| Contrôle du centre | +1 case | 0,063662 | +0,0637 |
| Roque | 0 | 0,142387 | 0 |

Avec la constante $b \approx 0{,}1243$, le calcul donne

$$
s \approx 0{,}1243 - 0{,}2078 + 0{,}1875 + 0{,}0637 = 0{,}1677
$$

$$
P(\text{victoire des Blancs}\mid x) \approx \frac{1}{1+e^{-0{,}1677}} \approx 54{,}2\,\%
$$

Après **1. e4 e5**, seul le classement distingue les deux camps. Le score est négatif ($s \approx -0{,}0835$), soit **47,9 %** pour les Blancs. Au 15e coup, le matériel et le contrôle du centre compensent le retard au classement. Le score passe au-dessus de zéro, ce qui correspond à une probabilité supérieure à 50 %.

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
