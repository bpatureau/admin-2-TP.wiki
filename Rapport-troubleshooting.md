## 1. Rapport de bug
[Lien vers le bug report complet](https://github.com/bpatureau/admin-2-TP/issues/1)
## 2. Analyse
### Wireshark 
- Voici une capture wireshark effectuée sur l'interface `docker0` lors de la tentative de lancement du container
<br>![image](https://github.com/user-attachments/assets/663d904f-5d4f-4874-ac7f-c746be706d5d)
<br>Voici ce qu'on peut en conclure :
- Seuls deux paquets ICMPv6 Multicast Listener Report ont été observés. Cela correspond à l’instanciation de l’interface réseau du conteneur, mais aucune communication IP n’a eu lieu ensuite.
- Conclusion : le conteneur ne démarre pas correctement ou sa commande se termine trop vite pour générer du trafic réseau. Le problème ne semble pas lié au réseau, mais plutôt à la commande de démarrage ou au contenu du conteneur.

### Logs
- On peut voir les logs en effectuant cette commande :
```
docker logs container
```
```
usage: named [-4|-6] [-c conffile] [-d debuglevel] [-D comment] [-E engine]
             [-f|-g] [-L logfile] [-n number_of_cpus] [-p port] [-s]
             [-S sockets] [-t chrootdir] [-u username] [-U listeners]
             [-X lockfile] [-m {usage|trace|record}]
             [-M fill|nofill]
usage: named [-v|-V|-C]
named: extra command line arguments
```
- Lors de l'exécution du conteneur, la commande `named` retourne une erreur de syntaxe.
# 3. Explication du problème
- Enfaite l'iamge qu'on utilise inclus un ENTRYPOINT qui définis déjà une commande named, sauf que nous on redéfinis une commande named avec des paramètres sauf que étant donnée que le container inclus déjà une commande named, il rajoute notre commande et donc génére une erreur : extra command line argument 


3. Explication du problème
L'image Docker utilisée définit déjà un ENTRYPOINT qui exécute la commande named. Lorsque nous lançons le conteneur en spécifiant une commande named avec des paramètres supplémentaires, Docker combine cette commande avec l'ENTRYPOINT. Cela a pour effet d'ajouter des arguments en double ou en trop à named, ce qui génère l'erreur suivante :

arduino
Copier
Modifier
named: extra command line arguments
En résumé, Docker exécute quelque chose comme :

bash
Copier
Modifier
ENTRYPOINT ["named"]
combiné avec notre commande :

bash
Copier
Modifier
CMD ["named", "-c", "/etc/bind/named.conf"]
ce qui donne :

bash
Copier
Modifier
named named -c /etc/bind/named.conf
et c’est cette double présence de named qui entraîne l'erreur.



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