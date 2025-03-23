# TP5 : Configuration du service web public

### Mise en place de l'environnement de travail

Documentez ou mettez à jour votre documentation concernant votre infrastructure et votre environnement de travail : quels VPS sont utilisés pour quels services? 

Pour le service Web en particulier : quelle organisation utilisez-vous pour vos fichiers de config, sur Github et sur le VPS qui héberge le service Web? 

# 1. Configuration de base d'un serveur web

La première étape était de créé notre fichier nginx.conf. La première version était directement donnée avec un modification à faire dans le `server_name`. C'est la configuration du site www.l1-2.ephec-ti.be. Si le server reçoit une requête pour le site via le port 80, il ira chercher le fichier `index.html` dans le dossier `/var/www/html/www`.
![nginx_1](https://github.com/user-attachments/assets/419abd8b-08e8-466f-affc-1dcfb2a2ebe2)

En addition de ce fichier, il y a aussi le Dockerfile de l'image du server nginx. Dans ce fichier, on prend l'image officielle de nginx et on y copie notre fichier nginx.conf. On y remplace également son dossier /var/www/html par notre dossier html qui contient un fichier index.html. On expose ensuite le port 80 pour permettre au server d'être joinable.
![dockerfile_nginx](https://github.com/user-attachments/assets/1b7a21ac-58d1-45ca-a47f-7f3e1e77562e)

