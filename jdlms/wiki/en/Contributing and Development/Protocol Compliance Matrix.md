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

# Protocol Compliance Matrix

<cite>
**Referenced Files in This Document**   
- [PROTOCOL_COMPLIANCE.md](file://docs/PROTOCOL_COMPLIANCE.md)
- [README.md](file://README.md)
- [ClientServerLnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java)
- [ClientServerSnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java)
- [GuruxInteropTest.java](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java)
- [SessionCaptureDumpTest.java](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java)
- [UdpServerTest.java](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java)
- [HlsProcessorEcdsaTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java)
- [HlsProcessorSha256Test.java](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256Test.java)
- [DedicatedKeySelectionTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java)
- [FrameCounterReplayGuardTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuardTest.java)
- [GeneralCipheringRoundTripTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/GeneralCipheringRoundTripTest.java)
- [NewApduGoldenBytesTest.java](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java)
- [MalformedPduMatrixTest.java](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java)
- [AxdrLengthMalformedInputTest.java](file://src/test/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLengthMalformedInputTest.java)
- [DataObjectBcdTest.java](file://src/test/java/org/openmuc/jdlms/datatypes/DataObjectBcdTest.java)
- [DataObjectBigIntegerTest.java](file://src/test/java/org/openmuc/jdlms/datatypes/DataObjectBigIntegerTest.java)
- [CosemDateTest.java](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java)
- [CosemTimeTest.java](file://src/test/java/org/openmuc/jdlms/datatypes/CosemTimeTest.java)
- [CosemDateTimeTest.java](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java)
- [ConformanceBitMatrixTest.java](file://src/test/java/org/openmuc/jdlms/ConformanceBitMatrixTest.java)
- [LnConformanceSettingTest.java](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java)
- [AuthenticationMechanismTest.java](file://src/test/java/org/openmuc/jdlms/AuthenticationMechanismTest.java)
- [EcSuiteTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/EcSuiteTest.java)
- [VersionedAttributesTest.java](file://src/test/java/org/openmuc/jdlms/interfaceclass/VersionedAttributesTest.java)
- [MetadataBatch1Test.java](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch1Test.java)
- [MetadataBatch2Test.java](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch2Test.java)
- [SecuritySetupTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java)
- [CreditTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/CreditTest.java)
- [AccountTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/AccountTest.java)
- [LogicalDeviceTest.java](file://src/test/java-server/org/openmuc/jdlms/LogicalDeviceTest.java)
- [AttributeAccessorTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/AttributeAccessorTest.java)
- [HdlcLayerTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java)
- [HdlcMessageQueueTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java)
- [HdlcParameterNegotiationTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameterNegotiationTest.java)
- [FrameRejectReasonTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReasonTest.java)
- [ServerHdlcInvalidFrameTest.java](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java)
- [SerialHdlcFramingRoundTripTest.java](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/server/SerialHdlcFramingRoundTripTest.java)
- [HdlcDispatcherTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java)
- [UdpLayerTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java)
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
This document provides a comprehensive traceability matrix for the M0–M6 implementation points of the jDLMS DLMS/COSEM library, mapping each implementation point to:

- **Specification references**: Green Book Ed.10 (DLMS UA 1001-1), Blue Book Ed.16 (DLMS UA 1000-1 Parts 1 & 2), and selected RFCs where explicitly used by the codebase.
- **Implementation points**: Classes, methods, configuration flags, or protocol behaviors identified from source-level documentation and commit history.
- **Test references**: Unit tests under `src/test/java`, server-side tests under `src/test/java-server`, and end-to-end integration tests under `src/itest/java/org/openmuc/jdlms/itest`.

The authoritative compliance matrix is maintained in `docs/PROTOCOL_COMPLIANCE.md`; this document restructures it into layered views suitable for both technical auditors and users with limited protocol background.

**Section sources**
- [README.md:1-173](file://README.md#L1-L173)
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)

## Project Structure
The repository is organized by layer and concern rather than feature:

| Area | Responsibility | Relevant evidence |
|---|---|---|
| `src/main/java` | Client API, public types, transport/session layers, internal ASN.1 models, security utilities | Public API and core protocol logic |
| `src/main/java-server` | Server API, system classes, server session/association/transport layers | Built-in COSEM behavior classes and server plumbing |
| `src/main/java-gen` | A-XDR compiler-generated ASN.1 PDU classes | Wire-format models referenced by compliance clauses |
| `src/itest/java` | End-to-end client-server, interop, UDP server, and packet capture tests | Cross-layer verification of association, security, and data services |
| `src/test/java` | Unit tests for datatypes, internal security, HDLC, conformance bits, APDU golden bytes, malformed input handling | Clause-level correctness and robustness |
| `src/test/java-server` | Server-side unit tests for logical device access control, attribute/method dispatch, system classes | Service behavior and ACL validation |
| `docs/PROTOCOL_COMPLIANCE.md` | Canonical clause-to-test traceability matrix | Primary reference for this document |

```mermaid
graph TB
    Client["Client Code<br/>src/main/java"] --> Session["Session Layer<br/>src/main/java/sessionlayer"]
    Client --> Transport["Transport Layer<br/>src/main/java/transportlayer"]
    Server["Server Code<br/>src/main/java-server"] --> ServerSession["Server Session Layer<br/>src/main/java-server/sessionlayer"]
    Server --> SystemClasses["System Classes<br/>src/main/java-server/internal/systemclasses"]
    Tests["Tests<br/>src/test + src/test/java-server + src/itest"] --> Client
    Tests --> Server
    Generated["Generated ASN.1 Models<br/>src/main/java-gen"] --> Client
    Generated --> Server
```

**Diagram sources**
- [README.md:120-173](file://README.md#L120-L173)
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)

**Section sources**
- [README.md:120-173](file://README.md#L120-L173)
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)

## Core Components
The M0–M6 implementation scope covered by the compliance matrix falls into these primary components:

| Component | Scope | Specification anchor |
|---|---|---|
| High-Level Security (HLS) | MD5/SHA-1 legacy path, SHA-256 six-parameter challenge-response, GMAC mechanism, ECDSA signature flow, constant-time comparison | Green Book Ed.10, Table 42; AuthenticationMechanism javadoc |
| Security Suite and Encryption | SC byte mapping, AES-GCM-128/256, dedicated-key selection, general-glo/ded-ciphering | Green Book Ed.10, Tables 36/37/77; section 9.2.7.x |
| Replay Protection | Frame counter strict increment per direction, wraparound tolerance, association reset | Green Book Ed.10, section 9.2.7.2.4 |
| Large Object Transfer | General block transfer window-1 streaming, SN write-data-block-access, LN P-block parameter streaming | Green Book Ed.10, section 7.4.4.3; IEC 62056-53 |
| Data and Event Notifications | Data-notification routing, server push, event-notification trigger through Push Setup | Green Book Ed.10; Blue Book Ed.16 §4.3.16 |
| Interface Class Metadata | Version upgrades, missing class metadata, IPv4/Ethernet attribute binding, deprecated method constants | Blue Book Ed.16 Part 2 |
| Security Setup Server Class | Certificate management, ECDH key agreement, key pair generation, certificate request/export, security policy activation | Blue Book Ed.16 §4.4.7 |
| Cryptographic Primitives | X25519, ECDH on P-256/P-384, ECDSA signature verification, AES key wrapping | RFC 7748, RFC 3394, Blue Book Ed.16 §4.4.7 |
| COSEM Behavior Classes | Credit payment state machine, Account lifecycle, ProfileGeneric selective access, CompactData, DataProtection, Limiter, ParameterMonitor, MbusClient v2, LoRaWAN setup | Blue Book Ed.16 §4.x / §5.3 |
| HDLC Link Layer | RR/RNR sequence handling, flag padding, fragmented LLC, retransmission timer, window pipeline, FRMR/DM, address filtering, dispatcher eviction | Green Book Ed.10, sections 8.x |
| A-XDR Robustness | Length overflow rejection, EOF safety, date/time strict decoding, BCD and unsigned BigInteger checks | Green Book Ed.10 A-XDR rules; Blue Book Ed.16 datatypes |
| Transport Servers | UDP wrapper server, serial HDLC server, TCP/UDP wrapper session | Green Book Ed.10 transport model |
| Pre-existing Fixes | Date/time tag correction, ConformanceSetting bit alignment, SN per-item results and information-report delivery | Green Book Ed.10 Table 77; IEC 62056-53 |

**Section sources**
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)

## Architecture Overview
The compliance matrix validates three orthogonal dimensions:

1. **Protocol semantics**: Association, authentication, encryption, service invocation, notification, release.
2. **Wire format**: ASN.1/APDU encoding, HDLC framing, wrapper framing, OBIS addressing.
3. **Behavioral guarantees**: Access control, replay protection, large-object streaming, error propagation.

```mermaid
sequenceDiagram
    participant Test as "Compliance Test"
    participant Client as "Client Connection"
    participant Security as "Security Suite / HLS"
    participant Session as "Session Layer"
    participant Server as "Server / System Classes"
    
    Test->>Client: "Build connection with security settings"
    Client->>Security: "Negotiate authentication and suite"
    Security-->>Client: "Authenticated context"
    Client->>Session: "Send Get/Set/Action or Notification"
    Session->>Server: "Forward COSEM request"
    Server-->>Session: "Response or error"
    Session-->>Client: "Decoded result or notification"
    Test->>Test: "Assert specification behavior"
```

**Diagram sources**
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)

## Detailed Component Analysis

### High-Level Security and Authentication
This area covers HLS mechanisms, AARQ acceptance, constant-time comparison, and cryptographic primitives supporting ECDSA-based handshake flows.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| HLS mechanism 5 (GMAC): challenge-response using GMAC over FC ‖ ST ‖ Challenge | Green Book Ed.10, Table 42 mechanism 5 | `GmacTest#doGmacTestFromStandardExample`; `ClientServerLnTest#hlsAuthenticationFailsOnWrongKey`; `ClientServerLnTest#generalGloCipheredGetRequest` |
| HLS mechanism 6 (SHA-256): six-parameter pass3 and pass4 title/challenge ordering | Green Book Ed.10, Table 42 mechanism 6 | `HlsProcessorSha256Test#pass3FollowsTable42Order`; `HlsProcessorSha256Test#pass4SwapsTitlesAndChallenges`; `HlsProcessorSha256Test#pass3AndPass4Differ`; `ClientServerLnTest#hlsSha256Authentication`; `ClientServerSnTest#snHlsSha256AuthenticationWorks` |
| HLS mechanisms 3/4 (MD5/SHA-1): legacy four-parameter path and mechanism ID correction | Green Book Ed.10, Table 42 + Table 75 | `HlsProcessorEcdsaTest#legacyFourArgumentProcessIsRejected`; `AuthenticationMechanismTest#wireIdsMatchTable75`; existing itest handshake paths |
| HLS mechanism 7 (ECDSA): ownTitle ‖ peerTitle ‖ challenge ‖ ownChallenge; public-key verification | Green Book Ed.10, Table 42 mechanism 7 | `HlsProcessorEcdsaTest#pass3SignatureFromClientVerifiesOnServer`; `#pass4SignatureFromServerVerifiesOnClient`; `#verificationFailsWithWrongPublicKey`; `#verificationFailsWhenTitlesAreSwapped`; `#builderRejectsHls7WithoutEcKeys`; `ClientServerLnTest#hlsEcdsaAuthentication`; `#hlsEcdsaAuthenticationFailsOnWrongClientKey` |
| AARQ accepts mechanism 7 instead of rejecting as unsupported context | Green Book Ed.10, Table 42 + ACSE negotiation | `ClientServerLnTest#hlsEcdsaAuthentication` |
| Constant-time LLS password and HLS challenge comparison | Security hardening, no clause number | M1 regression suite covering all HLS itests |
| X25519 key exchange | RFC 7748 §6.1 | `EcSuiteTest#x25519KnownAnswerFromRfc7348`; `#x25519AgreementIsSymmetric` |
| ECDH P-256/P-384 symmetric agreement | Blue Book Ed.16 §4.4.7; AuthenticationMechanism curves | `EcSuiteTest#ecdhIsSymmetricOnP256`; `#ecdhIsSymmetricOnP384` |
| ECDSA signature verification and X.509 public key round trip | Green Book Ed.10, Table 42 mechanism 7 | `EcSuiteTest#ecdsaSignatureVerifiesWithMatchingKeyOnly`; `#ecdsaP384SignVerifyRoundTrip`; `#publicKeySurvivesX509RoundTrip` |
| AES RFC 3394 key wrap/unwrap | RFC 3394 | `SecurityUtilsTest#aesRFC3394KeyWrapTest`; `#aesRFC3394KeyWrapTestSymmetry`; `#aesRFC3394KeyUnwrapTest` |

```mermaid
flowchart TD
    Start(["Association Request"]) --> Negotiate["Negotiate Authentication Mechanism"]
    Negotiate --> IsEcdsa{"Mechanism 7?"}
    IsEcdsa -->|Yes| EcFlow["ECDSA Pass-3 / Pass-4 Flow"]
    IsEcdsa -->|No| LegacyFlow["MD5/SHA-1 or SHA-256 Path"]
    LegacyFlow --> Verify["Compare Secret Using Constant-Time Check"]
    EcFlow --> Verify
    Verify --> Success["Authenticated Context Established"]
    Verify --> Failure["Reject Wrong Key / Public Key / Title Order"]
```

**Diagram sources**
- [HlsProcessorSha256Test.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256Test.java#L1-L200)
- [HlsProcessorEcdsaTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java#L1-L200)
- [AuthenticationMechanismTest.java:1-200](file://src/test/java/org/openmuc/jdlms/AuthenticationMechanismTest.java#L1-L200)
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:1-99](file://docs/PROTOCOL_COMPLIANCE.md#L1-L99)
- [HlsProcessorSha256Test.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256Test.java#L1-L200)
- [HlsProcessorEcdsaTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java#L1-L200)
- [AuthenticationMechanismTest.java:1-200](file://src/test/java/org/openmuc/jdlms/AuthenticationMechanismTest.java#L1-L200)
- [EcSuiteTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/EcSuiteTest.java#L1-L200)
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)

### Security Suite, Dedicated Keys, and General Protection
This area maps SC bytes, AES-GCM modes, dedicated-key selection, and general ciphering packaging.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| SC byte writes Security_Suite_Id including lower nibble bits 3..0 | Green Book Ed.10, Table 37 | `CipheringTest#testCipheringExampleFromStandard`; `#testDecryptionExampleFromStandard`; `ClientServerLnTest#hlsEcdsaAuthentication`; `#generalGloCipheredGetRequest` |
| AES-GCM-128/256 with SSC ‖ FC as AAD and GCM tag included | Green Book Ed.10, 9.2.7.2.4 | `CipheringTest#testCipheringExampleFromStandard`; `#testDecryptionExampleFromStandard`; `#testKaifaMessages` |
| AES_GMC_256 security suite 2 | Green Book Ed.10, Table 37 | `ClientServerLnTest#hlsEcdsaAuthentication`; curve coverage via `EcSuiteTest` |
| Dedicated-key selection by tag 208–215 and general-ded-ciphering 220 | Green Book Ed.10, 9.2.7.3 | `DedicatedKeySelectionTest#dedTagsUseTheDedicatedKey`; `#gloTagsUseTheGlobalUnicastKey`; `#withoutDedicatedKeyEverythingUsesTheGlobalUnicastKey` |
| AARQ dedicated-key field and builder configuration | Green Book Ed.10, 9.2.7.3 | `DedicatedKeySelectionTest`; `ClientServerLnTest#test` handshake regression |
| General dedicated ciphering also selects dedicated key | Green Book Ed.10, 9.2.7.3 + 9.2.7.6 | `GeneralCipheringRoundTripTest#generalDedCipheringRoundTripUsesTheDedicatedKey` |
| General ciphering encode/decode with tag 219/220/221 and optional Key-Info | Green Book Ed.10, 9.2.7.6 | `GeneralCipheringRoundTripTest#generalGloCipheringRoundTrip`; `#generalCipheringWithWrongKeyDoesNotDecode`; `NewApduGoldenBytesTest#generalGloCipheringTagIs219`; `#generalDedCipheringTagIs220`; `#generalCipheringTagIs221`; `#generalSigningTagIs223`; `#generalCipheringWithIdentifiedKeyRoundTrips` |
| General protection negotiation bit and AARQ/AARE exemption | Green Book Ed.10, Table 77 bit 1; 9.1.4.4.8; 9.2.7.2.3 | `NewApduGoldenBytesTest#conformanceBitsCoverTheNewTable77Entries`; `LnConformanceSettingTest#test1`; `#testSymmetry`; `ClientServerLnTest#generalGloCipheredGetRequest` |

```mermaid
flowchart TD
    Input["APDU or Service Data"] --> HasDed{"Dedicated Key Negotiated?"}
    HasDed -->|No| Global["Encrypt With Global Unicast Key"]
    HasDed -->|Yes| TagCheck{"Service-Specific Tag?"}
    TagCheck -->|Yes| DedEnc["Encrypt With Dedicated Key"]
    TagCheck -->|No| Global
    Global --> WrapCheck{"General Protection Enabled?"}
    DedEnc --> WrapCheck
    WrapCheck -->|Yes| Wrap["Wrap In General_Glo / General_Ded Ciphering"]
    WrapCheck -->|No| Output["Output Encrypted APDU"]
    Wrap --> Output
```

**Diagram sources**
- [DedicatedKeySelectionTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L1-L200)
- [GeneralCipheringRoundTripTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/GeneralCipheringRoundTripTest.java#L1-L200)
- [NewApduGoldenBytesTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L1-L200)
- [PROTOCOL_COMPLIANCE.md:10-50](file://docs/PROTOCOL_COMPLIANCE.md#L10-L50)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:10-99](file://docs/PROTOCOL_COMPLIANCE.md#L10-L99)
- [DedicatedKeySelectionTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L1-L200)
- [GeneralCipheringRoundTripTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/GeneralCipheringRoundTripTest.java#L1-L200)
- [NewApduGoldenBytesTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L1-L200)
- [LnConformanceSettingTest.java:1-200](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java#L1-L200)

### Replay Protection and Large Object Transfer
This area documents frame-counter replay guards and block-transfer strategies across LN and SN.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| Frame counter strictly increasing per communication direction, wraparound tolerated, reset per association | Green Book Ed.10, 9.2.7.2.4 | `FrameCounterReplayGuardTest#testFirstFrameCounterAlwaysAccepted`; `#testStrictlyIncreasingAccepted`; `#testReplayRejected`; `#testReorderedRejected`; `#testWrapAccepted`; `#testResetAllowsRestart`; `#testOutOfRangeRejected` |
| General block transfer window 1: oversized server responses streamed with general-block-transfer(224) | Green Book Ed.10, 7.4.4.3 | `ClientServerLnTest#oversizedDataNotificationIsStreamedWithGeneralBlockTransfer`; `#bigSetIsStreamedInBlocks`; `#smallServerMaxPduSizeStreamsLargeSet` |
| GBT plaintext outer wrapper: block data carries encrypted payload; bypass security suite before decryption | Green Book Ed.10, 7.4.4.3 | `ClientServerLnTest#oversizedDataNotificationIsStreamedWithGeneralBlockTransfer` |
| SN write-data-block-access streaming and reassembly | IEC 62056-53 | `ClientServerSnTest#snLargeWriteIsStreamedAndReassembled`; `ClientServerSnTest#snLargeReadIsStreamedAndReassembled` |
| LN large action parameters streamed in P-blocks | Green Book Ed.10 LN data-block-access | `ClientServerLnTest#bigActionParameterIsStreamedInPblocks` |

```mermaid
flowchart TD
    Start(["Large Response"]) --> SizeCheck{"Exceeds Negotiated PDU?"}
    SizeCheck -->|No| Normal["Send Normal APDU"]
    SizeCheck -->|Yes| Split["Split Into Blocks"]
    Split --> SendBlock["Send Block With Control Byte"]
    SendBlock --> Ack["Receive Block Number Acknowledgement"]
    Ack --> More{"More Blocks?"}
    More -->|Yes| SendBlock
    More -->|No| Reassemble["Reassemble Inner Payload"]
    Reassemble --> Decrypt["Decrypt Once After Reassembly"]
    Decrypt --> Deliver["Deliver To COSEM Dispatcher"]
    Normal --> Deliver
```

**Diagram sources**
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [FrameCounterReplayGuardTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuardTest.java#L1-L200)
- [PROTOCOL_COMPLIANCE.md:50-100](file://docs/PROTOCOL_COMPLIANCE.md#L50-L100)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:50-100](file://docs/PROTOCOL_COMPLIANCE.md#L50-L100)
- [FrameCounterReplayGuardTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/FrameCounterReplayGuardTest.java#L1-L200)
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)

### Notifications and Server Push
This area covers unrequested data notifications, event notifications, and server-side notification construction.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| Client routes unrequested data-notification PDU to default listener callback with optional timestamp | Green Book Ed.10 data-notification APDU | `ClientServerLnTest#dataNotificationIsDeliveredToClient` |
| Server constructs and pushes Data_Notification to all associations on logical device | Green Book Ed.10 data-notification service | `ClientServerLnTest#dataNotificationIsDeliveredToClient`; `#oversizedDataNotificationIsStreamedWithGeneralBlockTransfer` |
| Event-notification push triggered by Push Setup IC 40 | Green Book Ed.10 event-notification; Blue Book Ed.16 §4.3.16 | `ClientServerLnTest#eventNotificationIsDeliveredToClient`; `#pushSetupTriggersEventNotification` |

```mermaid
sequenceDiagram
    participant Server as "Server Logical Device"
    participant Session as "Session Layer"
    participant Client as "Client Connection"
    participant Listener as "EventNotificationListener"
    
    Server->>Session: "Construct Data_Notification"
    Session->>Client: "Push Data_Notification"
    Client->>Listener: "onDataNotification(timestamp, invokeId)"
    Listener-->>Client: "Application processes notification"
```

**Diagram sources**
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)
- [PROTOCOL_COMPLIANCE.md:100-140](file://docs/PROTOCOL_COMPLIANCE.md#L100-L140)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:100-140](file://docs/PROTOCOL_COMPLIANCE.md#L100-L140)
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)

### Interface Class Metadata and Versioning
This area documents version upgrades, missing client metadata, interface class registration, and deprecation handling.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| Seven interface class versions upgraded: AssociationSN, AssociationLN, AutoAnswer, AutoConnect, IecTwistedPair, DisconnectControl, MbusClient | Blue Book Ed.16 Pt.2 §4.4.3 / §4.4.4 / §4.7.5 / §4.7.6 / §4.7.3 / §4.5.8 / §4.8.3 | `VersionedAttributesTest#testInterfaceClassVersion`; `#testAttributeCoverage`; `#testMethodCoverage`; `#testUnchangedIpSetupVersions` |
| 63 missing client interface classes wired with attributes and methods | Blue Book Ed.16 Pt.2 Batch 1 §4.3–4.11; Batch 2 §4.4.4–4.19; Payment classes §4.6 | `MetadataBatch1Test#testClassMetadata`; `MetadataBatch2Test#testMetadataMatchesBlueBook`; `#testClassIdAndVersion` |
| 65 new interface class constants registered up to 100 total | Blue Book Ed.16 Pt.2 | `MetadataBatch1Test#testClassMetadata`; `MetadataBatch2Test#testClassIdAndVersion` |
| IPv4/Ethernet attribute constants rebinding with deprecation | Blue Book Ed.16 §4.9.2 / §4.9.4 | `VersionedAttributesTest#testUnchangedIpSetupVersions` |
| AssociationSN methods GET_ATTRIBUTES_METHODS and CHANGE_HLS_SECRET marked deprecated | Blue Book Ed.16 §4.4.3 | `VersionedAttributesTest#testMethodCoverage` |

```mermaid
classDiagram
    class InterfaceClass {
        +id : int
        +version : int
        +attributes : List
        +methods : List
    }
    
    class VersionedAttributesTest {
        +testInterfaceClassVersion()
        +testAttributeCoverage()
        +testMethodCoverage()
        +testUnchangedIpSetupVersions()
    }
    
    class MetadataBatch1Test {
        +testClassMetadata()
    }
    
    class MetadataBatch2Test {
        +testMetadataMatchesBlueBook()
        +testClassIdAndVersion()
    }
    
    InterfaceClass <.. VersionedAttributesTest : "validates"
    InterfaceClass <.. MetadataBatch1Test : "registers"
    InterfaceClass <.. MetadataBatch2Test : "verifies"
```

**Diagram sources**
- [VersionedAttributesTest.java:1-200](file://src/test/java/org/openmuc/jdlms/interfaceclass/VersionedAttributesTest.java#L1-L200)
- [MetadataBatch1Test.java:1-200](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch1Test.java#L1-L200)
- [MetadataBatch2Test.java:1-200](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch2Test.java#L1-L200)
- [PROTOCOL_COMPLIANCE.md:140-178](file://docs/PROTOCOL_COMPLIANCE.md#L140-L178)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:140-178](file://docs/PROTOCOL_COMPLIANCE.md#L140-L178)
- [VersionedAttributesTest.java:1-200](file://src/test/java/org/openmuc/jdlms/interfaceclass/VersionedAttributesTest.java#L1-L200)
- [MetadataBatch1Test.java:1-200](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch1Test.java#L1-L200)
- [MetadataBatch2Test.java:1-200](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch2Test.java#L1-L200)

### Security Setup Server Class and Cryptographic Support
This area maps Security Setup IC 64 v1 attributes and methods to tests and cryptographic primitives.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| Attribute 6 certificates: structured certificate_info array, not octet-string array | Blue Book Ed.16 §4.4.7 | `SecuritySetupTest#testImportAndRemoveCertificate`; `#testImportInvalidCertificateFails` |
| Method 3 key_agreement: ECDH P-256, SHA-256(Z) truncated to 16 bytes, slot 0–3 | Blue Book Ed.16 §4.4.7; Green Book Ed.10 KDF TODO | `SecuritySetupTest#testKeyAgreementDerivesExpectedKey`; `#testKeyAgreementTwiceWithSamePeerKeyIsConsistent`; `#testKeyAgreementWithMultipleKeyIds`; `#testKeyAgreementWithInvalidPeerKeyFails`; `#testKeyAgreementWithInvalidKeyIdFails` |
| Method 4 generate_key_pair by usage slot | Blue Book Ed.16 §4.4.7 | `SecuritySetupTest#testGenerateKeyPairReturnsDecodablePublicKey`; `#testGenerateKeyPairWithInvalidUsageFails` |
| Methods 5/7 return TEMPORARY_FAILURE | Blue Book Ed.16 §4.4.7 | `SecuritySetupTest#testGenerateCertificateRequestFailsWithTemporaryFailure`; `#testExportCertificateFailsWithTemporaryFailure` |
| Method 6 import_certificate parses DER | Blue Book Ed.16 §4.4.7 | `SecuritySetupTest#testImportAndRemoveCertificate`; `#testImportInvalidCertificateFails` |
| Method 1 security_activate strengthens policy; unused bits rejected | Blue Book Ed.16 §4.4.7 | `SecuritySetupTest#testSecurityActivateStrengthensPolicy`; `#testSecurityActivateWithUnusedBitsFails` |
| X25519 and ECDH primitives | RFC 7748; Blue Book Ed.16 §4.4.7 | `EcSuiteTest#x25519KnownAnswerFromRfc7348`; `#x25519AgreementIsSymmetric`; `#ecdhIsSymmetricOnP256`; `#ecdhIsSymmetricOnP384` |
| ECDSA signature verification and X.509 public key handling | Green Book Ed.10 Table 42 mechanism 7 | `EcSuiteTest#ecdsaSignatureVerifiesWithMatchingKeyOnly`; `#ecdsaP384SignVerifyRoundTrip`; `#publicKeySurvivesX509RoundTrip` |
| AES RFC 3394 key wrap/unwrap | RFC 3394 | `SecurityUtilsTest#aesRFC3394KeyWrapTest`; `#aesRFC3394KeyWrapTestSymmetry`; `#aesRFC3394KeyUnwrapTest` |

```mermaid
flowchart TD
    Import["Import Certificate"] --> Validate["Validate DER Structure"]
    Validate --> Valid{"Valid?"}
    Valid -->|Yes| Store["Store Certificate Info"]
    Valid -->|No| Reject["Fail Import"]
    Store --> KeyAgree["Perform Key Agreement"]
    KeyAgree --> Derive["Derive Key By Slot"]
    Derive --> Generate["Generate Key Pair"]
    Generate --> Activate["Activate Security Policy"]
    Activate --> Ready["Security Setup Ready"]
```

**Diagram sources**
- [SecuritySetupTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L1-L200)
- [EcSuiteTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/EcSuiteTest.java#L1-L200)
- [PROTOCOL_COMPLIANCE.md:100-140](file://docs/PROTOCOL_COMPLIANCE.md#L100-L140)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:100-140](file://docs/PROTOCOL_COMPLIANCE.md#L100-L140)
- [SecuritySetupTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L1-L200)
- [EcSuiteTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/security/EcSuiteTest.java#L1-L200)

### COSEM Behavior Classes and Access Control
This area maps built-in server behavior classes and per-client access control to Blue Book Ed.16 clauses and server-side tests.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| Credit IC 111 Table 36 state machine and invoke_credit confirmation/selectable status | Blue Book Ed.16 §4.6 / §4.6.3.5.9 a | `CreditTest#testInUseToExhaustedTransitionOnLimit`; `#testExhaustedToEnabledTransitionAboveLimit`; `#testInvokeCreditSelectsSelectableCredit`; `#testInvokeCreditRequiresConfirmationBit`; `#testInvokeCreditRequiresSelectableStatus`; `#testConfigurationBitParsing`; `#testUpdateAmountAddsPositiveAndNegativeValues`; `#testSetAmountToValueReturnsPreviousAmount`; `#testDefaultStatusIsEnabled` |
| Account IC 112 mode/status/lifecycle | Blue Book Ed.16 §4.6 | `AccountTest#testDefaultModeAndStatusIsNewCreditAccount`; `#testActivateAccountSetsStatusActive`; `#testCloseAccountSetsStatusClosed`; `#testResetAccountResetsClosedAccountToDefaults`; `#testSetAccountModeAndStatusRejectsInvalidPaymentMode`; `#testSetAccountModeAndStatusRejectsInvalidStatus`; `#testMethodsRejectNonZeroParameter`; `#testCurrencyDefaultStructure` |
| ProfileGeneric IC 7 v1 buffer/capture/selective access | Blue Book Ed.16 §5.3 / §4.3.6 | `SelectivAccessServerTest#test_valid_case`; `LogicalDeviceTest` behavioral regression |
| Per-client ACL: LogicalDevice.addAccessRight and applyDefaultAccessPolicy | Blue Book Ed.16 §4.4.2 / §4.4.3 | `LogicalDeviceTest#testAddRestrictions`; `AttributeAccessorTest#testGetFieldAccessor`; `#testSet`; `#testFailInvocationGet`; `#testFailInvocationSet` |
| CompactData IC 62 v1 capture_definition | Blue Book Ed.16 §4.3.10 | `MetadataBatch1Test#testClassMetadata`; regression suite |
| DataProtection, Limiter, ParameterMonitor, MbusClient v2, LoRaWAN minimal storage | Blue Book Ed.16 §4.4.9 / §4.5.9 / §4.5.10 / §4.8.3 / §4.17 | `MetadataBatch1Test`; `MetadataBatch2Test`; M4 regression |
| ServerBuilder LD registration and TcpUdpSetup/Ipv4Setup wiring | Blue Book Ed.16 Table 17 OBIS | `ClientServerLnTest#test` association regression |

```mermaid
flowchart TD
    Access["Incoming COSEM Invocation"] --> Resolve["Resolve Logical Device And Object"]
    Resolve --> CheckAcl{"Per-Client ACL Allows Operation?"}
    CheckAcl -->|No| Deny["Return Access Error"]
    CheckAcl -->|Yes| Dispatch["Dispatch To Attribute Or Method"]
    Dispatch --> Behavior{"Built-In Behavior Class?"}
    Behavior -->|Yes| StateMachine["Apply State Machine / Lifecycle"]
    Behavior -->|No| UserImpl["User-Defined Implementation"]
    StateMachine --> Result["Return Result Or Error"]
    UserImpl --> Result
```

**Diagram sources**
- [LogicalDeviceTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/LogicalDeviceTest.java#L1-L200)
- [AttributeAccessorTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/internal/AttributeAccessorTest.java#L1-L200)
- [CreditTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/CreditTest.java#L1-L200)
- [AccountTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/AccountTest.java#L1-L200)
- [PROTOCOL_COMPLIANCE.md:100-178](file://docs/PROTOCOL_COMPLIANCE.md#L100-L178)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:100-178](file://docs/PROTOCOL_COMPLIANCE.md#L100-L178)
- [LogicalDeviceTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/LogicalDeviceTest.java#L1-L200)
- [AttributeAccessorTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/internal/AttributeAccessorTest.java#L1-L200)
- [CreditTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/CreditTest.java#L1-L200)
- [AccountTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/AccountTest.java#L1-L200)

### HDLC Link Layer Compliance
This area documents HDLC frame processing, sequencing, timing, windowing, and link termination.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| RR/RNR N(R) handling and receive sequence correction | Green Book Ed.10, 8.4.3.3 | `HdlcLayerTest#receiveReadyFrameDoesNotAdvanceReceiveSequenceNumber`; `#informationFrameAdvancesReceiveSequenceNumber`; `#segmentedServerFrameIsAcknowledgedWithAdvancedNr`; `HdlcMessageQueueTest#clearTilRemovesOnlyAcknowledgedFrames`; `#clearTilKeepsHeadOnBogusAcknowledgment` |
| Flag padding scan between frames and invalid frame discard | Green Book Ed.10, 8.4.1.2 fig. 50 + 8.4.4.3.3 | `ServerHdlcInvalidFrameTest#fcsErrorFrameIsDiscardedSilently`; `#decoderWithoutHandlerDropsInvalidFrames`; `SerialHdlcFramingRoundTripTest#snrmAndUAroundTripThroughStream`; `#informationFramesRoundTripThroughStream` |
| Fragmented LLC not stripped when not LLC header | Green Book Ed.10, 8.2.4.2 NOTE + 8.3.2 fig. 48 | `HdlcLayerTest#receivedDataFrameIsForwardedWithoutLlc`; `SerialHdlcFramingRoundTripTest#segmentedInformationFrameRoundTrip`; `MessageFragmentTest#testReadAll` |
| Retransmission timer TO_WAIT_RESP and NOK_MAX_NB_RETRIES | Green Book Ed.10, 8.4.x | `HdlcLayerTest#unacknowledgedFrameIsRetransmittedOnTimeout`; `#givesUpAfterMaxRetransmissions`; `#windowOfSizeOneRejectsSecondUnacknowledgedSend` |
| Negotiated send-window pipeline | Green Book Ed.10, 8.4.5.3.2 table 9 | `HdlcLayerTest#negotiatedWindowSizeAllowsMultipleFramesInFlight`; `HdlcMessageQueueTest#resizeGrowsCapacityAndKeepsBufferedFrames`; `#offerMessageTimesOutWhenWindowStaysFull`; `#clearTilRemovesAcrossSequenceWrapAround`; `HdlcParameterNegotiationTest#tesEncodeDecodetSymmetry`; `#testSymmetry` |
| FRMR/DM link release | Green Book Ed.10, 8.4.x | `HdlcLayerTest#frameRejectResponseReleasesLink`; `#disconnectModeResponseReleasesLink`; `ServerHdlcInvalidFrameTest#undefinedControlFieldIsAnsweredWithFrmr`; `FrameRejectReasonTest#testSymmetry` |
| Server address filtering | Green Book Ed.10, 8.4.x | `ServerHdlcLayerTest#testForeignClientAddressIsIgnored`; `#testWrongDestinationAddressIsIgnored` |
| Decoder rejects length < 2 frames | Green Book Ed.10, 8.4.x | `ServerHdlcInvalidFrameTest#decoderReportsInvalidFramesWithAndWithoutReason` |
| HdlcDispatcher physical-link caching and eviction | Implementation detail | `HdlcDispatcherTest#connectionsAreCachedByPhysicalLink`; `#closedConnectionIsEvictedFromCache`; `#evictionCallbackFiresOnlyOnce`; `#differentPhysicalLinksAreCachedSeparately` |
| Only I-frames advance expected receive sequence number | Green Book Ed.10, 8.4.3.3 | `HdlcLayerTest#receiveReadyFrameDoesNotAdvanceReceiveSequenceNumber`; `HdlcSequenceNumberTest#testIncrement` |

```mermaid
flowchart TD
    Receive["Receive HDLC Frame"] --> Parse["Parse Control Field And Address"]
    Parse --> Type{"Frame Type"}
    Type -->|I-Frame| UpdateSeq["Update Expected Sequence Number"]
    Type -->|RR/RNR| NoUpdate["Do Not Advance Sequence Number"]
    UpdateSeq --> Ack["Send Acknowledgement"]
    NoUpdate --> Ack
    Ack --> Timer["Start Retransmission Timer"]
    Timer --> Window["Check Send Window"]
    Window --> SendOrWait["Send Next Frame Or Wait"]
    SendOrWait --> Error{"FRMR / DM Received?"}
    Error -->|Yes| Release["Release Link"]
    Error -->|No| Continue["Continue Link Operation"]
```

**Diagram sources**
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcMessageQueueTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L200)
- [HdlcParameterNegotiationTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameterNegotiationTest.java#L1-L200)
- [FrameRejectReasonTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReasonTest.java#L1-L200)
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)
- [SerialHdlcFramingRoundTripTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/server/SerialHdlcFramingRoundTripTest.java#L1-L200)
- [HdlcDispatcherTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L200)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:120-178](file://docs/PROTOCOL_COMPLIANCE.md#L120-L178)
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcMessageQueueTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L200)
- [HdlcParameterNegotiationTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameterNegotiationTest.java#L1-L200)
- [FrameRejectReasonTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReasonTest.java#L1-L200)
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)
- [SerialHdlcFramingRoundTripTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/server/SerialHdlcFramingRoundTripTest.java#L1-L200)
- [HdlcDispatcherTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L200)

### A-XDR Decoding Robustness and Datatype Validation
This area documents hardened A-XDR decoding and datatype correctness against Blue Book Ed.16 and Green Book Ed.10 rules.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| AxdrLength rejects declared length exceeding remaining stream bytes; EOF at length octet throws IOException | Green Book Ed.10 A-XDR length rules | `AxdrLengthMalformedInputTest#oversizedShortFormLengthIsRejected`; `#oversizedLongFormLengthIsRejected`; `#exactLengthStillDecodes`; `#longFormExactLengthStillDecodes`; `#emptyInputIsRejected`; `MalformedPduMatrixTest#cosemPduDecodeRejectsMalformedInput`; `#cosemPduDecodeFailsWithIOExceptionNotRuntime` |
| CosemDate/Time/DateTime strict length and partial-read tolerance | Blue Book Ed.16 datatypes | `CosemDateTest#decodeRejectsOctetStringTooShort/TooLong`; `#decodeRejectsNullOctetString`; `#decodeRejectsTruncatedStream`; `#decodeHandlesStreamsReturningPartialReads`; `CosemTimeTest#decodeRejects*`; `#decodeByteArrayRoundTrip`; `CosemDateTimeTest#test1`–`#test5`; `#testNotSpecifiedDeviation` |
| DataObject BCD packed conversion and illegal nibble rejection | Blue Book Ed.16 BCD type | `DataObjectBcdTest#bcdToLongDecodesPackedBcd`; `#bcdToLongRejectsIllegalHighNibble`; `#longToBcdEncodesPackedBcd` |
| DataObject unsigned 64-bit BigInteger support | Blue Book Ed.16 double-long-unsigned / long64-unsigned | `DataObjectBigIntegerTest#roundTripAtMaxUnsigned64`; `#factoryRejectsValueAboveMaxUnsigned64` |

```mermaid
flowchart TD
    Start(["A-XDR Stream"]) --> ReadLength["Read Declared Length"]
    ReadLength --> BoundsCheck{"Declared Length ≤ Remaining Bytes?"}
    BoundsCheck -->|No| Reject["Throw IOException"]
    BoundsCheck -->|Yes| Decode["Decode Element"]
    Decode --> Validate["Validate Type Constraints"]
    Validate --> Valid{"Valid?"}
    Valid -->|Yes| Return["Return Decoded Value"]
    Valid -->|No| Reject
```

**Diagram sources**
- [AxdrLengthMalformedInputTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLengthMalformedInputTest.java#L1-L200)
- [MalformedPduMatrixTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L1-L200)
- [CosemDateTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java#L1-L200)
- [CosemTimeTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/CosemTimeTest.java#L1-L200)
- [CosemDateTimeTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java#L1-L200)
- [DataObjectBcdTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/DataObjectBcdTest.java#L1-L200)
- [DataObjectBigIntegerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/DataObjectBigIntegerTest.java#L1-L200)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:130-178](file://docs/PROTOCOL_COMPLIANCE.md#L130-L178)
- [AxdrLengthMalformedInputTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLengthMalformedInputTest.java#L1-L200)
- [MalformedPduMatrixTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L1-L200)
- [CosemDateTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTest.java#L1-L200)
- [CosemTimeTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/CosemTimeTest.java#L1-L200)
- [CosemDateTimeTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/CosemDateTimeTest.java#L1-L200)
- [DataObjectBcdTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/DataObjectBcdTest.java#L1-L200)
- [DataObjectBigIntegerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/datatypes/DataObjectBigIntegerTest.java#L1-L200)

### Transport Servers and Pre-existing Fixes
This area documents UDP/serial transport servers and pre-M1 fixes that are regression-locked by tests.

| Implementation Point | Specification Reference | Test References |
|---|---|---|
| UDP wrapper server with independent client contexts | Green Book Ed.10 wrapper over UDP transport model | `UdpServerTest#getOverUdp`; `#twoClientsGetIndependentContexts`; `#sequentialConnectionsAreServed`; `UdpLayerTest#test_send_receive_data`; `#test_send_receive_data_fragments`; `#test_send_receive_max_msg`; `#test_timeout1`; `#test_timeout2` |
| Serial HDLC server over jRxTx | Green Book Ed.10, 8.4 | `SerialHdlcFramingRoundTripTest#snrmAndUAroundTripThroughStream`; `#informationFramesRoundTripThroughStream`; `#segmentedInformationFrameRoundTrip`; `#receiveReadyFrameRoundTrip` |
| Wrapper server session | Green Book Ed.10 wrapper profile | `ServerWrapperLayerTest#testNextMessage`; `#testSendMessage`; `ServerSessionLayerFactoriesTest#testHdlc`; `#testWrapper`; `ServerTcpLayerTest#testMaxPermits` |
| DataConverter DATE_TIME/DATE/TIME tag correction and Clock Set acceptance | Blue Book Ed.16 date/time tags | `DataConverterTest` date/time round-trip and tag assertions |
| ConformanceSetting Table 77 bit alignment and decoder mask | Green Book Ed.10, 9.4.6.1 Table 77; ASN.1 Conformance p.319/320 | `ConformanceBitMatrixTest`; `NewApduGoldenBytesTest#conformanceBitsCoverTheNewTable77Entries`; `LnConformanceSettingTest#test1`; `#testSymmetry` |
| SN per-item read/write results and information-report delivery | IEC 62056-53 | `ClientServerSnTest#snReadReturnsPerItemResults`; `#snWriteErrorsAreAnsweredPerItem`; `#snInformationReportIsDelivered` |

```mermaid
graph TB
    Udp["UDP Server"] --> ClientA["Client A Context"]
    Udp --> ClientB["Client B Context"]
    Serial["Serial Server"] --> Hdlc["HDLC Framing"]
    Wrapper["Wrapper Server"] --> Session["Session Layer"]
    Tests["Unit + Integration Tests"] --> Udp
    Tests --> Serial
    Tests --> Wrapper
```

**Diagram sources**
- [UdpServerTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java#L1-L200)
- [UdpLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L1-L200)
- [SerialHdlcFramingRoundTripTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/server/SerialHdlcFramingRoundTripTest.java#L1-L200)
- [PROTOCOL_COMPLIANCE.md:140-178](file://docs/PROTOCOL_COMPLIANCE.md#L140-L178)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:140-178](file://docs/PROTOCOL_COMPLIANCE.md#L140-L178)
- [UdpServerTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java#L1-L200)
- [UdpLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L1-L200)
- [SerialHdlcFramingRoundTripTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/server/SerialHdlcFramingRoundTripTest.java#L1-L200)

## Dependency Analysis
The compliance matrix connects test artifacts to implementation artifacts through three dependency directions:

```mermaid
graph LR
    Spec["Green Book Ed.10 / Blue Book Ed.16"] --> Impl["Protocol Implementation"]
    Impl --> Tests["Unit + Integration Tests"]
    Tests --> Matrix["Protocol Compliance Matrix"]
    Matrix --> Audit["Downstream Audits and Verification"]
```

**Diagram sources**
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)
- [README.md:1-173](file://README.md#L1-L173)

**Section sources**
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)
- [README.md:1-173](file://README.md#L1-L173)

## Performance Considerations
The compliance matrix does not prescribe performance targets, but several implementation points have clear performance implications:

- **Constant-time comparisons** reduce side-channel risk without significant overhead relative to cryptographic operations.
- **GBT window 1 streaming** avoids allocating full large payloads in memory and reduces application-layer awareness of fragmentation.
- **A-XDR length bounds checking** prevents denial-of-service through oversized declarations, trading a small upfront check for strong resilience.
- **Frame counter replay guard** uses incremental comparison with wraparound handling, keeping per-frame cost low while enforcing monotonicity per direction.
- **HDLC window pipeline** allows multiple frames in flight, improving throughput on higher-latency links while bounded by negotiated window size.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
When diagnosing protocol compliance issues, follow the same directionality used by the compliance matrix:

1. **Start from the specification clause**: Identify whether the issue belongs to HLS, security suite, block transfer, notifications, interface class metadata, Security Setup, HDLC, A-XDR, or transport server.
2. **Locate the implementation point**: Use the corresponding row in the compliance matrix to find the relevant class, method, or configuration.
3. **Run the listed tests**:
   - Unit tests for algorithmic or encoding correctness.
   - Server-side tests for built-in behavior and ACL logic.
   - Integration tests for end-to-end association, security, and data flows.
4. **Cross-check wire format**: For association and Get/Set flows, use the tshark/Wireshark verification workflow documented in the compliance matrix notes.
5. **Interoperability fallback**: If the issue involves a remote DLMS device, validate with the Gurux interop test path described in the compliance matrix notes.

Common failure categories:

| Symptom | Likely Area | Recommended First Test |
|---|---|---|
| Association fails after enabling ECDSA HLS | HLS mechanism 7 or AARQ acceptance | `ClientServerLnTest#hlsEcdsaAuthentication` |
| Encrypted data does not decode | Security suite, dedicated key, or general protection | `GeneralCipheringRoundTripTest`; `DedicatedKeySelectionTest` |
| Large response stalls or truncates | GBT or SN block transfer | `ClientServerLnTest#oversizedDataNotificationIsStreamedWithGeneralBlockTransfer`; `ClientServerSnTest#snLargeWriteIsStreamedAndReassembled` |
| Unexpected notification delivery | Data/event notification routing | `ClientServerLnTest#dataNotificationIsDeliveredToClient`; `#eventNotificationIsDeliveredToClient` |
| Interface class appears unknown or wrong version | Metadata registration or version upgrade | `MetadataBatch1Test`; `MetadataBatch2Test`; `VersionedAttributesTest` |
| Certificate import or key agreement fails | Security Setup IC 64 v1 | `SecuritySetupTest` |
| HDLC link drops or ACKs frames incorrectly | HDLC sequence, timer, window, or framing | `HdlcLayerTest`; `HdlcMessageQueueTest`; `SerialHdlcFramingRoundTripTest` |
| Malformed input causes crash | A-XDR decoding robustness | `AxdrLengthMalformedInputTest`; `MalformedPduMatrixTest` |

**Section sources**
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)

## Conclusion
The M0–M6 jDLMS implementation is traced across 16 major compliance areas, from high-level security and encryption through HDLC framing and A-XDR robustness to built-in COSEM behavior classes and transport servers. Each implementation point is anchored to Green Book Ed.10, Blue Book Ed.16, or selected RFC clauses, and each anchor is backed by one or more unit, server-side, or integration tests.

The canonical record remains `docs/PROTOCOL_COMPLIANCE.md`; this document serves as a structured, layered view intended for auditors, maintainers, and downstream users who need to locate an implementation point, understand its specification basis, and run the correct test set.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Appendix A: Traceability Index by Specification Family

| Specification Family | Covered Areas | Primary Test Anchors |
|---|---|---|
| Green Book Ed.10 | HLS mechanisms, security suite, dedicated keys, general protection, replay guard, GBT, data/event notification, HDLC, A-XDR, transport model | `HlsProcessorSha256Test`; `HlsProcessorEcdsaTest`; `DedicatedKeySelectionTest`; `FrameCounterReplayGuardTest`; `GeneralCipheringRoundTripTest`; `ClientServerLnTest`; `HdlcLayerTest`; `AxdrLengthMalformedInputTest`; `UdpServerTest` |
| Blue Book Ed.16 | Interface class metadata, Security Setup IC 64 v1, Credit/Account/ProfileGeneric, CompactData/DataProtection/Limiter/ParameterMonitor/MbusClient v2/LoRaWAN, per-client ACL | `MetadataBatch1Test`; `MetadataBatch2Test`; `VersionedAttributesTest`; `SecuritySetupTest`; `CreditTest`; `AccountTest`; `LogicalDeviceTest`; `AttributeAccessorTest` |
| RFCs | X25519, ECDH, ECDSA, AES key wrap | `EcSuiteTest`; `SecurityUtilsTest` |
| IEC 62056-53 | SN block transfer, per-item results, information-report delivery | `ClientServerSnTest` |

**Section sources**
- [PROTOCOL_COMPLIANCE.md:1-178](file://docs/PROTOCOL_COMPLIANCE.md#L1-L178)

### Appendix B: External Verification Paths
Two independent external verification paths supplement the internal test matrix:

1. **tshark/Wireshark line-byte verification**: Packet captures produced by `SessionCaptureDumpTest` are converted to pcap and decoded by Wireshark/tshark to verify AARQ/AARE, Get-Request/Response-Normal, and OBIS fields.
2. **Gurux interoperability**: `GuruxInteropTest` connects a Gurux DLMS client to the jDLMS server over TCP wrapper and reads a class-1 logical device name object.

**Section sources**
- [PROTOCOL_COMPLIANCE.md:160-178](file://docs/PROTOCOL_COMPLIANCE.md#L160-L178)
- [SessionCaptureDumpTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L1-L200)
- [GuruxInteropTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L1-L200)