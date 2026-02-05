## RULES HYP-C2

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

### WAN

Ordre | Source | Direction | Port | Action | Commentaires
--|--|--|--|--|--
1| SRV_R_PROXY | -> SRV_DATA_SQL | DB_PSQL | ALLOW | 
2| LAN_USER_net | -> FILE_SRV |SMB_FS | ALLOW |
3|SRV


### MGMT 

Ordre | Source | Direction | Port | Action | Commentaires
--|--|--|--|--|--
1|SRV_MGMT |ALL_SRV | MGTM_SCRAPE_PROM | ALLOW | scraping 
2| SRV_MGMT | * | ICMP | ALLOW | ping monitoring


