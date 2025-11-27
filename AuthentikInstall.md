# Authentik Installation Guide for Docker on Linux

## Overview

Authentik is an open-source Identity Provider that supports Single Sign-On (SSO), multi-factor authentication, LDAP, SAML, OAuth2, and OpenID Connect. This guide covers installation using Docker Compose on Linux.

## Prerequisites

### System Requirements

- **Operating System**: Linux (Ubuntu 20.04+ recommended)
- **Docker**: Version 20.10.0 or higher
- **Docker Compose**: Version 1.27.0 or higher
- **User Access**: Non-root user with sudo privileges
- **DNS**: A DNS A record pointing to your server's IP address (e.g., auth.example.com) - optional for initial setup

### Required Services

Authentik deployment includes four different services:
- **Authentik Server**: Handles logic, flows, SSO requests, and API requests
- **Authentik Worker**: Executes background tasks (emails, notifications)
- **PostgreSQL**: Database for configuration data
- **Redis**: Cache for non-persistent data (sessions, activity)

### Storage Requirements

Authentik requires persistent storage for:
- `/media` - Media files
- `/templates` - Custom templates
- `/geoip` - GeoIP data (optional, only if using GeoIP feature)
- PostgreSQL database volume
- Redis volume

## Installation Steps

### Step 1: Create Installation Directory

```bash
# Create a directory for Authentik
mkdir -p /opt/authentik
cd /opt/authentik
```

### Step 2: Download Docker Compose File

Download the official docker-compose.yml file for the latest stable version:

```bash
# Download the latest docker-compose.yml
wget -O docker-compose.yml https://goauthentik.io/version/2025.4/docker-compose.yml
```

**Important**: Do not use the `:latest` tag as it is no longer updated past version 2025.2. Always use a specific version tag (e.g., `:2025.4`).

### Step 3: Generate Required Secrets

Generate secure passwords and secret keys for your installation:

```bash
# Generate PostgreSQL password and Authentik secret key
echo "PG_PASS=$(openssl rand -base64 36 | tr -d '\n')" >> .env
echo "AUTHENTIK_SECRET_KEY=$(openssl rand -base64 60 | tr -d '\n')" >> .env
```

**Note**: PostgreSQL passwords are limited to 99 characters maximum.

### Step 4: Configure Environment Variables (Optional)

Edit the `.env` file to customize your installation:

```bash
nano .env
```

Common configuration options to add:

```bash
# Database configuration (already set if you ran Step 3)
PG_PASS=<generated-password>
AUTHENTIK_SECRET_KEY=<generated-secret-key>

# Optional: Custom ports (default is 9000 for HTTP, 9443 for HTTPS)
COMPOSE_PORT_HTTP=80
COMPOSE_PORT_HTTPS=443

# Optional: Specify Authentik version
AUTHENTIK_TAG=2025.4

# Optional: Email configuration
AUTHENTIK_EMAIL__HOST=smtp.example.com
AUTHENTIK_EMAIL__PORT=587
AUTHENTIK_EMAIL__USERNAME=authentik@example.com
AUTHENTIK_EMAIL__PASSWORD=your-email-password
AUTHENTIK_EMAIL__USE_TLS=true
AUTHENTIK_EMAIL__FROM=authentik@example.com

# Optional: Error reporting
AUTHENTIK_ERROR_REPORTING__ENABLED=true

# Optional: Log level (debug, info, warning, error)
AUTHENTIK_LOG_LEVEL=info
```

### Step 5: Secure the Environment File

```bash
# Restrict access to the .env file
chmod 600 .env
```

### Step 6: Start Authentik

```bash
# Pull the latest images
docker compose pull

# Start the containers in detached mode
docker compose up -d
```

### Step 7: Verify Installation

Check that all containers are running:

```bash
docker compose ps
```

You should see four containers running:
- authentik_server
- authentik_worker
- authentik_postgresql
- authentik_redis

Check container logs for any errors:

```bash
# View server logs
docker compose logs -f server

# View worker logs
docker compose logs -f worker
```

## Initial Configuration

### Accessing the Admin Interface

1. Navigate to the initial setup URL in your web browser:
   ```
   http://<your-server-ip>:9000/if/flow/initial-setup/
   ```

   **Important**: The trailing forward slash is required. You will get a "Not Found" error without it.

2. You will be prompted to set a password for the default admin user `akadmin`.

3. After setting the password, you can log in with:
   - **Username**: `akadmin`
   - **Password**: <the password you just set>

### Post-Installation Setup

1. **Create Your Admin Account**:
   - Go to **Directory → Users**
   - Click **Create**
   - Fill in your details
   - Click the arrow to expand the row and set a password
   - Add the user to the **authentik Admins** group

2. **Enable Multi-Factor Authentication**:
   - Log in with your new admin account
   - Go to your user settings
   - Configure MFA (TOTP, WebAuthn, or both recommended)

3. **Disable Default Admin Account**:
   - Once you've verified your new admin account works
   - Go to **Directory → Users**
   - Find `akadmin` and set it to inactive

4. **Configure Email Settings** (Optional but recommended):
   - Go to **System → Settings**
   - Configure SMTP settings for notifications and password recovery

### Default Ports

- **HTTP**: 9000 (internal)
- **HTTPS**: 9443 (internal)

To use standard ports (80/443), configure them in your `.env` file or use a reverse proxy.

## Security Considerations

### Essential Security Practices

1. **Use HTTPS in Production**:
   - Always use HTTPS for production deployments
   - Configure a reverse proxy (Nginx, Caddy, Traefik) with TLS certificates
   - Consider using Let's Encrypt for free SSL certificates

