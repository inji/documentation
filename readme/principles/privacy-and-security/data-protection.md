# Data Protection

Inji is an open-source verifiable credentials stack. It supports issuance, storage, presentation and verification of digital credentials. Its data protection approach combines platform-backed key storage, protection of wallet data, secure communication for supported offline sharing, cryptographic credential validation, and privacy controls such as holder consent and selective disclosure.

* Platform-backed key storage: the mobile wallet uses Android Keystore and iOS Keychain/Secure Enclave capabilities through dedicated secure-keystore libraries.
* Protection of stored wallet data: describes device hardware-backed secure storage. Automated code analysis further reports AES-GCM encryption and integrity checks; these details must be confirmed against the release being assessed.
* Secure offline presentation: Tuvali documents ephemeral X25519 key exchange, HKDF key derivation and AES-256-GCM encryption for BLE-based wallet-to-verifier transfer.
* Credential privacy: the wallet includes user consent in sharing flows and supports selective disclosure for IETF SD-JWT credentials.
* Credential authenticity and status: wallet and verifier components perform cryptographic validation and, where supported by the credential and configuration, status and expiry checks.

## Inji architecture and trust boundaries

Inji separates credential issuance, holder-side storage and presentation, and verifier-side validation.&#x20;

| **Component**        | **Role in the credential lifecycle**                                                                            |
| -------------------- | --------------------------------------------------------------------------------------------------------------- |
| Inji Certify         | Issues and digitally signs credentials.                                                                         |
| Inji Wallet – Mobile | Allows individuals to download, hold, manage, share and verify credentials.                                     |
| Inji Web             | Provides a browser-based wallet experience.                                                                     |
| Mimoto               | Backend service supporting wallet operations and configuration.                                                 |
| Inji Verify          | Supports verification of credentials presented by holders.                                                      |
| Supporting libraries | Provide keystore access, BLE sharing, OpenID4VCI/OpenID4VP, QR handling, credential rendering and verification. |

Standards and specifications used to build include W3C Verifiable Credentials, OpenID for Verifiable Credential Issuance (OpenID4VCI), OpenID for Verifiable Presentations (OpenID4VP), IETF SD-JWT and ISO/IEC 18013-5 for mobile driving licence (mDL) use cases.

## Key management and platform-backed storage

### Android

The secure-keystore Android library creates and manages cryptographic keys through Android Keystore. Its documented capabilities include checking hardware-keystore availability, generating symmetric keys for encryption/decryption, generating RSA or elliptic-curve key pairs, signing data, generating HMAC keys and removing keys.

| **Capability**                 | **Purpose**                                                          |
| ------------------------------ | -------------------------------------------------------------------- |
| Hardware support check         | Checks whether the device supports a hardware-backed keystore.       |
| Symmetric key generation       | Creates a key for encryption and decryption.                         |
| Asymmetric key-pair generation | Creates RSA or EC (P-256) key pairs for signing.                     |
| Encryption / decryption        | Performs cryptographic operations using a key stored under an alias. |
| Signing                        | Signs data using a stored key and selected signing algorithm.        |
| HMAC operations                | Creates HMAC keys and calculates HMAC signatures.                    |
| Key removal                    | Removes an individual key or all keys managed by the library.        |

Authentication-related parameters allow key use to be gated by user authentication, such as biometric or device-credential authentication, where configured and supported by the device.

### iOS

The secure-keystore-ios-swift library is described as using iOS Keychain and Secure Enclave capabilities for key storage and cryptographic operations, including encryption, decryption and data signing. The exact protection level depends on key type, device support and implementation configuration.

### Wallet-level authentication controls

This describes the following controls:

* Private keys are stored using Android Keystore or iOS Secure Enclave capabilities and are described as non-exportable and protected from tampering.
* The application requires biometric or passcode authentication on app opening or after a configured session timeout.
* Supported biometric mechanisms include Android biometrics and Apple Face ID / Touch ID.
* Inji Mobile resets itself if the device's biometric enrolment changes.

## Protection of data&#x20;

The verified credentials are stored using the device's hardware-based secure keystore. The source material's automated code analysis additionally reports an AES-GCM-based storage design, including a master encryption key held in the platform keystore and integrity checks associated with stored credential files. These low-level details should be verified against the exact mobile application release before being used as an audit assertion.

| **Area**                     | **Implementation**                                                                                                                                                                             |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Encryption                   | AES-256-GCM, with a random 12-byte IV per encryption and an authentication tag.                                                                                                                |
| Key protection               | A master encryption key is reported to be held in the platform keystore, with biometric protection when enabled.                                                                               |
| Protected data               | Analysis reports encryption of credential metadata, authentication context, cached issuer configuration and large credential files; application settings are described as partially encrypted. |
| Integrity / tamper detection | HMAC-SHA256/512 values are reported to be stored with credential files. A mismatch is described as causing the credential to be treated as corrupted and a telemetry event to be raised.       |
| Key invalidation             | Biometric enrolment changes can invalidate the Android key, requiring encrypted storage to be regenerated.                                                                                     |

## Protection of data in transit

### Offline presentation over Bluetooth Low Energy

The Tuvali library implements an OpenID4VP-based proximity presentation flow over Bluetooth Low Energy (BLE). The encrypted channel uses ephemeral key agreement, key derivation and authenticated encryption.

