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

# Encryption and Signing

<cite>
**Referenced Files in This Document**
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [SecuritySuiteImpl.java](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java)
- [EcSuite.java](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java)
- [GcmModule.java](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java)
- [HlsSecretProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java)
- [HlsProcessorGmac.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java)
- [HlsProcessorMd5.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java)
- [HlsProcessorSha1.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java)
- [HlsProcessorSha256.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java)
- [MdShaProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java)
- [FrameCounterReplayGuard.java](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [AssociationMessenger.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java)
- [SecurityUtils.java](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java)
- [SecuritySetupAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [General_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java)
- [General_Signing.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Signing.java)
- [General_Ded_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java)
- [General_Glo_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java)
- [CipheringTest.java](file://src/test/java/org/openmuc/jdlms/CipheringTest.java)
- [GmacTest.java](file://src/test/java/org/openmuc/jdlms/GmacTest.java)
- [FrameCounterReplayGuardTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuardTest.java)
- [DedicatedKeySelectionTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java)
- [EcSuiteTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/EcSuiteTest.java)
</cite>

## Update Summary
**Changes Made**
- Added documentation for General Protection (tag 219 General-GLO-Ciphering) support
- Updated Security Suite to include generalProtection field and builder configuration
- Added X25519/XDH key agreement support alongside existing P-256/P-384 ECDH paths
- Documented CertificateInfo attribute support in SecuritySetupAttribute enum
- Updated APDU wrapping logic to use General-GLO-Ciphering when negotiated
- Enhanced security setup capabilities with certificate management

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

## Introduction
This document explains the jDLMS encryption and signing capabilities with a focus on Galois/Counter Mode (GMAC and AES-GCM) for data confidentiality, integrity, and message authentication in High Level Security scenarios. It covers:

- The cipher abstraction used for APDU-level protection with service-specific key selection.
- The GMAC-based HLS secret processor and signature verification path.
- Key management through `SecurityUtils` and DLMS security setup objects.
- Frame counter replay protection.
- Integration with BouncyCastle cryptographic primitives.
- Handling encrypted COSEM objects and large data transfers.
- **New**: General Protection via tag 219 General-GLO-Ciphering wrappers.
- **New**: X25519/XDH key agreement alongside traditional ECDH curves.
- **New**: Certificate management through SecuritySetupAttribute.CERTIFICATES.
- Performance and memory considerations for high-throughput operations.

## Project Structure
The relevant security implementation is concentrated under the internal security package, with public configuration exposed through `SecuritySuite`, connection integration through `DlmsConnection` and `APdu`, and protocol object models generated under `java-gen`.

```mermaid
graph TB
  subgraph "Public API"
    SS["SecuritySuite<br/>SecuritySuiteImpl"]
    SU["SecurityUtils"]
    SSA["SecuritySetupAttribute"]
  end

  subgraph "Protocol Layer"
    DC["DlmsConnection"]
    AM["AssociationMessenger"]
    AP["APdu"]
    CO["COSEMpdu"]
  end

  subgraph "Security Core"
    ES["EcSuite"]
    GM["GcmModule"]
    HSP["HlsSecretProcessor"]
    HM["HlsProcessorMd5"]
    HS1["HlsProcessorSha1"]
    HS256["HlsProcessorSha256"]
    HG["HlsProcessorGmac"]
    FCG["FrameCounterReplayGuard"]
  end

  subgraph "Generated Models"
    GC["General_Ciphering"]
    GS["General_Signing"]
    GDC["General_Ded_Ciphering"]
    GG["General_Glo_Ciphering"]
  end

  SS --> ES
  SS --> GM
  SS --> HSP
  SU --> SS
  SSA --> SS
  DC --> AP
  AM --> AP
  AP --> GM
  AP --> FCG
  DC --> HSP
  HSP --> HG
  HSP --> HM
  HSP --> HS1
  HSP --> HS256
  CO --> GC
  CO --> GS
  CO --> GDC
  CO --> GG
```

**Diagram sources**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySetupAttribute.java:1-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L1-L54)
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [APdu.java:1-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L220)
- [GcmModule.java:1-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L181)
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [COSEMpdu.java:180-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L180-L200)
- [General_Ciphering.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java#L1-L144)
- [General_Signing.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Signing.java#L1-L144)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)

**Section sources**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [APdu.java:1-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L220)
- [COSEMpdu.java:180-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L180-L200)

## Core Components
- **Security Suite**: Holds keys, selected encryption mechanism, authentication mechanism, and security policy. It validates inputs and builds immutable-looking configurations via a builder. Supports both global unicast and service-specific dedicated encryption keys, plus **new** general protection flag for wrapper-based encryption.
- **EC Suite**: Provides elliptic curve cryptography operations including **new** X25519/XDH key agreement alongside existing P-256/P-384 ECDH support.
- **GcmModule**: Implements AES-GCM encryption and decryption for APDUs with intelligent key selection based on APDU tags, including frame counter handling, IV derivation, optional authenticated-data binding, and Security_Suite_Id encoding in control bytes.
- **HLS Secret Processors**: Implement challenge-response processing for MD5, SHA-1, SHA-256, and GMAC.
- **Frame Counter Replay Guard**: Enforces strictly increasing frame counters to prevent replay attacks.
- **APdu Decoder**: Coordinates decryption and optional replay checking during inbound message processing.
- **DlmsConnection & AssociationMessenger**: Drive association, challenge exchange, and HLS processor selection, now with **new** General-GLO-Ciphering support.
- **SecurityUtils**: Provides key generation, wrapping/unwrapping with RFC 3394, and DLMS method parameters for remote key updates.
- **SecuritySetupAttribute**: Enumerates security setup attributes including **new** CERTIFICATES support.
- **Generated COSEM Objects**: Represent General Ciphering, General Signing, and dedicated/global ciphering containers, including **new** General_Glo_Ciphering for tag 219.

**Section sources**
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [EcSuite.java:45-130](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L45-L130)
- [GcmModule.java:1-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L181)
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [APdu.java:1-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L220)
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySetupAttribute.java:1-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L1-L54)

## Architecture Overview
The encryption and signing stack integrates at three layers with **new** General Protection support:

1. **Association and Authentication Layer**: `DlmsConnection` negotiates the security context, exchanges challenges, and selects an HLS processor. Both client and server now negotiate General Protection capability.
2. **Transport Protection Layer**: `APdu` wraps or unwraps COSEM PDUs using either flat GLO/DED ciphering or **new** General-GLO-Ciphering (tag 219) wrappers with AES-GCM, while `FrameCounterReplayGuard` protects against replays. Tag-based key selection determines whether to use global or dedicated encryption keys.
3. **Application Data Layer**: Encrypted content may be wrapped in COSEM General Ciphering structures for larger payloads or specific use cases.

```mermaid
sequenceDiagram
  participant Client as "Client"
  participant Conn as "DlmsConnection"
  participant Sec as "SecuritySuite"
  participant Hls as "HlsSecretProcessor"
  participant Apdu as "APdu"
  participant Cfg as "GcmModule"
  participant Guard as "FrameCounterReplayGuard"
  participant Wrapper as "General_Glo_Ciphering"

  Client->>Conn: connect()
  Conn->>Sec: getAuthenticationMechanism()
  Conn->>Conn: generate client-to-server challenge
  Conn->>Hls: select processor by mechanism
  Conn-->>Client: AARQ + xDLMS initiate request

  Note over Client,Conn: Negotiate General Protection capability

  Client->>Conn: receive response
  Conn->>Apdu: decode(bytes, serverSystemTitle, frameCounter, securitySuite, rawBuilder, replayGuard)
  
  alt General Protection Enabled
    Apdu->>Wrapper: wrap/unwrap General-GLO-Ciphering (tag 219)
    Wrapper->>Cfg: decrypt(ciphertext, systemTitle, securitySuite, replayGuard)
  else Flat GLO Ciphering
    Apdu->>Cfg: decrypt(ciphertext, systemTitle, securitySuite, replayGuard)
  end
  
  Cfg->>Guard: checkFrameCounter(receivedFrameCounter)
  Guard-->>Cfg: ok or throw
  Cfg-->>Apdu: plaintext PDU
  Apdu-->>Conn: decoded COSEM PDU
```

**Diagram sources**
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [APdu.java:1-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L220)
- [GcmModule.java:1-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L181)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)

## Detailed Component Analysis

### General Protection with General-GLO-Ciphering (Tag 219)
**New Feature**: The implementation now supports General Protection through General-GLO-Ciphering wrappers (tag 219) as an alternative to flat service-specific GLO ciphering:

- **General Protection Flag**: `SecuritySuite.generalProtection` indicates whether General Protection is enabled for an association.
- **Negotiation**: General Protection is negotiated during association establishment via conformance blocks (Green Book Ed.10, 9.1.4.4.8).
- **Wrapper Application**: When enabled, data APDUs are wrapped in General_Glo_Ciphering objects before AES-GCM encryption.
- **Conditional Usage**: Both `DlmsConnection.useGeneralGloCiphering()` and `AssociationMessenger.useGeneralGloCiphering()` check if General Protection is enabled, the APDU is not an ACSE APDU, and the peer's system title is known.
- **Backward Compatibility**: Falls back to flat GLO ciphering when General Protection is not available or not configured.

```mermaid
flowchart TD
  Start(["Process APDU"]) --> CheckGP{"General Protection<br/>Enabled?"}
  CheckGP -->|Yes| CheckContext{"Is ACSE APDU?<br/>System Title Known?"}
  CheckGP -->|No| UseFlat["Use Flat GLO Ciphering"]
  CheckContext -->|No| UseFlat
  CheckContext -->|Yes| Wrap["Wrap with General_Glo_Ciphering<br/>(Tag 219)"]
  Wrap --> Encrypt["Encrypt with AES-GCM"]
  UseFlat --> Encrypt
  Encrypt --> End(["Return Protected APDU"])
```

**Diagram sources**
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)

**Section sources**
- [SecuritySuite.java:40-130](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L40-L130)
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)

### X25519/XDH Key Agreement Support
**New Feature**: `EcSuite` now provides X25519 key agreement capabilities alongside existing P-256/P-384 ECDH support:

- **X25519 Curve**: Uses RFC 7748 X25519 curve via JCE XDH API for efficient key agreement.
- **Key Generation**: `newX25519KeyPair()` generates fresh X25519 key pairs using XDH KeyPairGenerator.
- **Shared Secret Derivation**: `x25519()` derives 32-byte shared secrets between private and public keys.
- **Compatibility**: Maintains existing `CURVE_P256`, `CURVE_P384`, `newKeyPair()`, and `ecdh()` methods.
- **Provider Requirements**: Requires JCE provider support for XDH algorithm.

```mermaid
classDiagram
  class EcSuite {
    <<utility>>
    +String CURVE_P256
    +String CURVE_P384
    +String CURVE_X25519
    +newKeyPair(String) KeyPair
    +ecdh(PrivateKey, PublicKey) byte[]
    +newX25519KeyPair() KeyPair
    +x25519(PrivateKey, PublicKey) byte[]
  }

  class TraditionalECDH {
    +P-256 Curve
    +P-384 Curve
    +Standard EC Keys
  }

  class X25519 {
    +RFC 7748
    +XDH Algorithm
    +32-byte Secrets
  }

  EcSuite --> TraditionalECDH : "supports"
  EcSuite --> X25519 : "adds support"
```

**Diagram sources**
- [EcSuite.java:45-130](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L45-L130)

**Section sources**
- [EcSuite.java:45-130](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L45-L130)
- [EcSuiteTest.java:110-154](file://src/test/java/org/openmuc/jdlms/internal/security/EcSuiteTest.java#L110-L154)

### Certificate Management Support
**New Feature**: `SecuritySetupAttribute` now includes CERTIFICATES attribute for certificate management:

- **Certificate Attribute**: `CERTIFICATES(6)` enables certificate storage and retrieval.
- **Integration**: Works with existing security setup workflow for managing digital certificates.
- **Use Cases**: Enables certificate-based authentication and trust chain validation.

```mermaid
enum SecuritySetupAttribute {
    LOGICAL_NAME(1),
    SECURITY_POLICY(2),
    SECURITY_SUITE(3),
    CLIENT_SYSTEM_TITLE(4),
    SERVER_SYSTEM_TITLE(5),
    CERTIFICATES(6)
}
```

**Diagram sources**
- [SecuritySetupAttribute.java:25-31](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L25-L31)

**Section sources**
- [SecuritySetupAttribute.java:25-31](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L25-L31)

### GMAC and AES-GCM Confidentiality and Integrity with Service-Specific Key Selection
`GcmModule` implements the transport-layer confidentiality and integrity protection with intelligent key selection based on APDU tags:

- **Encryption (`processPlain`)**:
  - Selects encryption key based on APDU tag: DED-tagged APDUs (tags 208–215 and general-ded-ciphering tag 220) use the dedicated key when available, otherwise global unicast key.
  - Builds an IV from system title and frame counter.
  - Optionally binds additional associated data when authentication is enabled.
  - Encrypts APDU bytes with AES-GCM and constructs the protected frame with control byte, length, frame counter, and ciphertext.
  - Writes Security_Suite_Id into SC bits 3..0 instead of masking them off.
  - Selects full or truncated MAC depending on whether the security policy requires authentication.
- **Decryption (`decrypt`)**:
  - Reads the frame counter and performs anti-replay validation through `FrameCounterReplayGuard` when provided.
  - Derives the same IV and additional associated data.
  - Decrypts and verifies the MAC; throws I/O exceptions on invalid ciphertext.

Key properties:
- Uses `AESEngine` and `GCMBlockCipher` with `BasicGCMMultiplier`.
- IV length is 96 bits; MAC length is either 128-bit full tag or truncated to 96 bits when unauthenticated.
- Additional associated data includes the security control byte and authentication key when authenticated.
- **Service-Specific Dedicated Ciphering (SSDC)**: Supports per-service key selection based on APDU tags per Green Book Ed.10, Section 9.2.7.3.

```mermaid
flowchart TD
  Start(["Encrypt Plain APDU"]) --> GetTag["Get APDU tag"]
  GetTag --> CheckTag{"DED-tagged?<br/>tag 208-215 or 220"}
  CheckTag -->|Yes| SelectDed["Select dedicated key if available"]
  CheckTag -->|No| SelectGlobal["Select global unicast key"]
  SelectDed --> BuildFC["Build frame counter bytes"]
  SelectGlobal --> BuildFC
  BuildFC --> BuildIV["Build IV from systemTitle + frameCounter"]
  BuildIV --> CheckAuth{"Authenticated?"}
  CheckAuth -->|Yes| BuildAAD["Build AAD from controlByte + authKey"]
  CheckAuth -->|No| NoAAD["Use empty AAD"]
  BuildAAD --> InitGCM["Init AEADParameters"]
  NoAAD --> InitGCM
  InitGCM --> Encrypt["Encrypt with AES-GCM"]
  Encrypt --> EncodeSC["Encode Security_Suite_Id in SC bits 3..0"]
  EncodeSC --> TruncateTag{"Policy authenticated?"}
  TruncateTag -->|Yes| KeepFull["Keep full tag"]
  TruncateTag -->|No| Trunc["Truncate MAC to 96 bits"]
  KeepFull --> Pack["Pack tag, length, control, frameCounter, ciphertext"]
  Trunc --> Pack
  Pack --> End(["Return Protected APDU"])
```

**Diagram sources**
- [GcmModule.java:43-85](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L43-L85)
- [GcmModule.java:146-152](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L146-L152)
- [GcmModule.java:154-172](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L154-L172)

**Section sources**
- [GcmModule.java:43-85](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L43-L85)
- [GcmModule.java:146-152](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L146-L152)
- [GcmModule.java:154-172](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L154-L172)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

### Service-Specific Dedicated Ciphering (SSDC)
The implementation now supports service-specific dedicated ciphering where different services can use different encryption keys:

- **DED-tagged APDUs (208–215)**: These are DLMS service-specific APDUs that route through dedicated keys when configured.
- **General-Ded-Ciphering (tag 220)**: A special container for dedicated ciphering operations.
- **Key Selection Logic**: When a dedicated key is configured, DED-tagged APDUs automatically use it; otherwise, they fall back to the global unicast key.
- **Compliance**: Follows Green Book Ed.10, Section 9.2.7.3 for service-specific dedicated ciphering.

```mermaid
flowchart TD
  APDU["Protected APDU"] --> CheckTag{"Check APDU tag"}
  CheckTag -->|208-215| IsDed{"Has dedicated key?"}
  CheckTag -->|220| IsDed
  CheckTag -->|Other| UseGlobal["Use Global Unicast Key"]
  IsDed -->|Yes| UseDed["Use Dedicated Key"]
  IsDed -->|No| UseGlobal
  UseDed --> EncryptDed["Encrypt with Dedicated Key"]
  UseGlobal --> EncryptGlobal["Encrypt with Global Key"]
  EncryptDed --> Done["Complete"]
  EncryptGlobal --> Done
```

**Diagram sources**
- [GcmModule.java:146-152](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L146-L152)
- [DedicatedKeySelectionTest.java:50-65](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L50-L65)

**Section sources**
- [GcmModule.java:146-152](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L146-L152)
- [DedicatedKeySelectionTest.java:50-78](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L50-L78)

### Security Control Byte with Security_Suite_Id Encoding
The security control byte now properly encodes the Security_Suite_Id in bits 3..0:

- **Bit Layout**: Bits 5 and 4 indicate encryption and authentication flags, while bits 3..0 carry the Security_Suite_Id value.
- **Encoding Method**: The Security_Suite_Id is derived from the encryption mechanism code and masked to 4 bits.
- **Compliance**: Follows Green Book Ed.10, Table 37 for proper Security_Suite_Id representation.
- **Previous Behavior**: Earlier versions masked off these bits, but the current implementation correctly writes the suite identifier.

```mermaid
flowchart TD
  Start(["Create Security Control Byte"]) --> Clear["Clear all bits"]
  Clear --> SetEnc["Set bit 5: encrypted flag"]
  SetEnc --> SetAuth["Set bit 4: authenticated flag"]
  SetAuth --> EncodeSuite["Encode Security_Suite_Id in bits 3..0"]
  EncodeSuite --> Return["Return control byte"]
```

**Diagram sources**
- [GcmModule.java:154-172](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L154-L172)

**Section sources**
- [GcmModule.java:154-172](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L154-L172)

### HLS Secret Processor Abstraction
The HLS secret processor abstraction supports multiple authentication algorithms:

- `HlsSecretProcessor`: Common interface for challenge processing.
- `HlsProcessorMd5`: Uses MD5 digest over challenge and authentication key.
- `HlsProcessorSha1`: Uses SHA-1 digest.
- `HlsProcessorSha256`: Uses SHA-256 digest.
- `HlsProcessorGmac`: Implements GMAC over a structured input containing security control, authentication key, and challenge, producing a 96-bit MAC and returning a frame-like structure.

MD5/SHA variants share `MdShaProcessor.process`, which composes challenge and authentication key and delegates to `MessageDigest`. GMAC uses BouncyCastle's `GMac` with `GCMBlockCipher` and `AESEngine`.

```mermaid
classDiagram
  class HlsSecretProcessor {
    <<interface>>
    +process(challenge, securitySuite, systemTitle, frameCounter) byte[]
  }

  class HlsProcessorMd5
  class HlsProcessorSha1
  class HlsProcessorSha256
  class HlsProcessorGmac
  class MdShaProcessor

  HlsProcessorMd5 ..|> HlsSecretProcessor
  HlsProcessorSha1 ..|> HlsSecretProcessor
  HlsProcessorSha256 ..|> HlsSecretProcessor
  HlsProcessorGmac ..|> HlsSecretProcessor
  HlsProcessorMd5 --> MdShaProcessor : "uses"
  HlsProcessorSha1 --> MdShaProcessor : "uses"
  HlsProcessorSha256 --> MdShaProcessor : "uses"
```

**Diagram sources**
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)

**Section sources**
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)

