# ADB Inspection Workflow

The application assessment used ADB to discover installed packages, extract APKs, inspect logs, and access data in the authorized lab environment.

The commands below summarize the workflow using public training-package names. Environment-specific installation paths are obtained from the emulator.

## Package Discovery and Extraction

```bash
adb devices
adb shell pm list packages
adb shell pm path jakhar.aseem.diva
```

The package-path command returns the installed APK location. The extraction step uses that returned location:

```bash
adb pull <installed-apk-path> diva.apk
```

`<installed-apk-path>` is a substitution point for the location returned by `pm path`.

The extracted APK was opened in JADX. An additional decompilation route used dex2jar followed by JD-GUI.

## Log and Application-Data Inspection

```bash
adb logcat -s diva-log
adb shell run-as jakhar.aseem.diva pwd
adb shell run-as jakhar.aseem.diva ls -la
adb shell run-as jakhar.aseem.diva ls -la shared_prefs
```

Filtered logs exposed a synthetic input recorded by the DIVA logging exercise. Directory inspection located preference files and other stored test data. Subsequent file reads and database inspection were documented in the assessment.

The private-data workflow depended on a debuggable training application and authorized ADB access. Successful use of these commands in the lab does not establish access to arbitrary installed applications.

## Evidence Handling

Public examples retain package names and command structure. Actual test credentials, device identifiers, local installation paths, and raw output containing sensitive fields are omitted.
