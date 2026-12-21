# Exercice 2 

Gap de 20 px : 2 × 20 = 40 px pris par les espaces. Valeurs prédites par calcul ; colonnes « Mesuré » à remplir avec l'inspecteur.

| Conteneur | Colonnes           | Calcul                                                       | À 600 px (prédit) | Débordement 600 px | À 400 px (prédit)    | Débordement 400 px |
| --------- | ------------------ | ------------------------------------------------------------ | ----------------- | ------------------ | -------------------- | ------------------ |
| A         | `repeat(3, 200px)` | 3 × 200 + 40 = 640                                           | 200 / 200 / 200   | oui (+40 px)       | 200 / 200 / 200      | oui (+240 px)      |
| B         | `repeat(3, 33%)`   | 33 % de 600 = 198 ; de 400 = 132 ; le gap s'ajoute           | 198 / 198 / 198   | oui (+34 px)       | 132 / 132 / 132      | oui (+36 px)       |
| C         | `repeat(3, 1fr)`   | (600 − 40) / 3 ; (400 − 40) / 3                              | 186,67 chacune    | non                | 120 chacune          | non                |
| D         | `200px 1fr 2fr`    | libre = 600 − 40 − 200 = 360 (1fr = 120) ; à 400 : 160 (1fr = 53,33) | 200 / 120 / 240   | non                | 200 / 53,33 / 106,67 | non                |

Conclusion : `px` et `%` débordent (le `%` ignore le gap), `fr` ne déborde pas.