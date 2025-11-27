# IDP Project Context

## Overview
This project contains documentation and resources for setting up a local Identity Provider (IDP) using Authentik for home network use.

## Project Structure
```
idp/
├── CLAUDE.md                         # This context file
├── localIdp.md                       # Original IDP planning/notes
├── AuthentikInstall.md               # Docker installation guide for Linux
└── Authentik-Platform-Comparison.md  # Platform comparison (Local/Cloud/Synology)
```

## Key Technologies
- **Authentik**: Open-source Identity Provider (SSO, MFA, LDAP, SAML, OAuth2, OIDC)
- **Docker/Docker Compose**: Container runtime for deployment
- **PostgreSQL**: Database backend for Authentik
- **Redis**: Cache for sessions and activity data

## Deployment Options
1. **Local Linux Server** - Self-hosted on physical hardware (Ubuntu/Debian)
2. **Cloud VPS** - DigitalOcean, Linode, Vultr, Hetzner
3. **Synology NAS** - Using Container Manager

## Quick Reference

### Authentik Ports
- HTTP: 9000
- HTTPS: 9443

### Default Admin
- Username: `akadmin`
- Setup URL: `http://<server>:9000/if/flow/initial-setup/`

### Key Commands
```bash
# Start Authentik
docker compose up -d

# View logs
docker compose logs -f

# Backup database
docker compose exec postgresql pg_dump -U authentik authentik > backup.sql

# Update Authentik
wget -O docker-compose.yml https://goauthentik.io/version/2025.4/docker-compose.yml
docker compose pull && docker compose up -d
```

## Remote Access Options
- **Tailscale** - Recommended for home use (free up to 3 users)
- **Cloudflare Tunnel** - Free, no port forwarding needed
- **WireGuard** - Self-hosted VPN option

## Resources
- [Authentik Docs](https://docs.goauthentik.io)
- [Docker Install Guide](https://docs.goauthentik.io/install-config/install/docker-compose/)
- [Security Hardening](https://docs.goauthentik.io/docs/security/security-hardening)
