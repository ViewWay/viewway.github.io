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

# Attribute Operations

<cite>
**Referenced Files in This Document**
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [SelectiveAccessDescription.java](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java)
- [GetResult.java](file://src/main/java/org/openmuc/jdlms/GetResult.java)
- [AccessResultCode.java](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java)
- [DataObject.java](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [AttributeClass.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeClass.java)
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
This document explains COSEM attribute operations in jDLMS with a focus on:
- Addressing COSEM objects through `AttributeAddress`, OBIS codes, class IDs, instance numbers, and attribute indices.
- Reading attributes with GET operations that return `GetResult` values containing status codes and typed data.
- Writing attributes with SET operations, including selective access control using `SelectiveAccessDescription`.
- Bulk attribute operations for efficient batch processing over both long-name (LN) and short-name (SN) DLMS paths.
- Typical meter attributes such as current demand, total energy consumption, and device status.
- Error handling for access violations, unsupported operations, and type mismatches.
- Performance techniques for large-scale attribute reads and writes.

## Project Structure
The attribute operation flow is implemented across public API classes and internal connection implementations:

```mermaid
graph TB
  subgraph "Public API"
    AA["AttributeAddress"]
    SRD["CosemResourceDescriptor"]
    OC["ObisCode"]
    SAD["SelectiveAccessDescription"]
    GR["GetResult"]
    ARC["AccessResultCode"]
    DO["DataObject"]
  end

  subgraph "Internal"
    DC["DataConverter"]
  end

  subgraph "Transport Paths"
    LNC["DlmsLnConnection"]
    SNC["DlmsSnConnection"]
  end

  AA --> SRD
  AA --> OC
  AA --> SAD
  LNC --> AA
  LNC --> DC
  LNC --> GR
  LNC --> ARC
  SNC --> AA
  SNC --> DC
  SNC --> GR
  SNC --> ARC
  DC --> DO
```

**Diagram sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [DlmsLnConnection.java:1-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L552)
- [DlmsSnConnection.java:1-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L614)

**Section sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsLnConnection.java:1-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L552)
- [DlmsSnConnection.java:1-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L614)

## Core Components
- `AttributeAddress`: Addresses a COSEM object by class ID, OBIS instance ID, and attribute index; optionally carries a `SelectiveAccessDescription`.
- `ObisCode`: Encodes the six-byte OBIS reference used to identify a remote object instance.
- `SelectiveAccessDescription`: Selects a subset of an attribute using a selector index and parameter.
- `GetResult`: Wraps a successful `DataObject` or an `AccessResultCode`.
- `AccessResultCode`: Enumerates DLMS attribute read/write result codes.
- `DataObject`: Type-safe container for COSEM data types returned by GET operations.
- `DataConverter`: Converts between `DataObject` and COSEM ASN.1/A-XDR wire representations.
- `DlmsLnConnection`: Implements LN DLMS GET/SET, bulk lists, block transfer, and selective access.
- `DlmsSnConnection`: Implements SN DLMS READ/WRITE, parameterized access, and method/action calls.

**Section sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [DlmsLnConnection.java:1-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L552)
- [DlmsSnConnection.java:1-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L614)

## Architecture Overview
jDLMS exposes attribute operations through connection implementations that translate `AttributeAddress` and `SetParameter` requests into COSEM PDUs.

```mermaid
sequenceDiagram
  participant Client as "Client Code"
  participant Ln as "DlmsLnConnection"
  participant Sn as "DlmsSnConnection"
  participant Conv as "DataConverter"
  participant Meter as "COSEM Device"

  Client->>Ln: get(priority, List<AttributeAddress>)
  alt Single PDU fits
    Ln->>Meter: GET Request Normal or With List
    Meter-->>Ln: GET Response Normal / With List / DataBlock
    Ln->>Conv: convertPduToGetResult(...)
    Conv-->>Ln: GetResult[]
    Ln-->>Client: List<GetResult>
  else Block transfer needed
    Ln->>Meter: GET Request Next blocks
    loop Until last_block
      Meter-->>Ln: Data Block
      Ln->>Meter: GET Request Next
    end
    Ln->>Conv: decode list from collected blocks
    Ln-->>Client: List<GetResult>
  end

  Client->>Sn: get(priority, List<AttributeAddress>)
  Sn->>Meter: READ Request (Variable_Access_Specification[])
  Meter-->>Sn: READ Response DATA or DATA_ACCESS_ERROR
  Sn->>Conv: convertDataToDataObject(...)
  Sn-->>Client: List<GetResult>
```

**Diagram sources**
- [DlmsLnConnection.java:1-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L552)
- [DlmsSnConnection.java:1-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L614)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)

