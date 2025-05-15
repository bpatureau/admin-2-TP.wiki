# 1. Identification des biens à protéger
## 1.1 Schéma réseau 
![image](https://github.com/user-attachments/assets/9a507052-bede-4fd6-85e4-f4247ec39f7e)

to do :
- identifiant clairement les couches hôtes et les couches conteneurisées, avec les adresses IP, ports, et liens réseaux ad-hoc
- ...

## 1.2 Texte explicatif du schéma réseau
Notre infrastructure contient 3 vps fournis au préalable :
- `srv-dns` :
Ce serveur vps fait tourner un seul container qui héberge un serveur bind9. Celui-ci s'occupe du dns, il contient donc un fichier named.conf disponible [ici](https://github.com/bpatureau/admin-2-TP/blob/master/tp4-DNS/named.conf) et un fichier l1-2.zone disponible [ici](https://github.com/bpatureau/admin-2-TP/blob/master/tp4-DNS/l1-2.zone). Il permet de déservir la zone l1-2.ephec-ti.be. Le port 53/UDP et 53/TCP du container et redirigé vers le port 51515 du vps pour pouvoir contacter l'extérieur. Le parefeu laisse passer les port 53/UDP, 53/TCP et 51515.
- `srv-web` :
- `srv-mail` :
 
## 1.3 Liste des biens à protéger 
Nous avons classé ici les bien à protéger par ordre de priorités 
1) Serveur dns : le serveur dns à pour but de rediriger le client vers nos services, il est donc primordiale de le protéger afin d'éviter que quiquonque ne le modifie pour par exemple rediriger le client où il le veut.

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
Nos VPS, si non protégés, sont vulnérables aux accès non autorisés. Ils peuvents être **menacés** d'attaques de brute-force sur le mot de passe et d'une compromission de l'accès root.
### Intégrité : 
En cas de mauvaise configurations ou de téléchargements douteux, ça pourrait mener à des **menaces** comme des malwares, injections de scripts. 
### Disponibilité :
Nous somme vulnérables aux pannes du coté de OVH et pourrions être innondés de requêtes. Donc **menace** d'attaques DDOS. 

## Pare-feu
### Confidentialité :
Nous pourrions avoir des problèmes si la configurations des ports a été mal faite. **Menace** : scans de ports.

### Intégrité : 
Relève de la protection du vps en lui même, si compromis, possible escalade de privilèges jusqu'à la modification des règles du parefeu. 

## Docker
### Confidentialité :
Si un conteneur est mal isolé l'attaquant pourrais en sortir et récuperer des info compromettantes. **Menace **: breakout de conteneur. 

### Intégrité : 
Si nous utilisons une image compromise, nous pourrions être **menacés** par des malwares.

### Disponibilité : 
L'utilisation d'images exessivements loudres pourraient saturer l'espace de stockage.


## Fichiers de configs 
### Confidentialité :
Nous pourrions avoir des mot de passes en clair ou des permissions trop ouverts qui pourraient **menacer** de compromettre des données sensibles

### Disponibilité : 
En cas de mauvaise configurations nous pourrions être **menacés** d'indisponibilité du à des crashs par exemple.


## Bind9
### Intégrité : 
En cas de mauvaise configurations nous pourrions être soummis à des fuites d'ip sensibles. **Menace** : requête dns malveillantes.

### Confidentialité :
Si l'attaquant accède au serveur dns il pourrait falsifier les records. **Menaces** : redirection dns, dns cache poisoning. 

### Disponibilité : 
Vulnérable aux mauvaises configs et à la **menace** d'attaques DDOS.


## Zone DNS
### Confidentialité :
Des informations techniques visibles pourraient **menacer** d'une reconnaissance d’attaque

### Intégrité : 
Une modification frauduleuse (ex: changement d’adresse IP vers un serveur pirate) pourrait mener à un menace de Usurpation de domaine, phishing

### Disponibilité : 
Erreurs dans la zone = coupure de services


## Clés de sécurité (SSH, DNSSEC, DKIM)
### Confidentialité :
Stockage de clés non chiffré, partage non sécurisé pouvant menacer de vol d'identité ou accès non autorisé

### Disponibilité : 
Clé expirée ou corrompue pouvant meuner à une perte d’accès aux serveurs ou une défaillance de signatures DKIM


## Employés de Woodytoys
### Confidentialité :
Les employés sont vulnérables au phishing et à l'ingénierie sociale cela peut meuner à des **menaces** de vol de mots de passe, espionnage.

### Intégrité : 
Erreurs humaines (modification de fichiers, suppression)

### Disponibilité : 
Départs, maladies, surcharges


## Réputation de l'entreprise
### Confidentialité :
Fuite de données clients ou critiques, meunant à des menaces de pertes de confiances, poursuites judiciares

### Disponibilité : 
Indisponibilité des services, image d’entreprise non sérieuse, menace de perte de clients



# 3. Evaluer les risques
# 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
# 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)
# 6. Evaluer et maintenir les contre-mesures