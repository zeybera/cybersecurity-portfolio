# Purr & Pour Web Application Security

The team built Purr & Pour with Angular, Spring Boot, and PostgreSQL. The deployment goal was to serve the application over HTTPS while keeping the API and database off the public interface.

## Security Controls

- **Transport.** Nginx redirected HTTP to HTTPS and proxied application traffic.
- **Service exposure.** The Spring Boot API and PostgreSQL database had no publicly exposed ports in the deployment configuration. Browser requests reached the API through Nginx.
- **Dependency management.** The team used Dependabot for dependency updates and CycloneDX to generate a software bill of materials. GitHub Actions supported project automation.

## Tools

Angular, Spring Boot, PostgreSQL, Nginx, Docker Compose, GitHub Actions, Dependabot, and CycloneDX.
