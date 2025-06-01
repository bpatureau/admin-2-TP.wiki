# TP9 :  High Throughput on Woodytoys

Noms des auteurs :  ....................................
Date de réalisation : 17/05/2025


# 1. Un nouveau service Web pour WoodyToys avec Docker Stack

## Découverte du service Web 

- La directive build permet a Docker de construire une image localement à partir d'un Dockerfile. Dans docker swarm, les noeuds du cluster ne partagenet pas automatiquement le contexte de build. Ils ont besoin d'images deja construites et poussées sur un registres comme docker hub. Il faut donc construire l'image localement puis la push sur docker hub pour ensuite l'utiliser dans docker-compose.yml via l'image et non le build.
- Documentez sur votre Wiki les flux de données présents, en vous basant sur un schéma commenté.  

<img src="../img/woody_base.png" width="700" />
<figcaption><small>Stack Woodytoys</small></figcaption>



## Déploiement sur Swarm

- Documentez l'adaptation du service afin de le faire tourner sur Swarm. 
- Documentez vos observation et analyses des limitations, en détaillant les performances chiffrées observées. 
- Documentez votre campagne de mesure


#### Questions 
>1. Est-ce que l'augmentation du nombre de replicas résout les problèmes ? Répondez en comparant les premiers chiffres de performance observés avec des mesures effectuées après la modification.  Pour chacune des trois limitations, commentez les éventuelles améliorations en étant critiques (les limitations artificielles ne sont peut-être pas représentatives de la réalité). 
>2. Est-ce qu'il y des choses que vous pouvez mettre en place au niveau de Docker Swarm (outre les réplicas) pour améliorer les performances ? (Hints: `healthchecks`(pour l'api) et `placement constraint` (pour la database))


# 2. Mise en place d'une cache
## Misc avant
`time curl "http://localhost/api/misc/time"` et `time curl "http://localhost/api/misc/heavy?name=Speed"`
![image](https://github.com/user-attachments/assets/06f003d7-a5a3-47b4-9ad1-af965f91a759)
## Misc après
![image](https://github.com/user-attachments/assets/f6b243ad-d5f1-44a2-855f-a3cd2e4fefce)
`http://localhost/api/misc/time` inchangé car cache non-pertinent

## product avant 
Tester seulement l'api pertinente (pour du cache) `time curl "http://localhost/api/products/last"`
![image](https://github.com/user-attachments/assets/4213a3ea-05a6-4f7b-a080-7706c61c4e92)
## product après 
![image](https://github.com/user-attachments/assets/4366b080-1bf8-4562-875e-3b6feda233b6)

- Documentez la mise en place du service Redis
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez ces mesures : Est-ce que cette cache améliore les performances ? de combien ?

# 3. CDN

- Documentez la mise en oeuvre du CDN dans le service Web
- Documentez les mesures de performances obtenues après cette modification. 
- Analysez les résultats obtenus.  
# 4. Database

Citer et expliquer sur votre Wiki une solution pour améliorer les performances au niveau d'une DB? (une brève description et la présentation de l'un ou l'autre avantage, inconvenient, particularité, ... sont suffisants)
| Solution                   | Avantages                            | Inconvénients                    |
|---------------------------|--------------------------------------|----------------------------------|
| Réplication (master-slave) | Lecture possible sur plusieurs serveurs | Complexité +, pas efficace pour les écritures |
| Sharding                  | Meilleure scalabilité horizontale    | Très complexe                    |
| Indexation                | Accélère les requêtes ciblées        | Peut ralentir les écritures     |
| Caching (Redis)           | Très rapide pour lecture fréquente   | Pas permanent                    |



Par exemple celle ci:
<img src="../img/woody_cqrs.png" width="700" />