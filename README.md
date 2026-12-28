# IAM Lab #5: Enterprise SAML 2.0 Single Sign-On (SSO) Integration

## Overview
This Identity and Access Management (IAM) lab demonstrates **Enterprise SAML 2.0 Single Sign-On (SSO) federation** modeled after **Microsoft SC-300 (*Implement and monitor the integration of enterprise apps for SSO*)**. In this lab, Auth0 acts as the centralized **Identity Provider (IdP)** authenticating corporate users into a downstream SaaS **Service Provider (SP)** (`Salesforce`) using signed XML SAML assertions.

## SAML 2.0 Federation Trust Architecture

| SAML Parameter | Lab Configuration Value | Security & Protocol Function |
| :--- | :--- | :--- |
| **Identity Provider (IdP) Issuer** | `urn:https://auth0.com` | Uniquely identifies the trusted IdP issuing the SAML assertion |
| **IdP Login URL (SSO Endpoint)** | `https://auth0.com` | Endpoint where the Service Provider redirects users for centralized authentication |
| **Service Provider Entity ID** | `https://salesforce.com` | Audience restriction URI ensuring the SAML token can only be consumed by Salesforce |
| **X.509 Signing Certificate** | *IdP Public Signing Certificate* | Cryptographically verifies assertion integrity and prevents token forgery |

## Lab Verification Screenshot

### Enterprise SAML 2.0 Federation Metadata (`Salesforce SSO Integration`)
![Enterprise SAML SSO Integration](01-enterprise-saml-sso-integration.png)

## Key SC-300 & IAM Takeaways
- **SAML 2.0 vs. OIDC:** SAML 2.0 relies on XML assertions and X.509 signing certificates for enterprise SaaS federation, whereas OpenID Connect (OIDC) uses JSON Web Tokens (JWT) over OAuth 2.0.
- **Certificate Lifecycle Governance:** Monitoring X.509 SAML signing certificate expiration dates is a critical IAM operational task—an expired certificate immediately breaks SSO logins across the entire organization.
