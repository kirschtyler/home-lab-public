# 03 — Infrastructure Availability Monitoring

**Status: Implemented for availability monitoring**

## Objective

Deploy monitoring that detects service outages and delivers actionable recovery notifications.

## Implementation

- Created a dedicated Debian VM with static networking.
- Installed Docker Engine and Docker Compose, and verified the container runtime.
- Deployed Uptime Kuma with persistent SQLite-backed application storage.
- Configured checks for gateway reachability, internet connectivity, DNS, infrastructure management and the DNS administration dashboard.
- Integrated ntfy mobile push notifications and later added a VPN monitor.

## Controlled outage experiment

Created a temporary HTTP test container and a dedicated monitor rather than interrupting production-style lab services. Stopped the test container to trigger an outage, restored it to trigger recovery, and confirmed both notifications arrived automatically on the mobile device.

Useful runtime commands:

```bash
docker compose ps
docker ps -a
```

The temporary container was removed and the monitoring container remained healthy. Removal of the temporary dashboard monitor was not independently verified.

## Troubleshooting

| Symptom | Resolution |
| --- | --- |
| DNS failed following a static-address change | Restored a working persistent resolver and verified package downloads |
| Internal DNS monitor showed down | Directed the DNS monitor to the internal resolver rather than an external resolver |
| Mobile push required manual refresh | Reinstalled the mobile app; automatic outage and recovery delivery then worked |

## Limitations

The monitoring VM shares the physical host with its targets. Independent monitoring, host resource metrics and NAS-backed recovery testing remain planned. A VPN monitor showing up does not by itself prove that an external client can reach all exposed services.
