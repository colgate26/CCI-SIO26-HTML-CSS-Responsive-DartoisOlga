# Exercice 4



|      | Défaut                                                       | Cause                                                        | Correction                                   |
| ---- | ------------------------------------------------------------ | ------------------------------------------------------------ | -------------------------------------------- |
| 1    | Titre et début du texte cachés                               | `.entete` en `position: absolute` : il sort du flux et le contenu passe dessous | Supprimer `position`, `top`, `left`, `width` |
| 2    | Le menu dépasse du fond de l'en-tête                         | `height: 80px` fixe, plus court que le contenu               | Supprimer `height`                           |
| 3    | Fin de page cachée                                           | `.pied` en `position: fixed` : il sort du flux et recouvre le contenu | Supprimer `position` et `bottom`             |
| 4    | Liens de navigation qui chevauchent le texte, zones mal dimensionnées | `display: inline` : le padding vertical déborde sans changer la hauteur de la ligne | `display: inline-block`                      |
| 5    | Encart par-dessus le texte                                   | `.encart` en `position: absolute` avec `top: 120px` : il est placé sans tenir compte du texte | Supprimer `position`, `top`, `right`         |
| 6    | Pied trop large, barre horizontale                           | `width: 100%` + `padding: 20px` = 100 % + 40 px              | Supprimer `width: 100%`                      |
| 7    | Étiquette étroite (32 px)                                    | `width: 100px` ignorée sur un élément en ligne.              | `display: inline-block`                      |



