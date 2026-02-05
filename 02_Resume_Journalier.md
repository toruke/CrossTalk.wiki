# Suivi des Tâches Hebdomadaire 
*Semaine du [02/02/2026] au [06/02/2026]*

---

## Légende des Types de Tâche
*   **DEV** : Développement
*   **DES** : Design
*   **TEST** : Test / QA
*   **REU** : Réunion
*   **DOC** : Documentation
*   **ADM** : Administrative
*   **SUP** : Support / Maintenance
*   **FOR** : Formation

---

## Lundi - [02/02]

| Personne         | Tâche (Titre court) | Heure (Début-Fin) | Détails / Notes                                            | Type  | Statut (✓/→/!) |
|------------------|---------------------|-------------------|------------------------------------------------------------|-------|----------------|
| Ozcelik Baris       |                     |                   |                                                            |       |                |
| Bouziani Rajae       |                     |                   |                                                            |       |                |
| Brico Nathan       |                     |                   |                                                            |       |                |
| Cahuzac Théo      |                     |                   |                                                            |       |                |
| Narcisi Emmanuel       |                     |                   |                                                            |       |                |
| Diallo Alhssanesanée       |                     |                   |                                                            |       |                |
| Kwizeria Dorian       |                     |                   |                                                            |       |                |
| Macedone Raisa-Andreea       |    TOPOLOGIE      |       14-17            |     schéma logique et physique                 |   DES    |      →          |
| Mayala-Luneko Loyde       |                     |                   |                                                            |       |                |
| Arens Benjamin      |                     |                   |                                                            |       |                |
| Vergauwen Sean      |                     |                   |                                                            |       |                |
| Schoonyans Ann-Lore      |                     |                   |                                                            |       |                |
| Pierrard Marie      |                     |                   |                                                            |       |                |

### Rapport générale journalier  02 février 2026 

Pour bien démarrer le projet, nous avons commencé par définir nos règles de fonctionnement à travers une charte de groupe. Ce document nous a permis de fixer les horaires et la répartition des rôles pour la semaine. Nous avons également validé notre identité : notre groupe s’appelle désormais **Crosstalk.** Dans la foulée, nous avons créé notre logo et fait l’acquisition d'un nom de domaine dédié acquis dans OVH.

####  Pôle Réseau et Virtualisation

La phase opérationnelle a débuté par la mise en service du matériel physique en se familiarisant avec celui-ci, incluant l'installation de l'environnement de virtualisation Proxmox sur deux serveurs dédiés. L'équipe a procédé au déploiement du firewall Pfsense, lequel est désormais fonctionnel avec une interface réseau configurée sur une adresse IP publique, bien que certains réglages de flux restent à finaliser. L'objectif technique immédiat est d'assurer une connectivité internet stable pour permettre au groupe de travailler sur l'infrastructure en parallèle de sa construction.

####  Architecture et Schémas Techniques

Le travail de conception s'est concentré sur la transition d'une vue logique vers une vue physique détaillée. 

Réflexion : La réflexion sur l'architecture du Datacenter a mis en évidence la nécessité d'isoler strictement la partie "Management" du reste du réseau pour des raisons de sécurité. Pour ce faire, nous prévoyons au moins deux connexions physiques vers Proxmox : une dédiée exclusivement à la gestion de l'hyperviseur via un switch de contrôle et une autre pour le transit des données applicatives.

**==>Feedback de la Présentation**

Lors de la revue de projet, les enseignants ont apporté des précisions cruciales sur la sécurisation de la DMZ, rappelant qu'aucune connexion ne doit être initiée de la DMZ vers l'intérieur du réseau. Pour permettre l'authentification sans compromettre la sécurité, la mise en place d'un contrôleur de domaine en lecture seule (RODC) dans la DMZ a été préconisée, les informations devant impérativement provenir de l'intérieur vers l'extérieur. De plus, il nous a été conseillé de raccorder le Datacenter directement aux switchs de distribution pour éviter les points de défaillance et d'utiliser des interfaces sans adresse IP sur l'hôte Proxmox pour masquer l'hyperviseur sur le réseau WAN.
####  Développement Web et DMZ

