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

<pre>en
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
crypto key generate rsa
1024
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
 ip address 10.0.99.20 255.255.255.0
 no shutdown
exit

ip default-gateway 10.0.99.1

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
 switchport port-security violation restrict
 switchport port-security mac-address sticky
 exit

"interface vlan 40- DATACENTER"
int fa0/19
 switchport mode trunk
 switchport trunk allowed vlan 100
 switchport nonegotiate
 switchport trunk native vlan 999
 exit


"interface vlan 100 - DMZ"
int fa0/17
 switchport mode trunk
 switchport trunk allowed vlan 100
 switchport nonegotiate
 switchport trunk native vlan 999
 exit


"interface vlan 99- MGMT"
int range fa0/21-24
 switchport mode access
 switchport access vlan 99
 spanning-tree portfast
 switchport port-security
 switchport port-security maximum 1
 switchport port-security violation restrict
 switchport port-security mac-address sticky


</pre>


A rajouter :
- l'ip domaine-name (pour faire ssh)