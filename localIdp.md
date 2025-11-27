# Local Identity Provider Solutions for Synology/Linux

This document provides an overview of recommended identity provider (IdP) solutions that can be self-hosted on Synology NAS or Linux systems.

## Top Recommended Solutions

### 1. Keycloak
**Best for: Enterprise-grade features, comprehensive protocol support**

- Open-source identity and access management solution
- Supports SAML 2.0, OpenID Connect (OIDC), and OAuth 2.0
- Active Directory/LDAP integration
- Docker-ready with easy deployment
- Web-based administration console
- Strong community and enterprise support

**Deployment:** Docker, Kubernetes, bare metal
**Synology Compatible:** Yes (via Docker)

### 2. Authentik
**Best for: Modern UI, easy setup, Synology integration**

- Open-source IdP written in Python
- Supports OpenID Connect, SAML, OAuth 2.0
- Native Synology DSM integration (DSM 7.0+)
- Docker Compose and Kubernetes examples provided
- Setup time: ~10 minutes with Docker
- Clean, modern web interface
- Self-hosted or enterprise plan available

**Deployment:** Docker, Kubernetes
**Synology Compatible:** Yes (native DSM support)
**Resources:** [Authentik SSO for Synology](https://chochol.io/en/software/authentik-single-sign-on-configuration-for-synology-dsm/)

### 3. Authelia
**Best for: Lightweight SSO, modern authentication features**

- Free, open-source SSO solution
- Stylish login interface
- One-time password (OTP) support
- Push notifications
- Multi-factor authentication
- Designed for enterprise use

**Deployment:** Docker
**Synology Compatible:** Yes (via Docker)

## Other Open Source Options

### 4. Ory Hydra
- OpenID Certified™ OAuth 2.1 and OpenID Connect provider
- Headless API architecture
- Internet-scale design
- Trusted by OpenAI and other major companies
- Written in Go for performance

**Deployment:** Docker, self-hosted, or Ory Network
**Synology Compatible:** Yes (via Docker)
**GitHub:** [ory/hydra](https://github.com/ory/hydra)

### 5. Gluu
- Community Edition is free and open-source
- Supports SAML 2.0, OAuth 2.0, SCIM, LDAP, and Radius
- Enterprise-focused features
- Comprehensive IAM solution

**Deployment:** Docker, Kubernetes
**Synology Compatible:** Yes (via Docker)

### 6. Casdoor
- UI-first IAM and SSO platform
- Supports OAuth 2.0, OIDC, SAML, CAS, LDAP, and SCIM
- Web-based management interface
- Modern architecture

**Deployment:** Docker
**Synology Compatible:** Yes (via Docker)

### 7. LemonLDAP::NG
- Web-based Single Sign-On and access management
- Comprehensive session management
- Multiple authentication backends: LDAP, Active Directory, SAML, Facebook, Twitter, LinkedIn, OpenID Connect
- Mature, stable solution

**Deployment:** Docker, Linux packages
**Synology Compatible:** Yes (via Docker)

## Commercial/Cloud-Hybrid Solutions

### 8. Synology C2 Identity
**Best for: Native Synology integration**

- Official Synology solution
- Acts as both IdP and syncs with Windows Active Directory
- Edge servers for local authentication
- Offline authentication support
- Seamless integration with Synology ecosystem

**Deployment:** Synology cloud service with local edge servers
**Synology Compatible:** Native
**Website:** [C2 Identity](https://c2.synology.com/identity)

### 9. FusionAuth
- Self-hosted authentication platform
- Supports multiple platforms: Kubernetes, ARM, GCP, AWS, Azure, RedHat Linux, Ubuntu, Windows
- Free community edition available
- Enterprise features available

**Deployment:** Multi-platform
**Synology Compatible:** Yes
**Website:** [FusionAuth](https://fusionauth.io/platform/self-hosting)

## Integration & Proxy Solutions

### 10. Pomerium
**Best for: Securing apps without built-in authentication**

- Identity-aware access proxy
- Secures self-hosted apps lacking authentication
- Works with your choice of IdP
- Multi-factor authentication support
- No VPN required for remote access
- Protects Docker and Synology web applications

**Deployment:** Docker
**Synology Compatible:** Yes
**Docs:** [Pomerium Synology Guide](https://www.pomerium.com/docs/guides/synology)

### 11. Tailscale
**Best for: Secure remote access**

- VPN-alternative with IdP integration
- Secure access without opening firewall ports
- Works with various identity providers
- Zero-trust network access

**Deployment:** Agent-based
**Synology Compatible:** Yes (native package)

## Development/Testing Tools

### SimpleSAMLphp (Docker)
- Dockerized SAML 2.0 IdP for development and testing
- Plug-and-play setup
- Not recommended for production

**GitHub:** [docker-simplesamlphp](https://github.com/kenchan0130/docker-simplesamlphp)

## Key Considerations for Synology

1. **Docker Support Required:** Most solutions require Docker, which is available on Synology NAS models like DS918+, DS920+, and newer
2. **DSM 7.0+ SSO Support:** Synology DSM 7.0+ supports OpenID Connect natively
3. **DSM 7.2 Protocols:** OpenID Connect, SAML, CAS, and Synology proprietary SSO
4. **Resource Requirements:** Consider your NAS's CPU and RAM when choosing a solution

## Recommended Setup Paths

### For Homelab/Personal Use:
- **Authentik** - Best balance of features and ease of setup
- **Authelia** - Lightweight, modern authentication

### For Enterprise/Complex Environments:
- **Keycloak** - Industry standard, comprehensive features
- **Synology C2 Identity** - If heavily invested in Synology ecosystem

### For Developers:
- **Ory Hydra** - Modern, API-first approach
- **SimpleSAMLphp** - Quick testing and development

## Tailscale Integration Guide

### Officially Validated IdPs for Tailscale

Tailscale has specifically validated these **free and open-source** self-hosted identity providers for custom OIDC integration:

1. **Authentik** ✓ - [Integration Guide](https://blog.antsu.net/custom-tailscale-oidc-provider-with-authentik/)
2. **Keycloak** ✓ - [Configuration Guide](https://gist.github.com/cdxker/160f5cd730fcd6818dbf32c954b5577c)
3. **Dex** ✓
4. **Ory** (self-hosted) ✓
5. **GitLab** (self-managed) ✓
6. **ZITADEL** (open source) ✓

### Tailscale's Official Recommendations

When hosting your own IdP for Tailscale, **Tailscale specifically recommends:**
- **Keycloak**
- **Dex**
- **Ory**

### Best Choice for Synology + Tailscale

**Recommended: Authentik**

Why Authentik is ideal for Synology + Tailscale:
- Native Synology DSM 7.0+ support
- Proven Tailscale integration with step-by-step guides
- Easy Docker deployment on Synology NAS
- Modern UI and straightforward configuration
- 10-minute setup time
- Built-in certificate generation for OIDC signing

**Alternative: Keycloak** (if you need enterprise features or have existing experience)

### Technical Requirements for Tailscale Integration

To integrate any custom OIDC provider with Tailscale, you must configure:

1. **WebFinger Endpoint**
   - Must be publicly accessible at: `https://yourdomain.com/.well-known/webfinger`
   - Must respond to queries like: `?resource=acct:user@yourdomain.com`
   - Must return JRD pointing to your OIDC issuer URL

2. **OIDC Discovery Endpoint**
   - Must be accessible at: `https://yourdomain.com/.well-known/openid-configuration`
   - Issuer URL must exactly match between WebFinger and OIDC configuration

3. **Public Internet Access**
   - Your IdP must be publicly accessible (not just on local network)
   - IP block listing may interfere with authentication

4. **Required OIDC Scopes**
   - `openid` (required)
   - `profile` (required)
   - `email` (required)

5. **Signature Support**
   - ES256 or RSA signatures
   - Minimum RSA key size: 2048 bits

6. **PKCE Not Supported**
   - Tailscale does NOT support Proof Key for Code Exchange
   - Disable PKCE if enabled by default in your IdP

### Tailscale Plan Requirements

- **Free Plan:** Any custom OIDC provider for up to **3 users**
- **Starter Plan:** Free/self-hosted providers (unlimited users)
- **Premium/Enterprise:** Advanced providers with additional features

### Limitations

- User and group provisioning is NOT supported for custom OIDC providers
- You must use a custom domain (e.g., `@yourdomain.com`)
- Generic email providers (e.g., `@gmail.com`) cannot be migrated to custom OIDC

### Getting Started with Custom OIDC

**New Users:**
- Set up custom OIDC at: [login.tailscale.com/start/oidc](https://login.tailscale.com/start/oidc)

**Existing Tailscale Users:**
- Contact Tailscale support to migrate your tailnet to custom OIDC
- Migration requires WebFinger endpoint to be configured first
- Only custom domain accounts can be migrated

### Authentik Setup for Tailscale

1. **Generate Certificate** (System > Certificates)
   - Common Name: "Tailscale"
   - Set validity period as desired

2. **Create OAuth Provider**
   - Configure OIDC provider in Authentik
   - Add required scopes: `openid`, `profile`, `email`
   - Disable PKCE

3. **Configure WebFinger**
   - Set up WebFinger endpoint at your domain
   - Point to Authentik's OIDC issuer URL

4. **Test Integration**
   - Verify WebFinger response
   - Test OIDC discovery endpoint
   - Complete Tailscale setup wizard

### Keycloak Setup for Tailscale

1. **Create Realm** (or use existing)
   - Configure OIDC client for Tailscale
   - Set redirect URIs for Tailscale callbacks

2. **Configure WebFinger**
   - Deploy WebFinger endpoint at your domain root
   - Response must include: `{"links": [{"rel": "http://openid.net/specs/connect/1.0/issuer", "href": "https://your-keycloak-url/realms/your-realm"}]}`

3. **Client Settings**
   - Disable PKCE if enabled
   - Ensure ES256 or RSA signature support
   - Add required scopes

### Additional Tailscale Features (2025)

**tsidp - Tailscale's Lightweight IdP:**
- GitHub: [tailscale/tsidp](https://github.com/tailscale/tsidp)
- Simple OIDC/OAuth IdP for your tailnet
- Good for testing, but Tailscale still recommends Keycloak/Authentik for production

**Multiple Tailnets:**
- Create multiple tailnets under one IdP
- Perfect for separating testing, development, and production
- All managed from single identity provider

**Workload Identity Federation:**
- Replace static API keys with short-lived OIDC tokens
- Integrates with GitHub Actions, GitLab CI/CD, Azure, GCP, CircleCI, etc.
- Uses cloud provider identity systems

### Tailscale Integration Summary

| Feature | Authentik | Keycloak | Dex | Ory |
|---------|-----------|----------|-----|-----|
| Tailscale Validated | ✓ | ✓ | ✓ | ✓ |
| Setup Guide Available | ✓ | ✓ | - | - |
| Synology Compatible | ✓ | ✓ | ✓ | ✓ |
| Easy Setup (1-10 scale) | 9 | 7 | 6 | 6 |
| Enterprise Features | Medium | High | Low | Medium |
| Community Support | High | Very High | Medium | High |

## Protocol Support Summary

| Solution | SAML | OAuth 2.0 | OIDC | LDAP | AD |
|----------|------|-----------|------|------|-----|
| Keycloak | ✓ | ✓ | ✓ | ✓ | ✓ |
| Authentik | ✓ | ✓ | ✓ | ✓ | ✓ |
| Authelia | ✓ | ✓ | ✓ | ✓ | Limited |
| Ory Hydra | - | ✓ | ✓ | - | - |
| Gluu | ✓ | ✓ | ✓ | ✓ | ✓ |
| Casdoor | ✓ | ✓ | ✓ | ✓ | Limited |
| LemonLDAP | ✓ | ✓ | ✓ | ✓ | ✓ |

## Sources

### General IdP Resources
- [Authentik: Single Sign-On Configuration for Synology DSM](https://chochol.io/en/software/authentik-single-sign-on-configuration-for-synology-dsm/)
- [Synology | Pomerium](https://www.pomerium.com/docs/guides/synology)
- [C2 Identity](https://c2.synology.com/identity)
- [Self-Host Your Identity Provider with authentik | Viget](https://www.viget.com/articles/authentik-self-host-your-identity-provider/)
- [Top 5 Open Source Identity and Access Management (IAM) providers 2025](https://logto.medium.com/top-5-open-source-identity-and-access-management-iam-providers-2025-ef2428c01c6e)
- [10+ Open-source Single-Sign On (SSO) and IAM Solutions](https://medevel.com/10-os-sso/)
- [List of major open source SAML implementations | SSOReady](https://ssoready.com/blog/guides/open-source-saml-implementations/)
- [FusionAuth Self-Hosting](https://fusionauth.io/platform/self-hosting)
- [Ory Hydra GitHub](https://github.com/ory/hydra)
- [OpenID / Identity provider for self-hosting - Software Recommendations](https://softwarerecs.stackexchange.com/questions/21105/openid-identity-provider-for-self-hosting)

### Tailscale Integration Resources
- [Custom OIDC providers · Tailscale Docs](https://tailscale.com/kb/1240/sso-custom-oidc)
- [Log into Tailscale with any OIDC-enabled identity provider](https://tailscale.com/blog/custom-oidc-enterprise)
- [Supported SSO identity providers · Tailscale Docs](https://tailscale.com/kb/1013/sso-providers)
- [Using Authentik as an Identity Provider for Tailscale](https://blog.antsu.net/custom-tailscale-oidc-provider-with-authentik/)
- [How to configure Tailscale with Keycloak OIDC](https://gist.github.com/cdxker/160f5cd730fcd6818dbf32c954b5577c)
- [Custom OIDC is generally available](https://tailscale.com/blog/custom-oidc-ga)
- [Enhance Security with Tailscale and Custom OIDC Support](https://tailscale.com/blog/custom-oidc)
- [Tailscale tsidp GitHub](https://github.com/tailscale/tsidp)
- [Workload identity federation: better infra and CI/CD auth with Tailscale](https://tailscale.com/blog/workload-identity-beta)
- [Multiple tailnets alpha: separate tailnets with a single identity provider](https://tailscale.com/blog/multiple-tailnets-alpha)

---

*Last Updated: 2025-11-27*
