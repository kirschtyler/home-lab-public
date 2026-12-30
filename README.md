# Home Lab | Infrastructure & Cloud Engineering

A hands-on infrastructure lab focused on Linux administration, networking, virtualization, automation, and cloud security. The goal is to design, deploy, troubleshoot, and document services using practices that translate to enterprise environments.

## Project overview

| Project | Technology | Status |
| --- | --- | --- |
| [Virtualization foundation](projects/01-proxmox/README.md) | Proxmox VE, Linux bridges | Implemented |
| [Network DNS](projects/02-pihole/README.md) | Pi-hole, Debian LXC | Implemented |
| [Availability monitoring](projects/03-monitoring/README.md) | Uptime Kuma, Docker, ntfy | Implemented |
| [Secure remote access](projects/04-tailscale/README.md) | Tailscale, subnet routing | Operational; additional security validation pending |
| [Reverse proxy and TLS](projects/06-reverse-proxy/README.md) | NGINX, Debian, OpenSSL | HTTP reverse proxy deployed; TLS in progress |

## Architecture

```mermaid
flowchart TD
    R["Authorized remote client"] --> V["VPN subnet router"]
    C["Local administrative workstation"] --> L["Managed local network"]
    V --> L
    L --> P["Virtualization platform"]
    P --> D["DNS service"]
    P --> M["Monitoring VM"]
    P --> V
    P --> N["Reverse proxy VM"]
    N --> M
    M --> A["Mobile alert delivery"]
    M -. availability checks .-> D
    M -. availability checks .-> V
```

The diagram is a conceptual view; actual network addressing and physical port mappings are intentionally omitted.

## Demonstrated skills

- Provision and administer Linux VMs and containers on Proxmox.
- Configure static networking, DNS resolution, and Linux bridges.
- Deploy containerized availability monitoring and validate mobile outage and recovery alerts.
- Implement authenticated remote access with scoped subnet routes and service permissions.
- Configure NGINX virtual hosts, reverse proxy headers, and WebSocket forwarding.
- Maintain infrastructure documentation and reproducible example configurations in version control.

## Documentation

- [Architecture and design decisions](docs/architecture.md)
- [Technology stack](docs/technology-stack.md)
- [Roadmap](roadmap.md)

## Security and publication

This repository is a sanitized portfolio, not a live configuration export. Names, addresses and service configuration values in examples are fictional placeholders. Credentials, certificate private keys, device identifiers, account identifiers, network addresses, private configuration history and unsanitized screenshots are not published. Every project distinguishes completed work from planned improvements.