La zone démilitarisée (DMZ) a été structurée pour accueillir les services exposés, notamment le serveur web, le DNS externe et le reverse proxy chargé de la redirection des flux. Concernant la partie applicative, l'équipe a validé une stack technologique moderne composée de Next.js et Express pour le frontend et le backend, s'appuyant sur PostgreSQL pour la base de données. Le design du frontend a été initié sur Figma afin de générer un prototype cohérent avant l'implémentation finale sous forme de containers Docker.

####  Coordination et Réunion Inter-groupes

La journée s'est achevée par une réunion de coordination avec le Groupe D à 17h00. Les deux équipes ont convenu un objectifs commun sur la mise en place d'un tunnel VPN pour assurer la connectivité inter-sites mercredi après-midi. 
Une réflexion est également en cours sur la création d'une forêt Active Directory commune entre les deux groupes.  

---

## Mardi - [03/02]

| Personne         | Tâche (Titre court) | Heure (Début-Fin) | Détails / Notes                                            | Type  | Statut (✓/→/!) |
|------------------|---------------------|-------------------|------------------------------------------------------------|-------|----------------|
| Ozcelik Baris       |                     |                   |                                                            |       |                |
| Bouziani Rajae       |                     |                   |                                                            |       |                |
| Brico Nathan       |                     |                   |                                                            |       |                |
| Cahuzac Théo       |                     |                   |                                                            |       |                |
| Narcisi Emmanuel       |                     |                   |                                                            |       |                |
| Diallo Alhssanesanée       |                     |                   |                                                            |       |                |
| Kwizeria Dorian       |                     |                   |                                                            |       |                |
| Macedon Raisa-Andreea       |        CONFIG CONNEXION SWITCH & TOPO LOGIQUE PHYSIQUE    |         8-11 & 13:30-17 |           |   SUP & DES    |   ✓             |
| Mayala-Luneko Loyde       |                     |                   |                                                            |       |                |
| Arens Benjamin      |                     |                   |                                                            |       |                |
| Vergauwen Sean      |                     |                   |                                                            |       |                |
| Schoonyans Ann-Lore      |                     |                   |                                                            |       |                |
| Pierrard Marie      |                     |                   |                                                            |       |                |


### Rapport général journalier du 03 février 2026

#### 1. Organisation et Réunion Matinale (10h40)

La journée a débuté par une répartition précise des objectifs pour chaque pôle afin de maintenir la dynamique du projet:

- *Pôle Web :* Baris et Emmanuel ont finalisé la mise en place du frontend avec Next.js. 
Emmanuelle a lancé la modélisation via un schéma UML et débuté le travail sur la base de données (DB) et le backend. 
- *Pôle Administration & Système :* VPN et Proxmox : création du VPN et continuité de l'installation Proxmox 
- *Le Reverse Proxy* a été initialisé, bien qu'il soit en attente de l'intégration finale du contenu web par Sean.
- *Pôle Infrastructure :* Schéma physique : Raisa s'est chargée de finaliser le schéma physique et d'avancer sur le firewall.
- *Switches :* Marie a débuté la configuration des switches de niveau 2 (L2).
- *Documentation :* Hassan et Loyde ont pris en charge l'organisation du Wiki ainsi que la rédaction des rapports pour centraliser les connaissances et les avancements du projet.

#### 2. Défis Techniques et Résolution de Problèmes

Plusieurs obstacles ont été identifiés, notamment sur la partie routage:

- *Problème de Gateway :* Ben et Nathan ont rencontré des difficultés pour établir la connexion internet sur le routeur via pfSense, la passerelle (gateway) ne répondant pas comme prévu.

- *Configuration Switch L3 :* Les premières commandes de sécurisation et d'identité ont été injectées sur les switches Layer 3 (L3), notamment la génération de clés RSA (crypto key generate rsa) et la définition du nom de domaine.

#### 3. Feedback du Professeur et Recommandations

- La réunion de l'après-midi avec le professeur a permis de réorienter certains choix stratégiques:
L'Alerte sur le Cluster

> "Un cluster à deux nœuds est une mauvaise idée." 

- Le professeur a souligné qu'en cas de panne d'un des deux nœuds, le système ne peut pas déterminer quel serveur détient l'autorité (problème de "split-brain"). Il est impératif d'avoir au moins 3 hyperviseurs pour garantir une haute disponibilité fonctionnelle.
Méthodologie et Réseau

