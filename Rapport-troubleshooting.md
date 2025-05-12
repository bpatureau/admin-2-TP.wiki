# 1. Bug report

## Description du bug :
Lors de la configuration de notre DNS nous avons eu un bug qui nous empêchais de résoudre le nom `l1-2.ephec-ti.be`.

### Résultat attendu :
La commande `dig l1-2.ephec-ti.be` doit nous renvoyer le NS et `dig www.l1-2.ephec-ti.be` doit nous renvoyer l'ip du VPS de Bastien.
 
### Résultat obtenu :
`dig l1-2.ephec-ti.be`
```
; <<>> DiG 9.18.33-1~deb12u2-Debian <<>> l1-2.ephec-ti.be
;; global options: +cmd
;; Got answer:
;; ->>HEADER<<- opcode: QUERY, status: SERVFAIL, id: 63978
;; flags: qr rd ra; QUERY: 1, ANSWER: 0, AUTHORITY: 0, ADDITIONAL: 1

;; OPT PSEUDOSECTION:
; EDNS: version: 0, flags:; udp: 1232
;; QUESTION SECTION:
;l1-2.ephec-ti.be.              IN      A

;; Query time: 35 msec
;; SERVER: 213.186.33.99#53(213.186.33.99) (UDP)
;; WHEN: Sat May 10 15:27:13 UTC 2025
;; MSG SIZE  rcvd: 45
```

## Système concerné :

- **Infrastructure :**
    - Serveur DNS dans un container docker sur un VPS 

