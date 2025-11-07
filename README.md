# HYGEASY Infrastructure

Infrastructure Docker Compose pour déployer HYGEASY sur un VPS.

## 📋 Structure

- `docker-compose.yml` : Configuration des services (web, api, nginx)
- `nginx.conf` : Configuration Nginx pour reverse proxy et SSL
- `env/api.env.example` : Modèle de variables d'environnement pour l'API

## 🚀 Installation sur le VPS

### Prérequis

- Ubuntu/Debian
- Accès root ou sudo

### Étapes d'installation

1. **Installer Docker et Docker Compose**

```bash
sudo apt update && sudo apt install -y docker.io docker-compose-plugin nginx certbot
```

2. **Créer les répertoires nécessaires**

```bash
sudo mkdir -p /opt/hygeasy /var/www/certbot
```

3. **Copier les fichiers de configuration**

Copier `docker-compose.yml` et `nginx.conf` vers `/opt/hygeasy/` :

```bash
sudo cp docker-compose.yml /opt/hygeasy/
sudo cp nginx.conf /opt/hygeasy/
```

4. **Générer les certificats SSL (Let's Encrypt)**

```bash
sudo certbot certonly --webroot -w /var/www/certbot -d hygeasy.fr -d www.hygeasy.fr --agree-tos -m contact@hygeasy.fr --non-interactive
```

5. **Créer le fichier d'environnement pour l'API**

```bash
sudo nano /opt/hygeasy/env/api.env
```

Copier le contenu de `env/api.env.example` et remplir avec les vraies valeurs.

6. **Configurer la variable GITHUB_OWNER**

Dans `/opt/hygeasy/docker-compose.yml`, remplacer `${GITHUB_OWNER}` par votre organisation GitHub, ou créer un fichier `.env` :

```bash
echo "GITHUB_OWNER=votre-org" | sudo tee /opt/hygeasy/.env
```

7. **Démarrer l'infrastructure**

```bash
cd /opt/hygeasy
sudo docker compose up -d
```

8. **Configurer le renouvellement automatique des certificats**

```bash
echo "0 3 * * * root certbot renew --post-hook 'docker restart hygeasy-proxy'" | sudo tee /etc/cron.d/certbot_renew
```

## 🔄 Déploiement

### Déploiement manuel

Le workflow GitHub Actions `.github/workflows/deploy.yml` permet de déployer automatiquement :

1. Aller sur GitHub → Actions → "Deploy to VPS"
2. Cliquer sur "Run workflow"
3. Le workflow va :
   - Se connecter au VPS via SSH
   - Faire `docker compose pull` pour récupérer les dernières images
   - Redémarrer les conteneurs avec `docker compose up -d`
   - Nettoyer les images inutilisées

### Déploiement automatique (repository_dispatch)

Pour déclencher le déploiement après un push d'image, ajouter un workflow dans `hygeasy-web` ou `hygeasy-api` :

```yaml
- name: Trigger deploy
  uses: peter-evans/repository-dispatch@v2
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    repository: votre-org/hygeasy-infra
    event-type: deploy
```

## 🔒 Secrets GitHub

Configurer les secrets suivants dans GitHub (Settings → Secrets and variables → Actions) :

- `VPS_HOST` : Adresse IP ou hostname du VPS
- `VPS_USER` : Utilisateur SSH (ex: `root` ou `ubuntu`)
- `VPS_SSH_KEY` : Clé privée SSH pour se connecter au VPS

## 📦 Images Docker

Les images sont publiées sur GitHub Container Registry (GHCR) :

- `ghcr.io/<org>/hygeasy-web:latest`
- `ghcr.io/<org>/hygeasy-api:latest`

## 🌐 Architecture réseau

```
Internet (80/443)
    ↓
Nginx (reverse proxy + SSL)
    ↓
├── web:80 (PWA React statique)
└── api:3000 (Next.js API)
```

## 🔍 Vérification

- Frontend : https://hygeasy.fr
- API Health : https://hygeasy.fr/api/health
- Logs : `sudo docker compose logs -f` dans `/opt/hygeasy`

## 🛠️ Maintenance

### Voir les logs

```bash
cd /opt/hygeasy
sudo docker compose logs -f [service]
```

### Redémarrer un service

```bash
sudo docker compose restart [service]
```

### Mettre à jour

```bash
cd /opt/hygeasy
sudo docker compose pull
sudo docker compose up -d
```

### Nettoyer les images inutilisées

```bash
sudo docker system prune -f
```

