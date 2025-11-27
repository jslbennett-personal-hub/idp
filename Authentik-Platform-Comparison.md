# Authentik Installation Platform Comparison for Home Use

**Last Updated:** November 27, 2025

## Executive Summary

This document provides a comprehensive comparison of installing and running Authentik (an open-source Identity Provider and SSO platform) on three different platforms for home/personal use:

1. **Local Linux Server** - Self-hosted on physical hardware
2. **Cloud VPS** - Hosted on cloud infrastructure (DigitalOcean, Linode, Vultr, etc.)
3. **Synology NAS** - Using Synology's Container Manager

Each platform offers distinct advantages and trade-offs in terms of cost, complexity, reliability, and maintenance burden. This guide helps you choose the right platform based on your technical proficiency, budget, and requirements.

---

## Platform Comparison Overview

### Quick Reference Table

| Factor | Local Linux Server | Cloud VPS | Synology NAS |
|--------|-------------------|-----------|--------------|
| **Initial Cost** | $300-800+ (hardware) | $0 (hardware) | $400-1200+ (if purchasing) |
| **Monthly Cost** | $5-15 (electricity) | $20-24/month | $5-15 (electricity) |
| **Setup Complexity** | Medium | Low-Medium | Medium-High |
| **Maintenance Burden** | Medium | Medium | Low-Medium |
| **Reliability/Uptime** | Medium (depends on home setup) | High (99.9%+) | High (if already running 24/7) |
| **Internet Dependency** | LAN works offline | Requires internet | LAN works offline |
| **Remote Access Setup** | Complex (VPN/Tunnel needed) | Simple (built-in) | Complex (VPN/Tunnel needed) |
| **Performance** | Excellent (dedicated) | Good (shared resources) | Good-Excellent (depends on model) |
| **Data Privacy** | Excellent (fully local) | Good (depends on provider) | Excellent (fully local) |
| **Scalability** | Limited by hardware | Easy to upgrade | Limited by NAS specs |
| **Best For** | Tech-savvy, privacy-focused | Always-available access, no hardware | Existing NAS owners |

---

## Detailed Platform Analysis

## 1. Local Linux Server

### Overview
Running Authentik on a dedicated Linux server (Ubuntu/Debian) in your home provides maximum control and privacy. This option requires physical hardware but keeps all data on-premises.

### Hardware/Resource Requirements

**Minimum Specifications:**
- **CPU**: 2 cores (x86_64 or ARM)
- **RAM**: 2GB (4GB recommended for production)
- **Storage**: 40GB SSD minimum, 80GB+ recommended
- **Network**: Ethernet connection (1Gbps recommended)

**Recommended Hardware Options:**
- **Budget**: Used mini PC or old desktop ($100-300)
  - Intel NUC, Dell Optiplex SFF, HP ProDesk
- **Mid-range**: Modern mini PC ($300-500)
  - Beelink, Minisforum, ASUS PN series
- **High-end**: Purpose-built server ($500-800+)
  - Intel NUC 11/12, custom-built server

**Operating System:**
- Ubuntu Server 20.04+ or 22.04+ (recommended)
- Debian 11+ (Bullseye or newer)
- Any Linux distribution with Docker support

### Installation Complexity

**Difficulty Level:** Medium (3/5)

**Installation Steps:**
1. Install Ubuntu/Debian on physical hardware
2. Install Docker and Docker Compose
3. Create installation directory (`/opt/authentik`)
4. Download official `docker-compose.yml`
5. Generate secrets (PostgreSQL password, secret key)
6. Configure environment variables in `.env` file
7. Start containers with `docker compose up -d`
8. Access initial setup at `http://<server-ip>:9000/if/flow/initial-setup/`
9. Create admin account and configure MFA

**Time to Deploy:** 1-2 hours (including OS installation)

**Prerequisites:**
- Basic Linux command-line knowledge
- Understanding of Docker concepts
- Network configuration skills
- Familiarity with text editors (nano/vim)

### Network Configuration

#### Local LAN Access
**Simple Setup (HTTP):**
- Access via `http://<local-ip>:9000`
- Only works on local network
- No SSL/TLS encryption (not recommended for production)

**Better Setup (Internal HTTPS):**
- Set up reverse proxy (Nginx or Caddy)
- Generate self-signed certificates or use internal CA
- Access via `https://auth.local.domain`

#### Remote Access Options

**Option 1: VPN (Recommended for Security)**
- Use WireGuard or Tailscale
- Secure, encrypted access from anywhere
- No port forwarding required
- Complexity: Medium
- Cost: Free (Tailscale up to 3 users, WireGuard self-hosted)

**Option 2: Cloudflare Tunnel (Recommended for Ease)**
- No port forwarding required
- Automatic SSL/TLS with Cloudflare certificates
- DDoS protection included
- Complexity: Low
- Cost: Free tier available
- Privacy consideration: Traffic passes through Cloudflare

**Option 3: Port Forwarding + Dynamic DNS (Not Recommended)**
- Requires opening port 443 on router
- Security risk: exposes server to internet
- Requires dynamic DNS service (DuckDNS, No-IP)
- SSL/TLS certificates via Let's Encrypt
- Complexity: High
- Cost: Free (DDNS) to $12/year (custom domain)
- Security risk: High (not recommended for home use)

**Option 4: VPS Proxy**
- Rent cheap VPS as reverse proxy
- WireGuard tunnel from home server to VPS
- VPS handles SSL/TLS termination
- Complexity: High
- Cost: $3-6/month for tiny VPS

### SSL/TLS Configuration

**Internal Network:**
- Generate self-signed certificate
- Set up internal Certificate Authority with mkcert
- Configure reverse proxy (Nginx/Caddy) with certificates

**External Access:**
- Let's Encrypt via certbot (if using port forwarding)
- Cloudflare Origin Certificates (if using Cloudflare Tunnel)
- Automatic SSL via Caddy (simplest option)

**Reverse Proxy Examples:**

**Caddy (Simplest):**
```
auth.yourdomain.com {
    reverse_proxy localhost:9000
}
```
Caddy automatically handles SSL certificates via Let's Encrypt.

