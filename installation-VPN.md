## VPN pour travailler a distance

### 1. Objectif du guide
Ce document explique comment configurer un serveur OpenVPN d’accès distant sur pfSense, en combinant SSL/TLS avec une authentification par nom d’utilisateur et mot de passe


### 2. Création de l’autorité de certification (CA)
Chemin dans l’interface : System > Certificates > Authorities > +Add
- Nom descriptif : openvpn
- Nom commun (Common Name) : openvpn-ca
- Code pays : BE

<img width="1508" height="645" alt="Capture d&#39;écran 2026-02-05 093305" src="https://github.com/user-attachments/assets/613f973e-027a-4bf2-a54d-6760ba197158" />

***


### 3. Génération du certificat du serveur OpenVPN
Chemin : System > Certificates > Certificates > +Add/Sign (ne pas toucher au certificat HTTPS par défaut de l’interface)
- Nom descriptif : OpenVPN-Server
- Autorité de certification : openvpn-ca (créée à l’étape précédente
- Nom commun : openvpn.local
- Type : Server Certificate
- Noms alternatifs du sujet (SAN) : openvpn.local

<img width="1469" height="754" alt="Capture d&#39;écran 2026-02-05 093317" src="https://github.com/user-attachments/assets/0e9dc4be-3e93-4143-b904-9c5dec95ae40" />

***


### 4. Création de la liste de révocation (CRL)
Chemin : System > Certificates > Revocation > +Add
- Autorité de certification : openvpn-ca
- Nom descriptif : openvpn-crl

<img width="1580" height="467" alt="Capture d&#39;écran 2026-02-05 093325" src="https://github.com/user-attachments/assets/0e6011c6-25db-4400-84e1-0e29f1817a52" />

***


### 5. Création de l’utilisateur VPN
Chemin : System > User Manager > +Add
- Nom d’utilisateur : votre identifiant
- Mot de passe : un mot de passe fort, d’au moins 20 caractères, conformément à la politique du projet (un mot de passe temporaire plus simple peut être utilisé pour les tests, à condition de le changer ensuite)
- Cocher l’option : Create a user certificate
- Nom descriptif du certificat utilisateur : openvpn-user-cert
- Autorité de certification : openvpn-ca



### 6. Installation de l’utilitaire d’exportation client OpenVPN
Chemin : System > Package Manager > Available Packages
- Rechercher le paquet openvpn-client-export et l’installer
Cet outil permet d’exporter des profils .ovpn adaptés à chaque plateforme, avec les certificats et clés intégrés dans un seul fichier



### 7. Configuration du serveur OpenVPN
Chemin : VPN > OpenVPN > Servers > +Add
- Description : OpenVPN-RA-SSL-UserAuth
- Mode : Remote Access (SSL/TLS + User Auth)
- Autorité de certification du pair : openvpn-ca
- Liste de révocation (CRL) : openvpn-crl
- Certificat du serveur : OpenVPN-Server (ni le certificat HTTPS par défaut, ni un certificat utilisateur)
- Protocole / Port : UDP/1194
- Réseau tunnel IPv4 : votre adresse ip défini
- Réseaux IPv4 locaux : les réseaux qui doivent être accessible 
- Connexions simultanées : selon vos besoins
- Autoriser les connexions multiples : activé

<img width="1487" height="366" alt="Capture d&#39;écran 2026-02-05 093508" src="https://github.com/user-attachments/assets/65e58833-619f-43e4-91be-452db951503b" />


### 8. Règles de pare‑feu minimales
Attention spécifique à EPHEC : pour pouvoir se connecter au VPN depuis le réseau EPHEC, il faut désactiver les options suivantes sur l’interface WAN :
- Block private networks and loopback addresses
- Block bogon networks
Ces options peuvent être réactivées plus tard si elles ne sont plus nécessaires pour la sécurité
La règle pour OpenVPN est très peu restrictive pour le test et le debugage mais dans la configuration finale celle-ci sera plus stricte

<img width="1542" height="374" alt="Capture d&#39;écran 2026-02-05 093340" src="https://github.com/user-attachments/assets/4f5946c9-499d-4395-83b9-a7e34854ef3a" />

<img width="1545" height="386" alt="Capture d&#39;écran 2026-02-05 093349" src="https://github.com/user-attachments/assets/eac51b9f-b31f-402b-a2a6-d1b1bf51be2e" />


Règles recommandées :

Onglet OpenVPN : autoriser le trafic depuis le réseau OpenVPN vers les lan internes

Onglet WAN : autoriser le trafic entrant UDP vers le port configuré pour OpenVPN

### 9. Export de la configuration client
Chemin : VPN > OpenVPN > Client Export
- Si la configuration est correcte, l’utilisateur apparaît en bas de la liste
- Choisissez l’option « Inline configuration (most clients) » pour simplifier l’usage : cela regroupe toutes les clés et certificats dans un seul fichier .ovpn

### 10. Modification de la ligne « remote » dans le profil client
Ouvrir le fichier .ovpn exporté

Repérer la ligne :
remote xxx.xxx.xxx.xxx 1194 udp4

La remplacer par :
remote 193.190.65.8x udp4
Cette modification permet au client de se connecter à l’adresse IP publique et au port de notre groupe 



## VPN inter-groupe 
Nous avons planifiez un vpn intergroupe le choix inital était IPsec cependant nous n'avons pas réussi à le configuré.

Nous avons suivi le tuto de netgate : https://docs.netgate.com/pfsense/en/latest/recipes/ipsec-s2s-psk.html

La configuration d'un IPsec se fait en 2 partie, d'abord on doit "monter" le tunnel vpn et ensuite nous pourront décrire vers quel réseau nous allons, etc.
**Bien faire attention a ce que tous soit identique (presque tous, il y à quelques changement à faire) entre les deux sites**


## Configuration du site A

### phase 1

Dans pfsense : VPN > IPsec > tunnel >"add p1"

- Description : « tunnel to site D »
- Key Exchange : IKEv2 (si possible)
- Interface : WAN
- Remote Gateway : 193.190.65.86 (ip public du site a joindre)
- Authentification : Mutual PSK
- Clé pré-partagée : cliquer sur générer 
- Chiffrement : AES-256, Hash SHA256, DH Group 14
- Durée de vie (Life Time) : 28800 sec

Options avancées :
- Child SA Close Action : Restart/Reconnect
- Dead Peer Detection : checked 


### Phase 2 (IPsec)

Dans pfsense : VPN > IPsec > tunnel > Ajouter P2
- Description : Exemple réseau LAN
- Mode : Tunnel IPv4
- Réseau local : LAN Subnet
- Réseau distant : 192.168.1.0/24
- Protocole : ESP
- Chiffrement : AES256-GCM
- PFS : DH Group 14 
- Life Time : 3600 sec
- Enregistrer puis Appliquer les changements

### Règles Firewall
Autoriser le trafic entrant depuis le sous-réseau distant (192.168.1.0/24) vers le LAN local, mettre une règle simple et renforcer plus tard


## Configuration du site B
Procéder de la même manière que Site A.

Modifications principales :
- Description P1 : « ExampleCo Austin Office »
- Remote Gateway : 198.51.100.3
- Life Time P1 : 31680 sec (10 % plus long que Site A)
- Child SA Start Action : None (Responder Only)
- Child SA Close Action : Close Connection
- Phase 2 réseau distant : 10.3.0.0/24
- Life Time P2 : 5400 sec (10 % plus long que Site A)

Ajouter les règles firewall pour autoriser le trafic depuis Site A vers Site B.

### Vérification du tunnel

Dans pfsense : Status > IPsec pour vérifier si le tunnel est Established.

Si non, tester avec un ping sur le réseau distant ou cliquer sur Connect VPN.
Consulter les logs IPsec si nécessaire (Status > System Logs).

Etant donnée que le pfsense est derrière un routeur qui s'occupe de la NAT, il faut faire en sorte qu'il forward les paquets destiné au pfsense.
Pour ce faire il faut aller sur le routeur et faire en sorte que les paquets avec comme port 4500 (NAT-T) et 500 (IKE) soit redirigé vers le firewall comme sur la photo ci-dessous.


<img width="790" height="139" alt="Capture d&#39;écran 2026-02-05 154626" src="https://github.com/user-attachments/assets/18b6dafd-c6cf-4430-9470-bb1c25e0b651" />


***

Cependant nous n'avons pas réussi a faire fonctionner le VPN, les logs semblent montrer qu'il y à une négociation de connexion suivi d'échec. Ca peut indiquer une mauvaise configuration. De plus sur notre routeur nous avons eux ces messages d'erreurs : "FastEthernet0/0 : the fragment table has reached its maximum threshold 16"

En rassemblant ces différents indices, je suppose que la configuration de l'IPsec de notre coté à été mal configuré ce qui en résulte a plusieurs erreur. cependant suite à un manque de temps nous avons décidé de ne pas continuer et de porter notre attention sur des services plus important.
