## Situation 1
### Collecte des symptômes
* _links http://www.formation.lab_ : Links me permet de visualiser la page web http://www.formation.lab via le terminal. ici on observe une erreur "Connection refused" 
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/368a710d-aaa8-40be-9940-5cbcd15dcb4f)
* Wireshark : Wireshark me permet de visualiser les requêtes effectué au niveau du client en profondeur. Je peux notamment 
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/b228fc74-9adf-419d-9a2d-fe8a2122b24f)
### Description du problème
Le site est http://www.formation.lab inaccessible et on peut voir sur la trace Wireshark que le client n’y a pas accès. On voit qu’il y a bien un échange mais dès que le client essaye d’appeler le serveur apache, on
voit que le serveur renvoie “RST” donc n’arrive pas à atteindre le serveur.
### Proposition de solution

## Situation 1
### Collecte des symptômes

### Description du problème

### Proposition de solution
