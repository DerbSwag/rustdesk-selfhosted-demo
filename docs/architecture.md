# Architecture Guide — Self-Hosted Remote Support Gateway (Home Lab / Demo)

> **Sanitized Demo Notice:** All network addresses use RFC 5737 documentation space (`192.0.2.0/24`).

![Architecture Blueprint](assets/architecture.png)

---

## 1. Logical Traffic Flow

```mermaid
flowchart LR
    ADMIN["Support Technician (192.0.2.50)"] -->|"TCP 21115-21117 / UDP 21116"| FW["Hypervisor Firewall (Default DROP)"]
    ENDUSER["End-User Endpoint (192.0.2.60)"] -->|"Consent Click + Encrypted Relay"| FW
    FW -->|"Permitted Ports Only"| VM["Linux Relay VM (192.0.2.25)"]
    subgraph VM_DOCKER["Docker Compose (Digest-Pinned v1.1.16)"]
        HBBS["rustdesk-hbbs (ID & Rendezvous)"]
        HBBR["rustdesk-hbbr (Encrypted Relay)"]
    end
    VM --> VM_DOCKER
    VM -.->|"Blocked: RFC 1918 Lateral Egress"| LAN["Other Internal Hosts"]
```

---

## 2. VM & Runtime Baseline

| Attribute | Value (Demo Baseline) |
| :--- | :--- |
| **Host OS** | Ubuntu Server 24.04 LTS |
| **Sizing** | `2 vCPU`, `2 GiB RAM`, `40 GiB` Disk |
| **Network** | `192.0.2.25/24`, Gateway `192.0.2.1`, DNS `192.0.2.53` |
| **Runtime** | Docker Engine + Compose (`rustdesk/rustdesk-server` pinned by SHA-256 digest) |
| **Backup** | Daily incremental snapshot via Proxmox Backup Server (PBS) |

---

## 3. Defense-in-Depth Controls

1. **Hypervisor Firewall (`examples/vm-firewall.fw`):**
   - `IN: DROP` and `OUT: DROP` by default, with IP/MAC spoofing protection enabled.
   - Only allows RustDesk (`21115–21117/TCP`, `21116/UDP`) and SSH (`22/TCP`) from explicitly authorized endpoints/VPN subnets.
   - Blocks outbound `RFC 1918` traffic after allowing DNS (`53`) to `192.0.2.53`, preventing the relay VM from pivoting into internal servers if compromised.
2. **Client Policy:**
   - Explicit click-to-accept consent (`approve-mode=click`).
   - Direct IP access disabled; public RustDesk relay fallback disabled (`ENCRYPTED_ONLY=1`).
3. **Key Management:**
   - `/opt/rustdesk/data` (`chmod 0700`) and `id_ed25519` (`chmod 0600`).
