# Mobile Device Management Policy Evaluation: Technical Details

Evaluation of SOTI MobiControl configuration options for mobile-device security and business-data management.

**Status:** Completed trial-console evaluation. The scope covers console configuration and documented capabilities; it does not claim device-level enforcement validation.

## Objectives

- Inspect enrollment and management options across device platforms.
- Examine restrictions for screenshots, backups, and managed-data sharing.
- Review application-distribution and Microsoft 365 integration settings.
- Investigate compliance criteria and potential responses to compromised devices.
- Record which conclusions came from console inspection and which required vendor documentation.

## Evaluation Method

A SOTI MobiControl trial administration console was used to inspect enrollment workflows, profile settings, application policies, and compliance options. Screenshots in the original evaluation recorded the settings that were visible.

An Android emulator was used for an enrollment attempt that did not succeed. The resulting evidence scope is limited to console-level observations and selected vendor-documented capabilities.

## Configuration Areas Reviewed

| Area | Console observation or documented capability | Validation limit |
| --- | --- | --- |
| Platform options | Enrollment selections included Android Enterprise, Apple platforms, Windows, macOS, Linux, and ChromeOS | Platform enrollment and management behavior were not tested across those systems |
| Android enrollment | Agent-based enrollment, enrollment IDs or URLs, and INI/APK options were inspected | Emulator enrollment did not complete |
| Apple enrollment | Device and user enrollment options, registration URL, and QR code were inspected | Enrollment was not executed |
| Screenshot restrictions | Android and iOS profile settings exposed screen-capture controls | Restriction enforcement was not tested |
| Business and personal separation | Android Work Profile and Corporate Personal options were inspected; Apple settings exposed managed-to-unmanaged data-sharing restrictions | Data separation and transfer restrictions were not tested on a device |
| Backup restrictions | Android backup-service controls and Apple iCloud backup/synchronization controls were inspected | Backup behavior was not tested |
| Microsoft 365 integration | Configuration fields for Microsoft Entra application details and authentication were inspected | Tenant integration and sign-in were not completed |
| Application distribution | Android managed Google Play and enterprise-app options, Apple app-management options, and Windows package listings were inspected | Installation on managed devices was not performed |
| Compliance | Play Integrity and an OS-security criterion were inspected, together with notification and email-access response options | The exact mapping to root/jailbreak detection remained partly unclear |
| Remote wipe | Vendor documentation described wipe support | The action was not available for testing without a successfully enrolled device |

## Results

The evaluation identified configuration paths for controls relevant to a BYOD scenario: separating managed data, limiting transfers to unmanaged applications, restricting backups and screenshots, and distributing business applications.

Microsoft 365 integration required additional application registration and tenant configuration. Remote wipe and device-level validation depended on successful enrollment. Root/jailbreak handling was partially supported by console observations and supplemented with vendor documentation.

## Skills Demonstrated

- Navigation and evaluation of an enterprise mobile-management console.
- Review of device enrollment and management-mode choices.
- Analysis of work-profile separation and managed-data sharing.
- Inspection of application policies, backup restrictions, and compliance responses.
- Documentation of deployment prerequisites and evidence limits.

## Reference

- [SOTI MobiControl documentation: device wipe](https://soti.net/mc/help/v2025.1/en/console/data/wiping/wipe.html)