## Detailed Component Analysis

### Attribute Addressing with AttributeAddress and ObisCode
`AttributeAddress` extends `CosemResourceDescriptor` and stores:
- Class ID of the COSEM object.
- Instance ID as an `ObisCode`.
- Attribute index.
- Optional `SelectiveAccessDescription` for filtering attribute subsets.

Constructors support:
- Numeric class ID plus OBIS string or byte-array instance ID.
- Predefined `AttributeClass` constants for strongly-typed attribute addressing.
- Optional selective access selection.

`ObisCode` parses reduced OBIS strings like `1-b:8.29.0*2` or decimal dot-separated forms into six bytes, providing utilities for medium, channel, short form, hex form, and decimal form.

```mermaid
classDiagram
  class CosemResourceDescriptor {
    +int getClassId()
    +int getId()
    +ObisCode getInstanceId()
    <<abstract>>
  }

  class AttributeAddress {
    +getAccessSelection() SelectiveAccessDescription
    -toDescriptor() Cosem_Attribute_Descriptor
  }

  class ObisCode {
    +bytes() byte[]
    +asShortObisCodeString() String
    +asHexCodeString() String
    +asDecimalString() String
  }

  class SelectiveAccessDescription {
    +getAccessSelector() int
    +getAccessParameter() DataObject
  }

  CosemResourceDescriptor <|-- AttributeAddress
  AttributeAddress --> ObisCode : "uses"
  AttributeAddress --> SelectiveAccessDescription : "optional"
```

**Diagram sources**
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)

**Section sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AttributeClass.java:1-31](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeClass.java#L1-L31)

### GET Operations and GetResult
GET returns a list of `GetResult`. Each result contains:
- `AccessResultCode`: success or error code.
- `DataObject`: payload only when the result code is success; otherwise null.

In LN mode, `DlmsLnConnection.get`:
- Builds a single GET request or a list-based GET request.
- Validates selective access against negotiated features.
- Handles normal responses, list responses, and block-transfer responses.
- Falls back to individual GET calls when the PDU would exceed the maximum send size and multiple references are involved.

In SN mode, `DlmsSnConnection.get`:
- Maps `AttributeAddress` to variable names using the short-name object mapping.
- Supports parameterized access when negotiated.
- Uses READ requests and converts each response to `GetResult`.

```mermaid
flowchart TD
  Start(["GET Entry"]) --> CheckEmpty{"Params empty?"}
  CheckEmpty -->|Yes| ReturnEmpty["Return empty list"]
  CheckEmpty -->|No| BuildPdu["Build GET PDU<br/>Normal or With List"]
  BuildPdu --> SizeCheck{"PDU fits max size?"}
  SizeCheck -->|Yes| SendGet["Send GET Request"]
  SizeCheck -->|No| Fallback{"Multiple references?"}
  Fallback -->|Yes| CallEach["Call GET individually per AttributeAddress"]
  Fallback -->|No| ThrowTooLarge["Throw GET_REQUEST_TOO_LARGE"]
  SendGet --> ResponseType{"Response type"}
  ResponseType -->|Normal| ConvertSingle["Convert to GetResult[]"]
  ResponseType -->|List| ConvertList["Convert list to GetResult[]"]
  ResponseType -->|DataBlock| ReadBlocks["Read data blocks until last_block"]
  ReadBlocks --> DecodeBlocks["Decode collected blocks"]
  ConvertSingle --> Done(["Return List<GetResult>"])
  ConvertList --> Done
  DecodeBlocks --> Done
  CallEach --> Done
  ThrowTooLarge --> EndError(["Exception"])
```

**Diagram sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)

**Section sources**
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)

### SET Operations and Selective Access Control
SET supports:
- Single or multiple `SetParameter` entries.
- Selective access descriptions for narrowing write targets.
- Large-value block transfer when a single value exceeds the maximum PDU size.

In LN mode:
- `createAndSendSetPdu` builds either a normal SET or a list SET.
- If too large for one PDU and there is exactly one parameter, it uses block transfer with `DataBlock_SA`.
- It rejects attribute 0 for SET unless the connection negotiates it.

In SN mode:
- Writes use `WriteRequest` with `Variable_Access_Specification`.
- Parameterized access encodes selector and parameter via `DataConverter`.
- If WRITE is not negotiated, all results become `SCOPE_OF_ACCESS_VIOLATED`.

