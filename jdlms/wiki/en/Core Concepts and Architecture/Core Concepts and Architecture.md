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

# Core Concepts and Architecture

<cite>
**Referenced Files in This Document**   
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [ConformanceSettingConverter.java](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java)
- [HlsProcessorMd5.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java)
- [HlsProcessorSha1.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java)
- [HlsProcessorSha256.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java)
- [HlsProcessorGmac.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java)
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [InitiateRequest.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateRequest.java)
- [InitiateResponse.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateResponse.java)
- [AARQApdu.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AARQApdu.java)
- [AAREApdu.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AAREApdu.java)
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
This document explains the core concepts and architecture behind jDLMS as a DLMS/COSEM stack. It focuses on:

- The layered protocol stack: transport, session, and application layers.
- Association management through ACSE AARQ/AARE and DLMS InitiateRequest/InitiateResponse exchanges.
- OBIS addressing and COSEM object model concepts such as classes, instances, attributes, and methods.
- Authentication mechanisms from no authentication through LOW password to HLS MD5, SHA-1, SHA-256, and GMAC security suites.
- Conformance settings and how they control supported features.
- When to use client versus server mode and how they interact in real deployments.

The explanations are grounded in the repository’s public API types and generated ASN.1 message models.

## Project Structure
jDLMS organizes its core around a few key areas:

- Public API types for DLMS addressing, connection behavior, authentication, conformance, and security configuration.
- Client-side connection abstractions for long-name (LN) and short-name (SN) referencing.
- Generated ASN.1 models for COSEM and ISO-ACSE messages.
- Internal utilities for conformance conversion, data conversion, and high-level security processors.
- Session and transport interfaces that abstract HDLC, TCP, UDP, and serial access.

```mermaid
graph TB
    App["Application Code"] --> ClnConn["Client Connection<br/>DlmsLnConnection / DlmsSnConnection"]
    ClnConn --> ConnBase["Connection Base<br/>DlmsConnection"]
    ConnBase --> Sec["Security Suite<br/>SecuritySuite"]
    ConnBase --> Auth["Authentication Mechanism<br/>AuthenticationMechanism"]
    ConnBase --> Conf["Conformance Settings<br/>ConformanceSetting"]
    ConnBase --> Sess["Session Layer Interface<br/>SessionLayer"]
    Sess --> Transp["Transport Access<br/>StreamAccessor"]
    ConnBase --> Asn1["ASN.1 Message Models<br/>COSEM / ACSE"]
```

**Diagram sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)

**Section sources**
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)

## Core Components
The following components form the conceptual backbone of jDLMS:

- **OBIS addressing**: OBIS codes identify logical objects across channels and devices. AttributeAddress builds concrete attribute references using class identifiers, OBIS instance identifiers, and attribute indices.
- **COSEM resource descriptors**: Abstract base type shared by attribute addresses and method references, carrying class ID, instance ID, and resource index.
- **Connection abstractions**: DlmsConnection is the shared base; DlmsLnConnection uses full COSEM names; DlmsSnConnection uses short names and parameterized access where possible.
- **Association and session layering**: SessionLayer provides start/send/close semantics; transport streams are accessed via StreamAccessor.
- **Authentication and security**: AuthenticationMechanism enumerates available schemes; SecuritySuite encapsulates keys, passwords, encryption mechanism, and policy.
- **Conformance**: ConformanceSetting enumerates negotiated capabilities; ConformanceSettingConverter maps between bit-string representations and Java sets.

**Section sources**
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

## Architecture Overview
jDLMS implements a layered DLMS/COSEM architecture:

- **Transport layer**: Physical or stream-based access. In this codebase, StreamAccessor exposes input/output streams and timeout control. Transport implementations can wrap TCP sockets, UDP datagrams, HDLC frames, or serial links.
- **Session layer**: Manages association state, framing, block transfer, replay protection, and event handling. SessionLayer.startListening initializes the connection and sends raw bytes over the underlying transport.
- **Application layer**: Implements COSEM services such as GET, SET, ACTION, READ/WRITE blocks, selective access, notifications, and general ciphering/signing.

```mermaid
graph TB
    subgraph "Application Layer"
        COSEM["COSEM Services<br/>GET, SET, ACTION,<br/>Block Transfer, Notifications"]
    end

    subgraph "Session Layer"
        ASSOC["Association Management<br/>ACSE AARQ/AARE,<br/>InitiateRequest/Response"]
        SEC["Security Negotiation<br/>AuthenticationMechanism,<br/>SecuritySuite"]
        CONF["Conformance Negotiation<br/>ConformanceSetting"]
    end

    subgraph "Transport Layer"
        STREAM["StreamAccessor<br/>TCP, UDP, HDLC, Serial"]
    end

    COSEM --> ASSOC
    ASSOC --> SEC
    ASSOC --> CONF
    SEC --> STREAM
    CONF --> STREAM
```

