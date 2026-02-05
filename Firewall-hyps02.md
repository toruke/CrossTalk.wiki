## RULES HYP-C2

## ALIAS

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


