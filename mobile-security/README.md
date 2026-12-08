# Mobile Security

Two practical projects covering Android application assessment and enterprise mobile-device management in controlled lab environments.

## Projects

| Project | Focus | Status |
| --- | --- | --- |
| [Android Application Security Assessment](android-application-assessment/README.md) | APK analysis, runtime testing, Android components, storage, WebViews, cryptography, and permissions | Completed team assessment |
| [Mobile Device Management Policy Evaluation](mdm-policy-evaluation/README.md) | SOTI MobiControl, enrollment, work profiles, application distribution, and compliance controls | Completed trial-console evaluation |

## Technical Highlights

- Extracted and inspected Android application packages using ADB and JADX.
- Validated automated findings from MobSF and APKHunt through manual code review.
- Reproduced selected storage, SQL query, WebView, and TLS validation issues using synthetic test data.
- Reviewed Android permissions against manifest declarations and relevant code paths.
- Evaluated mobile-management controls for business-data separation, backups, screenshots, application distribution, and compliance.

## Tools and Technologies

Android Studio, Android Emulator, ADB, JADX, dex2jar, JD-GUI, MobSF, APKHunt, Docker, Docker Compose, CVSS v4.0, and SOTI MobiControl.

Detailed evidence, findings, validation limits, and remediation recommendations are available through the linked project pages.
