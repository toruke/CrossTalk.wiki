https://cyberopti.com/se-connecter-switch-routeur-cisco/

commande a retenir : `picocom /dev/ttyUSB0 -b 9600`

Building configuration...

Current configuration : 1842 bytes
!
! Last configuration change at 13:09:20 UTC Mon Jan 2 2006
! NVRAM config last updated at 12:50:17 UTC Mon Jan 2 2006
! NVRAM config last updated at 12:50:17 UTC Mon Jan 2 2006
version 15.1
service timestamps debug datetime msec
service timestamps log datetime msec
no service password-encryption
!
hostname R1
!
boot-start-marker
boot-end-marker
!
!
!
no aaa new-model
dot11 syslog
ip source-route
!
!
!
!         
!
ip cef
multilink bundle-name authenticated
!
crypto pki token default removal timeout 0
!
!
!
!
license udi pid CISCO1841 sn FCZ14169041
username admin secret 4 AKZSv.zM.F4mCEGYy7LqSbWBzyGVrmeLWfaQCrGTCcU
!
!
ip ssh version 2
!
!
!
!
interface FastEthernet0/0
 description LAN
 ip address 10.0.1.254 255.255.255.0
 ip nat inside
 ip virtual-reassembly in
 duplex auto
 speed auto
!
interface FastEthernet0/1
 description WAN
 ip address 193.190.65.85 255.255.255.240
 ip access-group WAN_IN in
 ip nat outside
 ip virtual-reassembly in
 duplex auto
 speed auto
!
interface Serial0/1/0
 no ip address
 shutdown
 clock rate 125000
!
interface Serial0/1/1
 no ip address
 shutdown
 clock rate 125000
!
interface FastEthernet0/0/0
 no ip address
!         
interface FastEthernet0/0/1
 no ip address
!
interface FastEthernet0/0/2
 no ip address
!
interface FastEthernet0/0/3
 no ip address
!
interface Vlan1
 no ip address
!
ip forward-protocol nd
!
no ip http server
no ip http secure-server
!
ip nat inside source list 1 interface FastEthernet0/1 overload
ip route 0.0.0.0 0.0.0.0 193.190.65.81
!
ip access-list extended WAN_IN
 deny   tcp any any eq telnet
 deny   tcp any any eq 22
 deny   icmp any any echo
 permit ip any any
!
access-list 1 permit 10.0.0.0 0.0.255.255
!
control-plane
!
line con 0
 logging synchronous
line aux 0
line vty 0 4
 exec-timeout 5 0
 login local
 transport input ssh

## 🔌 **Interfaces configurées**

**FastEthernet0/0** (LAN)

- IP : `10.0.1.254/24` (réseau 10.0.1.0)
- Côté interne du NAT
- Sert de passerelle pour votre réseau local

**FastEthernet0/1** (WAN)

- IP publique : `193.190.65.85/28` (masque 255.255.255.240)
- Côté externe du NAT
- Connexion Internet avec ACL de sécurité

**Autres interfaces** : Serial0/1/0, Serial0/1/1 et FastEthernet0/0/0-3 sont inactives ou non configurées.

## 🛡️ **Sécurité**

**NAT/PAT** : Configuré avec overload (tous les appareils du réseau 10.0.0.0/16 partagent l'IP publique)

**ACL "WAN_IN"** appliquée sur l'interface WAN bloque :

- Telnet (port 23) depuis l'extérieur
- SSH (port 22) depuis l'extérieur
- Ping ICMP depuis l'extérieur

**Accès administratif** :

- Utilisateur `admin` avec mot de passe chiffré (type 4 - SHA256)
- SSH v2 activé
- Accès VTY (lignes 0-4) : SSH uniquement, timeout de 5 minutes
- Telnet et HTTP/HTTPS désactivés

## 🌐 **Routage**

Route par défaut : `0.0.0.0/0 → 193.190.65.81` (votre passerelle Internet)

## ⚙️ **Configuration système**

- Version IOS : 15.1
- Logs avec horodatage
- CEF (Cisco Express Forwarding) activé
- Pas de chiffrement des mots de passe dans le fichier de config (sauf pour l'utilisateur admin)
