# 4. Incident Response Plan

## 4.1 Purpose and Scope

This plan defines how CloudMart detects, handles and learns from high-risk security incidents. It focuses on two scenarios: **active ransomware** and **database breach**. It follows the NIST SP 800-61 lifecycle, condensed into four stages.

```mermaid
flowchart LR
    A[1. Preparation] --> B[2. Detection and Analysis]
    B --> C[3. Containment, Eradication and Recovery]
    C --> D[4. Post-Incident Activity]
    D -.lessons learned.-> A
```

## 4.2 Roles and Responsibilities

| Role | Responsibility |
|------|----------------|
| Incident Commander (IC) | Owns the response, makes decisions, coordinates all teams |
| Security Analyst | Investigates alerts, collects evidence, performs triage |
| Cloud/Infrastructure Engineer | Executes containment and recovery on AWS |
| Application Owner | Advises on business impact and application behavior |
| Legal and Compliance | Assesses regulatory and notification duties |
| Communications Lead | Handles internal updates and customer or public statements |

## 4.3 Severity Levels

| Level | Definition | Example | Response target |
|-------|------------|---------|-----------------|
| SEV-1 Critical | Confirmed data loss, active ransomware, or full outage | Encrypted production servers, customer data exfiltrated | Immediate, IC engaged within 15 minutes |
| SEV-2 High | Likely compromise or major risk, limited impact so far | Admin account compromise, suspicious DB export | Within 1 hour |
| SEV-3 Medium | Contained or low-impact event | Malware on one non-critical workstation | Within 4 hours |
| SEV-4 Low | Policy violation or false positive | Blocked phishing email | Next business day |

## 4.4 Stage 1: Preparation

Work done before any incident happens.

- Maintain this plan and an up-to-date contact list (on-call, legal, cloud provider support, cyber insurer).
- Keep an asset inventory and data-flow map (see file 01).
- Enable logging: CloudTrail, VPC Flow Logs, CloudWatch, GuardDuty, application audit logs, with a retention period of at least 12 months.
- Take **immutable backups** (S3 Object Lock, cross-account copies) and test restoration every quarter.
- Prepare tooling: forensic account, isolated analysis environment, pre-approved IAM roles for responders.
- Train staff on phishing and reporting. Run a tabletop exercise at least twice a year.
- Pre-write communication templates for customers, regulators and staff.

## 4.5 Stage 2: Detection and Analysis

**Sources of detection:** GuardDuty findings, WAF and CloudWatch alarms, EDR alerts, user reports, third-party notices.

**Steps**

1. Log the alert and assign a severity using the table above.
2. Validate: is it a true positive? Check related logs and affected assets.
3. Scope: which systems, accounts and data are involved? What is the earliest known malicious activity?
4. Preserve evidence: snapshot affected volumes, export relevant logs, record timestamps and actions taken. Maintain a chain of custody.
5. Declare an incident, appoint the IC, open a dedicated communication channel and start a timeline log.

**Indicators to look for**

| Scenario | Typical indicators |
|----------|--------------------|
| Ransomware | Mass file renaming or encryption, ransom note files, disabled backups or security tools, unusual admin logins, spike in disk activity |
| Database breach | Large or unusual queries and exports, access from unknown IPs, new DB users, data transfer to unfamiliar destinations, SQL injection patterns in WAF logs |

## 4.6 Stage 3: Containment, Eradication and Recovery

### Containment
- **Short term:** isolate affected hosts by swapping their security group to a quarantine group (no inbound or outbound). Do not power off systems before capturing memory and disk evidence where feasible.
- Disable or rotate compromised credentials and revoke active sessions and access keys.
- Block malicious IPs and domains at WAF and security groups.
- **Long term:** apply temporary controls such as stricter network rules while the root cause is fixed.

### Eradication
- Identify the root cause (phishing, exposed credential, vulnerable dependency, misconfiguration).
- Remove malware, persistence mechanisms and unauthorized accounts or IAM roles.
- Patch the vulnerability and rebuild affected systems from known-good images rather than cleaning in place.

### Recovery
- Restore data from the last clean immutable backup. Verify integrity before reconnecting.
- Bring systems back in stages, with heightened monitoring.
- Confirm normal operation and watch for re-infection for at least 14 days.

## 4.7 Playbook A: Active Ransomware

| Step | Action | Owner |
|------|--------|-------|
| 1 | Declare SEV-1 and activate the IC | Security Analyst |
| 2 | Isolate affected instances and disable network paths to shared storage and backups | Cloud Engineer |
| 3 | Protect backups: confirm they are offline or immutable and not yet encrypted | Cloud Engineer |
| 4 | Reset privileged credentials, revoke sessions, review recent IAM changes | Cloud Engineer |
| 5 | Identify the ransomware variant and entry point from logs and ransom note | Security Analyst |
| 6 | Decide on payment position with leadership and legal. The default policy is **not to pay**, and law enforcement is contacted | IC, Legal |
| 7 | Rebuild from clean images, restore data, validate | Cloud Engineer |
| 8 | Notify stakeholders and regulators as required | Communications, Legal |

## 4.8 Playbook B: Database Breach

| Step | Action | Owner |
|------|--------|-------|
| 1 | Declare SEV-1 or SEV-2 and activate the IC | Security Analyst |
| 2 | Restrict database access to the minimum: block suspicious IPs, rotate DB credentials and application secrets | Cloud Engineer |
| 3 | Snapshot the database and export DB, WAF and application logs for forensics | Security Analyst |
| 4 | Determine what data was accessed or exfiltrated (tables, record counts, time range) | Security Analyst, App Owner |
| 5 | Close the entry point (for example fix the injection flaw, tighten security groups) | App Owner |
| 6 | Assess legal duties: which regulations apply and the notification deadlines (for example GDPR requires notifying the authority within 72 hours of becoming aware) | Legal |
| 7 | Notify affected customers with clear guidance (password reset, fraud watch) | Communications |
| 8 | Monitor for misuse of leaked data and re-attack attempts | Security Analyst |

## 4.9 Stage 4: Post-Incident Activity

- Hold a blameless post-incident review within 5 business days of closure.
- Write an incident report: timeline, root cause, impact, what worked, what did not.
- Record lessons learned and assign owners and deadlines for improvements (new detections, control gaps, training).
- Update the threat model (file 02), access policy (file 03) and this plan.
- Track metrics:

| Metric | Meaning |
|--------|---------|
| MTTD | Mean time to detect |
| MTTR | Mean time to respond and recover |
| Dwell time | How long the attacker was present before detection |
| Recurrence | Whether the same weakness was exploited again |

## 4.10 Communication Plan

| Audience | When | Channel |
|----------|------|---------|
| Response team | Continuously | Dedicated chat channel and bridge call |
| Executives | Within 1 hour of SEV-1, then every 4 hours | Phone or secure message |
| Affected customers | After facts are confirmed and legal review | Email and website notice |
| Regulators | Within legal deadlines | Official channels |
| Law enforcement | For ransomware and criminal activity | As advised by Legal |

Rule: only the Communications Lead speaks externally. Facts are not speculated.

## 4.11 Mapping to the Threat Model

| Threat | Detection source | Playbook |
|--------|------------------|----------|
| T01, T02 account compromise | IdP logs, GuardDuty | Playbook A or B, depending on impact |
| T04, T09 SQL injection and DB exposure | WAF logs, DB audit logs | Playbook B |
| T05 pipeline compromise | Build logs, image scan results | Containment, then rebuild from clean source |
| T12 DDoS | CloudFront and Shield metrics | Rate limiting, Shield response team |
