# 01 — Proxmox Infrastructure Foundation

**Status: Implemented**

## Objective

Establish a reusable virtualization platform for networking, Linux administration and infrastructure projects.

## Implementation

1. Prepared a bootable Proxmox installer using a USB drive.
2. Installed Proxmox VE on a dedicated physical host and verified browser-based management.
3. Configured a static management address outside the DHCP pool.
4. Verified the physical network uplink, Linux bridge, default route, storage and standalone node status.
5. Deployed Linux guests using both LXC and virtual machines.

## Validation

| Check | Result |
| --- | --- |
| Host management interface | Verified |
| Default route and LAN reachability | Verified |
| Storage availability | Verified |
| LXC guest deployment | Verified |
| Debian VM deployment | Verified |

Useful host inspection commands:

```bash
pveversion
ip -br addr
ip route
pvesm status
qm list
pct list
```

## Lessons learned

- Linux bridges connect guest interfaces to the physical network.
- Separate management addresses and use documented static address assignments.
- Local storage is not an independent backup; recovery testing and additional storage are planned.
