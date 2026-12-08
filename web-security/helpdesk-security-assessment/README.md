# Helpdesk Security Assessment

The team assessed whether a helpdesk application and its API enforced access boundaries between users, support agents, and administrators. The assessment combined black-box testing in a local environment with a dependency review.

## Key Work

- Checked access to tickets, internal notes, and administrative functions across user roles.
- Reviewed registration, login throttling, session handling, and CSRF protection. Tested selected inputs for SQL injection and stored XSS.
- Used HTTP responses, browser observations, and local container logs to record results.

## Selected Findings

- **Account enumeration.** Registration responses revealed whether a supplied email address was already registered.
- **Account lockout.** Failed sign-in attempts temporarily prevented a test user from signing in with the correct password.
- **Backend availability.** The dependency review identified a vulnerable `body-parser` release. A local test caused the backend process to exit and its container to restart.

## Tools

Browser Developer Tools, cURL, Docker Compose, and npm audit.

[Read the assessment details](docs/assessment-details.md).
