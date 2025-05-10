# 1. Bug report

## Titre :
Erreur de résolution DNS du domaine l1-2.ephec-ti.be suite à une faute dans l'enregistrement MX

## Description du bug :
La résolution DNS du domaine l1-2.ephec-ti.be ne fonctionne pas correctement pour les mails. L'enregistrement MX contient une erreur de syntaxe qui empêche son bon fonctionnement.

### Résultat attendu :
La commande `dig MX l1-2.ephec-ti.be` retourne l'adresse du serveur de mail (mail.l1-2.ephec-ti.be).

### Résultat obtenu :
L'enregistrement MX n'est pas reconnu correctement à cause d'un point final mal placé dans `mail.l1-2.ephec-ti.be.FIchier` (erreur de frappe).

![Erreur dig](https://example.com/screenshot-dig-mx-error.png)

## Système concerné :

- **Infrastructure :**
    - Client sur VM externe
    - Serveur DNS sur VM DNS (IP: 192.168.X.X)

- **Schéma :**
    (client) ---> (VM DNS)

- **Logiciels :**
    - BIND9 - version 9.18

- **Configuration :**
    - Fichier zone : `/etc/bind/l1-2.zone`
    - Fichier de configuration BIND : `/etc/bind/named.conf`

## Reproduction du bug :
1. Modifier le fichier de zone avec l'enregistrement MX erroné :
   ```
   @       IN  MX 10   mail.l1-2.ephec-ti.be.FIchier
   ```
2. Redémarrer le serveur DNS
3. Exécuter :
   ```bash
   dig MX l1-2.ephec-ti.be
   ```
4. Observer l'erreur de résolution ou l'absence de réponse

## Analyse préliminaire :
- **Commande :** `dig MX l1-2.ephec-ti.be`
- **Résultat :** aucun enregistrement retourné
- **Conclusion :** une faute de frappe empêche la reconnaissance du champ MX

# 2. Analyse du problème

## Symptôme 1
- **Commande :** `dig MX l1-2.ephec-ti.be`
- **Résultat :** pas de réponse utile
- **Conclusion :** enregistrement MX incorrect ou absent

## Symptôme 2
- **Commande :** inspection du fichier `/etc/bind/l1-2.zone`
- **Résultat :**
   ```
   @       IN  MX 10   mail.l1-2.ephec-ti.be.FIchier
   ```
- **Conclusion :** faute de frappe dans l'adresse du serveur MX ("FIchier" collé à la fin de l'adresse)

# 3. Explication du problème
- **Bug :** l'adresse d'hôte pour l'enregistrement MX contient une erreur typographique.
- **Conséquence :** l'adresse n'est pas résolvable, et l'enregistrement MX est donc ignoré par le serveur DNS.

# 4. Correction du bug
1. Modifier le fichier `/etc/bind/l1-2.zone` en corrigeant l'enregistrement MX :
   ```
   @       IN  MX 10   mail.l1-2.ephec-ti.be.
   ```
2. Sauvegarder et fermer le fichier
3. Redémarrer BIND9 :
   ```bash
   systemctl restart bind9
   ```

# 5. Validation

## Procédure
1. Exécuter `dig MX l1-2.ephec-ti.be`
   - **Résultat attendu :** l'enregistrement MX doit pointer vers `mail.l1-2.ephec-ti.be.`

2. Tester un envoi de mail vers `user@l1-2.ephec-ti.be` depuis un autre hôte (si applicable)
   - **Résultat attendu :** pas d'erreur de résolution DNS

## Vérification
- **Commande :** `dig MX l1-2.ephec-ti.be`
- **Screenshot ou résultat :**
   ```
   ;; ANSWER SECTION:
   l1-2.ephec-ti.be.  86400  IN  MX  10 mail.l1-2.ephec-ti.be.
   ```
- **Conclusion :** le problème est résolu


# TEMPLATE
# 1. Bug report

Cette section doit être publiée à deux endroits : 
- dans la section Issues de votre repository de groupe
- dans la page Wiki contenant l'ensemble de votre rapport de troubleshooting

Elle contiendra les éléments suivants : 

- Un titre, décrivant brièvement mais précisément le bug et son contexte
- Un descriptif du bug, avec des screenshots illustrant les symptômes, avec :  
	- le résultat normalement attendu
	- le résultat obtenu (bug)
- Un descriptif du système dans lequel le bug se produit
	- infrastructure impliquée (idéalement avec un schéma)
	- logiciels utilisés (avec leur version)
	- configurations utilisées (pointeurs vers les fichiers)
- Les étapes précises pour reproduire le bug
- Eventuellement (pour l'issue Github) : un début d'analyse, listant quelques symptômes déjà collectés avec : 
	- la commande ou l'outil utilisé, et dans quel contexte (machine source et machine cible notamment)
	- le résultat obtenu  (screenshot)
	- la conclusion que vous tirez de cette étape d'analyse

# 2. Analyse du problème

Dans cette section, vous listez systématiquement tous les symptômes collectés.  Pour chaque étape, vous donnez, brièvement mais précisément : 
- la commande ou l'outil utilisé, et dans quel contexte (machine source et machine cible notamment)
- le résultat obtenu  (screenshot)
- la conclusion que vous tirez de cette étape d'analyse

## Exemple de premier symptôme
- Commande : depuis un poste client sur Internet, effectuer un ```ping www.lx-y.ephec-ti.be```. 
- Résultat obtenu : 100% de perte, request timeout
- Conclusions : 
	- Le ping a pu partir vers une adresse IP => La résolution DNS a renvoyé une adresse
	- Le ping n'est pas revenu => l'hôte est down ou les messages ICMP sont filtrés.  
## Second symptome
- Commande : ....
- Résultat obtenu : ... 
- Conclusions : .... 

# 3. Explication du problème 
Détaillez ici ce qui posait problème  : 
- Le bug en lui-même : ligne de config erronnée, opération non effectuée, ... 
	- Ex : le serveur DNS n'a pas été redémarré après modification du fichier de zone
- L'explication : pourquoi cette erreur a mené aux symptômes observés.  
	- Ex : Tant que les configurations ne sont pas rechargées par ex. par un redémarrage, le serveur continue sur la version du fichier de zone qu'il a en mémoire, sans tenir compte des changements effectués sur le disque.  

# 4. Correction du bug
Donner les étapes pour corriger le bug. 

# 5. Validation

## Procédure
Documentez les étapes d' procédure de validation pour s'assurer que le bug est bien solutionné.  
1.  Commande 1 - résultat attendu
2. Commande 2 - résultat attendu
3. ... 

## Vérification
- Appliquez votre procédure et prouvez, en copiant ou en montrant un screenshot du résultat de chaque commande, que votre problème est résolu. 