**Diagram sources**
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)

## Detailed Component Analysis

### DLMS Association Handshake: ACSE AARQ/AARE and DLMS InitiateRequest/Response
The association handshake establishes a secure, negotiated DLMS context before any COSEM service exchange.

1. **ACSE association request and response**:
   - The client constructs an AARQ message containing application context information and requested authentication mechanisms.
   - The server responds with AARE, indicating accepted context and mechanisms.

2. **DLMS initiate exchange**:
   - After ACSE, the client sends InitiateRequest including proposed DLMS capabilities and security preferences.
   - The server replies with InitiateResponse agreeing on capabilities, conformance, and security parameters.

```mermaid
sequenceDiagram
    participant Client as "Client Application"
    participant Conn as "DlmsConnection"
    participant Session as "SessionLayer"
    participant Transport as "StreamAccessor"
    participant Server as "DLMS Server"

    Client->>Conn: "Open connection"
    Conn->>Session: "startListening()"
    Session->>Transport: "send(AARQ)"
    Transport-->>Server: "AARQ"
    Server-->>Transport: "AARE"
    Transport-->>Session: "AARE received"
    Session-->>Conn: "ACSE complete"

    Conn->>Session: "send(InitiateRequest)"
    Session->>Transport: "send(COSEM InitiateRequest)"
    Transport-->>Server: "InitiateRequest"
    Server-->>Transport: "InitiateResponse"
    Transport-->>Session: "InitiateResponse received"
    Session-->>Conn: "Association established"

    Conn-->>Client: "Ready for COSEM services"
```

**Diagram sources**
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [AARQApdu.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AARQApdu.java)
- [AAREApdu.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AAREApdu.java)
- [InitiateRequest.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateRequest.java)
- [InitiateResponse.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateResponse.java)

**Section sources**
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [AARQApdu.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AARQApdu.java)
- [AAREApdu.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AAREApdu.java)
- [InitiateRequest.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateRequest.java)
- [InitiateResponse.java](file://src/main/java/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateResponse.java)

### OBIS Addressing and COSEM Object Model
OBIS (Object Identification System) identifies COSEM objects consistently across networks.

- **OBIS structure**: Six fields encode medium, channel, major group, minor group, variant, and F-field. The implementation supports both decimal dot notation and reduced OBIS string forms.
- **Attribute addressing**: AttributeAddress composes a class identifier, an OBIS instance identifier, an attribute index, and optional selective access.
- **COSEM resources**: CosemResourceDescriptor is the common base for attribute and method references, carrying class ID, instance ID, and resource index.

```mermaid
classDiagram
    class ObisCode {
        +medium()
        +channel()
        +asShortObisCodeString()
        +asDecimalString()
        +bytes()
    }

    class CosemResourceDescriptor {
        <<abstract>>
        +getClassId()
        +getId()
        +getInstanceId()
        +toDescriptor()
    }

    class AttributeAddress {
        +getAccessSelection()
        +toDescriptor()
    }

    ObisCode --> AttributeAddress : "used by"
    CosemResourceDescriptor <|-- AttributeAddress : "extends"
```

**Diagram sources**
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)

Practical examples of addressing:

- **Attribute reference**: Class 1 (Logical Device), instance `1.0.0.1.0.255`, attribute 2 (obis identity).
- **Method reference**: Class 2 (Profile Generic), instance `1.0.0.1.0.255`, method 1 (get data log status).
- **Selective access**: AttributeAddress may include a SelectiveAccessDescription to read only part of a complex attribute.

These examples illustrate how OBIS encodes device identity and scope, while AttributeAddress adds COSEM class and attribute/method indexing.

**Section sources**
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)

### Client vs Server Mode and Real-World Interaction
jDLMS supports two main roles:

- **Client mode**: Applications use DlmsLnConnection or DlmsSnConnection to call COSEM services against a remote meter. The client negotiates association, authentication, conformance, and then performs GET, SET, ACTION, and related operations.
- **Server mode**: The server side exposes COSEM classes, attributes, and methods and processes incoming requests from clients.

In typical deployments:

- A master station runs client code to poll meters over HDLC, TCP, or UDP.
- A concentrator or smart meter acts as server, implementing COSEM objects and handling requests.
- Both sides must agree on authentication, security suite, and conformance capabilities.

