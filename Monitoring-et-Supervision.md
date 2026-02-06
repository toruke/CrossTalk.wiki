### **Monitoring/Supervision**

**Objectif et Stratégie**
L'infrastructure de supervision mise en œuvre repose sur une approche de gestion centralisée de l'observabilité, combinant deux piliers fondamentaux : les métriques (données chiffrées de performance) et les journaux d'événements (logs textuels). L'objectif est de garantir une visibilité totale sur l'état de santé des hyperviseurs (Hyps-C1, Hyps-C2) et des machines virtuelles, tout en permettant une investigation rapide en cas d'incident.

**La Complémentarité Metrics / Logs**
Pour obtenir une surveillance efficace, le système utilise deux outils spécialisés travaillant de concert :
*   **Prometheus (L'état de santé)** : Il mesure le "combien". Il nous indique, par exemple, que la charge CPU d'un hyperviseur dépasse 90% ou qu'un disque dur est presque plein.
*   **Loki (Le contexte)** : Il nous indique le "pourquoi". Si Prometheus détecte une anomalie, Loki permet de lire les logs système à cet instant précis pour identifier le service ou l'erreur responsable du problème.

**Modes de Communication : Pull vs Push**
L'architecture réseau gère deux flux de données opposés, ce qui a nécessité une configuration précise des pare-feux pfSense :
1.  **Le mode "Pull" (Prometheus)** : Le serveur de monitoring (10.3.0.19) prend l'initiative de la connexion. À intervalles réguliers, il interroge les agents Node Exporter sur le port 9100 pour récupérer les statistiques. Ce mode permet au serveur de savoir instantanément si un hôte est tombé (statut "Down").
2.  **Le mode "Push" (Loki/Promtail)** : Les agents Promtail prennent l'initiative de la connexion. Dès qu'un nouvel événement est inscrit dans le journal système, l'agent l'envoie immédiatement vers le serveur Loki sur le port 3100. Ce mode est idéal pour gérer les flux de données massifs et temps réel provenant de machines isolées comme celles en DMZ.

**Sécurité et Isolation Réseau**
L'unification de ces deux outils permet de maintenir une sécurité rigoureuse via pfSense :
*   Les flux sont limités aux ports strictement nécessaires (3100 pour les logs, 9100 pour les métriques).
*   L'utilisation de labels (étiquettes) communs, comme le label `host`, permet de filtrer les données par machine ou par zone réseau (Datacenter ou DMZ) directement dans l'interface de visualisation Grafana.

---

### **Outils utilisés**

1.  **Grafana (Visualisation)**
    *   **Rôle** : Interface de visualisation centrale et unifiée.
    *   **Justification** : Grafana a été choisi pour sa capacité à interroger simultanément plusieurs sources de données (Loki pour les logs et Prometheus pour les métriques) dans un même tableau de bord. Cela permet une corrélation visuelle immédiate : par exemple, voir une hausse de la charge CPU (Prometheus) en même temps qu'une erreur applicative (Loki).

2.  **Prometheus (Collecte de métriques)**
    *   **Rôle** : Serveur de base de données temporelles fonctionnant en mode "Pull".
    *   **Justification** : C'est le standard de l'industrie pour la surveillance des ressources matérielles. Son mode "Pull" permet au serveur (SRV-MNT) de contrôler la fréquence de récupération des données et de détecter immédiatement si une cible est injoignable (Statut "DOWN") sans attendre un signal du client.

3.  **Loki (Collecte de logs)**
    *   **Rôle** : Moteur d'agrégation de journaux d'événements fonctionnant en mode "Push" sur le port 3100.
    *   **Justification** : Contrairement à d'autres solutions (comme ELK), Loki est extrêmement léger car il n'indexe que les métadonnées (labels) et non le contenu complet des messages. Ce choix est crucial pour préserver les ressources de stockage et de calcul de votre serveur de monitoring tout en offrant des performances de recherche élevées.

4.  **Promtail (Agent de logs)**
    *   **Rôle** : Agent installé sur les hyperviseurs pour expédier les logs vers Loki.
    *   **Justification** : Promtail a été configuré pour lire directement le journal `systemd`. Ce choix se justifie par la disparition des fichiers `/var/log/syslog` traditionnels sur les distributions Debian récentes utilisées par Proxmox. L'agent garantit ainsi une capture complète des événements système, même sans fichiers texte statiques.

5.  **Node Exporter (Agent de métriques)**
    *   **Rôle** : Exportateur de statistiques système pour Prometheus (Port 9100).
    *   **Justification** : Cet agent léger permet d'exposer des métriques critiques (température, charge CPU, utilisation RAM, débit réseau) que Prometheus ne pourrait pas deviner à distance. Il offre une visibilité granulaire sur l'état physique des hyperviseurs Hyps-C1 et Hyps-C2.

6.  **pfSense (Sécurité et Routage)**
    *   **Rôle** : Pare-feu gérant l'isolation des réseaux et l'ouverture des ports 3100 (Loki) et 9100 (Prometheus).
    *   **Justification** : La présence de pfSense est indispensable pour sécuriser les flux entre la DMZ (zone exposée) et le Datacenter (zone interne). Il garantit que seul le serveur de monitoring autorisé peut interroger les agents, limitant ainsi la surface d'attaque de l'infrastructure.

---

### **Configurations**

#### **A. Centralisation des Logs (Loki & Promtail)**

**1. Serveur Loki (SRV-MNT : 10.3.0.19)**
*   Le service est configuré pour recevoir les flux sur le port 3100. Un décalage du port gRPC interne a été nécessaire pour éviter les conflits de sockets.

**2. Déploiement des Agents Promtail sur les Hyperviseurs**
Méthodologie utilisée pour installer et configurer les agents de collecte sur les nœuds de virtualisation, permettant ainsi une visibilité complète sur l'infrastructure physique et virtuelle.

*   **a) Installation des Binaires**
    Pour chaque hyperviseur, les agents ont été installés manuellement en tant que binaires exécutables.
    *   Promtail : Téléchargement du binaire depuis le dépôt officiel de Grafana et déplacement vers `/usr/local/bin/promtail` pour une exécution globale.
    *   Node Exporter : Installation similaire pour l'exposition des métriques matérielles sur le port 9100.

