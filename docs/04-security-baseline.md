
# Security Baseline Assessment

## 1. Purpose

This document defines the security baseline assessment approach for the virtual laboratory.

The objective is to evaluate the security configuration of Linux and Windows systems, identify weaknesses, and establish a reference point for subsequent hardening and retesting.

## 2. Assessment Scope

The baseline assessment covers:

- Operating system security configuration
- User accounts and privileges
- Authentication mechanisms
- SSH configuration
- Running services and listening ports
- Host firewall configuration
- System updates and installed packages
- Service execution privileges
- Basic network security controls

Assessment activities must remain within the authorized laboratory scope.

## 3. Baseline Assessment Methodology

Each assessment follows these steps:

1. Collect the current system configuration.
2. Identify enabled security controls.
3. Review accounts, privileges, and authentication settings.
4. Identify unnecessary services and excessive privileges.
5. Compare observed configurations against appropriate security recommendations.
6. Document evidence and potential security findings.
7. Recommend changes where justified.
8. Apply changes only after evaluating operational impact and obtaining authorization.
9. Retest and document the results.

## 4. Linux Security Baseline

Linux assessment areas include:

| Control Area | Assessment Focus |
|---|---|
| User Accounts | Existing users and account configuration |
| Privileges | sudo permissions and privileged access |
| SSH | Authentication methods and access restrictions |
| Services | Active services and listening sockets |
| Firewall | UFW, nftables, or iptables configuration |
| Updates | Package and security update status |
| Service Hardening | Service users, capabilities, and systemd restrictions |
| File Permissions | Sensitive file and directory permissions |

## 5. Windows Security Baseline

Windows assessment areas include:

| Control Area | Assessment Focus |
|---|---|
| User Accounts | Local accounts and group membership |
| Privileges | Administrator access |
| Firewall | Windows Defender Firewall profiles and rules |
| Remote Access | RDP and remote management settings |
| Updates | Windows update status |
| Services | Running services and startup configuration |
| Network Security | Network profiles and exposed services |
| System Protection | Defender and relevant security controls |

## 6. Evidence Requirements

Each baseline check should record:

- Assessment date
- Asset ID
- Operating system
- Command or inspection method
- Observed configuration
- Expected security behavior
- Assessment result
- Supporting evidence

Evidence must not contain credentials, tokens, private keys, or other sensitive information.

## 7. Finding Classification

Potential findings should be classified according to their verified security impact.

| Classification | Meaning |
|---|---|
| Informational | Configuration observation without an identified security weakness |
| Low | Limited security impact |
| Medium | Meaningful weakness requiring attention |
| High | Significant security weakness |
| Critical | Severe weakness with substantial security impact |

Severity must be justified by evidence, not assumed from a tool warning alone.

## 8. Operational Safety

- Identify service ownership and purpose before changing configurations.
- Do not disable services without authorization.
- Preserve remote access during SSH and firewall assessments.
- Back up relevant configurations before approved modifications.
- Record the original state before remediation.
- Validate functionality after every approved change.

## 9. Current Assessment Status

The baseline methodology has been defined.

Detailed Linux and Windows baseline checks have not yet been completed.

Initial Ubuntu Server service discovery and process correlation are documented separately in:

[Attack Surface Assessment](05-attack-surface-assessment.md)

## 10. Next Activities

- Assess Ubuntu Server SSH configuration and authentication.
- Review Linux user accounts and sudo permissions.
- Assess Ubuntu Desktop security configuration.
- Review Windows Firewall and local security settings.
- Collect baseline evidence.
- Prioritize verified findings.
- Apply approved hardening changes and perform retesting.
