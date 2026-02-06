# troubleshoot, détection de port

Utiliser PuTTY pour avoir accès au configuration du switch 

Lorsque l'on branche le switch au pc si dans le gestionnaire de périphérique on ne vois pas le port serial (COM), il faut installer un pilote [ATEN](https://oemdrivers.com/usb-aten-uc232a)

Grace à ca on peut avoir accès au port COM qu'on utilisera dans PuTTY pour pouvoir accéder au switch

<img width="313" height="112" alt="image" src="https://github.com/user-attachments/assets/a3a2a087-6ac6-4d58-943d-052a545ee3e6" />

# PuTTY

Une fois le port COM visible, dans PuTTY on sélectionne Serial --> COM5 (nom du port) on laisse la vitesse tels quel et on click sur `open`

<img width="717" height="569" alt="image" src="https://github.com/user-attachments/assets/86ad34cb-8ae9-4c25-a214-23ca6d532d23" />

Lorsqu'on appuie sur open on à accès au switch

<img width="708" height="475" alt="image" src="https://github.com/user-attachments/assets/1f2d5fe8-e156-41f5-b61f-73729cc0070f" />

# Configuration du Switch L2-01

<pre>
en
conf t
hostname L2-01
no ip domain-lookup


line console 0
     logging synchronous
     login 
     exit

service password-encryption

spanning-tree mode rapid-pvst