**Nginx:**
```nginx
server {
    listen 443 ssl http2;
    server_name auth.yourdomain.com;

    ssl_certificate /etc/letsencrypt/live/auth.yourdomain.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/auth.yourdomain.com/privkey.pem;

    location / {
        proxy_pass http://localhost:9000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Maintenance Burden

**Updates:**
- Docker images: Monthly or as needed
- Process: `cd /opt/authentik && wget -O docker-compose.yml https://goauthentik.io/version/2025.x/docker-compose.yml && docker compose pull && docker compose up -d`
- Time: 10-15 minutes per update
- Frequency: Every 1-2 months for security updates

**Backups:**
- PostgreSQL database dump
- Configuration files (.env, docker-compose.yml)
- Custom media/templates
- Automated via cron job
- Storage: Local disk or network backup

**Backup Script Example:**
```bash
#!/bin/bash
# Backup PostgreSQL
docker exec authentik-postgresql-1 pg_dump -U authentik authentik > /backup/authentik-$(date +%Y%m%d).sql

# Backup configuration
tar -czf /backup/authentik-config-$(date +%Y%m%d).tar.gz /opt/authentik
```

**Monitoring:**
- Check logs: `docker compose logs -f`
- Monitor resource usage: `htop`, `docker stats`
- Set up uptime monitoring (optional): UptimeKuma, Uptime Robot

### Reliability and Uptime Considerations

**Factors Affecting Uptime:**
- Power stability: UPS recommended ($50-150)
- Internet connection reliability
- Hardware failure risk (mitigate with RAID, good hardware)
- Home network configuration

**Expected Uptime:**
- Without UPS: 95-98% (power outages, manual restarts)
- With UPS: 98-99.5% (scheduled maintenance)
- Enterprise UPS + redundant PSU: 99.5%+

**Single Points of Failure:**
- Power supply
- Internet connection
- Storage drive
- Network switch/router

### Security Implications for Home Use

**Advantages:**
- Full control over data (nothing leaves your network)
- No third-party access to authentication data
- Can run completely offline on LAN
- Physical security under your control

**Risks:**
- Home network security depends on your configuration
- Router vulnerabilities if port forwarding
- Physical theft risk (encrypt storage)
- DDoS risk if publicly exposed

**Mitigation Strategies:**
- Use VPN or Cloudflare Tunnel (avoid port forwarding)
- Enable MFA for all accounts
- Regular security updates
- Firewall configuration (UFW on Ubuntu)
- Fail2Ban for brute force protection
- Encrypt PostgreSQL backups

### Performance Expectations

**Response Times:**
- LAN access: <50ms
- Remote via VPN: 50-200ms (depends on VPN overhead)
- Remote via Cloudflare Tunnel: 100-300ms

**Capacity:**
- Small home (1-5 users): Easily handled by minimum specs
- Family (5-15 users): Recommended specs sufficient
- 50+ concurrent users: Upgrade to 4GB+ RAM

**Resource Usage (Idle):**
- CPU: 5-10% on 2-core system
- RAM: 800MB-1.5GB
- Storage: 2-5GB (grows with usage)

### Cost Analysis

**Initial Investment:**
- Hardware: $100-800 (or $0 if repurposing existing)
- UPS (optional): $50-150
- Network equipment (if upgrading): $50-200
- **Total Initial**: $100-1150

**Ongoing Costs:**
- Electricity: ~$5-15/month (50-100W server)
- Domain name (optional): $10-15/year
- Dynamic DNS (if free option): $0
- VPN service (if not self-hosted): $0-10/month
- **Total Monthly**: $5-25

**3-Year Total Cost of Ownership:**
- Hardware depreciation: $100-800
- Electricity (36 months): $180-540
- Domain (3 years): $30-45
- **Total**: $310-1385

### Pros and Cons

**Pros:**
- Maximum privacy and data control
- One-time hardware cost
- Works offline on LAN
- No monthly fees (except optional domain/VPN)
- Can run other services on same hardware
- Learning opportunity for Linux/Docker skills
- No data transfer limits
- Full customization

**Cons:**
- Requires physical space and hardware
- Home internet outages affect remote access
- Electricity costs ongoing
- Hardware maintenance responsibility
- More complex remote access setup
- No SLA or guaranteed uptime
- Noise and heat from server
- Initial setup complexity

### Best For

- Privacy-conscious users who want full data control
- Users with existing spare hardware
- Those who want to learn Linux/Docker
- Households with stable power and internet
- Users running multiple self-hosted services
- Cost-conscious users (long-term)

---

## 2. Cloud VPS (Virtual Private Server)

### Overview
Running Authentik on a cloud VPS from providers like DigitalOcean, Linode, Vultr, or AWS Lightsail provides high uptime and simple remote access without managing physical hardware.

### Hardware/Resource Requirements

**Minimum VPS Specifications:**
- **CPU**: 2 vCPUs
- **RAM**: 4GB (required for stable operation)
- **Storage**: 80GB SSD
- **Bandwidth**: 3-4TB/month
- **IPv4**: 1 dedicated IP address

**Provider-Specific Options:**

| Provider | vCPU | RAM | Storage | Bandwidth | Price/Month |
|----------|------|-----|---------|-----------|-------------|
| **DigitalOcean** | 2 | 4GB | 80GB SSD | 4TB | $24/mo |
| **Linode (Akamai)** | 2 | 4GB | 80GB SSD | 4TB | $24/mo |
| **Vultr** | 2 | 4GB | 80GB SSD | 3TB | $18/mo |
| **AWS Lightsail** | 2 | 4GB | 80GB SSD | 4TB | $24/mo |
| **Hetzner** | 2 | 4GB | 80GB SSD | 20TB | €4.51/mo (~$5) |

**Note:** Hetzner offers exceptional value but has limited US data center locations. DigitalOcean offers a 1-Click Authentik installation from their Marketplace.

### Installation Complexity

**Difficulty Level:** Low-Medium (2/5 for 1-Click, 3/5 for manual)

**DigitalOcean 1-Click Installation:**
1. Create DigitalOcean account
2. Select Authentik from Marketplace
3. Choose droplet size (4GB minimum)
4. Select datacenter region
5. Deploy droplet (5 minutes)
6. SSH into server and follow setup prompts
7. Access Authentik at `http://<droplet-ip>:9000/if/flow/initial-setup/`

**Time to Deploy:** 15-30 minutes (1-Click), 45-60 minutes (manual)

**Manual Installation (Other Providers):**
1. Create VPS instance (Ubuntu 22.04)
2. SSH into server
3. Install Docker and Docker Compose
4. Follow standard Authentik Docker installation
5. Configure firewall (allow ports 80, 443, 22)
6. Set up reverse proxy with SSL
7. Configure domain DNS

