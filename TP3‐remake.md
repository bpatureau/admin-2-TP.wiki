# TP3 : Sécurisation des VPS

Noms des auteurs :  Bongartz, Patureau, Ladrière
Date de réalisation : 01-04-25 (remake)
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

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
3) **Validation** : on fait un `sudo netstat -ntplu | grep sshd` pour voir le port ssh
<br>![image](https://github.com/user-attachments/assets/0dd7b48e-fcd7-47c5-aba3-745b71bbc867)
<br>On peut voir que ssh utilise bien le port qu'on à définis

 
<br>  
 
- [ ] Créer un utilisateur avec des droits restreints
- [ ] Désactiver l'accès SSH de l'utilisateur ```root```
- [ ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
- [ ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 