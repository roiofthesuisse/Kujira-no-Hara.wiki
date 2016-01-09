### Java
Java est à la fois le langage dans lequel est écrit le projet, mais aussi la machine virtuelle qui va le lire.

Je conseille Java 8 (même si une version plus ancienne fonctionnerait très bien aussi).

[Télécharger le JDK 8 sur Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)

### Eclipse
Eclipse est l'environnement de développement pour ouvrir le projet.

Je conseille Eclipse Mars, dernière version d'Eclipse à ce jour (même si une version plus ancienne fonctionnerait très bien aussi).

[Télécharger Eclipse](https://eclipse.org/downloads/)

### Egit
Egit est un module qui permet de charger le projet dans Eclipse.

Il se peut qu'Eclipse contienne déjà le module Egit. Sinon, l'importer avec Help > Install new software et rechercher "Egit".

[Lien de téléchargement d'Egit à donner à Eclipse](http://download.eclipse.org/egit/updates/)

### Le projet
File > Import > Git > Projet from Git

[Adresse du repositoire à donner à Eclipse](https://github.com/roiofthesuisse/Kujira-no-Hara.git)

Le projet se lance via la méthode main() de la classe Fenetre : 

Kujira no Hara > src > main > Fenetre (clic droit) > run as > Java Application

Pour actualiser le projet au fur et à mesure de son développement, faire : 

Kujira no Hara (clic droit) > Team > Pull