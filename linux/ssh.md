# Connexion SSH par clé sur une VM Ubuntu

## Objectif
Remplacer la connexion par mot de passe par une authentification par clé sur une VM Ubuntu Server 24.04 hébergée sur mon vCenter.

## Environnement
- VM Ubuntu Server 24.04 LTS : 2 vCPU, 2 Go de RAM, 20 Go de disque
- Poste client sous Windows (client OpenSSH intégré)

## Étapes

### 1. Générer la paire de clés (sur le poste)
```
ssh-keygen -t ed25519 -C "Poste-Perso"
```

### 2. Déposer la clé publique sur la VM
```
mkdir -p ~/.ssh
chmod 700 ~/.ssh
nano ~/.ssh/authorized_keys
chmod 600 ~/.ssh/authorized_keys
```

### 3. Désactiver la connexion par mot de passe
Dans `/etc/ssh/sshd_config` : `PasswordAuthentication no`
```
sudo sshd -t
sudo systemctl restart ssh
sudo sshd -T | grep -i passwordauthentication
```

## Problèmes rencontrés
- **Fichier introuvable :** l'accès depuis Powershell mentionnait une erreur pour trouver le fichier "authorized_keys"
- **Solution retenue :** afficher la clé publique sur le poste, puis la coller dans le fichier avec nano depuis une session SSH.

## Vérification
- Connexion par clé : OK
- Connexion par mot de passe refusée : `Permission denied (publickey)`
