# TP3 : Sécurisation des VPS

Noms des auteurs :  Patureau, Ladrière, Bongartz
Date de réalisation : 17/02/2025
## 
## 1. Mise en oeuvre de la procédure de sécurisation proposée par OVH

Dans la TODO list ci-dessous, merci d'indiquer ce qui est réalisé et de documenter les commandes que vous avez utilisées (NOTE : Attention à ne pas mettre d'informations sensibles tel que des mots de passe si votre Wiki est accessible publiquement!.  

Indiquez également soigneusement, pour chaque point, comment vous avez **validé** son implémentation. 

- [sudo apt update, sudo apt upgrade ] Mettre à jour le système d'exploitation
- [Il faut allez dans le fichier /etc/ssh/sshd_config et y modifier les lignes (retirer le # : #Port 49152
#AddressFamily any
#ListenAddress 0.0.0.0 ] Modifier le port d'écoute SSH par défaut.  
- [ sudo adduser username] Créer un utilisateur avec des droits restreints
- [ dans /etc/ssh/sshd_config modifier la ligne PermitRootLogin yes en no] Désactiver l'accès SSH de l'utilisateur ```root```
- [ ufw allow 22/tcp → Autorise SSH
 ufw allow 53/tcp && ufw allow 53/udp → Autorise DNS
 ufw default deny incoming → Bloque tout le reste ] Configurer le pare-feu : Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)
- [sudo cp /etc/fail2ban/jail.conf /etc/fail2ban/jail.local ] Installer Fail2ban et le configurer pour éviter les attaques brute-force sur SSH.  Indiquez les règles choisies (et mettez les à jour au fur et à mesure du semestre)


## 2. Mise en place de l'authentification SSH par clé

Indiquez si cette étape est mise en place, et documentez vos commandes.  
## 3.  Prise en main du VPS

Indiquez sur quel VPS un site web a été déployé. 

