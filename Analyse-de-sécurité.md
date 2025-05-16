# 1. Identification des biens à protéger
## 1.1 Schéma réseau 
![image](https://github.com/user-attachments/assets/9a507052-bede-4fd6-85e4-f4247ec39f7e)

to do :
- identifiant clairement les couches hôtes et les couches conteneurisées, avec les adresses IP, ports, et liens réseaux ad-hoc
- ...

## 1.2 Texte explicatif du schéma réseau
Notre infrastructure contient 3 vps fournis au préalable :
- `srv-dns` :
Ce serveur vps fait tourner un seul container qui héberge un serveur bind9. Celui-ci s'occupe du dns. Il contient donc un fichier named.conf disponible [ici](https://github.com/bpatureau/admin-2-TP/blob/master/tp4-DNS/named.conf) et un fichier l1-2.zone disponible [ici](https://github.com/bpatureau/admin-2-TP/blob/master/tp4-DNS/l1-2.zone). Il permet de déservir la zone l1-2.ephec-ti.be. Le port 53/UDP et 53/TCP du container et redirigé vers le port 51515 du vps pour pouvoir contacter l'extérieur. Le parefeu laisse passer les port 53/UDP, 53/TCP et 51515.
- `srv-web` : Ce vps possède 3 containers qui tournent en même temps. Le premier héberge un serveur Nginx sans données sensibles. Le second héberge un serveur PHP qui fait le lien entre la DB et le serveur Nginx et enfin, le troisième héberge un serveur mariaDB et contient une base de donnée SQL. Seul le docker Nginx possède un port ouvert, le port 8080/TCP. Il est relié au serveur PHP par un réseau qui constitue la DMZ. Le serveur PHP est également connecté via un autre réseau au serveur mariaDB pour ne pas l'exposer à la DMZ. Le port 8080 du vps est donc aussi ouvert.
- `srv-mail` :
 
## 1.3 Liste des biens à protéger 
1) Serveur dns : le serveur dns à pour but de rediriger le client vers nos services, il est donc primordial de le protéger afin d'éviter que quiquonque ne le modifie pour, par exemple, rediriger le client où il le veut.
2) Les données de la base de données mariaDB : Considérant que la base de donnée est celle d'un commerce en ligne, il est vital de protéger les données qui y sont et seront stocké pour le business et les clients, si il y a des données utilisateurs.

### Physiques 
- Nos 3 VPS hébergés chez OVH

### Logiques 
- Parefeu (ufw)
- Docker (containers)
- Fichiers de configs 
- Bind9
- Zone DNS 
- Clés de sécurités (SSH, DNSSEC, DKIM) 

### Immatériels
- Employés de woodytoys 
- Réputation de l'entreprise 


# 2. Lister les vulnérabilités et menaces pesant sur ces biens

## VPS 
### Confidentialité :
Nos VPS, s'ils ne sont pas correctement sécurisés, sont vulnérables aux accès non autorisés. Physiquement aussi.  
**Menace** : attaques brute force visant les mots de passe, accès physique non autorisé, compromission de l'accès root.

### Intégrité : 
Des erreurs de configuration ou l'installation de logiciels douteux peuvent entraîner des compromissions.  
**Menace** : malwares, injections de scripts.

### Disponibilité :
Nous sommes vulnérables aux pannes du côté d’OVH ou à des attaques réseau.  
**Menace** : attaques DDoS.

## Pare-feu
### Confidentialité :
Une mauvaise configuration des ports peut exposer nos services inutilement.  
**Menace** : scans de ports.

### Intégrité : 
En cas de compromission du VPS, un attaquant pourrait modifier les règles du pare-feu.  
**Menace** : escalade de privilèges et désactivation du pare-feu.

## Docker
### Confidentialité :
Si un conteneur est mal isolé, un attaquant pourrait en sortir et accéder à des données sensibles.  
**Menace** : évasion de conteneur (container breakout).

### Intégrité : 
L’utilisation d’images compromises peut introduire des logiciels malveillants.  
**Menace** : présence de malwares.

### Disponibilité : 
L’utilisation d’images excessivement lourdes pourrait saturer l’espace de stockage.  
**Menace** : saturation des ressources et interruption des services.

## Fichiers de configs 
### Confidentialité :
Des mots de passe en clair ou des permissions trop ouvertes pourraient exposer des données sensibles.  
**Menace** : compromission d’informations critiques.

### Disponibilité : 
Une mauvaise configuration peut entraîner des crashs ou une indisponibilité de service.  
**Menace** : interruption du service.

