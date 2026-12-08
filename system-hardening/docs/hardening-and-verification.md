# Debian Web Server Hardening

The team hardened a lab virtual machine in stages, starting with the operating system and remote administration, then configuring Apache, MariaDB, and WordPress. Selected CIS Benchmarks provided a baseline for the host, web server, and database. WordPress and OWASP guidance informed application-specific controls.

## Controls and Evidence

| Layer | Implemented controls | Recorded verification |
| --- | --- | --- |
| Host and SSH | Restricted administrative access through sudo and prohibited direct root SSH login. Disabled temporary and unused accounts after testing. | A direct root SSH login attempt was denied. Account checks showed locked passwords and disabled interactive shells for retired accounts. |
| Network and updates | Applied a default-deny inbound nftables policy with explicit allowances for required traffic. Configured automatic security updates and checked the AppArmor baseline. | Checked firewall syntax and active rules, reviewed listening services, and confirmed AppArmor was active with profiles loaded. |
| Apache and HTTPS | Disabled unneeded modules, limited server information in responses, and added browser security headers. Redirected HTTP to HTTPS using a self-signed lab certificate. | Apache configuration checks passed. The team reviewed response headers and confirmed the HTTP redirect. |
| Web application firewall | Configured ModSecurity with the OWASP Core Rule Set in blocking mode. | A controlled test request was rejected and the audit log recorded the block. |
| MariaDB | Bound the service to the local interface and created a dedicated WordPress database account with grants limited to the application's database. | Checked the listening address and reviewed the assigned database grants. |
| WordPress | Restricted permissions on sensitive configuration, blocked XML-RPC access, and reviewed the use of administrative roles. Configured a Fail2Ban login filter. | Confirmed restrictive configuration permissions and denial of XML-RPC access. The Fail2Ban filter recognized a simulated failed login entry and ignored a simulated successful entry. |

## Verification Scope

The checks covered the configured lab system and selected controls. The TLS certificate was self-signed, the AppArmor check covered the existing profiles, and the documented Fail2Ban filter check used simulated log entries. The CIS recommendations served as a baseline for the selected controls.
