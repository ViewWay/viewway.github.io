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

# Conformance Settings and Feature Negotiation

<cite>
**Referenced Files in This Document**
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [ConformanceSettingConverter.java](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [SnInterfaceClassList.java](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java)
- [WellKnownInstanceIds.java](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [WrapperPdu.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperPdu.java)
- [LnConformanceSettingTest.java](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java)
- [ClientServerSnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java)
</cite>

## Update Summary
**Changes Made**
- Corrected conformance bit alignment per Green Book Edition 10 Table 77: DELTA_VALUE_ENCODING moved to bit 6, MULTIPLE_REFERENCES moved to bit 14.
- Updated conformance bit flag table with accurate bit positions for all flags including newly added GENERAL_PROTECTION(1), GENERAL_BLOCK_TRANSFER(2), DATA_NOTIFICATION(16), and ACCESS(17).
- Enhanced practical configuration guidance for using the new protection, delta encoding, data notification, access service, and general block transfer capabilities.
- Updated compatibility considerations and fallback strategies for devices with different conformance capabilities.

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
This document explains how DLMS conformance settings and feature negotiation work in this implementation, focusing on:
- The meaning and impact of `ConformanceSetting` bit flags according to Green Book Edition 10 Table 77.
- How the client proposes capabilities and how the server negotiates them during association.
- How block transfer, selective access, data block operations, information reporting, priority management, action services, protection mechanisms, delta value encoding, data notifications, and access services are controlled by these flags.
- Short Name (SN) referencing support and the role of `SnInterfaceClassList`.
- Well-known instance IDs used in DLMS communication.
- Practical configuration guidance for different deployment scenarios and compatibility strategies when devices expose different conformance capabilities.

The documentation is based on the jDLMS Java library source code and its tests. It does not invent protocol behavior beyond what is implemented or tested here.

## Project Structure
Relevant sources for conformance and association negotiation live under:
- Public API types: `org.openmuc.jdlms.ConformanceSetting`, `org.openmuc.jdlms.settings.client.Settings`.
- Association and session control: `DlmsConnection`, `DlmsLnConnection`, `DlmsSnConnection`.
- ASN.1 conversion helpers: `ConformanceSettingConverter`.
- SN mapping and well-known identifiers: `SnInterfaceClassList`, `WellKnownInstanceIds`.
- Transport wrapper validation: `WrapperPdu`.
- Tests validating conformance bit encoding and SN usage: `LnConformanceSettingTest`, `ClientServerSnTest`.

```mermaid
graph TB
    Client["Client Application"] --> DlmsLn["DlmsLnConnection<br/>Logical Name connection"]
    Client --> DlmsSn["DlmsSnConnection<br/>Short Name connection"]
    DlmsLn --> DlmsBase["DlmsConnection<br/>Association + COSEM flow"]
    DlmsSn --> DlmsBase
    DlmsBase --> Converter["ConformanceSettingConverter<br/>Bit flag encoder/decoder"]
    DlmsSn --> SnMap["SnInterfaceClassList<br/>Default SN mappings"]
    DlmsSn --> WellKnown["WellKnownInstanceIds<br/>System object IDs"]
    DlmsBase --> Wrapper["WrapperPdu<br/>Transport validation"]
```

**Diagram sources**
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [ConformanceSettingConverter.java](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java)
- [SnInterfaceClassList.java](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java)
- [WellKnownInstanceIds.java](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java)
- [WrapperPdu.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperPdu.java)

**Section sources**
- [DlmsConnection.java:520-540](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L520-L540)
- [DlmsConnection.java:818-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L818-L890)
- [DlmsSnConnection.java:76-120](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L76-L120)

## Core Components
- `ConformanceSetting`: Enumerates supported DLMS features as bit indices according to Green Book Edition 10 Table 77, including general protection, general block transfer, delta value encoding, data notification, access service, SN read/write, parameterized access, attribute 0 support, priority management, block transfer variants, multiple references, GET, SET, selective access, event notification, and ACTION.
- `ConformanceSettingConverter`: Encodes a set of `ConformanceSetting` values into a 24-bit ASN.1 `Conformance` value and decodes it back to a set.
- `DlmsConnection`: Builds `InitiateRequest`, processes `InitiateResponse`, stores negotiated features, and enforces PDU size limits.
- `DlmsLnConnection`: Logical Name connection; uses GET/SET/ACTION flows and supports Data Block G retrieval.
- `DlmsSnConnection`: Short Name connection; validates that SN is allowed, lazily populates the SN object map, and uses parameterized access for discovery.
- `SnInterfaceClassList`: Provides default method base name offsets for standard COSEM classes when no explicit short name mapping is available.
- `WellKnownInstanceIds`: Defines system-level OBIS identifiers such as current association, SAP assignment, logical device name, and security setup.
- `Settings`: Supplies runtime configuration such as system title, authentication mechanism, security suite, referencing method, and response timeout.

**Section sources**
- [ConformanceSetting.java:24-86](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L24-L86)
- [ConformanceSettingConverter.java:19-64](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L19-L64)
- [DlmsConnection.java:107-140](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L107-L140)
- [DlmsConnection.java:818-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L818-L890)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:76-120](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L76-L120)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

## Architecture Overview
The association phase constructs an `InitiateRequest` with:
- A proposed DLMS version.
- A proposed quality of service.
- A proposed `Conformance` bit string built from the concrete connection's `proposedConformance()` implementation.
- Client maximum receive PDU size.

The server responds with `InitiateResponse`, which contains:
- Server maximum receive PDU size.
- A negotiated `Conformance` bit string.

The client then stores the negotiated features and adjusts internal buffers accordingly.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Conn as "DlmsConnection"
    participant Session as "SessionLayer"
    participant Server as "DLMS Server"

    Client->>Conn: Start association
    Conn->>Conn: newInitReq()<br/>Build InitiateRequest with proposed Conformance
    Conn->>Session: Send APDU with ACSE AARQ + COSEM InitiateRequest
    Session-->>Conn: Receive AARE + InitiateResponse
    Conn->>Conn: processInitResponse()<br/>Store maxSendPduSize and negotiated features
    Conn-->>Client: Association established
```

**Diagram sources**
- [DlmsConnection.java:520-540](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L520-L540)
- [DlmsConnection.java:818-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L818-L890)

**Section sources**
- [DlmsConnection.java:520-540](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L520-L540)
- [DlmsConnection.java:818-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L818-L890)

## Detailed Component Analysis

### Conformance Setting Bit Flags
`ConformanceSetting` defines each supported capability as a bit index according to Green Book Edition 10 Table 77. The converter maps these indices into a 24-bit ASN.1 bit string. Key flags include:

| Flag | Bit Index | Meaning and Impact |
| --- | ---: | --- |
| `GENERAL_PROTECTION` | 1 | General protection support for general-GLO/GLO ciphering, dedicated ciphering, and general signing per Green Book Edition 10 Table 77. |
| `GENERAL_BLOCK_TRANSFER` | 2 | General block transfer support per Green Book Edition 10 Table 77. |
| `READ` | 3 | Allows SN read operations. Required for SN referencing. |
| `WRITE` | 4 | Allows SN write operations. Required for SN referencing. |
| `UNCONFIRMED_WRITE` | 5 | Supports unconfirmed write on SN connections. |
| `DELTA_VALUE_ENCODING` | 6 | Delta value encoding support per Green Book Edition 10 Table 77. |
| `ATTRIBUTE0_SUPPORTED_WITH_SET` | 8 | Indicates support for attribute 0 operations with SET. |
| `PRIORITY_MGMT_SUPPORTED` | 9 | Indicates priority management support. |
| `ATTRIBUTE0_SUPPORTED_WITH_GET` | 10 | Indicates support for attribute 0 operations with GET. |
| `BLOCK_TRANSFER_WITH_GET_OR_READ` | 11 | Enables block transfer for GET/Read. |
| `BLOCK_TRANSFER_WITH_SET_OR_WRITE` | 12 | Enables block transfer for SET/Write. |
| `BLOCK_TRANSFER_WITH_ACTION` | 13 | Enables block transfer for Action. |
| `MULTIPLE_REFERENCES` | 14 | Allows service list requests on LN connections per Green Book Edition 10 Table 77. |
| `INFORMATION_REPORT` | 15 | Enables information reports for SN connections per Green Book Edition 10 Table 77. |
| `DATA_NOTIFICATION` | 16 | Data notification support per Green Book Edition 10 Table 77. |
| `ACCESS` | 17 | Access service support per Green Book Edition 10 Table 77. |
| `PARAMETERIZED_ACCESS` | 18 | Enables selective access and parameterized actions, including SN object discovery via the association object list. |
| `GET` | 19 | Supports GET service. |
| `SET` | 20 | Supports SET service. |
| `SELECTIVE_ACCESS` | 21 | Supports selective access descriptors. |
| `EVENT_NOTIFICATION` | 22 | Supports event notification service. |
| `ACTION` | 23 | Supports COSEM Action service. |

**Updated** The enumeration now includes `GENERAL_PROTECTION(1)`, `GENERAL_BLOCK_TRANSFER(2)`, `DELTA_VALUE_ENCODING(6)` (moved from bit 7), `DATA_NOTIFICATION(16)`, and `ACCESS(17)`. The `MULTIPLE_REFERENCES` flag is correctly positioned at bit 14 (moved from bit 15), matching Green Book Edition 10 Table 77.

The test verifies that a specific combination of flags encodes to the expected lower 16 bits of the ASN.1 Conformance value, demonstrating symmetry between encoding and decoding.

```mermaid
flowchart TD
    Start(["Encode Set of ConformanceSetting"]) --> BuildBits["Build 24-bit integer<br/>from ConformanceSetting indices"]
    BuildBits --> ToBytes["Convert to 3-byte bitString"]
    ToBytes --> CreateASN["Create ASN.1 Conformance(value, numBits=24)"]
    CreateASN --> End(["Return Conformance"])
```

**Diagram sources**
- [ConformanceSettingConverter.java:19-64](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L19-L64)

**Section sources**
- [ConformanceSetting.java:24-86](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L24-L86)
- [ConformanceSettingConverter.java:19-64](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L19-L64)
- [LnConformanceSettingTest.java:31-65](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java#L31-L65)

### Association Establishment and Feature Negotiation
During association:
1. The client builds `InitiateRequest` using `newInitReq()`, which includes:
   - Proposed DLMS version.
   - Optional quality of service.
   - Proposed `Conformance` constructed from the connection's `proposedConformance()` method.
   - Client maximum receive PDU size.
2. The server replies with `InitiateResponse`.
3. The client:
   - Sets `maxSendPduSize` from `server_max_receive_pdu_size`.
   - Decodes `negotiated_conformance` into `negotiatedFeatures`.
   - Validates the referencing method before proceeding.

```mermaid
flowchart TD
    Start(["processInitResponse"]) --> ReadMaxPdu["Read server_max_receive_pdu_size"]
    ReadMaxPdu --> AdjustBuffer{"Buffer large enough?"}
    AdjustBuffer -->|No| Resize["Resize buffer to server limit"]
    AdjustBuffer -->|Yes| DecodeConformance["Decode negotiated_conformance"]
    Resize --> DecodeConformance
    DecodeConformance --> ValidateRef["validateReferencingMethod()"]
    ValidateRef --> HlsStep{"HLS authentication?"}
    HlsStep -->|Yes| HlsConnect["Perform HLS connect steps"]
    HlsStep -->|No| Ready["Association ready"]
```

**Diagram sources**
- [DlmsConnection.java:818-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L818-L890)

**Section sources**
- [DlmsConnection.java:818-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L818-L890)

### Block Transfer and Data Block Operations
Block transfer behavior depends on negotiated conformance:
- `BLOCK_TRANSFER_WITH_GET_OR_READ`: Enables GET responses containing a data block instead of immediate data.
- `BLOCK_TRANSFER_WITH_SET_OR_WRITE`: Enables SET operations split across multiple blocks.
- `BLOCK_TRANSFER_WITH_ACTION`: Enables Action operations split across blocks.
- `GENERAL_BLOCK_TRANSFER`: Indicates general block transfer capability at the DLMS conformance level.

In `DlmsLnConnection.get()`, if a GET response indicates a data block, the client performs a sequence of `Get_Request_Next` exchanges until the last block is received, reassembling the full payload. If the calculated GET PDU exceeds the negotiated send limit, the implementation either falls back to individual GETs per attribute or throws a non-fatal exception when only one attribute is requested.

```mermaid
flowchart TD
    Start(["get(params)"]) --> SizeCheck{"PDU fits in maxSendPduSize?"}
    SizeCheck -->|No| MultiParams{"More than one attribute?"}
    MultiParams -->|Yes| Fallback["Call get individually per attribute"]
    MultiParams -->|No| Error["Throw NonFatalJDlmsException"]
    SizeCheck -->|Yes| SendGet["Send GET Request"]
    SendGet --> ResponseType{"Response type"}
    ResponseType --> Normal["Normal result"]
    ResponseType --> List["List result"]
    ResponseType --> Datablock["Data block response"]
    Datablock --> ReadNext["Loop Get_Request_Next until last_block"]
    ReadNext --> Reassemble["Reassemble full data"]
    Normal --> Return["Return results"]
    List --> Return
    Reassemble --> Return
```

**Diagram sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)

**Section sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)

### Selective Access and Parameterized Access
Selective access is exposed through:
- `SELECTIVE_ACCESS` conformance flag.
- `PARAMETERIZED_ACCESS` conformance flag.
- `SelectiveAccessDescription` and related ASN.1 types.

On SN connections, `DlmsSnConnection` uses parameterized access to discover object metadata when needed. Before performing parameterized access, it checks whether `PARAMETERIZED_ACCESS` is present in the negotiated features; otherwise, it raises an error.

```mermaid
flowchart TD
    Start(["Use Selective/Parameterized Access"]) --> CheckFlags{"Negotiated PARAMETERIZED_ACCESS?"}
    CheckFlags -->|No| Deny["Throw AccessNotAllowedException or IOException"]
    CheckFlags -->|Yes| BuildSpec["Build Variable_Access_Specification with Parameterized_Access"]
    BuildSpec --> SendRead["Send ReadRequest"]
    SendRead --> Parse["Parse ReadResponse structure"]
    Parse --> Done(["Return metadata or perform operation"])
```

**Diagram sources**
- [DlmsSnConnection.java:470-530](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L470-L530)

**Section sources**
- [DlmsSnConnection.java:470-530](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L470-L530)

### SN Support and SnInterfaceClassList
Short Name referencing requires:
- `READ` or `WRITE` conformance flags.
- Optionally `PARAMETERIZED_ACCESS` for dynamic discovery.
- An SN object mapping table maintained by `DlmsSnConnection`.

If an SN object is not yet known, the client can:
1. Query the association object list via parameterized access.
2. Populate the local SN map with base name, class ID, version, and OBIS instance ID pairs.

For static defaults, `SnInterfaceClassList` provides method base name offsets for standard COSEM classes such as Class Register, Extended Register, Demand Register, Clock, Profile Generic, Push Setup, Security Setup, and others. These defaults help resolve short names when the device exposes standard interfaces.

```mermaid
flowchart TD
    Start(["Resolve SN Object"]) --> Lookup["Lookup snObjectMapping"]
    Lookup --> Found{"Found?"}
    Found -->|Yes| UseInfo["Use SnObjectInfo"]
    Found -->|No| TryQuery{"mapIsInitialized?"}
    TryQuery -->|No| Initialize["initializeLnMap()<br/>Read association object list"]
    TryQuery -->|Yes| QuerySingle["getVariableInfo()<br/>Parameterized access query"]
    Initialize --> UpdateMap["Populate snObjectMapping"]
    QuerySingle --> UpdateMap
    UpdateMap --> UseInfo
    UseInfo --> End(["Proceed with SN addressing"])
```

**Diagram sources**
- [DlmsSnConnection.java:573-610](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L573-L610)
- [DlmsSnConnection.java:492-530](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L492-L530)
- [SnInterfaceClassList.java:24-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L24-L162)

**Section sources**
- [DlmsSnConnection.java:492-610](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L492-L610)
- [SnInterfaceClassList.java:24-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L24-L162)

### Well-Known Instance IDs
`WellKnownInstanceIds` defines OBIS identifiers for system objects:
- Current association ID.
- SAP assignment ID.
- Logical device name ID.
- Security setup ID.

These constants are used by higher layers to address system-level objects consistently during association, configuration, and security setup.

**Section sources**
- [WellKnownInstanceIds.java:12-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L12-L33)

### Relationship Between Conformance Levels and COSEM Services
The repository does not define explicit `basic`, `advanced`, or `full` conformance levels as enums or constants. Instead, capabilities are represented by the individual `ConformanceSetting` flags negotiated during association. In practice:
- Basic COSEM interaction typically relies on `GET` and `SET`.
- Advanced features may require `SELECTIVE_ACCESS`, `EVENT_NOTIFICATION`, `ACTION`, various block transfer flags, `GENERAL_PROTECTION`, `DELTA_VALUE_ENCODING`, `DATA_NOTIFICATION`, and `ACCESS`.
- Full functionality generally implies support for most or all flags relevant to the deployment scenario.

Applications should inspect `negotiatedFeatures()` rather than assume a named level exists.

**Section sources**
- [ConformanceSetting.java:24-86](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L24-L86)
- [DlmsConnection.java:870-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L890)

## Dependency Analysis
The following diagram shows how conformance-related components depend on each other during association and SN operations.

```mermaid
graph LR
    Conn["DlmsConnection"] --> Conv["ConformanceSettingConverter"]
    Conn --> Lnc["DlmsLnConnection"]
    Conn --> Snc["DlmsSnConnection"]
    Snc --> SnMap["SnInterfaceClassList"]
    Snc --> WkId["WellKnownInstanceIds"]
    Conn --> Wrp["WrapperPdu"]
    Conn --> Cfg["Settings"]
```

**Diagram sources**
- [DlmsConnection.java:818-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L818-L890)
- [ConformanceSettingConverter.java:19-64](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L19-L64)
- [DlmsSnConnection.java:470-610](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L470-L610)
- [SnInterfaceClassList.java:24-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L24-L162)
- [WellKnownInstanceIds.java:12-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L12-L33)
- [WrapperPdu.java:45-75](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperPdu.java#L45-L75)
- [Settings.java:18-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L18-L53)

**Section sources**
- [DlmsConnection.java:818-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L818-L890)
- [ConformanceSettingConverter.java:19-64](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L19-L64)
- [DlmsSnConnection.java:470-610](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L470-L610)
- [WrapperPdu.java:45-75](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperPdu.java#L45-L75)
- [Settings.java:18-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L18-L53)

## Performance Considerations
- Prefer enabling block transfer flags (`BLOCK_TRANSFER_WITH_*`) only when needed. Unnecessary flags increase the negotiated capability surface and may trigger larger PDUs or additional round-trips if misaligned with device capabilities.
- Use `multipleReferencesAllowed` and list-based GET/SET where supported to reduce overhead. The implementation already falls back to individual GET calls when a single-list GET would exceed the negotiated PDU size.
- For SN deployments, cache the SN object mapping after initialization to avoid repeated association object list queries.
- Tune `responseTimeout` and security suite configuration according to link reliability and device constraints.
- When connecting over constrained links, negotiate smaller PDU sizes explicitly at the transport layer and rely on block transfer where supported.
- New flags such as `GENERAL_PROTECTION`, `GENERAL_BLOCK_TRANSFER`, `DELTA_VALUE_ENCODING`, `DATA_NOTIFICATION`, and `ACCESS` expand the conformance profile; enable them only when the application actually uses their corresponding services.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Conformance Mismatches
- **SN referencing rejected**: If the negotiated features do not include `READ` or `WRITE`, `DlmsSnConnection.validateReferencingMethod()` closes the connection and throws an I/O error indicating wrong referencing method.
- **Parameterized access denied**: If `PARAMETERIZED_ACCESS` is absent, attempts to discover SN objects or use selective access will fail with an access-not-allowed exception or I/O error.
- **Large GET request failure**: If a GET request exceeds `maxSendPduSize`, the implementation either splits the request per attribute or throws a non-fatal exception for single-attribute requests.
- **Transport header mismatch**: `WrapperPdu.validate()` rejects responses whose logical device address differs from the configured logical device ID.
- **New service unavailable**: If the server does not negotiate `GENERAL_PROTECTION`, `GENERAL_BLOCK_TRANSFER`, `DELTA_VALUE_ENCODING`, `DATA_NOTIFICATION`, or `ACCESS`, applications attempting to use those services must fall back to supported alternatives.

```mermaid
flowchart TD
    Start(["Symptom"]) --> Symptom{"Symptom"}
    Symptom --> SnReject["SN referenced but READ/WRITE missing"]
    Symptom --> ParamDenied["Parameterized access denied"]
    Symptom --> LargeGet["GET too large for PDU"]
    Symptom --> HeaderMismatch["WrapperPDU destination mismatch"]
    Symptom --> NewServiceMissing["New service not negotiated"]
    SnReject --> FixSn["Ensure READ or WRITE in negotiated features"]
    ParamDenied --> FixParam["Enable PARAMETERIZED_ACCESS or avoid discovery"]
    LargeGet --> FixPdu["Reduce request size or enable block transfer"]
    HeaderMismatch --> FixAddr["Verify logicalDeviceId in Settings"]
    NewServiceMissing --> FixFallback["Avoid unsupported service or negotiate compatible capabilities"]
```

**Diagram sources**
- [DlmsSnConnection.java:640-660](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L640-L660)
- [DlmsSnConnection.java:470-530](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L470-L530)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [WrapperPdu.java:45-75](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperPdu.java#L45-L75)

**Section sources**
- [DlmsSnConnection.java:470-660](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L470-L660)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [WrapperPdu.java:45-75](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperPdu.java#L45-L75)

### Compatibility and Fallback Strategies
- **Different conformance capabilities**: Inspect `negotiatedFeatures()` after association and adapt the application logic. For example:
  - If `BLOCK_TRANSFER_WITH_GET_OR_READ` is absent, avoid relying on data block responses for large reads.
  - If `SELECTIVE_ACCESS` is absent, avoid using selective access descriptors.
  - If `PARAMETERIZED_ACCESS` is absent, preconfigure SN mappings or avoid dynamic discovery.
  - If `GENERAL_PROTECTION` is absent, avoid relying on general protection mechanisms.
  - If `DELTA_VALUE_ENCODING` is absent, handle full values rather than assuming delta-encoded payloads.
  - If `DATA_NOTIFICATION` is absent, implement polling or alternative event delivery.
  - If `ACCESS` is absent, avoid calling the access service and use GET/SET instead.
- **Fallback to simpler services**: When advanced services are unavailable, fall back to basic GET/SET and manual data chunking at the application layer if necessary.
- **Security and authentication compatibility**: Ensure the security suite and authentication mechanism match between client and server. The association path handles HLS steps after conformance negotiation.

**Section sources**
- [DlmsConnection.java:870-890](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L870-L890)
- [Settings.java:18-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L18-L53)

### Practical Configuration Examples
Below are practical examples describing how to configure conformance-relevant settings for common scenarios. These are operational patterns derived from the codebase and tests.

- **Basic meter reading over Logical Name**:
  - Use logical name referencing.
  - Expect `GET` and optionally `SET` support.
  - If the meter returns a data block, ensure `BLOCK_TRANSFER_WITH_GET_OR_READ` is negotiated; otherwise, handle large data at the application layer or avoid large attributes.

- **SN-based integration with discovery**:
  - Configure `ReferencingMethod.SHORT`.
  - Ensure the meter negotiates `READ` and/or `WRITE`.
  - Enable `PARAMETERIZED_ACCESS` if you need dynamic SN discovery.
  - Use `SnInterfaceClassList` defaults for standard COSEM classes when explicit mappings are not provided.

- **Event-driven monitoring over SN**:
  - Ensure `INFORMATION_REPORT` is supported for SN connections.
  - Register an event notification listener; integration tests demonstrate information report delivery on SN associations.

- **Security-hardened SN association**:
  - Configure a security suite with an appropriate authentication mechanism and encryption mechanism.
  - Provide matching credentials and system titles.
  - Integration tests show HLS SHA-256 authentication working with SN referencing.

- **Devices requiring general protection and delta encoding**:
  - Ensure `GENERAL_PROTECTION` is negotiated when the device expects general-GLO/GLO ciphering, dedicated ciphering, or general signing.
  - Enable `DELTA_VALUE_ENCODING` only when the application consumes delta-encoded attribute values.

- **Devices supporting data notifications and access service**:
  - Enable `DATA_NOTIFICATION` when the application expects data notification messages rather than only event notifications.
  - Enable `ACCESS` when the application needs to invoke the DLMS access service.

- **High-performance bulk operations**:
  - Enable `GENERAL_BLOCK_TRANSFER` for efficient large data transfers.
  - Use `MULTIPLE_REFERENCES` for service list requests on LN connections.
  - Combine with appropriate block transfer flags for optimal performance.

**Section sources**
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [SnInterfaceClassList.java:24-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L24-L162)
- [Settings.java:18-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L18-L53)

## Conclusion
This implementation models DLMS conformance as a set of bit flags according to Green Book Edition 10 Table 77 rather than predefined conformance levels. The client proposes capabilities through `InitiateRequest`, and the server negotiates them in `InitiateResponse`. The resulting `negotiatedFeatures` drive downstream behavior for block transfer, selective access, event notifications, priority management, SN referencing, general protection, delta value encoding, data notifications, and access service operations.

For robust interoperability:
- Always inspect `negotiatedFeatures()` and adapt operations accordingly.
- Configure SN workflows only when `READ` or `WRITE` is present.
- Use parameterized access and SN mapping carefully, preferring cached mappings after initial discovery.
- Align PDU sizes with device capabilities and prefer block transfer where supported.
- Match security suites and authentication mechanisms between client and server.
- Account for the expanded conformance surface introduced by `GENERAL_PROTECTION`, `GENERAL_BLOCK_TRANSFER`, `DELTA_VALUE_ENCODING` (bit 6), `DATA_NOTIFICATION`, and `ACCESS`, enabling fallback strategies when these capabilities are not shared by both ends.
- Verify that devices support the correct bit positions per Green Book Edition 10, particularly for `DELTA_VALUE_ENCODING` at bit 6 and `MULTIPLE_REFERENCES` at bit 14.

[No sources needed since this section summarizes without analyzing specific files]