**Prerequisites:**
- Basic understanding of SSH
- Credit card for VPS account
- Domain name (recommended, $10-15/year)
- Basic Linux knowledge helpful but not required

### Network Configuration

#### Public Access (Default)
- Automatically accessible via public IP
- Port 9000 (HTTP) or 9443 (HTTPS)
- Exposed to entire internet by default

#### Domain Configuration
1. Purchase domain name ($10-15/year)
2. Point A record to VPS IP address
3. Configure reverse proxy (Nginx/Caddy)
4. SSL/TLS via Let's Encrypt (automatic with Caddy)

**Example DNS Configuration:**
```
Type: A
Name: auth (or @)
Value: <VPS-IP-Address>
TTL: 3600
```

#### Firewall Configuration
```bash
# UFW firewall rules
ufw allow 22/tcp    # SSH
ufw allow 80/tcp    # HTTP
ufw allow 443/tcp   # HTTPS
ufw enable
```

### SSL/TLS Configuration

**Let's Encrypt (Free, Recommended):**
- Automatic with Caddy reverse proxy
- 90-day certificates with auto-renewal
- Trusted by all browsers
- No configuration required with Caddy

**Caddy Configuration:**
```
auth.yourdomain.com {
    reverse_proxy localhost:9000
}
```
Run: `caddy start` - SSL is automatic.

**Manual with Certbot (Nginx):**
```bash
certbot --nginx -d auth.yourdomain.com
```

### Maintenance Burden

**Updates:**
- Docker images: Same as local server
- VPS operating system: Monthly security patches
- Process: `apt update && apt upgrade` + Authentik update
- Time: 15-20 minutes per update
- Frequency: Monthly

**Backups:**
- **VPS Snapshots**: $1.20-2/month (automatic)
- **PostgreSQL dumps**: Store on VPS or download locally
- **Automated backups**: DigitalOcean/Vultr offer scheduled snapshots

**Backup Strategy:**
1. Weekly VPS snapshots (via provider dashboard)
2. Daily PostgreSQL dumps to object storage
3. Download critical configs monthly

**Monitoring:**
- Provider dashboards (CPU, RAM, bandwidth)
- Uptime monitoring: UptimeRobot (free), Better Uptime
- Log monitoring: CloudWatch, Datadog (optional)
- Email alerts for downtime

### Reliability and Uptime Considerations

**Expected Uptime:**
- **DigitalOcean/Linode/Vultr**: 99.99% SLA (4 minutes downtime/month)
- **AWS Lightsail**: 99.99% SLA
- **Hetzner**: 99.9% (no SLA on shared vCPU)

**Advantages:**
- Professional datacenter infrastructure
- Redundant power and networking
- 24/7 monitoring by provider
- Quick support response
- Automatic failover (higher-tier plans)

**Potential Issues:**
- Provider outages (rare but possible)
- DDoS attacks (if targeted)
- Bandwidth limits (4TB/month usually sufficient)
- Shared resource contention (rare on 4GB+ instances)

**Geographic Considerations:**
- Choose datacenter close to users for lower latency
- US East for East Coast users
- US West for West Coast users
- Multiple regions available from all providers

### Security Implications for Home Use

**Advantages:**
- Professional security infrastructure
- Regular security patches from provider
- DDoS protection (varies by provider)
- Isolated from home network
- No home IP exposure

**Risks:**
- Data stored on third-party infrastructure
- Subject to provider's privacy policies
- Potential government data requests
- Shared physical infrastructure

**Mitigation Strategies:**
- Encrypt PostgreSQL database at rest
- Use strong passwords and MFA
- Enable firewall (only ports 80, 443, 22)
- Disable root SSH login
- Use SSH keys instead of passwords
- Regular security audits
- Configure Fail2Ban
- Enable VPS provider's DDoS protection

**Compliance Considerations:**
- GDPR: Choose EU datacenter if required
- Data sovereignty: Data location matters for some use cases
- Most providers are SOC 2 Type II certified

### Performance Expectations

**Response Times:**
- Global access: 50-200ms (depends on user location)
- Local region access: 20-80ms
- Cross-continental: 150-300ms

**Capacity:**
- 4GB VPS handles 50-100 concurrent users easily
- Small home use (5-15 users): Excellent performance
- RAM and CPU to spare for future growth

**Resource Usage:**
- Similar to local server
- Better network bandwidth (1Gbps+)
- SSD storage for fast I/O

### Cost Analysis

**Initial Investment:**
- Hardware: $0
- VPS account: $0 setup fee
- Domain name: $10-15/year
- **Total Initial**: $10-15

**Ongoing Costs:**
- VPS hosting: $18-24/month ($5-6/month for Hetzner)
- Backups/snapshots: $1-2/month (optional)
- Domain renewal: $10-15/year
- Bandwidth overages: Usually $0 (rare for home use)
- **Total Monthly**: $19-26/month ($6-8 with Hetzner)

**3-Year Total Cost of Ownership:**
- VPS (36 months): $684-936 ($216-288 Hetzner)
- Backups (36 months): $36-72
- Domain (3 years): $30-45
- **Total**: $750-1053 ($282-405 Hetzner)

**Cost Optimization:**
- **Hetzner**: Cheapest option (~$70-100/year)
- **Vultr/DigitalOcean**: Mid-range (~$290-320/year)
- Annual prepayment discounts (some providers)
- Use promo credits (DigitalOcean often offers $200 credit)

### Pros and Cons

**Pros:**
- No hardware to purchase or maintain
- High uptime and reliability (99.99%)
- Professional datacenter infrastructure
- Simple remote access (public IP)
- Automatic SSL with Let's Encrypt
- Easy to scale (upgrade VPS in minutes)
- No electricity costs
- No home network configuration
- Works during home internet outages
- Geographic redundancy possible
- Marketplace 1-Click installations (DigitalOcean)

**Cons:**
- Monthly ongoing costs
- Data on third-party infrastructure
- Requires internet for all access (even local users)
- Privacy concerns (provider has physical access)
- Cost adds up over time
- Bandwidth limits (though generous)
- Less learning opportunity
- Subject to provider ToS and policy changes
- Potential for provider outages
- Cost increases if scaling up

### Best For

- Users without spare hardware
- Those who want maximum uptime
- Remote workers accessing from multiple locations
- Users who prioritize convenience over cost
- Those uncomfortable with port forwarding/VPN setup
- Small teams needing reliable access
- Users with unstable home internet
- Those who want professional infrastructure

