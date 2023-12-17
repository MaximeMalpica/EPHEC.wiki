## Situation 1
### Collecte des symptômes
* _links http://www.formation.lab_ : Links me permet de visualiser la page web http://www.formation.lab via le terminal. Ici on observe une erreur "Connection refused" 
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/368a710d-aaa8-40be-9940-5cbcd15dcb4f)
* Wireshark : Wireshark me permet de visualiser les requêtes effectué au niveau du client en profondeur. 
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/b228fc74-9adf-419d-9a2d-fe8a2122b24f)

### Description du problème
Le site est http://www.formation.lab inaccessible et on peut voir sur la trace Wireshark que le client n’y a pas accès. On voit qu’il y a bien un échange mais dès que le client essaye d’appeler le serveur apache, on
voit que le serveur renvoie “RST” donc n’arrive pas à atteindre le serveur.

### Proposition de solution
Dans un premier temps, on vérifier si le processus apache2 fonctionne et si il écoute sur le bon port. on peut voir que le processus apaceh2 est bien actif mais celui-ci n'écoute pas sur le bon port. Il écoute sur le port 8080 alors que le port devrait être 80.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/648e2e82-83c9-4dbb-a303-1245e79b799c)

J'ai donc modifier le port dans le fichier /etc/apache2/apche2.conf.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/6800f671-1c10-4913-90d0-606b79ee73be)

Une fois le numéro de port modifier, la commande _links http://www.formation.lab_ affiche bien la page par défaut. De plus les paquets sur Wireshark sont bien transmis et reçu.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/fdc31573-cf4f-463e-a6c1-ed01a5366200)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/e4c749c4-3855-4faf-8084-1ab5326b4c7b)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/0490b631-aacb-4dbc-a776-0ddaa7123794)

## Situation 2
### Collecte des symptôme
* _links http://www.formation.lab_ : Links me permet de visualiser la page web http://www.formation.lab via le terminal. Ici on observe une erreur "404 Not Found".
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/64fdc232-a78c-43b6-967a-a78c47b35694)
* Wireshark : dd
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/cfbc0d55-3d6f-451d-8208-39061e1137ce)

### Description du problème

### Proposition de solution
