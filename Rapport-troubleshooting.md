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
- On peut voir que les logs contiennent l'aide par défaut quand une commande `named` est mal écrite au niveau des paramètres.