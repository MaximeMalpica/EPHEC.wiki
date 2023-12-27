* Titre : Troubleshooting WEB
* Nom : Malpica Arana
* Prénom : Maxime
* Matricule : HE202259
* Classe : 2TL2
* Date : 17/12/2023

## Situation 1
### Collecte des symptômes
* _links http://www.formation.lab_ : Links me permet de visualiser la page web http://www.formation.lab via le terminal. Ici on observe une erreur "Connection refused" 
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/368a710d-aaa8-40be-9940-5cbcd15dcb4f)
* Wireshark : Wireshark me permet de visualiser les requêtes effectué au niveau du client en profondeur. Ici je remarque un flag "RST" lors de ma tentative de connection. 
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/b228fc74-9adf-419d-9a2d-fe8a2122b24f)

### Description du problème
Le site http://www.formation.lab est inaccessible et on peut voir sur la trace Wireshark que le client n’y a pas accès. On voit qu’il y a bien un échange DNS afin de récupérer l'adresse IP du server apache mais dès que le client essaye d’appeler le serveur apache avec son IP celui-ci lui renvoie un flag “RST” dès sa tentative de synchronisation. Il a donc un problème d'écoute (de reception des requêtes http) au niveau du server apache.

### Proposition de solution
Dans un premier temps, on vérifier si le processus apache2 fonctionne et si il écoute sur le bon port. 
Via la commande _netstat -nltpu_ : je peux visualiser les différents processus et a quel port il sont associé.
On peut voir que le processus apache2 est bien actif mais celui-ci n'écoute pas sur le bon port. Il écoute sur le port 8080 alors que le port devrait être 80 afin de respecter le protocole http.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/648e2e82-83c9-4dbb-a303-1245e79b799c)

J'ai donc modifier le port dans le fichier de configuration /etc/apache2/apache2.conf.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/6800f671-1c10-4913-90d0-606b79ee73be)

Une fois le numéro de port modifier, sur client-1 pour j'effectue la commande _links http://www.formation.lab_, celle-ci affiche bien la page par défaut. De plus les paquets sur Wireshark sont bien transmis et reçu.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/fdc31573-cf4f-463e-a6c1-ed01a5366200)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/e4c749c4-3855-4faf-8084-1ab5326b4c7b)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/0490b631-aacb-4dbc-a776-0ddaa7123794)

## Situation 2
### Collecte des symptôme
* _links http://www.formation.lab_ : Links me permet de visualiser la page web http://www.formation.lab via le terminal. Ici on observe une erreur "404 Not Found".
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/64fdc232-a78c-43b6-967a-a78c47b35694)
* Wireshark : Wireshark situé au niveau du client va me permettre de vérifier si il y a potentiellement des pertes de paquet entre le client et le server web.
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/cfbc0d55-3d6f-451d-8208-39061e1137ce)

### Description du problème
Le site nous renvoie un message d’erreur expliquant qu’il y aurait un potentiel problème de configuration mais il y a bien une discussion entre le client et le serveur et aucune perte.

### Proposition de solution
Dans un premier temps, nous allons vérifier minutieusement le fichier de configuration /etc/apache2/apache2.conf. On peut déjà apercevoir qu'il manque la ligne `DirectoryIndex index.html` qui permet d'indiquer quel fichier doit être utilisé comme page d'index par défaut.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/3377919b-ddf0-45d3-a2af-8b596be8a381)

J'ai donc ajouter cette ligne au fichier de configuration.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/a6bdaf23-c0c4-43a9-b29a-cac28c741aca)

Une fois le fichier de configuration modifier, je me redirige sur le client-1 et effectue la commande _links http://www.formation.lab -force-html_ pour vérifier mes modifications et celle-ci affiche bien la page par défaut. De plus les paquets sur Wireshark sont bien transmis et reçu, le paquet sélectionner est la page html.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/2facf0f5-893c-46a4-b397-5072bbe12228)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/4ff5c107-3b17-4312-91e7-3c8dad3f6839)