```mermaid
sequenceDiagram
    participant Master as "Master Station Client"
    participant Meter as "Meter Server"
    participant Ln as "DlmsLnConnection"
    participant Sn as "DlmsSnConnection"

    Master->>Ln: "Connect and authenticate"
    Ln->>Meter: "ACSE + DLMS Initiate"
    Meter-->>Ln: "Negotiated context"

    Master->>Ln: "GET multiple attributes"
    Ln->>Meter: "COSEM GET"
    Meter-->>Ln: "COSEM Response"
    Ln-->>Master: "Results"

    Master->>Sn: "Use SN mode when supported"
    Sn->>Meter: "Parameterized Read/Write"
    Meter-->>Sn: "Results"
```

**Diagram sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)

When to choose LN versus SN:

- Use **LN** when interoperability with full COSEM naming is required or when the device does not support short-name optimization.
- Use **SN** when the device advertises short-name capabilities and parameterized access, reducing overhead for repeated reads/writes.

**Section sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)

### Authentication Mechanisms and Security Suites
jDLMS supports several authentication levels and cryptographic suites:

| Mechanism | Description | Typical Use |
|---|---|---|
| ABSENT | No authentication mechanism presented | Legacy or open local interfaces |
| NONE | No authentication used | Unsecured test environments |
| LOW | Shared password authentication | Simple deployments without mutual challenge-response |
| HLS2_MD5 | Mutual authentication using MD5 | Older secure installations |
| HLS3_SHA1 | Mutual authentication using SHA-1 | Migration scenarios |
| HLS4_SHA256 | Mutual authentication using SHA-256 | Modern secure deployments |
| HLS5_GMAC | Mutual authentication using GMAC with AES-GCM | Strongest current option with integrity and confidentiality |

SecuritySuite encapsulates:

- Global unicast encryption key.
- Authentication key.
- Password for LOW authentication.
- Encryption mechanism.
- Authentication mechanism.
- Security policy selection.

High-level security processors implement HMAC-like computations for HLS mechanisms:

- HlsProcessorMd5
- HlsProcessorSha1
- HlsProcessorSha256
- HlsProcessorGmac

```mermaid
flowchart TD
    Start(["Configure Security"]) --> ChooseAuth{"Choose Authentication"}
    ChooseAuth -->|NONE or ABSENT| NoAuth["No authentication"]
    ChooseAuth -->|LOW| LowAuth["Set password"]
    ChooseAuth -->|HLS MD5| Md5Auth["Use HlsProcessorMd5"]
    ChooseAuth -->|HLS SHA-1| Sha1Auth["Use HlsProcessorSha1"]
    ChooseAuth -->|HLS SHA-256| Sha256Auth["Use HlsProcessorSha256"]
    ChooseAuth -->|HLS GMAC| GmacAuth["Use HlsProcessorGmac"]

    LowAuth --> BuildSuite["Build SecuritySuite"]
    Md5Auth --> BuildSuite
    Sha1Auth --> BuildSuite
    Sha256Auth --> BuildSuite
    GmacAuth --> BuildSuite
    NoAuth --> BuildSuite

    BuildSuite --> Associate["Perform ACSE + Initiate"]
    Associate --> ProtectedOps["Protected COSEM Operations"]
```

**Diagram sources**
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)

Key implementation notes:

- For LOW authentication, the password is set in SecuritySuite.
- For HLS GMAC, both global encryption key and authentication key are required.
- HlsProcessorGmac computes a GMAC tag using AES-GCM with frame counter and system title inputs.
- Settings allows updating authentication and global encryption keys during operation.

**Section sources**
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

### Conformance Settings and Feature Negotiation
ConformanceSetting enumerates DLMS capabilities such as READ, WRITE, BLOCK_TRANSFER_WITH_GET_OR_READ, MULTIPLE_REFERENCES, ACTION, EVENT_NOTIFICATION, and others. ConformanceSettingConverter translates these into bit strings for transmission and back into Java sets after negotiation.

Impact on behavior:

- **MULTIPLE_REFERENCES**: Allows batched attribute lists in some modes.
- **BLOCK_TRANSFER_WITH_GET_OR_READ**: Enables large data retrieval through block transfer.
- **ACTION**: Enables COSEM method execution.
- **PARAMETERIZED_ACCESS**: Enables SN parameterized access patterns.
- **EVENT_NOTIFICATION**: Enables server-initiated information reports.

```mermaid
flowchart TD
    Start(["Negotiate Conformance"]) --> Propose["Propose Conformance Bit String"]
    Propose --> Exchange["Exchange with Server"]
    Exchange --> Negotiated["Compute Negotiated Set"]
    Negotiated --> Features["Enable Supported Features"]
    Features --> Optimize["Optimize Requests<br/>Batching, Block Transfer, Actions"]
```

**Diagram sources**
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

**Section sources**
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

### COSEM Object Model: Classes, Instances, Attributes, and Methods
COSEM organizes device functionality into:

- **Classes**: Logical functional units such as Logical Device, Profile Generic, Register, or custom classes.
- **Instances**: Specific objects within a class identified by OBIS codes.
- **Attributes**: Named properties of an instance, each with an index.
- **Methods**: Callable operations on an instance, also indexed.

jDLMS represents these through:

- ObisCode for instance identification.
- AttributeAddress for attribute references.
- CosemResourceDescriptor as the base for both attribute and method descriptors.
- Generated ASN.1 models for COSEM APDUs such as GET_Request, SET_Request, ACTION_Request, and their responses.

```mermaid
erDiagram
  COSEM_CLASS {
    int id
    string name
  }

  COSEM_INSTANCE {
    byte[] obis_bytes
    string description
  }

  COSEM_ATTRIBUTE {
    int index
    string name
  }

  COSEM_METHOD {
    int index
    string name
  }

  COSEM_CLASS ||--o{ COSEM_INSTANCE : "contains"
  COSEM_INSTANCE ||--o{ COSEM_ATTRIBUTE : "has"
  COSEM_INSTANCE ||--o{ COSEM_METHOD : "exposes"
```

**Diagram sources**
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)

**Section sources**
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)

## Dependency Analysis
The main dependency relationships among core components are:

- DlmsLnConnection and DlmsSnConnection extend DlmsConnection.
- DlmsConnection depends on SessionLayer for transport abstraction.
- DlmsConnection uses AuthenticationMechanism and SecuritySuite for association and protected communication.
- ConformanceSettingConverter bridges ConformanceSetting with ASN.1 Conformance.
- High-level security processors depend on SecuritySuite and BouncyCastle primitives for GMAC.

```mermaid
graph LR
    Dln["DlmsLnConnection"] --> Dc["DlmsConnection"]
    Dsn["DlmsSnConnection"] --> Dc
    Dc --> Sl["SessionLayer"]
    Dc --> Am["AuthenticationMechanism"]
    Dc --> Ss["SecuritySuite"]
    Cs["ConformanceSetting"] --> Csc["ConformanceSettingConverter"]
    Hgm["HlsProcessorGmac"] --> Ss
    Hmd["HlsProcessorMd5"] --> Ss
    Hsha1["HlsProcessorSha1"] --> Ss
    Hsha256["HlsProcessorSha256"] --> Ss
```

**Diagram sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)
- [HlsProcessorGmac.java:1-92](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorGmac.java#L1-L92)
- [HlsProcessorMd5.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorMd5.java#L1-L38)
- [HlsProcessorSha1.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha1.java#L1-L38)
- [HlsProcessorSha256.java:1-38](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorSha256.java#L1-L38)

**Section sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

## Performance Considerations
- Prefer SN mode with MULTIPLE_REFERENCES and PARAMETERIZED_ACCESS when supported to reduce per-request overhead.
- Use block transfer for large attributes rather than single oversized GET requests.
- Configure appropriate response timeouts and selectivity validation based on deployment reliability.
- Choose stronger HLS algorithms only when devices support them; older devices may require MD5 or SHA-1.
- Avoid unnecessary reassociation by maintaining connection state where possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their conceptual causes:

- **Association failure**: Check ACSE AARQ/AARE compatibility and ensure the correct application context is selected.
- **Initiate failure**: Verify that proposed conformance and security settings match server capabilities.
- **Authentication mismatch**: Confirm that the chosen AuthenticationMechanism and SecuritySuite keys/passwords match the server configuration.
- **Timeouts**: Adjust responseTimeout and consider whether block transfer or batching is required.
- **Selective access errors**: Ensure SelectiveAccessDescription matches the attribute’s supported selections.

Relevant configuration points:

- Settings.responseTimeout controls request waiting time.
- Settings.securitySuite configures authentication and encryption.
- Settings.updateAuthenticationKey and updateGlobalEncryptionKey allow dynamic key updates.
- Settings.selectiveAccessValidationDisabled can be used cautiously when devices behave non-standardly.

**Section sources**
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)

## Conclusion
jDLMS provides a structured DLMS/COSEM stack built around clear separation of concerns:

- OBIS and COSEM resource descriptors define stable addressing.
- DlmsLnConnection and DlmsSnConnection provide practical client interfaces for full-name and short-name communication.
- SessionLayer and StreamAccessor abstract transport details.
- AuthenticationMechanism and SecuritySuite manage security negotiation and protection.
- ConformanceSetting and ConformanceSettingConverter enable capability-driven feature selection.

By aligning client and server configurations for association, authentication, conformance, and security, developers can build reliable DLMS integrations for smart meters, concentrators, and master stations.

[No sources needed since this section summarizes without analyzing specific files]