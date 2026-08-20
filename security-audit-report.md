# Security Audit Report

## 1. Executive Summary

Northbridge Professional Services is a fictional 75-employee organization operating in a hybrid environment. The company relies on cloud applications, Windows laptops, wireless networking, shared business data, and several external service providers.

The assessment found that the organization has basic security practices but lacks consistent governance and technical enforcement. Ten risks were identified: two Critical, six High, and two Moderate. The overall cybersecurity risk posture is assessed as **High**.

The highest-priority recommendations are to enforce multifactor authentication, establish a reliable patch-management process, remove shared administrative access, validate backup restoration, and update the incident response program.

## 2. Environment Profile

| Area | Fictional Environment |
|---|---|
| Workforce | 75 employees using a hybrid work model |
| Endpoints | Company-managed Windows laptops |
| Applications | Cloud email, file sharing, HR, finance, and customer-management systems |
| Network | Office wireless network, guest access, firewall, and remote VPN access |
| Data | Employee, customer, operational, and financial information |
| Vendors | Cloud software, managed IT support, payroll, and backup providers |

## 3. Audit Objectives

- Identify weaknesses that could enable unauthorized access, malware, data loss, or operational disruption.
- Evaluate the design and consistency of existing security controls.
- Prioritize risks based on likelihood and business impact.
- Recommend achievable corrective actions and measurable outcomes.

## 4. Assessment Approach

The project uses a qualitative audit approach aligned with the NIST Cybersecurity Framework functions and common CIS security-control principles. The review covers governance, assets, access, endpoint protection, network defenses, monitoring, response, and recovery.

This is a scenario-based assessment. Findings represent conditions defined for the fictional environment rather than evidence collected from a live production system.

## 5. Risk Summary

| ID | Finding | Likelihood | Impact | Score | Rating |
|---|---|---:|---:|---:|---|
| R-01 | Multifactor authentication is not enforced | 5 | 5 | 25 | Critical |
| R-02 | Endpoint patching is inconsistent | 4 | 5 | 20 | Critical |
| R-03 | Shared local administrator credentials are used | 4 | 4 | 16 | High |
| R-04 | Backup restoration is not regularly tested | 3 | 5 | 15 | High |
| R-05 | Security logs are fragmented and not centrally monitored | 4 | 4 | 16 | High |
| R-06 | Guest and operational networks are insufficiently segmented | 3 | 4 | 12 | High |
| R-07 | Security awareness training is limited | 3 | 3 | 9 | Moderate |
| R-08 | Data-retention and disposal rules are not formally defined | 3 | 3 | 9 | Moderate |
| R-09 | The incident response plan is outdated and untested | 4 | 4 | 16 | High |
| R-10 | Third-party security reviews are informal | 3 | 4 | 12 | High |

## 6. Detailed Findings

### R-01: Multifactor Authentication Is Not Enforced

**Condition:** Cloud applications and privileged accounts allow password-only authentication.  
**Risk:** Stolen or reused credentials could allow unauthorized access to sensitive systems and data.  
**Recommendation:** Require multifactor authentication for all users, beginning with administrators, email, VPN, finance, and HR systems. Prefer phishing-resistant methods where supported.

### R-02: Endpoint Patching Is Inconsistent

**Condition:** Operating-system and application updates are installed manually and are not measured against a defined deadline.  
**Risk:** Known vulnerabilities may remain exploitable, increasing the likelihood of malware, ransomware, or unauthorized access.  
**Recommendation:** Centralize patch deployment, define severity-based deadlines, monitor compliance, and document approved exceptions.

### R-03: Shared Administrator Credentials

**Condition:** IT support activities rely on shared local administrator credentials.  
**Risk:** Shared accounts weaken accountability and increase the impact of credential compromise.  
**Recommendation:** Assign unique privileged accounts, use least privilege, rotate local administrator passwords, and review privileged access quarterly.

### R-04: Backup Restoration Is Not Regularly Tested

**Condition:** Backups run automatically, but restoration tests and recovery evidence are not consistently documented.  
**Risk:** Backups may fail when needed, resulting in extended downtime or permanent data loss.  
**Recommendation:** Perform quarterly restoration tests, maintain offline or immutable backup copies, and document recovery time and recovery point objectives.

### R-05: Fragmented Logging and Monitoring

**Condition:** Important logs remain within individual applications and devices, with no centralized alerting process.  
**Risk:** Suspicious activity may remain undetected, delaying containment and increasing damage.  
**Recommendation:** Centralize high-value logs in a SIEM, define alert priorities, document escalation paths, and retain logs according to business and legal needs.

### R-06: Limited Network Segmentation

**Condition:** Guest wireless access and internal business devices have insufficient logical separation.  
**Risk:** A compromised or untrusted device could reach internal resources and support lateral movement.  
**Recommendation:** Separate guest, employee, server, and management networks; restrict traffic with firewall rules; and periodically review access paths.

### R-07: Limited Security Awareness Program

**Condition:** Employees receive annual training, but the organization does not perform periodic phishing simulations or role-specific training.  
**Risk:** Social-engineering attacks may succeed because employees are not regularly prepared to identify and report them.  
**Recommendation:** Provide training during onboarding and annually, conduct periodic phishing exercises, and deliver targeted coaching based on results.

### R-08: Undefined Data Retention and Disposal

**Condition:** Departments retain information based on informal practices rather than an approved schedule.  
**Risk:** Excess data increases legal exposure, storage costs, and the impact of a security incident.  
**Recommendation:** Classify data, define retention periods, establish secure disposal methods, and assign control owners.

### R-09: Outdated Incident Response Plan

**Condition:** The incident response plan has not been updated or exercised within the last year.  
**Risk:** Roles, contact information, and response procedures may fail during an actual incident.  
**Recommendation:** Update the plan, establish severity levels, maintain contact lists, preserve evidence procedures, and conduct at least one tabletop exercise annually.

### R-10: Informal Third-Party Risk Reviews

**Condition:** Vendors are selected primarily for business capability and cost, with limited security due diligence.  
**Risk:** A vendor compromise or control failure could expose company data or disrupt operations.  
**Recommendation:** Classify vendors by risk, assess security before onboarding, include security and notification requirements in contracts, and review critical vendors annually.

## 7. Overall Conclusion

Northbridge Professional Services should focus first on identity protection, vulnerability remediation, privileged access, and recovery readiness. Completing the recommended 30/60/90-day plan would materially reduce the likelihood and impact of common cyberattacks while improving governance, visibility, and response capability.

## 8. Limitations

- This is a fictional portfolio scenario.
- No live vulnerability scanning, penetration testing, packet capture, or exploitation was performed.
- Risk ratings are qualitative estimates based on the defined scenario.
- A real engagement would require interviews, evidence review, configuration validation, and authorized technical testing.