## Bind9
### Intégrité : 
Des configurations incorrectes peuvent exposer des IP internes ou sensibles.  
**Menace** : exfiltration via requêtes DNS malveillantes.

### Confidentialité :
Si un attaquant accède au serveur DNS, il peut falsifier les enregistrements.  
**Menaces** : redirection DNS, DNS cache poisoning.

### Disponibilité : 
Le service DNS peut être affecté par des configurations incorrectes ou des attaques.  
**Menace** : attaque DDoS.

## Zone DNS
### Confidentialité :
Des informations techniques visibles peuvent faciliter une reconnaissance préalable à une attaque.  
**Menace** : cartographie du réseau.

### Intégrité : 
Une modification frauduleuse (ex : changement d’adresse IP vers un serveur pirate) pourrait compromettre les utilisateurs.  
**Menace** : usurpation de domaine, phishing.

### Disponibilité : 
Des erreurs dans la zone DNS peuvent provoquer une coupure des services.  
**Menace** : interruption d’accès.

## Clés de sécurité (SSH, DNSSEC, DKIM)
### Confidentialité :
Un stockage non chiffré ou un partage non sécurisé des clés pourrait permettre un accès non autorisé.  
**Menace** : vol d'identité, accès non autorisé.

### Disponibilité : 
Des clés expirées ou corrompues peuvent entraîner une perte d’accès aux services.  
**Menace** : défaillance d’authentification ou de signature DKIM.

## Employés de Woodytoys
### Confidentialité :
Les employés sont vulnérables au phishing et à l'ingénierie sociale.  
**Menace** : vol de mots de passe, espionnage.

### Intégrité : 
Des erreurs humaines peuvent entraîner des modifications ou suppressions de fichiers.  
**Menace** : altération des données.

### Disponibilité : 
Départs, maladies ou surcharge de travail peuvent affecter la continuité du service.  
**Menace** : indisponibilité humaine.

## Réputation de l'entreprise
### Confidentialité :
Une fuite de données clients ou critiques peut nuire à la confiance des utilisateurs.  
**Menace** : perte de réputation, poursuites judiciaires.

### Disponibilité : 
L’indisponibilité des services ou un manque de réactivité nuit à l’image de l’entreprise.  
**Menace** : perte de clients, mauvaise presse.


# 3. Evaluer les risques

| Menace                                 | Probabilité | Impact                                                  | Estimation du risque | Contre-mesure                                                                 |
|----------------------------------------|-------------|----------------------------------------------------------|----------------------|--------------------------------------------------------------------------------|
| Brute force sur les mots de passe      | Moyenne     | Fort                                                     | Élevé                | Authentification par clé SSH, mots de passe forts, limitation des tentatives  |
| Malwares                               | Faible      | Fort                                                     | Moyen                | Formation des employés, antivirus, vérification des sources des images Docker |
| Déni de service                        | Myoen       | Faible (si services non critiques)                       | Faible               | Fail2ban, pare-feu                                       |
| Scans de ports                         | Moyenne     | Faible (si configuration correcte)                       | Faible               | Fail2ban, modification du port d'écoute SSH, parefeu  |
| Escalade de privilèges                 | Moyen       | Fort                                                     | Élevé                | Politique du moindre privilège, audits de droits                              |
| Container breakout                     | Faible      | Moyen                                                    | Moyen                | Isolation stricte des conteneurs, mise à jour de Docker                       |
| Saturation des ressources              | Faible      | Moyen                                                    | Faible               | Supervision des ressources, nettoyage régulier                                 |
| Indisponibilité des services           | Moyen       | Fort ( en fonction du service visé )                     | Élevé                | Redondance, docker swarm, dns secondaire |
| Fuite de données                       | Moyen       | Fort                                                     | Élevé                | Chiffrement |
| Panne matérielle                       | Faible      | Fort                                                     | Moyen                | Backups     |
| Requêtes DNS malveillantes             | Moyenne     | Faible (fuite d’IP, logs, etc.)                          | Faible               | Filtrage DNS, séparation des données sensibles                                 |
| Redirection DNS (DNS cache poisoning)  | Faible      | Moyen (impact client, redirection malveillante)          | Faible               | Utilisation de DNSSEC, TTL adaptés, serveurs de confiance                      |
| Cartographie du réseau                 | Moyenne     | Moyen (si découverte de services exposés)                | Moyen                | Obfuscation, cloisonnement, pare-feu                                          |
| Usurpation de domaine                  | Faible      | Moyen (impact client : phishing, perte de confiance)     | Faible               | DNSSEC, surveillance de certificats SSL                                        |
| Phishing                               | Moyenne     | Moyen                                                    | Moyen                | Sensibilisation, antispam                                                      |
| Accès non autorisé au VPS              | Fort si pas sécurisé | Fort                                            | Élevé                | Sécurisation de l'accès SSH                           |
| Défaillance d’authentification         | Faible      | Fort (perte d’accès, rejet de mails DKIM, etc.)          | Moyen                | Gestion rigoureuse des clés, alertes sur expiration                           |
| Indisponibilité humaine                | Faible      | Moyen                                                    | Faible               | Documentation, redondance des rôles, gestion RH                                |
| Perte de réputation                    | Faible      | Moyen à fort (dépend du type de fuite ou incident)       | Moyen                | Contrôle de la communication, sécurité des données, journalisation            |
| Perte de clients                       | Faible      | Moyen à fort (en cas d’indisponibilité ou fuite)         | Moyen                | Haute disponibilité, transparence, sécurisation des services                   |
| Intrusion physique dans la salle des serveurs | Moyen | Fort                | Élevé                             | Systèmes de sécurités physiques |




