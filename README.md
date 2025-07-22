# 🖥️ Projet Ubuntu Server - Guide Complet

Ce guide détaille l'installation et la configuration complète d'un serveur Ubuntu avec gestion des utilisateurs, sécurité SSH et services FTP.

## 📋 Table des matières
- [Machine Virtuelle](#machine-virtuelle)
- [Configuration Réseau](#configuration-réseau)
- [Sécurité SSH](#sécurité-ssh)
- [Gestion des Utilisateurs](#gestion-des-utilisateurs)
- [Service FTP](#service-ftp)
- [Dépannage](#dépannage)
- [Schéma d'Architecture](#schéma-darchitecture)

---

## 🖥️ Machine Virtuelle

### Installation
- **OS** : Ubuntu Server 24.04 LTS
- **Plateforme** : VirtualBox
- **Disque dur** : 30GB
- **Partitionnement** : Manuel via l'installeur Ubuntu

---

## 🌐 Configuration Réseau

### Configuration IP Statique avec Netplan

Créer/modifier le fichier de configuration réseau :

```bash
sudo nano /etc/netplan/00-installer-config.yaml
```

**Contenu du fichier :**
```yaml
network:
  version: 2
  ethernets:
    enp0s3:
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
```

### Commandes de configuration

```bash
# Appliquer la configuration réseau
sudo netplan apply

# Tester la connexion internet
ping -c 5 google.com
```

### ⚠️ Problème résolu
**Erreur** : `temporary failure in name resolution`
- **Cause** : Mode réseau VirtualBox configuré sur NAT
- **Solution** : Changer pour le mode "Accès par pont" dans les paramètres VirtualBox

---

## 🔒 Sécurité SSH

### Configuration du service SSH

Modifier la configuration SSH :

```bash
sudo nano /etc/ssh/sshd_config
```

**Modifications à apporter :**
```bash
Port 2222                    # Changer le port par défaut
PermitRootLogin no          # Désactiver la connexion root
```

### Commandes de sécurisation

```bash
# Redémarrer le service SSH
sudo systemctl restart sshd

# Configurer le firewall
sudo ufw allow 2222/tcp
sudo ufw enable

# Vérifier le statut du firewall
sudo ufw status

# Vérifier que SSH écoute sur le bon port
sudo ss -tlnp | grep sshd
```

---

## 👥 Gestion des Utilisateurs

### 1. 🏴‍☠️ Utilisateur `luffy` (Admin avec clé SSH)

#### Création de l'utilisateur
```bash
sudo adduser luffy
sudo usermod -aG sudo luffy
```

#### Configuration de l'authentification par clé SSH

**Sur votre PC client :**
```bash
# Générer une paire de clés SSH
ssh-keygen -t rsa -b 4096 -C "luffy@vm"
```

**Copier la clé publique sur le serveur :**
```bash
ssh-copy-id -i ~/.ssh/id_rsa.pub -p 2222 luffy@192.168.1.100
```

**Test de connexion :**
```bash
ssh -p 2222 luffy@192.168.1.100
```

### 2. ⚔️ Utilisateur `zoro` (Utilisateur standard)

```bash
sudo adduser zoro
# Note : zoro n'est pas ajouté au groupe sudo
```

### 3. 💰 Utilisateur `nami` (FTP uniquement)

```bash
sudo adduser nami
sudo usermod -s /usr/sbin/nologin nami    # Désactiver l'accès shell
```

---

## 📁 Service FTP

### Installation de vsftpd

```bash
sudo apt update
sudo apt install vsftpd
```

### Configuration du serveur FTP

Éditer le fichier de configuration :

```bash
sudo nano /etc/vsftpd.conf
```

**Paramètres essentiels :**
```ini
# Désactiver l'accès anonyme
anonymous_enable=NO

# Autoriser les utilisateurs locaux
local_enable=YES

# Mode lecture seule (sécurité)
write_enable=NO

# Emprisonner les utilisateurs dans leur répertoire home
chroot_local_user=YES
```

### Démarrage du service

```bash
# Redémarrer vsftpd
sudo systemctl restart vsftpd

# Vérifier le statut
sudo systemctl status vsftpd
```

### Test de connexion FTP

```bash
ftp 192.168.1.100
# Identifiant : nami
# Mot de passe : [mot de passe de nami]
```

**Commandes FTP utiles :**
- `ls` : Lister les fichiers
- `get nom_fichier` : Télécharger un fichier
- `put nom_fichier` : Uploader un fichier (si autorisé)
- `bye` : Quitter la session FTP

---

## 🔧 Dépannage

| **Problème** | **Cause** | **Solution** |
|--------------|-----------|--------------|
| Erreur DNS "temporary failure" | Mode réseau VirtualBox (NAT) | Passer en mode "Accès par pont" |
| SSH reste sur port 22 | Configuration mal sauvegardée | Vérifier `/etc/ssh/sshd_config` et redémarrer `sshd` |
| Erreur clé SSH | Mauvaise structure dossier `.ssh` | Vérifier permissions : `chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys` |
| Demande mot de passe avec clé | Clé mal installée ou passphrase | Vérifier avec `ssh-add -l` ou régénérer la clé |

---

## 🏗️ Schéma d'Architecture

```
┌─────────────────┐
│    Client PC    │
└─────────┬───────┘
          │ SSH (port 2222)
          │ FTP (port 21)
          ▼
┌─────────────────────────────┐
│   Ubuntu VM 192.168.1.100  │
├─────────────────────────────┤
│  👤 Users:                  │
│  ├─ luffy  (sudo + SSH key) │
│  ├─ zoro   (user standard)  │
│  └─ nami   (FTP only)       │
├─────────────────────────────┤
│  🔧 Services:               │
│  ├─ SSH (port 2222)         │
│  └─ vsftpd (port 21)        │
└─────────────────────────────┘
```

---

## 📌 Points Importants

> **🔑 Sécurité** : Le port SSH a été changé pour éviter les attaques automatisées sur le port 22 standard.

> **🗝️ Authentification** : L'utilisateur `luffy` utilise l'authentification par clé SSH pour une sécurité renforcée.

> **🚫 Restrictions** : L'utilisateur `nami` n'a accès qu'au service FTP, pas au shell système.

---

*Projet réalisé dans le cadre de l'apprentissage de l'administration système Linux Ubuntu Server.*