<div align="center">

[Exercice Précédent (104)](Exercice%20104) -
[Retour aux exercices 1XX](Algorithme) -
[Exercice Suivant (106)](Exercice%20106)

</div>

### Enoncé

Ecrire un DTI et un algorithme (avec une boucle) qui affiche 20 entiers saisis. Chacun est compris dans l’intervalle [-55 ; 100]

### Corrigé

Pas de DTI pour l'instant (cf. [README](Algorithmique#Exercices-non-faits))

```
DEBUT
    Pour 20 fois Faire
        AFFICHER “Entrez un nombre: “
        ENTIER valeur ← SAISIE
        TANT QUE valeur > 100 OU valeur < -55
            AFFICHER “Ce nombre n’est pas valide réessayez: “
            ENTIER valeur ← SAISIE
            AFFICHER “Le nombre saisi est ” valeur
        FIN TANT QUE
    Fin Pour
FIN
```

### Nouveautés

Cet exercice introduit une boucle dans une boucle. Ce n'a jamais été vu, et c'est bien de montrer que c'est bien possible. Il présente aussi le principe de blindage de données, c'est à dire le fait de vérifier que les données saisies sont valides. C'est important lorsque le programme s'attend à une sorte de format de saisie. Si l'utilisateur n'entre pas le bon format, il faut pouvoir en être conscient. Le "TANT QUE" est une instruction qui se répètera *tant que* la condition est vraie.

<div align="center">

[Exercice Précédent (104)](Exercice%20104) -
[Retour aux exercices 1XX](Algorithme) -
[Exercice Suivant (106)](Exercice%20106)

</div>