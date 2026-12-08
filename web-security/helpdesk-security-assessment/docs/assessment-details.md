# Helpdesk Assessment Details

## Scope and Method

The team tested the web interface and API in a local Docker environment with synthetic tickets, comments, and internal notes. The assessment used standard-user, support-agent, and administrator accounts. The team compared browser behavior, HTTP responses, and application state across roles. It also reviewed the npm lockfile and npm audit output and used container logs to corroborate the observed backend interruption.

## Findings and Recommendations

| Finding | Evidence and impact | Recommended control |
| --- | --- | --- |
| Account enumeration | The team observed distinguishable registration responses for existing and unused addresses. An unauthenticated visitor could infer account existence. The team rated the finding low. | Return equivalent responses and follow-up behavior for both cases. Complete registration through email verification. |
| Account lockout | A test account was temporarily unable to sign in with valid credentials after failed sign-in attempts. Another account remained usable. The team rated the finding low to medium. | Retain throttling and evaluate progressive delays or additional verification against both password guessing and lockout abuse. |
| Backend availability | The lockfile resolved `body-parser` to version 2.3.0, which is affected by CVE-2026-111181. During local testing, the proxy reported a backend error, the process exited, and the container restarted. The team reproduced the interruption and rated the finding high. | Upgrade to a patched release and verify the resolved version in the lockfile. Version 2.4.0 contains the fix for the 2.x release line. |

The observed backend interruption occurred during an authenticated test. The unauthenticated comparison produced no observed crash in this deployment.

## Other Observed Results

- **Access control.** The application denied the tested cross-account ticket and comment requests and blocked the tested privileged actions for standard users. Internal notes were withheld from the standard user view.
- **Sessions and CSRF.** The session identifier changed at login, and the application rejected the previous session after logout. The tested comment action required a valid CSRF token.
- **Input handling.** The selected SQL injection checks produced no observed bypass or unauthorized change. The tested stored XSS inputs rendered as text without observed script execution.
- **Security configuration.** The team observed security headers and cache restrictions on API responses. The tested external origin was denied, and error responses did not disclose internal details. The team recorded an informational observation about unnecessary HTTP method support on the static landing page.

These observations apply to the scenarios and local deployment tested.
