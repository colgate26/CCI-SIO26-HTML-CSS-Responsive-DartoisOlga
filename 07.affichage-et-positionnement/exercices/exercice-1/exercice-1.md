

# Exercice 1

1. Rendu prévu :

```
┌───────────────────────────────────────────────────────────────────┐
│ Flux normal                                                       │  ← h1  
│                                                                   │
│                                    ┌────────────┐                 │  ← .b : fond bleu, déborde de 15px
│ Avant le texte,    [un span]  puis │  un lien   │ et du gras.     │  ← p : UNE seule ligne
│                                    └────────────┘                 │  ← .a : fond jaune
│                                                                   │
│ ┌───────────────────────────────────────────────────────────────┐ │  ← .c : bloc, 40px, vert
│ │ Un div                                                        │ │
│ ├───────────────────────────────────────────────────────────────┤ │  ← .d : bloc, 40px, vert (colle .c)
│ │ Un autre div                                                  │ │
│ └───────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────┘
```



2.

| Règle                                    | Effet visible | Pourquoi                                                     |
| ---------------------------------------- | ------------- | ------------------------------------------------------------ |
| `.a` : `width: 200px`                    | Non           | Un élément en ligne ignore la largeur.                       |
| `.a` : `height: 50px`                    | Non           | Un élément en ligne ignore la hauteur.                       |
| `.a` : `margin` gauche et droite (20px)  | Oui           | Les marges horizontales fonctionnent : elles écartent le texte. |
| `.a` : `margin` haut et bas (20px)       | Non           | Les marges verticales sont ignorées sur un élément en ligne. |
| `.a` : `background`                      | Oui           | Mais seulement derrière le texte, pas sur 200 × 50 px.       |
| `.b` : `padding` gauche et droite (15px) | Oui           | Le lien devient plus large et repousse les mots voisins.     |
| `.b` : `padding` haut et bas (15px)      | Oui à l'écran | Le fond bleu grandit, mais la ligne garde sa hauteur : il déborde sans rien repousser. |
| `.b` : `background`                      | Oui           | Il couvre le texte et son padding.                           |



3. Rendu obtenu :

```
┌───────────────────────────────────────────────────────────────────┐
│ Flux normal                                                       │  ← h1 
│                                                                   │
│ Avant le texte,                                                   │ 
│                                                                   │
│  ┌──────────────────┐                                             │  ← .a : bloc 200 × 50, marges 20px
│  │ un span          │                                             │
│  │                  │                                             │
│  └──────────────────┘                                             │
│                                                                   │
│      ┌────────────┐                                               │
│ puis │  un lien   │ et du gras.                                   │  ← bloc + .b en ligne
│      └────────────┘                                               │
│                                                                   │
│ ┌───────────────────────────────────────────────────────────────┐ │  ← .c : bloc, 40px, vert
│ │ Un div                                                        │ │
│ ├───────────────────────────────────────────────────────────────┤ │  ← .d : bloc, 40px, vert (colle .c)
│ │ Un autre div                                                  │ │
│ └───────────────────────────────────────────────────────────────┘ │
└───────────────────────────────────────────────────────────────────┘
```



4. 

| Élément            | Mode par défaut | Conséquence dans le support                                  |
| ------------------ | --------------- | ------------------------------------------------------------ |
| `h1`               | `block`         | Sur sa propre ligne, toute la largeur                        |
| `p`                | `block`         | Sur sa propre ligne, toute la largeur ; contient les éléments en ligne |
| `div` (`.c`, `.d`) | `block`         | Empilés, `height` respecté                                   |
| `span` (`.a`)      | `inline`        | Dans la ligne de texte ; `width`, `height` et marges verticales ignorés |
| `a` (`.b`)         | `inline`        | Dans la ligne de texte ; padding vertical qui déborde        |
| `strong`           | `inline`        | Dans la ligne de texte                                       |