- Approche Agile : Prioriser la fonctionnalité de base ("que ça marche") avant de complexifier l'infrastructure.
- Segmentation des Bridges (Proxmox) :  vmbr0 : Dédié au bridge de gestion (management).
- vmbr1 : Dédié au LAN, devant impérativement être protégé derrière le firewall.

#### 4. État d'Avancement en Fin de Journée

| Groupe | Avancement |
| :--- | :--- |
| **AD / LDAP** | Recherches documentaires sur le **RODC** (Read-Only Domain Controller) terminées. |
| **Proxmox** | Mise en place et configuration des deux pare-feux : définition des plans d’adressage, création de quelques règles de filtrage et déploiement d’un VPN sécurisé pour le travail à distance. Configuration de Proxmox, de la DMZ et du datacenter : création des bridges réseau, attribution des adresses IP. Paramétrage du routeur avec une sécurité de base (telnet désactivé, mdp). Interconnexion des deux pare-feux via des routes statiques, connexion du routeur au premier serveur et mise en place de la connectivité Internet pour l’ensemble de l’infrastructure. |
| **Web** | Zone DNS configurée , installation des serveurs Windows et intégration API/DB dans le système en cours et création du backend. |
| **Matériel** | Configuration de base des switches L2 et L3 terminée. |

#### 5. Collaboration Multinationale (Groupe D)

Suite à la réunion entre les deux groupes, les éléments suivants seront mis en place :
* **Forêt Active Directory** : Mise en place d'une forêt commune avec deux domaines représentant les deux entreprises respectives.
* **Interconnexion** : Les infrastructures seront reliées par un tunnel **VPN** pour assurer la communication.

---



## Mercredi - [04/02]

| Personne         | Tâche (Titre court) | Heure (Début-Fin) | Détails / Notes                                            | Type  | Statut (✓/→/!) |
|------------------|---------------------|-------------------|------------------------------------------------------------|-------|----------------|
| Ozcelik Baris       |                     |                   |                                                            |       |                |
| Bouziani Rajae       |                     |                   |                                                            |       |                |
| Brico Nathan       |                     |                   |                                                            |       |                |
| Cahuzac Théo       |                     |                   |                                                            |       |                |
| Narcisi Emmanuel       |                     |                   |                                                            |       |                |
| Diallo Alhssanesanée       |                     |                   |                                                            |       |                |
| Kwizeria Dorian       |                     |                   |                                                            |       |                |
| Macedone Raisa-Andreea       |                     |                   |                                                            |       |                |
| Mayala-Luneko Loyde       |                     |                   |                                                            |       |                |
| Arens Benjamin      |                     |                   |                                                            |       |                |
| Vergauwen Sean      |                     |                   |                                                            |       |                |
| Schoonyans Ann-Lore      |                     |                   |                                                            |       |                |
| Pierrard Marie      |                     |                   |                                                            |       |                |

### Rapport général journalier – 04 février 2026  


#### Contexte général

La journée a été globalement complexe et peu productive en raison d’un blocage technique majeur lié à la configuration réseau sur l’environnement **Proxmox**.  
Les difficultés rencontrées autour du **firewall** et de la gestion des **interfaces réseau** ont eu un impact direct non seulement sur la mise en place de l’**Active Directory** et du **LDAP**, mais également sur le **déploiement du service web**.

En effet, l’impossibilité d’accéder correctement à l’**hyperviseur** et au **réseau de management** empêchait toute action fiable de déploiement, de test ou de validation des machines virtuelles nécessaires aux services web.


#### 1. Organisation et réunion matinale

Une réunion de lancement a permis de structurer la journée et de répartir les responsabilités par groupes :

**Groupe Web / DMZ**  
*(Sean, Emmanuel)*

- Travaux sur la partie web  
- Ajustements du site  
- Déploiement du site  
- Préparation de la mise en place du reverse proxy  

> **À noter** : malgré l’avancement théorique sur la partie web, le déploiement effectif des services n’a pas pu être réalisé en raison de l’absence d’un accès stable à l’hyperviseur.


**Groupe Réseau / Windows**  
*(Marie, Barish, Rajae, Hassan, Ann-Lore, Dorian, Loyde)*

