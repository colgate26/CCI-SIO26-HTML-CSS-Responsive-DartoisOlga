# Exercice 2

3. 

|                                                     | `inline`                                              | `inline-block`                                    | `block`                                                      |
| --------------------------------------------------- | ----------------------------------------------------- | ------------------------------------------------- | ------------------------------------------------------------ |
| Retour à la ligne avant / après                     | Non                                                   | Non                                               | Oui, avant et après                                          |
| Effet de `width` / `height`                         | Ignorés (taille = celle du texte)                     | Respectés                                         | Respectés                                                    |
| Effet de `margin-top` / `margin-bottom`             | Aucun                                                 | Oui : la ligne grandit                            | Oui, mais deux marges voisines fusionnent (10 px entre deux étiquettes, pas 20) |
| Effet du `padding` vertical sur les lignes voisines | Aucun : le fond déborde et peut recouvrir les voisins | Oui : il compte dans la hauteur, la ligne grandit | Oui : il compte dans la hauteur, l'étiquette suivante est repoussée |



4. Il faut `inline-block`, car il place les liens côte à côte comme `inline` tout en respectant `height: 40px` comme `block`. Avec `inline`, la hauteur serait ignorée (17 px), et avec `block`, les liens s'empileraient les uns sous les autres.