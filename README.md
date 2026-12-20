# Enterprise SysAdmin Home Lab Documentation

Isolated multi-subnet home lab built to mirror enterprise infrastructure operations, zero-click-ops provisioning, and privacy-first local AI-ops workflows.

## Planned Network Topology

```mermaid
graph TD
    WAN[Host NAT - VMnet8] --> FW[gw-opn-01: OPNsense 26.7]
    FW --> INFRA[LAN-INFRA: 10.10.10.0/24 - VMnet2]
    FW --> CLIENT[LAN-CLIENT: 10.10.20.0/24 - VMnet3]
    INFRA --> W1[win-srv-01: .10 Windows Server 2025]
    INFRA --> W2[win-core-01: .11 Server Core]
    INFRA --> L1[lnx-ubt-01: .20 Ubuntu 26.04 LTS]
    INFRA --> L2[lnx-rky-01: .21 Rocky Linux 10.3]
```

## IP Address Management (IPAM)

* **`gw-opn-01`** (`10.10.10.1` / `10.10.20.1`) — OPNsense gateway, NAT, inter-subnet firewall
* **`win-srv-01`** (`10.10.10.10`) — Windows Server 2025 Desktop (DNS, DHCP, RSAT)
* **`win-core-01`** (`10.10.10.11`) — Windows Server 2025 Core (PowerShell/SSH only)
* **`lnx-ubt-01`** (`10.10.10.20`) — Ubuntu Server 26.04 LTS (Bash, UFW, services)
* **`lnx-rky-01`** (`10.10.10.21`) — Rocky Linux 10.3 (SELinux, firewalld)

## Build Status

* [x] Portfolio & documentation architecture initialized
* [ ] Base hypervisor & isolated virtual networks deployed
* [ ] OPNsense dual-subnet gateway & firewall baseline
* [ ] Automated Windows Core & cross-distro Linux provisioning
* [ ] Local AI log-triage integration (`local-ai-ops`)
