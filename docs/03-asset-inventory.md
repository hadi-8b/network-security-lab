
# Asset Inventory

## 1. Inventory Overview

This document identifies the systems participating in the Network Security Lab.

Asset IDs are permanent identifiers and do not change when hostnames or IP addresses change.

Current IP assignments are maintained in:

[Current Lab Environment](../configs/network/current-environment.md)

## 2. Asset Summary

| Asset ID | System | Hostname | Role |
|---|---|---|---|
| LAB-HOST-01 | macOS | MacBook Pro | Hypervisor host |
| LAB-KALI-01 | Kali Linux | kali | Security testing and network analysis |
| LAB-UBU-01 | Ubuntu Desktop | ubuntu-VMware20-1 | General-purpose Linux test endpoint |
| LAB-SRV-01 | Ubuntu Server | ubserver | Linux server and service testing |
| LAB-WIN-01 | Windows 11 | DESKTOP-KDJJQHP | Windows endpoint and firewall testing |

## 3. Virtual Machine Resources

The following resource information represents previously recorded observations and should be revalidated when necessary.

| Asset ID | vCPU | RAM | Storage Notes |
|---|---:|---:|---|
| LAB-KALI-01 | 8 | 4.3 GiB | Previously recorded |
| LAB-UBU-01 | 4 | 5.3 GiB | Previously recorded |
| LAB-SRV-01 | 2 | 5.3 GiB | Previously recorded |
| LAB-WIN-01 | 2 | Approximately 4 GiB | Exact storage details pending |

## 4. Operating System Information

| Asset ID | Operating System |
|---|---|
| LAB-KALI-01 | Kali Linux |
| LAB-UBU-01 | Ubuntu Desktop |
| LAB-SRV-01 | Ubuntu Server |
| LAB-WIN-01 | Windows 11 ARM64 |
| LAB-HOST-01 | macOS |

Exact OS versions and kernel details should be verified before being used in a formal assessment report.

## 5. Asset Management Notes

- Asset IDs remain stable when IP addresses change.
- Current IP assignments are maintained in the current environment document.
- Historical evidence preserves the IP address observed during the original test.
- Resource allocations and operating system versions should be periodically revalidated.
- MAC addresses are omitted from public documentation by default.
- Credentials, tokens, private keys, and other secrets must never be committed.

## 6. Assessment Scope

All listed virtual machines are part of the laboratory environment.

The assessment scope and permitted activities must be confirmed before testing or modifying any asset.
