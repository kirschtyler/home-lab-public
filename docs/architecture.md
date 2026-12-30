# Architecture

## Infrastructure design

The lab uses a standalone virtualization host connected to a managed Ethernet switch and internet gateway. Linux virtual machines and containers provide isolated service environments. The design emphasizes independent service administration, repeatable deployment, monitoring and controlled remote access.

| Component | Responsibility |
| --- | --- |
| Virtualization platform | Hosts Linux VMs and LXC containers |
| Managed switch | Local network connectivity; VLAN migration planned |
| Gateway | Internet connectivity and current DHCP service |
| DNS service | Filtering and internal hostname resolution |
| Monitoring VM | Availability checks and mobile notifications |
| VPN VM | Authenticated routing to selected internal services |
| Reverse proxy VM | Central HTTP entry point; internal TLS planned |
| Administrative workstation | SSH management, Git and Linux tooling through WSL |

## Logical traffic flow

```mermaid
flowchart LR
    A["Admin workstation"] --> S["Managed switch / LAN"]
    I["Internet gateway"] --- S
    S --- B["Virtualization host / Linux bridge"]
    B --> D["DNS container"]
    B --> M["Monitoring VM"]
    B --> V["VPN VM"]
    B --> N["NGINX VM"]
    T["Authorized remote clients"] --> V
    V --> D
    V --> M
    V --> H["Host management"]
    N --> M
```

## Design decisions and tradeoffs

- Dedicated service guests keep configurations separate and make migrations easier to reason about.
- Static service addresses are kept outside the DHCP pool; duplicate-address detection is performed before assignment.
- Monitoring and VPN guests use an independent DNS resolver to avoid making Pi-hole their only path to updates.
- Remote routing advertises individual service-host routes rather than the entire LAN.
- NGINX is configured directly for experience with Linux service administration, headers, logging and TLS rather than using a graphical proxy manager.
- The current design has a single physical host; monitoring cannot independently alert on loss of that host. Additional compute, backup storage and power resilience are planned.
- VLAN segmentation is paused until console-based switch management is available. No live VLAN migration has been performed.

This is a simplified logical diagram; no actual addressing, account details, hardware identifiers, or port assignments are included.
