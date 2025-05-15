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
Nos VPS, s'ils ne sont pas correctement sécurisés, sont vulnérables aux accès non autorisés.  
**Menace** : attaques brute force visant les mots de passe, compromission de l'accès root.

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

| #  | Menace                                         | Probabilité | Impact                                             | Estimation du risque | Contre-mesure                                        |
|----|------------------------------------------------|-------------|----------------------------------------------------|----------------------|------------------------------------------------------|
| 1  | Perte de données (panne disque par ex.)        | Moyenne     | Fort                                               | Élevé                | Backup hors site                                     |
| 2  | Injections SQL                                 | Moyen       | Faible (pas d’information critique dans la DB)     | Moyen                | Sécurisation des champs d’input                      |
| 3  | Accès non autorisé depuis le réseau            | Moyenne     | Fort                                               | Élevé                | Sécurisation des accès administrateur et VLANs       |
| 4  | Intrusion physique dans le local serveur       | Moyenne     | Fort                                               | Élevé                | Accès protégé au local                               |
| 5  | Déni de service (depuis le réseau interne)     | Faible      | Faible (service non essentiel à l’entreprise)      | Faible               | Système de détection de DoS                          |








# 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
# 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)
# 6. Evaluer et maintenir les contre-mesures