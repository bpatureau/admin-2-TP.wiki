# TP7 : Sécurisation du service mail

Noms des auteurs :  Guillaume Ladrière, Bastien Patureau, Maxime Bongartz
Date de réalisation : 7/04/2025

# Introduction

# Environnement de travail et organisation

le dns est hebergé sur le vps de Maxime et le service mail est hebergé sur le vps de Guillaume.
 
# 1.  Mise en place du service mail

- Documentez brièvement les étapes principales de la configuration, afin de pouvoir la reproduire en cas de problème.  
Tout d'abord, la création d'une directory dédiée au mail. Ensuite on récupère les fichiers du serveur mail (DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master" 
wget "${DMS_GITHUB_URL}/compose.yaml" 
wget "${DMS_GITHUB_URL}/mailserver.env"). Configuration du compose.yaml : 
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    container_name: mailserver
    # Provide the FQDN of your mail server here (Your DNS MX record should point to this value)
    hostname: mail.l1-2.ephec-ti.be
    env_file: mailserver.env
    # More information about the mail-server ports:
    # https://docker-mailserver.github.io/docker-mailserver/latest/config/security/understanding-the-ports/
    ports:
      - "25:25"    # SMTP  (explicit TLS => STARTTLS, Authentication is DISABLED => use port 465/587 instead)
      - "143:143"  # IMAP4 (explicit TLS => STARTTLS)
      - "465:465"  # ESMTP (implicit TLS)
      - "587:587"  # ESMTP (explicit TLS => STARTTLS)
      - "993:993"  # IMAP4 (implicit TLS)
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/localtime:/etc/localtime:ro
      - /etc/letsencrypt:/etc/letsencrypt:ro
    restart: always
    stop_grace_period: 1m
    # Uncomment if using `ENABLE_FAIL2BAN=1`:
    # cap_add:
    #   - NET_ADMIN
    environment:
      - SSL_TYPE=letsencrypt
      - LETSENCRYPT_DOMAIN=mail.l1-2.ephec-ti.be
    healthcheck:
      test: "ss --listening --tcp | grep -P 'LISTEN.+:smtp' || exit 1"
      timeout: 3s
      retries: 0
 ainsi que du mailserver.env.