*   **b) Configuration de l’Agent de Logs (Promtail)**
    La configuration a été adaptée pour répondre aux contraintes spécifiques de Debian/Proxmox, notamment l'absence du fichier `/var/log/syslog` par défaut.
    *   **Fichier** : `/etc/promtail/config.yml`

    <img width="1078" height="565" alt="image" src="https://github.com/user-attachments/assets/cdf14be2-42cf-4221-8bbb-509d403022a9" />

    *   **Collecte Dynamique** : Utilisation du module `journal` pour lire directement le `journald` de systemd, évitant ainsi la dépendance à des fichiers textes statiques.
    *   **Gestion du Flux** : Le client pointe vers l'IP du serveur de monitoring (10.3.0.19) sur le port 3100.
    *   **Optimisation Temporelle** : Le paramètre `max_age` a été réduit à 1h pour forcer l'ingestion immédiate des nouveaux logs et éviter les erreurs de rejet liées à des horodatages trop anciens.
    *   `grpc_listen_port` : Défini à 0 pour éviter les conflits sur le port 9095.
    *   **Labels** : Chaque machine est identifiée par le label `host` (ex: SRV-MNT, pve).

*   **c) Création et Automatisation du Service**
    Pour garantir la persistance des agents après un redémarrage de l'hyperviseur, des fichiers de service systemd ont été créés.
    *   **Fichier** : `/etc/systemd/system/promtail.service`
    
    <img width="978" height="313" alt="image" src="https://github.com/user-attachments/assets/4d087d62-9ab5-4817-a1ca-228f13355362" />

    *   **Exécution** : Le service est lancé sous l'utilisateur `root` pour garantir les privilèges de lecture sur les journaux de sécurité du système.
    *   **Commandes de déploiement** :
        1.  `systemctl daemon-reload` : Prise en compte du nouveau service.
        2.  `systemctl enable --now promtail` : Activation au démarrage et lancement immédiat.