---

## 3. Synology NAS

### Overview
Running Authentik on a Synology NAS using Container Manager (formerly Docker) leverages existing hardware that many home users already own for storage, providing a "free" hosting option if you already have a compatible NAS.

### Hardware/Resource Requirements

**Synology Models (Compatible with Docker/Container Manager):**

**Budget Models ($300-500):**
- DS223, DS224+ (2-bay)
- Limited RAM (2GB), challenging for Authentik

**Recommended Models ($400-700):**
- DS423+ (4-bay, Intel Celeron, 2GB RAM expandable to 6GB)
- DS723+ (2-bay, AMD Ryzen, 2GB RAM expandable to 32GB)
- DS920+ (4-bay, Intel Celeron, 4GB RAM expandable to 8GB) - Older model

**High-End Models ($800-1500+):**
- DS923+ (4-bay, AMD Ryzen, 4GB RAM expandable to 32GB)
- DS1522+ (5-bay, AMD Ryzen, 8GB RAM)
- DS1823xs+ (8-bay, AMD Ryzen, 8GB RAM)

**RAM Requirements:**
- **Minimum**: 4GB RAM (may require RAM upgrade)
- **Recommended**: 6-8GB RAM for Authentik + other services
- **Note**: Authentik requires more resources than lightweight services

**Storage Requirements:**
- 40-80GB dedicated storage for Authentik
- SSD cache recommended for better performance
- Separate volume for Docker containers recommended

**CPU Requirements:**
- Intel or AMD x86_64 processor required
- ARM-based models (DS120j, DS220j) NOT compatible
- 2+ cores recommended

**DSM Version:**
- DSM 7.0+ required for modern Container Manager
- DSM 7.2+ for best OIDC/SSO integration

### Installation Complexity

**Difficulty Level:** Medium-High (4/5)

**Installation Steps:**
1. Install Container Manager package from Package Center
2. Create Docker project folder (e.g., `/volume1/docker/authentik`)
3. SSH into Synology or use File Station to create folder structure
4. Download `docker-compose.yml` to NAS
5. Modify paths to use Synology volume structure (`/volume1/docker/...`)
6. Create `.env` file with secrets
7. Import Docker Compose project in Container Manager
8. Start containers via Container Manager UI
9. Access Authentik at `http://<nas-ip>:9000/if/flow/initial-setup/`
10. Optionally integrate with DSM SSO

**Time to Deploy:** 1-3 hours (depending on familiarity with Synology)

**Prerequisites:**
- Synology NAS with DSM 7.0+
- Compatible CPU (x86_64, not ARM)
- Sufficient RAM (4GB+, may require upgrade)
- Basic understanding of Docker concepts
- SSH access enabled (optional but helpful)
- File Station familiarity

**Key Differences from Standard Docker:**
- Must use volume paths like `/volume1/docker/authentik`
- Container Manager UI differs from command-line Docker
- Docker Compose support via "Projects" feature
- Some advanced Docker features may be limited

### Network Configuration

#### Local Network Access
- Access via NAS IP: `http://<nas-ip>:9000`
- Synology reverse proxy can route custom subdomain
- DSM has built-in reverse proxy: Control Panel > Login Portal > Advanced

**Synology Reverse Proxy Setup:**
1. Control Panel > Login Portal > Advanced > Reverse Proxy
2. Create rule:
   - Source: `auth.local.domain` (port 443)
   - Destination: `localhost:9000`
3. Enable HSTS and HTTP/2

#### Remote Access Options

**Option 1: Synology QuickConnect**
- Built-in remote access feature
- No port forwarding required
- Free service from Synology
- **Limitation**: Works for DSM but not custom Docker containers
- Not suitable for Authentik access

**Option 2: Synology VPN Server**
- Install VPN Server package
- OpenVPN or L2TP/IPSec support
- Access NAS and Authentik via VPN
- Complexity: Medium
- Cost: Free (included with DSM)

**Option 3: Tailscale on Synology**
- Install Tailscale package from Package Center
- Modern WireGuard-based VPN
- Zero-configuration mesh network
- Complexity: Low
- Cost: Free (up to 3 users), $6/user/month (Personal Pro)
- **Recommended for home use**

**Option 4: Cloudflare Tunnel**
- Run cloudflared in Docker on Synology
- Public access without port forwarding
- Free SSL/TLS certificates
- Complexity: Medium
- Cost: Free

**Option 5: Port Forwarding + DDNS**
- Use Synology's DDNS service (free)
- Forward ports 443/80 on router
- Let's Encrypt via reverse proxy
- Complexity: Medium-High
- Security risk: Exposes NAS to internet (not recommended)

#### Synology DSM Integration

**OIDC Single Sign-On:**
1. Configure Authentik as OIDC provider
2. DSM Control Panel > Domain/LDAP > SSO Client
3. Enable "OpenID Connect SSO service"
4. Enter Authentik's OIDC endpoints

**Limitations:**
- OIDC only works for DSM web interface login
- Does NOT work for Synology Drive, SMB shares, or other apps
- Users still need separate DSM accounts
- Authentik serves as authentication provider only

### SSL/TLS Configuration

**Internal Network:**
- Use Synology's built-in certificate management
- Import Let's Encrypt cert or generate self-signed
- Apply to reverse proxy

**Let's Encrypt on Synology:**
1. Control Panel > Security > Certificate
2. Add > Add a new certificate
3. Get certificate from Let's Encrypt
4. Enter domain name (requires domain validation)
5. Apply to reverse proxy

**External Access:**
- Let's Encrypt via Synology (if using port forwarding)
- Cloudflare Origin Certificate (if using Cloudflare Tunnel)
- Tailscale HTTPS (via Tailscale TLS certificates)

### Maintenance Burden

**Updates:**

**Authentik Updates:**
1. Container Manager > Project > Select Authentik
2. Edit docker-compose.yml version tags
3. Action > Build > Pull latest images
4. Action > Restart
- Time: 10-15 minutes
- Frequency: Every 1-2 months

**DSM Updates:**
- Synology releases DSM updates regularly
- One-click update via Control Panel
- Container Manager updates included
- Time: 15-30 minutes (includes reboot)
- Frequency: Every 2-3 months

**Advantages:**
- Synology's unified update interface
- All updates managed from DSM
- Minimal command-line work
- Update notifications via DSM