### Signature Verification and Message Authentication
The generated model `General_Signing` represents a DLMS general signing container that carries application content and a signature. While this repository exposes the ASN.1 model for encoding and decoding, the actual cryptographic signature algorithm and verification are not implemented in the analyzed source files. Consumers should treat `General_Signing.content` as the authenticated payload and `General_Signing.signature` as the opaque signature value produced by the peer.

In contrast, GMAC-based HLS authentication provides message authentication at the HL7/Layer boundary through the GMAC processor and AES-GCM transport protection.

```mermaid
erDiagram
  GENERAL_SIGNING {
    unsigned32 transaction_id
    octet_string originator_system_title
    octet_string recipient_system_title
    optional octet_string date_time
    optional octet_string other_information
    octet_string content
    octet_string signature
  }
```

**Diagram sources**
- [General_Signing.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Signing.java#L1-L144)

**Section sources**
- [General_Signing.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Signing.java#L1-L144)

### Key Management Operations
`SecurityUtils` provides:

- **Key ID enumeration**: Global unicast encryption key, global broadcast encryption key, and authentication key.
- **Remote key update**: Generates a method parameter for the DLMS `Global Key Transfer` operation using RFC 3394 key wrapping around AES.
- **Security policy activation**: Produces a method parameter for activating a security policy on the device.
- **Key wrapping utilities**: Wraps and unwraps AES keys using BouncyCastle's `RFC3394WrapEngine`.
- **Random key generation**: Creates random 128-bit AES keys.
- **Dedicated key support**: Allows setting service-specific dedicated encryption keys alongside global keys.

Key lifecycle operations typically involve:

1. Generate or obtain a master key (KEK).
2. Wrap new session keys with KEK.
3. Send `Global Key Transfer` to the device.
4. Activate the desired security policy.
5. Rotate keys periodically by repeating steps 1–4.
6. Configure dedicated keys for specific services as needed.

```mermaid
flowchart TD
  Start(["Key Lifecycle"]) --> Gen["Generate or load KEK"]
  Gen --> Wrap["Wrap new key with KEK"]
  Wrap --> DedKey{"Configure dedicated key?"}
  DedKey -->|Yes| SetDed["Set dedicated key for services"]
  DedKey -->|No| SkipDed["Skip dedicated key setup"]
  SetDed --> Send["Send SecuritySetup MethodParameter"]
  SkipDed --> Send
  Send --> Activate["Activate Security Policy"]
  Activate --> Rotate{"Rotate later?"}
  Rotate -->|Yes| Gen
  Rotate -->|No| End(["Operate with active keys"])
```

**Diagram sources**
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)

**Section sources**
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)

