Ce moteur a pour objectif de lire les jeux action-RPG réalisés avec le logiciel RMXP, tout en s'affranchissant de certaines limites :

* déplacement case par case => déplacement au pixel près
* bodyboxes carrées de taille 32 pixels => bodyboxes rectangulaires de taille variable
* lag => fluidité
* non-compatibilité Linux, Max (et futures versions de Windows ?) => portabilité Linux, Mac, futurs Windows

# Autres avantages par rapport à RMXP
* Hitbox personnalisable pour les armes
* Création simplifiée de menus personnalisés
* Hiérarchie entre les menus (aller dans un sous-menu, revenir au menu parent, aller vers un menu frère)
* Le joueur n'a pas besoin d'installer la police du jeu
* Nouveaux modes de fusion pour ajouter et soustraire le négatif d'une image
* Nouveau mode de fusion permettant de faire à la fois de l'addition et soustraction d'images
* Défilement entre les maps
* Plusieurs degrés de contact entre les events : 
   - léger contact latéral (exemple : boule de pics)
   - contact latéral majoritaire (exemple : parole)
   - inclusion latérale
   - léger chevauchement (exemple : boule de feu)
   - chevauchement majoritaire (exemple : trou)
   - inclusion totale de l'un dans l'autre

![Cas de contact](http://img110.xooimage.com/files/6/5/3/cas-de-contact-5249ae4.png)

* Taille de l'écran personnalisable
* Taille des carreaux personnalisable
* N'importe quelle condition peut servir de déclencheur à une page d'event
* Nombre illimité d'autotiles par tileset
* Nombre illimité de cousinages entre autotiles
* Concept d'adjacence pour gérer les téléportations multiples entre deux maps
* Mouvements des events les uns par rapport aux autres (avancer vers, fuir)
* Events en mode "tapis" pour que les autres apparaissent au dessus
* Activer l'interrupteur local d'un autre évènement
* Events récurrents générés à partir d'un modèle unique (factorisation)
* Invoquer sur la Map un event à partir d'un modèle
* Contact avec un autre event repéré par son nom (au lieu de son numéro)
* Autres events automatiquement figés en cas de boite message
* Condition "ou" pour unir deux conditions
* Variables textuelles pour faire des mots de passe
* Condition sur la distance entre deux events
* Gestion simplifiée des jeux multilingues
* Sauter vers la case X;Y
* Condition pour savoir si un mouvement est possible (sans forcément l'exécuter)