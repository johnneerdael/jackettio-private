# Jackettio (Private Setup)

This repository is a fork of [arvida42/jackettio](https://github.com/arvida42/jackettio) focused on providing a **secure, private environment** for Stremio stream resolution using Jackett and Debrid.

For general information, features, and the original project, please refer to the [original repository](https://github.com/arvida42/jackettio).

## Why this fork?

Jackettio is a frontend for Jackett, which often connects to private torrent trackers. Exposing Jackettio directly to the internet can risk exposing your private tracker passkeys or account information. 

This setup provides:
- **External Auth Token**: Secures your addon with a secret token required for all requests.
- **Secure Proxy**: Uses Caddy to handle SSL and token-based authorization.
- **Docker Workflow**: Automated publishing of a hardened image to GHCR.

## Secure Setup Guide

### 1. Prerequisites
- Docker and Docker Compose installed.
- A domain name (for Caddy SSL).
- Jackett instance (can be run in the same compose).

### 2. Configuration
Copy the example environment file:
```sh
cp .env.example .env
```
Edit `.env` and set your variables:
- `EXTERNAL_AUTH_TOKEN`: A secret string (e.g., `sk-jn4rbe6r`).
- `JACKETT_URL`: URL to your Jackett instance.
- `JACKETT_API_KEY`: Your Jackett API key.
- `DOMAIN`: Your public domain (e.g., `jackettio.example.com`).

### 3. Deploy
Start the stack:
```sh
docker compose up -d
```

### 4. Usage
Once deployed, your addon will be available at:
`https://your-domain.com/configure`

**Crucial**: To access the addon in Stremio or the configuration page, you MUST append your token to the URL:
`https://your-domain.com/configure?token=YOUR_TOKEN`

The configuration page will then generate a manifest link that also includes this token:
`stremio://your-domain.com/USER_CONFIG/manifest.json?token=YOUR_TOKEN`

## How it works (Caddy + Token)

The `Caddyfile` included in this repo performs the following:
1. Checks for a `token` query parameter.
2. If the token is correct, it sets a secure `site_auth` cookie.
3. If neither the token nor the cookie is present, it returns a `403 Access Denied`.
4. Successfully authorized requests are proxied to the Jackettio container.
