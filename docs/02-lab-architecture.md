
# Lab Architecture

## 1. Architecture Overview

The laboratory is built using VMware Fusion and consists of four virtual machines connected through a VMware NAT network.

The macOS host provides the virtualization environment and manages the virtual machines.

## 2. Network Configuration

| Parameter | Value |
|---|---|
| Network Mode | VMware NAT |
| Network CIDR | 172.16.80.0/24 |
| Subnet Mask | 255.255.255.0 |
| Default Gateway | 172.16.80.2 |
| Host-side IP | 172.16.80.1 |

Current network settings and verified IP assignments are maintained in:

[Current Lab Environment](../configs/network/current-environment.md)

## 3. Lab Assets

| Asset ID | System | Hostname | Role |
|---|---|---|---|
| LAB-HOST-01 | macOS | MacBook Pro | Virtualization host |
| LAB-KALI-01 | Kali Linux | kali | Security testing |
| LAB-UBU-01 | Ubuntu Desktop | ubuntu-VMware20-1 | Workstation |
| LAB-SRV-01 | Ubuntu Server | ubserver | Server assessment target |
| LAB-WIN-01 | Windows 11 | DESKTOP-KDJJQHP | Windows endpoint |

## 4. Network Connectivity Validation

Connectivity between lab assets must be validated before each assessment.

Previous connectivity tests were performed within the lab network. Current end-to-end connectivity validation is pending.

## 5. Logical Network Diagram

```text
                    macOS Host
                        |
                 VMware NAT Network
                        |
                  VMware Gateway
                        |
          +-------------+-------------+
          |             |             |
      Kali Linux   Ubuntu Desktop  Ubuntu Server
          |                           |
          +-------------+-------------+
                        |
                    Windows 11
```

Current IP assignments are documented separately and may change.

See [Current Lab Environment](../configs/network/current-environment.md).

## 6. Security Scope

The assessment is limited to the virtual machines and network infrastructure owned or explicitly authorized for testing within this laboratory.

No testing or modification of external systems is included.

## 7. Architecture Notes

- VMware NAT provides the network connectivity used by the virtual machines.
- Asset IDs remain stable when IP addresses change.
- Current IP assignments are maintained separately from this architecture document.
- Historical assessment evidence retains the IP addresses observed during each test.
- Services running on assessment targets must be identified and their operational impact considered before any modification.
