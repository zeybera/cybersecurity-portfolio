# Purr & Pour Web Application Security

The team built and deployed a reservation platform for a cat café. The goal was to let guests manage their own bookings while keeping staff operations and account administration behind server-enforced role boundaries.

## Key Work

- **Access control.** Enforced role and booking-ownership checks in Spring Security and protected account administration against self-lockout and removal of the last active administrator.
- **Authentication and sessions.** Implemented salted PBKDF2 password hashing, layered login throttling, session rotation, and CSRF protection.
- **Deployment.** Served the application over HTTPS through Nginx, isolated the API and database, and hardened the containers and deployment host.
- **Verification and delivery.** Added automated tests for authorization and security configuration. Used GitHub Actions, Dependabot, and CycloneDX for dependency checks and inventory.

## Selected Verification

- Confirmed that a customer account could not access administrator functions.
- Checked that malformed requests received a generic error and that denied requests were recorded in the security logs.
- Verified active firewall, SSH protection, and configuration auditing on the deployment host.

## Tools

Angular, Spring Boot, Spring Security, PostgreSQL, Flyway, Nginx, Docker Compose, GitHub Actions, Dependabot, and CycloneDX.

[Read the architecture and security implementation details](docs/security-implementation.md).
