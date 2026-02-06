# Infrastructure Active Directory

### 1. Présentation générale

Cette documentation décrit l’ensemble des configurations réalisées dans le cadre de la mise en place d’une infrastructure Active Directory.

Objectifs :

* Création d’un domaine Active Directory fonctionnel
* Gestion centralisée des utilisateurs et des groupes
* Mise en place de dossiers personnels (Home Directories)
* Création de dossiers partagés par département
* Application de stratégies de sécurité via GPO
* Configuration du service de temps (NTP)

### 2. Architecture réseau

Contrôleur de domaine :

* Nom : DC1
* Adresse IP : 10.3.0.16/24
* Rôle : Active Directory, DNS
* DNS préféré : 10.3.0.16/24

* Nom : DC2
* Adresse IP : 10.3.0.17/24
* Rôle : Active Directory, DNS
* DNS préféré : 10.3.0.16/24

### 3. Création du domaine

Le domaine Active Directory suivant a été créé :
Nom du domaine : crosstalk.be

Rôles installés sur le serveur :

* Active Directory Domain Services
* DNS Server
* Gestion des stratégies de groupe

### 4. Organisation logique (OU et groupes)

Unités d’organisation créées :

* User : DEV, GUEST, IT
* Computer
* Group


Groupes de sécurité globaux :

* GG_DEV
* GG_DIRECTION
* GG_GUEST
* GG_IT
* GG_IT_Administration

Chaque utilisateur est placé dans l’OU correspondant à son service et ajouté au groupe approprié.

### 5. Comptes utilisateurs

Un compte a été créé pour chaque membre du groupe projet afin de permettre la connexion au domaine.

Les utilisateurs invités ne disposent pas de dossier personnel.

### 6. Mise en place des Home Directories

Dossier racine créé sur le serveur :
D:\Homes

Partage réseau :
Nom : Homes$

Configuration dans Active Directory :
Dans les propriétés de chaque utilisateur :
Home Folder : Connect H:
Chemin : \DC1\Homes$%username%

Un dossier personnel est créé automatiquement pour chaque utilisateur, il est monté comme lecteur H et les permissions sont appliquées automatiquement

### 7. Dossiers partagés par département

Arborescence créée :
D:\Partages
IT
DEV
Documentation_IT
Commun


Chaque dossier a été partagé individuellement :
Exemple :
Dossier : D:\Partages\IT
Partage : \\WIN-01\IT

Droits NTFS appliqués :

Exemple dossier IT :

* GG_IT : Modifier
* GG_Direction : Lecture
* GG_IT_Admins : Contrôle total

Le même principe a été appliqué à chaque service.

### 8. Partage commun

Dossier :
D:\Partages\Commun

Droits :

* Utilisateurs du domaine : Modifier
* GG_Invites : Lecture

Ce dossier permet l’échange de fichiers entre tous les départements.

### 9. Accès global pour la direction

Le groupe GG_Direction dispose du droit Lecture sur tous les dossiers partagés afin de pouvoir consulter l’ensemble des informations sans pouvoir les modifier.

### 10. Gestion des droits du service informatique

Deux niveaux ont été définis :

GG_IT :

* Accès standard aux dossiers IT
* Droits de modification limités

GG_IT_Admins :

* Contrôle total sur les dossiers IT et Documentation_IT
* Membres du groupe Administrateurs du domaine

### 11. Stratégies de groupe (GPO)

Deux GPO principales ont été mises en place :

GPO_Password_Policy

Paramètres appliqués :

<img width="948" height="383" alt="Capture d&#39;écran 2026-02-05 130621" src="https://github.com/user-attachments/assets/b9e3f6bc-33c2-4b14-a6f8-37c2605abe0b" />

<img width="968" height="324" alt="Capture d&#39;écran 2026-02-05 130721" src="https://github.com/user-attachments/assets/71e0aea1-124a-4ca1-8bdb-d0320fa09aab" />

* Longueur minimale : 10 caractères
* Expiration : 90 jours
* Historique : 10 mots de passe
* Verrouillage après 5 tentatives
* Complexité activée (pouvant être appliquée)


GPO_NTP

Configuration du service de temps :

<img width="1771" height="845" alt="Capture d&#39;écran 2026-02-05 131714" src="https://github.com/user-attachments/assets/733cca72-9f9d-4566-bbeb-00dfe44f2b3e" />

* Synchronisation des clients avec le contrôleur de domaine
* Type : NT5DS
* Poll interval : 3600 secondes

Vérification effectuée via les commandes :
gpupdate /force
w32tm /query /status

### 12. DC 2

Le DC secondaire a été créé comme le DC primaire avec le DNS redirigé vers le premier. Il a été promu et si le premier DC tombe le DC secondaire pourra reprendre le relais.


### 13. Tests et validations

Les tests suivants ont été réalisés :

* Connexion des utilisateurs au domaine
* Création automatique des Home Directories
* Accès aux partages selon les droits
* Blocage d’accès aux dossiers non autorisés
* Application correcte des GPO
* Synchronisation NTP fonctionnelle

Tous les tests se sont révélés concluants.

