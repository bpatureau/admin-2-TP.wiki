# Ici nous verrons toutes les erreurs que nous avons pu rencontrer 

## TP4
### Erreur 1 - port déjà utilisé :

<br>![image](https://github.com/user-attachments/assets/2867b66c-4670-4617-a123-9d0977142fce)
- ça ne fonctionne pas car le port 53 est utilisé. Après recherches il est utilisé par systemd-resolv
<br>![image](https://github.com/user-attachments/assets/36355f7b-3d87-4515-91ff-dad614764cbd)
- systemd-resolv est un dns par défaut de linux, ici il ne nous sert pas car ovh à déjà mis en place un dns. On peut donc le désactiver
<br>![image](https://github.com/user-attachments/assets/9433b932-6b67-4f59-b8d8-6c7d120889ad)

### Erreur 2 - entrypoint :
 
<br> ![image](https://github.com/user-attachments/assets/6c2a2af7-b6d1-401b-85b9-65fe419e95cd)
- le conteneur démarrait mais s'arrêtait aussi tôt, après de longues recherches et tests : le problème vient du fait que l'image de base définit déjà un ENTRYPOINT ce qui provoque l'erreur « extra command line arguments ». Il faut donc overide l'ENTYPOINT pour que nos commandes soit prisent en compte.
<br> ![image](https://github.com/user-attachments/assets/bfe0cf6a-9682-410d-89b6-ca1e3417f311)