# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

La première étape était de créé notre fichier nginx.conf. La première version était directement donnée avec un modification à faire dans le `server_name`. C'est la configuration du site www.l1-2.ephec-ti.be. Si le server reçoit une requête pour le site via le port 80, il ira chercher le fichier `index.html` dans le dossier `/var/www/html/www`.
![nginx_1](https://github.com/user-attachments/assets/419abd8b-08e8-466f-affc-1dcfb2a2ebe2)

En addition de ce fichier, il y a aussi le Dockerfile de l'image du server nginx. Dans ce fichier, on prend l'image officielle de nginx et on y copie notre fichier nginx.conf. On y remplace également son dossier /var/www/html par notre dossier html qui contient un fichier index.html. On expose ensuite le port 80 pour permettre au server d'être joinable.
![dockerfile_nginx](https://github.com/user-attachments/assets/1b7a21ac-58d1-45ca-a47f-7f3e1e77562e)

La deuxième étape est le Virtual Hosting. Pour cela, il a fallu modifier le fichier `nginx.conf` en y ajoutant le blog qui est une répétition presque identique du premier site. La racine de ce site est également dans `/var/www/html` que l'on modifie déja donc pas besoin de modifier le Dockerfile.
![nginx_2](https://github.com/user-attachments/assets/d4facc7a-fa72-4c1c-a3a5-3b7fb61be141)

Enfin, l'ajout des logs demandait également de modifier nginx.conf. D'abord avec `log format` qui permet de changer le format des logs. Ici, on le modifie pour que les logs affichent le nom du server qui envoie le log, l'adresse ip de la machine distante qui à causé le log, l'heure à laquelle le log a été créé, le statut (200 si ok, etc...), la requête de la machine distante et enfin la quantité d'octet envoyée en réponse à la requête. Les deux commandes suivantes permettent de rediriger respectivement stdout et stderr pour que docker puisse les avoir.
![nginx_3](https://github.com/user-attachments/assets/2f63bfed-d734-41c9-91d2-71687e70dc70)

# 2. Site web dynamique

- Documentez la mise en oeuvre de votre site web dynamique.  
- Rédigez une procédure de validation et les scenarii qu'elle comporte.  
- Appliquez votre procédure de validation à votre configuration et prouvez, via quelques screenshots bien choisis et soigneusement expliqués, que chaque élément fonctionne comme attendu. 
- Documentez votre déploiement Docker Compose, et vérifiez, via la même procédure de validation que plus haut, que tout fonctionne de la même manière qu'à l'étape précédente.  