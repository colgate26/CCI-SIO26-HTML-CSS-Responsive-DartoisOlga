# Exercice 3

Conteneur 600 px (bordure de 2 px en plus), 4 blocs de 100 px. Schéma : 1 caractère = 20 px, `.` = espace libre (arrondi pour `space-between`, `space-around` et `gap`).

| Cas                        | Calcul                                                       | Schéma                           | Avant 1er bloc | Entre blocs |
| -------------------------- | ------------------------------------------------------------ | -------------------------------- | -------------- | ----------- |
| Base                       | 600 − 4 × 100 = 200 px libres                                |                                  |                |             |
| `flex-start`               | 200 px après le dernier bloc                                 | `[ 1 ][ 2 ][ 3 ][ 4 ]..........` | 0 px           | 0 px        |
| `flex-end`                 | 200 px avant le premier bloc                                 | `..........[ 1 ][ 2 ][ 3 ][ 4 ]` | 200 px         | 0 px        |
| `center`                   | 200 / 2                                                      | `.....[ 1 ][ 2 ][ 3 ][ 4 ].....` | 100 px         | 0 px        |
| `space-between`            | 200 / 3 intervalles                                          | `[ 1 ]...[ 2 ]...[ 3 ]....[ 4 ]` | 0 px           | ≈ 66,67 px  |
| `space-around`             | 200 / 4 = 50 px par bloc (25 de chaque côté)                 | `.[ 1 ]..[ 2 ]..[ 3 ]..[ 4 ].`   | 25 px          | 50 px       |
| `space-evenly`             | 200 / 5 espaces                                              | `..[ 1 ]..[ 2 ]..[ 3 ]..[ 4 ]..` | 40 px          | 40 px       |
| `flex-start` + `gap: 30px` | gaps : 3 × 30 = 90 ; occupé : 400 + 90 = 490 ; reste : 600 − 490 = 110 px à droite | `[ 1 ].[ 2 ].[ 3 ].[ 4 ]......`  | 0 px           | 30 px       |