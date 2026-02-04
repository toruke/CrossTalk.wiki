## Configuration du switch L3-01


```cisco
hostname L3-01
ip routing

vlan 100
 name vlan_DMZ

vlan 20
 name vlan_DEV

vlan 40
 name vlan_DATACENTER

vlan 99
 name vlan_MGMT

interface Vlan10
 ip address 10.0.10.10 255.255.255.0
 no shutdown

interface Vlan20
 ip address 10.0.20.10 255.255.255.0
 no shutdown

interface Vlan100
 ip address 10.0.100.10 255.255.255.0
 no shutdown

interface Vlan40
 ip address 10.0.4.10 255.255.255.0
 no shutdown

interface Vlan99
 ip address 10.0.99.10 255.255.255.0
 no shutdown

ip route 0.0.0.0 0.0.0.0 10.0.99.253
ip route 10.0.4.0 255.255.255.0 10.0.4.2

interface GigabitEthernet0/1
 switchport access vlan 99
 switchport mode access

interface GigabitEthernet0/2
 switchport access vlan 40
 switchport mode access

interface FastEthernet0/1
 switchport trunk encapsulation dot1q
 switchport trunk allowed vlan 10,20,99
 switchport mode trunk

```
## A rajouter