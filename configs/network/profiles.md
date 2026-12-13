# Network Profiles

This document defines the network configurations used by the lab.

## VMWARE-NET-01

| Parameter | Recorded Value |
|---|---|
| VMware Network | bridge101 |
| Network CIDR | 172.16.80.0/24 |
| Host Bridge IP | 172.16.80.1 |
| Default Gateway | 172.16.80.2 |
| Network Mode | Requires verification |
| Status | Previously observed |

## Network Management Policy

- Each VMware network configuration must have a separate profile.
- Asset IDs remain unchanged when IP addresses change.
- IP addresses must be verified before every experiment.
- Historical experiment records must preserve their original IP addresses.
- The current environment document must reflect the latest verified state.

## Publication Policy

- Private lab IP addresses may be published after review.
- Physical LAN and public IP addresses must not be published.
- MAC addresses should be omitted from public documentation by default.
- Credentials, tokens, private keys, and VPN configurations must never be committed.
