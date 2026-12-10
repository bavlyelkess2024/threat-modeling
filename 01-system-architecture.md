# 1. System Architecture

## 1.1 System Description

CloudMart is an online store where customers browse products, place orders and pay by card. Staff use a separate admin portal to manage products, orders and customer support. The platform runs on AWS.

**Assets worth protecting**

- Customer personal data (names, addresses, emails, order history)
- Payment transactions (card data is handled by a third-party payment provider, never stored by CloudMart)
- Admin and employee credentials
- Application source code and CI/CD pipeline
- Availability of the storefront

## 1.2 Components

| # | Component | Technology | Purpose |
|---|-----------|-----------|---------|
| C1 | CDN and WAF | CloudFront + AWS WAF | Entry point, filters malicious traffic |
| C2 | Load balancer | Application Load Balancer | Distributes traffic to app containers |
| C3 | Web/API application | ECS Fargate containers | Business logic |
| C4 | Admin portal | Separate ECS service | Staff operations |
| C5 | Database | RDS PostgreSQL (private subnet) | Orders and customer data |
| C6 | Object storage | S3 | Product images, invoices, backups |
| C7 | Identity provider | Amazon Cognito / corporate IdP | Authentication for customers and staff |
| C8 | Payment provider | External (hosted payment page) | Card processing |
| C9 | CI/CD | GitHub Actions + ECR | Build and deploy |
| C10 | Logging | CloudTrail, CloudWatch, GuardDuty | Audit and detection |

## 1.3 Architecture Diagram

```mermaid
flowchart LR
    U[Customer] -->|HTTPS| CF[CloudFront + WAF]
    S[Staff] -->|HTTPS + MFA via VPN/ZTNA| ADM[Admin Portal]
    CF --> ALB[Load Balancer]
    ALB --> APP[Web/API Containers]
    APP --> DB[(RDS PostgreSQL)]
    APP --> S3[(S3 Bucket)]
    APP --> IDP[Identity Provider]
    APP -->|redirect/webhook| PAY[Payment Provider]
    ADM --> DB
    DEV[Developer] --> GH[GitHub Actions]
    GH --> ECR[Container Registry]
    ECR --> APP
    APP -.logs.-> LOG[CloudTrail / CloudWatch / GuardDuty]
```

## 1.4 Trust Boundaries

| Boundary | Between | Why it matters |
|----------|---------|----------------|
| TB1 | Internet and CloudFront/WAF | All external input is untrusted |
| TB2 | Public subnet and private subnet | Database is never reachable from the internet |
| TB3 | Application and third-party payment provider | Data leaves our control |
| TB4 | Staff network and admin portal | Highest-privilege functions |
| TB5 | Developer workstation and CI/CD | Supply-chain entry point |

## 1.5 Key Data Flows

1. **Customer login:** browser, CloudFront, ALB, app, identity provider (token issued)
2. **Checkout:** app redirects customer to the payment provider; provider sends a signed webhook back to the app
3. **Admin action:** staff member, ZTNA gateway, admin portal, database
4. **Deployment:** developer commit, GitHub Actions, ECR, ECS rolling update
