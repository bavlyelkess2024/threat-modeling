# 2. STRIDE Threat Model

STRIDE classifies threats into six categories:

| Letter | Threat | Property violated |
|--------|--------|-------------------|
| S | Spoofing | Authentication |
| T | Tampering | Integrity |
| R | Repudiation | Non-repudiation |
| I | Information Disclosure | Confidentiality |
| D | Denial of Service | Availability |
| E | Elevation of Privilege | Authorization |

**Risk rating:** Likelihood (1-3) x Impact (1-3). Score 1-2 = Low, 3-4 = Medium, 6-9 = High.

## 2.1 Threat Register

| ID | STRIDE | Component | Threat scenario | L | I | Risk | Mitigation |
|----|--------|-----------|-----------------|---|---|------|------------|
| T01 | S | C7 Identity | Credential stuffing using leaked passwords from other breaches | 3 | 3 | **High (9)** | MFA, rate limiting, breached-password check, bot protection on login |
| T02 | S | C4 Admin | Phishing of an admin to steal session or password | 3 | 3 | **High (9)** | Phishing-resistant MFA (FIDO2), short session lifetime, ZTNA access only |
| T03 | S | C8 Payment | Forged payment webhook marks an order as paid | 2 | 3 | **High (6)** | Verify webhook signature, confirm status with provider API, idempotency keys |
| T04 | T | C3 App | SQL injection or parameter tampering changes order prices | 2 | 3 | **High (6)** | Parameterized queries, server-side price calculation, input validation, WAF rules |
| T05 | T | C9 CI/CD | Malicious dependency or compromised pipeline injects code into the build | 2 | 3 | **High (6)** | Pin dependencies, dependency scanning, signed images, protected branches, OIDC instead of long-lived keys |
| T06 | T | C6 S3 | Attacker with write access replaces product images or backups | 2 | 2 | Medium (4) | Bucket policies, versioning, Object Lock on backups |
| T07 | R | C4 Admin | Admin denies issuing a refund or changing a price | 2 | 2 | Medium (4) | Immutable audit logs (CloudTrail, app audit table), individual accounts, no shared logins |
| T08 | R | C3 App | Customer disputes an order they placed | 2 | 1 | Low (2) | Order confirmation emails, timestamped transaction logs |
| T09 | I | C5 DB | Database exposed or dumped through misconfiguration or injection | 2 | 3 | **High (6)** | Private subnet, security groups, encryption at rest (KMS), field-level encryption for sensitive data |
| T10 | I | C3 App | Verbose error messages or logs leak stack traces and secrets | 3 | 2 | **High (6)** | Generic error pages, log scrubbing, secrets in AWS Secrets Manager |
| T11 | I | C6 S3 | Public S3 bucket exposes invoices | 2 | 3 | **High (6)** | Block Public Access at account level, AWS Config rule, access reviews |
| T12 | D | C1/C2 | Volumetric or application-layer DDoS takes the store offline | 3 | 2 | **High (6)** | CloudFront, AWS Shield, WAF rate-based rules, autoscaling |
| T13 | D | C3 App | Expensive search queries exhaust CPU or DB connections | 2 | 2 | Medium (4) | Query timeouts, pagination limits, connection pooling, caching |
| T14 | E | C4 Admin | Broken access control lets a support agent reach admin functions | 2 | 3 | **High (6)** | Role-based access control, deny by default, server-side authorization checks |
| T15 | E | C3 Container | Container escape or over-privileged IAM task role | 1 | 3 | Medium (3) | Least-privilege IAM roles, non-root containers, read-only filesystem, image scanning |

## 2.2 Risk Summary

| Rating | Count | Threat IDs |
|--------|-------|------------|
| High | 10 | T01, T02, T03, T04, T05, T09, T10, T11, T12, T14 |
| Medium | 4 | T06, T07, T13, T15 |
| Low | 1 | T08 |

Total: 15 threats. Recalculate if you edit any score.

## 2.3 Priority Remediation Order

1. Enforce MFA for every account, with FIDO2 for admins (T01, T02)
2. Lock down data stores: private DB, Block Public Access, encryption (T09, T11)
3. Harden the application layer: parameterized queries, authorization checks, webhook verification (T03, T04, T14)
4. Secure the pipeline: dependency scanning, signed images, OIDC (T05)
5. Resilience and monitoring: DDoS protection, audit logging, alerting (T07, T12)

## 2.4 Assumptions and Limits

- This model covers the design level only. It does not replace a penetration test.
- Likelihood scores are estimates based on common attack patterns, not measured data.
- The model should be reviewed whenever the architecture changes.
