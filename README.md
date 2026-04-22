# CICI Ghost Docker Stack

Production-ready Ghost Docker stack for `blog.cici.solutions`, based on Ghost’s official Docker Compose tooling and adapted with Redis cache support, Caddy, MySQL, and optional Tinybird / ActivityPub services.

## What this repository contains

This repository is intended to recreate the working VPS setup from scratch on a fresh Ubuntu server with Docker installed.

Core services included:

- Ghost
- Caddy
- MySQL
- Redis for Ghost image size cache
- Tinybird analytics services
- ActivityPub services

This repo stores **configuration and infrastructure**, not live content or secrets.

## What is intentionally not stored here

Do **not** commit these files or directories:

- `.env`
- `data/`
- MySQL dumps
- backups
- certificates
- private keys
- real SMTP credentials
- Tinybird tokens

---

## Prerequisites

You need:

- Ubuntu server
- Docker Engine installed
- Docker Compose plugin installed
- A domain with DNS A record pointing to the server
- SMTP provider for Ghost transactional mail

---

## 1. Install Docker on Ubuntu

Install Docker using Docker’s official Ubuntu instructions.

### Install sequence

```bash
# Remove old/conflicting packages if present
for pkg in docker.io docker-doc docker-compose podman-docker containerd runc; do
  sudo apt-get remove -y $pkg
done
```
# Install prerequisites
```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
```

# Add Docker GPG key
```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

# Add Docker repository
```bash
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

# Install Docker Engine + Compose plugin
```bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

# Verify
```bash
docker --version
docker compose version
```

# 2. Clone this repository
```bash
sudo mkdir -p /opt/ghost
sudo chown -R $USER:$USER /opt/ghost

git clone <YOUR_REPO_URL> /opt/ghost
cd /opt/ghost
```

# 3. Create runtime configuration
```bash
cp .env.example .env
nano .env
```

At minimum, set:

- DOMAIN
- ADMIN_DOMAIN if you use a dedicated admin subdomain
- DATABASE_ROOT_PASSWORD
- DATABASE_PASSWORD
- SMTP section
- Tinybird values if analytics is enabled
- COMPOSE_PROFILES if you want analytics and/or ActivityPub

Example required values:
```dotenv
DOMAIN=blog.example.com
ADMIN_DOMAIN=blogadmin.example.com

