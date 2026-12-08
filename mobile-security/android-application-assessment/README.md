# Android Application Security Assessment

Team-based security assessment of deliberately vulnerable Android applications using APK extraction, static analysis, manual code review, and selected runtime tests.

**Status:** Completed lab assessment

**Environment:** Android 13 emulator with DIVA, InsecureShop, AndroGoat, Allsafe, and InsecureBankv2

## Key Work

- Extracted installed APKs with ADB and inspected manifests and decompiled code.
- Validated MobSF and APKHunt findings against component reachability and application behavior.
- Tested insecure logging, local storage, SQL query handling, WebView behavior, and TLS certificate validation.
- Reviewed twelve Android permissions against manifest declarations and relevant code paths.
- Documented attack prerequisites, evidence limits, impact, and remediation recommendations.

## Selected Results

- Retrieved synthetic data from application logs and multiple local storage formats.
- Demonstrated SQL query manipulation and local file loading through a WebView.
- Reproduced acceptance of an invalid TLS certificate in an InsecureShop WebView.
- Identified unsafe intent handling, broad file-sharing configuration, exposed components, weak cryptographic choices, and debug configuration.
- Distinguished code-supported findings from behavior reproduced at runtime.

## Tools

ADB, Android Emulator, JADX, dex2jar, JD-GUI, MobSF, APKHunt, Docker, and Docker Compose.

## Assessment Scope

Results reflect the tested application builds and authorized lab environment. Findings that were not reproduced at runtime are identified as static or code-review observations in the technical documentation. Remediation implementation and regression testing were outside the assessment scope.

## Technical Documentation

- [Detailed assessment findings and remediation](docs/assessment-details.md)
- [ADB inspection workflow](docs/adb-workflow.md)
- [Android permission review](docs/permission-review.md)