| **Stage**               | **Mechanism for Tuvali**                                                                |
| ----------------------- | --------------------------------------------------------------------------------------- |
| Ephemeral key agreement | An ephemeral key pair using the X25519 curve.                                           |
| Key agreement method    | Elliptic Curve Key Agreement – Diffie-Hellman (ECKA-DH), as referenced to BSI TR-03111. |
| Key derivation          | HKDF, as specified in RFC 5869.                                                         |
| Data encryption         | AES-256-GCM, as specified in NIST SP 800-38D.                                           |

### Online issuance and presentation

Online issuance and presentation use OpenID4VCI and OpenID4VP flows. The validation of signed authorization requests in OpenID4VP. The reviewed source material does not establish transport-layer security configuration for every deployment. Adopters must configure and validate HTTPS/TLS, certificate management, endpoint exposure, secrets handling and relevant infrastructure controls in their own environments.

### QR-based sharing

The PixelPass libraries generate and decode QR codes containing credential data. The reviewed sources describe QR encoding and transport, not encryption of the QR payload. QR content should therefore be treated as readable by anyone who can scan or otherwise obtain it, unless an additional protection mechanism is applied by the relevant flow.

## Privacy-preserving credential handling

### Holder consent

This states that sharing methods include a user-consent step. The holder chooses which credentials to download and share. Consent is an important user control; adopters should also ensure that verifier requests clearly communicate the requested information and intended purpose.

### Selective disclosure

For IETF SD-JWT credentials, the wallet supports selective disclosure so that a holder can disclose required claims without necessarily revealing every attribute in the credential. The claims available for disclosure depend on how the issuer constructed the credential and the verifier's request.

### Credential authenticity and status

This checks issuer signatures and credential validity for supported proof types, including JSON-LD proofs, JWT and SD-JWT. Checks described include integrity, holder binding where applicable, expiry and revocation/status. The wallet checks status on download and allows the user to recheck on demand; status changes are reflected in user history.

### Other privacy-related capabilities

* Bound issuance: pre-authorised offers can require a one-time transaction code to bind issuance to the intended user. This is for privacy-sensitive credentials.
* Claim 169 QR support: the wallet validates the QR block size, format, signature and structure.
* Face matching: the wallet supports face matching in certain sharing flows, including OpenID4VP and BLE scenarios.

## Issuer, wallet and verifier responsibilities

| **Component / actor**                          | **Security Responsibility**                                                                                                                                                                                                                                                              |
| ---------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Issuer – Inji Certify                          | Issues and digitally signs credentials. Automated code analysis reports configurable support for RS256, ES256, ES256K and Ed25519, key initialisation under configured key policies, and DID documents containing verification methods. These details require source-level verification. |
| Holder – Inji Wallet                           | Stores credentials, applies user-facing access and consent controls, supports credential presentation, and performs documented authenticity and status checks.                                                                                                                           |
| Verifier – Inji Verify / vc-verifier libraries | Validates credentials and issuer signatures using relevant issuer public keys and supported proof formats.                                                                                                                                                                               |
| Backend – Mimoto                               | Supports wallet operations and configuration..                                                                                                                                                                                                                                           |
| Adopting organisation                          | Must secure deployment infrastructure, endpoints, secrets, access control, monitoring, backups, operational processes and configuration.                                                                                                                                                 |

The inji-config repository provides configuration for the stack. Secrets should not be committed to source control. Deployers should review and secure configuration values before deployment and apply appropriate secret-management and environment-hardening controls.

## Backup and recovery considerations

Users can back up credentials to Google Drive on Android or iCloud on iOS through a one-time setup.

## Security considerations and validation items

The following items were identified in the source material as requiring further verification. They are not presented as confirmed vulnerabilities or findings from an independent security audit.

| Argon2 salt and parameters                | Automated analysis reports a fixed salt and specific memory/iteration settings. Confirm current code, intended threat model and parameter choices with the security team.                                 |
| ----------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Key protection by algorithm               | Analysis reports that secp256k1 and Ed25519 keys may use software-only storage in the analysed wallet code, while RSA and P-256 use hardware-backed storage on Android. Confirm per platform and release. |
| Devices without hardware keystore         | Analysis describes a software fallback path. Establish its exact behaviour, threat model and security properties.                                                                                         |
| Backup confidentiality                    | Analysis is internally inconsistent on whether exported backup content is encrypted or decrypted. Confirm from implementation and tests.                                                                  |
| Library and application version alignment | The analysed wallet references a secure-keystore version that may differ from the repository README snapshot. Validate versions actually shipped in the release under assessment.                         |
| Server-side and deployment controls       | Mimoto, Certify, Verify server-side code, deployment configurations, secrets, TLS, logging and operational controls were not comprehensively assessed.                                                    |

## Conclusion

Inji's data protection approach combines platform-backed key management, mobile wallet access controls, cryptographic credential validation, privacy-oriented presentation features and an encrypted BLE proximity channel through Tuvali. These capabilities provide important building blocks for protecting verifiable credentials throughout issuance, storage and presentation.

Security in a deployed digital credential ecosystem is shared across the wallet, issuer, verifier, backend services, device platform and adopting organisation. The protections available in a particular deployment must therefore be confirmed against its exact software versions, configuration, infrastructure and operational controls.

<br>
