<div align="center">

[Retour aux exercices 4XX](Entrees%20Sorties)

</div>

### Enoncé

- Dans un programme, afficher à l’écran « Bonjour » sans passer par une variable.
- Compléter votre programme en saisissant au clavier l’année en cours. Cette valeur est à stocker dans une variable déclarée. Enfin afficher cette valeur à l’écran.
- Si la valeur 2021 est saisie, afficher à l’écran « L’annee en cours est 2021 ». C’est-à-dire afficher un texte avec la valeur entière saisie. Mettre un passage à la ligne.
- Afficher l’opposé de l’entier saisi précédemment avec un passage à la ligne.
- Compléter votre programme, en déclarant 3 entiers (nommés note1, note2, note3) et 1 réel (nommé moyenne). Saisir les trois entiers. Calculer la moyenne correspondante et affectant le résultat à la variable dédiée. Afficher, toutes les données en jeu : celles saisies et celle calculée.

### Corrigé

```c
#include <stdio.h>

int main() {

    printf("Bonjour\n");

    int annee;

    printf("Entrez l'annee en cours : ");
    scanf("%d", &annee);
    printf("L'annee en cours est %d\n", annee);

    annee = annee * -1;
    printf("L'opposé est %d\n", annee);

    int note1, note2, note3;
    float moyenne;

    printf("Entrez les trois notes ainsi: 1-2-3\n");
    scanf("%d-%d-%d", &note1, &note2, &note3);

    moyenne = (float)(note1 + note2 + note3) / 3;

    printf("Les notes sont %d, %d et %d\n", note1, note2, note3);
    printf("La moyenne est %.2f\n", moyenne);

    return 0;
}
```

### Nouveautés

### Explications

#### stdio.h

```c 
#include <stdio.h>
```

Lorsque le programme est compilé par l'ordinateur, quand il voit un `#include`, il va chercher le fichier dont le nom suit et va remplacer la ligne où est le `#include` avec ce fichier. Ici, en ajoutant le fichier `stdio.h` ("standard input/output" en long) on obtient accès à des fonctions d'entrées et sorties qui permettent, en bref, d'afficher des choses à l'écran et de lire des choses au clavier. On peut aussi lire et écrire dans des fichiers, mais c'est un peu plus compliqué.

```c
printf("Bonjour\n");
```

Printf est une fonction qui permet d'afficher des choses à l'écran. Elle est définie dans le fichier stdio.h. Elle prend en paramètre une chaîne de caractères qui contient le texte à afficher.
`\n` est un caractère spécial qui indique un retour à la ligne. C'est comme si on appuyait sur "Entrée" sur le clavier. Dès que l'on voit "\" dans une chaîne de caractères, on sait que c'est un caractère spécial. On peut aussi mélanger des chaînes de caractères et des variables dans un printf:

```c
printf("L'annee en cours est %d\n", annee);
```

On ne met pas de "&" ici car on ne veut pas imprimer l'adresse (l'endroit mémoire) mais la valeur de la variable.
    

```c
scanf("%d", &annee);
```

Scanf est une fonction dans stdio.h qui permet d'écouter les entrées au clavier jusqu'à ce que l'utilisateur appuie sur "Entrée". "Scanf" veut dire "scan formatted" (scan formaté). Il prend en paramètre une chaîne de caractères qui indique le format de ce que l'on veut lire .Ici, on dit "%d", ce qui veut dire que l'on veut lire un nombre. On peut utiliser "%c" pour un caractère ou "%f" pour un nombre à virgule. Il faut ensuite préciser où on veut stocker cet entier. Le C est un langage de bas niveau, donc il faut souvent tout faire soi-même. En l'occurence on veut stocker l'entrée de l'utilisateur à l'endroit où on a réservé la mémoire quand on a fait `int annee;`. D'où le "&" qui indique l'endroit mémoire plutôt que la valeur.

#### int main()

```c
int main() {
```

La fonction main() est la fonction principale du programme. C'est elle qui est appelée en premier lorsque le programme est lancé.(fonction = sous programme = bloc de code qui peut être exécuté).
`int` indique ce que la fonction va rendre (la réponse, en quelque sorte) (note le "return 0;" à la fin de la fonction).
`()` dans ces parenthèses on va fournir les variables que le sous programme pourrait utiliser, on appelle ça des paramètres.
`{` ici on ouvre le bloc de code de la fonction, c'est à dire tout ce qui va être exécuté lorsque la fonction est appelée.

#### Les variables

```c
int annee;
```

Ceci une déclaration d'une variable en tant qu'entier (int). Cette ligne va réserver quelque part dans la mémoire de l'ordinateur 4 octets (ou 32 bits). Sur 32 bits, on peut stocker 2^32 valeurs différentes, soit 4 294 967 296 valeurs différentes. Donc de -2 147 483 648 à 2 147 483 647. Pour stocker des nombres plus grands, il faut utiliser des longs (long) ou des longs longs (long long) comme ceci: 

```c
long long monGrandEntier;
```

Ainsi, on réserve 8 octets (64 bits) pour stocker des nombres de -9 223 372 036 854 775 808 à 9 223 372 036 854 775 807


<div align="center">

[Retour aux exercices 4XX](Entrees%20Sorties)

</div>