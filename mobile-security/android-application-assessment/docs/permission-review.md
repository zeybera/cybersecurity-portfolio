# Android Permission Review

## Scope

The review examined twelve permissions declared by the assessed InsecureBankv2 build. Manifest inspection established the requested permissions. Relevant decompiled code provided context for network communication, SMS handling, phone information, and external storage.

This matrix describes the assessment of that build. Permission behavior depends on Android version, target SDK, runtime grants, and additional platform restrictions.

## Review Matrix

| Permission | Reviewed use or purpose | Assessment |
| --- | --- | --- |
| `INTERNET` | Communication with the banking backend | Network access was justified by the feature. HTTP in the login implementation introduced exposure of submitted data. |
| `WRITE_EXTERNAL_STORAGE` | Writing transaction information to a user-specific HTML file | Shared-storage handling of sensitive transaction data warranted review of storage location, protection, and platform access restrictions. |
| `SEND_SMS` | Sending a message during a password-change flow | The reviewed implementation included old and new password values in message content. Password-change notifications should avoid disclosing secrets. |
| `USE_CREDENTIALS` | Legacy Android account-authentication functionality | The direct backend-login flow did not establish a need for this legacy account permission. |
| `GET_ACCOUNTS` | Access to Android device-account information | A requirement for device-account access was not established for the reviewed banking features. |
| `READ_PROFILE` | Legacy access to the device owner's profile | Its legacy purpose did not establish a requirement in the reviewed features. |
| `READ_CONTACTS` | Reading contact information | The reviewed core banking functions did not establish a need for address-book access. |
| `READ_PHONE_STATE` | Phone information used in the password-change SMS flow | The code attempted to obtain a phone number. Available information and access conditions depend on platform behavior. |
| `READ_EXTERNAL_STORAGE` | Reading stored HTML transaction statements | The manifest limited this declaration to API level 18 with `maxSdkVersion`. Its declaration does not establish a grant on Android 13. |
| `READ_CALL_LOG` | Reading call-history information | A feature requirement was not established. The permission could expose communication metadata where granted. |
| `ACCESS_NETWORK_STATE` | Checking network availability | The purpose was consistent with a network-dependent application and did not itself expose traffic content. |
| `ACCESS_COARSE_LOCATION` | Access to approximate device location | A location-dependent feature was not established in the reviewed functionality. |

## Review Approach

1. Extract the permission list and SDK-related conditions from the manifest.
2. Locate corresponding API calls or application features in decompiled code.
3. Describe the data or capability involved.
4. Evaluate whether the reviewed feature justified that access.
5. Document version constraints and the limits of the available evidence.

The practical outcome was a contextual review of permissions and data handling. Manifest declarations alone did not establish that each permission was granted or that the associated operation succeeded at runtime.