![image](https://github.com/user-attachments/assets/cef640ab-1ce7-458f-b56d-01127623d797)

### Réponses aux questions

1. Comment sont gérés les utilisateurs?  Via les utilisateurs Unix, un fichier, une DB? 
Des utilisateurs Unix, chaque utilisateur à une boite mail dédiée
2. Quel est le format de mailbox utilisé?  
Maildir pour une meilleure compatibilité et gestion.

# 2. Sécurisation du service mail

## 2.1. Analyse du chiffrement TLS

### Réponses aux questions

- Indiquez et analyser les ports ouverts pour le chiffrement du mail : 
Ports utilisés
25 (SMTP) : STARTTLS

465 (SMTPS) : TLS implicite

587 (Submission) : STARTTLS

993 (IMAPS) : TLS implicite

143 (IMAP) : STARTTLS

Analyse Wireshark
Envoi via 587 : STARTTLS est utilisé (TLS explicite).

Réception via 993 : TLS implicite directement négocié dès l’établissement de la connexion.

- Analysez votre capture WiresharkDémarrez une capture Wireshark sur votre poste client avant d'envoyer un message depuis un compte de votre domaine, puis de le recevoir.  
	- Pour l'envoi, quel est le numéro de port utilisé?  S'agit-il de TLS implicite ou explicite (voir STARTTLS) ?
	- Même question pour la réception.  

### Bonus
Documentez les éventuels bonus mis en place.  

## 2.2.  Authentification du domaine 

### 2.2.1. L'alignement des records MX-PTR-A 

Documentez et commentez le résultat MXToolbox de cette étape.
![image](https://github.com/user-attachments/assets/05c45739-3f24-4bbc-a3f9-8d74ac6a609a)
  
### 2.2.2. SPF
```
@       IN TXT "v=spf1 mx ip4:54.36.180.122 -all"
```
- Documentez et commentez le résultat MXToolbox de cette étape.  
- Indiquez les résultats de l'envoi d'un mail vers une adresse extérieure.  

### 2.2.3. DKIM
```
mail._domainkey IN      TXT     ( "v=DKIM1; h=sha256; k=rsa; "
          "p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAtRWJ0Z18yS7wKxbXyyWpBCbe8mE3jnBNjPAh1kduM9bZFhczPXEqBcelIKpuAV/ZQygXfIlFJeI977pLnk8pXNeIw7irqbyZdooYkOXYkjGiaU8OvI9ZPeoGg8BhXfeeQd5IcqEaTSerMHb/quHF3Ak1HmEnU2JRr+PFOuuD6/mukwUU4qCOyidQYvGQ+0ZaH43a/SoAmuRrWL"
          "0QfhDZKeJPVWiWPjp/Jq1Ka9gXH5YTkNokV7Vts85QjsnNN1vcNXZSG6wPVZBG/jbvM7dzeaLFCdU6zawHVNNDu/nkyoXk5KYC8qf/DkCtSj/PZiRIwnDiiRBSqdon2J8UkUXXdwIDAQAB" )
```
![image](https://github.com/user-attachments/assets/0ba77c44-6f33-4637-b75f-0a277b408c81)

- Documentez brièvement les étapes de mise en place du DKIM. 
- Validez cette configuration en montrant un en-tête de mail
- Montrez et commentez le résultat de l'analyse DKIM Validator. 

### 2.2.4. DMARC
```
_dmarc.l1-2.ephec-ti.be. IN TXT "v=DMARC1; p=quarantine; adkim=s; aspf=s; rua=mailto:postmaster@l1-2.ephec-ti.be; ruf=mailto:postmaster@l1-2.ephec-ti.be; sp=quarantine; ri=86400; pct=100; fo=1; rf=afrf"
```
Nous avons fait le record DMARC avec l'aide d'un site puis nous l'avons ajouté au fichier zone du DNS. Voici les résultats
![image](https://github.com/user-attachments/assets/8263be69-8fd8-4d1e-bb2e-4c08d19a3965)


- Montrez le score SpamAssassin et commentez-le.  Comment l'optimiser?  

## 2.3. Filtrage du spam

- Documentez brièvement l'activation et la configuration de SpamAssassin.  
![image](https://github.com/user-attachments/assets/30dd44b6-888b-4d25-b3e2-7ee604a625f4)

- Validez son fonctionnement via la réception d'un email valide
Email valide : 
![image](https://github.com/user-attachments/assets/19c3d52e-bf16-4f0e-8aeb-c216c78a0e66)

+02:00 mail amavis[1036]: (01036-02) Passed CLEAN {RelayedInbound}, [209.85.167.44]:49237 [209.85.167.44] <guignome54@gmail.com> -> <test@l1-2.ephec-ti.be>, Queue-ID: E782E6A887, Message-ID: <CAMtVapOka3grmxSG=8hy8fidBQBA3SKMh2KVxjL6SiCmkw641g@mail.gmail.com>, mail_id: LDO_-EQnv4hN, Hits: -4.664, size: 3611, queued_as: C1B346A88E, 684 ms

Email suspect : 
02:00 mail amavis[1035]: (01035-01) Passed SPAM {RelayedTaggedInbound,Quarantined}, [209.85.167.49]:43126 [209.85.167.49] <guillaume.ladriere2@gmail.com> -> <test@l1-2.ephec-ti.be>, quarantine: Z/spam-Z9Sq0kzf46zg.gz, Queue-ID: 806246A887, Message-ID: <CAMyTHa8E48-aTZZhJ45yLnZ483bOndTHO1yGBWz_4H9y3Gx0DQ@mail.gmail.com>, mail_id: Z9Sq0kzf46zg, Hits: 997.682, size: 3646, queued_as: ECA8E6A88E, 1290 ms
2025-04-14T15:29:54.013657+02:00 mail postfix/smtp-amavis/smtp[1951]: 806246A887: to=<test@l1-2.ephec-ti.be>, relay=127.0.0.1[127.0.0.1]:10024, delay=1.8, delays=0.48/0.01/0.02/1.3, dsn=2.0.0, status=sent (250 2.0.0 from MTA(smtp:[127.0.0.1]:10025): 250 2.0.0 Ok: queued as ECA8E6A88E)

# 3. Serveur mail secondaire (bonus)
Si vous avez mis en place un serveur mail secondaire, documentez la configuration choisie.  