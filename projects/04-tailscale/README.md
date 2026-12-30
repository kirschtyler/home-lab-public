# 04 — Secure Remote Access with Tailscale

**Status: Operational; further security validation pending**

## Objective

Enable authenticated access to selected lab services from external networks without deliberately exposing administration interfaces through public port forwarding.

## Implementation

- Provisioned a dedicated Debian VM with a static address.
- Installed Tailscale using its signed package repository and authenticated authorized client devices.
- Enabled IPv4 forwarding and configured individual host routes for the hypervisor, DNS and monitoring services rather than the entire LAN.
- Approved the selected routes and configured service-specific access rules.
- Removed the initial broad access rule and verified that permitted services remained reachable from a phone on an external network.

```mermaid
flowchart LR
    C["Authorized client"] --> T["Authenticated Tailscale overlay"]
    T --> V["Linux subnet router"]
    V --> H["Host management"]
    V --> D["DNS"]
    V --> M["Monitoring"]
```

## Validation

| Check | Result |
| --- | --- |
| VPN service and IPv4 forwarding | Verified |
| External mobile connectivity | Verified |
| Broad access rule removed | Verified |
| Permitted service access after rule change | Verified by owner |
| VPN availability monitor | Up, owner confirmed |
| Exact protocol selectors and denied-port test | Pending |
| Dedicated remote DNS and client revocation tests | Pending |
| External Wi-Fi specifically | Pending |

## Troubleshooting and lessons learned

An APT repository list was mistakenly written into the signing keyring. The fix was to restore the correct signed keyring and repository list, rather than disabling package verification.

Narrow route advertisements and scoped policies reduce unnecessary access. Positive connectivity tests do not establish that unauthorized access is blocked; negative tests and revocation validation remain necessary. Maintain an independent local management path during policy changes.
