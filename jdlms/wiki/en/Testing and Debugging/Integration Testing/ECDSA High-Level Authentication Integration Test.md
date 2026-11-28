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
<div class="wiki-nav"><a href="../../../index.html">jDLMS Wiki</a> · <a href="../../../zh/">中文</a> · <a href="../../../en/">English</a> · <a href="../../../../index.html">← 返回文档站首页 / Back to jDLMS docs</a></div>

# ECDSA High-Level Authentication Integration Test

<cite>
**Referenced Files in This Document**
- [ClientServerLnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java)
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
- [HlsSecretProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java)
- [HlsProcessorEcdsa.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java)
- [EcSuite.java](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java)
- [HlsProcessorEcdsaTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java)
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
This document explains the integration test `ClientServerLnTest.hlsEcdsaAuthentication` and its failure variant `hlsEcdsaAuthenticationFailsOnWrongClientKey`. The tests add end-to-end coverage for DLMS high-level authentication mechanism 7 (ECDSA), as defined in Green Book Edition 10, Table 42. Instead of relying on shared passwords or symmetric digests, this mechanism uses asymmetric EC keys: each side signs its pass with its own private key and verifies the peer’s pass with the peer’s public key.

The test establishes a TCP-based DLMS client-server association and exercises a TLS-style four-pass handshake over the transport layer. Passes 1 and 2 exchange challenges; passes 3 and 4 carry ECDSA signatures. A successful run proves mutual authentication with matching keys. The second test deliberately configures the client with an unknown private key so that pass 3 verification fails, ensuring the server rejects mismatched keys.

## Project Structure
The relevant code spans three layers:

- **Integration test**: builds a real `DlmsServer`, configures a `LogicalDevice` with an ECDSA security suite, and connects a `TcpConnectionBuilder` client.
- **Public API surface**: `AuthenticationMechanism.HLS7_ECDSA` identifies the mechanism, while `SecuritySuite` carries EC private and peer public keys.
- **Internal security implementation**: `HlsProcessorEcdsa` implements the ECDSA pass computation and verification, delegating signature primitives to `EcSuite`.

```mermaid
graph TB
    IT["Integration Test<br/>ClientServerLnTest"] --> SM["Server Logical Device<br/>with SecuritySuite"]
    IT --> TC["TCP Connection Builder<br/>Client"]
    SM --> AM["AuthenticationMechanism.HLS7_ECDSA"]
    SM --> SS["SecuritySuite<br/>EC private + peer public"]
    SS --> HPE["HlsProcessorEcdsa"]
    HPE --> ES["EcSuite<br/>ECDSA sign/verify"]
```

**Diagram sources**
- [ClientServerLnTest.java:247-314](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L247-L314)
- [AuthenticationMechanism.java:35-80](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L35-L80)
- [HlsProcessorEcdsa.java:40-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L40-L93)
- [EcSuite.java:42-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L42-L154)

**Section sources**
- [ClientServerLnTest.java:247-314](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L247-L314)
- [AuthenticationMechanism.java:35-80](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L35-L80)

## Core Components
- `AuthenticationMechanism.HLS7_ECDSA`: Enumerates mechanism ID 7 and marks it as an HLS mechanism. Its Javadoc states that mechanism 7 requires EC keys and corresponds to Green Book Ed.10 Table 42.
- `HlsSecretProcessor`: Defines the generic HLS interface, including a default `process` method for digest-based mechanisms and a new `verify` method whose default throws `UnsupportedOperationException`. ECDSA overrides both behaviors.
- `HlsProcessorEcdsa`: Implements ECDSA-specific HLS behavior. It constructs the signed message from signer title, verifier title, verifier challenge, and signer challenge, then delegates signing to `EcSuite.sign` and verification to `EcSuite.verify`.
- `EcSuite`: Provides JDK-backed EC key generation, ECDH key agreement, and ECDSA signing/verification. It selects SHA-256 with ECDSA for P-256 (suite 1) and SHA-384 with ECDSA for P-384 (suite 2).
- `ClientServerLnTest`: Contains the two ECDSA-focused integration tests.

