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
## Mise en place
Afin d'avoir une page du site dynamique, il faut d'abord une base de donnée. Nous utilisons comme demandé l'image de mariaDB officielle. À cela s'ajoute un fichier sql ./db/sql/woodytoys.sql qui créé une base de donnée dans le server mariaDB, y ajoute une table products et y place plusieurs articles. 
![woodytoys_sql](https://github.com/user-attachments/assets/6927fc1d-b840-4091-9887-1c7285d0ae49)


Ensuite, puisque le but est d'utiliser un fichier php, il faut un container dans lequel tournera `PHP-FPM`. Pour ce faire, on ajoute un nouveau Dockerfile (`./php/Dockerfile`)
![dockerfile_php](https://github.com/user-attachments/assets/84249930-b3ee-4171-a4e4-90ada5474ed0)


Il faut également changer `nginx.conf` pour rediriger les requêtes liées à PHP vers `PHP-FMP`
![nginx_4](https://github.com/user-attachments/assets/24885aff-0e88-4511-b939-44b4008fe5c6)


Dernièrement, il faut lier le php avec les données de la base de données en créant le fichier `./html/www/products.php`. On y place les accès à la DB et un affichage en tableau des données reçues.
![products_php](https://github.com/user-attachments/assets/4606cf1c-eddd-47c2-8fb9-a40b1af88cc7)


## Procédure de validation
Afin de vérifier si nos containers marchent et effectue bel et bien ce qu'on leur demande, il faut d'abord vérifier si chaque container tourne bien avec `docker container ls` qui montre tous les containers actifs. Si on voit les containers web, php et mariaDB actifs, on peut passer à l'étape suivante.
![docker_container_ls](https://github.com/user-attachments/assets/9d35fae2-e215-41b9-bc95-4c8e31edce06)


Pour vérifier si les logs sont bien transmis à docker, il suffit de faire `docker logs [nom du container]`
![docker_logs_php](https://github.com/user-attachments/assets/246c2019-d638-459c-a3d5-e4127759caf9)


Si les site http://www.l1-2.ephec-ti.be/ et http://blog.l1-2.ephec-ti.be/ sont actifs et que la page d'accueil est visible, on peut confirmer que le fichier `nginx.conf` est bien dans le container nginx. On peut également utiliser `curl -I http://www.l1-2.ephec-ti.be`.
![curl_ephecti](https://github.com/user-attachments/assets/4de47676-7813-4d42-8eea-95c21b9250e8)


Si la page http://www.l1-2.ephec-ti.be/products.php s'ouvre sur le tableau de donnée, on peut confirmer que la base de donnée est active et que le PHP est exécuté par le `PHP-FMP`
![catalogue_woodytoys](https://github.com/user-attachments/assets/e2a2ab0b-cb61-4a96-b039-481895bec2dd)


## Docker-compose

Pour la création du docker-compose, il faut lister les 3 services utilisés. pour nginx et php on y indique avec `build` le dossier où se situe le Dockerfile qui sert à générer l'image que le service utilise. Inutile de le faire avec mariaDB puisqu'on utilise l'image officielle directement. Ensuite pour chacuns des containers, on indique les volumes qui correspondent au `mount` utilisé jusque la. Finalement, les fichiers env_file qui contiennent les informations de connexion à la DB.
![docker_compose](https://github.com/user-attachments/assets/c95647fe-1543-4535-b771-52be6de16bce)


Après avoir exécuter le `docker-compose up -d`, on peut voir que docker container ls nous indique que les 3 containers sont actifs:
![docker_container_ls_2](https://github.com/user-attachments/assets/901a759b-e8a4-442c-9ee8-4a073795aa26)


Les logs des 3 servers sont accessible par docker:
![docker_logs_maria](https://github.com/user-attachments/assets/96b6ec09-9761-4bdb-a345-aa6a13d63880)
![docker_logs_nginx](https://github.com/user-attachments/assets/a12c9d69-08e1-4836-88ab-1c384c88180f)
![docker_logs_php_2](https://github.com/user-attachments/assets/7900c890-dd83-4256-b2b5-073fe414ab97)

Les site http://www.l1-2.ephec-ti.be/ et http://blog.l1-2.ephec-ti.be/ sont accessible et montre leur index.html:
![www](https://github.com/user-attachments/assets/6e7dedd7-21be-49f4-b21a-e9c41cc240b7)
![blog](https://github.com/user-attachments/assets/22d7bea2-4963-4372-b0f0-82ce2178fae6)


`curl` marche également:
![curl_blog](https://github.com/user-attachments/assets/38710aa8-84b8-4e28-8738-c2723cb01504)


Enfin, le tableau de http://www.l1-2.ephec-ti.be/products.php s'affiche bien.
![products_php2](https://github.com/user-attachments/assets/f7cfb51d-51ea-4d2c-97e4-b82c5a28a362)