--SSH-- (obligation d'avoir un domaine pour)
ip domain-name crosstalk.local
crypto key generate rsa
2048
ip ssh version 2

--VTY--
line vty 0 15
  login
  transport input ssh
  exit

--creation des Vlan--
vlan 10
 name GUEST
vlan 20
 name DEV
vlan 40
 name DATACENTER
vlan 100
 name DMZ
vlan 99
 name MGMT
vlan 999
 name NATIVE

--ip int vlan 99--
interface vlan 99
 ip address 10.2.99.20 255.255.255.0
 no shutdown
exit

ip default-gateway 10.2.99.1

--associer les interface--

"interface pour relier les switch entre eux"
interface range g0/1-2
 switchport mode trunk
 switchport trunk allowed vlan 10,20,40,99,100
 switchport nonegotiate
 switchport trunk native vlan 999
 exit



"interface vlan 10- GUEST"
int range fa0/1-12
 switchport mode access
 switchport access vlan 10
 spanning-tree portfast
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 exit

"interface vlan 20- DEV"
int range fa0/13-16
 switchport mode access
 switchport access vlan 20
 spanning-tree portfast
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky
 exit


"interface vlan 99- MGMT"
int range fa0/21-24
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation shutdown
 switchport port-security mac-address sticky


</pre>


# Sécurisation

## 1) sécuriser l'accès

Par défaut, certains switchs on une interface web qui peut être vulnérable et non chiffré. On vas alors couper l'accès 
<pre>
no ip http server
no ip http secure-server
</pre>

On active le chiffrement des mots de passe locaux grâce à : 
<pre>service password-encryption </pre>

Dans `line console 0` et dans `line vty 0 15`, il faut s'assurer d'avoir un `login local` afin de garantir l'authentification de la personne qui se connecte au switch

Pour se faire il faut définir au moins un utilisateur global dans le switch 
<pre> username [nom] privilege 15 secret [mot_de_passe_robuste] </pre>

privilege 15 --> donne le droit administratif total lors de la connection

secret --> chiffre le mdp

### SSH (Secure shell)

Pour que SSH fonctionne, le switch exige qu'on ai défini un mot de passe pour passer en mode privilégié.
<pre> enable secret</pre>

C'est un protocole réseau qui établit des connexions chiffrées entre des ordinateurs et qui permet un accès à distances sécurisé. Il chiffre les données échangées, empêchant les attaquants de lire les informations transmises.

Il permet aussi de vérifier l'identité des utilisateurs via une paire de clé _(clé public sur le serveur, clé privée sur le client)_.

Tout ce qui est envoyer ensuite est chiffré et ne peut être déchiffré qu'avec la clé privée de l'utilisateur.

<pre>
# Configuration du SSH
ip domain-name ton-reseau.local
crypto key generate rsa   #Permet de générer les clé de chiffrement pour que personne ne puisse le trafic sur le réseau
2048
ip ssh version 2
</pre>

### Line VTY

Ce sont des ports d'entrée virtuelle qui permet de gérer le switch a distance
<pre>line vty 0 15</pre>

--> 0 15 : signifie qu'on ouvre 16 session en simultanée.

Ce qui permet a plusieurs administrateur de se connecter en même temps.

<pre>transport input ssh </pre>

C'est un filtre qui decide quel language peut passer, ici on va dire qu'on autorise que ssh.

## 2) Port-security

Permet de sécuriser un port d’accès en contrôlant les adresses MAC qui arrivent sur les ports. Chaque tramle qui va entrer sera vérifiée sur base de son adresse MAC source pour déterminer s'il y a une violation de sécurité ou non.

<pre>
 switchport port-security                        #active le port-security, sans ca il ne sera pas actif
 switchport port-security maximum 1              #nombre d'ad MAC source pouvant être accepter par le switch sur le port
 switchport port-security violation restrict     #défini le mode de raction (restrict --> GUEST, shutdown --> DEV et MGMT
 switchport port-security mac-address sticky     #enregistre les adresses MAC actuellement branchées. Même après un redémarrage, il s'en souviendra et n'acceptera que celles-là.
</pre>

Restrict : Laisse le port allumé, mais jette tout les paquets qui viennent de l'adresse MAC non autorisée. Pas besoin de réactivé le port manuellement 

Shutdown : Dès qu'une adresse MAC non autorisée se branche, le port s'éteint complètement (il passe en état `err-disabled`). La petite lumière sur le switch devient orange ou s'éteint. L'intru est physiquement coupé du réseau. Demande une intervention manuelle pour réactiver le port.

## 3) Spanning-tree

C'est un protocole de couche 2 qui permet d'éviter les boucle. On utilise des BPDU (Bridge Protocol Data Unit) pour la communication entre les switchs, ils sont échangées à intervalles très courts et envoyées sous forme de trames multicast à l’adresse MAC 01-80-C2-00-00-10.

Le switch qui aura la priorité la plus basse deviendra ROOT BRIDGE.

Le ROOT BRIDGE sert de point de référence pour tous les autres switches. Une fois élu, chaque switch de la topologie va calculer le meilleur chemin pour l’atteindre.

Sur les interfaces ont met : 

<pre> spanning-tree portfast</pre>

Pour accélérer la connection

En général STP est lent. Si on débranche un cable ou qu'un switch tombe en panne le réseau peut mettre jusqu'à 30 ou 50 secondes pour retrouver un chemin de secours. Pendant ce temps, tout est coupé.

Avec Rapid-PVST, le temps est d'environ 2-3 secondes.

<pre> spanning-tree mode rapid-pvst </pre>

### BPDU Guard

<pre> spanning-tree bpduguard enable </pre>

Permet de protéger les ports configurer avec Portfast. Ils ne doivent jamais recevoir de BPDU, car ils sont censés être connectés à des périphériques finaux (des ordinateurs ou des imprimantes), et non à d’autres switchs.

Si quelqu'un branche un switch sur un port "portfast", le BPDU Guard le détecte et coupe tout immédiatement pour éviter une boucle fatale.

## 4) Trunk et Vlan Native

On met les interfaces qui relie les switchs entre eux en mode trunk, permettant de transporter le trafic de plusieurs VLAN sur une seule liaison physique.

<pre>
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 switchport nonegotiate          
 switchport trunk native vlan 999 
</pre>

Allowed --> c'est une liste qui permet de dire quel Vlan peuvent empreinter le chemin

nonegotiate --> Désactive le protocole DTP(Dynamic Trunking Protocol. On ordonne d'être en Trunk.

trunk native vlan 999 --> parfois le traffic n'as pas de tag, ce traffic non étiqueté est envoyer dans ce vlan. Ca permet d'éviter les attaques de saut de Vlan


## 5) DHCP snooping

C'est une technique qui permet de configurer le switch pour écouter le traffic DHCP et arrêter tous les paquets malveillant qui se ferais passer pour un DHCP. Il défini les ports de confiance et les ports "non-sûre".

Par défaut quand snooping est acitvé, le switch considère tous les ports comme "non-sûre" et bloque donc tous les messages venant d'un serveur DHCP. Cette commande dit au switch de faire confiance et qu'il peut laisser passer les réponses.
<pre>ip dhcp snooping trust (sur interface trunk). </pre>

On va activer en globalité la surveillance du DHCP avec cette commande : 
<pre>ip dhcp snooping </pre>

Parfois le switch ajoute une "étiquette" (l'option 82) au message mais certain serveur n'aime pas trop ca et abandonne le paquet. En mettant un `no` devant la commande suivante on enleve cette étiquette pour être sûre que tout le monde se comprend
<pre> no ip dhcp snooping information option </pre>

On va ensuite sélectionner les vlan pour lesquels on souhaite utiliser la surveillance DHCP. Ici on protège le VLAN 10, 20 et 99
<pre>
ip dhcp snooping vlan 10,20,99
</pre>

## 6) DAI (Dynamic ARP Inspection)

C'est une fonction de sécurité qui rejette les paquets ARP non valides et malveillants. Cela permet d'éviter les attaques de type man-in-the-middle, il intercepte, enregistre et rejette les paquets ARP ayant des liaisons d’adresses IP à MAC non valides.

On va utiliser les commandes suivantes:
<pre>ip arp inspection vlan 10,20,99</pre>

Qui va servir à surveillé tous les échanges ARP qui passe dans les Vlan, le switch vérifira chaque message ARP savoir si l'expéditeur ment sur son identité.

La commande : 
<pre>ip arp inspection trust </pre>
Elle est mise sur l'interface qui relie le switch au switch L3, pour éviter de rejeter le message venant du Switch L3. 

Le DAI dépend de la base de données du DHCP snooping. Si un équipement a une ip fixe (ex: switch L3), il ne sera pas dans la base du DHCP c'est pour ca que le `trust` est trè important ou alors il faut créer nos propre 'ARP ACL'