**Section sources**
- [AuthenticationMechanism.java:35-80](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L35-L80)
- [HlsSecretProcessor.java:31-120](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L31-L120)
- [HlsProcessorEcdsa.java:40-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L40-L93)
- [EcSuite.java:42-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L42-L154)

## Architecture Overview
The ECDSA handshake is a four-pass protocol running over TCP. Each side generates a challenge, exchanges them, and then signs a message containing both system titles and both challenges. Unlike symmetric mechanisms where the receiver can recompute a digest and compare bytes, ECDSA produces randomized signatures, so the verifier must call the explicit verification routine with the correct public key.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Server as "Server"
    participant ClientSec as "Client Security Suite"
    participant ServerSec as "Server Security Suite"

    Client->>Server: "AARQ with mechanism 7"
    Server-->>Client: "AARE with accepted mechanism"
    Client->>ClientSec: "Generate pass 3 using own private key"
    Client->>Server: "Pass 3 signature"
    Server->>ServerSec: "Verify pass 3 with client public key"
    alt Keys match
        Server-->>Client: "Accept pass 3"
        Server->>ServerSec: "Generate pass 4 using own private key"
        Server->>Client: "Pass 4 signature"
        Client->>ClientSec: "Verify pass 4 with server public key"
        Client-->>Server: "Association established"
    else Mismatched keys
        Server-->>Client: "Reject association"
    end
```

**Diagram sources**
- [ClientServerLnTest.java:247-314](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L247-L314)
- [ClientServerLnTest.java:316-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L316-L340)
- [HlsProcessorEcdsa.java:60-86](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L60-L86)

## Detailed Component Analysis

### Integration Tests
`ClientServerLnTest.hlsEcdsaAuthentication` performs these steps:

1. Generates two independent EC key pairs on curve P-256 using `EcSuite.newKeyPair`.
2. Configures the server with `AuthenticationMechanism.HLS7_ECDSA`, the server’s private key, and the client’s public key.
3. Creates a `LogicalDevice`, registers it on a TCP `DlmsServer`, and adds a restriction allowing client ID 16 to use the ECDSA security suite.
4. Configures the client with `HLS7_ECDSA`, the client’s private key, and the server’s public key.
5. Establishes a connection and reads a test attribute, exercising the full handshake.

`hlsEcdsaAuthenticationFailsOnWrongClientKey` repeats the setup but gives the client a third, unrelated key pair. Because the server expects the pass to be signed by the client’s expected public key, pass 3 verification fails and the test asserts that construction/connecting raises an exception.

```mermaid
flowchart TD
    Start(["Start test"]) --> GenerateKeys["Generate server and client EC key pairs"]
    GenerateKeys --> ConfigureServer["Configure server SecuritySuite<br/>mechanism 7, server private, client public"]
    ConfigureServer --> BuildServer["Build DlmsServer and register LogicalDevice"]
    BuildServer --> ConfigureClient["Configure client SecuritySuite<br/>mechanism 7, client private, server public"]
    ConfigureClient --> Connect["Build TcpConnectionBuilder and connect"]
    Connect --> Handshake["Four-pass HL authentication handshake"]
    Handshake --> VerifyPass3{"Pass 3 verifies?"}
    VerifyPass3 -->|Yes| ReadAttribute["Read test attribute"]
    ReadAttribute --> Success(["Association succeeds"])
    VerifyPass3 -->|No| Reject["Reject association"]
