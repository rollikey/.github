# Security Policy

## Supported Versions

Security updates ship on the latest release line of `@rollikey/sdk` and `@rollikey/mcp`.

| Version | Supported |
| ------- | --------- |
| 0.2.4   | Yes       |
| < 0.2.4 | No        |

## Credential Custody & Least-Privilege Deployment Models

Rollikey never requires unrestricted master admin credentials in any deployment mode:

- **Scoped Keys by Default:** Verify Day-1 blast-radius and rollback drills in Stripe Test Mode (`sk_test_`), then transition to live traffic using a **Stripe Restricted Key (`rk_live_`)** scoped strictly to PaymentIntents/Charges and Refunds alongside a **table-scoped PostgreSQL role** limited to agent-mutated tables.
- **Managed Single-Tenant Private Cloud (`<company>.rollikey.com`):** Each customer runs in a dedicated single-tenant container behind Cloudflare Zero Trust email PIN / JWT authentication. Connector keys encrypt at rest (`AES-256-GCM`), remain write-only masked after entry, and are stripped from diagnostic logs.
- **Zero-Custody Enterprise VPC (`AWS / GCP / Azure`):** Organizations whose security or pre-SOC 2 policies prohibit external vendor key custody can deploy the full Rollikey Console, approval gate, and SHA-256 audit ledger inside their own cloud VPC behind Okta, Entra ID, or SAML SSO (`https://apply.rollikey.com/enterprise`).

## Reporting a Vulnerability

Do not report undisclosed vulnerabilities in public GitHub issues or pull requests. Report privately via:

1. **GitHub Private Vulnerability Reporting:** https://github.com/rollikey/rollikey/security/advisories/new
2. **Contact Form:** https://apply.rollikey.com/contact

Initial acknowledgment within 48 hours and triage status within 5 business days.