**Backups:**

**Automatic Options:**
- Hyper Backup package (built-in)
- Snapshot Replication (Btrfs volumes)
- Container Manager snapshot support
- Cloud sync to C2 Storage, AWS S3, etc.

**Backup Strategy:**
1. Hyper Backup: Schedule daily/weekly backups of Docker folder
2. PostgreSQL dump: Manual or scripted
3. Snapshot: Daily Btrfs snapshots
4. Off-site: Cloud backup of critical data

**Storage:**
- Local: RAID protection for hardware failure
- External: USB drive or external NAS
- Cloud: Synology C2, AWS S3, Backblaze B2

### Reliability and Uptime Considerations

**Hardware Reliability:**
- Synology NAS designed for 24/7 operation
- RAID protection against drive failure
- ECC RAM available on some models (xs+/xs series)
- Expected lifespan: 5-7 years

**Uptime Expectations:**
- 24/7 NAS operation: 99%+ uptime
- RAID resilience: Survives single drive failure
- UPS recommended: ~$80-150
- With UPS: 99.5%+ uptime

**Advantages:**
- Designed for continuous operation
- RAID redundancy
- Hot-swappable drives (on many models)
- Built-in monitoring and alerts

**Considerations:**
- Home internet outages affect remote access
- Power outages (mitigate with UPS)
- Thermal management (proper ventilation)
- Drive aging (replace every 3-5 years)

**Monitoring:**
- DSM Resource Monitor (CPU, RAM, network)
- Storage Manager (drive health, SMART data)
- Container Manager (container stats)
- Email/push notifications for alerts

### Security Implications for Home Use

**Advantages:**
- Data stays on-premises
- Synology's security track record
- Regular DSM security updates
- Built-in firewall
- 2FA for DSM access
- Intrusion prevention (auto-block)

**Risks:**
- NAS is high-value target (contains all data)
- QuickConnect exposes DSM interface (if enabled)
- Complexity increases attack surface
- Physical security depends on home security

**Mitigation Strategies:**
- Disable QuickConnect if not needed
- Use Tailscale/VPN instead of port forwarding
- Enable auto-block and firewall
- Regular DSM security updates
- Strong passwords + 2FA on DSM
- Encrypt shared folders
- Audit DSM logs regularly
- Separate VLAN for IoT/untrusted devices

**Synology-Specific Features:**
- Security Advisor package (scans for vulnerabilities)
- Firewall with geo-blocking
- Auto-block on failed login attempts
- Threat Prevention package (optional)

### Performance Expectations

**Performance Factors:**
- **CPU**: Celeron models may struggle under heavy load
- **RAM**: More critical than CPU (8GB+ ideal)
- **Storage**: SSDs dramatically improve Docker performance
- **Network**: Gigabit Ethernet sufficient

**Expected Performance:**

**Budget Models (DS423+, 2GB RAM):**
- Struggles with Authentik + other services
- RAM upgrade essential (6GB minimum)
- Response times: 100-300ms

**Mid-Range Models (DS920+, DS723+, 4-6GB RAM):**
- Good performance for small home use
- Handles Authentik + 5-10 other containers
- Response times: 50-150ms

**High-End Models (DS923+, DS1522+, 8GB+ RAM):**
- Excellent performance
- Handles Authentik + many other services
- Response times: <50ms

**Capacity:**
- 5-15 users: Works well on recommended hardware
- 20+ concurrent users: High-end model required

**Resource Usage (Typical):**
- CPU: 10-20% on Celeron/Ryzen
- RAM: 1.5-2.5GB for Authentik stack
- Storage I/O: Low (mostly database writes)

### Cost Analysis

**Initial Investment:**

**Scenario 1: Already Own Compatible NAS**
- NAS: $0 (already owned)
- RAM upgrade (if needed): $40-80
- **Total Initial**: $40-80

**Scenario 2: Purchasing New NAS**
- DS423+ (4-bay): ~$500
- RAM upgrade to 6GB: ~$40
- 2x 4TB NAS drives: ~$180 (RAID1 setup)
- **Total Initial**: $720

**Scenario 3: High-End Purchase**
- DS923+ (4-bay): ~$650
- RAM upgrade to 16GB: ~$100
- 4x 4TB NAS drives: ~$360 (RAID5/SHR)
- **Total Initial**: $1110

**Ongoing Costs:**
- Electricity: ~$8-15/month (25-50W idle, 50-100W under load)
- Domain (optional): $10-15/year
- C2 backup (optional): $0-10/month
- **Total Monthly**: $8-25

**3-Year Total Cost of Ownership:**

**Already Own NAS:**
- RAM upgrade: $40-80 (one-time)
- Electricity (36 months): $288-540
- Domain (3 years): $30-45
- **Total**: $358-665

**New Mid-Range NAS Purchase:**
- Hardware: $720
- Electricity (36 months): $288-540
- Domain (3 years): $30-45
- **Total**: $1038-1305

**Note**: NAS also provides storage, backups, media server, and other services - cost can be amortized across multiple use cases.

### Pros and Cons

**Pros:**
- Leverages existing hardware (if already owned)
- Multi-purpose device (storage + apps)
- Data stays on-premises
- Professional NAS-grade reliability
- RAID protection for data resilience
- Unified management via DSM
- Native OIDC integration with DSM
- Low power consumption (25-50W)
- Synology's excellent software ecosystem
- Regular security updates from Synology
- Works offline on LAN
- Can run many other services simultaneously

**Cons:**
- Expensive if purchasing new ($500-1500+)
- Higher installation complexity
- RAM upgrade often required ($40-80)
- Authentik resource usage higher than typical NAS apps
- Limited scalability (hardware-bound)
- Container Manager less flexible than native Docker
- Remote access setup complexity
- DSM OIDC integration limited (DSM only, not all apps)
- Potential single point of failure for all home services
- Learning curve for Synology ecosystem

### Best For

- Existing Synology NAS owners with compatible hardware
- Users running multiple self-hosted services
- Those who need NAS functionality + identity provider
- Privacy-focused users who want on-premises data
- Users comfortable with Synology's ecosystem
- Home users with stable power and internet
- Those wanting RAID protection for data
- Families needing centralized storage + authentication

---

## Security Best Practices (All Platforms)

Regardless of which platform you choose, follow these security best practices:

### Authentication Security