- Configuration réseau  
- Mise en place des environnements Windows  
- Services associés :  
  - Active Directory (AD)  
  - LDAP  
  - RODC  


**Groupe Administration Proxmox / Divers**  
*(Théo, Raisa, Nathan, Ben – secrétariat)*

- Gestion et administration de l’infrastructure Proxmox  
- Support transversal aux autres groupes  


#### 2. Défis techniques rencontrés

Le principal point de blocage concernait la **configuration du firewall**, initialement déployé avec deux interfaces réseau :

- **WAN** sur `vnet0`  
- **LAN** sur `vnet1`  

Une troisième interface dédiée au **réseau de management** a ensuite été ajoutée afin d’améliorer la segmentation de l’infrastructure.

Cependant, le câblage réseau au niveau de Proxmox (association prévue `vnet1 ↔ vmbr1` et `vnet2 ↔ vmbr2`) ne permettait pas d’accéder correctement à l’interface de management.

Cette situation bloquait directement :

- l’accès à l’hyperviseur,  
- la création et la gestion des machines virtuelles,  
- le déploiement des services critiques (AD, LDAP),  
- ainsi que le déploiement et les tests du **service web** et du **reverse proxy**.


#### 3. État d’avancement en fin de journée

Lors du point de fin de journée, les avancées suivantes ont été recensées :

- Installation d’un **Windows Server**  
- Finalisation d’une **configuration réseau de niveau L3** (cf. notes techniques)  
- Configuration des **interfaces du firewall** côté Proxmox  
- **Accès VPN fonctionnel** sur l’hyperviseur **Hyp 1**  
- **Accès non fonctionnel** sur **Hyp 2** → point à analyser et corriger  


---

## Jeudi - [05/02]

| Personne         | Tâche (Titre court) | Heure (Début-Fin) | Détails / Notes                                            | Type  | Statut (✓/→/!) |
|------------------|---------------------|-------------------|------------------------------------------------------------|-------|----------------|
| Ozcelik Baris       |                     |                   |                                                            |       |                |
| Bouziani Rajae       |                     |                   |                                                            |       |                |
| Brico Nathan       |                     |                   |                                                            |       |                |
| Cahuzac Théo       |                     |                   |                                                            |       |                |
| Narcisi Emmanuel       |                     |                   |                                                            |       |                |
| Diallo Alhssanesanée       |                     |                   |                                                            |       |                |
| Kwizeria Dorian       |                     |                   |                                                            |       |                |
| Macedone Raisa-Andreea       |                     |                   |                                                            |       |                |
| Mayala-Luneko Loyde       |                     |                   |                                                            |       |                |
| Arens Benjamin      |                     |                   |                                                            |       |                |
| Vergauwen Sean      |                     |                   |                                                            |       |                |
| Schoonyans Ann-Lore      |                     |                   |                                                            |       |                |
| Pierrard Marie      |                     |                   |                                                            |       |                |

---

## Vendredi - [06/02]

| Personne         | Tâche (Titre court) | Heure (Début-Fin) | Détails / Notes                                            | Type  | Statut (✓/→/!) |
|------------------|---------------------|-------------------|------------------------------------------------------------|-------|----------------|
| Ozcelik Baris       |                     |                   |                                                            |       |                |
| Bouziani Rajae       |                     |                   |                                                            |       |                |
| Brico Nathan       |                     |                   |                                                            |       |                |
| Cahuzac Théo       |                     |                   |                                                            |       |                |
| Narcisi Emmanuel       |                     |                   |                                                            |       |                |
| Diallo Alhssanesanée       |                     |                   |                                                            |       |                |
| Kwizeria Dorian       |                     |                   |                                                            |       |                |
| Macedone Raisa-Andreea       |                     |                   |                                                            |       |                |
| Mayala-Luneko Loyde       |                     |                   |                                                            |       |                |
| Arens Benjamin      |                     |                   |                                                            |       |                |
| Vergauwen Sean      |                     |                   |                                                            |       |                |
| Schoonyans Ann-Lore      |                     |                   |                                                            |       |                |
| Pierrard Marie      |                     |                   |                                                            |       |                |

---
**Notes générales de la semaine :**
>  [Espace pour les notes d'équipe, points de blocage, succès, etc.]
