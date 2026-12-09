# Exercice 3



| Consigne                                                     | `position` | Référentiel                                                  | Explication                                                  |
| ------------------------------------------------------------ | ---------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1. `.carte` : 300 px de large, bordure, fond, dans le flux   | `relative` | Sa propre place d'origine (aucun décalage n'est demandé, elle ne bouge donc pas) | `relative` garde la carte dans le flux normal, et elle devient le repère du badge. `box-sizing: border-box` fait que les 300 px comprennent la bordure et le padding. |
| 2. `.badge` : coin haut droit, à 10 px du haut et de la droite | `absolute` | La carte : son ancêtre positionné le plus proche             | `top: 10px` et `right: 10px` se comptent depuis la carte. Où que soit la carte dans la page, le badge la suit. |
| 3. `.badge` : ne décale pas le contenu                       | `absolute` | (même réponse que la 2)                                      | `absolute` retire le badge du flux : les autres éléments se placent comme s'il n'existait pas. |
| 4. `.bandeau` : visible en bas pendant le défilement         | `fixed`    | La fenêtre                                                   | Il ne suit pas le défilement de la page. `padding-bottom: 40px` sur `body` (la hauteur du bandeau) évite qu'il cache la fin du contenu. |
| 5. `.decale` : 20 px à droite, 10 px en bas, sans bouger les voisins | `relative` | Sa propre position d'origine                                 | `left` et `top` décalent le texte depuis sa place normale, mais cette place reste réservée : les voisins ne bougent pas. |

