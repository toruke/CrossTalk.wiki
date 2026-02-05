## Configuration du switch L3-01


```cisco
hostname L3-01
ip routing

vlan 10
 name GUEST


vlan 100
 name DMZ

vlan 20
 name DEV

vlan 40
 name DATACENTER

vlan 99
 name MGMT

vlan 999
 name NATIVE

interface Vlan10
 ip address 10.2.10.10 255.255.255.0
 no shutdown

interface Vlan20
 ip address 10.2.20.10 255.255.255.0
 no shutdown

interface Vlan100
 ip address 10.2.100.10 255.255.255.0
 no shutdown

interface Vlan40
 ip address 10.2.4.10 255.255.255.0
 no shutdown

interface Vlan99
 ip address 10.2.99.10 255.255.255.0
 no shutdown

ip route 0.0.0.0 0.0.0.0 10.2.99.253
ip route 10.3.0.0 255.255.255.0 10.2.99.252

interface FastEthernet0/5
 switchport mode trunk
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 999

interface FastEthernet0/3
 switchport access vlan 40
 switchport mode access

interface FastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,99
 switchport trunk native vlan 999
 switchport mode trunk
 switchport nonegociate

```
## A rajouter


- [ ] Domaine
- [ ] Clé RSA
- [ ] SSH v2
- [ ] Mot de passe
- [ ] Sécurisation des lignes VTY
- [ ] Sécurisation console





```cisco
ip domain-name monreseau.local

crypto key generate rsa modulus 2048

ip ssh version 2

username admin secret MonMotDePasseFort
service password-encryption

line vty 0 4
 transport input ssh
 login local
 exec-timeout 10 0

line console 0
 login local

```

### Ajout du L3-02

* activer interface et la mettre en trunk
* activer OSPF
* activer EtherChannel

```cisco
interface FastEthernet0/23-24
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,40,99,100
 channel-group 1 mode active
 no shutdown

interface Port-channel1
 switchport mode trunk
 switchport trunk allowed vlan 10,20,40,99,100
 no shutdonw

router ospf 1
 router-id 1.1.1.1
 network 10.0.10.0 0.0.0.255 area 0
 network 10.0.20.0 0.0.0.255 area 0
 network 10.0.100.0 0.0.0.255 area 0
 network 10.0.4.0 0.0.0.255 area 0
 network 10.0.99.0 0.0.0.255 area 0

```
