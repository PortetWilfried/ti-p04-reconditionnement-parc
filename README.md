# Projet 4 — Reconditionner un parc d'ordinateurs et industrialiser sa configuration système et applicative

> Projet réalisé dans le cadre de la formation **Technicien Informatique** (OpenClassrooms — RNCP niveau 5), novembre 2025.

## Contexte

Un **cybercafé** reconditionne 7 postes pour ses utilisateurs publics et un poste administrateur. Mission : créer un **master Windows 11 unique**, l'industrialiser, et le déployer sur l'ensemble du parc **automatiquement** — avec jonction au domaine Active Directory et installation des applications métier sans intervention manuelle.

## Objectifs techniques

1. Mettre en place un **serveur de déploiement FOG** (image multicast par PXE)
2. Préparer un **master Windows 11 Entreprise** générique avec Sysprep
3. Industrialiser l'installation des applications via **Chocolatey**
4. Automatiser la **jonction au domaine Active Directory** post-déploiement
5. Déployer le master sur plusieurs postes et **vérifier la conformité finale**

## Architecture

```
                      ┌───────────────────┐
                      │  cybercafe.lan    │
                      │  Domaine AD       │
                      │  192.168.10.10    │
                      │  (DC + DHCP + DNS)│
                      └─────────┬─────────┘
                                │
                      ┌─────────┴─────────┐
                      │  srv-cybercafe    │
                      │  Serveur FOG      │
                      │  Master 22.24 GiB │
                      │  (ZSTD compressé) │
                      └─────────┬─────────┘
                                │ PXE / TFTP / Multicast
        ┌───────────┬───────────┼───────────┬───────────┐
        │           │           │           │           │
   ┌────┴───┐  ┌────┴───┐  ┌────┴───┐  ┌────┴───┐  ┌────┴───┐
   │PC-W11- │  │PC-W11- │  │PC-W11- │  │PC-W11- │  │PC-ADMIN│
   │  02    │  │  03    │  │  04    │  │  ...   │  │ -CYBER │
   └────────┘  └────────┘  └────────┘  └────────┘  └────────┘
```

## Stack technique

| Catégorie | Outils |
|---|---|
| Déploiement de masse | **FOG Project** (PXE, TFTP, Partclone, Multicast) |
| OS | Windows 11 Entreprise |
| Préparation master | **Sysprep** + fichier de réponses `unattend.xml` |
| Gestion des applications | **Chocolatey** (CLI) + scripts d'installation |
| Annuaire & jonction | **Active Directory** (domaine `cybercafe.lan`) |
| Télémaintenance | RustDesk |
| Virtualisation (laboratoire) | Oracle VirtualBox |

## Démarche complète

### 1. Préparation du master Windows 11

- Installation propre de Windows 11 Entreprise dans une VM
- Configuration de base (région, paramètres système)
- Installation des applications métier via Chocolatey ([voir la liste](docs/packages-chocolatey.txt))
- Rédaction du fichier `unattend.xml` pour automatiser :
  - création et configuration de l'admin local
  - activation de **WinRM**
  - exécution de `SetupComplete.cmd` au premier démarrage
  - **jonction au domaine `CYBERCAFE`**
  - **renommage automatique** du poste (PC-W11-XX)
  - installation des services FOG côté client
- Exécution de **Sysprep** (mode généralisé) pour rendre le master clonable

### 2. Capture du master dans FOG

- Démarrage du master en PXE → serveur FOG (`192.168.10.10`)
- Capture de l'image **Windows11-Master** :
  - Taille compressée : **22,24 GiB**
  - Algorithme : **ZSTD** (compression rapide à la lecture)
  - Stockage : groupe `default`
  - Date de capture : 12/11/2025

### 3. Enregistrement d'un nouveau poste dans FOG

- Boot PXE du nouveau poste → écran iPXE
- Le poste reçoit une IP DHCP (ex. `192.168.10.41`) et contacte le serveur FOG
- Menu FOG → **Quick Registration and Inventory** :
  - collecte RAM, CPU, NIC
  - enregistrement automatique sous `PC-W11-XX`
  - redémarrage

### 4. Configuration de la tâche de déploiement

Dans l'interface web FOG :

