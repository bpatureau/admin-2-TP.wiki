# TP3 : Sécurisation des VPS

Noms des auteurs :  Bongartz, Patureau, Ladrière
Date de réalisation : 01-04-25 (remake)
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

### ✔️ Mettre à jour le système d'exploitation :<br>
1) Tout d'abord on mets à jour la liste des paquets avec `sudo apt update` puis on mets à jour le système sur base de cette liste avec `sudo apt upgrade`
<br>

### ✔️ Modifier le port d'écoute SSH par défaut.
1) On se rend dans ```sudo nano /etc/ssh/sshd_config```
2) On modifie le champ `Port` (numéro de port à titre d'exemple ici pour ne pas donner le vrai)
```
AllowUsers maxime
Port 53271
#AddressFamily any
#ListenAddress 0.0.0.0
```
3) Puis on redémarre ssh avec `sudo systemctl restart sshd`
4) **Validation** : on fait un `sudo netstat -ntplu | grep sshd` pour voir le port ssh
<br>![image](https://github.com/user-attachments/assets/0dd7b48e-fcd7-47c5-aba3-745b71bbc867)
<br>On peut voir que ssh utilise bien le port qu'on à définis
<br>  
 
### ✔️ Créer un utilisateur avec des droits restreints
1) On va créer un utilisateur nommé `admin` qui aura les droits sudo et un utilisateur avec des droit restreits nommé `dns` car c'est sur ce vps qu'on s'occupe du dns

2) Création du user `dns` non privilégé : <br>
Création du user<br>
```sudo adduser dns``` On lui à donné un mot de passe<br>
Ajout du user au groupe docker<br>
```sudo usermod -aG docker dns```<br>
On vérifie qu'il n'ait pas de droits importants et qu'il fasse partie du groupe docker, avec `groups dns`
<br>![image](https://github.com/user-attachments/assets/1c067c5b-5908-44d3-b90d-8a732cc7225f)

3) Création du user `admin` privilégé : <br>
Création du user<br>
```sudo adduser admin``` On lui à donné un mot de passe fort étant donné qu'il pourra tout executer <br>
Ajout du user au sudo group<br>
```sudo usermod -aG sudo admin```<br>
On vérifie qu'il soit bien dans le groupe sudo avec `groups admin`
<br>![image](https://github.com/user-attachments/assets/f27ee136-0471-4f1e-bc08-de9bacfa5121)<br>
Puis on redémarre ssh avec `sudo systemctl restart ssh`
<br>

### ✔️ Désactiver l'accès SSH de l'utilisateur ```root```
1) On désactive la conexion par root car on se connectera par l'utilisateur `dns` pour cela on va dans ```sudo nano /etc/ssh/sshd_config``` : 
<br>![image](https://github.com/user-attachments/assets/ac65bdfa-d7e6-4d40-bb71-bbe36a7bd21e)
2) Pour valider ceci on essaie de se connecter en ssh au root avec `ssh -p 53271 root@54.36.180.26` et on voit que ça ne fonctionne pas
<br>

### ✔️ Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
1) On a choisi d'utiliser ufw voici nos règles :
* Autoriser SSH :
```
sudo ufw allow 53271/tcp
```
* Autoriser le DNS :
```
sudo ufw allow 53/tcp
sudo ufw allow 53/udp
```
* Désactiver tout le reste :
```
sudo ufw default deny incoming
sudo ufw default allow outgoing
```

2) **Validation** :
* On peut afficher toutes les règles avec `sudo ufw status`
<br>![image](https://github.com/user-attachments/assets/c6065095-b6ce-4429-aaa1-e6b6a343e3da)
* Vérification des ports ouverts avec `nmap -p- <ip.de.notre.vps>` (notre vrai port est flouté):
<br>![image](https://github.com/user-attachments/assets/12fea511-0164-4f7c-99e2-f606279980eb)
<br>







- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 