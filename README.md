# Self-Hosted Remote Support Gateway (`rustdesk-selfhosted-demo`)

Public-safe **Home Lab / Demo** portfolio repository demonstrating a hardened, LAN-only **Self-Hosted Remote Support Platform** built on **RustDesk Server OSS (`hbbs` / `hbbr`)**, digest-pinned Docker Compose, and strict **Default-DROP VM Firewall** controls.

> **Sanitization Notice:** This repository is a completely sanitized Home Lab / Demo reference. All real hostnames, internal IPs, public keys, and organization-specific details are excluded and replaced with RFC 5737 documentation space (`192.0.2.0/24`).

![Self-Hosted Remote Support Architecture Blueprint](docs/assets/architecture.png)

---

## Overview

Commercial remote-support tools often impose session limits, rely on third-party relay clouds, and make network-level isolation difficult. This reference architecture demonstrates how to deploy an **internal, zero-public-exposure remote support server** with defense-in-depth controls:

- **Zero Public Internet Exposure:** `hbbs` (ID/Signaling) and `hbbr` (Relay) bind strictly to an internal management/support network — no WAN port forwarding.
- **Consent-First Client Posture:** Explicit click-to-approve (`approve-mode=click`), unattended access disabled, and clipboard/file transfer restricted by default.
- **Digest-Pinned Containers:** Uses immutable SHA-256 image digests for `rustdesk-hbbs` and `rustdesk-hbbr` (`1.1.16`).
- **Default-DROP VM Firewall & Egress Filtering:** Permits only authorized support endpoints on required ports (`21115–21117/TCP`, `21116/UDP`) and blocks lateral RFC 1918 egress from the relay VM.

---

## Architecture & Port Matrix

| Component | Port / Protocol | Purpose | Allowed Source (Demo) |
| :--- | :--- | :--- | :--- |
| **`hbbs` (ID / Signaling)** | `21115/TCP`, `21116/TCP`, `21116/UDP` | NAT traversal, peer registration & rendezvous | Authorized LAN / VPN (`192.0.2.50/32`) |
| **`hbbr` (Encrypted Relay)** | `21117/TCP` | Encrypted relay when direct P2P is unavailable | Authorized LAN / VPN (`192.0.2.50/32`) |
| **SSH Administration** | `22/TCP` | Key-only host administration | Admin workstation (`192.0.2.50/32`) |

---

## Security & Hardening Highlights

1. **Key Protection (`id_ed25519`):** Server private key permissions locked to `0600` inside `0700` data directory; only `id_ed25519.pub` is distributed to clients for server identity & transport encryption verification.
2. **Separation of Trust:** `id_ed25519.pub` authenticates the **server**, not individual support operators — user consent (`approve-mode=click`) and network ACLs remain mandatory.
3. **Egress Isolation:** Hypervisor firewall drops outbound private-network (`RFC 1918`) traffic from the relay VM except DNS to the designated internal resolver (`192.0.2.53`).
4. **OSS Audit Trade-off:** RustDesk Server OSS lacks built-in SSO/RBAC/centralized transfer logs; network firewall logs, VPN session logs, and ticketing references serve as compensating controls.

---

## Repository Structure

```text
.
├── docs/
│   ├── architecture.md               # Topology, traffic flows, firewall & OSS limitations
│   └── assets/
│       ├── architecture.html         # Self-contained blueprint source
│       └── architecture.png          # High-resolution architecture diagram
├── examples/
│   ├── compose.yaml                  # Digest-pinned RustDesk Server OSS Compose manifest
│   └── vm-firewall.fw                # Sanitized Default-DROP hypervisor firewall rules
├── LICENSE
└── README.md
```
