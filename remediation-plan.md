# 30/60/90-Day Remediation Plan

## First 30 Days: Reduce Immediate Exposure

### Identity and Access

- Enforce multifactor authentication for administrators, email, VPN, finance, HR, and other cloud applications.
- Disable unnecessary legacy authentication methods.
- Replace shared administrator credentials with named privileged accounts.
- Review inactive accounts and immediately disable unneeded access.

### Vulnerability and Endpoint Management

- Create an inventory of endpoints and installed applications.
- Deploy critical operating-system and application patches.
- Define patch deadlines based on vulnerability severity.
- Document exceptions and compensating controls.

### Recovery Readiness

- Test restoration of one critical system and one critical data set.
- Confirm at least one backup copy is isolated or immutable.
- Document recovery contacts, responsibilities, and test results.

### 30-Day Success Measures

- 100% of privileged accounts protected by MFA.
- At least 95% of active users enrolled in MFA.
- 100% of critical known patches deployed or formally excepted.
- Successful documented restoration test completed.

## Days 31-60: Improve Detection and Response

### Monitoring

- Centralize authentication, endpoint, firewall, VPN, and critical cloud-application logs.
- Establish alert priorities and a documented escalation process.
- Define log-retention requirements.

### Network Security

- Separate guest, employee, server, and management traffic.
- Restrict communication between network segments.
- Review firewall rules and remove unnecessary access.

### Incident Response and Awareness

- Update the incident response plan and contact list.
- Conduct a ransomware or account-compromise tabletop exercise.
- Provide phishing-awareness training and run a controlled simulation.

### 60-Day Success Measures

- Priority security logs available in a central monitoring platform.
- Critical alerts have documented owners and response targets.
- Guest traffic cannot access internal business systems.
- Tabletop exercise completed with lessons and assigned actions.

## Days 61-90: Strengthen Governance and Sustainability

### Data Governance

- Classify sensitive and business-critical data.
- Approve a retention and secure-disposal schedule.
- Assign data owners and review access to high-value information.

### Third-Party Risk

- Create risk tiers for vendors.
- Review critical vendors for security, privacy, continuity, and breach-notification controls.
- Add security requirements to new and renewed contracts.

### Continuous Improvement

- Establish monthly vulnerability and patch reporting.
- Track MFA coverage, phishing results, backup tests, critical alerts, and unresolved risks.
- Perform a follow-up review to validate remediation and calculate residual risk.

### 90-Day Success Measures

- Critical vendors identified and reviewed.
- Data-retention schedule approved.
- Security metrics reported to leadership.
- All Critical risks reduced to an approved residual level.

## Recommended Metrics Dashboard

| Metric | Target |
|---|---:|
| MFA coverage | 100% |
| Critical patch compliance | 100% within defined deadline |
| High-severity alert triage | Within documented response target |
| Backup restoration testing | Quarterly |
| Phishing simulation reporting rate | Improving each cycle |
| Critical vendor reviews | 100% annually |
| Incident response exercises | At least annually |
