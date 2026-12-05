# Privacy and Security

Inji keeps credentials under the holder's control and protects them with hardware-backed keys, cryptographic verification, user consent and encrypted offline sharing. This page covers the wallet and its supporting libraries. The adopting organization hosts server components (Inji Certify, Inji Verify, Mimoto), so their data handling depends on that deployment.

### Security

**Key protection.** Private keys are stored in the Android Keystore or the iOS Secure Enclave. The keys cannot be exported or tampered with. The `secure-keystore` library creates symmetric keys, RSA and EC (P-256) key pairs and HMAC keys in the hardware keystore, and uses them for encryption, decryption and signing. A key can be bound to user authentication.

**Access control.** The wallet requires biometric or passcode authentication on every open or after a session timeout. It supports Android biometrics and Apple Face ID and Touch ID. The wallet resets itself automatically if the device's biometrics change.

**Credential authenticity and integrity.** The wallet checks that a credential is signed by a trusted issuer and is cryptographically valid for its proof type (JSON-LD proof, JWT or SD-JWT). It also checks that the credential is untampered, is bound to the right holder where applicable, and is not revoked or expired. Revocation status is checked on download and on request.

**Bound issuance.** A pre-authorised issuance offer can require a one-time transaction code, so the credential is issued only to the intended user.

**Secure offline sharing (Tuvali).** Sharing over Bluetooth Low Energy uses an encrypted channel:

| **Step**        | **Mechanism**                              |
| --------------- | ------------------------------------------ |
| Session keys    | Ephemeral X25519 key pair                  |
| Key agreement   | ECKA-DH, as defined in BSI TR-03111        |
| Key derivation  | HKDF, as defined in RFC 5869               |
| Data encryption | AES-256-GCM, as defined in NIST SP 800-38D |

**Security assurance.** The Inji Mobile app undergoes penetration testing and threat modelling by certified experts.

### Data Protection

**Data stays with the holder.** The holder downloads credentials to their own device. Verified credentials are stored using the device's hardware-based secure keystore.

**Backup.** Holders can back up credentials to Google Drive on Android or iCloud on iOS. Backup is a one-time setup chosen by the user.

**QR sharing.** QR codes made with PixelPass encode credential data for transport and should be treated as readable by anyone who scans them. Inji lets the holder set the validity of a credential share and limit how many times a QR code can be used.

### Privacy

**Consent.** Every sharing method asks for the holder's consent. The holder chooses which credentials to download and share.

**Selective disclosure.** With SD-JWT credentials, holders share only the claims a verifier needs and keep the other attributes private.

**Holder control.** Holders control what they share, with whom, and for how long. Revocation and status changes appear in the holder's history.

**QR validation.** For Claim 169 QR codes, the wallet validates the size, format, signature and structure of the QR blocks.

### Standards

Inji uses the W3C Verifiable Credentials Data Model, OpenID4VCI, OpenID4VP, IETF SD-JWT VC, ISO/IEC 18013-5, Claim 169 and DID. Inji uses X25519 for Bluetooth key agreement and P-256 for hardware-keystore signing, plus RSA256,secp256k1 and Ed25519 for credential signing.
