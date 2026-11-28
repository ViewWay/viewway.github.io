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

# Security Suites and Authentication

<cite>
**Referenced Files in This Document**
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [SecuritySuiteImpl.java](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java)
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
- [SecurityUtils.java](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java)
- [HlsSecretProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java)
- [HlsProcessorMd5.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java)
- [HlsProcessorSha1.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java)
- [HlsProcessorSha256.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java)
- [HlsProcessorGmac.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java)
- [MdShaProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java)
- [GcmModule.java](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java)
- [FrameCounterReplayGuard.java](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java)
- [RandomSequenceGenerator.java](file://src/main/java/org/openmuc/jdlms/internal/security/RandomSequenceGenerator.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [CipheringTest.java](file://src/test/java/org/openmuc/jdlms/CipheringTest.java)
- [GmacTest.java](file://src/test/java/org/openmuc/jdlms/GmacTest.java)
- [SecurityUtilsTest.java](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)
10. [Appendices](#appendices)

## Introduction
This document explains the DLMS security model implemented by jDLMS, focusing on how clients authenticate to DLMS servers and how application data is protected. The library supports a progression from no security through low-level password authentication up to full High-Level Security (HLS), including MD5, SHA1, SHA256, and GMAC-based authentication, together with AES-GCM encryption. It also covers key management helpers, frame counter anti-replay protection, initialization vector handling, and practical configuration guidance using `SecuritySuiteBuilder`.

## Project Structure
The security implementation is split into public API types and internal cryptographic processors:

- Public API:
  - `SecuritySuite` and its builder define authentication mechanisms, encryption mechanisms, and security policies.
  - `AuthenticationMechanism` enumerates supported authentication levels.
  - `SecurityUtils` provides key wrapping/unwrapping, random key generation, and helper parameters for changing security settings on remote meters.

- Internal security components:
  - HLS secret processors implement challenge-response algorithms for MD5, SHA1, SHA256, and GMAC.
  - `GcmModule` performs AES-GCM encryption and decryption with proper IV construction and optional authenticated additional data.
  - `FrameCounterReplayGuard` enforces strictly increasing frame counters to prevent replay attacks.
  - `RandomSequenceGenerator` generates secure random challenges.
  - `APdu` decodes incoming APDUs and delegates decryption to `GcmModule`, passing along the replay guard.
  - `DlmsConnection` owns per-connection state such as the outgoing frame counter and the server-side replay guard.

```mermaid
graph TB
    ClientApp["Client Application"] --> DlmsConnection["DlmsConnection"]
    DlmsConnection --> APdu["APdu"]
    APdu --> GcmModule["GcmModule"]
    DlmsConnection --> ReplayGuard["FrameCounterReplayGuard"]
    DlmsConnection --> RandomGen["RandomSequenceGenerator"]
    DlmsConnection --> HlsProcessors["HLS Secret Processors"]
    HlsProcessors --> Md5Proc["HlsProcessorMd5"]
    HlsProcessors --> Sha1Proc["HlsProcessorSha1"]
    HlsProcessors --> Sha256Proc["HlsProcessorSha256"]
    HlsProcessors --> GmacProc["HlsProcessorGmac"]
    Md5Proc --> MdShaProc["MdShaProcessor"]
    Sha1Proc --> MdShaProc
    Sha256Proc --> MdShaProc
    GmacProc --> BcCrypto["BouncyCastle Crypto"]
    GcmModule --> BcCrypto
```

**Diagram sources**
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [APdu.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L120)
- [GcmModule.java:1-60](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L60)
- [FrameCounterReplayGuard.java:1-40](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L40)
- [RandomSequenceGenerator.java:1-36](file://src/main/java/org/openmuc/jdlms/internal/security/RandomSequenceGenerator.java#L1-L36)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-60](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L60)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)

**Section sources**
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecurityUtils.java:1-80](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L80)
- [GcmModule.java:1-60](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L60)
- [FrameCounterReplayGuard.java:1-40](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L40)
- [APdu.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L120)
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)

## Core Components
- `SecuritySuite`: Holds the active security configuration, including global unicast encryption key, authentication key, password, selected encryption mechanism, selected authentication mechanism, and security policy.
- `SecuritySuite.SecuritySuiteBuilder`: Validates configuration and builds immutable `SecuritySuite` instances. It ensures that required keys are present, key lengths match, and security policy matches the chosen mechanisms.
- `AuthenticationMechanism`: Enumerates authentication levels:
  - `ABSENT`: No authentication mechanism presented.
  - `NONE`: No authentication used.
  - `LOW`: Shared password authentication.
  - `HLS2_MD5`: HLS with MD5.
  - `HLS3_SHA1`: HLS with SHA-1.
  - `HLS4_SHA256`: HLS with SHA-256.
  - `HLS5_GMAC`: HLS with GMAC.
- `SecuritySuite.EncryptionMechanism`: Defines supported encryption algorithms; currently AES-GCM 128-bit (`AES_GMC_128`).
- `SecuritySuite.SecurityPolicy`: Describes whether messages are unsecured, authenticated only, encrypted only, or both authenticated and encrypted.
- `SecurityUtils`: Provides utilities for key wrapping and unwrapping using RFC 3394 with AES, generating random AES-128 keys, and constructing method parameters for updating meter security settings.
- HLS processors:
  - `HlsProcessorMd5`, `HlsProcessorSha1`, `HlsProcessorSha256` delegate to `MdShaProcessor`, which concatenates challenge and authentication key and hashes it.
  - `HlsProcessorGmac` computes a GMAC over a constructed input including security control byte, authentication key, and challenge, then returns a frame-counter-wrapped response.
- `GcmModule`: Encrypts and decrypts xDLMS APDUs using AES-GCM, building IVs from system title and frame counter, and optionally binding authentication key and security control byte as additional authenticated data.
- `FrameCounterReplayGuard`: Enforces strictly increasing received frame counters, allowing a small wrap-around window.
- `RandomSequenceGenerator`: Produces cryptographically secure random challenges.

**Section sources**
- [SecuritySuite.java:120-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L120-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecurityUtils.java:80-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L80-L202)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)
- [GcmModule.java:60-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L60-L165)
- [FrameCounterReplayGuard.java:40-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L40-L82)
- [RandomSequenceGenerator.java:1-36](file://src/main/java/org/openmuc/jdlms/internal/security/RandomSequenceGenerator.java#L1-L36)

## Architecture Overview
jDLMS separates security configuration from cryptography:

- Configuration layer:
  - `SecuritySuite` + `SecuritySuiteBuilder` define what protections apply and which keys are available.
  - `AuthenticationMechanism` selects the handshake algorithm family.
  - `EncryptionMechanism.AES_GMC_128` selects AES-GCM 128-bit encryption.
  - `SecurityPolicy.AUTHENTICATED`, `ENCRYPTED`, or `AUTHENTICATED_AND_ENCRYPTED` determines message protection.

- Handshake and processing layer:
  - For `LOW`, authentication uses a shared password directly during association.
  - For HLS variants, the client and server exchange challenges and compute responses using MD5, SHA1, SHA256, or GMAC.
  - For encrypted traffic, `GcmModule` encrypts APDUs using AES-GCM with an IV derived from system title and frame counter.

```mermaid
classDiagram
    class SecuritySuite {
        +getGlobalUnicastEncryptionKey()
        +getAuthenticationKey()
        +getPassword()
        +getEncryptionMechanism()
        +getAuthenticationMechanism()
        +getSecurityPolicy()
    }

    class SecuritySuiteBuilder {
        +setSecurityPolicy(policy)
        +setEncryptionMechanism(algo)
        +setAuthenticationMechanism(mech)
        +setGlobalUnicastEncryptionKey(key)
        +setAuthenticationKey(key)
        +setPassword(password)
        +build()
    }

    class AuthenticationMechanism {
        <<enumeration>>
        ABSENT
        NONE
        LOW
        HLS2_MD5
        HLS3_SHA1
        HLS4_SHA256
        HLS5_GMAC
        +isHlsMechanism()
    }

    class EncryptionMechanism {
        <<enumeration>>
        NONE
        AES_GMC_128
    }

    class SecurityPolicy {
        <<enumeration>>
        NOTHING
        AUTHENTICATED
        ENCRYPTED
        AUTHENTICATED_AND_ENCRYPTED
        +isAuthenticated()
        +isEncrypted()
    }

    class HlsSecretProcessor {
        <<interface>>
        +process(challenge, suite, systemTitle, frameCounter)
    }

    class HlsProcessorMd5
    class HlsProcessorSha1
    class HlsProcessorSha256
    class HlsProcessorGmac
    class MdShaProcessor

    SecuritySuiteBuilder --> SecuritySuite : "creates"
    SecuritySuite --> AuthenticationMechanism : "uses"
    SecuritySuite --> EncryptionMechanism : "uses"
    SecuritySuite --> SecurityPolicy : "uses"
    HlsProcessorMd5 ..|> HlsSecretProcessor
    HlsProcessorSha1 ..|> HlsSecretProcessor
    HlsProcessorSha256 ..|> HlsSecretProcessor
    HlsProcessorGmac ..|> HlsSecretProcessor
    HlsProcessorMd5 --> MdShaProcessor
    HlsProcessorSha1 --> MdShaProcessor
    HlsProcessorSha256 --> MdShaProcessor
```

**Diagram sources**
- [SecuritySuite.java:120-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L120-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)

## Detailed Component Analysis

### Security Suite Configuration
`SecuritySuite` encapsulates all security material and negotiated behavior. Its builder validates:

- If a security policy requires encryption, an encryption mechanism must be set.
- If a security policy requires authentication, an HLS authentication mechanism must be set.
- For `HLS5_GMAC`, both authentication key and encryption key must be non-null and have equal length.
- For `LOW`, a password must be provided.
- For any non-`NONE` encryption mechanism, the encryption key must match the expected bit length and the authentication key length must match if present.

The builder automatically derives a default security policy when none is explicitly set:

- HLS mechanism plus encryption mechanism → `AUTHENTICATED_AND_ENCRYPTED`.
- HLS mechanism without encryption → `AUTHENTICATED`.
- Non-HLS with encryption → `ENCRYPTED`.
- Otherwise → `NOTHING`.

`SecuritySuiteImpl` exposes internal setters used by the connection stack to update keys after successful negotiation or key transfer operations.

Practical implications:

- Use `SecuritySuite.builder()` to configure testing scenarios with `NONE` or `LOW`.
- For production-grade confidentiality and integrity, use `HLS5_GMAC` with `AES_GMC_128` and `AUTHENTICATED_AND_ENCRYPTED`.
- Always provide correctly sized keys: AES-128 requires 16-byte keys.

**Section sources**
- [SecuritySuite.java:120-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L120-L436)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)

### Authentication Mechanisms and Handshakes

#### SecuritySuite.NONE and ABSENT
- `NONE` means no authentication is performed.
- `ABSENT` indicates no authentication mechanism is presented in the association request.
- These modes offer no identity assurance and should only be used for isolated test environments.

#### SecuritySuite.LOW Password Authentication
- Uses a shared password configured via `SecuritySuiteBuilder.setPassword(...)`.
- The password participates in the association handshake.
- Suitable for simple local testing where network exposure is controlled.
- Not recommended for production because passwords are less robust than modern HMAC-based HLS protocols.

#### HLS with MD5, SHA1, SHA256
- `HLS2_MD5`, `HLS3_SHA1`, and `HLS4_SHA256` compute a response by hashing a challenge concatenated with the authentication key.
- The shared implementation is `MdShaProcessor.process(...)`, which constructs the input buffer as challenge bytes followed by authentication key bytes and applies the requested digest algorithm.
- These mechanisms provide mutual authentication when paired with appropriate security policy.

#### HLS with GMAC
- `HLS5_GMAC` uses GMAC over AES-GCM to produce an authentication token.
- `HlsProcessorGmac.process(...)` composes the MAC input with a security control byte, the authentication key, and the challenge, then returns a frame-counter-prefixed result.
- GMAC is preferred in modern deployments because it combines strong cryptographic assumptions with authenticated encryption when paired with AES-GCM.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Server as "Server"
    participant Challenge as "RandomSequenceGenerator"
    participant Hash as "MdShaProcessor"
    participant Gmac as "HlsProcessorGmac"

    Client->>Challenge: generateNewChallenge()
    Challenge-->>Client: random challenge
    Client->>Server: initiate association with mechanism identifier
    Server-->>Client: server challenge
    alt MD5, SHA1, or SHA256
        Client->>Hash: process(clientChallenge, authKey, algorithm)
        Hash-->>Client: hash response
        Client->>Server: send hash response
        Server->>Hash: process(serverChallenge, authKey, algorithm)
        Hash-->>Server: expected response
        Server-->>Client: accept or reject
    else GMAC
        Client->>Gmac: process(clientChallenge, authKey, systemTitle, frameCounter)
        Gmac-->>Client: GMAC response
        Client->>Server: send GMAC response
        Server->>Gmac: process(serverChallenge, authKey, systemTitle, frameCounter)
        Gmac-->>Server: expected GMAC response
        Server-->>Client: accept or reject
    end
```

**Diagram sources**
- [RandomSequenceGenerator.java:1-36](file://src/main/java/org/openmuc/jdlms/internal/security/RandomSequenceGenerator.java#L1-L36)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)

**Section sources**
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)

### GMAC Encryption and Message Protection
AES-GCM is used for confidentiality and, optionally, authenticity:

- `GcmModule.processPlain(...)` encrypts plaintext APDU data using:
  - A 12-byte IV formed by concatenating system title and 4-byte frame counter.
  - Additional authenticated data when the security policy requires authentication: the security control byte and the authentication key.
  - The resulting ciphertext includes tag bytes depending on whether authentication is enabled.
- `GcmModule.decrypt(...)` reverses this process:
  - Reconstructs the same IV from system title and frame counter.
  - Uses the same additional authenticated data rules.
  - Rejects tampered or malformed ciphertext.

Initialization vector handling:

- IV = system title || frame counter.
- Frame counter is a 32-bit value carried inside the encrypted payload.
- System title is exchanged during association and identifies the logical endpoint context.

Additional authenticated data:

- When authentication is enabled, the AEAD associated data contains the security control byte and the authentication key.
- This binds the authentication outcome to each encrypted frame.

```mermaid
flowchart TD
    Start(["Encrypt APDU"]) --> BuildFc["Build 4-byte frame counter"]
    BuildFc --> BuildIv["Build 12-byte IV from system title and frame counter"]
    BuildIv --> CheckAuth{"Authentication enabled?"}
    CheckAuth -->|Yes| CreateAad["Create AEAD from security control byte and authentication key"]
    CheckAuth -->|No| SkipAad["Use empty AEAD"]
    CreateAad --> GcmEncrypt["AES-GCM encrypt plaintext"]
    SkipAad --> GcmEncrypt
    GcmEncrypt --> TrimTag{"Authenticated?"}
    TrimTag -->|Yes| KeepFull["Keep full ciphertext with tag"]
    TrimTag -->|No| StripTag["Strip tag bytes"]
    KeepFull --> Assemble["Assemble protected APDU"]
    StripTag --> Assemble
    Assemble --> End(["Return encrypted APDU"])
```

**Diagram sources**
- [GcmModule.java:60-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L60-L165)

**Section sources**
- [GcmModule.java:60-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L60-L165)

### Frame Counter Protection Against Replay Attacks
Each protected APDU carries a frame counter. `FrameCounterReplayGuard.checkFrameCounter(...)` enforces:

- Strictly increasing frame counters across received protected APDUs.
- A small wrap-around window to tolerate legitimate counter wrap from `0xFFFFFFFF` to `0x00000000`.
- An `IOException` when a replayed or out-of-order APDU is detected.

The client connection maintains one replay guard instance per connection direction. Outgoing frames use a monotonically increasing counter initialized at `1`; incoming frames are validated against the last accepted counter.

Proper usage:

- Reset the guard when establishing a fresh association.
- Never reuse frame counters across associations unless the peer protocol guarantees monotonic restart semantics handled by the guard’s reset behavior.

**Section sources**
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [APdu.java:120-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L120-L220)

### Key Management and Key Wrapping
`SecurityUtils` provides:

- `wrapAesRFC3394Key(kek, key)`: wraps a symmetric key using AES key wrapping defined by RFC 3394.
- `unwrapAesRFC3394Key(kek, wrappedKey)`: unwraps a previously wrapped key.
- `generateAES128Key()`: generates a random 128-bit AES key.
- Helper methods for constructing method parameters to change security-related objects on the remote meter, such as global key transfer and security activation.

These utilities are important for:

- Distributing dedicated encryption or authentication keys securely using a master key or key encryption key.
- Rotating keys without exposing plaintext secrets on the wire.
- Validating symmetry between wrap and unwrap operations.

**Section sources**
- [SecurityUtils.java:80-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L80-L202)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)

### Relationship Between Authentication Mechanisms and Cipher Suites
- Authentication mechanism and encryption mechanism are independent but jointly determine effective security.
- Supported encryption mechanism: `AES_GMC_128`.
- Supported authentication mechanisms include `LOW`, `HLS2_MD5`, `HLS3_SHA1`, `HLS4_SHA256`, and `HLS5_GMAC`.
- Production-grade combinations:
  - `HLS5_GMAC` + `AES_GMC_128` + `AUTHENTICATED_AND_ENCRYPTED`.
  - `HLS4_SHA256` + `AES_GMC_128` + `AUTHENTICATED_AND_ENCRYPTED`.
  - `HLS3_SHA1` + `AES_GMC_128` + `AUTHENTICATED_AND_ENCRYPTED`.
- Testing-friendly combinations:
  - `NONE` + `NONE` + `NOTHING`.
  - `LOW` + `NONE` + `NOTHING` or `ENCRYPTED` when testing password-only flows.

Configuration validation prevents inconsistent states, such as requesting authenticated policy without an HLS mechanism or requesting encryption without a valid encryption mechanism.

**Section sources**
- [SecuritySuite.java:200-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L200-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)

## Dependency Analysis
The security subsystem has clear boundaries:

- `DlmsConnection` coordinates association, frame counters, and replay protection.
- `APdu` parses ACSE and COSEM payloads and decrypts protected APDUs.
- `GcmModule` is the single point for AES-GCM encryption and decryption.
- HLS processors depend only on `SecuritySuite` and standard Java crypto or BouncyCastle primitives.
- `FrameCounterReplayGuard` is stateful per communication direction and must be reset on association changes.

```mermaid
graph LR
    DlmsConnection --> APdu
    APdu --> GcmModule
    DlmsConnection --> FrameCounterReplayGuard
    DlmsConnection --> RandomSequenceGenerator
    DlmsConnection --> HlsProcessorMd5
    DlmsConnection --> HlsProcessorSha1
    DlmsConnection --> HlsProcessorSha256
    DlmsConnection --> HlsProcessorGmac
    HlsProcessorMd5 --> MdShaProcessor
    HlsProcessorSha1 --> MdShaProcessor
    HlsProcessorSha256 --> MdShaProcessor
    HlsProcessorGmac --> GcmModule
```

**Diagram sources**
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [APdu.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L120)
- [GcmModule.java:1-60](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L60)
- [FrameCounterReplayGuard.java:1-40](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L40)
- [RandomSequenceGenerator.java:1-36](file://src/main/java/org/openmuc/jdlms/internal/security/RandomSequenceGenerator.java#L1-L36)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)

**Section sources**
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [APdu.java:1-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L220)
- [GcmModule.java:1-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L165)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)

## Performance Considerations
- AES-GCM is efficient and suitable for real-time metering traffic.
- GMAC-based authentication adds minimal overhead compared to MD5/SHA1/SHA256 hashing for handshake responses.
- Avoid unnecessary object creation in hot paths: the current implementations construct buffers for IVs and MAC inputs, which is acceptable for typical DLMS transaction rates.
- Prefer `HLS5_GMAC` in performance-sensitive production systems because it aligns with modern authenticated encryption and avoids weaker hash families.
- Key wrapping/unwrapping should be performed during setup or key rotation, not per request.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common issues and resolutions:

- **Invalid key length**:
  - Symptom: Builder throws an illegal argument exception about invalid key length.
  - Cause: Provided encryption key is not 16 bytes for AES-GCM 128, or authentication key length does not match encryption key length.
  - Resolution: Ensure both keys are 16 bytes and match when using `HLS5_GMAC`.

- **Missing password for LOW authentication**:
  - Symptom: Builder throws an illegal argument exception stating password is not set.
  - Cause: Using `LOW` without calling `setPassword(...)`.
  - Resolution: Provide a password before building the security suite.

- **Security policy mismatch**:
  - Symptom: Builder rejects configuration when encryption is requested without an encryption mechanism, or authentication is requested without an HLS mechanism.
  - Cause: Inconsistent combination of `SecurityPolicy` and selected mechanisms.
  - Resolution: Set `AES_GMC_128` when using `ENCRYPTED` or `AUTHENTICATED_AND_ENCRYPTED`, and use an HLS mechanism when using `AUTHENTICATED` or `AUTHENTICATED_AND_ENCRYPTED`.

- **Decryption failures**:
  - Symptom: Decryption throws an IO exception indicating inability to decipher the APDU.
  - Cause: Mismatched system title, frame counter, additional authenticated data, or corrupted ciphertext.
  - Resolution: Verify system title exchange, ensure consistent security policy and keys, and inspect frame counter continuity.

- **Replay detection errors**:
  - Symptom: IO exception reporting replayed or out-of-order protected APDU.
  - Cause: Received frame counter is not greater than the last accepted counter and is not within the wrap window.
  - Resolution: Confirm that each connection maintains its own `FrameCounterReplayGuard`, reset guards on new associations, and avoid reusing stale state.

- **Algorithm not installed**:
  - Symptom: IO exception stating that MD5, SHA1, or SHA256 is not installed.
  - Cause: Runtime environment lacks the required message digest provider.
  - Resolution: Configure the runtime to install the required algorithm providers.

- **Key wrapping mismatches**:
  - Symptom: Unwrap fails with an invalid cipher text exception.
  - Cause: Wrong key encryption key, truncated wrapped key, or corrupted data.
  - Resolution: Verify the master key, confirm RFC 3394 compatibility, and validate wrapped key length.

Validation tests demonstrate correct behavior:

- GMAC test verifies processor output against a known standard example.
- Ciphering tests verify encryption, decryption, and authenticated vs unauthenticated ciphertext shapes.
- Key wrapping tests verify symmetry and correctness against expected values.

**Section sources**
- [SecuritySuite.java:200-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L200-L436)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)
- [GcmModule.java:100-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L100-L165)
- [FrameCounterReplayGuard.java:40-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L40-L82)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)

## Conclusion
jDLMS implements a clear and extensible DLMS security model. Clients can start with simple unsecured or LOW-password setups for testing, then move to HLS authentication with MD5, SHA1, SHA256, or GMAC, and finally adopt AES-GCM encryption for confidentiality and integrity. Production deployments should prefer `HLS5_GMAC` combined with `AES_GMC_128` and `AUTHENTICATED_AND_ENCRYPTED`, manage keys using RFC 3394 wrapping, enforce strict frame counter ordering, and carefully validate security policy configuration. Proper initialization vectors, additional authenticated data, and per-association replay guards are essential to secure communications.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Practical Setup Examples

- Testing with no security:
  - Use `SecuritySuite.builder().build()` for unsecured traffic.
  - Suitable only for isolated development environments.

- Testing with LOW password authentication:
  - Use `setAuthenticationMechanism(AuthenticationMechanism.LOW)` and `setPassword(...)`.
  - Useful for validating association flow without complex key management.

- Production-grade secure deployment:
  - Use `setAuthenticationMechanism(AuthenticationMechanism.HLS5_GMAC)`.
  - Use `setEncryptionMechanism(EncryptionMechanism.AES_GMC_128)`.
  - Use `setSecurityPolicy(SecurityPolicy.AUTHENTICATED_AND_ENCRYPTED)`.
  - Provide matching-length 16-byte encryption and authentication keys.
  - Generate random keys with `SecurityUtils.generateAES128Key()` when appropriate.
  - Use `SecurityUtils.wrapAesRFC3394Key(...)` and `unwrapAesRFC3394Key(...)` for secure key distribution.
  - Maintain separate `FrameCounterReplayGuard` instances per connection and reset them on new associations.

Reference examples in tests:

- GMAC processor reference example:
  - See [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58).

- Encrypted APDU examples:
  - See [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172).

- Key wrapping symmetry:
  - See [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71).

**Section sources**
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [SecurityUtilsTest.java:1-71](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java#L1-L71)
- [SecuritySuite.java:200-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L200-L436)
- [SecurityUtils.java:80-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L80-L202)