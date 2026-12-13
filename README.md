# Déployer et sécuriser un serveur VPS Linux de zéro (Ubuntu 24.04)

Code source et commandes de la vidéo YouTube : **[Pierre Sylvain • Cloud & Linux](https://www.youtube.com/@pierresylvain)**

>  Hébergement VPS recommandé : [Lancer un serveur VPS Ubuntu avec réduction](https://dub.sh/ps-vps) *(lien affilié)*

---

## Architecture déployée

1. **Serveur VPS Ubuntu 24.04 LTS**
2. **Sécurité DevOps :** Utilisateur non-root `sudo`, authentification par clé SSH uniquement, pare-feu **UFW** (ports `22`, `80`, `443`) et **Fail2Ban**.
3. **Moteur :** Docker & Docker Compose.
4. **Reverse Proxy & SSL :** Caddy (certificats HTTPS Let's Encrypt automatiques) devant **Uptime Kuma**.

---

## Étape 1 : Mise à jour et création de l'utilisateur administrateur

Connectez-vous en `root` sur votre serveur neuf :

```bash
ssh root@VOTRE_IP_VPS
apt update && apt upgrade -y
```

Créez votre utilisateur administrateur et ajoutez-le au groupe `sudo` :

```bash
adduser pierre
usermod -aG sudo pierre
```

---

## Étape 2 : Authentification par clé SSH

Si vous n'avez pas encore de clé SSH sur votre ordinateur local, générez-en une :

```bash
ssh-keygen -t ed25519
```

Copiez vos clés autorisées vers le nouvel utilisateur sur le VPS :

```bash
rsync --archive --chown=pierre:pierre ~/.ssh /home/pierre
```

⚠️ **Testez la connexion dans un autre terminal avant de continuer :**

```bash
ssh pierre@VOTRE_IP_VPS
```

Désactivez ensuite la connexion `root` et l'authentification par mot de passe :

```bash
sudo nano /etc/ssh/sshd_config
```

Modifiez ou ajoutez ces deux directives :

```text
PermitRootLogin no
PasswordAuthentication no
```

Redémarrez le service SSH :

```bash
sudo systemctl restart ssh
```

---

## Étape 3 : Pare-feu UFW et protection Fail2Ban

```bash
sudo apt install ufw fail2ban -y

sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow OpenSSH
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

sudo ufw enable
sudo ufw status
```

---

## Étape 4 : Installation de Docker et déploiement en HTTPS

Installez Docker Engine via le script officiel :

```bash
curl -fsSL [https://get.docker.com](https://get.docker.com) | sh
sudo usermod -aG docker pierre
newgrp docker
```

Clonez ce dépôt sur votre serveur et lancez l'infrastructure :

```bash
git clone [https://github.com/pierresylvain/vps-linux-setup.git](https://github.com/pierresylvain/vps-linux-setup.git)
cd vps-linux-setup
nano Caddyfile   # Remplacez status.tondomaine.fr par votre sous-domaine
docker compose up -d
```

Vérifiez que les conteneurs tournent :

```bash
docker compose ps
```