1. **Multi-Factor Authentication (MFA)**
   - Enable TOTP or WebAuthn for all admin accounts
   - Require MFA for all users (or at least privileged users)
   - Use hardware security keys (YubiKey) for maximum security

2. **Password Policies**
   - Minimum 15 characters for admin accounts
   - Enable haveibeenpwned.com integration
   - Enforce password expiration (optional, debated)
   - Avoid password reuse

3. **Account Security**
   - Disable default `akadmin` account after creating personal admin
   - Use unique usernames (not "admin")
   - Regular audit of user accounts and permissions
   - Monitor failed login attempts

### Network Security

4. **HTTPS/TLS**
   - Always use HTTPS in production
   - Minimum TLS 1.2, prefer TLS 1.3
   - Use modern cipher suites
   - Enable HSTS headers

5. **Firewall Configuration**
   - Whitelist only necessary ports (80, 443, 22)
   - Use geo-blocking if users are region-specific
   - Implement rate limiting
   - Consider IP whitelisting for admin access

6. **Network Segmentation**
   - Place Authentik on separate VLAN (advanced)
   - Isolate from IoT devices
   - Use internal DNS for local access

### Application Security

7. **Updates and Patching**
   - Subscribe to Authentik release notifications
   - Update monthly or when security patches released
   - Test updates in staging environment if possible
   - Maintain Docker host OS security updates

8. **CAPTCHA Protection**
   - Add CAPTCHA to login flow
   - Prevents automated brute force attacks
   - Minimal user friction when configured properly

9. **Secrets Management**
   - Store `.env` file with restricted permissions (chmod 600)
   - Never commit secrets to version control
   - Rotate PostgreSQL password annually
   - Rotate AUTHENTIK_SECRET_KEY on admin account compromise

### Operational Security

10. **Backups**
    - Automated daily/weekly backups
    - Encrypt backup files
    - Store off-site (3-2-1 backup rule)
    - Test restore process quarterly

11. **Monitoring and Auditing**
    - Review Authentik audit logs weekly
    - Set up alerts for suspicious activity
    - Monitor resource usage for anomalies
    - Track failed authentication attempts

12. **Logging**
    - Enable comprehensive logging
    - Ship logs to external service (optional)
    - Retain logs for 90+ days
    - Review logs for security events

### Platform-Specific Security

**Local Server:**
- Physical security: Lock server room/closet
- Encrypt storage drives (LUKS)
- Disable SSH password auth (use keys only)

**Cloud VPS:**
- Use SSH keys, disable password authentication
- Enable VPS provider's firewall
- Consider DDoS protection services
- Encrypt database at rest

**Synology NAS:**
- Enable DSM auto-block (failed login attempts)
- Use Synology's Security Advisor package
- Enable firewall with minimal rules
- Disable unused DSM services

---

## Remote Access Solutions Comparison

For home deployments, remote access is often critical. Here's a detailed comparison of options:

### Comparison Table

| Solution | Security | Ease of Setup | Cost | Performance | Best For |
|----------|----------|---------------|------|-------------|----------|
| **Tailscale** | Excellent (E2E encrypted) | Very Easy | Free (≤3 users), $6/user/mo | Excellent (P2P) | Home users, small teams |
| **Cloudflare Tunnel** | Good (TLS to CF edge) | Easy | Free | Good (via CF edge) | Public web access |
| **WireGuard VPN** | Excellent (E2E encrypted) | Medium | Free (self-host) | Excellent | Tech-savvy users |
| **OpenVPN** | Excellent | Medium-Hard | Free (self-host) | Good | Legacy compatibility |
| **Port Forwarding + DDNS** | Poor | Hard | Free-$12/year | Good | **Not recommended** |
| **VPS Reverse Proxy** | Good | Hard | $3-6/month | Good | Advanced users |

### Detailed Remote Access Options

#### 1. Tailscale (Recommended for Most Users)

**How It Works:**
- Creates encrypted mesh VPN between devices
- Uses WireGuard protocol (modern, fast, secure)
- NAT traversal - no port forwarding needed
- Centralized ACL management

**Setup Process:**
1. Create Tailscale account
2. Install Tailscale on Authentik server
3. Install Tailscale on client devices (phone, laptop)
4. Access Authentik via Tailscale IP (e.g., `http://100.x.x.x:9000`)

**Pros:**
- Zero configuration networking
- End-to-end encrypted
- Works behind CGNAT
- Free for personal use (up to 3 users)
- Cross-platform (Windows, Mac, Linux, iOS, Android)
- Can integrate with Authentik as OIDC provider

**Cons:**
- Requires app on client devices
- Free tier limited to 3 users
- Relies on Tailscale coordination servers
- Not suitable for public-facing services

**Cost:** Free (≤3 users), $6/user/month (Personal Pro), $18/user/month (Starter)

**Best For:** Home users, small families, private access only

#### 2. Cloudflare Tunnel

**How It Works:**
- Outbound connection from server to Cloudflare edge
- Cloudflare acts as reverse proxy
- No inbound ports needed
- Automatic SSL/TLS

**Setup Process:**
1. Create Cloudflare account (free)
2. Add domain to Cloudflare (change nameservers)
3. Install cloudflared on server
4. Create tunnel and configure routes
5. Access via `https://auth.yourdomain.com`

**Pros:**
- No port forwarding required
- Free SSL/TLS certificates
- DDoS protection included
- Works behind CGNAT
- No client software needed (accessed via browser)
- Cloudflare's global network (fast)

**Cons:**
- Traffic passes through Cloudflare (privacy consideration)
- Requires domain name
- Cloudflare can see unencrypted traffic
- Rate limiting on free tier
- Dependent on Cloudflare service

**Cost:** Free (with limits), $5-20/month (Pro/Business plans)

**Best For:** Public web access, users who trust Cloudflare, those without static IP

#### 3. WireGuard VPN (Self-Hosted)

**How It Works:**
- Modern VPN protocol
- Lightweight and fast
- Encrypted tunnel to home network
- Port forwarding required (UDP port)

**Setup Process:**
1. Install WireGuard on server
2. Configure port forwarding (UDP 51820)
3. Generate keys for server and clients
4. Create client configs
5. Install WireGuard on client devices

**Pros:**
- Fully self-hosted (no third party)
- Extremely fast (faster than OpenVPN)
- Modern cryptography
- Low overhead
- Free and open source

**Cons:**
- Requires port forwarding (security risk)
- Manual key management
- No GUI (command-line)
- Steeper learning curve
- Requires static IP or DDNS