```mermaid
sequenceDiagram
  participant Client as "Client Code"
  participant Ln as "DlmsLnConnection"
  participant Sn as "DlmsSnConnection"
  participant Conv as "DataConverter"
  participant Meter as "COSEM Device"

  Client->>Ln: set(priority, List<SetParameter>)
  Ln->>Ln: validate attribute 0 and selective access
  Ln->>Conv: convert DataObject -> Data
  alt Fits in one PDU
    Ln->>Meter: SET Normal or SET With List
    Meter-->>Ln: SET Response Normal / With List
    Ln-->>Client: List<AccessResultCode>
  else Too large, single param
    Ln->>Meter: SET With First Datablock
    loop Until last
      Meter-->>Ln: SET Response Datablock
      Ln->>Meter: SET With Datablock
    end
    Ln-->>Client: List<AccessResultCode>
  else Too large, multiple params
    Ln-->>Client: IOException
  end

  Client->>Sn: set(priority, List<SetParameter>)
  Sn->>Sn: map addresses to Variable_Access_Specification
  Sn->>Conv: convert DataObject -> Data
  Sn->>Meter: WRITE Request
  Meter-->>Sn: WRITE Response SUCCESS or DATA_ACCESS_ERROR
  Sn-->>Client: List<AccessResultCode>
```

**Diagram sources**
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)

**Section sources**
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)

### Data Types and Encoding Formats
`DataObject` is the unified client-side representation for COSEM data. Supported kinds include:
- Primitives: boolean, bit string, integers, unsigned integers, floats, BCD.
- Strings: octet string, visible string, UTF-8 string.
- Temporal: date, time, date-time.
- Complex: arrays, structures, compact arrays.
- Enumeration-like values through enumerators.

`DataConverter` performs:
- Decoding from COSEM `Data` PDUs to `DataObject`.
- Encoding `DataObject` values back to COSEM `Data` for SET and parameterized access.
- Handling of compact array type descriptors and nested structures.

```mermaid
flowchart TD
  InPdu["COSEM Data PDU"] --> Decode["DataConverter.convertDataToDataObject"]
  Decode --> Branch{"Choice"}
  Branch -->|Array| ArrayNode["Create DataObject.ARRAY"]
  Branch -->|Structure| StructNode["Create DataObject.STRUCTURE"]
  Branch -->|Bool| BoolNode["Create DataObject.BOOLEAN"]
  Branch -->|BitString| BitNode["Create DataObject.BIT_STRING"]
  Branch -->|Numbers| NumNode["Create numeric DataObject"]
  Branch -->|Strings| StrNode["Create string DataObject"]
  Branch -->|Temporal| TimeNode["Create temporal DataObject"]
  Branch -->|CompactArray| CompNode["Create DataObject.COMPACT_ARRAY"]
  Branch -->|Null| NullNode["Create DataObject.NULL_DATA"]
  NumNode --> Out["DataObject"]
  ArrayNode --> Out
  StructNode --> Out
  BoolNode --> Out
  BitNode --> Out
  StrNode --> Out
  TimeNode --> Out
  CompNode --> Out
  NullNode --> Out
```

**Diagram sources**
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)

**Section sources**
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)

### Bulk Attribute Operations
Bulk operations improve throughput by reducing round trips:
- LN GET supports single-request lists and block transfer.
- LN SET supports single-request lists and block transfer for oversized values.
- SN READ/WRITE supports multiple references when negotiated.

Guidelines:
- Prefer sending multiple `AttributeAddress` entries in one call when supported.
- Avoid mixing large payloads with many parameters in LN SET because oversized multi-parameter SET is rejected.
- Use high-priority flags only when necessary, as they affect invoke-ID assignment.

**Section sources**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)

### Examples of Standard Meter Attributes
Typical standard meter attributes can be addressed using:
- Logical device interface: class ID for logical device, OBIS instance ID for the logical device, and attribute indices for device status, model information, and manufacturer-specific data.
- Advanced metering interface: class ID for AMI, OBIS instance ID for the AMI profile, and attribute indices for registers such as current demand and accumulated energy.
- Utility metering interface: class ID for utility metering, OBIS instance ID for the active register group, and attribute indices for total active energy import/export.

Practical patterns:
- Construct an `ObisCode` from a reduced OBIS string or decimal form.
- Use an `AttributeClass` constant where available for well-known attributes.
- Wrap the address in `AttributeAddress` and pass it to `get(...)`.
- For writing configuration or calibration data, wrap the address and value in `SetParameter` and pass them to `set(...)`.

These examples describe usage patterns rather than hard-coded values; adapt class IDs, OBIS codes, and attribute indices to the target meter’s data dictionary.

