# 09 CSS Grid

## 1. Comment fonctionne CSS Grid ?

CSS Grid est un système de mise en page en deux dimensions : lignes et colonnes en même temps. Tu déclares une grille sur un conteneur, et ses enfants directs se placent automatiquement dans les cases.

```css
.grille {
    display: grid;
    grid-template-columns: 200px 200px;   /* 2 colonnes */
    gap: 10px;                            /* espace entre les cases */
}
```

- Le conteneur reçoit `display: grid` et décrit les colonnes (`grid-template-columns`) et éventuellement les lignes (`grid-template-rows`).
- Les éléments (enfants directs) remplissent les cases de gauche à droite, puis ligne par ligne. Les lignes se créent automatiquement si besoin.
- Un élément peut occuper plusieurs cases avec `grid-column` et `grid-row`.

## 2. Grid ou Flexbox ?

D'abord, ce que c'est et à quoi ça sert :

- Flexbox aligne des éléments sur un seul axe à la fois, en ligne ou en colonne. Il sert à répartir l'espace dans une rangée : barre de navigation, boutons côte à côte, centrage d'un élément.
- Grid organise des éléments sur deux axes à la fois. Il sert à construire la structure d'une page ou d'une galerie : en-tête, menu latéral, contenu, pied de page, cartes alignées en lignes et colonnes.

Les différences :

|                          | Flexbox                                          | Grid                                                         |
| ------------------------ | ------------------------------------------------ | ------------------------------------------------------------ |
| Dimensions               | une (ligne ou colonne)                           | deux (lignes et colonnes)                                    |
| Point de départ          | le contenu : les éléments décident de leur place | la grille : tu définis la structure, puis tu y places les éléments |
| Alignement entre rangées | chaque ligne wrappée se règle séparément         | les colonnes restent alignées sur toutes les lignes          |
| Usage typique            | composants (menu, barre d'outils)                | mise en page globale, galeries                               |

Ils se combinent bien : Grid pour la structure de la page, Flexbox à l'intérieur de chaque zone.

## 3. Créer une grille de trois colonnes

```css
.grille {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr;
    gap: 10px;
}
```

Avec `repeat()`, plus court :

```css
grid-template-columns: repeat(3, 1fr);
```

Les enfants se répartissent sur trois colonnes de largeur égale, puis passent à la ligne suivante tous les trois éléments.

## 4. L'unité `fr`

`fr` signifie « fraction » de l'espace libre du conteneur. C'est une unité propre à Grid.

```css
grid-template-columns: 1fr 2fr 1fr;
```

L'espace disponible est partagé en 1 + 2 + 1 = 4 parts : la colonne du milieu prend 2/4 de la largeur, les deux autres 1/4 chacune. Avec un conteneur de 800 px, cela donne 200 px, 400 px et 200 px.

On peut la mélanger avec des tailles fixes : `200px 1fr` donne une colonne de 200 px, et la seconde prend tout le reste. L'espace pris par le `gap` est retiré avant le partage.

## 5. Comment fonctionne `minmax()` ?

`minmax(min, max)` définit une taille qui reste entre un minimum et un maximum. On l'utilise dans `grid-template-columns` ou `grid-template-rows`.

```css
grid-template-columns: repeat(3, minmax(150px, 1fr));
```

Chaque colonne fait au moins 150 px et grandit jusqu'à `1fr` quand il y a de la place. Si le conteneur devient trop étroit, les colonnes ne descendent jamais sous 150 px (et la grille peut déborder).

Combiné avec `auto-fit`, on obtient une grille responsive sans media query :

```css
grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
```

Le navigateur place autant de colonnes d'au moins 150 px que la largeur le permet, et les répartit sur toute la largeur.