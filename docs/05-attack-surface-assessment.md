
# 05 - Attack Surface Assessment

## 1. Assessment Scope

Target: Ubuntu Server
Asset ID: LAB-SRV-01
Assessment Source: Kali Linux
Network: VMware NAT Lab

This assessment documents the externally observable attack
surface and correlates it with internal service information.

Only authorized lab systems are included.

## 2. External TCP Discovery

A full TCP port scan was performed using Nmap.

Command:
`nmap -n -Pn -sS -p- --open -T3`

Discovered ports:

| Port | Protocol | Service |
|---|---|---|
| 22 | TCP | SSH |
| 443 | TCP | HTTPS/TLS |
| 2096 | TCP | HTTP (Go net/http fingerprint) |

## 3. Service Identification

| Port | Identified Service | Observation |
|---|---|---|
| 22 | OpenSSH | Version fingerprint obtained |
| 443 | TLS / HTTP proxy-like response | Cloudflare-related fingerprint |
| 2096 | Go net/http | HTTP 404 response on root path |

HTTP responses:
- Port 443: HTTP 403
- Port 2096: HTTP 404

These responses do not independently establish a vulnerability.

## 4. TLS Assessment

Observed certificate:
- Subject: CN=www.cloudflare.com
- Issuer: Google Trust Services - WE1
- TLS version: TLS 1.3
- Cipher suite: TLS_AES_256_GCM_SHA384
- Certificate validation: Verify return code 0 (ok)
- Certificate validity: 2026-11-16 to 2027-02-14

Subject Alternative Names:
- www.cloudflare.com
- beta.www.cloudflare.com
- *.beta.www.cloudflare.com

The certificate identity does not match the target IP address.
The intended service hostname and expected certificate identity
require further verification.

## 5. Internal Service Correlation

Internal socket inspection identified:

| Port | Process | PID | Bind Address |
|---|---|---:|---|
| 443 | xray | 1330 | * |
| 2096 | x-ui | 1328 | * |

Systemd services:
- xray.service: active
- x-ui.service: active

## 6. Service Execution Context

### Xray

- User: nobody
- Capability: CAP_NET_ADMIN
- Capability: CAP_NET_BIND_SERVICE
- NoNewPrivileges: enabled
- PrivateTmp: disabled
- ProtectSystem: disabled
- ProtectHome: disabled

CAP_NET_ADMIN requires a justification review.

### x-ui

- User: root (default system service execution context)
- NoNewPrivileges: disabled
- PrivateTmp: disabled
- ProtectSystem: disabled
- ProtectHome: disabled

The administrative privilege and absence of additional
systemd restrictions require further security assessment.

## 7. Preliminary Observations

| ID | Observation |
|---|---|
| OBS-01 | x-ui runs with root privileges |
| OBS-02 | Additional systemd restrictions are not configured for x-ui |
| OBS-03 | Xray runs under the nobody account |
| OBS-04 | Xray has CAP_NET_ADMIN |
| OBS-05 | Xray has CAP_NET_BIND_SERVICE |
| OBS-06 | Both services listen on wildcard addresses |
| OBS-07 | The presented TLS certificate identifies www.cloudflare.com |

These are preliminary observations, not confirmed vulnerabilities.

## 8. Limitations

- The intended role of Xray and x-ui has not been fully established.
- The expected TLS hostname has not been confirmed.
- No exploitation was performed.
- No service configuration was modified.
- Assessment of other lab hosts is pending.

## 9. Next Steps

- Complete the remaining host discovery.
- Assess SSH authentication and configuration.
- Review service access restrictions.
- Validate findings before assigning final risk ratings.
- Preserve before-and-after evidence.
