# Security Audit and Risk Assessment

## Project Overview

This portfolio project presents a security audit and risk assessment for **Northbridge Professional Services**, a fictional 75-employee organization with a hybrid workforce, cloud-based business applications, Windows endpoints, wireless networking, and third-party service providers.

The project evaluates security controls, identifies vulnerabilities, assigns risk ratings, and recommends practical remediation actions. It is a simulated case study created for educational and portfolio purposes; it does not contain real employer, client, or confidential data.

## Objectives

- Evaluate the organization's cybersecurity posture.
- Identify security gaps affecting confidentiality, integrity, and availability.
- Prioritize risks using likelihood and business impact.
- Recommend practical administrative, technical, and physical controls.
- Build a 30/60/90-day remediation roadmap.

## Audit Scope

- Identity and access management
- Endpoint security and patch management
- Network security and segmentation
- Data protection and retention
- Backup and recovery
- Security monitoring and logging
- Incident response preparedness
- Security awareness training
- Third-party risk management

## Methodology

The assessment uses the core functions of the NIST Cybersecurity Framework - Govern, Identify, Protect, Detect, Respond, and Recover - and maps recommendations to commonly used CIS security-control principles.

Risks are scored with the following formula:

> **Risk Score = Likelihood (1-5) x Impact (1-5)**

| Score | Rating | Meaning |
|---:|---|---|
| 17-25 | Critical | Immediate action required |
| 10-16 | High | Prompt remediation required |
| 5-9 | Moderate | Planned corrective action required |
| 1-4 | Low | Monitor and address as resources allow |

## Results Summary

The assessment identified **10 risks**:

- 2 Critical
- 6 High
- 2 Moderate
- 0 Low

The most urgent issues are the absence of enforced multifactor authentication and inconsistent endpoint patching. Additional high-risk gaps include shared administrator access, limited network segmentation, fragmented logging, untested backup restoration, an outdated incident response plan, and informal vendor-risk reviews.

## Repository Contents

- [Security Audit Report](security-audit-report.md)
- [Risk Register](risk-register.md)
- [30/60/90-Day Remediation Plan](remediation-plan.md)
- [Framework References](references.md)

## Skills Demonstrated

- Security auditing
- Risk identification and scoring
- Vulnerability assessment
- Identity and access management
- Network and endpoint security
- Incident response planning
- Security-control recommendations
- Executive-level security communication

## Author

**Mohammed Hossain**  
CompTIA Security+ | CompTIA PenTest+ | CompTIA CNVP | Google Cybersecurity Professional Certificate

## Disclaimer

This project is a fictional educational case study. No active exploitation, unauthorized scanning, or testing of real systems was performed.
