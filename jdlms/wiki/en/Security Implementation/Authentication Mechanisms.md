<meta charset="utf-8">
<style>
body{max-width:980px;margin:0 auto;padding:20px 24px 64px;font:16px/1.65 -apple-system,BlinkMacSystemFont,"Segoe UI","PingFang SC","Hiragino Sans GB","Microsoft YaHei",Helvetica,Arial,sans-serif;color:#1f2328;background:#fff}
a{color:#0969da}
.wiki-nav{font-size:14px;color:#59636e;border-bottom:1px solid #d1d9e0;padding-bottom:8px;margin-bottom:20px}
.wiki-nav a{text-decoration:none}
pre,code{font-family:ui-monospace,SFMono-Regular,Menlo,Consolas,monospace}
pre{background:#f6f8fa;padding:14px 16px;border-radius:8px;overflow:auto;font-size:14px}
code{background:#f6f8fa;padding:1px 5px;border-radius:4px}
pre code{background:none;padding:0}
table{border-collapse:collapse}th,td{border:1px solid #d1d9e0;padding:6px 10px}th{background:#f6f8fa}
blockquote{color:#59636e;border-left:4px solid #d1d9e0;margin:0;padding:0 1em}
img{max-width:100%}
</style>
<div class="wiki-nav"><a href="../../index.html">jDLMS Wiki</a> · <a href="../../zh/">中文</a> · <a href="../../en/">English</a> · <a href="../../../index.html">← 返回文档站首页 / Back to jDLMS docs</a></div>

# Authentication Mechanisms

<cite>
**Referenced Files in This Document**   
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [SecuritySuiteImpl.java](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java)
- [SecurityUtils.java](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [HlsSecretProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java)
- [HlsProcessorMd5.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java)
- [HlsProcessorSha1.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java)
- [HlsProcessorSha256.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java)
- [HlsProcessorGmac.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java)
- [HlsProcessorEcdsa.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java)
- [EcSuite.java](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java)
- [MdShaProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java)
- [ConsoleClientCliParser.java](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java)
- [SecuritySetupMethod.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java)
- [SecuritySetupAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [SecuritySetupTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java)
</cite>

## Update Summary
**Changes Made**
- Added documentation for the server-side Security Setup interface class v1, including attribute 6 CERTIFICATES and methods 1–8.
- Expanded authentication mechanisms to include server-side key agreement via ECDH (method 3), certificate lifecycle management (methods 5–8), and policy strengthening through `security_activate` (method 1).
- Updated HLS with ECDSA section to document how client-side `HLS7_ECDSA` associates with server-side certificate and key-agreement operations.
- Added new section on DLMS Security Setup Interface Class v1 covering system-title exposure, certificate store, ECDH-based symmetric key derivation, generated asymmetric keys, and usage-slot validation.
- Enhanced troubleshooting guidance to cover invalid key IDs, unsupported key usages, certificate identification formats, and policy-strengthening failures.

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [DLMS Security Setup Interface Class v1](#dlms-security-setup-interface-class-v1)
7. [Dependency Analysis](#dependency-analysis)
8. [Performance Considerations](#performance-considerations)
9. [Troubleshooting Guide](#troubleshooting-guide)
10. [Conclusion](#conclusion)
11. [Appendices](#appendices)

## Introduction
This document explains the jDLMS authentication mechanisms, with emphasis on how the `AuthenticationMechanism` enum models DLMS security levels and how they are configured and executed during association. It also documents the server-side DLMS Security Setup interface class v1, which exposes attributes such as system titles and certificates, and provides methods for activating security policy, transferring keys, performing ECDH key agreement, generating asymmetric keys, and managing X.509 certificates.

It covers:

- The supported mechanism values: `ABSENT`, `NONE`, `LOW`, `HLS2_MD5`, `HLS3_SHA1`, `HLS4_SHA256`, `HLS5_GMAC`, and `HLS7_ECDSA`.
- Security models for LOW password authentication, High Level Security (HLS) with digest algorithms, GMAC-based authentication, and HLS with elliptic curve cryptography.
- How handshake negotiation works during the DLMS association phase.
- How subsequent requests can be authenticated or encrypted depending on the negotiated security suite.
- Configuration examples through `SecuritySuiteBuilder`.
- Server-side certificate management, ECDH-based key agreement, generated key pairs, and policy strengthening.
- Common failures, troubleshooting techniques, and production best practices.

Note: Although the user's request references names such as `HLS_MD5`, `HLS_SHA1`, `HLS_SHA256`, and `HLS_GMAC`, the actual implementation uses `HLS2_MD5`, `HLS3_SHA1`, `HLS4_SHA256`, `HLS5_GMAC`, and `HLS7_ECDSA`.

## Project Structure
The authentication system is centered around a small set of public types and internal processors, plus a server-side Security Setup system class:

- Public API:
  - `AuthenticationMechanism`: enumerates supported authentication modes.
  - `SecuritySuite` and nested `SecuritySuiteBuilder`: configure keys, passwords, encryption, and policy.
  - `SecurityUtils`: provides key wrapping, AES utilities, and DLMS security setup method parameters.
  - `SecuritySetupMethod` and `SecuritySetupAttribute`: expose the Security Setup interface class v1 methods and attributes.

- Internal processing:
  - `HlsSecretProcessor` interface and implementations for MD5, SHA-1, SHA-256, GMAC, and ECDSA.
  - `MdShaProcessor`: shared digest logic for MD5 and SHA variants.
  - `EcSuite`: elliptic curve cryptographic primitives for ECDSA and ECDH operations.
  - `DlmsConnection`: orchestrates association, challenge-response flow, and message encoding.

- Server-side system class:
  - `SecuritySetup`: implements DLMS system class id 64, version 1, exposing attributes for security policy, security suite, system titles, certificates, and methods for activation, key transfer, key agreement, key generation, and certificate import/export/remove.

```mermaid
graph TB
    Client["Client Application"] --> Builder["SecuritySuiteBuilder"]
    Builder --> Suite["SecuritySuite"]
    Suite --> Connection["DlmsConnection"]
    Connection --> ACSE["ACSE Association"]
    Connection --> HLS["HLS Secret Processor"]
    HLS --> MD5["HlsProcessorMd5"]
    HLS --> SHA1["HlsProcessorSha1"]
    HLS --> SHA256["HlsProcessorSha256"]
    HLS --> GMAC["HlsProcessorGmac"]
    HLS --> ECDSA["HlsProcessorEcdsa"]
    ECDSA --> ECTools["EcSuite"]
    GMAC --> Bouncy["Bouncy Castle GMAC/GCM"]
    Suite --> Utils["SecurityUtils"]
    ServerSystemClass["Server SecuritySetup v1"] --> CertStore["Certificate Store"]
    ServerSystemClass --> ECDH["ECDH Key Agreement"]
    ServerSystemClass --> GenKeys["Generated Asymmetric Keys"]
    ServerSystemClass --> Policy["Activated Security Policy"]
```

**Diagram sources**
- [SecuritySuite.java:113-184](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L184)
- [DlmsConnection.java:508-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L508-L571)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [EcSuite.java:1-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L154)
- [SecuritySetup.java:63-120](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L63-L120)
- [SecuritySetup.java:169-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L169-L200)
- [SecuritySetup.java:201-278](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L201-L278)
- [SecuritySetup.java:279-555](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L279-L555)

**Section sources**
- [AuthenticationMechanism.java:29-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L29-L130)
- [SecuritySuite.java:113-184](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L184)
- [DlmsConnection.java:508-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L508-L571)
- [SecuritySetupMethod.java:27-44](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L27-L44)
- [SecuritySetupAttribute.java:24-35](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L24-L35)
- [SecuritySetup.java:63-120](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L63-L120)

## Core Components

### AuthenticationMechanism Enum
The `AuthenticationMechanism` enum defines the available authentication modes used by jDLMS:

- `ABSENT(-1)`: No authentication mechanism is presented in the AARQ message.
- `NONE(0)`: No authentication; connection proceeds without credentials.
- `LOW(1)`: Password-based client authentication using a shared secret.
- `HLS2_MD5(2)`: High Level Security using MD5 digest over a pre-shared authentication key.
- `HLS3_SHA1(3)`: High Level Security using SHA-1 digest over a pre-shared authentication key.
- `HLS4_SHA256(6)`: High Level Security using SHA-256 digest over a pre-shared authentication key.
- `HLS5_GMAC(5)`: High Level Security using GMAC-based authentication with an authentication key and encryption key.
- `HLS7_ECDSA(7)`: High Level Security using ECDSA signatures over both system titles and both challenges (Green Book Ed.10, Table 42, mechanism 7; security suites 1 and 2). Requires EC keys on the security suite: the own private key to produce passes and the peer's public key to verify them.

Key behaviors:
- Each value has a numeric ID used in protocol messages.
- `isHlsMechanism()` returns `true` for all HLS variants (`HLS2_MD5`, `HLS3_SHA1`, `HLS4_SHA256`, `HLS5_GMAC`, `HLS7_ECDSA`) and `false` for non-HLS mechanisms.
- The builder documentation states that at this time, `ABSENT`, `NONE`, `LOW`, and `HLS5_GMAC` are explicitly supported by the builder validation path.

```mermaid
classDiagram
    class AuthenticationMechanism {
        +int id
        +getId() int
        +getInstance(id) AuthenticationMechanism
        +isHlsMechanism() boolean
    }
```

**Diagram sources**
- [AuthenticationMechanism.java:29-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L29-L130)

**Section sources**
- [AuthenticationMechanism.java:29-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L29-L130)

### SecuritySuite and SecuritySuiteBuilder
`SecuritySuite` holds the runtime security configuration:

- Global unicast encryption key
- Authentication key
- Password (used only for LOW)
- Dedicated key (optional, for service-specific dedicated ciphering)
- EC private key (for HLS7_ECDSA)
- EC peer public key (for HLS7_ECDSA)
- Encryption mechanism (`EncryptionMechanism`)
- Authentication mechanism (`AuthenticationMechanism`)
- Security policy (`SecurityPolicy`)

`SecuritySuiteBuilder` enforces constraints:

- For `LOW`: a password must be provided.
- For `HLS5_GMAC`: both authentication key and global unicast encryption key must be provided and have equal length.
- For `HLS7_ECDSA`: both EC private key and peer's EC public key must be provided.
- If no explicit security policy is set, the builder chooses:
  - `AUTHENTICATED_AND_ENCRYPTED` for HLS with encryption enabled.
  - `AUTHENTICATED` for HLS without encryption.
  - `ENCRYPTED` for non-HLS with encryption enabled.
  - `NOTHING` otherwise.
- Validation rejects policies requiring encryption without an encryption algorithm, or authentication without an HLS mechanism.

**Updated**: Added support for optional dedicated key for service-specific dedicated ciphering per Green Book Ed.10, 9.2.7.3, and EC key management for HLS7_ECDSA.

```mermaid
classDiagram
    class SecuritySuite {
        +byte[] globalUnicastEncryptionKey
        +byte[] authenticationKey
        +byte[] password
        +byte[] dedicatedKey
        +PrivateKey ecPrivateKey
        +PublicKey ecPeerPublicKey
        +getGlobalUnicastEncryptionKey() byte[]
        +getDedicatedKey() byte[]
        +getAuthenticationKey() byte[]
        +getPassword() byte[]
        +getEcPrivateKey() PrivateKey
        +getEcPeerPublicKey() PublicKey
        +getEncryptionMechanism() EncryptionMechanism
        +getAuthenticationMechanism() AuthenticationMechanism
        +getSecurityPolicy() SecurityPolicy
    }
    class SecuritySuiteBuilder {
        -AuthenticationMechanism authenticationMechanism
        -EncryptionMechanism encryptionMechanism
        -byte[] globalUnicastEncryptionKey
        -byte[] authenticationKey
        -byte[] password
        -byte[] dedicatedKey
        -PrivateKey ecPrivateKey
        -PublicKey ecPeerPublicKey
        -SecurityPolicy securityPolicy
        +setSecurityPolicy(policy) SecuritySuiteBuilder
        +setEncryptionMechanism(alg) SecuritySuiteBuilder
        +setAuthenticationMechanism(mech) SecuritySuiteBuilder
        +setGlobalUnicastEncryptionKey(key) SecuritySuiteBuilder
        +setPassword(password) SecuritySuiteBuilder
        +setAuthenticationKey(key) SecuritySuiteBuilder
        +setDedicatedKey(key) SecuritySuiteBuilder
        +setEcPrivateKey(key) SecuritySuiteBuilder
        +setEcPeerPublicKey(key) SecuritySuiteBuilder
        +build() SecuritySuite
    }
    SecuritySuite <|-- SecuritySuiteImpl : "implementation"
    SecuritySuiteBuilder --> SecuritySuite : "creates"
```

**Diagram sources**
- [SecuritySuite.java:113-184](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L184)
- [SecuritySuite.java:287-333](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L287-L333)
- [SecuritySuiteImpl.java:1-60](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L60)

**Section sources**
- [SecuritySuite.java:113-184](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L184)
- [SecuritySuite.java:287-333](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L287-L333)
- [SecuritySuiteImpl.java:1-60](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L60)

### HLS Secret Processors
High Level Security uses a processor interface to compute the challenge-response result:

- `HlsSecretProcessor.process(challenge, securitySuite, systemTitle, frameCounter)`
- Implementations:
  - `HlsProcessorMd5`: MD5 digest over challenge plus authentication key.
  - `HlsProcessorSha1`: SHA-1 digest over challenge plus authentication key.
  - `HlsProcessorSha256`: SHA-256 digest over challenge plus authentication key.
  - `HlsProcessorGmac`: GMAC-based computation using GCM block cipher and AE engine.
  - `HlsProcessorEcdsa`: ECDSA signature-based authentication using elliptic curve cryptography.

Shared digest logic:
- `MdShaProcessor.process` concatenates challenge and authentication key, then computes the requested digest algorithm.

GMAC-specific behavior:
- Uses the global unicast encryption key as part of IV construction together with the system title and frame counter.
- Produces a MAC tag based on a security control byte, authentication key, and challenge.

ECDSA-specific behavior:
- Signs ECDSA(ownSystemTitle ‖ peerSystemTitle ‖ challenge ‖ ownChallenge) with the responder's own private key.
- Verifies received passes with the peer's public key instead of recomputing and comparing digests.
- Supports P-256 (suite 1, SHA-256 with ECDSA) and P-384 (suite 2, SHA-384 with ECDSA) curves.

**Updated**: Added ECDSA processor supporting randomized signatures per pass and public-key verification instead of keyed digest comparison.

```mermaid
classDiagram
    class HlsSecretProcessor {
        <<interface>>
        +process(challenge, securitySuite, systemTitle, frameCounter) byte[]
        +verify(receivedPass, challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) boolean
    }
    class HlsProcessorMd5
    class HlsProcessorSha1
    class HlsProcessorSha256
    class HlsProcessorGmac
    class HlsProcessorEcdsa
    class MdShaProcessor {
        +process(challenge, securitySuite, algorithm) byte[]
    }
    class EcSuite {
        +sign(privateKey, data) byte[]
        +verify(publicKey, signatureBytes, data) boolean
        +newKeyPair(curveName) KeyPair
        +ecdh(privateKey, peerPublicKey) byte[]
    }
    HlsProcessorMd5 ..|> HlsSecretProcessor
    HlsProcessorSha1 ..|> HlsSecretProcessor
    HlsProcessorSha256 ..|> HlsSecretProcessor
    HlsProcessorGmac ..|> HlsSecretProcessor
    HlsProcessorEcdsa ..|> HlsSecretProcessor
    HlsProcessorMd5 --> MdShaProcessor : "uses"
    HlsProcessorSha1 --> MdShaProcessor : "uses"
    HlsProcessorSha256 --> MdShaProcessor : "uses"
    HlsProcessorEcdsa --> EcSuite : "uses"
```

**Diagram sources**
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)
- [EcSuite.java:1-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L154)

**Section sources**
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)
- [EcSuite.java:1-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L154)

## Architecture Overview
The DLMS association and authentication flow in jDLMS follows these stages:

1. **Configuration**: The application builds a `SecuritySuite` using `SecuritySuiteBuilder`, selecting an authentication mechanism, optional encryption mechanism, and required keys/passwords.
2. **Association Request (AARQ)**: The client sends AARQ including:
   - Application context name.
   - Mechanism name derived from the selected `AuthenticationMechanism`.
   - For `LOW`, a password-based authentication value.
   - For HLS variants, a client-to-server challenge and optionally the client AP title containing the system title.
   - Optional dedicated key announcement for service-specific dedicated ciphering.
3. **Association Response (AARE)**: The server responds with its authentication value and responding AP title.
4. **HLS Challenge-Response**: For HLS mechanisms, the client processes the server's challenge using the appropriate processor, exchanges another response, and updates frame counters and system titles.
5. **Subsequent Requests**: Depending on the negotiated security policy and encryption mechanism, messages may be authenticated and/or encrypted.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "SecuritySuiteBuilder"
    participant Suite as "SecuritySuite"
    participant Conn as "DlmsConnection"
    participant ACSE as "ACSE Layer"
    participant Server as "Remote DLMS Device"

    App->>Builder: Configure authentication and encryption
    Builder-->>App: Build SecuritySuite
    App->>Conn: Connect with SecuritySuite
    Conn->>ACSE: Send AARQ with mechanism name
    ACSE-->>Server: AARQ
    Server-->>ACSE: AARE
    ACSE-->>Conn: AARE
    alt HLS mechanism
        Conn->>Conn: Process server challenge
        Conn->>Server: Second authentication exchange
    end
    Conn-->>App: Connection established
    App->>Conn: Send authenticated/encrypted requests
```

**Diagram sources**
- [DlmsConnection.java:508-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L508-L571)
- [DlmsConnection.java:892-915](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L892-L915)

**Section sources**
- [DlmsConnection.java:508-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L508-L571)
- [DlmsConnection.java:892-915](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L892-L915)

## Detailed Component Analysis

### NONE and ABSENT Mechanisms
- `NONE(0)`: No authentication mechanism is used. The client does not send authentication data in AARQ.
- `ABSENT(-1)`: No mechanism is presented at all; the mechanism name is omitted from AARQ.

Use cases:
- Testing, development, or environments where the transport already provides sufficient protection.
- Backward compatibility with legacy devices that do not require authentication.

Security model:
- No mutual authentication.
- No inherent integrity protection at the DLMS association layer.

**Section sources**
- [AuthenticationMechanism.java:33-47](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L33-L47)
- [DlmsConnection.java:508-528](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L508-L528)

### LOW Password Authentication
Security model:
- Uses a shared password between client and device.
- The builder requires a password when `LOW` is selected.
- During association, the client sets up AARQ authentication using the password.

Handshake behavior:
- In `connect()`, if the mechanism is `LOW`, the client calls into AARQ authentication setup with the password.
- There is no separate second-step HLS exchange for `LOW`.

Notes:
- The enum comment describes LOW as "authentication of the client by sending a shared password as secret."
- The builder's documentation emphasizes that `LOW` requires a password.

Use cases:
- Simple deployments where a shared password is acceptable.
- Legacy meters supporting DLMS LOW-level authentication.

Configuration example:
- Use `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.LOW).setPassword(passwordBytes).build()`.

Common issues:
- Missing password when configuring `LOW`.
- Mismatched password between client and device causing association failure.

**Section sources**
- [AuthenticationMechanism.java:43-47](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L43-L47)
- [SecuritySuite.java:169-177](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L169-L177)
- [SecuritySuite.java:227-235](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L227-L235)
- [SecuritySuite.java:287-295](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L287-L295)
- [DlmsConnection.java:520-528](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L520-L528)

### HLS with MD5, SHA-1, and SHA-256
Security model:
- Mutual authentication using a pre-shared authentication key.
- Challenge-response based on cryptographic digests:
  - `HLS2_MD5`: MD5.
  - `HLS3_SHA1`: SHA-1.
  - `HLS4_SHA256`: SHA-256.
- The shared secret is combined with a challenge to produce a digest.

Handshake process:
1. Client generates a client-to-server challenge and includes it in AARQ.
2. Server responds with its authentication value.
3. Client processes the server's challenge using the appropriate HLS processor.
4. Client sends a second authentication response.
5. Frame counter and system title are updated for subsequent secure messaging.

Implementation details:
- `HlsProcessorMd5`, `HlsProcessorSha1`, and `HlsProcessorSha256` delegate to `MdShaProcessor.process`.
- `MdShaProcessor` concatenates the challenge and authentication key before computing the digest.

**Updated**: HLS2_MD5, HLS3_SHA1, and HLS4_SHA256 are now properly detected as HLS mechanisms via `isHlsMechanism()`.

Use cases:
- Environments requiring stronger authentication than LOW.
- Devices implementing IEC 62056-6-2 high-level authentication with MD5, SHA-1, or SHA-256.

Configuration example:
- Use `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS2_MD5).setAuthenticationKey(authKey).build()`.

Security considerations:
- MD5 and SHA-1 are considered weak by modern standards; prefer SHA-256 or GMAC where supported.
- Ensure the authentication key is securely provisioned and matches the device configuration.

**Section sources**
- [AuthenticationMechanism.java:47-61](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L47-L61)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)
- [DlmsConnection.java:528-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L528-L571)
- [DlmsConnection.java:892-915](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L892-L915)

### HLS with GMAC
Security model:
- Uses GMAC-based authentication with both an authentication key and a global unicast encryption key.
- The GMAC processor constructs an IV from the system title and frame counter.
- It computes a MAC over a security control byte, authentication key, and challenge.

Handshake process:
- Similar to other HLS mechanisms: client challenge, server challenge, client response.
- GMAC adds structured MAC generation and frame counter handling.

Implementation details:
- `HlsProcessorGmac` uses Bouncy Castle GMAC with GCM block cipher and AES engine.
- Requires both keys to be present and of equal length.

Use cases:
- Stronger security where GMAC is supported.
- Combined authentication and encryption scenarios.

Configuration example:
- Use `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS5_GMAC).setAuthenticationKey(authKey).setGlobalUnicastEncryptionKey(encKey).build()`.

Security considerations:
- GMAC provides strong authentication when paired with proper key management.
- Ensure synchronization of frame counters and system titles across client and device.

**Section sources**
- [AuthenticationMechanism.java:57-61](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L57-L61)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [SecuritySuite.java:287-301](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L287-L301)
- [DlmsConnection.java:564-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L564-L571)

### HLS with ECDSA (HLS7_ECDSA)
**New Feature**: Elliptic Curve Digital Signature Algorithm (ECDSA) authentication mechanism following Green Book Ed.10 Table 42, mechanism 7, for security suites 1 and 2.

Security model:
- Uses elliptic curve cryptography for mutual authentication instead of shared secrets.
- Each side signs ECDSA(ownSystemTitle ‖ peerSystemTitle ‖ challenge ‖ ownChallenge) with their own private key.
- The verifying side uses the peer's public key to validate signatures rather than recomputing digests.
- Pass values are randomized signatures, providing enhanced security against replay attacks.

Key requirements:
- EC private key for signing passes produced by this side.
- EC public key of the peer for verifying passes received from the peer.
- Support for P-256 curve (security suite 1, SHA-256 with ECDSA) and P-384 curve (security suite 2, SHA-384 with ECDSA).

Handshake process:
1. Client generates a client-to-server challenge and includes it in AARQ.
2. Server responds with its authentication value (ECDSA signature).
3. Client verifies the server's signature using the peer's public key.
4. Client signs its own pass using its private key and sends the second authentication response.
5. Frame counter and system title are updated for subsequent secure messaging.

Implementation details:
- `HlsProcessorEcdsa` implements the ECDSA-specific authentication logic.
- `EcSuite` provides elliptic curve cryptographic primitives including key generation, signing, verification, and ECDH key agreement.
- The processor throws `UnsupportedOperationException` for the simplified 4-argument `process()` method since ECDSA requires both system titles and both challenges.
- Verification uses the specialized `verify()` method that takes both system titles and both challenges as parameters.

Use cases:
- High-security environments requiring asymmetric cryptography.
- Systems where certificate-based trust chains are preferred over shared secrets.
- Compliance with standards requiring elliptic curve cryptography.

Configuration example:
- Use `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS7_ECDSA).setEcPrivateKey(privateKey).setEcPeerPublicKey(peerPublicKey).build()`.

Security considerations:
- ECDSA provides strong security with smaller key sizes compared to RSA.
- Randomized signatures prevent replay attacks even if challenges are reused.
- Proper key management is critical: protect private keys and ensure peer public keys are authentic.
- Performance impact is higher than symmetric mechanisms but provides superior security guarantees.

**Section sources**
- [AuthenticationMechanism.java:61-75](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L61-L75)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [EcSuite.java:1-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L154)
- [SecuritySuite.java:23-34](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L23-L34)
- [SecuritySuite.java:77-100](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L77-L100)
- [SecuritySuite.java:315-333](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L315-L333)
- [DlmsConnection.java:572-576](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L572-L576)
- [DlmsConnection.java:932-937](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L932-L937)

### Service-Specific Dedicated Ciphering
**Existing Feature**: Support for optional dedicated key negotiation via AARQ for service-specific dedicated ciphering (Green Book Ed.10, 9.2.7.3).

When a dedicated key is configured:
- It is announced in the AARQ message during association.
- Used to protect DED-tagged APDUs instead of the global unicast key.
- Key lengths: 16 bytes for AES-128, 32 bytes for AES-256.

Configuration:
- Set via `SecuritySuiteBuilder.setDedicatedKey(byte[] key)`.
- Accessible via `SecuritySuite.getDedicatedKey()`.

Use cases:
- Service-specific encryption requirements where different services need different encryption keys.
- Enhanced security isolation between different types of DLMS operations.

**Section sources**
- [SecuritySuite.java:35-76](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L35-L76)
- [SecuritySuite.java:269-277](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L269-L277)
- [DlmsConnection.java:830-842](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L830-L842)

### Security Negotiation During DLMS Association
The association flow is implemented in `DlmsConnection.connect()`:

- Determines whether to include a mechanism name based on `AuthenticationMechanism.ABSENT`.
- Sets up AARQ authentication differently per mechanism:
  - `LOW`: password-based.
  - HLS variants: client challenge and AP title with system title.
- After receiving AARE, extracts server system title for HLS.
- Executes HLS step 3 and 4 via `hls5Connect()`:
  - Processes server challenge.
  - Sends client authentication response.
  - Updates frame counter and continues association.

**Updated**: Now includes dedicated key announcement in AARQ when configured and supports ECDSA-specific verification logic.

```mermaid
flowchart TD
    Start(["connect()"]) --> ChooseMech["Choose mechanism name"]
    ChooseMech --> SetupAARQ["Setup AARQ authentication"]
    SetupAARQ --> CheckDedicated{"Has dedicated key?"}
    CheckDedicated -->|Yes| AddDedicatedKey["Add dedicated key to AARQ"]
    CheckDedicated -->|No| SendAARQ["Send AARQ"]
    AddDedicatedKey --> SendAARQ
    SendAARQ --> ReceiveAARE["Receive AARE"]
    ReceiveAARE --> IsHls{"Is HLS?"}
    IsHls -->|Yes| ProcessChallenge["Process server challenge"]
    ProcessChallenge --> CheckEcdsa{"Is ECDSA?"}
    CheckEcdsa -->|Yes| VerifySignature["Verify peer signature with public key"]
    CheckEcdsa -->|No| ComputeDigest["Compute digest/signature"]
    VerifySignature --> SignOwnPass["Sign own pass with private key"]
    ComputeDigest --> SendAuthResp["Send authentication response"]
    SignOwnPass --> SendAuthResp
    SendAuthResp --> UpdateState["Update frame counter and system title"]
    IsHls -->|No| ContinueAssoc["Continue association"]
    UpdateState --> ContinueAssoc
    ContinueAssoc --> End(["Connection ready"])
```

**Diagram sources**
- [DlmsConnection.java:508-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L508-L571)
- [DlmsConnection.java:892-915](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L892-L915)
- [DlmsConnection.java:830-842](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L830-L842)
- [DlmsConnection.java:932-937](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L932-L937)

**Section sources**
- [DlmsConnection.java:508-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L508-L571)
- [DlmsConnection.java:892-915](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L892-L915)
- [DlmsConnection.java:830-842](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L830-L842)

### Subsequent Request Authentication and Encryption
After association:

- If `EncryptionMechanism` is not `NONE`, outgoing messages are encoded with encryption.
- The security policy determines whether messages are authenticated, encrypted, or both.
- For HLS mechanisms, authentication is tied to the processor chain and negotiated state.

Key points:
- `encodeAPdu` checks the encryption mechanism and either encrypts or sends unencoded.
- The security policy validation ensures consistency between chosen mechanism, encryption algorithm, and policy.

**Updated**: Supports AES_GMC_256 encryption mechanism (security suite 2) with AES-256-GCM and SHA-384, and ECDSA-based authentication for HLS7_ECDSA.

**Section sources**
- [DlmsConnection.java:830-855](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L830-L855)
- [SecuritySuite.java:333-373](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L333-L373)

## DLMS Security Setup Interface Class v1

The repository implements the DLMS Security Setup interface class as a server-side system class with class id 64 and version 1. It exposes attributes for security policy, security suite, client and server system titles, and imported certificates, and it exposes methods for activating security policy, transferring keys, performing ECDH key agreement, generating asymmetric keys, and managing X.509 certificates.

### Interface Class Definition

The interface class is represented by:

- `SecuritySetupMethod`: methods 1–8, including `SECURITY_ACTIVATE`, `GLOBALE_KEY_TRANSFER`, `KEY_AGREEMENT`, `GENERATE_KEY_PAIR`, `GENERATE_CERTIFICATE_REQUEST`, `IMPORT_CERTIFICATE`, `EXPORT_CERTIFICATE`, and `REMOVE_CERTIFICATE`.
- `SecuritySetupAttribute`: attributes 1–6, including `LOGICAL_NAME`, `SECURITY_POLICY`, `SECURITY_SUITE`, `CLIENT_SYSTEM_TITLE`, `SERVER_SYSTEM_TITLE`, and `CERTIFICATES`.
- `SecuritySetup`: the concrete server-side implementation annotated as `@CosemClass(id = 64, version = 1)`.

```mermaid
classDiagram
    class SecuritySetupMethod {
        +SECURITY_ACTIVATE
        +GLOBALE_KEY_TRANSFER
        +KEY_AGREEMENT
        +GENERATE_KEY_PAIR
        +GENERATE_CERTIFICATE_REQUEST
        +IMPORT_CERTIFICATE
        +EXPORT_CERTIFICATE
        +REMOVE_CERTIFICATE
        +getMethodId() int
        +isMandatory() boolean
        +getInterfaceClass() InterfaceClass
        +getMethodName() String
    }
    class SecuritySetupAttribute {
        +LOGICAL_NAME
        +SECURITY_POLICY
        +SECURITY_SUITE
        +CLIENT_SYSTEM_TITLE
        +SERVER_SYSTEM_TITLE
        +CERTIFICATES
        +attributeId() int
        +attributeName() String
        +interfaceClass() InterfaceClass
    }
    class SecuritySetup {
        +securityActivate(securityPolicyToActivate, connectionId) void
        +globalKeyTransfer(keyDatas, connectionId) void
        +keyAgreement(keyAgreementDatas, connectionId) DataObject
        +generateKeyPair(keyUsage, connectionId) DataObject
        +generateCertificateRequest(keyUsage, connectionId) DataObject
        +importCertificate(certificate, connectionId) void
        +exportCertificate(certificateIdentification, connectionId) DataObject
        +removeCertificate(certificateIdentification, connectionId) void
        +getCertificates() DataObject
        +getClientSystemTitle(connectionId) DataObject
        +getServerSystemTitle() DataObject
    }
    SecuritySetupMethod --> SecuritySetup : "invokes"
    SecuritySetupAttribute --> SecuritySetup : "exposes"
```

**Diagram sources**
- [SecuritySetupMethod.java:27-44](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L27-L44)
- [SecuritySetupAttribute.java:24-35](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L24-L35)
- [SecuritySetup.java:63-120](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L63-L120)
- [SecuritySetup.java:201-278](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L201-L278)
- [SecuritySetup.java:279-555](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L279-L555)

**Section sources**
- [SecuritySetupMethod.java:27-44](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L27-L44)
- [SecuritySetupAttribute.java:24-35](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L24-L35)
- [SecuritySetup.java:63-120](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L63-L120)

### Attribute 6 CERTIFICATES
Attribute 6 exposes the list of imported X.509 v3 certificates as an array of `certificate_info` structures. Each entry contains:

- Certificate entity: currently `"other"` for imported certificates.
- Certificate type: currently `"other"`.
- Serial number: DER-encoded integer TLV derived from the certificate's serial number.
- Issuer distinguished name: DER-encoded issuer X.500 principal.
- Subject distinguished name: DER-encoded subject X.500 principal.
- Subject alternative name extension: currently an empty octet string.

Internally, `SecuritySetup` maintains a copy-on-write list of parsed `X509Certificate` objects and derives the attribute value from that store.

```mermaid
flowchart TD
    Import["importCertificate(derEncoded)"] --> Parse["Parse X.509 certificate"]
    Parse --> Store["Add to certificateStore"]
    Store --> GetCert["certificates attribute getter"]
    GetCert --> Map["Map to certificate_info structure"]
    Map --> Output["Return array of certificate_info"]
```

**Diagram sources**
- [SecuritySetup.java:169-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L169-L200)
- [SecuritySetup.java:389-411](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L389-L411)

**Section sources**
- [SecuritySetup.java:169-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L169-L200)
- [SecuritySetup.java:389-411](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L389-L411)
- [SecuritySetupTest.java:173-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L173-L200)

### Method 1: security_activate
`security_activate` activates and strengthens the security-policy bitmask. Once a protection bit is added, it cannot be removed; invoking the method with a weaker policy fails.

Behavior:

- Accepts an enumerated security-policy value.
- Rejects unused bits 0 and 1.
- Rejects requested policies that do not include the currently activated policy.
- Stores the newly strengthened policy internally.
- Tests assert that adding policy bits succeeds and weakening the active policy raises `IllegalMethodAccessException`.

```mermaid
flowchart TD
    Start["securityActivate(requestedPolicy)"] --> ValidateType["Validate enumerated type"]
    ValidateType --> CheckUnusedBits["Check unused bits 0 and 1"]
    CheckUnusedBits --> CheckStrength["Check requested >= activated"]
    CheckStrength -->|Weaker| Fail["Throw OTHER_REASON"]
    CheckStrength -->|Stronger| Update["Set activatedSecurityPolicy"]
    Update --> End(["Policy strengthened"])
```

**Diagram sources**
- [SecuritySetup.java:201-228](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L201-L228)
- [SecuritySetupTest.java:149-172](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L149-L172)

**Section sources**
- [SecuritySetup.java:201-228](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L201-L228)
- [SecuritySetupTest.java:149-172](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L149-L172)

### Method 2: global_key_transfer
`global_key_transfer` accepts an array of key-data structures and updates keys for the connection's client identifier. It validates the outer array and inner structure, maps the key identifier to `SecurityUtils.KeyId`, rejects the global broadcast encryption key, and delegates key update logic to `updateKey`.

Current limitations:

- Broadcast keys are explicitly rejected.
- The detailed key-update target is delegated to helper logic referenced in the implementation.

**Section sources**
- [SecuritySetup.java:229-247](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L229-L247)
- [SecuritySetup.java:556-582](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L556-L582)

### Method 3: key_agreement
`key_agreement` performs ECDH-based symmetric key agreement following Blue Book Ed. 16, 4.4.7.3.3 and Green Book Ed. 10, 9.2.3.4.6.2 (Ephemeral Unified Model C(2e, 0s, ECC CDH)).

Protocol behavior:

- Input: array of `key_agreement_data` structures, each containing a `key_id` and the peer's X.509-encoded ephemeral public key.
- Server creates or reuses an ephemeral ECDH key pair on P-256.
- For each input entry:
  - Validates structure and type.
  - Restricts `key_id` to 0 (GUEK), 1 (GBEK), 2 (authentication key), or 3 (master key / KEK).
  - Computes ECDH shared secret using the server's ephemeral private key and the peer's public key.
  - Derives a symmetric key by hashing the shared secret with SHA-256 and truncating to 16 bytes.
  - Stores the derived key under the given `key_id`.
  - Returns the server's ephemeral public key in the corresponding response entry.

Tests verify:

- Expected 16-byte derived key for GUEK (`key_id` 0).
- Consistency when running the same key agreement twice with the same peer public key.
- Multiple `key_id` entries deriving from the same peer public key.
- Failure for invalid peer public keys.
- Failure for invalid `key_id` values outside 0–3.

```mermaid
flowchart TD
    Start["keyAgreement(keyAgreementDatas)"] --> ValidateArray["Validate input array"]
    ValidateArray --> CreateEphemeral["Create or reuse server ephemeral P-256 key pair"]
    CreateEphemeral --> Iterate["Iterate key_agreement_data entries"]
    Iterate --> ValidateEntry["Validate key_id and public key structure"]
    ValidateEntry --> CheckKeyId["Check key_id in {0,1,2,3}"]
    CheckKeyId -->|Invalid| FailKeyId["Throw OTHER_REASON"]
    CheckKeyId --> ECDH["Compute ECDH shared secret"]
    ECDH --> Derive["Derive 16-byte symmetric key via SHA-256 truncation"]
    Derive --> StoreKey["Store agreed key by key_id"]
    StoreKey --> BuildResponse["Build response with server public key"]
    BuildResponse --> End(["Return array of key_agreement_data"])
```

**Diagram sources**
- [SecuritySetup.java:248-278](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L248-L278)
- [SecuritySetup.java:279-335](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L279-L335)
- [SecuritySetupTest.java:82-147](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L82-L147)

**Section sources**
- [SecuritySetup.java:248-278](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L248-L278)
- [SecuritySetup.java:279-335](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L279-L335)
- [SecuritySetupTest.java:82-147](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L82-L147)

### Method 4: generate_key_pair
`generate_key_pair` generates an asymmetric key pair for a given usage slot and stores it internally.

Supported usage slots:

- 0: digital signature.
- 1: key agreement.
- 2: TLS.

Behavior:

- Validates the usage value.
- Generates a P-256 key pair using `EcSuite.newKeyPair`.
- Replaces any previously generated key pair for the same usage.
- Stores usage 1 key pairs in the ephemeral key-agreement key pair field.
- Returns the X.509-encoded public key.
- Exposes stored pairs via `getGeneratedKeyPair`.

Tests verify:

- Returned public key is decodable.
- Generated key pair is retrievable.
- Invalid usage values raise `IllegalMethodAccessException`.

```mermaid
flowchart TD
    Start["generateKeyPair(keyUsage)"] --> ValidateType["Validate enumerated type"]
    ValidateType --> ValidateUsage["Validate usage in {0,1,2}"]
    ValidateUsage -->|Invalid| FailUsage["Throw OTHER_REASON"]
    ValidateUsage --> Generate["Generate P-256 key pair"]
    Generate --> Store["Store by usage slot"]
    Store --> UpdateAgreement["If usage == 1, update ephemeral key-agreement pair"]
    UpdateAgreement --> ReturnPublic["Return X.509-encoded public key"]
```

**Diagram sources**
- [SecuritySetup.java:336-366](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L336-L366)
- [SecuritySetupTest.java:149-172](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L149-L172)

**Section sources**
- [SecuritySetup.java:336-366](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L336-L366)
- [SecuritySetupTest.java:149-172](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L149-L172)

### Method 5: generate_certificate_request
`generate_certificate_request` is declared as method id 5 and consumes an enumerated key usage. The current implementation throws `TEMPORARY_FAILURE` because building a PKCS #10 CSR signed by the selected key pair is marked as TODO.

Operational note:

- Intended to create a certificate-signing request for the private key associated with the specified usage slot.
- Not yet usable for production certificate provisioning.

**Section sources**
- [SecuritySetup.java:367-377](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L367-L377)

### Method 6: import_certificate
`import_certificate` imports a DER-encoded X.509 v3 certificate and stores it in the server-side certificate store.

Behavior:

- Validates the input as an octet string.
- Parses the DER data using Java's X.509 certificate factory.
- Adds the parsed certificate to the in-memory `certificateStore`.
- On parsing failure, raises `OTHER_REASON`.

Tests exercise:

- Certificate retrieval after import.
- Integration with export and remove operations.

**Section sources**
- [SecuritySetup.java:378-396](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L378-L396)
- [SecuritySetupTest.java:173-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L173-L200)

### Method 7: export_certificate
`export_certificate` is declared as method id 7 and consumes a `certificate_identification` structure. The current implementation throws `TEMPORARY_FAILURE` because locating the matching certificate and returning its DER encoding is marked as TODO.

Intended behavior:

- Accepts a certificate identification structure identifying a stored certificate.
- Returns the DER-encoded certificate.

**Section sources**
- [SecuritySetup.java:397-407](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L397-L407)

### Method 8: remove_certificate
`remove_certificate` removes a stored X.509 v3 certificate identified by a `certificate_identification` structure.

Supported identification types:

- Entity-based identification.
- Serial-number-based identification.

Behavior:

- Parses and validates the identification structure.
- For serial-based removal: matches serial number and issuer distinguished name.
- For entity-based removal: currently matches stored `"other"` entity and type values.
- Raises `OTHER_REASON` if no matching certificate is found.

Tests verify:

- Removal by serial and issuer.
- Removal by entity.
- Error handling for invalid identification formats.

```mermaid
flowchart TD
    Start["removeCertificate(certificateIdentification)"] --> ParseType["Parse identification type"]
    ParseType --> ValidateStructure["Validate identification structure"]
    ValidateStructure --> Branch{"By serial or by entity?"}
    Branch -->|Serial| RemoveSerial["Remove by serial and issuer"]
    Branch -->|Entity| RemoveEntity["Remove by entity and type"]
    RemoveSerial --> Found{"Match found?"}
    RemoveEntity --> Found
    Found -->|No| FailNotFound["Throw OTHER_REASON"]
    Found -->|Yes| Success(["Certificate removed"])
```

**Diagram sources**
- [SecuritySetup.java:408-524](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L408-L524)
- [SecuritySetupTest.java:173-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L173-L200)

**Section sources**
- [SecuritySetup.java:408-524](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L408-L524)
- [SecuritySetupTest.java:173-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L173-L200)

## Dependency Analysis
The following diagram shows how authentication mechanisms map to internal processors and how configuration flows through the builder, while also showing the relationship between client-side HLSECDSA and server-side Security Setup operations:

```mermaid
graph LR
    AM["AuthenticationMechanism"] --> DM["DlmsConnection"]
    DM --> MD5P["HlsProcessorMd5"]
    DM --> SHA1P["HlsProcessorSha1"]
    DM --> SHA256P["HlsProcessorSha256"]
    DM --> GMACP["HlsProcessorGmac"]
    DM --> ECDSAP["HlsProcessorEcdsa"]
    SS["SecuritySuite"] --> DM
    SSB["SecuritySuiteBuilder"] --> SS
    SU["SecurityUtils"] --> SS
    ECP["EcSuite"] --> ECDSAP
    Client["Client SecuritySetup"] --> Peer["Server SecuritySetup v1"]
    Peer --> CertStore["Certificate Store"]
    Peer --> ECDH["ECDH Key Agreement"]
    Peer --> GenKeys["Generated Asymmetric Keys"]
```

**Diagram sources**
- [DlmsConnection.java:564-576](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L564-L576)
- [SecuritySuite.java:113-184](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L184)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [EcSuite.java:1-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L154)
- [SecuritySetup.java:248-335](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L248-L335)

**Section sources**
- [DlmsConnection.java:564-576](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L564-L576)
- [SecuritySuite.java:113-184](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L184)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [EcSuite.java:1-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L154)
- [SecuritySetup.java:248-335](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L248-L335)

## Performance Considerations
- Digest computations (MD5, SHA-1, SHA-256) are inexpensive but should still be avoided unnecessarily in tight loops.
- GMAC operations involve symmetric crypto primitives; ensure frame counters and IVs are handled efficiently.
- ECDSA operations are computationally more expensive than symmetric cryptography but provide stronger security guarantees.
- Avoid frequent reconfiguration of `SecuritySuite` during active sessions; reuse established suites where possible.
- Prefer SHA-256 or GMAC over MD5 and SHA-1 for better security margins, accepting minor CPU overhead.
- ECDSA performance depends on curve size: P-256 is faster than P-384 but both provide excellent security.
- Dedicated key operations add minimal overhead compared to global key operations.
- Server-side ECDH key agreement reuses the ephemeral key pair until regenerated, reducing repeated key-generation costs.
- Certificate import and removal operate on an in-memory list; keep the certificate store appropriately sized for deployment scale.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Authentication Failures
- Missing password for `LOW`:
  - Cause: Builder validation requires a password when `LOW` is selected.
  - Symptom: `IllegalArgumentException` indicating password is not set.
  - Fix: Provide a non-null password through `setPassword`.

- Missing or mismatched keys for `HLS5_GMAC`:
  - Cause: Both authentication key and global unicast encryption key must be supplied and have equal length.
  - Symptom: `IllegalArgumentException` indicating keys are missing or length mismatch.
  - Fix: Supply both keys and ensure their lengths match.

- Missing EC keys for `HLS7_ECDSA`:
  - Cause: Both EC private key and peer's EC public key must be provided for ECDSA authentication.
  - Symptom: `IllegalArgumentException` indicating EC keys are missing from security suite.
  - Fix: Provide both `setEcPrivateKey()` and `setEcPeerPublicKey()` with valid elliptic curve keys.

- Policy mismatch:
  - Cause: Selecting encryption policy without enabling an encryption algorithm, or selecting authentication policy without an HLS mechanism.
  - Symptom: `IllegalArgumentException` about missing cryptographic algorithm or missing HLS authentication.
  - Fix: Align `SecurityPolicy` with `EncryptionMechanism` and `AuthenticationMechanism`.

- Algorithm availability:
  - Cause: Required digest algorithm not installed in the runtime environment.
  - Symptom: IOException from MD/SHA processor indicating algorithm not installed.
  - Fix: Ensure the JVM/runtime supports the selected algorithm.

- ECDSA-specific failures:
  - Cause: Invalid EC key pair, mismatched curve parameters, or incorrect key usage.
  - Symptom: `IOException` from ECDSA signing or verification operations.
  - Fix: Ensure EC keys are valid, use correct curve (P-256 for suite 1, P-384 for suite 2), and verify key ownership.

- Association rejection:
  - Cause: Device and client disagree on mechanism, keys, or system title.
  - Symptom: Association fails during AARQ/AARE exchange.
  - Fix: Verify device configuration matches client `SecuritySuite`, especially system title, keys, and authentication mechanism.

- Dedicated key mismatches:
  - Cause: Device expects different dedicated key than what was negotiated.
  - Symptom: DED-tagged APDUs fail authentication or decryption.
  - Fix: Ensure dedicated key matches device configuration and use appropriate key length (16 bytes for AES-128, 32 bytes for AES-256).

### Security Setup Method Failures
- Invalid key-id for `key_agreement`:
  - Cause: `key_id` is outside the allowed range 0–3.
  - Symptom: `IllegalMethodAccessException` with `OTHER_REASON`.
  - Fix: Use only 0 (GUEK), 1 (GBEK), 2 (authentication key), or 3 (master key).

- Invalid peer public key for `key_agreement`:
  - Cause: The provided public key is malformed or not a valid EC point.
  - Symptom: `IllegalMethodAccessException` with `OTHER_REASON`.
  - Fix: Provide a valid X.509-encoded EC public key.

- Unsupported key usage for `generate_key_pair`:
  - Cause: Usage value is outside 0–2.
  - Symptom: `IllegalMethodAccessException` with `OTHER_REASON`.
  - Fix: Use 0 (digital signature), 1 (key agreement), or 2 (TLS).

- Weaker policy in `security_activate`:
  - Cause: Requested policy removes protection bits already activated.
  - Symptom: `IllegalMethodAccessException` with `OTHER_REASON`.
  - Fix: Only request policies that include the currently activated policy.

- Unused policy bits:
  - Cause: Bits 0 and 1 are set in the requested policy.
  - Symptom: `IllegalMethodAccessException` with `OTHER_REASON`.
  - Fix: Clear unused bits and use only defined policy bits.

- Invalid certificate identification:
  - Cause: Wrong structure format, wrong element types, or unsupported identification type.
  - Symptom: `IllegalMethodAccessException` with `TYPE_UNMATCHED` or `OTHER_REASON`.
  - Fix: Use the expected `certificate_identification` structure with entity or serial identification.

- Certificate not found during removal:
  - Cause: No matching certificate exists in the store.
  - Symptom: `IllegalMethodAccessException` with `OTHER_REASON`.
  - Fix: Confirm the serial number, issuer, entity, and type match an imported certificate.

### Configuration Reference Using SecuritySuiteBuilder
Examples of configuration patterns:

- NONE:
  - `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.NONE).build()`

- LOW:
  - `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.LOW).setPassword(passwordBytes).build()`

- HLS2_MD5:
  - `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS2_MD5).setAuthenticationKey(authKey).build()`

- HLS3_SHA1:
  - `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS3_SHA1).setAuthenticationKey(authKey).build()`

- HLS4_SHA256:
  - `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS4_SHA256).setAuthenticationKey(authKey).build()`

- HLS5_GMAC:
  - `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS5_GMAC).setAuthenticationKey(authKey).setGlobalUnicastEncryptionKey(encKey).build()`

- HLS7_ECDSA:
  - `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS7_ECDSA).setEcPrivateKey(privateKey).setEcPeerPublicKey(peerPublicKey).build()`

- With dedicated key:
  - `SecuritySuite.builder().setAuthenticationMechanism(AuthenticationMechanism.HLS5_GMAC).setAuthenticationKey(authKey).setGlobalUnicastEncryptionKey(encKey).setDedicatedKey(dedKey).build()`

CLI integration reference:
- The console client parser configures `SecuritySuiteBuilder` with authentication mechanism, encryption mechanism, authentication key, global encryption key, and password.

**Section sources**
- [SecuritySuite.java:169-177](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L169-L177)
- [SecuritySuite.java:227-243](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L227-L243)
- [SecuritySuite.java:287-301](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L287-L301)
- [ConsoleClientCliParser.java:290-337](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L290-L337)

### Best Practices for Production
- Prefer `HLS4_SHA256`, `HLS5_GMAC`, or `HLS7_ECDSA` over `HLS2_MD5` and `HLS3_SHA1`.
- Use `HLS7_ECDSA` for highest security requirements where asymmetric cryptography is supported.
- Use `HLS5_GMAC` when the device supports it and you need strong authentication and optional encryption.
- Protect secrets:
  - Store passwords and keys in secure storage.
  - Avoid hardcoding secrets in source code.
  - Securely manage EC private keys and ensure peer public keys are authentic.
- Validate configuration early:
  - Use builder validation to catch missing keys or incompatible policies before connecting.
  - Verify EC key pairs and curve compatibility before deployment.
- Monitor association failures:
  - Log mechanism names, key presence, and policy choices to diagnose mismatches.
  - Track ECDSA signature verification failures for debugging key management issues.
- Keep system titles and frame counters synchronized:
  - Especially important for HLS mechanisms and GMAC.
  - Critical for ECDSA as both system titles are included in signed messages.
- Use dedicated keys for service-specific security requirements:
  - Provides better isolation between different types of DLMS operations.
- Prefer AES-256-GCM (AES_GMC_256) over AES-128-GCM when performance allows for enhanced security.
- Choose appropriate ECDSA curve:
  - P-256 for general-purpose security with better performance.
  - P-384 for higher security requirements where performance is less critical.
- Treat Security Setup methods as privileged operations:
  - Restrict access to authenticated connections.
  - Validate policy strength increases before applying.
  - Validate key agreements before integrating derived keys into the active security suite.
- Manage certificates carefully:
  - Import only trusted X.509 v3 certificates.
  - Export only when required by operational workflow.
  - Remove expired or compromised certificates promptly.
  - Expect temporary failures for methods not yet fully implemented (certificate request generation and certificate export).

[No sources needed since this section provides general guidance]

## Conclusion
jDLMS implements DLMS authentication through a clear separation of configuration and execution:

- `AuthenticationMechanism` enumerates supported modes, with `LOW` for simple password authentication, HLS variants for stronger challenge-response authentication, and `HLS7_ECDSA` for elliptic curve-based mutual authentication.
- `SecuritySuite` and `SecuritySuiteBuilder` enforce consistent configuration of keys, passwords, encryption, policy, and EC keys.
- `DlmsConnection` orchestrates association, including HLS challenge-response flows and ECDSA signature verification.
- Internal processors implement digest, GMAC, and ECDSA algorithms for HLS.
- Optional dedicated key support enables service-specific dedicated ciphering per Green Book Ed.10.
- The server-side Security Setup interface class v1 exposes system-title attributes, certificate storage, policy activation, key transfer, ECDH-based key agreement, generated asymmetric keys, and certificate lifecycle methods.

For production systems, prefer HLS mechanisms with SHA-256, GMAC, or ECDSA, ensure correct key provisioning, validate security policies to avoid misconfiguration, consider dedicated keys for enhanced service isolation, leverage ECDSA for maximum security with asymmetric cryptography, and integrate server-side Security Setup operations only where the endpoint correctly implements certificate and key-agreement workflows.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Key Classes Summary
- `AuthenticationMechanism`: Enumerates authentication modes including the new ECDSA mechanism.
- `SecuritySuite`: Holds security configuration and exposes accessors for symmetric and asymmetric keys.
- `SecuritySuiteBuilder`: Validates and constructs `SecuritySuite` with comprehensive key validation.
- `HlsSecretProcessor` and implementations: Compute HLS challenge responses including ECDSA signatures.
- `EcSuite`: Provides elliptic curve cryptographic primitives for ECDSA and ECDH operations.
- `DlmsConnection`: Manages association and message encoding with ECDSA support.
- `SecurityUtils`: Provides AES and key-wrapping utilities for DLMS security setup.
- `SecuritySetupMethod`: Declares Security Setup interface class v1 methods 1–8.
- `SecuritySetupAttribute`: Declares Security Setup interface class v1 attributes 1–6.
- `SecuritySetup`: Implements server-side Security Setup v1 with certificates, policy strengthening, ECDH key agreement, generated key pairs, and certificate import/remove.

**Section sources**
- [AuthenticationMechanism.java:29-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L29-L130)
- [SecuritySuite.java:113-184](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L184)
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [EcSuite.java:1-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L154)
- [DlmsConnection.java:508-571](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L508-L571)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySetupMethod.java:27-44](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L27-L44)
- [SecuritySetupAttribute.java:24-35](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L24-L35)
- [SecuritySetup.java:63-555](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L63-L555)
- [SecuritySetupTest.java:82-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L82-L200)