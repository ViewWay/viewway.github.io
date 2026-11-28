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

# Security Configuration

<cite>
**Referenced Files in This Document**
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [SecuritySuiteImpl.java](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java)
- [SecSuiteAccessor.java](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java)
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [SecurityUtils.java](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java)
- [HlsProcessorGmac.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java)
- [HlsSecretProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
- [CipheringTest.java](file://src/test/java/org/openmuc/jdlms/CipheringTest.java)
- [GmacTest.java](file://src/test/java/org/openmuc/jdlms/GmacTest.java)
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
This document explains how to configure security suites in jDLMS applications. It focuses on the `SecuritySuite` interface-like class, its builder pattern, authentication mechanisms, cryptographic settings, and security policies. It also documents how security context is established during connection setup, how configuration propagates through the protocol stack, and how to select appropriate security levels for different deployment scenarios. Practical examples reference `SampleClient`, tests, and internal security processors.

## Project Structure
The security configuration model is centered around a small set of classes:
- `SecuritySuite` and `SecuritySuite.SecuritySuiteBuilder` define the secure connection profile.
- `AuthenticationMechanism` enumerates supported authentication levels.
- `SecuritySuite.SecurityPolicy` defines whether messages are authenticated, encrypted, both, or unprotected.
- `ConnectionBuilder` and transport-specific builders like `TcpConnectionBuilder` apply security configuration to the connection lifecycle.
- Internal components use `SecSuiteAccessor` to update keys after association.
- `SecurityUtils` provides helper methods for key wrapping, activation, and encryption utilities.

```mermaid
graph TB
    Client["Application Code"] --> Sample["SampleClient"]
    Sample --> Builder["ConnectionBuilder / TcpConnectionBuilder"]
    Builder --> Suite["SecuritySuite"]
    Builder --> Settings["Settings / TcpSettings"]
    Suite --> Auth["AuthenticationMechanism"]
    Suite --> Policy["SecurityPolicy"]
    Suite --> Impl["SecuritySuiteImpl"]
    Impl --> Accessor["SecSuiteAccessor"]
    Internal["Internal Security Stack"] --> Processor["HlsProcessorGmac"]
    Processor --> Suite
    Utils["SecurityUtils"] --> Suite
```

**Diagram sources**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [SecurityUtils.java:1-200](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L200)

**Section sources**
- [SecuritySuite.java:1-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [SecurityUtils.java:1-200](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L200)

## Core Components
- `SecuritySuite`: Holds encryption key, authentication key, password, selected encryption mechanism, authentication mechanism, and security policy. It exposes getters and a static builder.
- `SecuritySuite.SecuritySuiteBuilder`: Configures the suite with validation rules, default policy inference, and immutable result creation via cloning.
- `AuthenticationMechanism`: Enumerates supported authentication modes, including absent, none, low, MD5-based HLS, SHA1-based HLS, SHA256-based HLS, and GMAC-based HLS.
- `SecuritySuite.SecurityPolicy`: Enumerates message protection policies: nothing, authenticated, encrypted, authenticated-and-encrypted.
- `SecuritySuiteImpl`: Concrete implementation that supports runtime key updates through `SecSuiteAccessor`.
- `SecSuiteAccessor`: Internal interface allowing the connection layer to update keys after association.
- `ConnectionBuilder`: Base builder holding common settings such as response timeout, challenge length, system title, client ID, logical device ID, physical device ID, and the `SecuritySuite`.
- `TcpConnectionBuilder`: Transport-specific builder constructing session layers and applying the configured security suite to the connection.
- `Settings` and `TcpSettings`: Interfaces exposing configuration values used by lower layers, including security-related accessors.
- `SecurityUtils`: Utilities for key wrapping/unwrapping (RFC 3394), AES operations, and DLMS method parameter construction for activating security policies.

Key responsibilities:
- Programmatic configuration of authentication and encryption.
- Validation of incompatible combinations.
- Construction of secure connections with proper security context.
- Runtime key rotation support through internal accessor.

**Section sources**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [SecurityUtils.java:1-200](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L200)

## Architecture Overview
The security configuration flows from application code into the connection builder, which attaches the security suite to the underlying transport/session layers. During association, the server may negotiate or activate a security policy, and keys can be updated dynamically. The internal GMAC processor uses the suite’s keys and system title to compute authentication frames.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Sample as "SampleClient"
    participant Builder as "TcpConnectionBuilder"
    participant Suite as "SecuritySuite"
    participant Layer as "SessionLayer / TransportLayer"
    participant Server as "DLMS Server"

    App->>Sample: Configure SecuritySuite and Connection
    Sample->>Builder: setSecuritySuite(SecuritySuite)
    Builder->>Layer: build() creates SessionLayer and TransportLayer
    Layer->>Server: Associate with negotiated security
    Server-->>Layer: Security policy negotiation
    Layer->>Suite: Use encryption/authentication keys
    Note over Layer,Suite: Security context established per SecurityPolicy
    Layer->>Server: Data requests with authentication/encryption
    Server-->>Layer: Responses with authentication/encryption
```

**Diagram sources**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [TcpConnectionBuilder.java:100-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L100-L187)
- [SecuritySuite.java:253-318](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L253-L318)

## Detailed Component Analysis

### SecuritySuite and SecuritySuiteBuilder
`SecuritySuite` encapsulates all security parameters:
- Global unicast encryption key
- Authentication key
- Password
- Encryption mechanism
- Authentication mechanism
- Security policy

The builder enforces:
- Non-null checks for required parameters.
- Key-length checks matching the chosen encryption mechanism.
- Compatibility between security policy and selected mechanisms.
- Default policy inference when not explicitly set:
  - HLS mechanism plus encryption yields authenticated-and-encrypted.
  - HLS mechanism without encryption yields authenticated.
  - Non-HLS with encryption yields encrypted.
  - Otherwise nothing.

Validation failures include:
- Missing or mismatched keys for HLS GMAC.
- Missing password for LOW authentication.
- Requesting encryption without selecting an encryption mechanism.
- Requesting authentication without selecting an HLS mechanism.

```mermaid
classDiagram
    class SecuritySuite {
        +getGlobalUnicastEncryptionKey() byte[]
        +getAuthenticationKey() byte[]
        +getPassword() byte[]
        +getEncryptionMechanism() EncryptionMechanism
        +getAuthenticationMechanism() AuthenticationMechanism
        +getSecurityPolicy() SecurityPolicy
        +builder() SecuritySuiteBuilder
        +newSecuritySuiteFrom(securitySuite) SecuritySuite
    }

    class SecuritySuiteBuilder {
        -authenticationMechanism : AuthenticationMechanism
        -encryptionMechanism : EncryptionMechanism
        -globalUnicastEncryptionKey : byte[]
        -authenticationKey : byte[]
        -password : byte[]
        -securityPolicy : SecurityPolicy
        +setSecurityPolicy(policy) SecuritySuiteBuilder
        +setEncryptionMechanism(alg) SecuritySuiteBuilder
        +setAuthenticationMechanism(auth) SecuritySuiteBuilder
        +setGlobalUnicastEncryptionKey(key) SecuritySuiteBuilder
        +setAuthenticationKey(key) SecuritySuiteBuilder
        +setPassword(password) SecuritySuiteBuilder
        +build() SecuritySuite
        -validateFields() void
        -validateSecurityPolicy() void
    }

    class SecuritySuiteImpl {
        +updateGlobalUnicastEncryptionKey(newKey) void
        +updateAuthentciationKey(newKey) void
    }

    class SecSuiteAccessor {
        <<interface>>
        +updateGlobalUnicastEncryptionKey(newKey) void
        +updateAuthentciationKey(newKey) void
    }

    SecuritySuite <|-- SecuritySuiteImpl
    SecuritySuiteImpl ..|> SecSuiteAccessor
    SecuritySuiteBuilder --> SecuritySuite : builds
```

**Diagram sources**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)

**Section sources**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)

### Authentication Mechanisms and Policies
Supported authentication mechanisms:
- ABSENT: No mechanism presented.
- NONE: No authentication used.
- LOW: Shared password sent to authenticate client.
- HLS2_MD5: Mutual authentication using MD5 and pre-shared secret.
- HLS3_SHA1: Mutual authentication using SHA-1 and pre-shared secret.
- HLS4_SHA256: Mutual authentication using SHA-256 and pre-shared secret.
- HLS5_GMAC: Mutual authentication using GMAC and pre-shared secret.

Security policies:
- NOTHING: No encryption and no authentication.
- AUTHENTICATED: All messages authenticated.
- ENCRYPTED: All messages encrypted.
- AUTHENTICATED_AND_ENCRYPTED: Both authentication and encryption applied.

The HLS family is identified by `isHlsMechanism()` returning true only for GMAC in this codebase, which affects default policy inference and validation constraints.

**Section sources**
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecuritySuite.java:318-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L318-L436)

### Connection Setup and Security Context Propagation
`ConnectionBuilder` initializes defaults:
- System title
- Challenge length
- Response timeout
- Client ID and logical device ID
- Physical device ID
- Security suite with default NONE authentication and NONE encryption
- HDLC maximum information length
- Selective access validation flag

Transport-specific builders attach the security suite to the session layer. During association, the DLMS stack negotiates capabilities and applies the selected security policy. Keys can be updated at runtime through `SecSuiteAccessor`, enabling key rotation after association.

```mermaid
flowchart TD
    Start(["Configure SecuritySuite"]) --> Build["Build Connection via TcpConnectionBuilder"]
    Build --> Attach["Attach SecuritySuite to SessionLayer/TransportLayer"]
    Attach --> Associate["Establish Association with Server"]
    Associate --> Negotiate["Negotiate Security Policy"]
    Negotiate --> Apply["Apply Authentication/Encryption"]
    Apply --> UpdateKeys{"Key Rotation Required?"}
    UpdateKeys -->|Yes| Rotate["Update Keys via SecSuiteAccessor"]
    UpdateKeys -->|No| Operate["Operate Securely"]
    Rotate --> Operate
```

**Diagram sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:100-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L100-L187)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)

**Section sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:100-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L100-L187)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

### GMAC-Based High-Level Security Processing
For HLS5_GMAC, the internal processor computes authentication frames using:
- Global unicast encryption key
- Authentication key
- System title
- Frame counter
- Challenge value

It constructs the input buffer with security control byte, authentication key, and challenge, then produces a MAC frame containing security control byte, frame counter, and MAC.

```mermaid
flowchart TD
    Start(["GMAC Process"]) --> ReadKeys["Read Encryption Key and Authentication Key from SecuritySuite"]
    ReadKeys --> BuildIV["Build IV from SystemTitle and FrameCounter"]
    BuildIV --> InitMac["Initialize GMAC with AE Engine"]
    InitMac --> PrepareInput["Prepare Input: SecurityControl | AuthenticationKey | Challenge"]
    PrepareInput --> ComputeMac["Compute MAC"]
    ComputeMac --> BuildFrame["Build Output Frame: SecurityControl | FrameCounter | MAC"]
    BuildFrame --> End(["Return Authentication Frame"])
```

**Diagram sources**
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)

**Section sources**
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsSecretProcessor.java:1-57](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L57)

### Example Patterns from SampleClient
`SampleClient` demonstrates a minimal security configuration:
- Uses ASCII-encoded password.
- Sets authentication mechanism to LOW.
- Disables encryption by choosing NONE.
- Attaches the resulting `SecuritySuite` to `TcpConnectionBuilder`.
- Enables raw message capture via a listener.

This example is suitable for development/testing where minimal security is acceptable.

**Section sources**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

## Dependency Analysis
The security configuration depends on:
- `AuthenticationMechanism` for selecting authentication strategy.
- `SecuritySuite.SecurityPolicy` for controlling message protection.
- `SecuritySuite.EncryptionMechanism` for validating key lengths and algorithm selection.
- `ConnectionBuilder` for attaching security configuration to the connection lifecycle.
- `SecSuiteAccessor` for runtime key updates.
- `SecurityUtils` for cryptographic helpers and DLMS method parameter construction.
- Internal processors like `HlsProcessorGmac` for actual cryptographic processing.

```mermaid
graph LR
    AuthEnum["AuthenticationMechanism"] --> Suite["SecuritySuite"]
    PolicyEnum["SecurityPolicy"] --> Suite
    EncEnum["EncryptionMechanism"] --> Suite
    Builder["ConnectionBuilder"] --> Suite
    Accessor["SecSuiteAccessor"] --> SuiteImpl["SecuritySuiteImpl"]
    Utils["SecurityUtils"] --> Suite
    Gmac["HlsProcessorGmac"] --> Suite
```

**Diagram sources**
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [SecurityUtils.java:1-200](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L200)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)

**Section sources**
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [SecurityUtils.java:1-200](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L200)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)

## Performance Considerations
- Using encryption adds overhead to every APDU; choose encryption only when necessary.
- HLS GMAC authentication requires additional MAC computation; ensure adequate CPU resources.
- Response timeout impacts retry behavior; tune it based on network latency and server load.
- HDLC maximum information length influences throughput; larger frames improve efficiency but increase memory usage.
- Avoid unnecessary key rotations; perform them only when required by policy.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common configuration pitfalls:
- Setting encryption policy without selecting an encryption mechanism triggers validation errors.
- Selecting authentication policy without choosing an HLS mechanism triggers validation errors.
- For LOW authentication, omitting the password causes validation failure.
- For HLS5_GMAC, authentication and encryption keys must be present and have equal length; otherwise, validation fails.
- Providing null encryption keys when encryption is enabled results in validation errors.
- Mismatched key lengths between encryption and authentication keys cause validation failures.

Debugging techniques:
- Enable raw message listeners to inspect exchanged frames.
- Use test cases such as `CipheringTest` and `GmacTest` to validate expected outputs.
- Validate key lengths and algorithms before building the security suite.
- Confirm that the server supports the selected authentication mechanism and security policy.

Configuration properties and timeouts:
- `responseTimeout`: Controls waiting time for server responses.
- `challengeLength`: Length of challenge used in authentication exchanges.
- `systemTitle`: Used in GMAC IV construction and association.
- `clientId`, `logicalDeviceId`, `physicalDeviceId`: Addressing identifiers used in session layer.
- `selectiveAccessValidationDisabled`: Toggles selective access validation behavior.

Key management helpers:
- `SecurityUtils.keyChangeMethodParamFor` for updating keys via DLMS methods.
- `SecurityUtils.securityActivateMethodParamFor` for activating security policies.
- `SecurityUtils.wrapAesRFC3394Key` and `unwrapAesRFC3394Key` for RFC 3394 key wrapping.
- `SecurityUtils.generateAES128Key` for generating random AES keys.

**Section sources**
- [SecuritySuite.java:253-318](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L253-L318)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)
- [GmacTest.java:1-58](file://src/test/java/org/openmuc/jdlms/GmacTest.java#L1-L58)
- [SecurityUtils.java:1-200](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L200)

## Conclusion
jDLMS provides a clear, builder-driven model for configuring security suites. Applications should select authentication mechanisms and encryption algorithms aligned with their threat models and compliance requirements. For development, minimal security is convenient; for production, strong authentication and encryption are recommended. Proper validation, key management, and tuning of timeouts and HDLC parameters ensure reliable and secure operation across diverse deployments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Deployment Scenarios and Recommended Security Levels
- Development/Testing:
  - Authentication: LOW or NONE.
  - Encryption: NONE.
  - Purpose: Rapid iteration and debugging.
  - Example pattern: See `SampleClient`.

- Internal Networks:
  - Authentication: HLS5_GMAC or another HLS mechanism.
  - Encryption: Optional depending on risk assessment.
  - Purpose: Moderate protection against internal threats.

- Production Environments:
  - Authentication: HLS5_GMAC.
  - Encryption: Enabled.
  - Policy: AUTHENTICATED_AND_ENCRYPTED.
  - Purpose: Strong security guarantees and compliance alignment.

[No sources needed since this section provides general guidance]

### Security-Related Configuration Properties Summary
- `SecuritySuite.Builder`:
  - `setAuthenticationMechanism(AuthenticationMechanism)`
  - `setEncryptionMechanism(EncryptionMechanism)`
  - `setGlobalUnicastEncryptionKey(byte[])`
  - `setAuthenticationKey(byte[])`
  - `setPassword(byte[])`
  - `setSecurityPolicy(SecurityPolicy)`
- `ConnectionBuilder`:
  - `setResponseTimeout(int)`
  - `setChallengeLength(int)`
  - `setSystemTitle(byte[])`
  - `setClientId(int)`
  - `setLogicalDeviceId(int)`
  - `setPhysicalDeviceId(int)`
  - `setHdlcMaxInformationLength(int)`
  - `setSelectiveAccessValidationDisabled(boolean)`
  - `setSecuritySuite(SecuritySuite)`

**Section sources**
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)