### Configuration and Builder Validation
`SecuritySuite` enforces consistent configuration:

- Validates that encryption mechanisms require matching key lengths.
- Requires passwords for LOW authentication.
- Requires HLS authentication mechanisms when authenticated or authenticated-and-encrypted policies are selected.
- Defaults security policy intelligently based on configured mechanisms.
- Supports both global unicast and dedicated encryption keys simultaneously.
- **New**: Supports general protection flag configuration via `setGeneralProtection(boolean)`.

The builder also prevents invalid combinations such as selecting encryption without a cryptographic algorithm or selecting authentication without HLS.

**Section sources**
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)

### Frame Counter Protection Against Replay Attacks
`FrameCounterReplayGuard` ensures that received protected APDUs carry strictly increasing frame counters:

- Accepts the first frame counter without comparison.
- Rejects non-increasing counters unless a plausible wrap-around occurs near 32-bit overflow.
- Allows reset between associations so peers can restart counters safely.

`GcmModule.decrypt` reads the frame counter from the protected frame and calls the guard before decryption. `APdu.decode` forwards the guard to enable integrated replay checking.

```mermaid
flowchart TD
  In(["checkFrameCounter(value)"]) --> Validate["Validate 32-bit range"]
  Validate --> First{"First frame?"}
  First -->|Yes| Store["Store lastFrameCounter"]
  First -->|No| Compare["Compare with lastFrameCounter"]
  Compare --> Increasing{"Strictly increasing?"}
  Increasing -->|Yes| Update["Update lastFrameCounter"]
  Increasing -->|No| WrapCheck{"Plausible wrap?"}
  WrapCheck -->|Yes| Update
  WrapCheck -->|No| Reject["Throw IOException"]
  Store --> End(["Accept"])
  Update --> End
  Reject --> End
```

