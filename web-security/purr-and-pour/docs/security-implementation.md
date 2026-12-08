# Purr & Pour Security Implementation

The team implemented security controls across the application, delivery pipeline, and deployment host. The project report used the OWASP Top 10:2025 to organize the controls and applied defense in depth across those layers.

## Application and Data

| Area | Implementation |
| --- | --- |
| Authorization | Spring Security enforced route and method permissions. Customers could manage only their own bookings. The application rechecked account status and roles for active sessions. |
| Account administration | Administrators could manage user roles and account status. Backend rules prevented self-lockout and protected the last active administrator. |
| Authentication | Passwords were stored as salted PBKDF2 hashes. The application and reverse proxy applied login throttling. |
| Session and CSRF protection | The application rotated the session identifier at sign-in, invalidated sessions at logout, and validated CSRF tokens on state-changing requests. Deployed session cookies used Secure, HttpOnly, and SameSite attributes. |
| Input and error handling | Parameterized database queries, server-side validation, and Angular text rendering reduced injection exposure in the documented paths. The API returned generic errors for malformed requests. |
| Schema integrity | Flyway versioned database migrations, and the backend validated the schema at startup. |

## Deployment and Supply Chain

- Nginx terminated TLS, redirected HTTP to HTTPS, and set HSTS and browser security headers. Application and database traffic used separate container networks, with only Nginx exposed for web access.
- The frontend and backend containers used read-only root filesystems and restricted privileges. The team configured a default-deny host firewall, Fail2ban for SSH, and auditd for changes to selected configuration files.
- GitHub Actions ran backend tests and frontend dependency checks and generated CycloneDX software bills of materials. Dependabot proposed dependency updates for review.

## Verification and Scope

- The repository includes automated tests for authorization, security headers, session behavior, and login throttling.
- On the deployed application, the team observed server-side denial of customer access to administrator functions and generic API errors for malformed input. Backend logs recorded rejected requests.
- On the deployment host, the team checked active firewall, SSH protection, and configuration audit rules. Security events were reviewed manually.
