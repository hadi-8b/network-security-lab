
# Network Security Lab

## 1. Project Overview

This project is a practical virtual laboratory designed to perform structured network security assessments, validate security configurations, analyze network traffic, and document security findings.

The lab simulates a small enterprise environment using virtual machines hosted on VMware Fusion.

## 2. Project Objectives

- Network discovery and asset identification
- TCP and UDP port scanning
- Service enumeration and exposure analysis
- Authentication and access security assessment
- Network traffic capture and protocol analysis
- Firewall assessment and hardening
- Vulnerability assessment and validation
- Network intrusion detection
- Suspicious traffic and simulated C2 detection
- Security findings documentation and reporting

## 3. Laboratory Environment

| System | Role |
|---|---|
| Kali Linux | Security testing and network analysis |
| Ubuntu Desktop | Workstation |
| Ubuntu Server | Server assessment target |
| Windows 11 | Windows endpoint |
| macOS | Virtualization host |

**Virtualization Platform:** VMware Fusion

## 4. Network Environment

The laboratory uses a VMware NAT network.

Current network parameters and verified asset IP assignments are maintained in:

[Current Lab Environment](../configs/network/current-environment.md)

IP addresses may change over time. Historical assessment evidence preserves the addresses observed when each test was performed.

## 5. Tools and Technologies

Tools used or planned for the assessment include:

- Nmap
- Masscan
- Wireshark
- TShark
- Scapy
- tcpdump
- Linux and Windows native security utilities
- Suricata

Tool usage is documented alongside the relevant assessment activities.

## 6. Assessment Methodology

The project follows a structured assessment workflow:

1. Define scope and assessment objectives.
2. Discover assets and network services.
3. Enumerate and validate exposed services.
4. Assess configurations and security controls.
5. Identify and validate security findings.
6. Recommend appropriate remediation.
7. Perform retesting where applicable.
8. Document results and prepare reports.

All testing is limited to systems within the authorized laboratory environment.

## 7. Project Documentation

- [Lab Architecture](02-lab-architecture.md)
- [Asset Inventory](03-asset-inventory.md)
- [Security Baseline](04-security-baseline.md)
- [Attack Surface Assessment](05-attack-surface-assessment.md)
- [Network Profiles](../configs/network/profiles.md)
- [Current Lab Environment](../configs/network/current-environment.md)

## 8. Project Status

**Current Phase:** Infrastructure and Attack Surface Assessment

Initial service discovery and enumeration have been performed against the Ubuntu Server.

The assessment remains in progress. Additional asset validation, configuration assessment, security testing, remediation, and reporting are pending.