**Diagram sources**
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [GcmModule.java:101-120](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L101-L120)
- [APdu.java:1-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L220)

**Section sources**
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [FrameCounterReplayGuardTest.java:1-96](file://src/test/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuardTest.java#L1-L96)

### BouncyCastle Cryptographic Primitives Integration
jDLMS integrates BouncyCastle directly:

- `AESEngine` provides the AES block cipher primitive.
- `GCMBlockCipher` implements AES-GCM mode.
- `BasicGCMMultiplier` supplies the finite field multiplier required by GMAC/AES-GCM.
- `RFC3394WrapEngine` performs standard key wrapping for secure key distribution.
- `InvalidCipherTextException` indicates malformed or tampered ciphertext.

These primitives are encapsulated behind `GcmModule` and `SecurityUtils`, keeping higher layers independent of provider details.

**Section sources**
- [GcmModule.java:1-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L181)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)

### Handling Encrypted COSEM Objects and Large Data Transfers
Encrypted application data can appear in two ways:

1. **APDU-level protection**: Most DLMS messages are wrapped by `GcmModule` before being sent over ACSE/transport, with automatic key selection based on APDU tags.
2. **COSEM General Ciphering containers**: `General_Ciphering`, `General_Ded_Ciphering`, and **new** `General_Glo_Ciphering` represent DLMS objects that may contain additional encrypted content, metadata, and optional key information.

