
# Network Security Lab

A practical enterprise-style virtual laboratory for network security assessment, security validation, network monitoring, and hardening.

The project simulates a small enterprise environment using VMware Fusion and multiple Linux and Windows virtual machines.

## Project Objectives

- Network discovery and asset identification
- TCP and UDP port scanning
- Service enumeration and exposure analysis
- Authentication and access security assessment
- Vulnerability assessment and validation
- Linux and Windows security assessment
- Firewall evaluation and hardening
- Network traffic capture and protocol analysis
- Intrusion detection and suspicious traffic analysis
- Security findings, remediation, and retesting

## Laboratory Environment

| System | Role |
|---|---|
| Kali Linux | Security testing and network analysis |
| Ubuntu Desktop | Workstation |
| Ubuntu Server | Server assessment target |
| Windows 11 | Windows endpoint |
| macOS | Virtualization host |

**Virtualization Platform:** VMware Fusion
**Network Mode:** VMware NAT

Current network settings and IP assignments:

[Current Lab Environment](configs/network/current-environment.md)

## Project Structure

```text
network-security-lab/
├── configs/
│   └── network/
│       ├── current-environment.md
│       └── profiles.md
├── docs/
│   ├── 01-project-overview.md
│   ├── 02-lab-architecture.md
│   ├── 03-asset-inventory.md
│   ├── 04-security-baseline.md
│   └── 05-attack-surface-assessment.md
├── evidence/
│   └── discovery/
│       └── ubuntu-server-service-enumeration.txt
├── .gitignore
└── README.md
```

## Assessment Methodology

The project follows a structured workflow:

1. Scope definition
2. Asset discovery
3. Service enumeration
4. Security assessment
5. Finding validation
6. Risk analysis
7. Remediation
8. Retesting
9. Technical documentation and reporting

All testing is restricted to authorized laboratory systems.

## Initial Assessment Activity

An initial TCP service discovery and enumeration assessment was performed against the Ubuntu Server.

The assessment identified three open TCP services:

- SSH on port 22
- HTTPS-related service on port 443
- HTTP service on port 2096

The findings were correlated with service and process information on the target system.

Detailed documentation:

[Attack Surface Assessment](docs/05-attack-surface-assessment.md)

Supporting evidence:

[Ubuntu Server Service Enumeration](evidence/discovery/ubuntu-server-service-enumeration.txt)

The identified services are observations, not confirmed vulnerabilities.

## Documentation

- [Project Overview](docs/01-project-overview.md)
- [Lab Architecture](docs/02-lab-architecture.md)
- [Asset Inventory](docs/03-asset-inventory.md)
- [Security Baseline](docs/04-security-baseline.md)
- [Attack Surface Assessment](docs/05-attack-surface-assessment.md)
- [Network Profiles](configs/network/profiles.md)
- [Current Lab Environment](configs/network/current-environment.md)

## Security and Publication Policy

- Testing is limited to authorized laboratory assets.
- Historical evidence preserves the IP address observed during each test.
- Current IP assignments are maintained separately.
- Credentials, tokens, private keys, and secrets must never be published.
- Physical LAN addresses and public IP addresses must not be committed.
- MAC addresses are omitted from public evidence by default.
- Raw packet captures require review and sanitization before publication.

## Project Status

**In Progress — Infrastructure and Attack Surface Assessment**

Initial Ubuntu Server service discovery and enumeration have been documented.

Further asset validation, security configuration assessment, authentication testing, monitoring, hardening, and final reporting remain pending.
