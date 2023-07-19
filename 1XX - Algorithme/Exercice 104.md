<div align="center">

[Exercice Précédent (103)](Exercice%20103) -
[Retour aux exercices 1XX](Algorithme) -
[Exercice Suivant (105)](Exercice%20105)

</div>

### Enoncé

Ecrire le minimum d’instructions qui permet à un robot "R" de monter cet escalier. Vous avez ces instructions à votre disposition :

- Avancer à droite
- Avancer à gauche
- Monter d’une case
- Descendre d’une case
- Pour Xfois Faire
    Bloc d'instructions
    Fin Pour

![Board](https://github.com/EnjoyBacon7/Algorithmique/blob/main/Exercices/1XX%20-%20Algorithme/Exo%20104/Ex104_Board.png)

Remarque :

Dans le cas de la boucle, "Pour X fois Faire...Bloc instructions...Fin Pour",
- "X" est un nombre à modifier en fonction de ce que le robot doit faire
- "Bloc d’instructions" est un bloc qui peut contenir de instructions simples (avancer, descendre, ...) mais aussi d’autres boucles si besoin

### Corrigé

```
DEBUT
    Pour 5 fois Faire
        Avancer à droite
        Monter d’une case
    Fin Pour
    Avancer à droite
FIN
```

### Nouveautés

On implémente ici le principe de boucles. Les boucles sont un principe fondamental de la programation. D'ailleurs, à un certain degré, tout fonctionne en boucle. En code, une boucle permet de condenser des parties répétitives de code, sans pour autant perdre en lisibilité.

<div align="center">

[Exercice Précédent (103)](Exercice%20103) -
[Retour aux exercices 1XX](Algorithme) -
[Exercice Suivant (105)](Exercice%20105)

</div>