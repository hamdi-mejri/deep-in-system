# 🖥️ Administration Serveur Ubuntu - Guide Complet

## 📋 Table des Matières

1. [Vue d'ensemble du projet](#vue-densemble-du-projet)
2. [Architecture du système](#architecture-du-système)
3. [Installation et configuration VM](#installation-et-configuration-vm)
4. [Configuration réseau](#configuration-réseau)
5. [Sécurisation du serveur](#sécurisation-du-serveur)
6. [Gestion des utilisateurs](#gestion-des-utilisateurs)
7. [Installation et configuration des services](#installation-et-configuration-des-services)
8. [Configuration WordPress](#configuration-wordpress)
9. [Système de sauvegarde automatique](#système-de-sauvegarde-automatique)
10. [Tests et validation](#tests-et-validation)
11. [Troubleshooting](#troubleshooting)

---

## 🎯 Vue d'ensemble du projet

Ce projet consiste à mettre en place un serveur Ubuntu sécurisé avec plusieurs services :
- **Serveur Web** avec WordPress
- **Base de données MySQL** sécurisée
- **Serveur FTP** avec accès restreint
- **Système de sauvegarde** automatisé
- **Gestion d'utilisateurs** avec différents niveaux d'accès

### 🔧 Technologies utilisées
- **OS** : Ubuntu Server LTS
- **Web Server** : Apache2
- **Database** : MySQL 8.0
- **FTP** : vsftpd
- **CMS** : WordPress
- **Automation** : Cron jobs

---

## 🏗️ Architecture du système

```
┌─────────────────────────────────────────────────────────────┐
│                    SERVEUR UBUNTU                           │
│                  IP: 192.168.1.100                         │
├─────────────────────────────────────────────────────────────┤
│  PARTITIONS (30GB)                                          │
│  ├── swap: 4GB                                              │
│  ├── /: 15GB (système)                                      │
│  ├── /home: 5GB (utilisateurs)                              │
│  └── /backup: 6GB (sauvegardes)                             │
├─────────────────────────────────────────────────────────────┤
│  UTILISATEURS                                               │
│  ├── luffy (sudo, SSH key) ──┐                              │
│  ├── zoro (user, password) ──┤── SSH Port 2222              │
│  └── nami (FTP only) ────────┘                              │
├─────────────────────────────────────────────────────────────┤
│  SERVICES                                                   │
│  ├── Apache2 (Port 80) ──── WordPress                      │
│  ├── MySQL (Port 3306) ──── localhost only                 │
│  ├── vsftpd (Port 21) ───── /backup access                 │
│  └── Cron ──────────────── Daily backups                   │
├─────────────────────────────────────────────────────────────┤
│  FIREWALL (UFW)                                             │
│  ├── 22/tcp: DENIED                                         │
│  ├── 2222/tcp: ALLOW (SSH)                                  │
│  ├── 80/tcp: ALLOW (HTTP)                                   │
│  └── 21/tcp: ALLOW (FTP)                                    │
└─────────────────────────────────────────────────────────────┘
```

---

## 💽 Installation et configuration VM

### Étape 1 : Création de la machine virtuelle

```bash
# Configuration VM recommandée
VM_NAME="ubuntusServer"
DISK_SIZE="30GB"
RAM="3GB"
CPU_CORES="2"
```

### Étape 2 : Partitionnement manuel du disque

Lors de l'installation d'Ubuntu Server, sélectionner **"Custom storage layout"** :

```bash
# Schéma de partitionnement
/dev/sda1  4GB   swap     # Partition swap
/dev/sda2  15GB  ext4 /   # Partition système
/dev/sda3  5GB   ext4 /home    # Partition utilisateurs
/dev/sda4  6GB   ext4 /backup  # Partition sauvegardes
```

**🔍 Explication des commandes de partitionnement :**
- `swap` : Mémoire virtuelle utilisée quand la RAM est pleine
- `ext4` : Système de fichiers Linux moderne et performant
- `/` : Partition racine contenant le système d'exploitation
- `/home` : Stockage des répertoires utilisateurs
- `/backup` : Espace dédié aux sauvegardes

### Étape 3 : Configuration initiale

```bash
# Définir le nom d'utilisateur (remplacer par votre login)
USERNAME="hmejri"
HOSTNAME="${hmejri}-host"

# Vérifier la configuration après installation
hostnamectl status
df -h  # Vérifier les partitions
```

---

## 🌐 Configuration réseau

### Configuration IP statique

#### Étape 1 : Identifier l'interface réseau

```bash
# Lister les interfaces réseau
ip addr show
# ou
ip link show
```

#### Étape 2 : Configuration Netplan

```bash
# Éditer le fichier de configuration réseau
sudo nano /etc/netplan/50-cloud-init.yaml
```

```yaml
# Configuration IP statique
network:
  version: 2
  renderer: networkd
  ethernets:
    enp0s3:  # Remplacer par votre interface
      addresses:
        - 192.168.1.100/24
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 8.8.4.4]
      dhcp4: false
```

#### Étape 3 : Appliquer la configuration

```bash
# Appliquer les changements réseau
sudo netplan apply

# Vérifier la configuration
ip addr show
ping -c 3 192.168.1.1  # Test gateway
ping -c 3 google.com   # Test Internet
```

**🔍 Explication des paramètres réseau :**
- `addresses` : Adresse IP statique avec masque de sous-réseau (/24 = 255.255.255.0)
- `gateway4` : Passerelle par défaut (routeur)
- `nameservers` : Serveurs DNS (Google DNS : 8.8.8.8, 8.8.4.4)
- `dhcp4: no` : Désactive l'attribution automatique d'IP

---

## 🔒 Sécurisation du serveur

### Configuration SSH sécurisée

#### Étape 1 : Modifier la configuration SSH

```bash
# Sauvegarder la configuration originale
sudo cp /etc/ssh/sshd_config /etc/ssh/sshd_config.backup

# Éditer la configuration SSH
sudo nano /etc/ssh/sshd_config
```

```bash
# Modifications importantes dans sshd_config
Port 2222                    # Changer le port par défaut
PermitRootLogin no          # Interdire la connexion root
PasswordAuthentication yes  # Permettre l'authentification par mot de passe
PubkeyAuthentication yes    # Permettre l'authentification par clé
```

#### Étape 2 : Redémarrer SSH

```bash
# Redémarrer le service SSH
sudo systemctl restart sshd

# Vérifier que SSH écoute sur le port 2222
sudo netstat -tlnp | grep :2222
```

**🔍 Pourquoi changer le port SSH :**
- Réduire les tentatives d'attaque automatisées
- Obscurité par sécurité (security through obscurity)
- Port 22 est le premier port testé par les attaquants

### Configuration du pare-feu (UFW)

```bash
# Installer et activer UFW
sudo ufw --version
sudo ufw default deny incoming    # Bloquer toutes les connexions entrantes
sudo ufw default allow outgoing   # Autoriser les connexions sortantes

# Ouvrir les ports nécessaires
sudo ufw allow 2222/tcp comment 'SSH'
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 21/tcp comment 'FTP'

# Activer le pare-feu
sudo ufw enable

# Vérifier la configuration
sudo ufw status verbose
```

**🔍 Règles de pare-feu expliquées :**
- `default deny incoming` : Politique restrictive par défaut
- `allow 2222/tcp` : SSH pour administration à distance
- `allow 80/tcp` : HTTP pour le site WordPress
- `allow 21/tcp` : FTP pour l'accès aux sauvegardes

---

## 👥 Gestion des utilisateurs

### Création de l'utilisateur luffy (accès SSH par clé)

#### Étape 1 : Créer l'utilisateur

```bash
# Créer l'utilisateur luffy avec répertoire home
sudo useradd -m -s /bin/bash luffy

# Ajouter luffy au groupe sudo
sudo usermod -aG sudo luffy

# Vérifier la création
id luffy
```

#### Étape 2 : Configuration des clés SSH

```bash
# Se connecter en tant que luffy
sudo su - luffy

# Créer le répertoire .ssh
mkdir -p ~/.ssh
chmod 700 ~/.ssh

# Générer une paire de clés SSH (depuis votre machine locale)
ssh-keygen -t rsa -b 4096 -C "luffy@server"

# Copier la clé publique vers le serveur
# (depuis votre machine locale)
ssh-copy-id -p 2222 luffy@192.168.1.100

# Ou manuellement :
echo "votre-clé-publique" >> ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

**🔍 Sécurité des clés SSH :**
- `chmod 700 ~/.ssh` : Seul le propriétaire peut accéder au dossier
- `chmod 600 authorized_keys` : Seul le propriétaire peut lire/écrire
- Clé RSA 4096 bits : Standard de sécurité actuel

### Création de l'utilisateur zoro (accès par mot de passe)

```bash
# Créer l'utilisateur zoro
sudo useradd -m -s /bin/bash zoro

# Définir un mot de passe
sudo passwd zoro
# Saisir votre mot de passe personnalisé

# Vérifier que zoro n'a pas les droits sudo
groups zoro
```

### Création de l'utilisateur nami (FTP uniquement)

```bash
# Créer l'utilisateur nami pour FTP
sudo useradd -m -s /bin/false nami

# Définir un mot de passe
sudo passwd nami
# Saisir votre mot de passe personnalisé

# Créer la structure pour FTP
sudo mkdir -p /home/nami/ftp/backup
sudo chown root:root /home/nami/ftp
sudo chmod 755 /home/nami/ftp
sudo chown nami:nami /home/nami/ftp/backup
```

**🔍 Pourquoi `/bin/false` pour nami :**
- Empêche la connexion shell directe
- Autorise seulement l'accès FTP
- Principe de moindre privilège

---

## 🛠️ Installation et configuration des services

### Installation d'Apache2

```bash
# Installer Apache2
sudo apt update
sudo apt install apache2 -y

# Démarrer et activer Apache
sudo systemctl start apache2
sudo systemctl enable apache2

# Vérifier le statut
sudo systemctl status apache2

# Tester l'accès web
curl http://localhost
curl http://192.168.1.100
```

### Installation et sécurisation de MySQL

```bash
# Installer MySQL Server
sudo apt install mysql-server -y

# Démarrer MySQL
sudo systemctl start mysql
sudo systemctl enable mysql

# Sécuriser l'installation MySQL
sudo mysql_secure_installation
```

**Configuration sécurisée MySQL :**
```sql
-- Se connecter à MySQL en tant que root
sudo mysql -u root -p

-- Désactiver l'accès root distant
UPDATE mysql.user SET host='localhost' WHERE user='root';

-- Créer un utilisateur dédié pour WordPress
CREATE DATABASE wordpress_db;
CREATE USER 'wp_user'@'localhost' IDENTIFIED BY 'votre_mot_de_passe_fort';
GRANT ALL PRIVILEGES ON wordpress_db.* TO 'wp_user'@'localhost';
FLUSH PRIVILEGES;

-- Vérifier la configuration
SELECT User, Host FROM mysql.user;
SHOW DATABASES;
EXIT;
```

**🔍 Sécurisation MySQL expliquée :**
- Utilisateur dédié : Principe de séparation des privilèges
- `@'localhost'` : Limite l'accès au serveur local uniquement
- `GRANT ALL PRIVILEGES ON wordpress_db.*` : Accès limité à une seule base

### Installation et configuration FTP (vsftpd)

```bash
# Installer vsftpd
sudo apt install vsftpd -y

# Sauvegarder la configuration originale
sudo cp /etc/vsftpd.conf /etc/vsftpd.conf.backup

# Éditer la configuration
sudo nano /etc/vsftpd.conf
```

```bash
# Configuration vsftpd pour nami
local_enable=YES
write_enable=NO
local_umask=022
dirmessage_enable=YES
use_localtime=YES
xferlog_enable=YES
connect_from_port_20=YES
chroot_local_user=YES
allow_writeable_chroot=YES
secure_chroot_dir=/var/run/vsftpd/empty
pam_service_name=vsftpd
ssl_enable=NO

# Configuration utilisateur spécifique
user_config_dir=/etc/vsftpd/user_conf
```

```bash
# Créer la configuration spécifique pour nami
sudo mkdir -p /etc/vsftpd/user_conf
sudo nano /etc/vsftpd/user_conf/nami
```

```bash
# Contenu du fichier nami
local_root=/home/nami/ftp
chroot_local_user=YES
allow_writeable_chroot=YES
```

```bash
# Redémarrer vsftpd
sudo systemctl restart vsftpd
sudo systemctl enable vsftpd

# Vérifier le statut
sudo systemctl status vsftpd
```

**🔍 Configuration FTP expliquée :**
- `chroot_local_user=YES` : Emprisonne l'utilisateur dans son répertoire
- `write_enable=NO` : Accès lecture seule (sécurité)
- `local_root` : Répertoire racine pour l'utilisateur

---

## 🌐 Configuration WordPress

### Installation de PHP et modules nécessaires

```bash
# Installer PHP et modules pour WordPress
sudo apt install php libapache2-mod-php php-mysql php-curl php-gd php-xml php-mbstring php-xmlrpc php-zip php-soap php-intl -y

# Redémarrer Apache
sudo systemctl restart apache2
```

### Téléchargement et installation de WordPress

```bash
# Télécharger WordPress
cd /tmp
wget https://wordpress.org/latest.tar.gz

# Extraire l'archive
tar xzf latest.tar.gz

# Copier vers le répertoire web
sudo cp -R wordpress/* /var/www/html/

# Supprimer le fichier index.html par défaut d'Apache
sudo rm /var/www/html/index.html

# Définir les permissions
sudo chown -R www-data:www-data /var/www/html/
sudo chmod -R 755 /var/www/html/
```

### Configuration de WordPress

```bash
# Copier le fichier de configuration exemple
cd /var/www/html
sudo cp wp-config-sample.php wp-config.php

# Éditer la configuration
sudo nano wp-config.php
```

```php
// Configuration de la base de données
define('DB_NAME', 'wordpress');
define('DB_USER', 'wpuser');
define('DB_PASSWORD', '*******');
define('DB_HOST', 'localhost');
```

### Sécurisation du fichier wp-config.php

```bash
# Créer un fichier .htaccess pour protéger wp-config.php
sudo nano /var/www/html/.htaccess
```

```apache
# Protéger wp-config.php
<files wp-config.php>
order allow,deny
deny from all
</files>

# Cacher les informations de version
RemoveHeader X-Powered-By
```

```bash
# Modifier les permissions
sudo chmod 600 /var/www/html/wp-config.php
sudo chown www-data:www-data /var/www/html/wp-config.php

# Activer le module rewrite d'Apache
sudo a2enmod rewrite
sudo systemctl restart apache2
```

**🔍 Test de sécurité WordPress :**
```bash
# Tester l'accès au site
curl http://192.168.1.100/

# Vérifier que wp-config.php n'est pas accessible
curl http://192.168.1.100/wp-config.php
# Doit retourner une erreur 403 Forbidden
```

---

## 💾 Système de sauvegarde automatique

### Création du script de sauvegarde

```bash
# Créer le script de sauvegarde
sudo nano /usr/local/bin/wordpress_backup.sh
```

```bash
#!/bin/bash

# Script de sauvegarde WordPress automatique
# Auteur: [Votre nom]
# Date: $(date)

# Variables de configuration
DB_NAME="wordpress_db"
DB_USER="wp_user"
DB_PASS="votre_mot_de_passe_fort"
BACKUP_DIR="/backup"
LOG_FILE="/var/log/backup.log"
DATE=$(date +"%Y-%m-%d_%H-%M-%S")
BACKUP_FILE="wordpress_backup_$DATE.tar.gz"

# Fonction de logging
log_message() {
    echo "$(date '+%Y-%m-%d %H:%M:%S') - $1" >> $LOG_FILE
}

# Démarrer la sauvegarde
log_message "Starting backup process"

# Créer le répertoire de sauvegarde s'il n'existe pas
mkdir -p $BACKUP_DIR

# Créer un fichier temporaire pour la base de données
TEMP_SQL="/tmp/wordpress_db_$DATE.sql"

# Sauvegarder la base de données MySQL
mysqldump -u $DB_USER -p$DB_PASS $DB_NAME > $TEMP_SQL

# Vérifier si la sauvegarde de la base de données a réussi
if [ $? -eq 0 ]; then
    log_message "Database dump successful"
    
    # Créer l'archive tar avec la base de données
    tar -czf $BACKUP_DIR/$BACKUP_FILE -C /tmp wordpress_db_$DATE.sql
    
    # Supprimer le fichier SQL temporaire
    rm $TEMP_SQL
    
    # Vérifier si l'archive a été créée avec succès
    if [ -f "$BACKUP_DIR/$BACKUP_FILE" ]; then
        # Définir les permissions
        chown nami:nami $BACKUP_DIR/$BACKUP_FILE
        chmod 644 $BACKUP_DIR/$BACKUP_FILE
        
        # Copier vers le dossier FTP de nami
        cp $BACKUP_DIR/$BACKUP_FILE /home/nami/ftp/backup/
        chown nami:nami /home/nami/ftp/backup/$BACKUP_FILE
        chmod 644 /home/nami/ftp/backup/$BACKUP_FILE
        
        log_message "Backup successful: $BACKUP_FILE created and copied to FTP"
        
        # Nettoyage des anciennes sauvegardes (garder 7 jours)
        find $BACKUP_DIR -name "wordpress_backup_*.tar.gz" -mtime +7 -delete
        find /home/nami/ftp/backup -name "wordpress_backup_*.tar.gz" -mtime +7 -delete
        
        log_message "Old backups cleaned up (kept 7 days)"
        
    else
        log_message "ERROR: Unable to create backup archive"
        exit 1
    fi
else
    # Supprimer le fichier SQL temporaire en cas d'erreur
    rm -f $TEMP_SQL
    log_message "ERROR: Database dump failed"
    exit 1
fi

log_message "Backup process completed successfully"
```

### Configuration des permissions et test

```bash
# Rendre le script exécutable
sudo chmod +x /usr/local/bin/wordpress_backup.sh

# Créer le fichier de log
sudo touch /var/log/backup.log
sudo chmod 644 /var/log/backup.log

# Tester le script manuellement
sudo /usr/local/bin/wordpress_backup.sh

# Vérifier les résultats
ls -la /backup/
ls -la /home/nami/ftp/backup/
cat /var/log/backup.log
```

### Configuration du Cron Job

```bash
# Éditer la crontab de root
sudo crontab -e

# Ajouter la ligne pour exécution quotidienne à minuit
0 0 * * * /usr/local/bin/wordpress_backup.sh >/dev/null 2>&1

# Vérifier la configuration cron
sudo crontab -l

# Vérifier que le service cron fonctionne
sudo systemctl status cron
sudo systemctl enable cron
```

**🔍 Explication du Cron Job :**
- `0 0 * * *` : Exécution à 0h00 tous les jours
- `>/dev/null 2>&1` : Redirection de la sortie (les logs sont gérés par le script)
- Le script gère ses propres logs dans `/var/log/backup.log`

---

## ✅ Tests et validation

### Test de connectivité réseau

```bash
# Test de connectivité Internet
ping -c 5 google.com

# Test de résolution DNS
nslookup google.com

# Vérifier la configuration IP
ip addr show
ip route show
```

### Test des services

```bash
# Vérifier tous les services
sudo systemctl status ssh
sudo systemctl status apache2
sudo systemctl status mysql
sudo systemctl status vsftpd
sudo systemctl status cron

# Test des ports ouverts
sudo netstat -tlnp | grep -E ":(2222|80|21|3306)"
```

### Test SSH

```bash
# Test connexion SSH avec luffy (clé)
ssh -p 2222 -i ~/.ssh/id_rsa luffy@192.168.1.100

# Test connexion SSH avec zoro (mot de passe)
ssh -p 2222 zoro@192.168.1.100

# Vérifier que root ne peut pas se connecter
ssh -p 2222 root@192.168.1.100  # Doit échouer
```

### Test WordPress

```bash
# Test accès au site
curl -I http://192.168.1.100/

# Test protection wp-config.php
curl -I http://192.168.1.100/wp-config.php
# Doit retourner 403 Forbidden ou 404 Not Found

# Test interface d'administration
curl -I http://192.168.1.100/wp-admin/
```

### Test FTP et sauvegardes

```bash
# Test connexion FTP avec nami
ftp 192.168.1.100
# Name: nami
# Password: [votre_mot_de_passe]
# ftp> ls
# ftp> cd backup
# ftp> ls
# ftp> get wordpress_backup_XXXX.tar.gz
# ftp> quit

# Vérifier l'intégrité de la sauvegarde téléchargée
tar -tzf wordpress_backup_*.tar.gz
```

### Test du système de logs

```bash
# Vérifier les logs de sauvegarde
tail -f /var/log/backup.log

# Vérifier les logs système
sudo journalctl -u cron
sudo journalctl -u apache2
sudo journalctl -u mysql
```

---

## 🚨 Troubleshooting

### Problèmes courants et solutions

#### SSH Connection Refused

```bash
# Vérifier que SSH écoute sur le bon port
sudo netstat -tlnp | grep :2222

# Vérifier la configuration SSH
sudo sshd -T | grep port

# Redémarrer SSH si nécessaire
sudo systemctl restart sshd
```

#### WordPress ne s'affiche pas

```bash
# Vérifier Apache
sudo systemctl status apache2

# Vérifier les permissions
ls -la /var/www/html/

# Vérifier les logs Apache
sudo tail -f /var/log/apache2/error.log
sudo tail -f /var/log/apache2/access.log
```

#### Problèmes de base de données

```bash
# Vérifier MySQL
sudo systemctl status mysql

# Tester la connexion à la base
mysql -u wp_user -p wordpress_db

# Vérifier les logs MySQL
sudo tail -f /var/log/mysql/error.log
```

#### Problèmes FTP

```bash
# Vérifier vsftpd
sudo systemctl status vsftpd

# Vérifier les permissions des dossiers
ls -la /home/nami/ftp/
ls -la /home/nami/ftp/backup/

# Vérifier les logs FTP
sudo tail -f /var/log/vsftpd.log
```

#### Cron Job ne fonctionne pas

```bash
# Vérifier que cron fonctionne
sudo systemctl status cron

# Vérifier les logs cron
grep wordpress_backup /var/log/syslog

# Tester le script manuellement
sudo /usr/local/bin/wordpress_backup.sh
```

### Commandes de diagnostic utiles

```bash
# Vérifier l'espace disque
df -h

# Vérifier l'utilisation des partitions
lsblk

# Vérifier les processus en cours
ps aux | grep -E "(apache|mysql|ssh|ftp)"

# Vérifier la mémoire
free -h

# Vérifier les connexions réseau
ss -tlnp
```

---

## 📚 Résumé des connaissances acquises

### 🔧 Administration système Linux
- **Partitionnement** : Création et gestion de partitions système
- **Gestion d'utilisateurs** : Création, permissions, groupes
- **Services système** : systemctl, démarrage automatique
- **Sécurité** : Pare-feu, SSH, principe de moindre privilège

### 🌐 Configuration réseau
- **IP statique** : Configuration Netplan
- **DNS** : Configuration des serveurs de noms
- **Firewall** : UFW, règles de sécurité
- **Ports** : Gestion et sécurisation des services

### 🗄️ Bases de données
- **MySQL** : Installation, sécurisation, gestion d'utilisateurs
- **Sauvegardes** : mysqldump, automatisation
- **Sécurité** : Restriction d'accès, utilisateurs dédiés

### 🌍 Serveur Web
- **Apache2** : Installation, configuration, modules
- **PHP** : Installation, modules WordPress
- **WordPress** : Déploiement, sécurisation

### 📁 Serveurs de fichiers
- **FTP** : vsftpd, chroot, accès restreint
- **Permissions** : chmod, chown, sécurité des fichiers

### ⚙️ Automatisation
- **Cron** : Planification de tâches
- **Scripts Bash** : Automatisation, logging, gestion d'erreurs
- **Surveillance** : Logs, monitoring

### 🛡️ Sécurité
- **Principe de moindre privilège** : Accès minimum nécessaire
- **Séparation des responsabilités** : Utilisateurs dédiés
- **Défense en profondeur** : Multiples couches de sécurité
- **Audit et surveillance** : Logs, monitoring

---

## 📊 Informations du serveur

| Paramètre | Valeur |
|-----------|--------|
| **IP du serveur** | 192.168.1.100 |
| **Port SSH** | 2222 |
| **Hostname** | {username}-host |
| **URL WordPress** | http://192.168.1.100/ |
| **Partition backup** | /backup (6GB) |
| **Logs de sauvegarde** | /var/log/backup.log |

### 👥 Comptes utilisateurs

| Utilisateur | Accès | Méthode d'auth | Privilèges |
|-------------|-------|----------------|------------|
| **luffy** | SSH | Clé publique | sudo |
| **zoro** | SSH | Mot de passe | utilisateur |
| **nami** | FTP | Mot de passe | lecture /backup |

### 🔌 Services et ports

| Service | Port | Statut | Accès |
|---------|------|--------|-------|
| **SSH** | 2222 | ✅ Actif | luffy, zoro |
| **HTTP** | 80 | ✅ Actif | Public |
| **FTP** | 21 | ✅ Actif | nami |
| **MySQL** | 3306 | ✅ Actif | localhost uniquement |

---

**📝 Note importante** : Ce serveur est configuré à des fins pédagogiques. Les mots de passe et configurations présentés ne doivent jamais être utilisés en production. Toujours suivre les bonnes pratiques de sécurité en environnement réel.

---

*Guide réalisé dans le cadre du projet d'administration Linux - École 42*