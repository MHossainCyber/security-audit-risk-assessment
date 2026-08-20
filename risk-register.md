# Risk Register

## Rating Method

**Risk Score = Likelihood (1-5) x Impact (1-5)**

| Score | Rating |
|---:|---|
| 17-25 | Critical |
| 10-16 | High |
| 5-9 | Moderate |
| 1-4 | Low |

## Identified Risks

| ID | Asset/Process | Threat and Vulnerability | L | I | Score | Rating | Recommended Control | Owner | Target | Status |
|---|---|---|---:|---:|---:|---|---|---|---|---|
| R-01 | Cloud identities | Credential theft; MFA not enforced | 5 | 5 | 25 | Critical | Enforce MFA and disable legacy authentication | IT Manager | 15 days | Open |
| R-02 | Endpoints | Exploitation of known vulnerabilities; inconsistent patching | 4 | 5 | 20 | Critical | Centralize patching and define remediation deadlines | IT Manager | 30 days | Open |
| R-03 | Privileged access | Unauthorized changes; shared administrator credentials | 4 | 4 | 16 | High | Unique privileged accounts, least privilege, password rotation | IT Manager | 30 days | Open |
| R-04 | Backups | Data loss or ransomware; restoration not tested | 3 | 5 | 15 | High | Quarterly restore tests and immutable backup copy | IT/Operations | 30 days | Open |
| R-05 | Logs and alerts | Delayed detection; fragmented monitoring | 4 | 4 | 16 | High | Centralize priority logs and establish alert triage | Security/IT | 60 days | Open |
| R-06 | Network | Lateral movement; weak segmentation | 3 | 4 | 12 | High | Segment guest, user, server, and management networks | Network Admin | 60 days | Open |
| R-07 | Workforce | Phishing and social engineering; limited training | 3 | 3 | 9 | Moderate | Recurring training and phishing simulations | HR/IT | 60 days | Open |
| R-08 | Data lifecycle | Excess exposure; undefined retention and disposal | 3 | 3 | 9 | Moderate | Data classification, retention schedule, secure disposal | Legal/Operations | 90 days | Open |
| R-09 | Incident response | Delayed or inconsistent response; outdated plan | 4 | 4 | 16 | High | Update plan and conduct a tabletop exercise | Leadership/IT | 60 days | Open |
| R-10 | Vendors | Third-party breach; informal security review | 3 | 4 | 12 | High | Risk-tier vendors, due diligence, contract controls | Procurement/IT | 90 days | Open |

## Risk Treatment Priorities

1. Treat R-01 and R-02 immediately.
2. Complete high-risk identity, recovery, monitoring, network, response, and vendor controls next.
3. Address moderate awareness and data-governance risks through scheduled program improvements.
4. Recalculate residual risk after each corrective action is validated.