<markdown-doc>
4. Choisir et mettre en œuvre des contre-mesures pour contrer les risques
4.1 Liste de contre-mesures urgentes à mettre en place
Authentification par clé SSH, mots de passe forts

Fail2ban

Politique du moindre privilège, audits des droits

Pare-feu

Redondance, Docker Swarm, DNS secondaire

Chiffrement

Systèmes de sécurité physique

4.2 Liste des contre-mesures choisies en fonction du temps et du budget
Mesures déjà mises en place :
Authentification par clé SSH

Fail2ban

Pare-feu

Politique du moindre privilège

Chiffrement

Mesures dont seule la stratégie de mise en œuvre est prête :
Redondance, Docker Swarm, DNS secondaire

Systèmes de sécurité physique

4.3 Détails des contre-mesures mises en place
Authentification par clé SSH
Afin d'empêcher tout accès non autorisé à nos services, nous avons configuré l'accès SSH à nos VPS uniquement via des paires de clés (publique/privée). Pour valider cette configuration, nous avons tenté une connexion SSH sans utiliser de clé. Comme le montre la capture d'écran ci-dessous, l'accès est effectivement refusé :

<br><br>

Fail2ban
Fail2ban permet de bannir des adresses IP après un trop grand nombre de tentatives de connexion échouées. Cette solution est particulièrement efficace contre les attaques par brute force ou les scans automatisés de ports.

Dans la configuration suivante (mise en place sur nos VPS), les IP qui tentent de se connecter trop fréquemment en SSH sont bannies automatiquement :

ini
Copier
Modifier
[DEFAULT]
bantime = 15m
maxretry = 5
enabled = false

[sshd]
enabled = true
port = 51515
logpath = /var/log/auth.log
filter = sshd
maxretry = 4
findtime = 30m
bantime  = 1h
bantime.increment = true
bantime.factor = 2
bantime.maxtime = 24h
L'état de Fail2ban peut être vérifié avec la commande suivante :

lua
Copier
Modifier
sudo fail2ban-client status sshd
<br>

Nous suivons également les bannissements via le fichier /var/log/auth.log. Tous les services exposés sur les VPS sont protégés par Fail2ban. Par exemple, le service web est protégé sur le VPS srv-www.

Pare-feu
Le pare-feu est une barrière essentielle entre notre infrastructure et Internet. Étant donné que toute tentative d’accès peut venir de l'extérieur, il est impératif de limiter rigoureusement les connexions entrantes.

Nous appliquons une politique par défaut restrictive : tout est bloqué sauf ce qui est explicitement autorisé. Par exemple, sur le serveur DNS (srv-dns), seuls les ports suivants sont ouverts :

51515 pour SSH

53/UDP et 53/TCP pour le DNS

Pour cela, nous utilisons l’outil ufw :

<br>

Politique du moindre privilège
Pour prévenir toute escalade de privilèges, nous appliquons la politique du moindre privilège, qui consiste à attribuer à chaque utilisateur uniquement les droits nécessaires à l'exécution de ses tâches.

Par exemple, sur le VPS srv-dns :

L'utilisateur maxime ne possède que les droits de base (users).

L'utilisateur dns, protégé par un mot de passe fort, fait partie des groupes docker et users.