- **Schéma :**
![schema-reseau](https://github.com/user-attachments/assets/02aa7858-73f8-4c18-8c69-ff6dc9f9409b)

- **Logiciels :**
    - Image du serveur dns : internetsystemsconsortium/bind9:9.18

- **Configuration :**
- `Dockerfile` :
```
FROM internetsystemsconsortium/bind9:9.18

ADD named.conf /etc/bind/named.conf
ADD l1-2.zone /etc/bind/l1-2.zone

RUN chown -R bind:bind /etc/bind/

ENTRYPOINT []
CMD ["/usr/sbin/named", "-g", "-c", "/etc/bind/named.conf", "-u", "bind"]
```

- Fichier zone `/etc/bind/l1-2.zone` :
```
$TTL 86400
@   IN  SOA ns.l1-2.ephec-ti.be. admin.l1-2.ephec-ti.be. (
        2025041420  ; Serial (YYYYMMDDXX)
        21600       ; Refresh
        3600        ; Retry (1h)
        1209600     ; Exp
        86400       ; Valeur par défaut du TTL négatif
)

; Les NS
@   IN  NS  ns.l1-2.ephec-ti.be.

; Les A
ns      IN  A    54.36.180.26
www     IN  A    54.36.181.70
mail    IN  A    54.36.180.122
@       IN  A    54.36.180.26
```

- Fichier de configuration bind `/etc/bind/named.conf` :
```
options {
        directory "/var/cache/bind";
        // version statement for security to avoid hacking known weaknesses
        // if the real version number is revealed
        version "not currently available";
        allow-query { any; };
        allow-query-cache { none; };
        recursion no;
};

zone "l1-2.ephec.ti.be." {
        type master;
        file "/etc/bind/l1-2.zone";
        allow-transfer {
                none;
        };
        inline-signing yes;
        dnssec-policy default;
};
```

## Reproduction du bug :
1. Créer cette strucutre de fichier et remplir le contenu de ces fichiers avec les fichiers correspondant ci-dessus:
```
DNS/
├── named.conf
├── l1-2.zone
└── Dockerfile
```

2. Démmarer le serveur DNS :
- Se déplacer dans le dossier DNS où se trouvent le Dockerfile et les deux fichiers de configs 
- Construire l'image : 
```
docker build -t dns .
```

- Lancer le conteneur avec : 
```
docker run -d --name dns -p 53:53/udp -p 53:53/tcp dns
```

3. Exécuter :
   ```bash
   dig l1-2.ephec-ti.be
   ```
4. Observer l'erreur de résolution / l'absence de réponse

## Analyse préliminaire :
- **Commande :** `dig l1-2.ephec-ti.be`
- **Résultat :** aucun enregistrement retourné
- **Conclusion :** une erreur de config dns

# 2. Analyse du problème

## Symptôme 1
- Commande : depuis un poste client sur Internet, effectuer un ```ping l1-2.ephec-ti.be```. 
- Résultat obtenu : impossible de ping
![image](https://github.com/user-attachments/assets/1d8fd920-dcc2-483a-a701-a4059a2b270d)

- Conclusions : 
	- Le ping n'a pas pu partir vers une adresse IP => La résolution DNS n'a pas renvoyé d'adresse

## Symptôme 2
- **Commande :** trace wireshark d'un ```ping l1-2.ephec-ti.be``` depuis un poste client sur Internet. 
- **Résultat :**
![image](https://github.com/user-attachments/assets/72216e8d-4446-4047-8cd2-7f353fe2ca5d)
![image](https://github.com/user-attachments/assets/92d89323-9605-41c4-a057-d71af6f29304)

- **Conclusion :** `Server failure AAAA l1-2.ephec-ti.be` la résolution qui est censée être apportée par le serveur dns ne fonctionne pas. On a un problème au niveau du serveur dns.

## Symptôme 3
- Commande : depuis un poste client sur Internet, effectuer un ```dig l1-2.ephec-ti.be```. 
- Résultat obtenu : 
<br> ![image](https://github.com/user-attachments/assets/2586e03c-0357-48c0-81ca-d9c20412bbe8)

- Conclusions : 
	- Le dig ne nous a pas renvoyé d'enregistrement A => le serveur dns ne renvois pas de record A pour cette addresse

## Symptôme 4
- Commande : depuis un poste client sur Internet, effectuer un ```dig @<ip-serveur-dns> l1-2.ephec-ti.be```. 
- Résultat obtenu : 
<br> ![image](https://github.com/user-attachments/assets/0d72e13c-a844-40e2-8382-cd9ed58e6973)

- Conclusions : 
	- Le dig ne nous a pas renvoyé d'enregistrement A => le serveur dns **de notre zone** ne renvois pas de record A pour cette addresse. Nous somme maintenant sur que le problème vient de notre zone, au niveau de notre serveur dns.

## Symptôme 5
- Commande : analyse du fichier de config de la zone : `cat l1-2.zone`. 
- Résultat obtenu : 
<br> ![image](https://github.com/user-attachments/assets/9e411444-091c-4ecb-9a0e-f92a1df75974)

- Conclusions : 
	- A priori aucun soucis car les enregistrements A sont bien présents

## Symptôme 6
- Commande : analyse du fichier de config du serveur : `cat named.conf`. 
- Résultat obtenu : 
<br> ![image](https://github.com/user-attachments/assets/c605b410-8b9e-4fa3-80dd-e1187574242f)

- Conclusions : 
	- Nous regardons si le fichier pointe bien vers la bonne zone, c'est ici qu'on trouve le bug, plus d'explications au point 3.




# 3. Explication du problème
- **Bug :** cette ligne : `zone "l1-2.ephec.ti.be." {`. Est erronée, le nom de la zone est mal écrit, on a un "." au lieu d'un "-" entre `ephec` et `ti`
- **Conséquence :** Le fichier de config du dns dirige vers une autre zone qui n'existe pas (`l1-2.ephec.ti.be.`) et donc notre zone `l1-2.ephec-ti.be` n'est pas valide. Notre ficher zone est configuré pour donner des records A aux requêtes concernant la zone `l1-2.ephec.ti-be.` et non `l1-2.ephec.ti.be.` donc quand on demande la zone `l1-2.ephec-ti.be.` par exemple avec un `ping l1-2.ephec-ti.be.` aucun enregistrement A n'est renvoyé.

# 4. Correction du bug
1. Modifier le fichier `nano named.conf` et remplacer la ligne 
```
zone "l1-2.ephec.ti.be." {
```
Par la ligne (remplacer le "." par un "-") :
```
zone "l1-2.ephec-ti.be." {
```

2. Sauvegarder et fermer le fichier
3. Redémarrer le docker :
```
docker stop dns
```
```
docker start dns
```

# 5. Validation

## Procédure
1. Exécuter 
```
ping l1-2.ephec-ti.be
```
- **Résultat attendu :** Le ping passe 

2. Exécuter 
```
dig l1-2.ephec-ti.be
```
- **Résultat attendu :** Réception d'une IP correspondante à un record A 

## Vérification
1.
- **Commande :** `ping l1-2.ephec-ti.be`
- **Résultat :** Le ping passe bien. <br>
![image](https://github.com/user-attachments/assets/27b6e82d-8ab3-49a6-8d14-fe4a5907c608)

2.
- **Commande :** `dig l1-2.ephec-ti.be`
- **Résultat :** Le dig nous donne l'enregistrement A correspondant. <br>
![image](https://github.com/user-attachments/assets/47051eb9-8911-43b1-bacf-990d28a7e066)

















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