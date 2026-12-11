# ChessPredict

**Prévoit-on mieux le vainqueur après 15 coups par joueur qu’après 10 ?** La réponse dépend surtout des informations disponibles sur les joueurs.

![Gambit du roi, quinze coups et évolution des chances de victoire des Blancs](partie.gif)

Dans [cette partie](https://lichess.org/3acydv1l), les Blancs jouent le gambit du roi. Les deux camps roquent de côtés opposés. Au 14e coup, la dame blanche prend le pion f6 et la tour noire donne échec en g8. Le modèle passe alors de 48,5 % à 53,4 % en faveur des Blancs, qui finissent par gagner.

## De 10 à 15 coups

La régression logistique compare le matériel, le contrôle du centre et le roque. Une seconde version ajoute l’écart de classement entre les joueurs.

| Informations disponibles | 10 coups | 15 coups | Gain |
|---|---:|---:|---:|
| Classement seul, en choisissant le mieux classé | 66,37 % | 66,37 % | 0 |
| Position seule | 56,32 % | 60,97 % | +4,65 points |
| Position et classement | 67,95 % | 68,32 % | +0,37 point |

Avec les classements, les cinq coups supplémentaires corrigent 103 erreurs mais en introduisent 96. Le modèle trouve donc **7 gagnants de plus sur 1 891 parties**. Ce faible écart ne suffit pas à conclure à une amélioration systématique.

![Taux de réussite de la régression avec classement après chaque coup](progression.png)

La position seule devient plus informative. L’étude ne mesure pas à quel moment les joueurs quittent la théorie des ouvertures.

## Données et code

Parmi les 10 000 parties décisives initiales de [Lichess](https://database.lichess.org/) (janvier 2013, CC0), 9 386 dépassent le 15e coup des Noirs. La séparation chronologique initiale est conservée. Les 7 495 premières parties servent à l’entraînement et les 1 891 suivantes au test, quel que soit le coup étudié.

[Notebook et résultats](ChessPredict.ipynb) · [Données](parties.csv.gz)

```bash
python -m pip install -r requirements.txt
python -m jupyter lab ChessPredict.ipynb
```
