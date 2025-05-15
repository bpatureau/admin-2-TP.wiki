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
Nos VPS, si non protégés, sont vulnérables en terme d'accès non autorisés. Les ***menaces*** qui pèsent sur ces bien sont : attaque de brute-force sur le mot de passe et compromission de l'accès root.
### Intégrité : mauvaise configurations ou téléchargements douteux qui pourrait mener à des ***menaces*** comme des malwares, injections de scripts. 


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


# 3. Evaluer les risques
# 4. Choisir et mettre en oeuvre des contre-mesures pour contrer les risques
# 5. Prévoir les risques résiduels et organiser la réaction en cas d’incident (détection, réaction et récupération)
# 6. Evaluer et maintenir les contre-mesures