2. **Password Policy**:
   - Authentik's default policy complies with NIST SP 800-63 guidelines
   - For additional hardening: set minimum password length to 15 characters
   - Enable "Check haveibeenpwned.com" integration (not available for air-gapped instances)

3. **Multi-Factor Authentication**:
   - Enable MFA for all admin accounts
   - Consider making MFA mandatory for all users
   - Support multiple MFA methods (TOTP, WebAuthn)

4. **Session Management**:
   - Implement proper session timeouts
   - Regularly audit user permissions
   - Review active sessions periodically

5. **CAPTCHA Protection**:
   - Add a CAPTCHA stage to login flows to prevent automated attacks
   - Place CAPTCHA between username and password input

6. **Secret Management**:
   - Keep `.env` file secure with restricted permissions (`chmod 600`)
   - Never commit `.env` to version control
   - Rotate secrets regularly
   - For production: consider using external secret management tools

7. **Content Security Policy (CSP)**:
   - Authentik doesn't support CSP natively
   - Configure CSP headers via reverse proxy

8. **Regular Auditing**:
   - Review Authentik's audit logs regularly
   - Monitor access patterns for anomalies
   - Set up alerts for suspicious activities

9. **Updates**:
   - Keep Authentik updated to the latest stable version
   - Subscribe to release notifications
   - Test updates in a staging environment first

### Important Configuration Notes

- **Do NOT mount `/etc/timezone` or `/etc/localtime`**: This will cause OAuth and SAML authentication problems
- **Use specific version tags**: Avoid `:latest` tag; use specific versions like `:2025.4`
- **Secure the database**: Ensure PostgreSQL is not exposed externally

## Upgrading Authentik

To upgrade to a new version:

```bash
cd /opt/authentik

# Download the new version's docker-compose.yml
wget -O docker-compose.yml https://goauthentik.io/version/2025.4/docker-compose.yml

# Pull new images
docker compose pull

# Restart with new version
docker compose up -d
```

## Common Troubleshooting Tips

### Enable Debug Logging

To troubleshoot issues, enable trace-level logging:

```bash
# Add to .env file
echo "AUTHENTIK_LOG_LEVEL=trace" >> .env

# Restart containers
docker compose up -d
```

### Common Issues and Solutions

#### 1. Initial Setup Page Shows "Not Found"
- **Cause**: Missing trailing slash in URL
- **Solution**: Ensure you access `http://<server>:9000/if/flow/initial-setup/` with the trailing slash

#### 2. Embedded Outpost Shows "Not Available"
- **Cause**: Database migrations not finished during initial setup
- **Solution**: Wait a few minutes and refresh. Check logs with `docker compose logs -f server`

#### 3. Worker Shows 403 Forbidden Errors
- **Cause**: Database migrations still in progress or network configuration issues
- **Solution**: Wait for migrations to complete. Check server logs for errors

#### 4. Containers Not Starting After Upgrade
- **Cause**: Version incompatibility or database migration issues
- **Solution**:
  - Check logs: `docker compose logs`
  - Verify docker-compose.yml is for the correct version
  - Ensure database backups exist before upgrading

#### 5. High CPU Usage
- **Cause**: May occur after certain upgrades
- **Solution**:
  - Check logs for errors
  - Verify all migrations completed successfully
  - Consider rolling back to previous version if issue persists

#### 6. TLS Certificate Verification Errors
- **Cause**: LDAP outpost trying to verify TLS certificates without proper SANs
- **Solution**: Use HTTP for internal connections or configure proper certificates

#### 7. Docker Network Issues
- **Cause**: Multiple networks or proxy configurations
- **Solution**: Ensure `/outpost.goauthentik.io` is publicly accessible. Test with:
  ```bash
  curl -v http://<server>:9000/outpost.goauthentik.io/ping
  ```

### Viewing Logs

```bash
# View all logs
docker compose logs

# Follow logs in real-time
docker compose logs -f

# View specific service logs
docker compose logs -f server
docker compose logs -f worker
docker compose logs -f postgresql
docker compose logs -f redis
```

### Checking Container Health

```bash
# Check container status
docker compose ps

# Inspect specific container
docker inspect authentik_server
```

### Restart Services

```bash
# Restart all services
docker compose restart

# Restart specific service
docker compose restart server
```

## Additional Resources

- **Official Documentation**: [https://docs.goauthentik.io](https://docs.goauthentik.io)
- **Docker Compose Installation Guide**: [https://docs.goauthentik.io/install-config/install/docker-compose/](https://docs.goauthentik.io/install-config/install/docker-compose/)
- **Security Hardening Guide**: [https://docs.goauthentik.io/docs/security/security-hardening](https://docs.goauthentik.io/docs/security/security-hardening)
- **Troubleshooting Guide**: [https://docs.goauthentik.io/troubleshooting/](https://docs.goauthentik.io/troubleshooting/)
- **GitHub Repository**: [https://github.com/goauthentik/authentik](https://github.com/goauthentik/authentik)
- **Release Notes**: [https://docs.goauthentik.io/releases/2025.4](https://docs.goauthentik.io/releases/2025.4)

## Quick Reference Commands

```bash
# Start Authentik
docker compose up -d

# Stop Authentik
docker compose down

# View logs
docker compose logs -f

# Update Authentik
wget -O docker-compose.yml https://goauthentik.io/version/2025.4/docker-compose.yml
docker compose pull
docker compose up -d

# Backup database
docker compose exec postgresql pg_dump -U authentik authentik > backup.sql

# Restart services
docker compose restart
```
