Bienvenue sur le wiki du repositoire GitHub de Kujira no Hara !

# Motivations
Ce projet Java a été fait pour voir à quel point on peut s'affranchir des défauts de la version RMXP :  
* déplacement case par case => déplacement au pixel près
* bodyboxes carrées de taille 32 pixels => bodyboxes rectangulaires de taille variable
* lag => fluidité
* non-compatibilité Linux, Max (et futures versions de Windows ?) => portabilité Linux, Mac, futurs Windows

# Définitions
La **fenêtre** possède un **écran**, qui est une image de 640px fois 480px.
La fenêtre confie la réactualisation de son écran à un **lecteur**.
Le lecteur est soit un **lecteur de map**, soit un **lecteur de menu**.
Un menu contient des **éléments de menu** (choix, images...), qui sont éventuellement sélectionnables.
Une map est constituée de trois couches d'éléments de décor, découpés dans un **tileset**.
Ces éléments ont une altitude et une passabilité, définies dans le tileset.
La map possède également des **events**, qui sont les éléments (inter)actifs de la map.
Un event est un ensemble de **pages**.
Chaque page a une apparence de base, une vitesse de déplacement, une fréquence d'animation, une boîte de collision, un ensemble de conditions de déclenchement, un ensemble de commandes à executer si la page est déclenchée.

# Avancement
## Fait
* affichage complet de la map (prenant en compte les 3 couches et les 5 altitudes)
* events : déclenchement et lecture des pages
* animation et collision des events
* gestion du son
* chaque map est générée à partir d'un fichier JSON
* les events génériques sont créés juste à partir de leur nom
* les events non génériques sont générés à partir de leur description JSON (figurant dans la map)
* le tileset est construit à partir d'un fichier JSON

## A faire
* implémenter les actions events manquantes
* menu (objets, quêtes, carte, options...)
* sauvegarde et chargement de partie
* brouillard