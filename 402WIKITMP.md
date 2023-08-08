## Exercice 402

Cette exercice nous apprend deux choses:

### Le typage des variables est assez superficiel

Deux variables de types différents ne verront que deux différences :

 - La taille de l'espace réservé à chaque variable (en octets) en mémoire
 - Ce que le débugger va considérer une erreur.
 (Essayez de changer le type de la variable monChar en int et de voir ce que ça donne. Normalement, le débugger n'affiche plus de warning et tout fonctionne de la meme manière)

### Le fonctionnement des caractères en C

En fait, un caractère est stocké en mémoire comme un entier. (la mémoire d'un ordi ce sont juste des chiffres en binaire) Et chaque caractère est associé à un entier. Par exemple, le caractère 'A' est associé à l'entier 65. Le caractère 'B' est associé à l'entier 66, etc... On appelle ça le code ASCII. (https://fr.wikipedia.org/wiki/American_Standard_Code_for_Information_Interchange)

#### Ainsi, pour répondre aux questions de l'exercice:

 - Pour les valeurs de 97 à 122 (soit une plage de 26 valeurs) on imprime les lettres de l'alphabet en minuscule. (Les majuscules sont de 65 à 90)
 - Pour les caractères spéciaux:



