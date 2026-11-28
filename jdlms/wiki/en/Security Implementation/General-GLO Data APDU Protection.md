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

# General-GLO Data APDU Protection

<cite>
**Referenced Files in This Document**
- [ClientServerLnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [SecuritySuiteImpl.java](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java)
- [AssociationMessenger.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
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

## Introduction
This page documents the general-glo data APDU protection feature for DLMS over M-Bus and TCP associations. It enables protecting established data APDUs with the general-glo ciphering wrapper (Green Book Ed.10, tag 219) independently from the association establishment messages. It is distinct from flat service-specific GLO ciphering and from dedicated-key ciphering.

Key properties:
- Clients opt into general protection by setting `SecuritySuite.generalProtection` through the builder and calling `setGeneralProtection(true)`.
- Servers select the general-glo path when the connection’s security suite reports `isGeneralProtection()`, there is no ACSE APDU attached to the message, and a client system title is known.
- The integration test exercises HLS5 GMAC authentication plus AES-GCM-128 encryption end-to-end and verifies that AARQ/AARE remain on the flat GLO path while all subsequent data APDUs use tag 219.

## Project Structure
The implementation spans four main areas:

| Area | Responsibility |
|---|---|
| Security configuration | Declares the `generalProtection` flag and exposes it via the builder and runtime API. |
| Server-side encode pipeline | Decides whether to wrap an APDU in general-glo or fall back to flat GLO/DED ciphering. |
| Client/server APDU processing | Encrypts/decrypts either flat GLO envelopes or general-ciphering wrappers. |
| Integration test | Exercises HLS5 + AES-GCM-128 general-glo protection and asserts wire format. |

```mermaid
graph TB
    ClientBuilder["Client SecuritySuite builder<br/>setGeneralProtection(true)"] --> Connection["DLMS connection"]
    ServerDevice["Server LogicalDevice restriction<br/>with SecuritySuite"] --> Association["Association exchange"]
    Association -->|"AARQ/AARE"| FlatGlo["Flat GLO ciphering<br/>association-level"]
    Association --> DataFlow["Established data APDUs"]
    DataFlow --> ServerEncode["AssociationMessenger.encode()<br/>useGeneralGloCiphering()"]
    ServerEncode --> Wrapper["Tag 219 wrapper<br/>General_Glo_Ciphering"]
    Wrapper --> Wire["Transport frame"]
    Wire --> Decode["APdu.decode()<br/>wrapper detection"]
    Decode --> Unwrap["Extract originator system title<br/>and ciphered content"]
```

**Diagram sources**
- [SecuritySuite.java:200-370](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L200-L370)
- [AssociationMessenger.java:140-228](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L140-L228)
- [APdu.java:200-504](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L504)

**Section sources**
- [SecuritySuite.java:200-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L200-L578)
- [AssociationMessenger.java:140-228](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L140-L228)
- [APdu.java:200-504](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L504)
- [ClientServerLnTest.java:230-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L230-L340)

## Core Components
- `SecuritySuite` declares the `generalProtection` field and exposes it through `isGeneralProtection()` and `SecuritySuiteBuilder.setGeneralProtection(boolean)`. Its builder also copies this flag when constructing a new suite from an existing one.
- `SecuritySuiteImpl.updateGeneralProtection(boolean)` applies the post-construction update, following the same pattern as EC key updates.
- `AssociationMessenger.useGeneralGloCiphering(APdu)` is the server-side gate: it returns true only when the connection’s security suite requests general protection, the current APDU is not an ACSE message, and the client system title has been resolved.
- `APdu.encodeGeneralCiphering(...)` implements the tag 219/220 wrapper encoding, while the decode path detects tags 219, 220, and 221 and extracts the originator system title and ciphered content.

These components together implement Green Book Ed.10 clause 9.2.7.2.4.7: the inner xDLMS APDU is encrypted like normal GLO/DED, but the outer structure carries separate originator/recipient system titles rather than relying solely on the flat envelope.

**Section sources**
- [SecuritySuite.java:36-70](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L36-L70)
- [SecuritySuite.java:118-140](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L118-L140)
- [SecuritySuite.java:300-370](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L300-L370)
- [SecuritySuite.java:430-460](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L430-L460)
- [SecuritySuiteImpl.java:40-69](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L40-L69)
- [AssociationMessenger.java:170-210](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L170-L210)
- [APdu.java:200-260](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L260)
- [APdu.java:320-430](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L320-L430)

## Architecture Overview
The feature operates at two layers:

1. **Configuration layer**: `SecuritySuite` stores whether general protection is requested. This is independent of the authentication mechanism and encryption mechanism; HLS5 + AES-GCM-128 is just one supported combination.
2. **Pipeline layer**: During send, `AssociationMessenger` chooses between flat GLO and general-glo wrapping. During receive, `APdu.decode` detects the wrapper tag and unpacks it before further COSEM processing.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Server as "Server"
    participant Assoc as "AssociationMessenger"
    participant Apdu as "APdu"
    participant Crypto as "GcmModule"

    Client->>Server: "AARQ with flat GLO initiate request"
    Server-->>Client: "AARE with flat GLO initiate response"
    Note over Client,Server: "Association establishment uses service-specific GLO ciphering"

    Client->>Assoc: "encode(data APDU)"
    Assoc->>Assoc: "useGeneralGloCiphering()"
    Assoc->>Apdu: "encodeGeneralCiphering(tag=219)"
    Apdu->>Crypto: "encrypt inner APDU"
    Apdu-->>Assoc: "wrapped frame"
    Assoc-->>Client: "transport frame with tag 219"

    Client->>Server: "data APDU wrapped in tag 219"
    Server->>Apdu: "decode(bytes)"
    Apdu->>Apdu: "detect general ciphering tag"
    Apdu->>Crypto: "decrypt using originator system title"
    Apdu-->>Server: "unwrapped data APDU"
```

**Diagram sources**
- [AssociationMessenger.java:140-210](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L140-L210)
- [APdu.java:200-260](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L260)
- [APdu.java:320-430](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L320-L430)

## Detailed Component Analysis

### Security Suite Configuration
The general-protection flag is part of the immutable-looking security configuration, but it is updated after construction using the same post-construction-update pattern used for EC keys.

| Element | Purpose |
|---|---|
| `SecuritySuite.generalProtection` | Stores whether general-glo/general-ded wrappers should be used for data APDUs. |
| `SecuritySuite.isGeneralProtection()` | Public read-only access for the encode pipeline. |
| `SecuritySuiteBuilder.setGeneralProtection(boolean)` | Builder method to request general protection. |
| `SecuritySuiteImpl.updateGeneralProtection(boolean)` | Applies the builder value after `build()`. |
| `SecuritySuite.newSecuritySuiteFrom(SecuritySuite)` | Copies the flag when cloning a suite for per-connection use. |

Important validation behavior:
- Setting general protection does not itself validate keys.
- Key length and mechanism requirements are validated in the builder’s `validateFields()`, which already handles HLS5, LOW, HLS7, and NONE cases.
- The flag is copied into every cloned suite so that server-side per-connection suites retain the client’s request.

```mermaid
classDiagram
    class SecuritySuite {
        +byte[] globalUnicastEncryptionKey
        +byte[] authenticationKey
        +byte[] password
        +byte[] dedicatedKey
        +PrivateKey ecPrivateKey
        +PublicKey ecPeerPublicKey
        +boolean generalProtection
        +isGeneralProtection() boolean
        +getGlobalUnicastEncryptionKey() byte[]
        +getAuthenticationKey() byte[]
        +getPassword() byte[]
        +getDedicatedKey() byte[]
        +getEcPrivateKey() PrivateKey
        +getEcPeerPublicKey() PublicKey
        +getEncryptionMechanism() EncryptionMechanism
        +getAuthenticationMechanism() AuthenticationMechanism
        +getSecurityPolicy() SecurityPolicy
    }

    class SecuritySuiteBuilder {
        -boolean generalProtection
        +setGeneralProtection(generalProtection) SecuritySuiteBuilder
        +build() SecuritySuite
    }

    class SecuritySuiteImpl {
        +updateGeneralProtection(generalProtection) void
        +updateEcKeys(privateKey, peerPublicKey) void
    }

    SecuritySuite <|-- SecuritySuiteImpl
    SecuritySuiteBuilder --> SecuritySuite : "builds"
    SecuritySuiteBuilder --> SecuritySuiteImpl : "creates"
```

**Diagram sources**
- [SecuritySuite.java:36-70](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L36-L70)
- [SecuritySuite.java:300-370](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L300-L370)
- [SecuritySuite.java:430-460](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L430-L460)
- [SecuritySuiteImpl.java:1-69](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L69)

**Section sources**
- [SecuritySuite.java:36-70](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L36-L70)
- [SecuritySuite.java:118-140](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L118-L140)
- [SecuritySuite.java:300-370](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L300-L370)
- [SecuritySuite.java:430-460](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L430-L460)
- [SecuritySuiteImpl.java:40-69](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L40-L69)

### Server-Side Encode Decision
On the server side, `AssociationMessenger` decides whether to apply the general-glo wrapper.

Decision rules:
- Encryption must be enabled (`securitySuite.getEncryptionMechanism() != EncryptionMechanism.NONE`).
- The APDU must not be an ACSE message (`aPdu.getAcseAPdu() == null`).
- The client system title must be known (`connectionData.clientSystemTitle != null`).
- The connection’s security suite must report `isGeneralProtection() == true`.

If those conditions hold, the encoder calls `APdu.encodeGeneralCiphering(...)` with wrapper tag 219. Otherwise, it falls back to the standard `APdu.encode(...)` path for flat GLO/DED ciphering.

```mermaid
flowchart TD
    Start(["encode(APdu)"]) --> CheckEnc["encryptionMechanism != NONE?"]
    CheckEnc -->|No| PlainEncode["encode(buffer, null)"]
    CheckEnc -->|Yes| EnsureSuite["copy connection security suite"]
    EnsureSuite --> UseCheck["useGeneralGloCiphering(APdu)?"]
    UseCheck -->|Yes| GeneralWrap["encodeGeneralCiphering(tag=219)"]
    UseCheck -->|No| FlatPath["encode(buffer, frameCounter, systemTitle, securitySuite, null)"]
    GeneralWrap --> Return(["return encoded bytes"])
    FlatPath --> Return
    PlainEncode --> Return
```

**Diagram sources**
- [AssociationMessenger.java:140-210](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L140-L210)

**Section sources**
- [AssociationMessenger.java:140-210](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L140-L210)

### Client-Side Behavior
The client side does not need special encode logic beyond enabling `setGeneralProtection(true)` in its `SecuritySuite`. Once both sides have the same suite and the server can resolve the client system title, the server will automatically select the general-glo path for data APDUs.

In the integration test:
- Both client and server build a suite with HLS5 GMAC authentication, AES-GCM-128 encryption, and `setGeneralProtection(true)`.
- The client sets a random system title through the connection builder.
- After association, every captured client and server data frame has the tag 219 byte, while the first AARQ and AARE frames keep their ACSE tags.

**Section sources**
- [ClientServerLnTest.java:230-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L230-L340)

### APDU Wrapper Encoding and Decoding
`APdu` handles the actual cryptographic framing.

Encoding path:
1. Encode the inner COSEM APDU.
2. Compute the inner GLO/DED tag offset (`origTag < 25` adds 32; otherwise adds 8).
3. Encrypt the inner APDU through `GcmModule.processPlain(...)`.
4. Strip the inner tag and length from the ciphered APDU.
5. Build a `General_Glo_Ciphering` or `General_Ded_Ciphering` wrapper carrying the originator system title and the stripped ciphered content.
6. Encode the wrapper as the final COSEM PDU.

Decoding path:
1. Detect whether the incoming tag is 219, 220, or 221.
2. Decode the wrapper COSEM PDU.
3. Extract the originator system title and the ciphered content.
4. Decrypt using the originator system title as the IV input and the configured security suite.
5. Re-decode the plaintext COSEM APDU.

```mermaid
flowchart TD
    EncStart(["encodeGeneralCiphering"]) --> InnerEncode["encodeCosemPdu()"]
    InnerEncode --> InnerTag["compute inner GLO/DED tag"]
    InnerTag --> Encrypt["GcmModule.processPlain()"]
    Encrypt --> Strip["stripTagAndLength()"]
    Strip --> BuildWrapper["build General_Glo_Ciphering / General_Ded_Ciphering"]
    BuildWrapper --> WrapperEncode["COSEMpdu.encode()"]
    WrapperEncode --> EncEnd(["return wrapper bytes"])

    DecStart(["decode(bytes)"]) --> TagCheck{"tag == 219/220/221?"}
    TagCheck -->|No| FlatDecrypt["flat GLO/DED decrypt"]
    TagCheck -->|Yes| DecodeWrapper["decode COSEMpdu wrapper"]
    DecodeWrapper --> Extract["extract originatorSystemTitle + cipheredContent"]
    Extract --> DecryptWrapper["GcmModule.decrypt(originatorSystemTitle)"]
    DecryptWrapper --> ReDecode["decode plaintext COSEMpdu"]
    FlatDecrypt --> Done(["return APdu"])
    ReDecode --> Done
```

**Diagram sources**
- [APdu.java:200-260](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L260)
- [APdu.java:320-430](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L320-L430)

**Section sources**
- [APdu.java:200-260](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L260)
- [APdu.java:320-430](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L320-L430)

### Integration Test Coverage
The integration test `generalGloCipheredGetRequest` validates:
- AARQ is an ACSE APDU with tag `0x60`.
- AARE is an ACSE APDU with tag `0x61`.
- All subsequent client and server data frames use tag `0xDB`, which corresponds to general-glo ciphering.
- The test uses HLS5 GMAC authentication and AES-GCM-128 encryption end-to-end.

It also captures raw frames through `RawMessageListener` so assertions can inspect the transport-level bytes before higher-level parsing hides the tag information.

**Section sources**
- [ClientServerLnTest.java:230-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L230-L340)

## Dependency Analysis
The general-glo feature depends on several existing mechanisms:

| Dependency | Role |
|---|---|
| `SecuritySuite` | Carries the negotiated general-protection request. |
| `SecuritySuiteImpl` | Exposes the post-construction update path for flags and keys. |
| `AssociationMessenger` | Central server-side encode decision point. |
| `APdu` | Performs encryption, wrapper construction, and wrapper decoding. |
| `GcmModule` | Performs AES-GCM encryption/decryption and frame counter handling. |
| Integration test | Verifies end-to-end behavior including association and data APDUs. |

```mermaid
graph LR
    SecuritySuite --> SecuritySuiteImpl
    SecuritySuiteImpl --> AssociationMessenger
    SecuritySuite --> AssociationMessenger
    AssociationMessenger --> APdu
    APdu --> GcmModule
    ClientServerLnTest --> SecuritySuite
    ClientServerLnTest --> AssociationMessenger
    ClientServerLnTest --> APdu
```

**Diagram sources**
- [SecuritySuite.java:430-460](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L430-L460)
- [SecuritySuiteImpl.java:1-69](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L69)
- [AssociationMessenger.java:140-210](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L140-L210)
- [APdu.java:320-430](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L320-L430)
- [ClientServerLnTest.java:230-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L230-L340)

**Section sources**
- [SecuritySuite.java:430-460](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L430-L460)
- [AssociationMessenger.java:140-210](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L140-L210)
- [APdu.java:320-430](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L320-L430)
- [ClientServerLnTest.java:230-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L230-L340)

## Performance Considerations
- General-glo adds one extra ASN.1/A-XDR wrapper around the already encrypted inner APDU. The additional overhead is small compared with the payload, especially for larger DLMS objects.
- The wrapper still reuses the existing GCM module, frame counters, and security suite, so it does not introduce a separate cryptographic primitive.
- For very large APDUs, `AssociationMessenger` may fragment through general-block-transfer. The GBT blocks themselves travel in the clear while carrying the already ciphered payload, so general-glo protection remains inside the block data rather than being applied again to the GBT envelope.
- The server-side encode method is synchronized, so concurrent sends on the same server-side connection object serialize through this lock.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and how to reason about them:

| Symptom | Likely cause | What to check |
|---|---|---|
| Data APDUs still use flat GLO instead of tag 219 | `setGeneralProtection(false)` or missing client system title | Verify `SecuritySuiteBuilder.setGeneralProtection(true)` and that the client called `setSystemTitle(...)`. |
| Server rejects or fails during association | General protection was requested but association-level ciphering is misconfigured | Remember AARQ/AARE keep service-specific flat GLO ciphering; general protection applies to data APDUs. |
| TLS or transport framing confuses tag inspection | Inspecting raw transport bytes without accounting for headers | The integration test accounts for an 8-byte TCP header before the APDU tag. |
| HLS5 authentication fails | Wrong authentication key or mismatched key lengths | HLS5 requires matching-length authentication and encryption keys. |
| AES-GCM decryption fails | Originator/recipient system title mismatch or wrong security suite | Confirm both peers share the same master key and security suite configuration. |

Relevant code locations:
- General-protection selection: `AssociationMessenger.useGeneralGloCiphering`.
- Wrapper detection and unwrapping: `APdu.decode` and `isGeneralCipheringTag`.
- Integration verification: `ClientServerLnTest.generalGloCipheredGetRequest`.

**Section sources**
- [AssociationMessenger.java:170-210](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L170-L210)
- [APdu.java:200-260](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L260)
- [APdu.java:320-430](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L320-L430)
- [ClientServerLnTest.java:230-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L230-L340)

## Conclusion
General-glo data APDU protection extends jDLMS’ security model by adding a negotiable wrapper around established data APDUs. It is orthogonal to the authentication mechanism and encryption mechanism, and it complements rather than replaces flat GLO ciphering. The current implementation:

- Stores the general-protection request in `SecuritySuite`.
- Selects tag 219 on the server when the request is present, no ACSE APDU is involved, and the client system title is known.
- Encrypts the inner APDU with the existing GCM path and wraps it in a general-glo structure.
- Is exercised by an HLS5 GMAC + AES-GCM-128 integration test that asserts correct association and data-frame behavior.

This makes it suitable for deployments that require a uniform general-ciphering wrapper for data APDUs while keeping association establishment on the traditional service-specific GLO path.

[No sources needed since this section summarizes without analyzing specific files]