DATABASE_ROOT_PASSWORD=CHANGE_ME_ROOT_PASSWORD
DATABASE_USER=ghost
DATABASE_PASSWORD=CHANGE_ME_GHOST_PASSWORD
```

# 4. Configure Caddy

Edit:
```bash
nano caddy/Caddyfile
```

Typical cases:

same domain for site and admin
separate admin domain
root domain redirect to www
www redirect to root

Only uncomment the block that matches your setup.

5. Start the stack

docker compose pull
docker compose up -d

Check status:

docker compose ps

Open:

site: https://your-domain
Ghost admin: https://your-domain/ghost or admin subdomain
6. Redis cache support

This stack adds Redis as an internal Docker service and enables Ghost Redis cache for imageSizes.

The active Redis configuration in compose.yml is:

adapters__cache__Redis__host: "redis"
adapters__cache__Redis__port: 6379
adapters__cache__imageSizes__adapter: "Redis"
adapters__cache__imageSizes__ttl: "3600"
adapters__cache__imageSizes__keyPrefix: "image-sizes:"

Redis validation commands:

docker compose exec redis redis-cli ping
docker compose exec redis redis-cli DBSIZE
docker compose exec redis redis-cli KEYS 'image-sizes:*'

Expected:

PONG
DBSIZE greater than zero after real site traffic
keys with prefix image-sizes:
7. Optional analytics

If you enable analytics, use the Tinybird profile.

Typical flow:

docker compose run --rm tinybird-login
docker compose run --rm tinybird-sync
docker compose run --rm tinybird-deploy
docker compose run --rm tinybird-login get-tokens

Then add Tinybird values to .env and enable:

COMPOSE_PROFILES=analytics
8. Optional ActivityPub

To self-host ActivityPub, enable the profile and point ACTIVITYPUB_TARGET to the local service.

In .env:

COMPOSE_PROFILES=activitypub
ACTIVITYPUB_TARGET=activitypub:8080

Then recreate relevant services:

docker compose pull
docker compose up -d --force-recreate ghost caddy
9. Theme notes

This stack assumes a custom Ghost theme is managed separately from Docker runtime state.

Important notes from the working setup:

custom 404 page must use error-404.hbs
404.hbs is not used by Ghost for true 404 handling
fonts are stored in theme assets as .woff2
featured post query should use a bounded limit to avoid SLOW_GET_HELPER

If deploying a fresh site, upload the theme zip after Ghost is running, or version the theme in a separate repository.

10. Updating Ghost

Recommended update flow:

cd /opt/ghost
git pull
docker compose pull
docker compose up -d
docker image prune -f
11. Updating configuration
Recreate Ghost only
docker compose up -d --force-recreate ghost
Recreate Ghost + Caddy
docker compose up -d --force-recreate ghost caddy
Important warning

Do not change DATABASE_* values after the database has already been initialized, unless you are intentionally rebuilding the database as well.

12. Basic health checks
Container status
docker compose ps
Ghost logs
docker compose logs --tail=100 ghost
Caddy logs
docker compose logs --tail=100 caddy
Redis status
docker compose exec redis redis-cli ping
docker compose exec redis redis-cli DBSIZE
Public HTTP check
curl -I https://your-domain
13. Backup strategy

Minimum recommended backup set:

Ghost content directory
MySQL database dump
.env
caddy/Caddyfile
this repository

Suggested examples:

# MySQL dump
docker compose exec db sh -lc 'mysqldump -u"$MYSQL_USER" -p"$MYSQL_PASSWORD" "$MYSQL_DATABASE"' > ghost.sql

# Ghost content archive
tar -czf ghost-content.tar.gz data/ghost

Store backups off-server.

14. Restore to a fresh VPS

High-level restore order:

Install Docker on Ubuntu
Clone this repo to /opt/ghost
Create .env from .env.example
Restore data/ghost
Start stack with docker compose up -d
Restore MySQL database dump
Recreate Ghost if needed
Verify public site and admin login
15. Repository hygiene

Keep this repo safe to share internally by committing only:

compose.yml
.env.example
caddy/
mysql-init/
scripts
docs
README
optional sanitized theme references

Never commit:

.env
data/
live uploads
DB dumps
private keys
tokens
mail credentials
16. Known local customizations in this stack

This repository differs from Ghost’s base Docker tooling in these ways:

Redis added as internal service
Ghost Redis image size cache enabled through env vars
custom theme with IBM Plex font assets
custom error-404.hbs
featured posts query limited to avoid SLOW_GET_HELPER
production Caddy config aligned with the active domain layout
17. Troubleshooting
Permission denied (publickey) when pushing to GitHub

The VPS needs an SSH key added to GitHub.

Generate and add a key:

ssh-keygen -t ed25519 -C "github-vps-cici"
eval "$(ssh-agent -s)"
ssh-add ~/.ssh/id_ed25519
cat ~/.ssh/id_ed25519.pub

Then add the public key to GitHub → Settings → SSH and GPG keys.

Test:

ssh -T git@github.com
Ghost starts but custom 404 is ignored

Use error-404.hbs, not 404.hbs.

Redis is running but cache is empty

Verify:

docker compose exec redis redis-cli ping
docker compose exec redis redis-cli DBSIZE
docker compose exec redis redis-cli KEYS 'image-sizes:*'

Also verify the Ghost environment variables are present:

docker compose exec ghost sh -lc 'env | sort | grep -i adapters__cache'
18. Day-2 operations quick reference
# update stack
git pull
docker compose pull
docker compose up -d
docker image prune -f

# recreate ghost after .env change
docker compose up -d --force-recreate ghost

# recreate ghost + caddy after domain/admin domain changes
docker compose up -d --force-recreate ghost caddy

# inspect health
docker compose ps
docker compose logs --tail=100 ghost
docker compose logs --tail=100 caddy

# inspect redis
docker compose exec redis redis-cli ping
docker compose exec redis redis-cli DBSIZE
19. Source references

This stack is based on:

Ghost Docker install guide
Ghost configuration guide
Docker Engine for Ubuntu official install guide
