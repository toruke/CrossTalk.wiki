#  Topologie et Architecture

##  Documents Officiels (PDF)
* **Version Initiale (J1 - 14h00) :** [Lien vers le PDF]
* **Version Finale :** [Lien vers le PDF]

##  Schémas Techniques
### Topologie Logique
![Image Topologie](lien)

### Règles du firewall 

| Flux | Origine | Destination | Chemin | VLAN | Protocole | Justification |
|------|---------|-------------|--------|------|-----------|---------------|
| Accès Web public | Internet | Serveur Web | FW-01 → Reverse Proxy | DMZ | HTTP / HTTPS (80/443) | Accès public aux services web hébergés dans la DMZ |
| Résolution DNS externe | Internet | DNS Externe | FW-01 → DNS | DMZ | DNS UDP/TCP (53) | Résolution des noms de domaine publics |
| Reverse Proxy vers Web | Reverse Proxy | Serveur Web | Réseau DMZ | DMZ | HTTP (80) | Transmission des requêtes utilisateurs vers le serveur web interne |
| Accès FTP | Internet | Serveur FTP | FW-01 → FTP | DMZ | FTP (21) | Mise à disposition de fichiers publics |
| Résolution DNS depuis DMZ | Serveurs DMZ | DNS interne | FW-01 → FW-02 | DMZ → Datacenter | DNS (53) | Permettre aux serveurs de la DMZ de résoudre les noms internes |
| Résolution DNS interne | Postes utilisateurs | DNS interne (DC-01/DC-02) | FW-02 → DC | VLAN internes | DNS UDP/TCP (53) | Résolution des noms internes du domaine |
| Synchronisation temps | Tous serveurs | Serveur NTP | Réseau interne | VLAN Datacenter | NTP (123) | Synchronisation horaire des équipements |
| Accès fichiers | Postes utilisateurs | File Server | FW-02 → File Server | VLAN internes | SMB (445) | Accès aux partages réseau de l’entreprise |
| Logs centralisés | Serveurs DMZ & Datacenter | Serveur Syslog | Réseau interne | DMZ / VLAN Datacenter | Syslog UDP (514) | Centralisation des logs pour supervision |
| Accès Internet utilisateurs | Postes utilisateurs | Internet | FW-02 → Proxy DMZ → FW-01 | VLAN internes | HTTP / HTTPS | Permettre la navigation web contrôlée |
| Authentification AD | Postes utilisateurs | DC-01 / DC-02 | FW-02 | VLAN internes | LDAP / Kerberos | Connexion et authentification des utilisateurs au domaine |
| Administration serveurs | VLAN IT | Serveurs Datacenter | FW-02 → Datacenter | VLAN IT | RDP / SSH | Gestion et maintenance des serveurs |
| Monitoring | Serveur de monitoring | Toutes les machines | Réseau interne | VLAN interne | SNMP (161/162) | Supervision des équipements et ressources |


### Adaptation Physique (2 Serveurs)
*Description de la répartition sur les deux serveurs physiques.*

##  Justifications Techniques
* **Choix de l'adressage :** [Détails]
* **Segmentation (VLANs) :** [Détails]