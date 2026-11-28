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

# SN (Short Name) Objects

<cite>
**Referenced Files in This Document**
- [SnObjectInfo.java](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [ClientServerSnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java)
- [SnActionProcessor.java](file://src/main/java/org/openmuc/jdlms/app/client/SnActionProcessor.java)
- [AssociationSnAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AssociationSnAttribute.java)
- [WellKnownInstanceIds.java](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java)
- [SnInterfaceClassList.java](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java)
- [CosemSnInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java)
- [SnSampleClass.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java)
- [SnSampleServer.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleServer.java)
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
This document explains Short Name (SN) object support in jDLMS. SN addressing replaces long OBIS-based COSEM addresses with compact 16-bit short names for objects that are frequently accessed, reducing DLMS message size and improving throughput on constrained links.

Key responsibilities covered:
- The `SnObjectInfo` structure used to describe an SN-mapped COSEM object.
- How `DlmsSnConnection` performs SN-aware GET, SET, and method calls.
- Discovery of available SN objects through the Association SN interface.
- Mapping between logical OBIS addresses and short names.
- Practical configuration patterns using the provided samples.
- Compatibility considerations and fallback strategies when a device does not support SN addressing.
- Best practices for selecting objects for SN optimization and monitoring usage.

## Project Structure
The SN feature spans public API classes, internal protocol helpers, server-side object model extensions, sample implementations, and integration tests.

```mermaid
graph TB
    subgraph "Public Client API"
        SnObj["SnObjectInfo"]
        SnConn["DlmsSnConnection"]
    end

    subgraph "Internal Protocol Helpers"
        AssocAttr["AssociationSnAttribute"]
        WellKnown["WellKnownInstanceIds"]
        ClassMap["SnInterfaceClassList"]
    end

    subgraph "Server Object Model"
        CosemSn["CosemSnInterfaceObject"]
        SampleClass["SnSampleClass"]
    end

    subgraph "Samples and Tests"
        SampleServer["SnSampleServer"]
        Itest["ClientServerSnTest"]
        ConsoleScan["SnActionProcessor"]
    end

    SnConn --> AssocAttr
    SnConn --> WellKnown
    SnConn --> ClassMap
    SnObj --> SnConn
    SampleClass --> CosemSn
    SampleServer --> SampleClass
    Itest --> SnConn
    ConsoleScan --> AssocAttr
```

**Diagram sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [AssociationSnAttribute.java:1-53](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AssociationSnAttribute.java#L1-L53)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)
- [SnSampleServer.java:1-143](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleServer.java#L1-L143)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [SnActionProcessor.java:1-171](file://src/main/java/org/openmuc/jdlms/app/client/SnActionProcessor.java#L1-L171)

**Section sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [SnActionProcessor.java:1-171](file://src/main/java/org/openmuc/jdlms/app/client/SnActionProcessor.java#L1-L171)

## Core Components
- `SnObjectInfo`: Immutable description of an SN-mapped COSEM object, including base name, class ID, version, and optional first-method metadata for parameterized method access.
- `DlmsSnConnection`: Connection subclass that translates logical COSEM addresses into SN variable names, manages the mapping cache, and implements SN-specific protocol behavior.
- `AssociationSnAttribute` and `WellKnownInstanceIds`: Constants and well-known identifiers for discovering SN mappings via the Association SN object.
- `SnInterfaceClassList`: Lookup table for default method offsets per COSEM class/version, used during method invocation over SN.
- `CosemSnInterfaceObject`: Server-side base class for SN-enabled COSEM objects; carries the short-name base name and first-method offset.
- Samples and tests: `SnSampleClass`, `SnSampleServer`, `ClientServerSnTest`, and `SnActionProcessor` demonstrate configuration, discovery, and runtime use.

**Section sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [AssociationSnAttribute.java:1-53](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AssociationSnAttribute.java#L1-L53)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)
- [SnSampleServer.java:1-143](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleServer.java#L1-L143)

## Architecture Overview
The SN workflow centers around translating logical COSEM addresses into short variable names at transport time. The client connection maintains an OBIS-to-SN mapping, which can be preconfigured or discovered from the remote device’s Association SN object list.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Conn as "DlmsSnConnection"
    participant Dev as "Remote Device"
    participant Map as "SN Mapping Cache"

    App->>Conn: get(AttributeAddress{classId, obis, attributeId})
    Conn->>Map: resolve(baseName)<br/>lookup(obis)
    alt Known in cache
        Map-->>Conn: SnObjectInfo{baseName, classId, version}
    else Not known
        Conn->>Dev: Read association object list<br/>or filtered lookup
        Dev-->>Conn: List of {baseName, classId, version, instanceId}
        Conn->>Map: put(obis, SnObjectInfo)
    end
    Conn->>Dev: DLMS read with Variable_Access_Specification<br/>variableName = baseName + 8*(attrId-1)
    Dev-->>Conn: Data or error
    Conn-->>App: GetResult
```

**Diagram sources**
- [DlmsSnConnection.java:451-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L451-L670)
- [AssociationSnAttribute.java:1-53](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AssociationSnAttribute.java#L1-L53)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)

## Detailed Component Analysis

### SnObjectInfo: SN Address Descriptor
`SnObjectInfo` captures the information required to address a COSEM object by short name:
- Base name: the 16-bit short name assigned by the device for this object instance.
- Class ID and version: identify the COSEM interface class and revision.
- First method metadata: optional pair indicating the first method index and its offset within the class, needed for parameterized method calls.

It also provides a static helper to retrieve the current LN-to-SN mapping from a connection configured for SN referencing.

```mermaid
classDiagram
    class SnObjectInfo {
        -int baseName
        -int classId
        -int version
        -MethodIdOffsetPair firstMethodIdOffsetPair
        +getBaseName() int
        +getClassId() int
        +getVersion() int
        +getFirstMethodIdOffsetPair() MethodIdOffsetPair
        +retrieveLnSnMappingFrom(connection) Map~ObisCode,SnObjectInfo~
    }
```

**Diagram sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

**Section sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

### DlmsSnConnection: SN-Aware Operations
`DlmsSnConnection` is the central SN runtime component. Responsibilities include:
- Building `Variable_Access_Specification` entries using short variable names derived from `SnObjectInfo`.
- Supporting multiple references in GET/SET when negotiated.
- Implementing parameterized method calls by computing method variable names based on class/method offsets.
- Discovering SN mappings lazily or eagerly from the Association SN object list.
- Handling HLS authentication using well-known association SN method addressing before the mapping is available.

```mermaid
flowchart TD
    Start([Operation Entry]) --> CheckCache["Check SN mapping cache"]
    CheckCache -->|Found| BuildVar["Build variableName = baseName + 8*(id-1)"]
    CheckCache -->|Not Found| Discover["Discover mapping from Association SN"]
    Discover --> UpdateCache["Update mapping cache"]
    UpdateCache --> BuildVar
    BuildVar --> Negotiate["Negotiate features:<br/>READ/WRITE/MULTIPLE_REFERENCES/PARAMETERIZED_ACCESS"]
    Negotiate --> Execute["Send DLMS request<br/>GET/SET/ACTION"]
    Execute --> Result["Return per-item results"]
```

**Diagram sources**
- [DlmsSnConnection.java:201-450](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L450)
- [DlmsSnConnection.java:451-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L451-L670)

Key behaviors:
- Attribute addressing: computes short variable names from base name and attribute ID.
- Method addressing: uses `SnInterfaceClassList.firstMethodPairFor` to compute method variable names via class-specific offsets.
- Mapping discovery: reads the association object list or performs filtered lookups using selector 2 on the object list.
- Validation: rejects connections where neither READ nor WRITE is supported under SN mode.

**Section sources**
- [DlmsSnConnection.java:201-450](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L450)
- [DlmsSnConnection.java:451-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L451-L670)

### Association SN Discovery and Mapping
Discovery relies on the Association SN interface:
- `AssociationSnAttribute.OBJECT_LIST` exposes the list of available SN objects.
- `WellKnownInstanceIds.CURRENT_ASSOCIATION_ID` identifies the current association instance.
- The console processor demonstrates reading both the object list and access rights list together.

```mermaid
sequenceDiagram
    participant CLI as "SnActionProcessor"
    participant Conn as "DlmsSnConnection"
    participant Dev as "Remote Device"

    CLI->>Conn: get(OBJECT_LIST), get(ACCESS_RIGHTS_LIST)
    Conn->>Dev: Read association object list
    Dev-->>Conn: Array of {baseName, classId, version, instanceId}
    Conn-->>CLI: Structured object list
    CLI->>CLI: Parse and display mapping
```

**Diagram sources**
- [SnActionProcessor.java:1-171](file://src/main/java/org/openmuc/jdlms/app/client/SnActionProcessor.java#L1-L171)
- [AssociationSnAttribute.java:1-53](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AssociationSnAttribute.java#L1-L53)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)

**Section sources**
- [SnActionProcessor.java:1-171](file://src/main/java/org/openmuc/jdlms/app/client/SnActionProcessor.java#L1-L171)
- [AssociationSnAttribute.java:1-53](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AssociationSnAttribute.java#L1-L53)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)

### Server-Side SN Objects
Server-side COSEM objects that participate in SN addressing extend `CosemSnInterfaceObject`, providing:
- A short-name base name (`objectName`).
- Instance identifier string.
- First method offset for correct method addressing.

The sample class demonstrates registering an SN-enabled object with a chosen base name and exposing attributes and methods.

```mermaid
classDiagram
    class CosemSnInterfaceObject {
        -int objectName
        -int firstMethodOffset
        +getObjectName() int
        +getFirstMethodOffset() int
    }

    class SnSampleClass {
        +INSTANCE_ID ObisCode
        +setD1(data) void
        +hello() DataObject
    }

    CosemSnInterfaceObject <|-- SnSampleClass
```

**Diagram sources**
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)

**Section sources**
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)

### Method Addressing Over SN
Method calls are implemented by reading through parameterized access. The connection:
- Retrieves `SnObjectInfo` for the target object.
- Looks up the first method index and offset via `SnInterfaceClassList`.
- Computes the method variable name using `baseName + offset + 8*(methodId - firstMethodId)`.
- Sends a parameterized read containing the method parameters.

```mermaid
flowchart TD
    MStart([Method Call]) --> Resolve["Resolve SnObjectInfo"]
    Resolve --> Lookup["Lookup firstMethodPairFor(classId,version)"]
    Lookup --> Compute["Compute method variableName"]
    Compute --> Send["Send parameterized access read"]
    Send --> MEnd([Method Result])
```

**Diagram sources**
- [DlmsSnConnection.java:201-450](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L450)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)

**Section sources**
- [DlmsSnConnection.java:201-450](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L450)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)

### HLS Authentication Under SN
Before the SN mapping is available, the connection uses well-known association SN constants to perform HLS authentication:
- Uses the association base name and IC12 v2 method offsets.
- Sends a parameterized read to the association’s HLS reply method.
- Returns the appropriate method result code.

**Section sources**
- [DlmsSnConnection.java:451-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L451-L670)

### Integration Test Highlights
The integration test validates:
- Per-item result semantics for SN reads and writes.
- Large data streaming and reassembly.
- HLS SHA256 authentication with SN referencing.
- Information report delivery under SN associations.

**Section sources**
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)

## Dependency Analysis
SN functionality depends on:
- Public API types: `SnObjectInfo`, `DlmsSnConnection`.
- Internal protocol helpers: `AssociationSnAttribute`, `WellKnownInstanceIds`, `SnInterfaceClassList`.
- Server-side model: `CosemSnInterfaceObject`.
- Samples and tests demonstrating end-to-end behavior.

```mermaid
graph LR
    SnObj["SnObjectInfo"] --> SnConn["DlmsSnConnection"]
    AssocAttr["AssociationSnAttribute"] --> SnConn
    WellKnown["WellKnownInstanceIds"] --> SnConn
    ClassMap["SnInterfaceClassList"] --> SnConn
    CosemSn["CosemSnInterfaceObject"] --> SampleClass["SnSampleClass"]
    SampleServer["SnSampleServer"] --> SampleClass
    Itest["ClientServerSnTest"] --> SnConn
    ConsoleScan["SnActionProcessor"] --> AssocAttr
```

**Diagram sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [AssociationSnAttribute.java:1-53](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AssociationSnAttribute.java#L1-L53)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)
- [SnSampleServer.java:1-143](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleServer.java#L1-L143)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [SnActionProcessor.java:1-171](file://src/main/java/org/openmuc/jdlms/app/client/SnActionProcessor.java#L1-L171)

**Section sources**
- [DlmsSnConnection.java:451-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L451-L670)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)

## Performance Considerations
Benefits of SN objects compared to full OBIS addressing:
- Bandwidth reduction: 16-bit short names replace longer OBIS-encoded identifiers in COSEM PDU payloads.
- Lower framing overhead: smaller APDU structures reduce serial and network load.
- Faster processing: reduced parsing and validation work on both ends.
- Better batching: SN supports multiple references when negotiated, allowing efficient grouped operations.

Optimization opportunities:
- Preconfigure SN mappings for high-frequency objects to avoid discovery latency.
- Favor batched GET/SET operations when possible.
- Use SN only for stable, frequently accessed objects to minimize mapping churn.
- Monitor per-object access frequency to refine the SN set over time.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:
- Wrong referencing method: If the device does not support READ or WRITE under SN, the connection will reject SN usage. Ensure the server and client negotiate SN capabilities.
- Unknown object mapping: If an OBIS is not found in the SN mapping cache, the connection attempts discovery. If discovery fails, verify the Association SN object list is accessible and the device publishes SN mappings.
- Parameterized actions unsupported: Method calls require PARAMETERIZED_ACCESS. If missing, the connection returns undefined or scope errors. Confirm device conformance.
- Access selection unsupported: Selective access requires PARAMETERIZED_ACCESS negotiation; otherwise it throws an access-not-allowed condition.
- HLS authentication failures: Before SN mapping availability, the connection uses fixed association SN addressing. Verify security suite configuration and system title settings.

Operational checks:
- Validate that the server is built with SN referencing enabled.
- Inspect the returned per-item results for individual attribute/method outcomes.
- Use the console scanner to print available SN objects and their OBIS codes.

**Section sources**
- [DlmsSnConnection.java:451-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L451-L670)
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [SnActionProcessor.java:1-171](file://src/main/java/org/openmuc/jdlms/app/client/SnActionProcessor.java#L1-L171)

## Conclusion
SN objects provide an efficient addressing mechanism in jDLMS by replacing OBIS identifiers with short names for frequently accessed COSEM objects. `SnObjectInfo` describes these mappings, while `DlmsSnConnection` implements SN-aware protocol logic, caching, discovery, and method resolution. Proper configuration, discovery, and lifecycle management enable significant bandwidth savings and performance gains. When devices do not support SN, fall back to standard addressing and ensure compatibility checks are in place.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Configuring SN Object Lists
- Preconfigure a mapping of OBIS to `SnObjectInfo` with base name, class ID, version, and method metadata.
- Provide the mapping to the client builder so the connection can skip discovery for known objects.
- On the server side, register SN-enabled objects extending `CosemSnInterfaceObject` and assign stable base names.

Example paths:
- [SnSampleServer.java:1-143](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleServer.java#L1-L143)
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)

### Using DlmsSnConnection for SN-Aware Operations
- Construct a TCP connection with SN referencing enabled.
- Perform GET/SET with `AttributeAddress` and `SetParameter`; the connection handles SN translation.
- Invoke methods via `MethodParameter`; the connection computes method variable names using class metadata.

Example paths:
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [DlmsSnConnection.java:201-450](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L450)

### Monitoring SN Usage Patterns
- Retrieve the current LN-to-SN mapping from the active connection.
- Log accesses per OBIS to identify hot objects suitable for SN optimization.
- Periodically refresh the mapping if the device updates its SN assignment.

Example path:
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)