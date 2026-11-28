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

# OBIS Addressing System

<cite>
**Referenced Files in This Document**
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [SelectiveAccessDescription.java](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java)
- [InterfaceClass.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java)
- [RegisterAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/RegisterAttribute.java)
- [DemandRegisterAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/DemandRegisterAttribute.java)
- [StatusMappingAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/StatusMappingAttribute.java)
- [example_addresses.csv](file://src/docs/asciidoc/example_addresses.csv)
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
This document explains the OBIS (Object Identification System) addressing scheme used by DLMS/COSEM, as implemented in this project. It covers:

- The six-field OBIS code structure and its field meanings.
- How to create and validate `ObisCode` values programmatically or from strings.
- How to construct `AttributeAddress` objects for attribute access patterns, including selective access.
- How `CosemResourceDescriptor` describes COSEM resources such as attributes and methods.
- Common OBIS codes for standard metering objects, with examples from the repository.
- Method parameter addressing using related classes.
- Practical guidance for parsing existing OBIS strings and constructing new ones.
- Troubleshooting common addressing errors.

The focus is on making these concepts accessible while remaining precise about the implementation in this codebase.

## Project Structure
The OBIS addressing system lives at the core of the public API:

- `ObisCode` represents a six-byte DLMS object instance identifier and supports multiple construction formats.
- `CosemResourceDescriptor` is the abstract base for COSEM resource descriptions.
- `AttributeAddress` extends the descriptor to describe attribute access, including optional selective access filters.
- Attribute enums under `interfaceclass.attribute` define logical names and attribute indices for standard COSEM interfaces.
- `InterfaceClass` defines COSEM class identifiers and IDs used with OBIS instances.
- Example addresses are documented in an AsciiDoc CSV file.

```mermaid
graph TB
  ObisCode["ObisCode<br/>Six-field OBIS address"] --> CosemResourceDescriptor["CosemResourceDescriptor<br/>Base descriptor"]
  CosemResourceDescriptor --> AttributeAddress["AttributeAddress<br/>Attribute access + optional selection"]
  InterfaceClass["InterfaceClass<br/>COSEM class ID mapping"] --> AttributeAddress
  AttributeAddress --> SelectiveAccessDescription["SelectiveAccessDescription<br/>Optional attribute filter"]
  RegisterAttribute["RegisterAttribute<br/>LOGICAL_NAME, VALUE, SCALER_UNIT"] --> AttributeAddress
  DemandRegisterAttribute["DemandRegisterAttribute<br/>CURRENT_AVERAGE_VALUE, STATUS, etc."] --> AttributeAddress
  StatusMappingAttribute["StatusMappingAttribute<br/>STATUS_WORD, MAPPING_TABLE"] --> AttributeAddress
  ExampleAddresses["example_addresses.csv<br/>SAP_ASSIGNMENT, ASSOCIATION_LN"] --> InterfaceClass
```

**Diagram sources**
- [ObisCode.java:70-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L70-L150)
- [CosemResourceDescriptor.java:12-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L12-L67)
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)
- [InterfaceClass.java:25-43](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L25-L43)
- [RegisterAttribute.java:12-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/RegisterAttribute.java#L12-L54)
- [DemandRegisterAttribute.java:12-59](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/DemandRegisterAttribute.java#L12-L59)
- [StatusMappingAttribute.java:12-52](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/StatusMappingAttribute.java#L12-L52)
- [example_addresses.csv:1-4](file://src/docs/asciidoc/example_addresses.csv#L1-L4)

**Section sources**
- [ObisCode.java:70-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L70-L150)
- [CosemResourceDescriptor.java:12-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L12-L67)
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)
- [InterfaceClass.java:25-43](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L25-L43)
- [RegisterAttribute.java:12-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/RegisterAttribute.java#L12-L54)
- [DemandRegisterAttribute.java:12-59](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/DemandRegisterAttribute.java#L12-L59)
- [StatusMappingAttribute.java:12-52](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/StatusMappingAttribute.java#L12-L52)
- [example_addresses.csv:1-4](file://src/docs/asciidoc/example_addresses.csv#L1-L4)

## Core Components
This section summarizes the main types involved in OBIS and COSEM addressing.

### OBIS Code
An OBIS code identifies a COSEM object instance. In this implementation, it is stored as six bytes. Valid forms include:

- Six decimal numbers separated by periods, for example `1.1.1.8.0.255`.
- Reduced OBIS form with optional leading fields, for example `1-b:8.29.0*2`.
- Raw byte array of length six.
- Individual integer fields A through F, each validated to be within `0..255`.

Key behaviors:

- Construction validates that all provided integers are in range `0..255`; otherwise, an `IllegalArgumentException` is thrown.
- Parsing a reduced OBIS string uses a regular expression and fills missing fields according to the constructor logic; field F defaults to `255` when omitted.
- Accessors expose decoded components such as medium and channel.
- Serialization helpers provide short OBIS, hex, decimal, and full byte representations.

Common practical OBIS patterns seen in this codebase include:

- Logical names starting with `0.0.40.0.0.255` for association-related objects.
- Logical names starting with `0.0.41.0.0.255` for SAP assignment tables.
- Security-related logical names constructed with class `43`, varying instance index, and final field `255`.

**Section sources**
- [ObisCode.java:70-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L70-L150)
- [ObisCode.java:201-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L201-L255)
- [SecurityUtils.java:93-114](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L93-L114)
- [example_addresses.csv:1-4](file://src/docs/asciidoc/example_addresses.csv#L1-L4)

### CosemResourceDescriptor
`CosemResourceDescriptor` is the abstract base describing any COSEM resource:

- Holds class ID, instance ID (`ObisCode`), and resource ID (attribute index or method index).
- Exposes getters for class ID, instance ID, and resource ID.
- Declares an abstract method for converting itself into an ASN.1 descriptor type.

This abstraction allows both attribute and method addressing to share a consistent model.

**Section sources**
- [CosemResourceDescriptor.java:12-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L12-L67)

### AttributeAddress
`AttributeAddress` specializes the descriptor for attribute access:

- Extends `CosemResourceDescriptor`.
- Adds an optional `SelectiveAccessDescription` to filter part of an attribute during GET operations.
- Provides constructors accepting:
  - Class ID, OBIS instance ID, attribute ID, and optional selective access.
  - Class ID, string instance ID, attribute ID, and optional selective access.
  - An `AttributeClass` enum constant plus instance ID and optional selective access.
- Converts itself into a COSEM attribute descriptor containing class ID, object instance ID, and attribute index.

Use `AttributeAddress` whenever you need to read or write a specific attribute of a COSEM object.

**Section sources**
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)

### SelectiveAccessDescription
Selective access narrows the result of a GET operation:

- Takes an access selector and an access parameter.
- Validates the selector to be in range `0..255`.
- The access parameter is a general `DataObject`; validity of the combination depends on the target COSEM object.

It is optional. Passing `null` means read the full attribute.

**Section sources**
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)

### Standard Attribute Enums
Standard COSEM interfaces define their attributes as enums implementing `AttributeClass`:

- `RegisterAttribute`: logical name, value, scaler-unit.
- `DemandRegisterAttribute`: current average value, last average value, scaler-unit, status, capture time, start time, period, number of periods.
- `StatusMappingAttribute`: logical name, status word, mapping table.

These enums provide stable attribute indices and link attributes to their interface class.

**Section sources**
- [RegisterAttribute.java:12-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/RegisterAttribute.java#L12-L54)
- [DemandRegisterAttribute.java:12-59](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/DemandRegisterAttribute.java#L12-L59)
- [StatusMappingAttribute.java:12-52](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/StatusMappingAttribute.java#L12-L52)

## Architecture Overview
At runtime, addressing flows from high-level descriptors down to COSEM APDU structures:

```mermaid
sequenceDiagram
    participant App as "Application Code"
    participant Descriptor as "CosemResourceDescriptor"
    participant AttrAddr as "AttributeAddress"
    participant Select as "SelectiveAccessDescription"
    participant Asn1 as "ASN.1 Descriptor"

    App->>AttrAddr: "Construct with classId, obisInstanceId, attributeId"
    App->>Select: "Optionally construct selector and parameter"
    AttrAddr->>Descriptor: "Inherit classId, instanceId, id"
    AttrAddr->>Asn1: "Convert to Cosem_Attribute_Descriptor"
    Select-->>AttrAddr: "Optional filter applied later"
```

**Diagram sources**
- [CosemResourceDescriptor.java:12-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L12-L67)
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)

## Detailed Component Analysis

### OBIS Address Fields
OBIS addresses are six fields. While the implementation stores them as six bytes, the public API exposes meaningful decoding and formatting helpers.

| Field | Name | Meaning | Valid Values | Notes |
|---|---|---|---:|---|
| A | Medium | Physical medium or device family | `0..255` | Decoded to `Medium` enumeration where known. |
| B | Channel | Subchannel or logical channel | `0..255` | Often zero for top-level logical names. |
| C | Object Type | High-level object category | `0..255` | Combined with D and E to identify data object categories. |
| D | Instance Category | Specific data category | `0..255` | For example, registers, demand registers, status mappings. |
| E | Instance Number | Instance within the category | `0..255` | Zero often means “global” or default instance. |
| F | Unit | Optional unit suffix | `0..255` | When omitted in reduced OBIS, defaults to `255`. |

Practical examples from this codebase:

- Association logical name: `0.0.40.0.0.255`.
- SAP assignment logical name: `0.0.41.0.0.255`.
- Security setup logical name pattern: class `43`, variable instance index, final field `255`.

These examples appear in the documentation CSV and security utilities.

**Section sources**
- [ObisCode.java:110-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L110-L150)
- [ObisCode.java:213-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L213-L255)
- [example_addresses.csv:1-4](file://src/docs/asciidoc/example_addresses.csv#L1-L4)
- [SecurityUtils.java:93-114](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L93-L114)

### Creating and Validating ObisCode
There are several ways to create an `ObisCode`:

| Constructor | Parameters | Validation Rules | Output Formats |
|---|---|---|---|
| Integer fields | `byteA`, `byteB`, `byteC`, `byteD`, `byteE`, `byteF` | Each must be in `0..255`; otherwise throws `IllegalArgumentException`. | Decimal string, short OBIS, hex string, raw bytes. |
| String decimal | `"A.B.C.D.E.F"` | Splits on periods and parses six integers; validation performed by shared converter. | Decimal string, short OBIS, hex string, raw bytes. |
| String reduced OBIS | `"A-B:C.D.E.*F"` | Matches internal OBIS pattern; missing field F defaults to `255`. | Decimal string, short OBIS, hex string, raw bytes. |
| Byte array | `byte[6]` | Length must be exactly six. | Decimal string, short OBIS, hex string, raw bytes. |

Recommended approach:

- Use integer-field constructors for explicit, safe creation.
- Use string constructors only when parsing external input; validate the source format first if possible.
- Use `medium()` and `channel()` to inspect semantic parts of the address.
- Use `asShortObisCodeString()`, `asHexCodeString()`, `asDecimalString()`, and `bytes()` for serialization.

**Section sources**
- [ObisCode.java:70-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L70-L150)
- [ObisCode.java:201-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L201-L255)

### Constructing AttributeAddress
`AttributeAddress` combines three pieces of information:

1. **Object reference**: the COSEM class ID.
2. **Instance ID**: an `ObisCode` identifying the object instance.
3. **Attribute index**: which attribute to access.

Additional options:

- You can pass an `AttributeClass` enum instead of separate class ID and attribute ID.
- You can attach a `SelectiveAccessDescription` to restrict what part of the attribute is returned.

Common construction patterns:

- Read full attribute: pass `null` for selective access.
- Read subset of attribute: construct `SelectiveAccessDescription(selector, parameter)` and pass it to `AttributeAddress`.
- Use predefined attribute enums for readability and correctness.

Example patterns in this codebase:

- Reading association object lists and access rights using `AssociationSnAttribute` constants.
- Building attribute addresses from parsed OBIS strings in command-line processors.

**Section sources**
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)

### Using CosemResourceDescriptor
`CosemResourceDescriptor` centralizes the addressing model:

- `getClassId()` returns the COSEM class identifier.
- `getInstanceId()` returns the OBIS instance identifier.
- `getId()` returns the attribute index or method index depending on the concrete subclass.
- `toDescriptor()` converts the descriptor into an ASN.1 representation for wire encoding.

For attributes, `AttributeAddress` implements this conversion to produce a COSEM attribute descriptor.

**Section sources**
- [CosemResourceDescriptor.java:12-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L12-L67)
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)

### Common OBIS Codes for Standard Metering Objects
This repository documents two important logical names:

| COSEM Class | Logical Name | Attribute Index | Description |
|---|---:|---:|---|
| `ASSOCIATION_LN` | `0.0.40.0.0.255` | `object_list` = 2 | List of visible COSEM objects. |
| `SAP_ASSIGNMENT` | `0.0.41.0.0.255` | `SAP_assignment_list` = 2 | List of logical devices and their SAP addresses. |

Other commonly referenced patterns:

- Register value: class `REGISTER`, attribute `VALUE`.
- Current demand: class `DEMAND_REGISTER`, attributes such as `CURRENT_AVERAGE_VALUE` and `STATUS`.
- Status indicators: class `STATUS_MAPPING`, attributes such as `STATUS_WORD`.

These are supported by the `InterfaceClass` constants and attribute enums.

**Section sources**
- [example_addresses.csv:1-4](file://src/docs/asciidoc/example_addresses.csv#L1-L4)
- [InterfaceClass.java:25-43](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L25-L43)
- [RegisterAttribute.java:12-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/RegisterAttribute.java#L12-L54)
- [DemandRegisterAttribute.java:12-59](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/DemandRegisterAttribute.java#L12-L59)
- [StatusMappingAttribute.java:12-52](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/StatusMappingAttribute.java#L12-L52)

### Method Parameter Addressing
Method addressing shares the same descriptor model but targets a method index rather than an attribute index. In this codebase, method addressing appears through classes that accept:

- Class ID.
- OBIS instance ID.
- Method index.
- Optional method parameters.

This mirrors attribute addressing, except the resource ID refers to a method rather than an attribute. The same `ObisCode` and `CosemResourceDescriptor` concepts apply.

**Section sources**
- [CosemResourceDescriptor.java:12-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L12-L67)

### Selective Access Patterns
Selective access lets you request a subset of an attribute. Typical steps:

1. Create an `AttributeAddress` for the target attribute.
2. If needed, create a `SelectiveAccessDescription` with a valid selector and parameter.
3. Pass the selective description into the `AttributeAddress` constructor.
4. Use the resulting address for GET operations.

Constraints:

- Selector must be in `0..255`.
- The parameter type and meaning depend on the COSEM object’s specification.
- Passing `null` reads the entire attribute.

**Section sources**
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)

### Parsing and Constructing OBIS Strings
Parsing strategy:

- Prefer explicit integer-field constructors when constructing programmatically.
- Use the string constructor for reduced OBIS or decimal OBIS strings.
- Validate inputs before calling constructors when the source is untrusted.
- Use serialization helpers to convert back to short OBIS, decimal, or hex forms.

Construction strategy:

- Start with the logical name or OBIS string from device documentation.
- Convert it to `ObisCode`.
- Combine it with the correct class ID and attribute index to build `AttributeAddress`.
- Add selective access only when the target attribute supports filtering.

**Section sources**
- [ObisCode.java:70-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L70-L150)
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)

## Dependency Analysis
The addressing subsystem has clear boundaries:

- `ObisCode` is independent and immutable once created.
- `CosemResourceDescriptor` depends on `ObisCode`.
- `AttributeAddress` depends on `CosemResourceDescriptor`, `ObisCode`, and optionally `SelectiveAccessDescription`.
- Attribute enums depend on `InterfaceClass` to bind logical names to COSEM class IDs.
- External callers construct addresses and pass them into connection or client APIs.

```mermaid
classDiagram
    class ObisCode {
        +medium()
        +channel()
        +asShortObisCodeString()
        +asHexCodeString()
        +asDecimalString()
        +bytes()
    }

    class CosemResourceDescriptor {
        <<abstract>>
        +getClassId()
        +getInstanceId()
        +getId()
        #toDescriptor()
    }

    class AttributeAddress {
        +getAccessSelection()
        #toDescriptor()
    }

    class SelectiveAccessDescription {
        +getAccessSelector()
        +getAccessParameter()
    }

    class InterfaceClass
    class RegisterAttribute
    class DemandRegisterAttribute
    class StatusMappingAttribute

    CosemResourceDescriptor <|-- AttributeAddress
    AttributeAddress --> ObisCode : "uses"
    AttributeAddress --> SelectiveAccessDescription : "optional"
    AttributeAddress --> InterfaceClass : "uses"
    RegisterAttribute --> InterfaceClass : "binds"
    DemandRegisterAttribute --> InterfaceClass : "binds"
    StatusMappingAttribute --> InterfaceClass : "binds"
```

**Diagram sources**
- [ObisCode.java:70-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L70-L150)
- [CosemResourceDescriptor.java:12-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L12-L67)
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)
- [InterfaceClass.java:25-43](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L25-L43)
- [RegisterAttribute.java:12-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/RegisterAttribute.java#L12-L54)
- [DemandRegisterAttribute.java:12-59](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/DemandRegisterAttribute.java#L12-L59)
- [StatusMappingAttribute.java:12-52](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/StatusMappingAttribute.java#L12-L52)

**Section sources**
- [ObisCode.java:70-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L70-L150)
- [CosemResourceDescriptor.java:12-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L12-L67)
- [AttributeAddress.java:14-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L14-L162)
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)
- [InterfaceClass.java:25-43](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L25-L43)
- [RegisterAttribute.java:12-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/RegisterAttribute.java#L12-L54)
- [DemandRegisterAttribute.java:12-59](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/DemandRegisterAttribute.java#L12-L59)
- [StatusMappingAttribute.java:12-52](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/StatusMappingAttribute.java#L12-L52)

## Performance Considerations
- OBIS parsing uses regular expressions only when constructing from reduced OBIS strings. Prefer prevalidated numeric inputs for tight loops.
- `ObisCode` is immutable, so instances can be reused safely across addresses.
- `AttributeAddress` conversions to ASN.1 descriptors are lightweight and should not dominate throughput compared to network I/O.
- Avoid unnecessary string conversions; reuse `bytes()` when passing OBIS data into lower layers.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common OBIS Errors
| Symptom | Likely Cause | Resolution |
|---|---|---|
| `IllegalArgumentException` during OBIS construction | One or more integer fields outside `0..255`. | Clamp or validate each field before constructing `ObisCode`. |
| `IllegalArgumentException` for wrong OBIS length | Passed byte array is not length six. | Ensure the buffer contains exactly six bytes. |
| Invalid reduced OBIS string | String does not match expected pattern. | Normalize or validate the string before parsing; prefer decimal six-field form. |
| Unexpected default unit field | Omitted field F in reduced OBIS. | Remember that omitted field F defaults to `255`. |
| Wrong attribute or class | Incorrect class ID or attribute index. | Use `AttributeClass` enums and `InterfaceClass` constants. |
| Selective access rejected | Selector out of range or unsupported combination. | Keep selector in `0..255` and consult the target COSEM object specification. |

### Debugging Steps
1. Inspect the OBIS bytes with `bytes()` and compare with device documentation.
2. Use `asShortObisCodeString()` and `asDecimalString()` to verify human-readable forms.
3. Check `medium()` and `channel()` to confirm semantic interpretation of the first two fields.
4. Verify the COSEM class ID against `InterfaceClass`.
5. Confirm the attribute index against the relevant `AttributeClass` enum.
6. If selective access is used, validate the selector and parameter type separately.

**Section sources**
- [ObisCode.java:70-150](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L70-L150)
- [ObisCode.java:201-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L201-L255)
- [SelectiveAccessDescription.java:12-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L12-L75)
- [InterfaceClass.java:25-43](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L25-L43)
- [RegisterAttribute.java:12-54](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/RegisterAttribute.java#L12-L54)
- [DemandRegisterAttribute.java:12-59](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/DemandRegisterAttribute.java#L12-L59)
- [StatusMappingAttribute.java:12-52](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/StatusMappingAttribute.java#L12-L52)

## Conclusion
The OBIS addressing system in this project centers on `ObisCode`, which encapsulates a six-byte DLMS object instance identifier, and `CosemResourceDescriptor`, which generalizes addressing for attributes and methods. `AttributeAddress` adds attribute-specific semantics and optional selective access filtering. Standard attribute enums and `InterfaceClass` provide stable references to common metering objects. By combining these types, you can reliably construct, validate, serialize, and debug OBIS-based addressing for real meters and DLMS/COSEM devices.

[No sources needed since this section summarizes without analyzing specific files]