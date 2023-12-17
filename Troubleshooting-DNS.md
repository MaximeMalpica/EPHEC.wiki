* Titre : Troubleshooting DNS
* Nom : Malpica Arana
* Prénom : Maxime
* Matricule : HE202259
* Classe : 2TL2
* Date : 17/12/2023

## SITUATION 1
### Collecte des symptômes
Commande utilisé : 
* ping 192.168.0.1 ; Cette commande permet de vérifier la connectivité entre 2 machines. Je l'ai utilisée pour vérifier la connectivité entre client -1 et le resolver.
* dig www.google.com ; Cette commande permet de vérifier si un serveur DNS fonctionne correctement avec une URL donnée en paramètre. Je l'ai utilisée pour vérifier la connectivité a internet.
* Wireshark sur le resolver ; Wireshark permet permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Je l'ai donc utilisé sur le cable menant resolver pour analyser le traffic du resolver. 

Resultat obtenu : 

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/0e3f6248-9255-488c-aa98-85d85614d023)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/551f6b3d-9341-4b46-aa20-e9e39e69f468)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/2db217ef-bb10-4326-a850-9ea27a09ccd9)

Conclusion :

Le client -1 arrive a contacter le resolver mais lors d'un requête dns il n'arrive pas a savoir a quel adresse il doit effectuer la demande. Le resolver ne reçoit aucune requête et le client -1 affiche un message d'erreur qui indique qu'aucun server est joignable.

### Description du problème 

### Proposition de solution 


## SITUATION 2
### Collecte des symptômes

### Description du problème 

### Proposition de solution 


## SITUATION 3
### Collecte des symptômes

### Description du problème 

### Proposition de solution 
