# Secure Cloud Architecture Design for a SaaS Company in Healthcare

## Overview
This design is for a mid-sized SaaS company expanding into the **healthcare** market. The goal is to improve security and compliance without making the environment too complex or expensive. The company needs enterprise SSO, least-privilege access, centralized audit logging, compliance readiness, and support for weekly deployments.

---

# Part A — Architecture Diagram (in Words)

## 1. Identity Layer
- The company uses **Microsoft Entra ID** as the main identity provider for workforce users.
- Enterprise customers can sign in through **SAML or OpenID Connect federation** from their own identity providers.
- All human users must use **MFA**, especially admins and developers.
- Break-glass accounts are limited and protected with strong passwords and extra monitoring.

## 2. Authorization Layer
- Access is based on **roles**, not direct user permissions.
- Separate roles are created for:
  - Administrators
  - Developers
  - Security team
  - Support team
  - Read-only auditors
- **Least privilege** is enforced by giving each role only the access it needs.
- Human access and machine access are separated:
  - **Humans** use federated login and short sessions
  - **Applications/services** use service identities and secrets stored securely
- Permission boundaries are used so teams cannot create overly powerful roles.

## 3. Visibility Layer
- Audit logs from all cloud accounts and services are sent to a **central logging account**.
- Logs include:
  - Sign-in events
  - Admin actions
  - API activity
  - Security findings
  - Application audit logs
- Logs are stored in long-term storage with retention enabled for compliance.
- Alerts are created for:
  - Failed login spikes
  - MFA failures
  - Privilege changes
  - Unusual API activity
  - Changes to logging or security settings

## 4. Policy Layer
- Guardrails are enforced through preventive and detective controls.
- **Preventive controls**:
  - Require MFA
  - Block public storage exposure
  - Restrict use of overly permissive roles
  - Enforce encryption at rest and in transit
- **Detective controls**:
  - Detect configuration drift
  - Detect policy violations
  - Detect disabled logging or security tools
- Infrastructure changes are tracked through infrastructure-as-code and reviewed in pull requests.

## 5. Response Layer
- Security alerts are sent to a central monitoring dashboard and email/Slack channel.
- High-risk incidents trigger automated actions such as:
  - Disabling a user session
  - Quarantining a workload
  - Blocking suspicious IPs
- The security team follows a documented incident response process for triage, containment, recovery, and review.

---

## Simple Architecture Flow
**Enterprise User / Internal User**  
→ **Federated Login with Entra ID / Customer IdP**  
→ **MFA**  
→ **Application / Cloud Console / CI-CD**  
→ **Role-Based Access Control**  
→ **Cloud Resources and SaaS Platform**

At the same time:  
**All identity, admin, API, and app logs**  
→ **Centralized Log Storage / SIEM**  
→ **Alerts / Monitoring / Investigation**

And:  
**Policies / Guardrails / Drift Detection**  
→ **Continuous compliance checks and blocking of risky changes**

---

# Part B — Compliance Mapping Table

| Compliance Requirement | Technical Control | Tool / Service | Evidence |
|---|---|---|---|
| Restrict access to authorized personnel | Role-based access with least privilege and quarterly access review | IAM roles, Entra ID groups, Access Analyzer | Access review report, role assignments, audit logs |
| Require strong authentication | MFA required for all human users, especially privileged users | Entra ID MFA, conditional access | MFA policy screenshots, sign-in logs |
| Keep audit logs for investigations | Centralized logging with long retention and limited deletion rights | Cloud audit logging, SIEM, secure storage | Log retention settings, audit log samples |
| Enforce secure configurations | Prevent public storage, require encryption, restrict risky changes | Organization policies, config rules, policy engine | Policy reports, compliance dashboards |
| Detect unauthorized or risky activity | Alerts for suspicious logins, privilege escalation, and logging changes | SIEM alerts, cloud monitoring, security center | Alert history, incident tickets |
| Control machine access securely | Service identities instead of shared credentials | Managed identities, secrets manager | Identity inventory, secret rotation records |
| Support external audit readiness | Keep documented controls and exportable evidence | Ticketing system, CI/CD logs, audit reports | Change history, review records, exported reports |

---

# Part C — Incident Response Outline

## Incident Scenario
A developer account is compromised through phishing, and the attacker attempts to access sensitive healthcare data.

## Detection
The incident is discovered through:
- An alert for unusual login activity
- A login from a new location
- Multiple failed MFA attempts followed by a successful sign-in
- Unusual API calls to sensitive resources

## Evidence
The team would collect:
- Identity provider sign-in logs
- MFA logs
- Cloud audit logs showing API activity
- Application access logs
- Security alert history
- Recent role or permission changes
- CI/CD activity logs if deployment access was involved

## Containment
Immediate actions:
- Disable the affected user account
- Revoke active sessions and tokens
- Block suspicious IP addresses
- Review and temporarily suspend elevated roles
- Isolate affected workloads if needed

## Remediation
To prevent this from happening again:
- Reset credentials and enforce stronger phishing-resistant MFA for admins
- Review all recent actions taken by the account
- Remove any unauthorized changes
- Improve alert tuning for suspicious login behavior
- Provide security awareness training
- Review conditional access rules and session policies

---

# Brief Justification of Design Decisions and Tradeoffs

This design keeps the architecture simple while still meeting core healthcare security expectations. I chose **centralized identity**, **role-based access**, **central logging**, and **policy guardrails** because these give strong control without slowing the company too much.

The main tradeoff was between **security and speed**. Strong controls such as MFA, role separation, and change reviews add some friction, but they are necessary for a regulated market. I avoided adding too many advanced tools because that would increase cost and operational complexity for a mid-sized company.

Weekly deployments are still possible by using:
- role-based access
- approved CI/CD pipelines
- automated policy checks
- infrastructure-as-code reviews

---

# Reflection

To balance security, compliance, cost, and development velocity, I focused on controls that provide high value without making the environment too heavy. Centralized logging, federation, MFA, RBAC, and policy enforcement are practical and realistic for a mid-sized SaaS company.

With more time and budget, I would add:
- a full SIEM with better correlation rules
- phishing-resistant MFA such as FIDO2 keys
- automated incident response playbooks
- data loss prevention controls
- more advanced compliance reporting dashboards

This would improve security maturity, but the current design is a strong starting point that supports compliance and weekly delivery.# csT8919