For large data transfers, consumers should:

- Use appropriate maximum PDU sizes negotiated during association.
- Prefer APDU-level encryption for normal requests/responses.
- Use DLMS General Block Transfer where applicable to chunk large COSEM payloads.
- Treat `General_Ciphering.ciphered_content` as opaque encrypted data and rely on higher layers to manage context and reassembly.
- Leverage service-specific dedicated ciphering for sensitive operations requiring separate key management.
- **New**: Consider General Protection (tag 219) for enhanced security isolation when both peers support it.

```mermaid
graph LR
  APDU["Protected APDU"] --> GP{"General Protection?"}
  GP -->|Yes| Wrapper["General_Glo_Ciphering<br/>(Tag 219)"]
  GP -->|No| KeySel["Key Selection<br/>Global vs Dedicated"]
  Wrapper --> KeySel
  KeySel --> COSEM["COSEMpdu"]
  COSEM --> ENC_OBJ["General_Ciphering / General_Ded_Ciphering / General_Glo_Ciphering"]
  ENC_OBJ --> PAYLOAD["Encrypted COSEM Content"]
```

**Diagram sources**
- [COSEMpdu.java:180-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L180-L200)
- [General_Ciphering.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java#L1-L144)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)

**Section sources**
- [COSEMpdu.java:180-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L180-L200)
- [General_Ciphering.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java#L1-L144)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)

## Dependency Analysis
The following diagram shows how security components depend on each other and on protocol layers, including **new** General Protection and X25519 support.

```mermaid
graph TB
  SS["SecuritySuite"]
  SI["SecuritySuiteImpl"]
  ES["EcSuite"]
  SU["SecurityUtils"]
  SSA["SecuritySetupAttribute"]
  DC["DlmsConnection"]
  AM["AssociationMessenger"]
  AP["APdu"]
  GM["GcmModule"]
  FCG["FrameCounterReplayGuard"]
  HSP["HlsSecretProcessor"]
  HG["HlsProcessorGmac"]
  HM["HlsProcessorMd5"]
  HS1["HlsProcessorSha1"]
  HS256["HlsProcessorSha256"]
  MS["MdShaProcessor"]

  SS --> ES
  SS --> SI
  SS --> SSA
  SU --> SS
  DC --> AP
  AM --> AP
  AP --> GM
  AP --> FCG
  DC --> HSP
  AM --> HSP
  HSP --> HG
  HSP --> HM
  HSP --> HS1
  HSP --> HS256
  HM --> MS
  HS1 --> MS
  HS256 --> MS
```

**Diagram sources**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [EcSuite.java:45-130](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L45-L130)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySetupAttribute.java:1-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L1-L54)
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [APdu.java:1-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L220)
- [GcmModule.java:1-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L181)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)

