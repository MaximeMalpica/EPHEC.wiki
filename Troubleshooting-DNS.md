* Titre : Troubleshooting DNS
* Nom : Malpica Arana
* Prénom : Maxime
* Matricule : HE202259
* Classe : 2TL2
* Date : 17/12/2023

## SITUATION 1
### Collecte des symptômes
Commande : 
* _ping 192.168.0.1_ ; Cette me permet de vérifier la connectivité entre 2 machines. Je l'ai utilisée pour vérifier la connectivité entre client -1 et le resolver. Je remarque donc que ces 2 machines sont bien connecté entre elle, du moins elle sont en mesure de communiqué correctement.
* _dig www.google.com_ ; Cette commande me permet de vérifier si un serveur DNS fonctionne correctement avec une URL donné en paramètre. Je l'ai utilisée pour vérifier la connectivité a internet. Je remarque que cette commande pose problème.
* Wireshark sur le resolver ; Wireshark me permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Je l'ai donc utilisé sur le cable menant au resolver pour analyser le traffic du resolver. Je remarque que le client n'effectue pas de requête DNS en vers le resolver.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/0e3f6248-9255-488c-aa98-85d85614d023)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/551f6b3d-9341-4b46-aa20-e9e39e69f468)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/2db217ef-bb10-4326-a850-9ea27a09ccd9)

### Description du problème 
Le client-1 arrive a établir une connection avec le resolver mais ne semble ne pas reconnaître le resolver en tant que le serveur à contacter lors d'une requête DNS. Lors d'une requête DNS. L'erreur la plus probable réside dans le fait que le serveur DHCP n'a pas connaissance de l'adresse du resolver en raison d'une configuration défectueuse. 

### Proposition de solution 
* Ajout de _option domain-name-servers 192.168.0.1_ dans le fichier etc/dhcp/dhcpd.conf du DHCP. Cette option va permettre au client -1 d'être informer de l'adresse IP a contacté si il souhaite effectué une requête dns.
* _dig www.google.com_ ; Cette commande permet de vérifier si un serveur DNS fonctionne correctement avec une URL donné en paramètre. Je l'ai utilisée pour vérifier la connectivité a internet.
* Wireshark sur le resolver pour vérifier que le resolver reçois et réponds à la requête DNS

## SITUATION 2
### Collecte des symptômes
Commande :
* _dig www.google.com_ ; Cette commande me permet de vérifier si un serveur DNS fonctionne correctement avec une URL donné en paramètre. Je l'ai utilisée pour vérifier la connectivité a internet. Je remarque que la requête s'effectue ici normalement.
* _dig resolver.formation.lab_ : Cette commande me permet de vérifier la connectivité au domaine formation.lab. Ici je remarque, le resolver n'arrive pas a résoudre cette requête DNS.
* _dig dhcpd.formation.lab_ : Cette commande me permet d'effectué une deuxième requête dns afin de vérifier que le problème n'est pas lié a une seul adresse.
* Wireshark sur le résolver ; Wireshark me permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Je l'ai donc utilisé sur le cable menant au resolver pour analyser le traffic du resolver. Ici je remarque que le resolver n'arrive pas a résoudre les requêtes DNS pour la zone formation.lab.
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/aca2e864-bf5c-4791-b1f0-8898da17159a)

### Description du problème 
L'observation faite ici indique que le DNS n'arrive tout simplement pas a résoudre les requêtes vers la zone formation.lab, comme ci celle-ci n'existait pas. Cette zone devrait rediriger la requête vers le SOA, qui indiquera quelle adresse IP fournir. L'erreur est donc un manque d'information au niveau du resolver. Cela donne l'impression a une mauvaise configuration ou un oubli au niveau de son fichier de configuration.

### Proposition de solution 
* Ajout des lignes suivante dans le fichier etc/bind/named.conf du resolver:

`zone "formation.lab." IN {`
`type forward;`
`forwarders { 192.168.0.2; };`
`forward only;`
`};`
`zone "0.168.192.in-addr.arpa." IN {`
`type forward;`
`forwarders { 192.168.0.2; };`
`forward only;`
`};`

Ces lignes permettent donc au resolver de savoir quel SOA contacter pour une requête DNS vers la zone formation.lab.

* Test _dig resolver.formation.lab_ et _dig dhcpd.formation.lab_ pour vérifier le bon fonctionnement des requêtes DNS pour le domaine formation.lab.
* Wireshark sur le résolver ; Wireshark me permet d'analyser les paquets qui sont envoyés sur le réseau et de lire leur contenu. Je l'ai donc utilisé sur le cable menant au resolver pour analyser le traffic du resolver, celui-ci m'indique que le DNS répond bien avec l’IP de sur serveur resolver de l’intranet.

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/3faf01e1-3cbf-4bf0-a80a-29a1305b9efd)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/9ec68a68-cde4-45ea-9335-8d945625221f)


## SITUATION 3
### Collecte des symptômes
Commande :
* dig _resolver.formation.lab_ : Cette commande me permet d'effectué une requête dns vers le domaine formation.lab.
* Wireshark sur le résolveur : Wireshark me permet d'analyser les paquets qui sont envoyés entre le client -1 et le resolver.
* Log SOA : Les log du SOA sont utilisé pour trouver le message d'erreur renvoyé au démarrage du service DNS.

### Description du problème 
Le SOA semble incapable de charger la zone formation.lab lors du démarrage du service DNS. L'erreur la plus probable réside dans une mauvaise configuration du fichier de zone de formation.lab.

### Proposition de solution 
* Le problème résidait dans le fait que la zone ne se terminait pas par un point, ce qui conduisait le service à ajouter "formation.lab" à la fin de chaque adresse (par exemple, "soa.formation.lab.formation.lab"). La résolution a consisté à ajouter un point à la fin du nom de domaine (par exemple, de "soa.formation.lab" à "soa.formation.lab.").

![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/24feac22-a83b-475e-902b-dd0d39d48b2c)
![image](https://github.com/MaximeMalpica/EPHEC/assets/147186523/f9590165-639e-40e8-867a-737ebc78d204)