```

**Diagram sources**
- [ClientServerLnTest.java:247-314](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L247-L314)
- [ClientServerLnTest.java:316-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L316-L340)

**Section sources**
- [ClientServerLnTest.java:247-314](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L247-L314)
- [ClientServerLnTest.java:316-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L316-L340)

### ECDSA HLS Processor
`HlsProcessorEcdsa` implements `HlsSecretProcessor` for mechanism 7. Its responsibilities are:

- Store the local private key and the remote public key.
- Throw `UnsupportedOperationException` for the legacy four-argument `process` method because mechanism 7 requires both system titles and both challenges.
- Compute a pass by signing the concatenation of signer title, verifier title, verifier challenge, and signer challenge.
- Verify a received pass by constructing the same message and calling `EcSuite.verify` with the peer’s public key.

```mermaid
classDiagram
    class HlsSecretProcessor {
        <<interface>>
        +process(challenge, securitySuite, systemTitle, frameCounter) byte[]
        +process(challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) byte[]
        +verify(receivedPass, challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) boolean
    }

    class HlsProcessorEcdsa {
        -PrivateKey ownPrivateKey
        -PublicKey peerPublicKey
        +process(challenge, securitySuite, systemTitle, frameCounter) byte[]
        +process(challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) byte[]
        +verify(receivedPass, challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) boolean
        -passMessage(signerTitle, verifierTitle, verifierChallenge, signerChallenge) byte[]
    }

    class EcSuite {
        +newKeyPair(curveName) KeyPair
        +sign(privateKey, data) byte[]
        +verify(publicKey, signatureBytes, data) boolean
    }

    HlsProcessorEcdsa ..|> HlsSecretProcessor : "implements"
    HlsProcessorEcdsa --> EcSuite : "uses"
```

**Diagram sources**
- [HlsSecretProcessor.java:31-120](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L31-L120)
- [HlsProcessorEcdsa.java:40-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L40-L93)
- [EcSuite.java:42-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L42-L154)

**Section sources**
- [HlsSecretProcessor.java:31-120](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L31-L120)
- [HlsProcessorEcdsa.java:40-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L40-L93)

### Pass Message Construction Algorithm
For ECDSA, the pass is not a keyed digest but an ECDSA signature. The signed payload order is intentionally fixed:

1. Signer’s system title.
2. Verifier’s system title.
3. Verifier’s challenge.
4. Signer’s challenge.

This ordering ensures that swapping titles changes the signed message and causes verification to fail.

```mermaid
flowchart TD
    Enter(["Enter process or verify"]) --> Gather["Gather signer title,<br/>verifier title,<br/>verifier challenge,<br/>signer challenge"]
    Gather --> Concat["Concatenate in fixed order"]
    Concat --> Crypto{"Operation"}
    Crypto -->|Sign| Sign["ECDSA sign with own private key"]
    Crypto -->|Verify| Verify["ECDSA verify with peer public key"]
    Sign --> Exit(["Return pass"])
    Verify --> Result(["Return true or false"])
```

**Diagram sources**
- [HlsProcessorEcdsa.java:60-86](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L60-L86)

**Section sources**
- [HlsProcessorEcdsa.java:60-86](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L60-L86)

### Unit-Level Verification Coverage
`HlsProcessorEcdsaTest` validates the processor contract independently of the network stack:

- Pass 3 generated by the client verifies on the server.
- Pass 4 generated by the server verifies on the client.
- Verification fails when the wrong public key is used.
- Verification fails when the system titles are swapped.
- Building a `SecuritySuite` with `HLS7_ECDSA` without EC keys throws `IllegalArgumentException`.
- Calling the legacy four-argument `process` method throws `UnsupportedOperationException`.

These unit checks complement the integration test by isolating cryptographic correctness from TCP and association-layer behavior.

**Section sources**
- [HlsProcessorEcdsaTest.java:1-143](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java#L1-L143)

## Dependency Analysis
The ECDSA feature has a clear dependency chain from the test up to platform cryptography:

```mermaid
graph LR
    Test["ClientServerLnTest<br/>integration test"] --> AM["AuthenticationMechanism<br/>HLS7_ECDSA"]
    Test --> SS["SecuritySuite<br/>EC keys"]
    SS --> HPE["HlsProcessorEcdsa"]
    HPE --> ES["EcSuite"]
    ES --> JDK["JDK EC/ECDH/ECDSA provider"]
