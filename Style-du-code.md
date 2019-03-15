## Lisibilité
* Chaque méthode doit comporter une Javadoc avec phrase descriptive et tags "@param" et "@return".
* Chaque attribut doit être mentionné avec un "this." devant lui, pour ne pas le confondre avec une variable.
* Espaces autour des "if", "else", "for", "while", "try", "catch"...
* Éviter les nombres magiques (nombres au delà de 2), utiliser de préférences des constantes.
* Ne créer un accesseur/mutateur pour une variable que si cette méthode a vocation à faire autre chose qu'un simple accès/mutation.
* Mettre les méthodes au bon endroit : si une méthode n'utilise qu'un objet distant, c'est peut-être qu'elle serait mieux dans la classe de cet objet.

## Performances
* Ne calculer une même information qu'une seule fois.
* Ne pas calculer une information si on n'en a pas besoin
* Chaque méthode ou attribut doit être "final" si possible.