**Cost:** Free (self-hosted)

**Best For:** Tech-savvy users, those who want full control, privacy enthusiasts

#### 4. VPS Reverse Proxy

**How It Works:**
- Small VPS acts as public entry point
- WireGuard tunnel from home to VPS
- VPS forwards traffic through tunnel to home

**Setup Process:**
1. Rent tiny VPS ($3-5/month)
2. Set up WireGuard tunnel between VPS and home
3. Configure reverse proxy on VPS (Nginx/Caddy)
4. Point domain to VPS IP
5. VPS forwards traffic to home server

**Pros:**
- No port forwarding at home
- Public access without exposing home IP
- VPS absorbs DDoS attacks
- SSL termination on VPS
- Works behind CGNAT

**Cons:**
- Monthly VPS cost
- Complex setup
- Two points of failure
- Adds latency (minimal)

**Cost:** $3-6/month (tiny VPS)

**Best For:** Advanced users, those behind CGNAT, maximum security

---

## Platform Recommendations by User Profile

### 1. Simple Setup + Low Maintenance

**Recommendation: Cloud VPS (DigitalOcean, Linode, Vultr)**

**Why:**
- 1-Click installation (DigitalOcean Marketplace)
- No hardware to manage
- Automatic backups available
- Provider handles infrastructure
- Simple SSL/TLS with Let's Encrypt
- High uptime SLA

**Best Provider:** DigitalOcean (1-Click Authentik app)

**Setup Time:** 15-30 minutes

**Cost:** ~$24/month ($288/year)

**Trade-offs:**
- Ongoing monthly cost
- Data on third-party infrastructure
- Less control over infrastructure

---

### 2. Technically Proficient + Full Control

**Recommendation: Local Linux Server**

**Why:**
- Maximum control and customization
- Full privacy (data never leaves home)
- Learning opportunity
- No recurring fees (except electricity)
- Can run other services
- Complete infrastructure ownership

**Hardware:** Repurposed PC or Intel NUC (~$200-400)

**Setup Time:** 2-3 hours (initial), 1 hour (if experienced)

**Cost:** $200-400 upfront + ~$10/month electricity

**Trade-offs:**
- More complex setup and maintenance
- Home uptime limitations
- Requires networking knowledge
- Remote access setup complexity

---

### 3. Cost-Effective for Personal/Family Use

**Recommendation: Hetzner VPS (if in EU/US East) or Synology NAS (if already owned)**

**Hetzner Cloud VPS:**
- **Cost**: €4.51/month (~$5.50 USD)
- **Specs**: 2 vCPU, 4GB RAM, 80GB SSD
- **Best value** cloud option
- 99.9% uptime
- German datacenter (GDPR compliant)

**3-Year Cost**: ~$200-250

**Synology NAS (If Already Owned):**
- **Initial**: $40-80 (RAM upgrade)
- **Ongoing**: ~$10/month electricity + domain
- **3-Year Cost**: $400-500
- **Advantage**: Multi-purpose device (storage, backups, media)

**Best Choice:**
- **Don't own NAS**: Hetzner VPS ($200-250 over 3 years)
- **Already own compatible NAS**: Synology ($400-500 over 3 years, but serves multiple purposes)

---

### 4. Best Balance: Security, Reliability, Ease of Use

**Recommendation: Cloud VPS + Tailscale for Admin Access**

**Setup:**
1. Deploy Authentik on cloud VPS (DigitalOcean, Linode, Vultr)
2. Use Cloudflare Tunnel or standard HTTPS for public access
3. Install Tailscale for secure administrative access

**Why This Works:**
- **Reliability**: 99.99% uptime from cloud provider
- **Security**: Tailscale for admin, public HTTPS for users
- **Ease of Use**: 1-Click deployment, automatic SSL
- **Balance**: Professional infrastructure + enhanced security