**Section sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [AttributeClass.java:1-31](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeClass.java#L1-L31)

### Error Handling
Common outcomes:
- Successful reads return `GetResult.requestSuccessful()` true with non-null `DataObject`.
- Access violations return `AccessResultCode.READ_WRITE_DENIED` or `SCOPE_OF_ACCESS_VIOLATED`.
- Undefined objects return `AccessResultCode.OBJECT_UNDEFINED`.
- Unsupported operations may throw `IllegalArgumentException` for invalid selectors or unsupported selective access.
- Network timeouts raise `ResponseTimeoutException`.
- Oversized LN GET with multiple references raises `NonFatalJDlmsException`.
- Oversized LN SET with multiple parameters throws `IOException`.

Best practices:
- Always check `GetResult.resultCode()` before reading `resultData`.
- Handle `AccessResultCode` explicitly for denial and undefined-object cases.
- Catch protocol-level exceptions for timeout and malformed responses.
- Validate selective access selectors and parameters according to IEC 62056-6-2.

**Section sources**
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)

## Dependency Analysis
```mermaid
graph LR
  AA["AttributeAddress"] --> SRD["CosemResourceDescriptor"]
  AA --> OC["ObisCode"]
  AA --> SAD["SelectiveAccessDescription"]
  LNC["DlmsLnConnection"] --> AA
  LNC --> DC["DataConverter"]
  LNC --> GR["GetResult"]
  LNC --> ARC["AccessResultCode"]
  SNC["DlmsSnConnection"] --> AA
  SNC --> DC
  SNC --> GR
  SNC --> ARC
  DC --> DO["DataObject"]
```

**Diagram sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsLnConnection.java:1-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L552)
- [DlmsSnConnection.java:1-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L614)
- [DataConverter.java:1-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L484)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)

Coupling and cohesion:
- `AttributeAddress` has low coupling beyond addressing and optional selective access.
- Connection classes encapsulate transport-specific behavior while delegating serialization to `DataConverter`.
- `DataConverter` is cohesive around type conversion and does not depend on transport details.
- Potential circular dependencies are avoided by keeping ASN.1-generated types and converters separate from public API.

**Section sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsLnConnection.java:1-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L552)
- [DlmsSnConnection.java:1-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L614)
- [DataConverter.java:1-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L484)

## Performance Considerations
- Batch multiple attributes in one call whenever possible.
- Prefer LN GET list mode for moderate-sized batches; fall back to individual calls only when PDU size constraints force it.
- For very large attribute values, rely on LN block transfer or SN block transfer instead of splitting manually.
- Avoid sending oversized multi-parameter LN SET; split into single-parameter block transfers if required.
- Reuse connections and avoid unnecessary re-association to reduce overhead.
- Tune priority flags conservatively; high-priority traffic may impact overall throughput depending on network policies.
- Cache OBIS-to-short-name mappings on the SN path when repeatedly accessing the same objects.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Symptoms and likely causes:
- `requestSuccessful()` false with `OBJECT_UNDEFINED`: wrong class ID, OBIS instance ID, or attribute index.
- `READ_WRITE_DENIED` or `SCOPE_OF_ACCESS_VIOLATED`: insufficient association privileges or missing WRITE conformance.
- `TYPE_UNMATCHED`: requested data type does not match the server’s expected type.
- `SELECTIVE_ACCESS not supported`: connection did not negotiate selective access; remove `SelectiveAccessDescription`.
- `GET_REQUEST_TOO_LARGE`: too many attributes in one LN GET; split into smaller batches.
- `IOException` during LN SET with multiple large parameters: split into single-parameter block transfers.
- `ResponseTimeoutException`: meter unresponsive or network issues; consider retry logic and increased timeouts.

Resolution steps:
- Verify OBIS codes and attribute indices against the meter’s data dictionary.
- Confirm negotiated conformance settings for GET, SET, SELECTIVE_ACCESS, READ, WRITE, and MULTIPLE_REFERENCES.
- Inspect `AccessResultCode` and `MethodResultCode` values for precise failure reasons.
- Reduce batch sizes and isolate problematic attributes.
- Enable logging at the session or transport layer if available to inspect generated PDUs.

**Section sources**
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

## Conclusion
jDLMS models COSEM attribute operations through clear abstractions:
- `AttributeAddress` and `ObisCode` provide robust addressing.
- `GetResult` and `AccessResultCode` unify success and error outcomes.
- `DataObject` and `DataConverter` manage rich COSEM data types and encoding.
- `DlmsLnConnection` and `DlmsSnConnection` implement efficient bulk GET/SET and selective access strategies.

For production systems, prioritize batched operations, handle result codes explicitly, respect negotiated conformance settings, and use block transfer for large values. This approach yields reliable, scalable attribute access across diverse DLMS devices.

[No sources needed since this section summarizes without analyzing specific files]