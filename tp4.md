# TP4 : Mise en place et sécurisation du DNS public
>Noms des auteurs : Bongartz, Patureau, Ladrière
<br>Date de réalisation : 11/03/2025
# 1. Installation et configuration de Bind en tant que serveur autoritaire sur un VPS   
## 1.1. Préparation
### Mise en place de l'environnement de travail.  
**Organisation du VPS**

- Sur mon VPS (maxime) nous avons fait un user nommé dns qui est dans le group `docker`. C'est ici que nous configurerons notre dns.
<br>![image](https://github.com/user-attachments/assets/a00bd349-998b-4716-9a64-a033c0d32959)
- Nous avons créé un répertoire dns, c'est ici que toutes les configs en rapport avec le dns seront, liés grâce à un bind mount.
<br>![image](https://github.com/user-attachments/assets/da853b93-f842-448f-ad30-e97f29a4694e)

**Votre repository Github et son Wiki**
- repo : https://github.com/bpatureau/admin-2-TP
- wiki : https://github.com/bpatureau/admin-2-TP/wiki

### Nom de domaine 

- Notre nom de domaine est donc : `l1-2.ephec-ti.be`
 
## 1.2. Mise en place du serveur autoritaire

### 1.2.1 Premier test du container

![image](https://github.com/user-attachments/assets/09bef8ad-9963-49da-8bd4-81aba8d3fbfe)
![image](https://github.com/user-attachments/assets/2867b66c-4670-4617-a123-9d0977142fce)
- ça ne fonctionne pas car le port 53 est utilisé. Après recherches il est utilisé par systemd-resolv
![image](https://github.com/user-attachments/assets/36355f7b-3d87-4515-91ff-dad614764cbd)
- systemd-resolv est un dns par défaut de linux, ici il ne nous sert pas car ovh à déjà mis en place un dns. On peut donc le désactiver
![image](https://github.com/user-attachments/assets/9433b932-6b67-4f59-b8d8-6c7d120889ad)
- on peut maintenant tester 
<br> ![image](https://github.com/user-attachments/assets/f4e48892-f471-4ad6-879c-b0ac459ff975)
- puisque nous n'avons pas configuré de zones DNS pour ce serveur Bind, il ne sait pas comment résoudre les noms de domaine. En conséquence, la réponse de dig est une erreur
  
### 1.2.2. Configuration du mode autoritaire 

- Pour chacune des trois fonctionnalités listées plus haut, quelle(s) instruction(s) permet sa mise en oeuvre?
![image](https://github.com/user-attachments/assets/ac0568ab-afda-42e8-ad59-30629e4f69a9)

- Pourquoi interdit-on la récursion ? 
Car c'est un serveur autoritaire son rôle est donc de répondre uniquement aux requêtes concernant ses propres zones.

- Devez-vous configurer une zone inverse pour votre sous-domaine ?  Pourquoi ?  
Ce n'est pas obligatoire mais ça peut être utile donc autant le faire pour ainsi bénéficier d'une résolution nom -> ip. 

Reproduisez ici votre fichier ```named.conf``` ainsi que votre fichier de zone.  Indiquez également pour chacun le lien vers la version courante sur le repository.  

- named.conf [(lien vers le repo)](https://github.com/bpatureau/admin-2-TP/blob/master/named.conf) :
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

zone "l1-2.ephec-ti.be." {
	type master;
	file "/etc/bind/l1-2.zone";
	allow-transfer {
		none;
	};
};
```

- l1-2.zone [(lien vers le repo)](https://github.com/bpatureau/admin-2-TP/blob/master/l1-2.zone) :

```
$TTL 86400
@   IN  SOA ns1.l1-2.ephec-ti.be. admin.l1-2.ephec-ti.be. (
        2024031205  ; Numero de serie (YYYYMMDDXX)
        3600        ; Rafraichissement 
        1800        ; Reessai 
        1209600     ; Expiration 
        86400       ; Valeur par défaut du TTL négatif
)

; Les NS
@   IN  NS  ns1.l1-2.ephec-ti.be.

; Les A 
ns1	IN A	54.36.180.26
www	IN A	54.36.181.70

```

Faites le bilan de la validation : 
- Quelles commandes avez-vous utilisées? 
<br>- Une fois les fichers named.conf et l1-2.zone testés et créés dans notre répertoire de travail, voici la comande pour lancer le docker : 
```
docker run \
		-d \
        --name=dns \
        -p 53:53/udp \
        -p 53:53/tcp \
        --mount type=bind,source=/home/dns/dns/named.conf,target=/etc/bind/named.conf \
        --mount type=bind,source=/home/dns/dns/l1-2.zone,target=/etc/bind/l1-2.zone \
        internetsystemsconsortium/bind9:9.18
```

- Ensuite on vérifie si tout va bien :
<br> ![image](https://github.com/user-attachments/assets/16fc9fdd-1ecc-4b79-8266-ed8c6082d52d)
> on peut voir que le container tourne
- Puis on test dig google et www.l1-2.ephec-ti.be
![image](https://github.com/user-attachments/assets/8ce39994-adc4-4120-9bbe-56024880e9da)
![image](https://github.com/user-attachments/assets/c7a81ffa-8e5a-494f-b1d1-7fb2f802b306)
> on peut voir que l'on reçois bien l'ip qu'on a définis pour le www de notre zone. Donc notre serveur DNS fait son travail correctement.
 
## 1.2.3. Construction d'une image pour votre serveur autoritaire

- Documentez votre Dockerfile. 
<br> ![image](https://github.com/user-attachments/assets/5a6c687c-1db9-4b8c-95f2-4d701fdd83a4)
> - FROM : se base sur une image bind
> - ADD : on ajoute les 2 fichiers de configs (`named.conf` et `l1-2.zone`) aux bons endroits 
> - CMD : on fais en sorte que le bind utilise bien nos fichiers de configs

- Comment avez-vous validé votre image ? 
- Galères : 
<br> ![image](https://github.com/user-attachments/assets/6c2a2af7-b6d1-401b-85b9-65fe419e95cd)
- le conteneur démarrait mais s'arrêtait aussi tôt, après de longues recherche et tests : le problème vient du fait que l'image de base définit déjà un ENTRYPOINT ce qui provoque l'erreur « extra command line arguments ». Il faut donc overide l'ENTYPOINT pour que le notre soit pris en compte.
<br> ![image](https://github.com/user-attachments/assets/bfe0cf6a-9682-410d-89b6-ca1e3417f311)
- on build une image sur base de notre Dockerfile
<br> ![image](https://github.com/user-attachments/assets/625ce56d-9fb1-4211-8bdd-b5d139456a5c)
- on lance un conteneur sur base de l'image avec `docker run -d --name dns -p 53:53/udp -p 53:53/tcp l1-2-dns
`
- puis on teste dig pour voir si ça fonctionne
<br> ![image](https://github.com/user-attachments/assets/c7a81ffa-8e5a-494f-b1d1-7fb2f802b306)
- Voici une liste non exaustive de commandes qui nous ont été utiles :
> - docker ps 
> - docker ps -a 
> - docker logs 
> - docker rm 
> - docker rmi
> - ...
 



## 1.3. Délégation de la zone

- Indiquez ici les deux Resource Records à transférer à la zone parente
- `l1-2    IN    NS    ns.l1-2.ephec-ti.be.` 
- `ns.l1-2 IN    A     54.36.180.26`
- Montrez via des screenshots que la délégation fonctionne.  
![image](https://github.com/user-attachments/assets/1eddbc48-857f-4f8f-b133-33fe0f7ae1f0)
- on reçoit bien le RR NS et le Glue Record on peut maintenant tester le ping :
![image](https://github.com/user-attachments/assets/bf567dec-5a0d-425f-8a0e-9f042290f552)
- ça ping bien

## 1.4. Validation du serveur autoritaire

- Indiquez le screenshot avec l'état de validation Zonemaster (ici c'est un screen pris après que le dnssec ait été configuré)
![image](https://github.com/user-attachments/assets/fe0c4a36-79c5-4b9f-b836-18efe77a511d)

- 1) Diversité des adresses ip des serveurs dns
![image](https://github.com/user-attachments/assets/55cabd04-310b-4f7f-a257-17cc757f28aa)
<br> ça manques de disversité dans les adresses ip des serveurs dns pour la résilience, dans notre cas ces erreurs sont normalee étant donné qu'on à qu'un seul serveur dns.

- 2) Enregistrement dns inverse
![image](https://github.com/user-attachments/assets/1557021a-1d21-4c85-bba9-52e35ba265e1)
<br> C'est normal étant donné que c'est la zone parente qui gère les enregistrements inverses

- 3) Absence du record DS ce qui est normal étant donné qu'on a pas pu mettre de record DS dans la zone parente qui n'est pas gèrée par nous
<br> ![image](https://github.com/user-attachments/assets/ecf5e513-3991-45a6-912a-ba7b698c1884)

- 4) Nombre minimale de NS ce qui es normal étant donné qu'on a qu'un seul NS
<br> ![image](https://github.com/user-attachments/assets/3e8bf43a-cfa4-4ed7-87dd-331e8359c1ba)

- 5) Effectivement ici nous devons update le fichier de zone 
<br> ![image](https://github.com/user-attachments/assets/330e43ec-72df-45f8-a071-5d47749cb55d)

<br> Fichier de base : <br>
```
$TTL 86400
@   IN  SOA ns.l1-2.ephec-ti.be. admin.l1-2.ephec-ti.be. (
        2024031210  ; Serial (YYYYMMDDXX)
        14400       ; Refresh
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

; cnames
blog    IN  CNAME   www

; MX record
@       IN  MX 10   mail.l1-2.ephec-ti.be.

; ACME challenge
_acme-challenge.l1-2.ephec-ti.be. 86400  IN  TXT "68sC-Z3hBbZv34HZUMCbGAcG8qEQ0Nby_gdpm1fpKHM"
```
<br> Fichier modifié : <br>
```
$TTL 86400
@   IN  SOA ns.l1-2.ephec-ti.be. admin.l1-2.ephec-ti.be. (
        2024031210  ; Serial (YYYYMMDDXX)
        14400       ; Refresh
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

; cnames
blog    IN  CNAME   www

; MX record
@       IN  MX 10   mail.l1-2.ephec-ti.be.

; ACME challenge
_acme-challenge.l1-2.ephec-ti.be. 86400  IN  TXT "68sC-Z3hBbZv34HZUMCbGAcG8qEQ0Nby_gdpm1fpKHM"
```

- changements 

> refresh : augmenté à 14400.<br>
> retry : diminué à moins de 1H : 30min (1800).<br>
> enregistrement MX : Ajout d’un MX pointant vers mail.l1-2.ephec-ti.be. <br>
> Validation SPF : pas de changement car ceci sera configuré plus tard lorsque l'on travaillera sur le mail. <br>

<br> Nombre minimal de NS : il faudrait avoir plusieurs NS pour la redondance, dans notre cas on ne va pas le faire.
<br> Présence des enregistrements de la colle de la zone parente dans la zone : cette erreur est liée à cette enregistrement dans la zone enfant :
<br>![image](https://github.com/user-attachments/assets/1964a6af-bc6b-497a-a7ed-a5518528235a)
> dans l'idéale c'est la zone parente qui devrait gèrer les glue record, mais dans notre cas on va laisser ça comme ca.

- 5) Erreur:Les NS peuvent être résolus : c'est aussi un problème lié au fait que c'est la zone enfant qui gère les glue record au lieu de la zone parente
<br>![image](https://github.com/user-attachments/assets/911c7d55-1690-44a4-ac69-3f27de439068)

# 2.  Sécurisation DNSSEC

## 2.1. Génération des clés et signature de la zone

- ### Documentez les modifications effectuées
- On ajoute ces lignes à notre zone :
<br> ![image](https://github.com/user-attachments/assets/6c0a7acd-c46b-46d0-bd8c-a1701f444ac8)

- ### Après redémarrage de votre serveur, quels changements observez-vous? 
- On peut voir avec la commande `dig DNSKEY l1-2.ephec-ti.be +dnssec` des enregistrements RRSIG et DNSKEY ce qui s'ignifie que la zone est bien signée.
![image](https://github.com/user-attachments/assets/2277dbaa-5333-46dd-b742-81a7889a127f)


## 2.2. Validation de la clé publique via la zone parente

- ### Documentez la procédure de création du record DS
1) Localiser la KSK : `/var/cache/bind/Kl1-2.ephec-ti.be.+013+51503.key`
2) Créez le Record DS au départ de la clé KSK : `dnssec-dsfromkey -2 Kl1-2.ephec-ti.be.+013+51503.key`
<br>![image](https://github.com/user-attachments/assets/5d0c538f-2e94-4038-8904-f2940dd8df60)

- Reproduisez ici votre record DS. 
<br>`l1-2.ephec-ti.be. IN DS 51503 13 2 889C5B1CED7C76318B8A0AC06CC9C90171B68FEEFBE59BF0D786C085830A6DC4`

## 2.3. Tester la sécurisation d'une zone DNS

- `https://dnssec-analyzer.verisignlabs.com/`
<br> ![image](https://github.com/user-attachments/assets/dc9f8224-c59e-4ee1-a4db-8892e17a19df)

- `https://dnsviz.net`
<br> ![image](https://github.com/user-attachments/assets/5f0a1765-e46c-4d74-bb37-f7cb47159c16)
> effectivement, les seules erreurs sont liées au fait qu'on à pas de record DS dans la zone parente

- `dig +dnssec www.l1-2.ephec-ti.be A`
<br> ![image](https://github.com/user-attachments/assets/a0c4e8a6-968b-4968-8b2a-9bcfabe6b761)
> on on reçoit bien les records RRSIG et A mais par contre pas de flag ad ce qui est normal car dans le cadre de ce tp nous n'avont pas configuré de record DS dans la zone parente

- `dig +dnssec l1-2.ephec-ti.be DNSKEY`
<br> ![image](https://github.com/user-attachments/assets/6087f09d-3b36-4ef6-a8ac-837f0127ecb4)
> voici la DNSKEY

- Pour l'avant dernier point, non on ne peut pas voir le record DS pour la zone parente étant donné que l'on ne la pas configué

- `delv l1-2.ephec-ti.be`
<br> ![image](https://github.com/user-attachments/assets/bc2adf96-1abe-41e9-a95c-0c43cb8dd530)
> toutes ces erreurs sont liées au fait qu'on à pas pu valider la chaîne de confiance à cause du manque de record DS dans la zone parente

## 2.4. Configurer un résolveur pour valider le DNSSEC

  
- L'instructions Bind qui permet de contrôler si un résolveur effectue une validation DNSSEC est :
1) dnssec-validation :
<br>auto : Activation automatique de la validation DNSSEC (valeur par défaut).
<br>yes : Activation explicite de la validation DNSSEC.
<br>no : Désactivation de la validation DNSSEC.