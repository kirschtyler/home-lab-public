# 02 — Local DNS with Pi-hole

**Status: Implemented**

## Objective

Provide a central DNS filtering service and resolve internal infrastructure hostnames.

## Implementation

- Deployed Pi-hole in a Debian LXC container with its own static network configuration.
- Verified that the DNS resolver and administration dashboard responded.
- Added an internal management hostname record and confirmed both explicitly directed DNS queries and the workstation's normal DNS resolution.
- Verified external domain resolution and local browser access.

Example DNS queries (replace the documentation-only hostnames with your own):

```powershell
nslookup server.example.invalid dns.example.invalid
nslookup server.example.invalid
```

## Validation

| Check | Result |
| --- | --- |
| DNS service running | Verified |
| Administration dashboard | Verified |
| External name lookup | Verified |
| Internal hostname lookup | Verified |
| Browser access by internal hostname | Verified |

## Lessons learned

DNS service availability and client resolver configuration are distinct concerns. A local DNS record is useful only if the client actually queries a resolver that hosts it. Dual-stack client behavior should be considered during validation.
