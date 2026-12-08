# System Hardening

The team built and hardened a Debian 13 server running WordPress, Apache, and MariaDB in a controlled lab. The goal was to keep the application usable while reducing network exposure and limiting privileges across the host, web server, database, and application.

## Key Work

- Applied selected CIS Benchmark recommendations for Debian, Apache, and MariaDB. Used WordPress and OWASP guidance for application-specific controls.
- Restricted SSH administration, configured a default-deny nftables firewall, enabled automatic security updates, and verified the AppArmor baseline.
- Reduced the Apache module set, enforced HTTPS, and configured ModSecurity with the OWASP Core Rule Set.
- Restricted MariaDB to local connections and granted the application account access only to its own database. Hardened WordPress file permissions and reviewed application roles.

## Selected Verification

- Confirmed that direct root SSH login was denied and that temporary accounts could no longer log in interactively.
- Verified that Apache redirected HTTP requests to HTTPS and that the web application firewall blocked a test request and recorded the event.
- Confirmed that MariaDB listened only on the local interface and that WordPress configuration files had restrictive permissions.

## Tools

Debian, OpenSSH, nftables, Fail2Ban, AppArmor, Apache, ModSecurity, MariaDB, WordPress, and WP-CLI.

[Read the implementation and verification details](docs/hardening-and-verification.md).