**Configuration:**
- Public users: Access via `https://auth.yourdomain.com` (Let's Encrypt SSL)
- Administrators: Access via Tailscale VPN for admin panel

**Cost:** $24/month VPS + $0-6/month Tailscale = $24-30/month

**Setup Time:** 1 hour

**Best For:** Small teams, family authentication, homelab enthusiasts who want reliability

---

## Final Recommendations Summary

### Quick Decision Matrix

**Choose Local Linux Server if:**
- You value privacy and data ownership above all
- You have spare hardware or are willing to purchase ($100-400)
- You're comfortable with Linux and Docker
- You want to learn and experiment
- Long-term cost savings matter (3+ years)
- You have stable home internet and power

**Choose Cloud VPS if:**
- You want the simplest setup and highest reliability
- You don't have spare hardware
- Maximum uptime is critical
- You access from multiple geographic locations
- You're okay with monthly costs ($18-24/month)
- You prefer professional infrastructure

**Choose Synology NAS if:**
- You already own a compatible Synology NAS
- You need multi-purpose device (storage + apps)
- You value data privacy and on-premises control
- You're willing to invest time in setup
- You want RAID protection for reliability
- You're comfortable with Synology's ecosystem

### The Balanced Recommendation

For most home users, we recommend:

**Year 1:** Start with a **Cloud VPS** (DigitalOcean or Hetzner)
- Learn Authentik with minimal upfront investment
- Evaluate your needs and usage patterns
- Determine if local hosting makes sense
- Cost: $220-290 for year 1

**Year 2+:** Migrate to **Local Linux Server** or **Synology NAS** (if you own one)
- By now you understand Authentik and your requirements
- Migrate if uptime is acceptable and you want long-term cost savings
- Or stay on VPS if reliability and simplicity outweigh cost

**Why This Approach:**
1. Low barrier to entry (no hardware purchase)
2. Learn before committing to infrastructure
3. Easy to migrate (backup/restore PostgreSQL)
4. Flexibility to choose based on actual experience

---

## Migration Paths

### Cloud VPS → Local Server

**Process:**
1. Set up local server with Docker
2. Backup VPS PostgreSQL database: `pg_dump`
3. Download `.env` and configuration files
4. Install Authentik on local server
5. Restore PostgreSQL backup
6. Test locally before switching
7. Update DNS or reconfigure remote access (Tailscale/Cloudflare Tunnel)
8. Cancel VPS subscription

**Downtime:** 15-30 minutes (with preparation)

### Local Server → Cloud VPS

**Process:**
1. Create cloud VPS instance
2. Install Authentik
3. Backup local PostgreSQL database
4. Upload backup to VPS
5. Restore database on VPS
6. Update DNS records
7. Test and switch over

**Downtime:** 10-20 minutes

### Synology NAS ↔ Other Platforms

**Same process as above** - Authentik data is portable via PostgreSQL backup/restore.

---

## Conclusion

Authentik is a powerful, flexible identity provider suitable for home use on multiple platforms. Your choice depends on:

- **Budget**: Upfront vs. ongoing costs
- **Technical Skill**: Comfort with Linux, Docker, networking
- **Privacy Concerns**: On-premises vs. cloud
- **Reliability Needs**: Home uptime vs. cloud SLA
- **Existing Infrastructure**: Already own NAS or server?

**Our Top Recommendation for Most Users:**
Start with a **Cloud VPS** (DigitalOcean or Hetzner) for ease and reliability, then migrate to **local infrastructure** (Linux server or Synology NAS) if long-term cost savings and privacy matter more than convenience.

For users who already own a compatible Synology NAS, leveraging that existing hardware is often the most cost-effective approach.

---

## Additional Resources

### Official Documentation
- [Authentik Docker Compose Installation](https://docs.goauthentik.io/install-config/install/docker-compose/)
- [Authentik Security Hardening Guide](https://docs.goauthentik.io/docs/security/security-hardening)
- [Authentik Upgrade Guide](https://docs.goauthentik.io/install-config/upgrade)
- [Authentik Troubleshooting](https://docs.goauthentik.io/troubleshooting/)

### Platform-Specific Guides
- [Authentik on Synology DSM](https://chochol.io/en/software/authentik-single-sign-on-configuration-for-synology-dsm/)
- [Authentik Docker Compose Guide with Traefik 2025](https://www.simplehomelab.com/authentik-docker-compose-guide-2025/)
- [DigitalOcean Authentik 1-Click App](https://marketplace.digitalocean.com/apps/authentik)
- [Synology Container Manager Guide](https://www.wundertech.net/container-manager-on-a-synology-nas/)

### Security & Remote Access
- [Tailscale Custom OIDC with Authentik](https://blog.antsu.net/custom-tailscale-oidc-provider-with-authentik/)
- [Cloudflare Tunnel Documentation](https://developers.cloudflare.com/cloudflare-one/connections/connect-apps/)
- [Caddy Reverse Proxy for Authentik](https://hautzenberger.at/posts/blog/2025-03-16_run_authentik_behind_caddy_reverse_proxy/)

### Community & Support
- [Authentik GitHub Repository](https://github.com/goauthentik/authentik)
- [Authentik Discord Community](https://discord.gg/jg33eMhnj6)
- [r/selfhosted Subreddit](https://reddit.com/r/selfhosted)

---

## Sources

- [Authentik Docker Compose Installation Guide](https://docs.goauthentik.io/install-config/install/docker-compose/)
- [Authentik Single Sign-On Configuration for Synology DSM](https://chochol.io/en/software/authentik-single-sign-on-configuration-for-synology-dsm/)
- [Ultimate Authentik Docker Compose Guide with Traefik 2025 | SimpleHomelab](https://www.simplehomelab.com/authentik-docker-compose-guide-2025/)
- [Integrate with Synology DSM (DiskStation Manager) | Authentik](https://integrations.goauthentik.io/infrastructure/synology-dsm/)
- [How to Use Docker & Container Manager on a Synology NAS](https://www.wundertech.net/container-manager-on-a-synology-nas/)
- [DigitalOcean Authentik Marketplace](https://marketplace.digitalocean.com/apps/authentik)
- [Authentik Installation Guide | Elest.io](https://elest.io/open-source/authentik/resources/installation-guide)
- [Installing Authentik for Authentication and Single-Sign-On | OERu Technology Blog](https://tech.oeru.org/installing-authentik-authentication-and-single-sign)
- [Resource Consumption Discussion | Authentik GitHub](https://github.com/goauthentik/authentik/discussions/9569)
- [Authentik Reverse-proxy Documentation](https://docs.goauthentik.io/install-config/reverse-proxy/)
- [How to Run Authentik Behind a Caddy Reverse Proxy](https://hautzenberger.at/posts/blog/2025-03-16_run_authentik_behind_caddy_reverse_proxy/)
- [Questions for Backup and Restore of Authentik | GitHub](https://github.com/goauthentik/authentik/issues/5672)
- [Authentik Backup Procedure Discussion](https://github.com/goauthentik/authentik/discussions/8077)
- [Deploy Production-Ready Authentik SSO on Ubuntu 24.04 VPS](https://onidel.com/deploy-authentik-sso-docker-ubuntu/)
- [UDMS Part 2: NAS, Mini PC, or VPS (FREE!). Which one?](https://www.simplehomelab.com/udms-02-hardware-nas-minipc-vps/)
- [Synology vs Nextcloud - Which Is Better For A Home Server?](https://kevquirk.com/blog/synology-vs-nextcloud-which-is-better-for-a-home-server/)
- [Cloudflare Tunnel vs. ngrok vs. Tailscale](https://dev.to/mechcloud_academy/cloudflare-tunnel-vs-ngrok-vs-tailscale-choosing-the-right-secure-tunneling-solution-4inm)
- [Replacing Cloudflare Tunnel with Tailscale on a VPS](https://mariusserbanica.co.uk/2024/10/27/replacing-cloudflare-tunnel-with-tailscale-on-a-vps/)
- [2025 VPS Battle: DigitalOcean vs Linode vs Vultr vs SSD Nodes](https://www.ssdnodes.com/blog/digitalocean-vs-linode-vs-vultr/)
- [Vultr vs. DigitalOcean - Pricing and Features Comparison 2025](https://www.mamboserver.com/hosting/vultr-vs-digitalocean/)
- [VPS Showdown – March 2025 – DigitalOcean vs. Linode vs. Vultr](https://joshtronic.com/2025/03/02/vps-showdown-march-2025-digitalocean-vs-linode-vs-upcloud-vs-vultr/)
- [Authentik Upgrade Documentation](https://docs.goauthentik.io/install-config/upgrade)
- [Upgrade PostgreSQL on Docker Compose | Authentik](https://docs.goauthentik.io/troubleshooting/postgres/upgrade_docker/)

---

*This document was created on November 27, 2025. Cloud pricing and features may change. Always verify current pricing and capabilities before making decisions.*