**Section sources**
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [APdu.java:1-220](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L220)
- [GcmModule.java:1-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L181)
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)

## Performance Considerations
- **AES-GCM throughput**: `GcmModule` uses BouncyCastle's optimized AES-GCM implementation. For high-throughput scenarios, prefer hardware-accelerated JCE providers where available, while retaining BouncyCastle fallbacks.
- **Memory allocation**: Each encrypt/decrypt call allocates temporary buffers for IV, AAD, output ciphertext, and packed frames. For very large payloads, minimize intermediate copies by buffering at the transport layer and reusing buffers where possible.
- **MAC truncation**: When authentication is disabled, the implementation truncates the GCM tag to reduce overhead. Always enable authentication for production traffic to retain integrity protection.
- **Challenge size**: `DlmsConnection` generates challenges according to configured length. Larger challenges increase HMAC/GMAC computation but improve resistance to collision attacks.
- **Frame counter rollover**: The guard accepts a small wrap window to avoid rejecting compliant peers after 32-bit overflow. Ensure applications reset guards only on fresh associations.
- **Key selection overhead**: Tag-based key selection adds minimal computational overhead but provides important security benefits through service-specific key isolation.
- **New**: **General Protection overhead**: Using General-GLO-Ciphering wrappers adds minimal overhead but provides enhanced security isolation through separate wrapper contexts.
- **New**: **X25519 performance**: X25519 key agreement is typically faster than traditional ECDH curves and produces smaller key material (32 bytes vs 64+ bytes).

