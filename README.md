# CICI Ghost Docker Stack

## What this repository contains
Production-ready Docker Compose setup for Ghost with:
- Ghost
- Caddy
- MySQL
- Redis cache
- optional Tinybird analytics / ActivityPub

## Prerequisites
- Ubuntu server
- Docker Engine installed
- Docker Compose plugin installed
- Domain with DNS A record pointing to the VPS
- SMTP provider for Ghost transactional email

## Install Docker on Ubuntu
Follow the official Docker Engine for Ubuntu instructions.

## Bootstrap Ghost
1. Clone this repository to /opt/ghost
2. Copy .env.example to .env
3. Edit .env
4. Configure caddy/Caddyfile if needed
5. Run docker compose pull
6. Run docker compose up -d

## Redis cache
Ghost Redis image size cache is enabled through environment variables in compose.yml.

## Updates
git pull
docker compose pull
docker compose up -d

## Recreate after config changes
docker compose up -d --force-recreate ghost

If DOMAIN / ADMIN_DOMAIN / ACTIVITYPUB_TARGET changed:
docker compose up -d --force-recreate ghost caddy
