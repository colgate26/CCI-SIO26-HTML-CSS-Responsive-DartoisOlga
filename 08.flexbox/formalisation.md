# 08 Flexbox

## 1. Quels problèmes permet-il de résoudre ?

Flexbox sert à disposer des éléments en une dimension (une ligne ou une colonne) à l'intérieur d'un conteneur. Il règle des problèmes de centrage, d'alignement, de repartition de l'espage, etc.

## 2. Quelle différence existe-t-il entre l'axe principal et l'axe transversal ?

L'axe principal est le sens dans lequel les éléments se suivent (`flex-direction`). L'axe transversal lui est perpendiculaire.

- `row` (défaut) : principal horizontal, transversal vertical.
- `column` : l'inverse.

## 3. Quelle différence existe-t-il entre `justify-content` et `align-items` ?

- `justify-content` répartit les éléments sur l'axe principal.
- `align-items` les aligne sur l'axe transversal.

## 4. Comment répartir plusieurs éléments sur une ligne ?

Avec `justify-content` :

| Valeur          | Résultat                                                     |
| --------------- | ------------------------------------------------------------ |
| `space-between` | Premier et dernier élément collés aux bords, espaces égaux entre les éléments |
| `space-around`  | Espace égal autour de chaque élément (les bords reçoivent une demi-part) |
| `space-evenly`  | Tous les espaces sont identiques, y compris aux bords        |

## 5. Comment permettre aux éléments de revenir à la ligne lorsque l'espace manque ?

Par défaut, Flexbox met tout sur une seule ligne (`flex-wrap: nowrap`) : si la place manque, les éléments rétrécissent, puis débordent. Pour qu'ils passent à la ligne suivante :

Chaque élément garde alors sa largeur de base, et ceux qui ne tiennent plus vont sur une nouvelle ligne. Avec plusieurs lignes, `align-content` répartit les lignes entre elles sur l'axe transversal, alors que `align-items` aligne les éléments à l'intérieur de chaque ligne.

`flex-flow: row wrap;` est le raccourci de `flex-direction` et `flex-wrap`.