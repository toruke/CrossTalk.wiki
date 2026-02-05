# Configue
## interface 
- Wan : 10.0.0.253 vtnet1 = vmbr1
- Lan : 10.1.99.253 vtnet0 = vmbr0

gateway = 10.0.0.254 = R1


vmbr1 = 10.0.1.252 gateway 10.0.1.254
vmbr0 = 10.0.2.254


## ALIAS

<pre>

MGMT_net: 10.2.99.0/24
DMZ_net: 10.1.0.0/16
DNS_ext_host: 1.1.1.1, 8.8.8.8
ALL_LAN_net: 10.0.0.0/8
LAN_USER_net: 10.2.0.0/16
DATACENTER_net: 10.3.0.0/16
VPN_net: 10.0.3.0/24
GUEST_net: 10.2.10.0/24
SRV_MGMT: 10.3.99.21
ALL_SRV: DMZ_net, DATACENT_net (scraping sur tout les SRV)
!RFC1918: ALL_LAN_net, 172.16.0.0/12, 192.168.0.0/16 (tout ce qui n'est pas une IP privée)
SRV_R_PROXY: 10.1.0.12
SRV_DATA_SQL: 10.3.99.22 (DMZ utilise la DB)
SRV_DCs: 10.3.99.16, 10.3.99.19
SRV_MAIL: 10.1.0.16
SRV_FTP: 10.1.0.13
DNS_dmz: 10.1.0.10
DNS_int: 10.3.99.16
FILE_SRV: 10.3.99.20



MONITORING_AGENTS: TCP 9100, TCP 9188
LOKI: TCP 3100 
MGTM_SCRAPE_PROM: TCP 9100,TCP 9182
MGMT_GRAF: TCP 3000 
WINDOWS_REMOTE: TCP 3389 (RDP), TCP 5985, TCP 5986 (WinRM) (bureau à distance )
WEB: TCP 80, TCP 443
AUTH_DIRECTORY: TCP/UDP 389, 636
DB_PSQL: TCP 5432
FILE_TRANS: TCP 21, 990, 1024-65535
SSH: TCP 22
MAIL_ACCESS:  SMTPS 465, TCP 587
MAIL_EXCH:SMTP 25
SMB_FS: TCP 445
ADMIN_WEB : TCP 9090, 443, 22
SNMP: 161

</pre>



## RULES HYP-C1

### WAN

<img width="1307" height="402" alt="image" src="https://github.com/user-attachments/assets/57abddf4-400e-4529-ad31-61f6fc233598" />

### DMZ 

<img width="1302" height="376" alt="image" src="https://github.com/user-attachments/assets/5cf913d0-812b-4e28-8fbb-8c69c32cbbcf" />


 
### LAN

<img width="1142" height="1241" alt="image" src="https://github.com/user-attachments/assets/f55c6ded-beaa-479b-9421-eff06f15e684" />