<br>

Un compte administrateur admin, appartenant au groupe sudo, a été mis en place. Étant donné ses privilèges étendus, il est impératif qu’il soit fortement sécurisé, ce que nous avons fait avec un mot de passe sophistiqué :

<br>
<br>

</markdown-doc>


# 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
## 4.1 Liste de contre mesures urgentes à mettre en place
- Authentification par clé SSH, mots de passe forts
- Fail2ban
- Politique du moindre privilège, audits de droits
- Parefeu
- Redondance, docker swarm, dns secondaire
- Chiffrement
- Systèmes de sécurités physiques


## 4.2 Liste des contre mesures choisies en fonction du temps et du budget
### Mesures déjà mises en place :
- Authentification par clé SSH
- Fail2ban
- Parefeu
- Politique du moindre privilège
- Chiffrement

### Mesures dont uniquement le stratégie de mise en place est prête :
- Redondance, docker swarm, dns secondaire
- Systèmes de sécurités physiques


## 4.3 Détails des contre mesures mise en place
### Authentification par clé SSH
Pour empêcher quiquonque de pénétrer dans nos services, nous avons mis en place une conexion uniquement par pairs de clés (publique, privée) lors de l'accès ssh à nos vps. Pour valider que cela est bel et bien mis en place nous pouvons essayer de se connecter sans utiliser de clé voici un screenshot : 
<br> ![image](https://github.com/user-attachments/assets/d87160ad-406c-4bc3-97aa-2dd99047a0ae) <br>
Nous pouvons voir que effectivement l'accès est impossible sans clé.

### Fail2ban
Fail2ban permet de banir des ip si elle font un nombre trop élevé de tentatives de connexions. Cela est très utile contre l'utilisation de bots comme par exemple lors d'attaques DDoS ou de brute force. Nous pouvons dans cet exemple de configuration (mis en place sur nos VPS) que nous bannissont les ip que tentent trop souvent de se connecter en ssh à nos vps. 
```
[DEFAULT]
bantime = 15m
maxretry = 5
enabled = false

[sshd]
enabled = true
port = 51515
logpath = /var/log/auth.log
filter = sshd
maxretry = 4
findtime = 30m
bantime  = 1h
bantime.increment = true
bantime.factor = 2
bantime.maxtime = 24h
```

```
sudo fail2ban-client status sshd
```
<br> ![image](https://github.com/user-attachments/assets/b498815f-b085-4981-ad67-a8e3a830c58e)
Nous pouvons aussi suivre les bannissement dans le fichier `/var/log/auth.log`. Nous avons aussi sécurisé avec fail2ban tout les services en rappot avec le vps donc par exemple le service web est protégé sur le vps srv-www.



### Parefeu
Le parefeu permet de protéger grandement nos infrastructures de internet. Tout peu venir depuis internet, il faut donc reglementer ce qui peut passer dans nos zones. Pour cela, nous allons refuser tout par défaut et autoriser seulement ce dont on a besoin, sur le srv-dns nous avons uniquement autorisé le port 51515 et pour le DNS le port 53/UDP et 53/TCP. Nous avons pour cela décidé d'utiliser ufw. 
<br>![image](https://github.com/user-attachments/assets/c6065095-b6ce-4429-aaa1-e6b6a343e3da)


### Politique du moindre privilège
Pour éviter une escalage de privilèges, nous avons mis en place la politique du moindre privilège qui consiste à donner le moins de privilèges nécesaires pour exercer le travail pour l'utilisateur. Par exemple sur le vps srv-dns : nous avons un utilisateur de base nommé `maxime` qui à uniquement les privilèges de base (users), nous avons ensuite un utilisateur nommé `dns`, protégé par un mot de passe qui fait partie du groupe docker, et users (goupe de base) : 
<br>![image](https://github.com/user-attachments/assets/9d8671b8-99cc-4689-89d3-624a832c2faf)

<br> Nous avons également un compte `admin` qui fait partie du groupe sudo, ce compte doit donc être fortment sécurisé car il peut tout faire, et de fait nous avons mis un mot de passe sofistiqué dessu :

<br>![image](https://github.com/user-attachments/assets/c890924a-498d-4853-a0ab-91ecf8f15ac8)
<br>![image](https://github.com/user-attachments/assets/4bd7146f-7f6a-4128-ba1a-457d7859c9d6)

### TODO : TLS pour les échanges mails 


# 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)
# 6. Evaluer et maintenir les contre-mesures