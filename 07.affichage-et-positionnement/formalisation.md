# 07 Affichage et positionnement

## 1. Différence entre `block` et `inline`

Un élément **`block`** est comme un paragraphe :

- occupe toute la largeur disponible de son parent ;
- commence toujours sur une nouvelle ligne et force un retour à la ligne après lui ;
- accepte `width`, `height`, `margin` et `padding` sur les quatre côtés.

Exemples : `<div>`, `<p>`, `<h1>`, `<ul>`, `<section>`.

Un élément **`inline`** est comme un mot dans une phrase :

- n'occupe que la largeur de son contenu ;
- se place dans le flux du texte, à côté des autres éléments en ligne ;
- ignore `width` et `height`, et les marges/paddings verticaux n'affectent pas la disposition des lignes voisines.

Exemples : `<span>`, `<a>`, `<strong>`, `<em>`.

Il existe aussi `inline-block` : l'élément se place en ligne, mais accepte `width`, `height` et les marges verticales.

## 2. Comportement d'un élément en ligne 

La valeur de `display` définit le type de boîte générée et la façon dont elle participe au flux. Un élément inline est traité comme un morceau de texte : il s'insère dans une ligne de texte dont la hauteur dépend de la `line-height` et de la police, pas de ses propres dimensions.

Donc :

- `width` et `height` sont ignorés ;
- `margin-top` et `margin-bottom` n'ont aucun effet sur la disposition ;
- le `padding` vertical s'affiche, mais ne pousse pas les éléments voisins.

## 3. Différence entre `relative` et `absolute`

|             | `position: relative`                                         | `position: absolute`                                         |
| ----------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Flux normal | L'élément reste dans le flux : sa place d'origine est conservée | L'élément est retiré du flux : les autres éléments se comportent comme s'il n'existait pas |
| Décalage    | `top`, `left`... décalent l'élément par rapport à sa position d'origine | `top`, `left`... positionnent l'élément par rapport à un ancêtre positionné |
| Taille      | Inchangée                                                    | S'ajuste à son contenu (au lieu de prendre toute la largeur) |

## 4. Position d'un élément position absolue par rapport à un autre élément

Il est positionné par rapport à son ancêtre positionné le plus proche, c'est-à-dire le premier parent dont la `position` est différente de `static` (`relative`, `absolute`, `fixed` ou `sticky`).

Si aucun ancêtre n'est positionné, l'élément se positionne par rapport au bloc conteneur initial.

## 5. Positionnement absolue pour toute la page

On n'utilise par le positionnement absolue pour toute la page pour diverse raison

- Hors du flux : les éléments ne se poussent plus les uns les autres. Un parent ne s'agrandit pas pour contenir ses enfants absolus (sa hauteur peut tomber à 0) et les chevauchements deviennent faciles.
- Pas adaptatif : les valeurs en pixels ne s'adaptent pas aux tailles d'écran, au zoom, aux changements de police ni aux contenus variables. Le responsive devient très pénible.
- Maintenance difficile : ajouter ou supprimer un élément oblige à recalculer la position de tous les autres.
- Accessibilité : l'ordre visuel peut différer de l'ordre dans le code, ce qui perturbe la navigation au clavier et les lecteurs d'écran.

Pour la mise en page, on préfère Flexbox, Grid et le flux normal. Le positionnement absolu reste adapté aux cas ponctuels : badges, infobulles, icônes superposées, menus déroulants, overlays.