## Troubleshooting Guide
Common issues and their likely causes:

- **Decryption failures**:
  - Invalid or mismatched global unicast encryption key.
  - Incorrect system title or frame counter.
  - Tampered ciphertext or corrupted network data.
  - Mismatched security policy causing incorrect tag length or AAD construction.
  - **Dedicated key mismatch**: Service-specific operations failing due to incorrect dedicated key configuration.
  - **New**: **General Protection mismatch**: Peers disagreeing on General Protection capability leading to wrapper/flat ciphering mismatches.
- **Rejection due to replay protection**:
  - Received frame counter not strictly increasing.
  - Peer restarted its counter without a fresh association; reset the guard accordingly.
- **Authentication failures**:
  - Wrong authentication key or wrong HLS algorithm selection.
  - Password missing for LOW authentication.
  - Key length mismatch between authentication and encryption keys.
- **Key update failures**:
  - Incorrect KEK or malformed wrapped key.
  - Missing or incorrect security policy activation after key transfer.
  - **SSDC configuration errors**: Improper setup of service-specific dedicated keys.
- **Security control byte issues**:
  - **Security_Suite_Id encoding problems**: Previous versions masked bits 3..0, but current implementation correctly encodes the suite identifier.
- **New**: **X25519 compatibility issues**:
  - JCE provider lacking XDH algorithm support.
  - Mixing X25519 keys with traditional EC keys incorrectly.
