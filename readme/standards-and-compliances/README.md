# Standards and Compliances

### Overview

Inji is built on **open standards** to ensure **interoperability, security, and trust** in verifiable credentials. This document consolidates all standards across Inji modules - **Certify** (issuer), **Wallet Mobile & Web** (holder), and **Verify** (verifier) with clear separation between standard definitions and module-specific implementations.

#### Why Standards Matter

By adhering to open standards, Inji ensures:

* **Portable Credentials**: Credentials issued by Inji can be verified by ANY W3C-compliant verifier
* **Ecosystem Interoperability**: Works with Microsoft Entra, Hyperledger Aries, Trinsic, and custom implementations
* **Trusted Security**: Standards define cryptographic best practices, not proprietary magic
* **Vendor Independence**: No lock-in; standards-based = future-proof
* **Large-Scale Adoption**: Governments, enterprises, and NGOs can integrate with confidence

#### Standards Bodies & Organizations

| Organization                                   | Role                                  | Standards Contributed                                               |
| ---------------------------------------------- | ------------------------------------- | ------------------------------------------------------------------- |
| **W3C** (World Wide Web Consortium)            | Global web standards body             | Verifiable Credentials, DIDs, Data Integrity, Bitstring Status List |
| **OpenID Foundation**                          | Authentication & federation standards | OpenID4VCI, OpenID4VP (credential issuance & presentation)          |
| **IETF** (RFC authors)                         | Internet engineering standards        | SD-JWT, OAuth 2.0, CWT, CBOR, JWT                                   |
| **ISO** (International Standards Organization) | Hardware & document standards         | ISO 18013-5/7 (mDL/mDoc for mobile documents)                       |
| **MOSIP** (MOSIP Project)                      | MOSIP-specific standards              | Claim 169 (QR-encoded credentials), Identity standards              |

**Legend**: ✅ Available | Planned/Coming Soon&#x20;

***

## Matrix of Standards and Compliances

| Standard                          | Version       | Certify (issuer)                                | Mobile (holder)                                             | Web (holder)                                                | Verify (verifier)                           |
| --------------------------------- | ------------- | ----------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ------------------------------------------- |
| W3C VC Data Model                 | 1.1           | ✅                                               | ✅                                                           | ✅                                                           | ✅                                           |
| W3C VC Data Model                 | 2.0           | ✅                                               | ✅                                                           | ✅                                                           | ✅                                           |
| OAuth 2.0                         | RFC 6749      | ✅                                               | ✅                                                           | ✅                                                           | --                                          |
| OpenID Connect                    | 1.0           | ✅ (via eSignet)                                 | ✅                                                           | ✅                                                           | --                                          |
| OpenID4VCI                        | Draft 13      | ✅ till 0.14.0, post that we are 1.0.0 compliant | ✅ Client                                                    | ✅ Client                                                    | --                                          |
| OpenID4VCI                        | Final 1.0     | In-progress                                     | In-progress                                                 | In-progress                                                 | In-progress                                 |
| OpenID4VP                         | Draft 23      | --                                              | ✅ yes but with Presentation Definition and DCQL is with 1.0 | ✅ yes but with Presentation Definition and DCQL is with 1.0 | ✅ Server                                    |
| OpenID4VP                         | Final 1.0     |                                                 |                                                             |                                                             |                                             |
| OpenID4VP-BLE (offline)           | 1.0           | --                                              | Partially supported currently (In-progress)                 | --                                                          | Partially supported currently (In-progress) |
| OpenID4VCI Conformance Test Suite | 1.0           | In-Progress                                     | In-Progress                                                 | In-Progress                                                 | In-Progress                                 |
| OpenID4VP Conformance Test Suite  | 1.0           | -                                               | In-Progress                                                 | In-Progress                                                 | In-Progress                                 |
| W3C DIDs                          | 1.0           | ✅                                               | ✅                                                           | ✅                                                           | ✅                                           |
| JSON-LD Format                    | 1.1 & 2.0     | ✅                                               | ✅                                                           | ✅                                                           | ✅                                           |
| SD-JWT Format                     | IETF draft    | ✅                                               | ✅                                                           | ✅                                                           | ✅                                           |
| JWT                               | RFC 7519      | ✅                                               | ✅                                                           | ✅                                                           | ✅                                           |
| W3C Bitstring Status List         | 1.0           | ✅                                               | ✅                                                           | In-progress                                                 | ✅                                           |
| IETF Token Status List (TSL)      | Draft 21      | Planned                                         | Planned                                                     | Planned                                                     | Planned                                     |
| CBOR                              | RFC 7049      | ✅                                               | ✅                                                           | --                                                          | ✅                                           |
| CWT/COSE                          | RFC 8152/9052 | Planned                                         | ✅                                                           | --                                                          | ✅                                           |
| MOSIP Claim 169 (QR)              | v1.1.0        | ✅                                               | ✅                                                           | ✅                                                           | ✅                                           |
| ISO 18013-5 (mDL)                 | 2021.0        | Partially supported currently (In-progress)     | Partially supported currently (In-progress)                 | Partially supported currently (In-progress)                 | Partially supported currently (In-progress) |
| ISO 18013-7 (mDoc)                | --            | Planned                                         | In-progress                                                 | Planned                                                     | In-progress                                 |
| W3C Data Integrity                | 2.0 / WD      | Planned                                         | --                                                          | Planned                                                     | --                                          |
| Ed25519 (2018/2020)               | --            | ✅ sign                                          | ✅ wallet is supporting verifying and signing VP             | ✅                                                           | ✅                                           |
| RSA (2048/4096)                   | --            | ✅ sign                                          | ✅ wallet is supporting verifying and signing VP             | ✅ wallet is supporting verifying and signing VP             | Planned                                     |
| ECDSA K1 / R1 (P-256)             | --            | ✅ sign                                          | ✅ wallet is supporting verifying and signing VP             | ✅                                                           | ✅                                           |
| ECDSA P-384                       |               | Planned                                         | Planned                                                     | Planned                                                     | Planned                                     |
| VCLAM                             | 1.0           | Planned                                         | Planned                                                     | Planned                                                     | Planned                                     |
| CHAPI                             |               | Planned                                         | Planned                                                     | Planned                                                     | Planned                                     |

***
