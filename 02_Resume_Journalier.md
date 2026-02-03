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
| Macedone Raisa-Andreea       |                     |                   |                                                            |       |                |
| Mayala-Luneko Loyde       |                     |                   |                                                            |       |                |
| Arens Benjamin      |                     |                   |                                                            |       |                |
| Vergauwen Sean      |                     |                   |                                                            |       |                |
| Schoonyans Ann-Lore      |                     |                   |                                                            |       |                |
| Pierrard Marie      |                     |                   |                                                            |       |                |

### Rapport générale journalier  02 février 2026 

Pour bien démarrer le projet, nous avons commencé par définir nos règles de fonctionnement à travers une charte de groupe. Ce document nous a permis de fixer les horaires et la répartition des rôles pour la semaine. Nous avons également validé notre identité : notre groupe s’appelle désormais **Crosstalk.** Dans la foulée, nous avons créé notre logo et fait l’acquisition d'un nom de domaine dédié afin de rendre nos futurs services web et mails plus professionnels.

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
| Macedone Raisa-Andreea       |                     |                   |                                                            |       |                |
| Mayala-Luneko Loyde       |                     |                   |                                                            |       |                |
| Arens Benjamin      |                     |                   |                                                            |       |                |
| Vergauwen Sean      |                     |                   |                                                            |       |                |
| Schoonyans Ann-Lore      |                     |                   |                                                            |       |                |
| Pierrard Marie      |                     |                   |                                                            |       |                |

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
