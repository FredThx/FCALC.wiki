# Utilisation de la calculatrice

C'est une calculatrice RPN (Notation Polonaise (R)Inverse).

Pour obtenir `1+2=3` tapez :

1 

2

`+`

Chaque fonction (comme `+`) prend dans la stack et renvoie dans la stack.

## Interface
### Clavier
Le plus souvent une fonction est liée à un raccorcis clavier : voir infobulle sur le bouton.
### Souris
En plus de l'utilisation classique de la souris :
* Double-Click gauche sur une valeur : copie l’élément sur la dernière ligne
* Double-Click droit : supprime l'élément
* Drad-and drop : déplace un élément
### Détails On | Off
Permet de visualiser l'origine d'une valeur et non pas uniquement la valeur
## Fonction de manipulation de stack
* Undo : x : x.undo() : défait la fonction
* Roll : *x : x[1:]+(x[0],) : redescent l'élément le plus haut

...

