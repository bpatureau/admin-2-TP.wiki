# Ici nous verrons toutes les erreurs que nous avons pu rencontrer 

## TP4
### Erreur 1 :
<br>![image](https://github.com/user-attachments/assets/2867b66c-4670-4617-a123-9d0977142fce)
- ça ne fonctionne pas car le port 53 est utilisé. Après recherches il est utilisé par systemd-resolv
<br>![image](https://github.com/user-attachments/assets/36355f7b-3d87-4515-91ff-dad614764cbd)
- systemd-resolv est un dns par défaut de linux, ici il ne nous sert pas car ovh à déjà mis en place un dns. On peut donc le désactiver
<br>![image](https://github.com/user-attachments/assets/9433b932-6b67-4f59-b8d8-6c7d120889ad)