```

- The integration test depends on the public API types `AuthenticationMechanism` and `SecuritySuite`.
- `HlsProcessorEcdsa` depends on `HlsSecretProcessor` for the common HLS contract.
- `HlsProcessorEcdsa` delegates cryptographic operations to `EcSuite`.
- `EcSuite` depends on the JDK’s JCE provider for EC curves, key generation, and signature algorithms.

Potential coupling concerns:

- The test couples server and client configuration closely: the server must know the client’s public key and vice versa.
- `HlsProcessorEcdsa`’s legacy four-argument `process` path is explicitly rejected, which reduces accidental misuse but makes the six-argument flow mandatory.
- Curve selection is externalized through `EcSuite.CURVE_P256` and `CURVE_P384`; changing curves requires coordinated key material across client and server.

**Diagram sources**
- [ClientServerLnTest.java:247-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L247-L340)
- [AuthenticationMechanism.java:35-80](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L35-L80)
- [HlsProcessorEcdsa.java:40-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L40-L93)
- [EcSuite.java:42-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L42-L154)

**Section sources**
- [AuthenticationMechanism.java:35-80](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L35-L80)
- [HlsProcessorEcdsa.java:40-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L40-L93)
- [EcSuite.java:42-154](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L42-L154)

## Performance Considerations
- ECDSA signing and verification are more expensive than symmetric HMAC-like computations used by other HLS mechanisms such as GMAC or SHA-based schemes.
- The integration test disables encryption (`EncryptionMechanism.NONE`) to keep the handshake focused on authentication. In production deployments, pairing ECDSA authentication with ciphering will add additional cryptographic work after association establishment.
- Key generation occurs at test startup. For long-lived services, reuse of stable EC key material may be preferable to generating fresh keys per connection.
- The signed payload is constructed in memory and does not include the frame counter. This avoids extra serialization cost during the handshake but means the authenticated context is limited to titles and challenges.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues observed or implied by the tests and implementation:

- **Mismatched EC keys cause association failure**: If the client signs pass 3 with a private key not corresponding to the public key registered on the server, the server rejects the association. The failing test asserts that connecting raises an exception.
- **Swapped system titles break verification**: Because the signed message includes both titles in a fixed order, presenting them in the wrong order causes verification to fail. This is validated by the unit test.
- **Missing EC keys in SecuritySuite**: Constructing a `SecuritySuite` with `HLS7_ECDSA` without setting an EC private key and peer public key is rejected. The unit test expects `IllegalArgumentException`.
- **Legacy four-argument process call is unsupported**: `HlsProcessorEcdsa.process` with only one system title throws `UnsupportedOperationException`. Callers must use the six-argument form that supplies both system titles and both challenges.
- **Curve mismatch**: Both sides must use compatible curves. The integration test uses `EcSuite.CURVE_P256` consistently. Using different curves between client and server would prevent successful key agreement and signature verification.

**Section sources**
- [ClientServerLnTest.java:316-340](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L316-L340)
- [HlsProcessorEcdsaTest.java:88-143](file://src/test/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsaTest.java#L88-L143)
- [HlsProcessorEcdsa.java:60-86](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L60-L86)

## Conclusion
`ClientServerLnTest.hlsEcdsaAuthentication` extends jDLMS integration testing beyond existing unit-focused documentation by exercising DLMS high-level authentication mechanism 7 over a live TCP association. It validates mutual authentication with ECDSA signatures, confirms that matching keys succeed, and confirms that mismatched keys are rejected at pass 3. The supporting internal components—`AuthenticationMechanism.HLS7_ECDSA`, `HlsProcessorEcdsa`, and `EcSuite`—form a clean separation between public configuration, HLS protocol logic, and platform cryptography. Together with `HlsProcessorEcdsaTest`, they provide both cryptographic unit coverage and end-to-end behavioral assurance for ECDSA-based DLMS authentication.