- **New**: **Certificate management issues**:
  - CERTIFICATES attribute access failures due to missing certificate store.
  - Certificate format incompatibilities.

Operational recommendations:

- Verify `SecuritySuite` builder validation errors early during connection setup.
- Log frame counter values only in debug contexts to avoid leaking sensitive state.
- Use `SecurityUtils.wrapAesRFC3394Key` and `unwrapAesRFC3394Key` consistently for all key distribution.
- Test encryption and GMAC behavior with known test vectors, as demonstrated by unit tests.
- **Validate SSDC configuration**: Ensure dedicated keys are properly set up for services that require them.
- **Monitor key selection**: Verify that DED-tagged APDUs are using the correct dedicated keys when configured.
- **New**: **Test General Protection negotiation**: Verify that both peers agree on General Protection capability before enabling it.
- **New**: **Validate X25519 support**: Ensure JCE provider supports XDH algorithm before using X25519 features.
- **New**: **Test certificate operations**: Verify CERTIFICATES attribute functionality with proper certificate store configuration.

**Section sources**
- [GcmModule.java:146-152](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L146-L152)
- [GcmModule.java:154-172](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L154-L172)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [DlmsConnection.java:870-900](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L900)
- [AssociationMessenger.java:175-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L175-L200)
- [EcSuite.java:45-130](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L45-L130)
- [SecuritySetupAttribute.java:25-31](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L25-L31)

## Conclusion
jDLMS implements robust DLMS security through:

- AES-GCM-based transport encryption and integrity protection with service-specific key selection.
- Intelligent APDU tag-based routing between global unicast and dedicated encryption keys.
- Proper Security_Suite_Id encoding in security control bytes.
- A pluggable HLS secret processor architecture supporting MD5, SHA-1, SHA-256, and GMAC.
- Strict frame counter enforcement to mitigate replay attacks.
- Standardized key wrapping and DLMS method parameters for secure key lifecycle management.
- Clear separation between transport protection and COSEM-level encrypted objects.
- **New**: General Protection via General-GLO-Ciphering wrappers (tag 219) for enhanced security isolation.
- **New**: X25519/XDH key agreement alongside traditional P-256/P-384 ECDH curves.
- **New**: Certificate management support through SecuritySetupAttribute.CERTIFICATES.

For production deployments, always enable authentication, rotate keys regularly, validate security suite configuration, monitor frame counter behavior across association boundaries, properly configure service-specific dedicated ciphering for enhanced security isolation, consider General Protection when both peers support it, leverage X25519 for efficient key agreement, and utilize certificate management for advanced authentication scenarios.