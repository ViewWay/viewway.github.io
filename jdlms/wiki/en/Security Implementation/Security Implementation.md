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

# Security Implementation

<cite>
**Referenced Files in This Document**   
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [SecuritySuiteImpl.java](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java)
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
- [SecurityUtils.java](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java)
- [GeneralCipheringKeys.java](file://src/main/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeys.java)
- [ConcatenationKdf.java](file://src/main/java/org/openmuc/jdlms/internal/security/ConcatenationKdf.java)
- [GcmModule.java](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java)
- [HlsSecretProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java)
- [MdShaProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java)
- [HlsProcessorMd5.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java)
- [HlsProcessorSha1.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java)
- [HlsProcessorSha256.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java)
- [HlsProcessorGmac.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java)
- [HlsProcessorEcdsa.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java)
- [EcSuite.java](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java)
- [FrameCounterReplayGuard.java](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java)
- [RandomSequenceGenerator.java](file://src/main/java/org/openmuc/jdlms/internal/security/RandomSequenceGenerator.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [SecSuiteAccessor.java](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java)
- [ConsoleClientCliParser.java](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java)
- [AssociationActionFragmentTest.java](file://src/test/java/org/openmuc/jdlms/AssociationActionFragmentTest.java)
- [CipheringTest.java](file://src/test/java/org/openmuc/jdlms/CipheringTest.java)
- [GmacTest.java](file://src/test/java/org/openmuc/jdlms/GmacTest.java)
- [SecurityUtilsTest.java](file://src/test/java/org/openmuc/jdlms/SecurityUtilsTest.java)
- [HlsProcessorEcdsaTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java)
- [SecuritySuiteBroadcastKeysTest.java](file://src/test/java/org/openmuc/jdlms/SecuritySuiteBroadcastKeysTest.java)
- [GeneralCipheringKeysTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeysTest.java)
- [ConcatenationKdfTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/ConcatenationKdfTest.java)
</cite>

## Update Summary
**Changes Made**
- Added Green Book Ed.10 broadcast key chain support with global broadcast encryption key (GBEK) management
- Documented unicast/broadcast GCM branching via Key_Set bit in security control byte
- Added comprehensive documentation for general-ciphering rich forms with identified-key GUEK/GBEK selection
- Documented One-Pass Diffie-Hellman C(1e,1s) and Static Unified C(0e,2s) ECDH schemes
- Added NIST Concatenation KDF construction for key derivation in ECDH scenarios
- Updated security suite configuration examples to include broadcast and general-ciphering scenarios

## Table of Contents

1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion
10. Appendices

## Introduction

This document explains the jDLMS security implementation, focusing on supported security suites, authentication mechanisms, cryptographic helpers, and the DLMS association handshake path that establishes confidentiality, integrity, and replay protection. It covers:

- The `SecuritySuite` abstraction for keys, algorithms, and policies.
- `AuthenticationMechanism` values for NONE, LOW, HLS2_MD5, HLS3_SHA1, HLS4_SHA256, HLS5_GMAC, and HLS7_ECDSA modes.
- High Level Security processors for MD5, SHA1, SHA256, GMAC, and ECDSA.
- AES-GCM encryption (both 128-bit and 256-bit variants) with unicast/broadcast branching via Key_Set bit.
- **New**: Green Book Ed.10 broadcast key chains supporting global broadcast encryption keys (GBEK).
- **New**: General-ciphering rich forms with identified-key GUEK/GBEK selection plus ECDH-based key agreement.
- Frame counter anti-replay protection.
- Key management utilities for key wrapping and activation.
- Dedicated key support and general protection modes for enhanced security flexibility.
- **New**: NIST Concatenation KDF for ECDH-derived key generation.
- Practical configuration examples and production recommendations.

The goal is to help both application developers and integrators understand how jDLMS secures DLMS/COSEM communication without exposing internal code details.

## Project Structure

The security implementation is split into public API types and internal cryptographic processors:

- Public API:
  - `SecuritySuite`, `SecuritySuiteImpl`, `AuthenticationMechanism`, `SecurityUtils`.
- Internal security layer:
  - HLS secret processors (`HlsProcessorMd5`, `HlsProcessorSha1`, `HlsProcessorSha256`, `HlsProcessorGmac`, `HlsProcessorEcdsa`).
  - Shared HMAC-style processor (`MdShaProcessor`).
  - Elliptic curve cryptography suite (`EcSuite`).
  - AES-GCM cipher wrapper (`GcmModule`) with unicast/broadcast branching.
  - **New**: General-ciphering key management (`GeneralCipheringKeys`) with ECDH support.
  - **New**: NIST Concatenation KDF (`ConcatenationKdf`) for key derivation.
  - Replay guard (`FrameCounterReplayGuard`) and challenge generator (`RandomSequenceGenerator`).
- Protocol integration:
  - APDU processing with security-aware decoding (`APdu`).
  - CLI example showing security parameters (`ConsoleClientCliParser`).
- Tests validating behavior:
  - Association, ciphering, GMAC, ECDSA, utility, broadcast keys, and general-ciphering tests.

```mermaid
graph TB
    PublicApi["Public API<br/>SecuritySuite<br/>AuthenticationMechanism<br/>SecurityUtils"]
    HlsProcessors["HLS Processors<br/>MD5 / SHA1 / SHA256 / GMAC / ECDSA"]
    CryptoLayer["Crypto Layer<br/>MdShaProcessor<br/>EcSuite<br/>GcmModule<br/>FrameCounterReplayGuard<br/>RandomSequenceGenerator"]
    NewFeatures["Green Book Ed.10 Features<br/>GeneralCipheringKeys<br/>ConcatenationKdf<br/>Broadcast Keys"]
    ProtocolIntegration["Protocol Integration<br/>APdu"]
    Examples["Examples<br/>ConsoleClientCliParser"]
    Tests["Tests<br/>Association<br/>Ciphering<br/>GMAC<br/>ECDSA<br/>SecurityUtils<br/>Broadcast Keys<br/>General Ciphering"]

    PublicApi --> HlsProcessors
    PublicApi --> CryptoLayer
    PublicApi --> NewFeatures
    ProtocolIntegration --> CryptoLayer
    ProtocolIntegration --> NewFeatures
    Examples --> PublicApi
    Tests --> PublicApi
    Tests --> CryptoLayer
    Tests --> NewFeatures
```

**Diagram sources**
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [GeneralCipheringKeys.java:1-527](file://src/main/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeys.java#L1-L527)
- [ConcatenationKdf.java:1-100](file://src/main/java/org/openmuc/jdlms/internal/security/ConcatenationKdf.java#L1-L100)
- [GcmModule.java:1-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L165)

**Section sources**
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [ConsoleClientCliParser.java:1-200](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L1-L200)

## Core Components

### Security Suite Abstraction

`SecuritySuite` represents a complete security configuration with enhanced capabilities:

- Keys:
  - Global unicast encryption key (GUEK).
  - **New**: Global broadcast encryption key (GBEK) for broadcast transmissions.
  - Authentication key.
  - Password for LOW authentication.
  - Dedicated key for service-specific dedicated ciphering (Green Book Ed.10, 9.2.7.3).
  - EC private key for this side's HLS mechanism 7 (ECDSA) passes.
  - EC public key of the peer for verifying HLS mechanism 7 passes.
- Algorithms:
  - Encryption mechanism, now supporting no encryption, AES-GCM-128, and AES-GCM-256.
  - Authentication mechanism supporting ABSENT, NONE, LOW, HLS2_MD5, HLS3_SHA1, HLS4_SHA256, HLS5_GMAC, and HLS7_ECDSA.
- Policy:
  - NOTHING: no security.
  - AUTHENTICATED: integrity only.
  - ENCRYPTED: confidentiality only.
  - AUTHENTICATED_AND_ENCRYPTED: confidentiality and integrity.
- **New**: Broadcast transmission flag controlling Key_Set bit in security control byte.
- **New**: General protection mode flag for using general-glo/general-ded ciphering wrappers instead of flat GLO/DED ciphering.

The builder validates combinations such as requiring a password for LOW, matching key lengths for HLS5_GMAC, enforcing that encryption requires an encryption algorithm while authentication requires an HLS mechanism, requiring EC keys for HLS7_ECDSA, and **new**: requiring GBEK when broadcast transmission is enabled and ensuring GBEK length matches the encryption mechanism.

```mermaid
classDiagram
    class SecuritySuite {
        +getGlobalUnicastEncryptionKey() byte[]
        +getGlobalBroadcastEncryptionKey() byte[]
        +isBroadcastTransmission() boolean
        +getDedicatedKey() byte[]
        +getEcPrivateKey() PrivateKey
        +getEcPeerPublicKey() PublicKey
        +isGeneralProtection() boolean
        +getAuthenticationKey() byte[]
        +getPassword() byte[]
        +getEncryptionMechanism() EncryptionMechanism
        +getAuthenticationMechanism() AuthenticationMechanism
        +getSecurityPolicy() SecurityPolicy
        +builder() SecuritySuiteBuilder
    }

    class SecuritySuiteImpl {
        +updateGlobalUnicastEncryptionKey(newKey) void
        +updateGlobalBroadcastEncryptionKey(newKey) void
        +updateAuthentciationKey(newKey) void
        +updateBroadcastKeys(key, broadcastFlag) void
        +updateEcKeys(privateKey, peerPublicKey) void
        +updateGeneralProtection(generalProtection) void
    }

    class SecuritySuiteBuilder {
        +setSecurityPolicy(policy) SecuritySuiteBuilder
        +setEncryptionMechanism(algorithm) SecuritySuiteBuilder
        +setAuthenticationMechanism(mechanism) SecuritySuiteBuilder
        +setGlobalUnicastEncryptionKey(key) SecuritySuiteBuilder
        +setGlobalBroadcastEncryptionKey(key) SecuritySuiteBuilder
        +setBroadcastTransmission(flag) SecuritySuiteBuilder
        +setDedicatedKey(key) SecuritySuiteBuilder
        +setEcPrivateKey(key) SecuritySuiteBuilder
        +setEcPeerPublicKey(key) SecuritySuiteBuilder
        +setGeneralProtection(flag) SecuritySuiteBuilder
        +setAuthenticationKey(key) SecuritySuiteBuilder
        +setPassword(password) SecuritySuiteBuilder
        +build() SecuritySuite
    }

    class AuthenticationMechanism {
        <<enum>>
        ABSENT
        NONE
        LOW
        HLS2_MD5
        HLS3_SHA1
        HLS4_SHA256
        HLS5_GMAC
        HLS7_ECDSA
        +getId() int
        +getInstance(id) AuthenticationMechanism
        +isHlsMechanism() boolean
    }

    class SecurityPolicy {
        <<enum>>
        NOTHING
        AUTHENTICATED
        ENCRYPTED
        AUTHENTICATED_AND_ENCRYPTED
        +isAuthenticated() boolean
        +isEncrypted() boolean
        +getId() int
    }

    class EncryptionMechanism {
        <<enum>>
        NONE
        AES_GMC_128
        AES_GMC_256
        +getCode() long
        +getInstance(id) EncryptionMechanism
    }

    SecuritySuiteImpl --|> SecuritySuite
    SecuritySuite --> AuthenticationMechanism
    SecuritySuite --> SecurityPolicy
    SecuritySuite --> EncryptionMechanism
    SecuritySuiteBuilder --> SecuritySuite
```

**Diagram sources**
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [SecuritySuiteImpl.java:1-84](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L84)
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)

**Section sources**
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [SecuritySuiteImpl.java:1-84](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L84)
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)

### Authentication Mechanisms

jDLMS supports these authentication levels with corrected wire IDs and ECDSA support:

| Mechanism | Meaning | Required Secrets | Wire ID | Typical Use Case |
|---|---|---|---|---|
| ABSENT | No authentication mechanism presented during association | None | -1 | Diagnostic or legacy interoperability |
| NONE | No authentication used | None | 0 | Unsecured development/testing |
| LOW | Client authenticates by sending a shared password | Password | 1 | Simple deployments where a shared password is acceptable |
| HLS2_MD5 | Mutual authentication using MD5 and a pre-shared secret | Authentication key | 3 | Legacy devices still using MD5 (corrected from historical "2" to wire id 3 per Green Book Ed.10 Table 75) |
| HLS3_SHA1 | Mutual authentication using SHA-1 and a pre-shared secret | Authentication key | 4 | Moderate security where SHA-1 is accepted (corrected from historical "3" to wire id 4 per Green Book Ed.10 Table 75) |
| HLS4_SHA256 | Mutual authentication using SHA-256 and a pre-shared secret | Authentication key | 6 | Stronger hash-based mutual authentication |
| HLS5_GMAC | Mutual authentication using GMAC and shared keys | Both authentication key and encryption key | 5 | Confidentiality plus integrity via AES-GCM |
| HLS7_ECDSA | Mutual authentication using ECDSA signatures over system titles and challenges | EC private key (own side) and EC public key (peer) | 7 | Highest security using elliptic curve cryptography with P-256 (suite 1) or P-384 (suite 2) curves |

LOW authentication uses a password directly. HLS mechanisms use an authentication key combined with a server-generated challenge. HLS5_GMAC additionally ties authentication to the same AES key family used for GCM-based data protection. HLS7_ECDSA uses ECDSA signatures where the responder signs ownSystemTitle ‖ peerSystemTitle ‖ challenge ‖ ownChallenge with its private key, and the challenger verifies using the responder's public key.

**Section sources**
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)
- [SecuritySuite.java:150-220](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L150-L220)

### SecurityUtils Helper Methods

`SecurityUtils` provides cryptographic operations useful for managing remote meter security settings:

- Key ID enumeration for global unicast encryption key, global broadcast encryption key, and authentication key.
- Method parameter generation for updating keys through the Security Setup method.
- AES-CBC encryption helper for application-level needs.
- RFC 3394 key wrapping and unwrapping using AES.
- Random AES-128 key generation.

These helpers are particularly important when configuring the remote device's security state before establishing protected sessions.

**Section sources**
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)

## Architecture Overview

At runtime, security is applied at the APDU level with enhanced support for multiple security mechanisms and Green Book Ed.10 features:

1. During association, client and server negotiate context identifiers and exchange security-related information including EC keys for HLS7_ECDSA.
2. For protected messages, the sender encrypts and optionally signs the COSEMPDU using either symmetric keys or ECDSA signatures.
3. **Updated**: Unicast/broadcast GCM branching selects between GUEK and GBEK based on the Key_Set bit (bit 6) of the security control byte.
4. **New**: General-ciphering rich forms support identified-key GUEK/GBEK selection plus ECDH-based key agreement through C(1e,1s) and C(0e,2s) schemes.
5. The receiver verifies frame counters, decrypts, and validates integrity before delivering the plaintext PDU to higher layers.
6. HLS authentication processors compute challenge-response digests, GMAC values, or ECDSA signatures based on the selected algorithm.
7. **New**: NIST Concatenation KDF derives symmetric keys from ECDH shared secrets for general-ciphering scenarios.
8. Dedicated keys can be used for service-specific DED-tagged APDUs, and general protection mode can wrap APDUs with general-glo/general-ded ciphering.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Association as "Association Layer"
    participant Apdu as "APdu Decoder"
    participant Gcm as "GcmModule"
    participant GenCipher as "GeneralCipheringKeys"
    participant Kdf as "ConcatenationKdf"
    participant Ecdsa as "HlsProcessorEcdsa"
    participant Replay as "FrameCounterReplayGuard"

    Client->>Association: "Start association"
    Association-->>Client: "Negotiate security capabilities (including EC keys)"
    Client->>Apdu: "Send protected request (unicast/broadcast)"
    Apdu->>Gcm: "Encrypt/select key (GUEK/GBEK via Key_Set bit)"
    Apdu->>GenCipher: "Handle general-ciphering rich forms"
    GenCipher->>Kdf: "Derive key via NIST Concatenation KDF"
    Apdu->>Ecdsa: "Sign with ECDSA (HLS7_ECDSA)"
    Gcm->>Replay: "Update frame counter (sender side)"
    Client-->>Association: "Transmit ciphertext/signature"
    Association->>Apdu: "Receive protected APDU"
    Apdu->>Replay: "Check frame counter"
    Apdu->>Gcm: "Decrypt and verify (Key_Set branch)"
    Apdu->>GenCipher: "Resolve general-ciphering key"
    GenCipher->>Kdf: "Apply Concatenation KDF if needed"
    Apdu->>Ecdsa: "Verify ECDSA signature"
    Gcm-->>Apdu: "Return plaintext COSEMPDU"
```

**Diagram sources**
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [GcmModule.java:1-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L165)
- [GeneralCipheringKeys.java:1-527](file://src/main/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeys.java#L1-L527)
- [ConcatenationKdf.java:1-100](file://src/main/java/org/openmuc/jdlms/internal/security/ConcatenationKdf.java#L1-L100)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)

## Detailed Component Analysis

### SecuritySuite and Builder Validation

`SecuritySuite.builder()` creates a secure default configuration with no authentication and no encryption. The builder then enforces:

- Default policy selection:
  - HLS with encryption becomes authenticated and encrypted.
  - HLS without encryption becomes authenticated.
  - Non-HLS with encryption becomes encrypted.
  - Otherwise nothing.
- Field validation:
  - HLS5_GMAC requires both authentication and encryption keys and equal lengths.
  - LOW requires a password.
  - HLS7_ECDSA requires both EC private key (own side) and EC public key (peer).
  - **New**: Broadcast transmission requires GBEK and validates GBEK length against encryption mechanism.
  - Encryption policy requires an encryption algorithm.
  - Authentication policy requires an HLS mechanism.
- Key length checks per `EncryptionMechanism`, supporting both 128-bit and 256-bit AES keys.

This design prevents misconfiguration early, reducing runtime failures during association or message processing.

**Section sources**
- [SecuritySuite.java:200-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L200-L578)

### Green Book Ed.10 Broadcast Key Chains

**New**: The security suite now implements Green Book Ed.10 Table 37 broadcast key chains with full support for global broadcast encryption keys (GBEK):

- **Global Broadcast Encryption Key (GBEK)**: Optional key for protecting broadcast APDUs, separate from the global unicast encryption key (GUEK).
- **Broadcast Transmission Flag**: Controls the Key_Set subfield (bit 6) of the security control byte, selecting between GUEK (0) and GBEK (1).
- **Key Selection Logic**: 
  - Outgoing APDUs: If broadcast transmission is enabled and not DED-tagged, uses GBEK; otherwise uses GUEK or dedicated key.
  - Incoming APDUs: Decryption key selected by Key_Set bit in received security control byte.
- **Builder Validation**: Requires GBEK when broadcast transmission is enabled and ensures GBEK length matches the encryption mechanism (16 bytes for AES-GCM-128, 32 bytes for AES-GCM-256).
- **Runtime Updates**: `SecuritySuiteImpl.updateBroadcastKeys()` allows dynamic updates of broadcast key material and transmission flag after construction.

The broadcast key implementation follows Green Book Ed.10 specifications where the Key_Set bit distinguishes between unicast protection (GUEK) and broadcast protection (GBEK), enabling efficient one-to-many communication patterns.

```mermaid
flowchart TD
    Start["Outgoing APDU"] --> CheckTag{"DED-tagged?"}
    CheckTag -->|Yes| DedKey{"Dedicated key available?"}
    DedKey -->|Yes| UseDed["Use dedicated key"]
    DedKey -->|No| UseGuek["Use GUEK"]
    CheckTag -->|No| CheckBroadcast{"Broadcast transmission?"}
    CheckBroadcast -->|Yes| UseGbek["Use GBEK<br/>Set Key_Set=1"]
    CheckBroadcast -->|No| UseGuek
    
    UseGbek --> SetBit["Set Key_Set bit = 1"]
    UseGuek --> SetBit2["Set Key_Set bit = 0"]
    UseDed --> End["Protected APDU"]
    SetBit --> End
    SetBit2 --> End
```

**Diagram sources**
- [GcmModule.java:232-304](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L232-L304)
- [SecuritySuiteImpl.java:41-61](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L41-L61)

**Section sources**
- [SecuritySuite.java:111-125](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L111-L125)
- [SecuritySuiteImpl.java:41-61](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L41-L61)
- [GcmModule.java:232-304](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L232-L304)
- [SecuritySuiteBroadcastKeysTest.java:1-171](file://src/test/java/org/openmuc/jdlms/SecuritySuiteBroadcastKeysTest.java#L1-L171)

### General-Ciphering Rich Forms with Identified-Key Selection

**New**: The `GeneralCipheringKeys` class implements Green Book Ed.10 section 9.2.7.6 general-ciphering APDU (tag 221) with comprehensive key selection and key agreement support:

- **Identified-Key Selection**: Supports Key-Info choice 0 (identified-key) naming either GUEK (key-id 0) or GBEK (key-id 1) as defined in Green Book Ed.10 Table 21.
- **No Key-Info Fallback**: When Key-Info is absent, falls back to Key_Set bit semantics: GUEK when Key_Set=0, GBEK when Key_Set=1 (Table 37).
- **Agreed-Key Support**: Implements both ECDH schemes from Table 21:
  - **One-Pass Diffie-Hellman C(1e,1s)**: Generates fresh ephemeral key pair, computes Z = ECDH(ephemeral private, recipient static public), includes originator's ephemeral public key signed with signing key.
  - **Static Unified Model C(0e,2s)**: Uses static keys on both sides, Z = ECDH(static private, originator static public), key-ciphered-data is empty octet string.
- **Key Derivation**: Uses NIST Concatenation KDF (section 9.2.3.4.6.5) with AlgorithmID || PartyUInfo || PartyVInfo structure.
- **AAD Construction**: Builds additional associated data per Table 38 including security control byte, authentication key, transaction-id, system titles, date-time, and other-information fields.

The general-ciphering implementation provides flexible key establishment methods suitable for different deployment scenarios, from simple key identification to complex ECDH-based key agreements.

```mermaid
flowchart TD
    Start["General-Ciphering APDU"] --> CheckKeyInfo{"Key-Info present?"}
    CheckKeyInfo -->|No| CheckSC{"Key_Set bit"}
    CheckKeyInfo -->|Yes| CheckChoice{"Key-Info choice"}
    
    CheckSC -->|0| UseGuek["Use GUEK"]
    CheckSC -->|1| UseGbek["Use GBEK"]
    
    CheckChoice -->|Identified-Key| CheckKeyId{"key-id value"}
    CheckKeyId -->|0| UseGuek
    CheckKeyId -->|1| UseGbek
    CheckKeyId -->|Other| Error["Error: Unknown key-id"]
    
    CheckChoice -->|Agreed-Key| CheckScheme{"Scheme identifier"}
    CheckScheme -->|C(1e,1s)| OnePass["One-Pass DH<br/>Z = ECDH(eprv, Qs,V)<br/>Sign Qe,U with signing key"]
    CheckScheme -->|C(0e,2s)| StaticUnified["Static Unified<br/>Z = ECDH(ds,U, Qs,V)<br/>Nonce = transaction-id"]
    CheckScheme -->|Unknown| SchemeError["Error: Unknown scheme"]
    
    OnePass --> Kdf["NIST Concatenation KDF"]
    StaticUnified --> Kdf
    Kdf --> DerivedKey["Derived Symmetric Key"]
    UseGuek --> End["Use Key"]
    UseGbek --> End
    DerivedKey --> End
    Error --> End
    SchemeError --> End
```

**Diagram sources**
- [GeneralCipheringKeys.java:135-481](file://src/main/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeys.java#L135-L481)

**Section sources**
- [GeneralCipheringKeys.java:1-527](file://src/main/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeys.java#L1-L527)
- [GeneralCipheringKeysTest.java:1-363](file://src/test/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeysTest.java#L1-L363)

### NIST Concatenation KDF Construction

**New**: The `ConcatenationKdf` class implements the NIST Concatenation Key Derivation Function as specified in Green Book Ed.10 section 9.2.3.4.6.5, which normatively references NIST SP 800-56A Rev. 2: 2013, 5.8.1.1.

- **Core Algorithm**: Computes Hash(counter || Z || OtherInfo) with 32-bit big-endian counter running from 1 to reps = ceil(keydatalen / hashlen), concatenating digests and taking leftmost keydatalen bits.
- **DLMS/COSEM Parameters**: 
  - Hash algorithm: SHA-256 for security suite 1 (256-bit hash length), SHA-384 for suite 2 (384-bit hash length).
  - Key lengths: 128 bits for AES-GCM-128, 256 bits for AES-GCM-256.
  - OtherInfo structure: AlgorithmID || PartyUInfo || PartyVInfo (SuppPubInfo and SuppPrivInfo not used).
- **AlgorithmID Values**: COSEM cryptographic algorithm IDs for AES-GCM-128 (2.16.756.5.8.3.0) and AES-GCM-256 (2.16.756.5.8.3.1).
- **Party Information**: 
  - PartyUInfo: Originator system title (with optional nonce for C(0e,2s) scheme).
  - PartyVInfo: Recipient system title.

The KDF provides cryptographically sound key derivation for ECDH-based key agreement scenarios in general-ciphering APDUs, ensuring derived keys are unique per session and tied to the communicating parties.

```mermaid
flowchart TD
    Start["Shared Secret Z<br/>OtherInfo<br/>Key Data Length"] --> CalcReps["Calculate reps = ceil(keydatalen / hashlen)"]
    CalcReps --> Loop["For i = 1 to reps"]
    Loop --> BuildInput["Build Input: counter(i) || Z || OtherInfo"]
    BuildInput --> Hash["Compute Hash(input)"]
    Hash --> Accumulate["Accumulate Hash Output"]
    Accumulate --> Next{"i < reps?"}
    Next -->|Yes| Loop
    Next -->|No| Truncate["Truncate to keydatalen bits"]
    Truncate --> Result["Derived Key Material"]
```

**Diagram sources**
- [ConcatenationKdf.java:33-99](file://src/main/java/org/openmuc/jdlms/internal/security/ConcatenationKdf.java#L33-L99)

**Section sources**
- [ConcatenationKdf.java:1-100](file://src/main/java/org/openmuc/jdlms/internal/security/ConcatenationKdf.java#L1-L100)
- [ConcatenationKdfTest.java:1-106](file://src/test/java/org/openmuc/jdlms/internal/security/ConcatenationKdfTest.java#L1-L106)

### HLS Secret Processing

All HLS processors implement `HlsSecretProcessor.process(challenge, securitySuite, systemTitle, frameCounter)` with ECDSA support:

- MD5 processor:
  - Uses `MdShaProcessor` with the MD5 algorithm.
- SHA1 processor:
  - Uses `MdShaProcessor` with SHA-1.
- SHA256 processor:
  - Uses `MdShaProcessor` with SHA-256.
- GMAC processor:
  - Computes a GMAC value over a security control byte, authentication key, and challenge.
  - Returns a structure containing the security control byte, frame counter, and MAC.
- ECDSA processor:
  - Signs the message composed of signerSystemTitle ‖ verifierSystemTitle ‖ verifierChallenge ‖ signerChallenge.
  - Requires both system titles and both challenges for proper signing.
  - Uses `EcSuite` for ECDSA operations with automatic digest selection (SHA-256 for P-256, SHA-384 for P-384).

`MdShaProcessor` concatenates the challenge and authentication key, then hashes them using the requested Java `MessageDigest` algorithm. If the algorithm is unavailable, it throws an I/O error indicating the missing algorithm.

```mermaid
flowchart TD
    Start["HLS Challenge Received"] --> SelectAlgorithm["Select Algorithm Based on AuthenticationMechanism"]
    SelectAlgorithm --> Md5["MD5"]
    SelectAlgorithm --> Sha1["SHA-1"]
    SelectAlgorithm --> Sha256["SHA-256"]
    SelectAlgorithm --> Gmac["GMAC"]
    SelectAlgorithm --> Ecdsa["ECDSA"]

    Md5 --> ComputeHash["Concatenate Challenge and Authentication Key<br/>Compute Message Digest"]
    Sha1 --> ComputeHash
    Sha256 --> ComputeHash

    Gmac --> GmacPrepare["Prepare Security Control Byte<br/>Frame Counter<br/>IV from System Title and Frame Counter"]
    GmacPrepare --> GmacCompute["Compute GMAC over Control Byte, Authentication Key, and Challenge"]
    GmacCompute --> GmacFormat["Format Result with Control Byte, Frame Counter, and MAC"]

    Ecdsa --> EcdsaSign["Sign ownTitle ‖ peerTitle ‖ challenge ‖ ownChallenge<br/>with EC Private Key"]
    EcdsaSign --> EcdsaReturn["Return ECDSA Signature"]

    ComputeHash --> Return["Return Authentication Response"]
    GmacFormat --> Return
    EcdsaReturn --> Return
```

**Diagram sources**
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)

**Section sources**
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [MdShaProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/MdShaProcessor.java#L1-L57)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)

### AES-GCM Encryption with Unicast/Broadcast Branching

`GcmModule` handles the low-level AES-GCM operations for xDLMS APDUs with support for both 128-bit and 256-bit variants and **updated** unicast/broadcast key branching:

- Plaintext processing:
  - Builds an IV from the system title and frame counter.
  - Adds associated data when authentication is enabled, combining a security control byte and authentication key.
  - Encrypts the payload and formats the output with tag, length, control byte, frame counter, and ciphertext.
  - Adjusts output size depending on whether authentication is enabled.
  - **Updated**: Supports both AES-128 and AES-256 key lengths.
  - **Updated**: Key selection based on Key_Set bit: 0=GUEK, 1=GBEK, with DED-tagged APDUs using dedicated key when available.
- Decryption:
  - Optionally validates the frame counter through `FrameCounterReplayGuard`.
  - Reconstructs the IV from the system title and received frame counter.
  - Decrypts and verifies integrity using the same AEAD parameters.
  - **Updated**: Decryption key selected by Key_Set bit in received security control byte.
  - Throws an I/O error if decryption or integrity verification fails.

The Key_Set bit (bit 6) of the security control byte now controls whether the GUEK or GBEK is used, enabling efficient broadcast communication patterns while maintaining backward compatibility with unicast-only deployments.

```mermaid
flowchart TD
    Start["Plain APDU Input"] --> CheckTag{"Tag type"}
    CheckTag -->|DED| CheckDedKey{"Dedicated key available?"}
    CheckTag -->|Non-DED| CheckBroadcast{"Broadcast transmission?"}
    
    CheckDedKey -->|Yes| UseDedKey["Use dedicated key"]
    CheckDedKey -->|No| UseGuek["Use GUEK"]
    CheckBroadcast -->|Yes| UseGbek["Use GBEK<br/>Key_Set=1"]
    CheckBroadcast -->|No| UseGuek
    
    UseGuek --> BuildIv["Build IV from System Title and Frame Counter"]
    UseGbek --> BuildIv
    UseDedKey --> BuildIv
    
    BuildIv --> Aad["Create Additional Associated Data When Authenticated"]
    Aad --> Encrypt["Encrypt Using AES-GCM (128 or 256-bit)"]
    Encrypt --> FormatOutput["Format Tag, Length, Control Byte, Frame Counter, Ciphertext"]
    FormatOutput --> End["Protected APDU Output"]

    subgraph "Decryption Path"
        Receive["Receive Protected APDU"] --> CheckKeySet{"Key_Set bit"}
        CheckKeySet -->|0| DecodeGuek["Decode GUEK"]
        CheckKeySet -->|1| DecodeGbek["Decode GBEK"]
        DecodeGuek --> DecodeIv["Decode IV from System Title and Frame Counter"]
        DecodeGbek --> DecodeIv
        DecodeIv --> Verify["Verify Integrity and Decrypt"]
        Verify --> Plain["Return Plaintext APDU"]
    end
```

**Diagram sources**
- [GcmModule.java:50-128](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L50-L128)
- [GcmModule.java:232-304](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L232-L304)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)

**Section sources**
- [GcmModule.java:1-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L165)

### ECDSA Elliptic Curve Cryptography Support

The `EcSuite` class provides comprehensive elliptic curve cryptography functionality for HLS mechanism 7:

- Supported curves:
  - P-256 (secp256r1) for security suite 1 with SHA-256.
  - P-384 (secp384r1) for security suite 2 with SHA-384.
  - X25519 (RFC 7748) for key agreement operations.
- Key operations:
  - ECDSA signing and verification with automatic digest selection based on curve size.
  - ECDH key agreement for deriving shared secrets.
  - X25519 key agreement for modern elliptic curve operations.
  - Key pair generation and public key restoration from X.509 encoding.

The `HlsProcessorEcdsa` implements the specific HLS mechanism 7 protocol where both sides sign their respective portions of the handshake message, providing stronger security than traditional hash-based mechanisms.

**Section sources**
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [HlsProcessorEcdsaTest.java:1-143](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java#L1-L143)

### Frame Counter Management and Replay Protection

`FrameCounterReplayGuard` ensures that received protected APDUs have strictly increasing frame counters:

- First received frame initializes the last accepted counter.
- Subsequent frames must be greater than the previous counter.
- A wrap-around window allows transitions near `0xFFFFFFFF` to `0x00000000` so compliant peers can safely restart counters after reassociation.
- Each guard instance protects one communication direction.
- The guard should be reset when a new association is established.

This behavior aligns with the Green Book requirement that newly generated protected APDUs always carry a frame counter higher than any previously used one.

```mermaid
stateDiagram-v2
    [*] --> Initialized
    Initialized --> Accepted : "First frame"
    Accepted --> Accepted : "Strictly increasing counter"
    Accepted --> WrapWindow : "Near maximum counter"
    WrapWindow --> Accepted : "Wrap observed within allowed window"
    Accepted --> Error : "Replayed or out-of-order counter"
    WrapWindow --> Error : "Not a plausible wrap"
    Error --> Reset : "New association"
    Reset --> Initialized
```

**Diagram sources**
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)

**Section sources**
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)

### APDU-Level Security Integration

`APdu.decode` integrates security into message parsing with support for all security mechanisms and Green Book Ed.10 features:

- Handles ACSE association messages and extracts system titles from AARQ/AARE when encryption is involved.
- Supports protected COSEMPDU forms including general glo ciphering, general ded ciphering, and general ciphering.
- Passes the server system title, frame counter, `SecuritySuite`, and optional `FrameCounterReplayGuard` to lower-level processing.
- Treats specific COSEMPDU choices as encrypted versus plaintext.
- Supports dedicated key usage for service-specific DED-tagged APDUs.
- Supports general protection mode for wrapping APDUs with general-glo/general-ded ciphering.
- **Updated**: Integrates with unicast/broadcast GCM branching via Key_Set bit handling.

This makes security transparent to most upper layers while ensuring that only valid, decrypted, and verified PDUs reach the business logic.

**Section sources**
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)

### Security Handshake and Context Propagation

Although the full association machinery spans multiple files, the security-relevant flow visible here is:

1. Client selects an authentication mechanism and encryption mechanism through `SecuritySuite`.
2. During association, ACSE exchanges application context names and titles; the system title is used to derive unique nonces/IVs per peer.
3. For HLS7_ECDSA, EC keys are exchanged and validated during the handshake process.
4. After association, every protected APDU includes a frame counter and security control information.
5. On the receiving side, `APdu` coordinates `GcmModule`, `FrameCounterReplayGuard`, and appropriate HLS processors to enforce confidentiality, integrity, and anti-replay guarantees.
6. HLS processors participate when the negotiated authentication mechanism requires challenge-response computation, including ECDSA signature verification.
7. **New**: General-ciphering rich forms may establish additional ECDH-based keys for subsequent APDU protection.

CLI usage shows how clients configure these options explicitly:

- Authentication mechanism flags include none, LOW, and HLS5 GMAC.
- Encryption mechanism flags include none and AES-GCM-128.
- Separate options exist for encryption key, authentication key, and password.
- Challenge length controls the maximum size of authentication challenges.

**Section sources**
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [ConsoleClientCliParser.java:1-200](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L1-L200)

### Key Management and Security Activation

`SecurityUtils` exposes methods for managing remote meter keys:

- `keyChangeMethodParamFor(masterKey, newKey, keyId)`:
  - Wraps the new key using RFC 3394 with the master key.
  - Builds the appropriate COSEMPDU parameter structure for global key transfer.
- `securityActivateMethodParamFor(securityPolicy)`:
  - Creates a method parameter to activate a security policy on the remote device.
- `wrapAesRFC3394Key` and `unwrapAesRFC3394Key`:
  - Provide symmetric key wrapping/unwrapping for secure key distribution.
- `generateAES128Key`:
  - Generates a cryptographically random AES-128 key using `SecureRandom`.

These utilities are intended for operational tasks such as provisioning keys before enabling strong security modes.

**Section sources**
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)

## Dependency Analysis

The security subsystem has clear separation between public configuration and internal cryptography with enhanced Green Book Ed.10 support:

```mermaid
graph LR
    AuthenticationMechanism["AuthenticationMechanism"]
    SecurityPolicy["SecurityPolicy"]
    EncryptionMechanism["EncryptionMechanism"]
    SecuritySuite["SecuritySuite"]
    SecuritySuiteImpl["SecuritySuiteImpl"]
    HlsSecretProcessor["HlsSecretProcessor"]
    MdShaProcessor["MdShaProcessor"]
    HlsProcessorMd5["HlsProcessorMd5"]
    HlsProcessorSha1["HlsProcessorSha1"]
    HlsProcessorSha256["HlsProcessorSha256"]
    HlsProcessorGmac["HlsProcessorGmac"]
    HlsProcessorEcdsa["HlsProcessorEcdsa"]
    EcSuite["EcSuite"]
    GcmModule["GcmModule"]
    GeneralCipheringKeys["GeneralCipheringKeys"]
    ConcatenationKdf["ConcatenationKdf"]
    FrameCounterReplayGuard["FrameCounterReplayGuard"]
    RandomSequenceGenerator["RandomSequenceGenerator"]
    APdu["APdu"]
    ConsoleClientCliParser["ConsoleClientCliParser"]

    AuthenticationMechanism --> SecuritySuite
    SecurityPolicy --> SecuritySuite
    EncryptionMechanism --> SecuritySuite
    SecuritySuiteImpl --> SecuritySuite
    HlsProcessorMd5 --> HlsSecretProcessor
    HlsProcessorSha1 --> HlsSecretProcessor
    HlsProcessorSha256 --> HlsSecretProcessor
    HlsProcessorGmac --> HlsSecretProcessor
    HlsProcessorEcdsa --> HlsSecretProcessor
    HlsProcessorMd5 --> MdShaProcessor
    HlsProcessorSha1 --> MdShaProcessor
    HlsProcessorSha256 --> MdShaProcessor
    HlsProcessorGmac --> GcmModule
    HlsProcessorEcdsa --> EcSuite
    GeneralCipheringKeys --> ConcatenationKdf
    GeneralCipheringKeys --> EcSuite
    APdu --> GcmModule
    APdu --> GeneralCipheringKeys
    APdu --> FrameCounterReplayGuard
    ConsoleClientCliParser --> SecuritySuite
```

**Diagram sources**
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [SecuritySuiteImpl.java:1-84](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L84)
- [GeneralCipheringKeys.java:1-527](file://src/main/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeys.java#L1-L527)
- [ConcatenationKdf.java:1-100](file://src/main/java/org/openmuc/jdlms/internal/security/ConcatenationKdf.java#L1-L100)
- [GcmModule.java:1-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L165)

**Section sources**
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)
- [GcmModule.java:1-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L165)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)

## Performance Considerations

- NONE authentication:
  - Lowest overhead.
  - Suitable only for isolated test environments or trusted networks.
- LOW authentication:
  - Adds simple password exchange.
  - Lower computational cost than HLS but weaker security.
- HLS with MD5 or SHA1:
  - Hash computations are inexpensive.
  - MD5 and SHA1 are considered weak by modern standards; prefer SHA256 or GMAC.
- HLS with SHA256:
  - Provides stronger hashing with modest CPU cost.
- HLS5_GMAC with AES-GCM:
  - Highest security due to combined confidentiality and integrity.
  - AES-GCM is hardware-accelerated on many platforms, reducing performance impact.
  - Includes frame counter validation and additional associated data, adding small overhead.
- HLS7_ECDSA with ECDSA:
  - Highest security using elliptic curve cryptography.
  - ECDSA operations are more computationally intensive than symmetric operations.
  - P-256 offers good balance of security and performance.
  - P-384 provides stronger security but with increased computational cost.
  - Hardware acceleration available on modern CPUs with EC instruction sets.
- **New**: General-ciphering with ECDH:
  - ECDH key agreement adds computational overhead for key establishment.
  - C(1e,1s) scheme requires ephemeral key generation and signing operations.
  - C(0e,2s) scheme uses static keys, reducing per-message overhead.
  - Concatenation KDF adds minimal computational cost compared to ECDH operations.
- **New**: Broadcast vs unicast:
  - Broadcast transmission uses GBEK, eliminating need for per-recipient key management.
  - Key_Set bit switching adds negligible overhead compared to actual cryptographic operations.
- Frame counter replay guard:
  - Constant-time validation with minimal memory.
  - Should be maintained per connection direction.

Recommendations for production:

- Prefer HLS7_ECDSA or HLS5_GMAC for new deployments requiring high security.
- Avoid MD5 and SHA1 unless required for backward compatibility.
- Enable both authentication and encryption whenever possible.
- Use secure random number generation for keys and challenges.
- Monitor device CPU and latency when enabling AES-GCM or ECDSA on constrained hardware.
- Consider hardware acceleration availability when selecting between AES-128 and AES-256.
- **New**: Use broadcast transmission for one-to-many scenarios to reduce key management overhead.
- **New**: Choose ECDH scheme based on performance requirements: C(0e,2s) for lower overhead, C(1e,1s) for enhanced security.
- **New**: Test both unicast and broadcast paths to ensure optimal performance for your deployment pattern.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common issues and diagnostic steps:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| Association fails with unsupported application context name | Client requests a ciphered context but does not support it | Ensure the client negotiates a ciphered context when encryption is required. |
| Decryption or integrity verification fails | Wrong key, wrong security policy, or corrupted APDU | Verify encryption key, authentication key, and security policy match the remote device. |
| Replay detection error | Out-of-order or repeated protected APDU | Check network reordering, retries, and whether associations were reset without resetting replay guards. |
| Missing algorithm error during HLS authentication | JVM does not provide the requested digest algorithm | Use a standard JDK or provider that supports MD5, SHA1, or SHA256; prefer SHA256. |
| LOW authentication rejected | Password not configured | Configure the password through `SecuritySuite.Builder.setPassword`. |
| HLS5_GMAC rejected | Missing or mismatched keys | Provide both authentication and encryption keys with equal length. |
| HLS7_ECDSA rejected | Missing EC keys or incompatible curves | Configure both EC private key (own side) and EC public key (peer); ensure compatible curve sizes (P-256/P-384). |
| ECDSA signature verification fails | Wrong public key or swapped system titles | Verify peer's public key matches and ensure proper ordering of system titles in the handshake. |
| Key update fails | Wrapped key or key ID incorrect | Use `SecurityUtils.keyChangeMethodParamFor` and ensure the master key matches the remote device. |
| AES-256 operations fail | Unsupported key length or missing provider | Ensure AES-256-GCM is supported by the JCE provider and keys are exactly 32 bytes. |
| **New**: Broadcast transmission fails | Missing GBEK or invalid Key_Set bit | Configure GBEK and ensure broadcast transmission flag is properly set; verify Key_Set bit matches expected value. |
| **New**: General-ciphering key resolution fails | Invalid Key-Info or unknown scheme | Verify Key-Info structure, check scheme identifiers, and ensure ECDH parameters are correctly configured. |
| **New**: Concatenation KDF errors | Invalid hash algorithm or key length | Use SHA-256 for suite 1, SHA-384 for suite 2; ensure key length is positive multiple of 8 bits. |
| **New**: ECDH key agreement fails | Incompatible curves or missing keys | Ensure both parties use compatible curves and have proper static key pairs configured. |

Useful references:

- Association tests validate negotiation paths and error handling.
- Ciphering tests exercise encryption and decryption flows.
- GMAC tests validate GMAC authentication behavior.
- ECDSA tests validate elliptic curve signature operations and handshake protocols.
- SecurityUtils tests validate key wrapping and utility functions.
- **New**: Broadcast keys tests validate GBEK configuration and Key_Set bit handling.
- **New**: General-ciphering tests validate ECDH key agreement and key selection logic.
- **New**: Concatenation KDF tests validate NIST-compliant key derivation.

**Section sources**
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [GcmModule.java:1-165](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L1-L165)
- [FrameCounterReplayGuard.java:1-82](file://src/main/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuard.java#L1-L82)
- [HlsProcessorEcdsaTest.java:1-143](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java#L1-L143)
- [SecuritySuiteBroadcastKeysTest.java:1-171](file://src/test/java/org/openmuc/jdlms/SecuritySuiteBroadcastKeysTest.java#L1-L171)
- [GeneralCipheringKeysTest.java:1-363](file://src/test/java/org/openmuc/jdlms/internal/security/GeneralCipheringKeysTest.java#L1-L363)
- [ConcatenationKdfTest.java:1-106](file://src/test/java/org/openmuc/jdlms/internal/security/ConcatenationKdfTest.java#L1-L106)

## Conclusion

jDLMS implements DLMS/COSEM security through a layered approach with enhanced Green Book Ed.10 capabilities:

- `SecuritySuite` centralizes keys, algorithms, and policies with support for dedicated keys, broadcast keys, and general protection modes.
- `AuthenticationMechanism` defines supported authentication levels from NONE to HLS7_ECDSA, with corrected wire IDs for legacy mechanisms.
- HLS processors provide standardized challenge-response computation for MD5, SHA1, SHA256, GMAC, and ECDSA signatures.
- `GcmModule` provides AES-GCM confidentiality and integrity for APDUs with support for both 128-bit and 256-bit variants and unicast/broadcast branching via Key_Set bit.
- **New**: `GeneralCipheringKeys` implements Green Book Ed.10 general-ciphering rich forms with identified-key GUEK/GBEK selection plus One-Pass Diffie-Hellman C(1e,1s) and Static Unified C(0e,2s) ECDH schemes.
- **New**: `ConcatenationKdf` provides NIST-compliant key derivation for ECDH-based key agreement scenarios.
- `EcSuite` provides comprehensive elliptic curve cryptography functionality for the strongest security requirements.
- `FrameCounterReplayGuard` protects against replayed or reordered protected messages.
- `SecurityUtils` assists with key management and security policy activation.
- `APdu` integrates security into protocol processing, making it transparent to higher layers.

For production systems, prefer HLS7_ECDSA with authenticated and encrypted security policy for maximum security, or HLS5_GMAC for balanced performance and security. Always use strong key management practices, careful handling of association resets and frame counter state, and consider hardware acceleration capabilities when selecting between different security mechanisms. **New**: Leverage broadcast transmission for one-to-many scenarios and general-ciphering rich forms for advanced key establishment patterns.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuration Examples

#### Unsecured Communication

- Authentication mechanism: NONE.
- Encryption mechanism: NONE.
- Security policy: NOTHING.
- Use case: Development, lab testing, or fully isolated networks.

#### LOW Password-Based Authentication

- Authentication mechanism: LOW.
- Encryption mechanism: NONE unless separately configured.
- Password: Required.
- Security policy: Usually NOTHING unless encryption is also enabled.
- Use case: Simple deployments where a shared password is sufficient.

#### SHA-256 HLS Authentication

- Authentication mechanism: HLS4_SHA256.
- Encryption mechanism: Optional.
- Authentication key: Required.
- Security policy: AUTHENTICATED or AUTHENTICATED_AND_ENCRYPTED.
- Use case: Devices requiring stronger hashing than MD5/SHA1.

#### GMAC Confidentiality and Integrity

- Authentication mechanism: HLS5_GMAC.
- Encryption mechanism: AES_GMC_128.
- Authentication key and encryption key: Required and equal length.
- Security policy: AUTHENTICATED_AND_ENCRYPTED.
- Use case: Production deployments requiring confidentiality, integrity, and anti-replay protection.

#### ECDSA Elliptic Curve Security

- Authentication mechanism: HLS7_ECDSA.
- Encryption mechanism: Optional (AES_GMC_128 or AES_GMC_256).
- EC private key (own side): Required.
- EC public key (peer): Required.
- Curve: P-256 for suite 1, P-384 for suite 2.
- Security policy: AUTHENTICATED or AUTHENTICATED_AND_ENCRYPTED.
- Use case: Maximum security deployments requiring elliptic curve cryptography.

#### AES-256 Enhanced Security

- Authentication mechanism: HLS5_GMAC or HLS7_ECDSA.
- Encryption mechanism: AES_GMC_256.
- Authentication key and encryption key: Required and 32 bytes each.
- Security policy: AUTHENTICATED_AND_ENCRYPTED.
- Use case: High-security environments requiring 256-bit encryption strength.

#### Dedicated Key Mode

- Authentication mechanism: Any HLS mechanism.
- Encryption mechanism: AES_GMC_128 or AES_GMC_256.
- Dedicated key: Required for service-specific DED-tagged APDUs.
- General protection: Optional for using general-glo/general-ded ciphering wrappers.
- Use case: Advanced deployments requiring fine-grained control over APDU protection methods.

#### **New**: Broadcast Transmission Mode

- Authentication mechanism: Any HLS mechanism.
- Encryption mechanism: AES_GMC_128 or AES_GMC_256.
- Global unicast encryption key (GUEK): Required for unicast communications.
- Global broadcast encryption key (GBEK): Required for broadcast communications.
- Broadcast transmission: Enabled for one-to-many scenarios.
- Security policy: AUTHENTICATED_AND_ENCRYPTED.
- Use case: Efficient broadcast communication where multiple recipients share the same encryption key.

#### **New**: General-Ciphering with Identified Keys

- Authentication mechanism: Any HLS mechanism.
- Encryption mechanism: AES_GMC_128 or AES_GMC_256.
- Key-Info: Identified-key with key-id 0 (GUEK) or 1 (GBEK).
- Security policy: AUTHENTICATED_AND_ENCRYPTED.
- Use case: Flexible key selection where the sender explicitly chooses between unicast and broadcast keys.

#### **New**: ECDH-Based Key Agreement

- Authentication mechanism: HLS7_ECDSA or any HLS mechanism.
- Encryption mechanism: AES_GMC_128 or AES_GMC_256.
- EC private key (own side): Required for ECDH operations.
- EC public key (peer): Required for key agreement.
- Scheme: C(1e,1s) for ephemeral keys with signing, or C(0e,2s) for static keys.
- Transaction-ID: Required for nonce in C(0e,2s) scheme.
- Use case: Advanced key establishment scenarios requiring forward secrecy or static key agreements.

#### **New**: Concatenation KDF Integration

- Used automatically with ECDH key agreement in general-ciphering scenarios.
- Hash algorithm: SHA-256 for suite 1, SHA-384 for suite 2.
- Key length: 128 bits for AES-GCM-128, 256 bits for AES-GCM-256.
- OtherInfo: AlgorithmID || PartyUInfo || PartyVInfo structure.
- Use case: Automatic key derivation from ECDH shared secrets following NIST standards.

### Best Practices

- Always generate keys with a secure random source.
- Store keys securely and rotate them regularly.
- Use RFC 3394 wrapping when distributing keys to remote meters.
- Activate the desired security policy on the remote device before relying on protected sessions.
- Keep system titles and frame counters synchronized with association lifecycle events.
- Avoid deprecated algorithms such as MD5 and SHA1 unless absolutely necessary.
- Validate both sides' security capabilities during association.
- Test all security modes in staging before deploying to production.
- For HLS7_ECDSA, ensure both parties use compatible EC curves (P-256 or P-384).
- Consider hardware acceleration availability when choosing between AES-128 and AES-256.
- Use dedicated keys for sensitive operations and general protection mode for enhanced APDU wrapping.
- Monitor computational overhead when enabling ECDSA operations on resource-constrained devices.
- **New**: Configure GBEK alongside GUEK when broadcast transmission is required.
- **New**: Validate Key_Set bit consistency between sender and receiver for proper unicast/broadcast branching.
- **New**: Choose ECDH scheme based on security requirements: C(1e,1s) for enhanced security with ephemeral keys, C(0e,2s) for lower overhead with static keys.
- **New**: Ensure proper OtherInfo construction in ECDH scenarios, including correct system title ordering and nonce handling.
- **New**: Test both unicast and broadcast paths to ensure optimal performance and security for your deployment pattern.
- **New**: Monitor ECDH operation performance and consider hardware acceleration availability for elliptic curve operations.

[No sources needed since this section provides general guidance]