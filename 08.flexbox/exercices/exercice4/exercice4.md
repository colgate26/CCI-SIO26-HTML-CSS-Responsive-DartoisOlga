# Exercice 4 

| N°   | Erreur                                                       | Correction                                    |
| ---- | ------------------------------------------------------------ | --------------------------------------------- |
| 1    | `.liens` n'est pas un conteneur flex : le `display: flex` est sur `.menu`, donc seul le `<ul>` est un élément flex et les `<li>` restent empilés | ajouter `display: flex` sur `.liens`          |
| 2    | `align-item` n'existe pas (faute de frappe)                  | `align-items: center`                         |
| 3    | `gap: 10 px` : espace entre le nombre et l'unité, valeur invalide | `gap: 10px`                                   |
| 4    | `flex-wrap: wrap` placé sur `.liens li` : il doit être sur le conteneur, pas sur les éléments | déplacer sur `.liens`                         |
| 5    | Question 1 : `height: 80px` fixe, les liens qui passent à la ligne débordent de la barre | `min-height: 80px` sur `.menu`                |
| 6    | Question 2 : menu vertical avec une seule propriété          | ajouter `flex-direction: column` sur `.liens` |