- **Image machine** : `Windows11-Master`
- Onglet **Active Directory** :
  - ☑ Joindre au domaine après le déploiement
  - ☑ Forcer un redémarrage
  - Domaine : `CYBERCAFE`
  - OU : `Computers`
  - Identifiant du compte de jonction
  - Mot de passe (chiffré)
- **Tâches basiques → Déployer**

### 5. Déploiement automatisé

- Le poste cible redémarre en PXE et détecte la tâche FOG
- **Partclone** prend le relais :
  - effacement du disque
  - décompression du master
  - copie secteur par secteur (~13 min pour 22 Go)
- Windows redémarre et applique `unattend.xml` :
  - configuration de l'admin local
  - activation WinRM
  - jonction au domaine `CYBERCAFE` → OU `Computers`
  - renommage en `PC-W11-XX`
  - installation des services FOG

### 6. Vérifications finales

- ✅ Connexion possible avec un compte de domaine (`CYBERCAFE\User01`)
- ✅ Création du profil utilisateur au premier login (préparation bureau, dossier utilisateur, application des paramètres GPO)
- ✅ Bureau Windows 11 avec **toutes les apps Chocolatey installées** : Firefox, GIMP, LibreOffice, RustDesk, SumatraPDF, Zoom
- ✅ Console **Utilisateurs et ordinateurs AD** → les postes apparaissent bien dans l'OU `Computers` (PC-W11-02 à PC-W11-07 + PC-ADMIN-CYBER)
- ✅ Hostname correct sur chaque poste

## Applications déployées via Chocolatey

13 paquets installés automatiquement au déploiement :

| Application | Version | Usage |
|---|---|---|
| Firefox | 144.0.2 | Navigateur principal |
| GIMP | 3.0.6.1 | Retouche image |
| LibreOffice (still) | 25.2.6 | Bureautique |
| RustDesk | 1.4.3 | Télémaintenance (admin → postes) |
| SumatraPDF | 3.5.2 | Lecteur PDF léger |
| Zoom | 6.6.6.19875 | Visioconférence |
| Chocolatey + extensions | 2.5.1 | Gestionnaire de paquets |
| Mises à jour Windows KB | — | Cumulatifs |

📄 [Liste complète des paquets installés](docs/packages-chocolatey.txt)

## Difficultés rencontrées et solutions

- **Problème 1 — Capture du master qui échoue** : Sysprep refusait de s'exécuter sur un master qui avait Microsoft Store activé avec des apps en cours de mise à jour.
- **Solution** : suppression des apps Store non nécessaires + arrêt du service `wuauserv` avant Sysprep, puis exécution en mode `generalize` avec `/oobe`.

- **Problème 2 — Jonction au domaine qui ne se faisait pas après déploiement** : les postes redémarraient sans rejoindre le domaine malgré la coche dans FOG.
- **Solution** : ajout des credentials du compte de jonction (chiffrés) côté FOG et vérification de la résolution DNS (`cybercafe.lan` doit être joignable depuis le poste cible **avant** la jonction). Validation par `nslookup` depuis le master.

- **Apprentissage** : un déploiement automatisé ne tolère **aucune approximation** sur les dépendances réseau (DHCP, DNS, jonction AD). Chaque maillon doit être validé en amont — un seul échec et c'est toute la chaîne qui casse.

## Compétences validées

- Déployer des postes de travail prêts à l'emploi (industriel, à l'échelle d'un parc)
- Préparer un environnement de travail informatique répondant aux besoins utilisateurs
- Automatiser l'installation logicielle (Chocolatey + scripts)
- Mettre en œuvre une stratégie de **master + clonage** professionnelle
- Rédiger une documentation technique exploitable

## Livrables

- 📄 [Liste des paquets Chocolatey installés](docs/packages-chocolatey.txt)
- 🖼️ *Captures FOG (création d'image, tâche de déploiement) — à ajouter*
- 🖼️ *Capture console AD (OU Computers avec postes joints) — à ajouter*
- 📁 *Fichier `unattend.xml` (anonymisé) — à ajouter*

## Liens

- [← Retour au portfolio](https://github.com/PortetWilfried)
- [Voir le projet 2 — Déploiement Windows 11 (MDT/WDS) →](https://github.com/PortetWilfried/ti-p02-deploiement-windows11) (alternative à FOG)
- [Voir le projet 5 — Active Directory →](https://github.com/PortetWilfried) *(à venir)*
