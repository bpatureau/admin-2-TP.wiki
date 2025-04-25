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