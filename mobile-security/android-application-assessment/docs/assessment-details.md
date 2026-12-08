# Android Application Assessment: Technical Details

A team assessment of deliberately vulnerable Android applications using device-based APK extraction, static analysis, manual code review, and selected runtime tests.

**Status:** Completed lab assessment. Remediation implementation and regression testing were outside the assessment scope.

## Environment and Scope

| Item | Assessment environment |
| --- | --- |
| Device | Pixel 6a Android emulator |
| Operating system | Android 13 |
| Test applications | DIVA, InsecureShop, AndroGoat, Allsafe, and InsecureBankv2 |
| Package acquisition | APKs extracted from applications installed on the emulator |
| Analysis tools | ADB, JADX, dex2jar, JD-GUI, MobSF, and APKHunt |
| Scanner execution | Docker and Docker Compose |

The documented work covers selected application features and code paths. Results reflect the tested application builds, emulator configuration, and available evidence.

## Assessment Workflow

```mermaid
flowchart TD
    A[Installed applications] --> B[ADB package discovery and APK extraction]
    B --> C[Manifest and decompiled code inspection]
    B --> D[MobSF and APKHunt scans]
    C --> E[Manual review of relevant findings]
    D --> E
    E --> F[Selected runtime tests]
    E --> G[Evidence and prerequisite documentation]
    F --> G
    G --> H[Impact assessment and remediation recommendations]
```

Package discovery and APK extraction preserved the connection between the installed application and the code under review. Manual inspection then traced scanner alerts to the relevant manifest entry, method, or data flow. Runtime tests were performed for selected findings using synthetic inputs.

The [ADB workflow](docs/adb-workflow.md) records the package-extraction and inspection commands used in this process.

## Practical Exercises

Eight DIVA exercises were documented across the following areas. The four storage exercises share a plaintext-storage theme and demonstrate different storage mechanisms.

| Area | Work performed | Observed result |
| --- | --- | --- |
| Insecure logging | Entered synthetic payment data and inspected filtered application logs | Test input appeared in plaintext |
| Hardcoded secret | Located a vendor key in decompiled code and tested it in the application | The application accepted the embedded key |
| SharedPreferences storage | Inspected the application's preferences file through authorized ADB access | Synthetic credentials were readable in XML |
| SQLite storage | Copied and examined the application database | Synthetic credentials were readable in a table |
| Temporary file storage | Located and read a generated file in the application data directory | Synthetic credentials were readable in plaintext |
| External storage | Reviewed the write operation and inspected the resulting file after adjusting lab permissions | Synthetic credentials were readable in shared storage |
| SQL injection | Manipulated a search query and inspected returned records | Records could be retrieved beyond the intended search constraint |
| WebView local file loading | Supplied a local file URI through the application's URL field | The WebView displayed a private application file containing test data |

Access to private application data in the ADB tests relied on the lab's authorized access and the target's debug configuration. External-storage behavior depended on Android permissions and storage restrictions.

## Static Findings and Validation

The original assessment documented eight primary static findings. The table records the evidence level for each and avoids implying that all potential consequences were demonstrated.

| Application | Finding | Evidence and result |
| --- | --- | --- |
| InsecureShop | Incoming intent returned through an exported activity, combined with broad FileProvider paths | Static review identified an unsafe file-sharing path. File reads and writes through the proposed attack were not demonstrated. |
| InsecureShop | Nested intent forwarded without destination validation | Code inspection identified forwarding into an internal activity. A complete external invocation was not demonstrated. |
| AndroGoat | Unsalted MD5 used for PIN hashing | Hash generation, preference storage, and comparison were identified in code. Offline PIN recovery was not performed. |
| AndroGoat | Debug configuration enabled | The manifest and build configuration confirmed a debuggable build. The impact analysis considered authorized local access. |
| Allsafe | Exported content provider without a declared access permission or visible caller checks | Code exposed query, insert, update, and delete operations on notes. Cross-application database access was not tested. |
| Allsafe | AES-ECB used for user-supplied text | The encryption method and its UI call path were confirmed. Access to another user's ciphertext was not established. |
| InsecureShop | TLS certificate errors accepted by a WebView | Code review identified the permissive handler. A test page with an invalid certificate loaded without a security prompt. |
| Allsafe | Exported recording service without visible caller authorization | Code connected service startup to microphone recording. Successful external triggering and access to an audio file were not demonstrated. |

An additional InsecureShop WebView review identified JavaScript and universal access from file URLs together with insufficient URI-scheme validation. It was retained as supplementary analysis because of its overlap with the DIVA local-file-loading exercise.

## Permission Review

Twelve permissions in InsecureBankv2 were examined for functionality, necessity, and potential exposure. The review connected manifest entries with relevant code paths where available.

Examples included HTTP use in login code, password content passed to an SMS function, and transaction records written to external storage. Legacy permission behavior and Android-version constraints were considered separately from permission names.

The [permission review](docs/permission-review.md) contains the detailed matrix.

## Alert Triage and Risk Assessment

Three additional observations were retained with limited or unestablished security impact:

- A root-related method contained a `su` invocation, while the inspected button called a different root-check method. Invocation of the `su` method was not established in the reviewed flow.
- A generated code was copied to the clipboard. Its use in an authentication or payment flow was not established.
- A non-cryptographic random generator was found in an analytics class. Security-sensitive use of that value was not established, so the alert was treated as a possible false positive.

The original report used CVSS v4.0. Review feedback identified attack-vector assumptions that required correction. Reuse of the numerical ratings requires a fresh review of each attack path. This summary records the observed behavior and assumptions without republishing the historical scores.

## Remediation Recommendations

| Finding area | Recommended control |
| --- | --- |
| Exported components | Limit external exposure and validate authorization at component entry points |
| Intent handling | Validate destinations and payloads before forwarding or returning intents |
| File sharing | Restrict provider paths and grants to the files required by the feature |
| Sensitive data | Minimize retention and apply appropriate protection to necessary local data |
| SQL queries | Use parameterized queries instead of concatenating user input |
| WebView navigation | Validate URI schemes and destinations and restrict file access |
| Certificate handling | Cancel connections on certificate validation errors |
| PIN storage | Use a purpose-built slow password-hashing scheme with a unique salt, while accounting for the limited PIN search space |
| Encryption | Use authenticated encryption with correct nonce management |
| Release configuration | Disable debugging in production builds |

These controls were proposed during the assessment. Implementation validation was outside the assessment scope.

## Outcomes

The project produced a documented connection between scanner alerts, application code, and selected runtime observations. It also exposed limitations that affect interpretation: Android-version behavior, caller permissions, component reachability, and the difference between a potentially unsafe API and a demonstrated security impact.

The work provides practical examples of Android security analysis, evidence collection, finding triage, and technical reporting.
