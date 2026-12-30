# 06 — NGINX Reverse Proxy and TLS

**Status: HTTP proxy deployed; TLS and additional services in progress**

## Objective

Build a centrally managed web entry point and gain practical experience with Linux web server configuration, HTTP forwarding, WebSockets, PKI and TLS termination.

## Implementation

- Provisioned a dedicated headless Debian VM and configured static networking.
- Installed NGINX directly using the package manager.
- Verified the welcome page, installed version and configuration syntax.
- Created a hostname-based virtual host forwarding requests to an existing monitoring service.
- Configured forwarded client/protocol headers and WebSocket upgrade headers.
- Added an internal DNS record pointing to the proxy, not directly to the backend.
- Verified monitoring dashboard access through the proxy.
- Prepared an Ubuntu LTS WSL 2 administrative workstation for future certificate management.

## Example configuration

The [sanitized virtual host example](nginx/monitor.conf.example) illustrates the design. It is intentionally not a live configuration: replace the fictional hostname and backend destination before use.

```bash
nginx -v
nginx -t
systemctl reload nginx
```

The commands show the installed version, test syntax and reload a validated configuration. Run the relevant commands with administrative privileges.

## Validation

| Check | Result |
| --- | --- |
| Static networking and DNS resolver | Verified |
| NGINX welcome page | Verified |
| Configuration syntax | Passed |
| HTTP monitoring dashboard through proxy | Verified |
| WebSocket header configuration | Verified |
| HTTPS and trusted certificate | Pending |
| Additional proxy hosts, remote proxy access and monitoring | Pending |

## Next steps

Create a private CA using OpenSSL on the administrative workstation. Generate and retain the server key on the proxy, sign a CSR using the separate CA, and distribute only public certificate material. Verify trust and redirects before treating the service as secure. Client-to-proxy TLS does not encrypt an HTTP backend connection.

The HTTP deployment is a learning milestone, not a claim of end-to-end encrypted traffic.