*   **d) Validation et Connectivité**
    La validation du bon fonctionnement s'est faite en deux étapes :
    *   **Test Réseau** : Utilisation de la commande `nc -zv 10.3.0.19 3100` depuis l'hyperviseur pour confirmer que le flux traverse les firewalls pfSense et que le port Loki est accessible (statut open).
    *   **Surveillance des Logs** : Vérification des journaux de l'agent avec `journalctl -u promtail -f` pour s'assurer de l'absence d'erreurs d'ingestion (HTTP 400) et confirmer l'envoi des paquets (`msg="pushing batch"`).

#### **B. Supervision des Métriques (Prometheus)**
L'infrastructure de supervision s'appuie sur Prometheus pour collecter des données de performance (métriques) sur l'ensemble du parc. Contrairement à Loki, Prometheus utilise un mécanisme de "Pull" : c'est le serveur central (SRV-MNT) qui interroge à intervalle régulier les agents installés sur les machines cibles pour récupérer leurs statistiques (CPU, RAM, Disque, Réseau).

**1. Fichier de configuration serveur (`/etc/prometheus/prometheus.yml`)**

<img width="1289" height="906" alt="image" src="https://github.com/user-attachments/assets/aeb4da91-4049-4fa1-a917-5fc38482b825" />

Le fichier définit les "jobs" de collecte. Chaque job contient les adresses IP des cibles à surveiller.
*   Job `proxmox` : Cible les deux hyperviseurs (10.1.1.10 et 10.2.2.10).
*   Job `dmz_servers` : Cible les serveurs en zone isolée (10.4.4.10).
*   Job `prometheus` : Auto-surveillance du serveur de monitoring (localhost:9090).

**2. Règles de Pare-feu (pfSense)**
Pour permettre le "Pull", le serveur de monitoring doit être autorisé à entrer dans les zones protégées.
*   **Règle Ingress** : Autorise le trafic depuis 10.3.0.19 vers les ports 9100 des réseaux cibles (10.1.1.0/24 et 10.2.2.0/24).

---

### **Problèmes rencontrés et Résolutions**

| Problème | Cause racine | Résolution |
| :--- | :--- | :--- |
| **Connection Refused (Port 3100)** | Service Loki arrêté suite à un crash ou conflit. | Redémarrage forcé via `systemctl restart loki`. |
| **Address already in use (9095)** | Conflit gRPC entre Loki et Promtail. | Désactivation du port gRPC fixe dans la config Promtail. |
| **Error 400 (Entry too far behind)** | Décalage horaire important entre les serveurs. | Synchro NTP et suppression du cache `/tmp/positions.yaml`. |
| **Syslog introuvable** | Service rsyslog non installé par défaut sur Debian. | Migration de la collecte vers le module `journal` de systemd. |
| **Erreur de destination réseau** | La règle pfSense initiale ne couvrait que le réseau 10.1.1.0/24, bloquant la surveillance de l'hyperviseur Hyps-C2 (10.2.2.0/24). | Mise à jour de la règle de firewall pour inclure l'ensemble des sous-réseaux d'administration des hyperviseurs. |
| **Cibles en état "UNKNOWN"** | Après modification de la configuration, les cibles n'étaient pas interrogées car le service n'avait pas été correctement rechargé. | Rechargement du service Prometheus après validation de la configuration. |
| **Crash du service après modification** | Prometheus a refusé de démarrer suite à une erreur d'indentation dans le fichier YAML (décalage de `job` et incohérence dans les blocs `static_configs`). | Vérification systématique avec `promtool check config /etc/prometheus/prometheus.yml` et réalignement manuel du fichier YAML. |

---

### **Améliorations envisagées**

*   **Monitoring Active Directory** : Extension de la collecte aux logs de sécurité Windows sur les DC-1 et DC-2.
*   **Tableaux de bord dynamiques** : Création de vues filtrées par unit pour isoler les erreurs de services critiques (ex: ssh, docker, pve).
*   **Service Discovery** : Automatiser la détection des nouvelles VMs créées sur Proxmox sans avoir à modifier manuellement le fichier YAML.
*   **AlertManager** : Configurer des notifications automatiques si un hyperviseur passe en état "DOWN" ou si l'espace disque devient critique.