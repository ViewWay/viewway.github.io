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

# Selective Access

<cite>
**Referenced Files in This Document**
- [SelectiveAccessDescription.java](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [Selective_Access_Descriptor.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java)
- [Cosem_Attribute_Descriptor_With_Selection.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java)
- [CosemAttribute.java](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java)
- [AttributeAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java)
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [MethodAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java)
- [AttributeAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java)
- [GetRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java)
- [SetRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java)
- [ReadRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/ReadRequestProcessor.java)
- [WriteRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java)
- [SelectivAccessServerTest.java](file://src/test/java-server/org/openmuc/jdlms/SelectivAccessServerTest.java)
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
This document explains the selective access functionality in jDLMS, focusing on how fine-grained attribute filtering and permission control extend basic COSEM security suites. It documents the `SelectiveAccessDescription` class, the server-side ASN.1 representation, integration with COSEM object models, and how read, write, and method invocation permissions are configured and enforced. It also covers practical usage patterns, error handling, interaction with authentication mechanisms, performance implications, and common use cases such as time-based access, data masking, and conditional attribute visibility.

## Project Structure
Selective access spans three layers:
- Client-facing API for constructing selective access descriptors and attribute addresses.
- Server-side DLMS protocol processing for GET/SET and SN READ/WRITE services.
- COSEM annotation model that binds attributes and methods to runtime access checks.

```mermaid
graph TB
    ClientAPI["Client API<br/>SelectiveAccessDescription"] --> Address["AttributeAddress"]
    Address --> Protocol["Protocol Processors<br/>LN Get/Set, SN Read/Write"]
    Protocol --> ASN1["ASN.1 Types<br/>Selective_Access_Descriptor,<br/>Cosem_Attribute_Descriptor_With_Selection"]
    Protocol --> COSEM["COSEM Model<br/>CosemAttribute, CosemMethod"]
    COSEM --> Runtime["Runtime Enforcement<br/>AttributeAccessor"]
```

**Diagram sources**
- [SelectiveAccessDescription.java:20-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L20-L75)
- [AttributeAddress.java:20-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L20-L162)
- [Selective_Access_Descriptor.java:20-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L20-L99)
- [Cosem_Attribute_Descriptor_With_Selection.java:20-102](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java#L20-L102)
- [CosemAttribute.java:20-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L20-L120)
- [AttributeAccessor.java:20-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L20-L200)

**Section sources**
- [SelectiveAccessDescription.java:20-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L20-L75)
- [AttributeAddress.java:20-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L20-L162)
- [Selective_Access_Descriptor.java:20-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L20-L99)
- [Cosem_Attribute_Descriptor_With_Selection.java:20-102](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java#L20-L102)
- [CosemAttribute.java:20-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L20-L120)

## Core Components
- `SelectiveAccessDescription`: User-facing descriptor containing an 8-bit selector and a parameter value used to filter or qualify attribute access.
- `AttributeAddress`: Carries the COSEM object address together with an optional `SelectiveAccessDescription`.
- ASN.1 types:
  - `Selective_Access_Descriptor`: Wire format with `access_selector` and `access_parameters`.
  - `Cosem_Attribute_Descriptor_With_Selection`: Attribute descriptor paired with an optional selective access descriptor.
- COSEM annotations:
  - `@CosemAttribute`: Declares attributes, their access mode, type, and allowed selectors.
  - `@CosemMethod`: Declares methods and their access modes.
- Runtime enforcement:
  - `AttributeAccessor`: Executes get/set operations and integrates with interceptors and security policies.

Key responsibilities:
- Build selective access descriptors at the client side.
- Transport them over LN and SN protocols.
- Validate selectors against declared attribute metadata.
- Route access through COSEM getters/setters or field accessors.
- Enforce attribute and method access modes.

**Section sources**
- [SelectiveAccessDescription.java:20-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L20-L75)
- [AttributeAddress.java:20-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L20-L162)
- [Selective_Access_Descriptor.java:20-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L20-L99)
- [Cosem_Attribute_Descriptor_With_Selection.java:20-102](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java#L20-L102)
- [CosemAttribute.java:20-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L20-L120)
- [CosemMethod.java:20-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L20-L98)
- [AttributeAccessor.java:20-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L20-L200)

## Architecture Overview
Selective access flows from client requests through protocol processors into COSEM runtime logic. The following sequence shows the end-to-end path for a GET operation using selective access.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant LN as "LN GetRequestProcessor"
    participant ASN as "ASN.1 Selective_Access_Descriptor"
    participant Dir as "DataDirectory / AttributeAccessor"
    participant COSEM as "COSEM Getter/Field"

    Client->>LN: GET with Cosem_Attribute_Descriptor_With_Selection
    LN->>ASN: Decode access_selection
    LN->>Dir: Resolve object and attribute
    Dir->>COSEM: Invoke getter with SelectiveAccessDescription
    COSEM-->>Dir: DataObject result
    Dir-->>LN: Result
    LN-->>Client: Response (possibly filtered by attribute semantics)
```

**Diagram sources**
- [GetRequestProcessor.java:60-140](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L60-L140)
- [Selective_Access_Descriptor.java:20-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L20-L99)
- [Cosem_Attribute_Descriptor_With_Selection.java:20-102](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java#L20-L102)
- [AttributeAccessor.java:20-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L20-L200)

A similar flow applies to SET and SN READ/WRITE, with per-item results and block transfer handling where applicable.

**Section sources**
- [GetRequestProcessor.java:60-140](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L60-L140)
- [SetRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L60-L160)
- [ReadRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/ReadRequestProcessor.java#L60-L160)
- [WriteRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L60-L160)

## Detailed Component Analysis

### SelectiveAccessDescription
`SelectiveAccessDescription` encapsulates:
- An `accessSelector` in range 0–255.
- An `accessParameter` of type `DataObject`, representing the filter value.

Validation ensures the selector is within bounds; invalid values throw an illegal argument exception during construction. This class is intended for user code and tests to describe attribute selection filters.

Practical implications:
- Use it when the target attribute supports selective access according to IEC 62056-6-2.
- Combine with `AttributeAddress` to attach the descriptor to a specific attribute request.

**Section sources**
- [SelectiveAccessDescription.java:20-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L20-L75)

### AttributeAddress and Selective Access Integration
`AttributeAddress` carries:
- Class ID, instance OBIS code, and attribute ID.
- Optional `SelectiveAccessDescription`.

When the descriptor is null, full attribute access is implied. When present, it signals selective access semantics.

Integration points:
- Client-side builders create attribute addresses with optional selective access.
- Server-side processors construct attribute addresses and pass them into the directory and accessors.

**Section sources**
- [AttributeAddress.java:20-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L20-L162)

### ASN.1 Selective Access Representation
Wire-level selective access uses:
- `Selective_Access_Descriptor`: holds `access_selector` and `access_parameters`.
- `Cosem_Attribute_Descriptor_With_Selection`: pairs a COSEM attribute descriptor with an optional selective access descriptor.

These generated classes encode and decode AXDR payloads consumed by LN GET/SET and SN READ/WRITE processing.

**Section sources**
- [Selective_Access_Descriptor.java:20-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L20-L99)
- [Cosem_Attribute_Descriptor_With_Selection.java:20-102](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java#L20-L102)

### COSEM Attribute Configuration and Selectors
The `@CosemAttribute` annotation configures:
- Attribute ID.
- Access mode via `AttributeAccessMode`.
- Data type expectations.
- Allowed selectors via an integer array.

If an attribute declares selectors, its getter/setter must accept `SelectiveAccessDescription`. The test suite validates valid and invalid configurations, including ambiguous IDs and incorrect method signatures.

Common configuration patterns:
- Declare allowed selectors to constrain which selective access parameters are accepted.
- Set `accessMode` to enforce coarse permissions such as read-only or authenticated read/write.

**Section sources**
- [CosemAttribute.java:20-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L20-L120)
- [AttributeAccessMode.java:20-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L20-L46)
- [SelectivAccessServerTest.java:20-182](file://src/test/java-server/org/openmuc/jdlms/SelectivAccessServerTest.java#L20-L182)

### Method Invocation Permissions
Methods are annotated with `@CosemMethod`, which exposes:
- Method ID.
- Parameter consumption type.
- Access mode via `MethodAccessMode`.

This allows restricting method execution to unauthenticated, any, or authenticated contexts. Selective access primarily targets attributes, but method access can be combined with authentication and authorization policies.

**Section sources**
- [CosemMethod.java:20-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L20-L98)
- [MethodAccessMode.java:20-52](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java#L20-L52)

### Runtime Enforcement and Interceptors
`AttributeAccessor` implements get and set behavior for fields and methods:
- Field accessors perform direct field reads/writes.
- Method-backed accessors delegate to COSEM getter/setter methods.
- Interceptors can wrap calls with additional context, logging, or policy checks.
- Security policy is passed through accessor methods, enabling combination with authentication mechanisms.

Selective access description is propagated into accessor calls so that application logic can interpret selectors and apply fine-grained behavior.

```mermaid
classDiagram
    class AttributeAccessor {
        +get(cosemClassInstance, selectiveAccessDescription, connectionId, securityPolicy)
        +set(newVal, cosemClassInstance, selectiveAccessDescription, connectionId, securityPolicy)
    }

    class FieldAccessor {
        -field
        -cosemAttribute
        +get(...)
        +set(...)
    }

    class MethodSetFieldGetAccessor {
        -fieldAccessor
        -methodAccessor
        +get(...)
        +set(...)
    }

    AttributeAccessor <|-- FieldAccessor
    AttributeAccessor <|-- MethodSetFieldGetAccessor
```

**Diagram sources**
- [AttributeAccessor.java:20-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L20-L200)

**Section sources**
- [AttributeAccessor.java:20-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L20-L200)

### Protocol Processing for Selective Access

#### LN GET with Selective Access
`GetRequestProcessor` handles normal GET and list-based GET, encoding responses and supporting block transfer. It decodes `Cosem_Attribute_Descriptor_With_Selection`, extracts the optional selective access descriptor, and forwards attribute resolution to the data directory and accessors.

```mermaid
flowchart TD
    Start(["GET Request Received"]) --> Decode["Decode Cosem_Attribute_Descriptor_With_Selection"]
    Decode --> HasSel{"Has Selective Access?"}
    HasSel -->|Yes| ResolveSel["Resolve Selective Access Descriptor"]
    HasSel -->|No| ResolveFull["Resolve Full Attribute"]
    ResolveSel --> Accessor["Invoke AttributeAccessor.get()"]
    ResolveFull --> Accessor
    Accessor --> Result["Build Response"]
    Result --> BlockCheck{"Response Size Exceeds Limit?"}
    BlockCheck -->|Yes| BlockTransfer["Block Transfer Flow"]
    BlockCheck -->|No| Send["Send Single APDU"]
    BlockTransfer --> End(["Complete"])
    Send --> End
```

**Diagram sources**
- [GetRequestProcessor.java:60-140](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L60-L140)
- [Cosem_Attribute_Descriptor_With_Selection.java:20-102](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java#L20-L102)

**Section sources**
- [GetRequestProcessor.java:60-140](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L60-L140)

#### LN SET with Selective Access
`SetRequestProcessor` processes normal SET, list SET, and data-block SET. For each attribute, it decodes the selective access descriptor, converts the incoming value, and performs the set operation. Results are returned per item or as block responses.

```mermaid
flowchart TD
    Start(["SET Request Received"]) --> Choice{"Normal/List/Data Block?"}
    Choice -->|Normal| NormalPath["Decode Value and Selective Access"]
    Choice -->|List| ListPath["Iterate Descriptors and Values"]
    Choice -->|Data Block| BlockPath["Reassemble Data Blocks"]
    NormalPath --> ConvertSet["Convert and Set Attribute"]
    ListPath --> ConvertSet
    BlockPath --> ConvertSet
    ConvertSet --> Result["Return Per-Item or Last-Block Result"]
    Result --> End(["Complete"])
```

**Diagram sources**
- [SetRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L60-L160)

**Section sources**
- [SetRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L60-L160)

#### SN READ and WRITE with Selective Access
SN READ/WRITE process `Variable_Access_Specification` items. Parameterized access includes selective access information, while variable name access does not carry selectors. Processors map these to COSEM attribute/method access paths and return per-item results.

```mermaid
flowchart TD
    Start(["SN READ/WRITE Request"]) --> Iterate["Iterate Variable_Access_Specification Items"]
    Iterate --> Type{"Variable Name or Parameterized Access?"}
    Type -->|Variable Name| VarName["Resolve by Name Range"]
    Type -->|Parameterized Access| Param["Extract Parameter and Selective Access"]
    VarName --> Action["Determine ATTRIBUTE or METHOD"]
    Param --> Action
    Action --> Execute["Execute Access with SelectiveAccessDescription"]
    Execute --> Response["Build Per-Item Response"]
    Response --> End(["Complete"])
```

**Diagram sources**
- [ReadRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/ReadRequestProcessor.java#L60-L160)
- [WriteRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L60-L160)

**Section sources**
- [ReadRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/ReadRequestProcessor.java#L60-L160)
- [WriteRequestProcessor.java:60-160](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L60-L160)

## Dependency Analysis
Selective access introduces dependencies between client API, protocol processors, ASN.1 encoders, and COSEM runtime.

```mermaid
graph LR
    SAD["SelectiveAccessDescription"] --> AA["AttributeAddress"]
    AA --> LNP["LN Processors"]
    AA --> SNP["SN Processors"]
    LNP --> ASN1W["Selective_Access_Descriptor"]
    SNP --> ASN1W
    ASN1W --> ADM["Cosem_Attribute_Descriptor_With_Selection"]
    ADM --> DIR["DataDirectory / AttributeAccessor"]
    DIR --> META["@CosemAttribute / @CosemMethod"]
```

**Diagram sources**
- [SelectiveAccessDescription.java:20-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L20-L75)
- [AttributeAddress.java:20-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L20-L162)
- [Selective_Access_Descriptor.java:20-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L20-L99)
- [Cosem_Attribute_Descriptor_With_Selection.java:20-102](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java#L20-L102)
- [CosemAttribute.java:20-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L20-L120)
- [CosemMethod.java:20-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L20-L98)

Coupling and cohesion:
- `SelectiveAccessDescription` is low-coupling and portable across client/server boundaries.
- Protocol processors depend on ASN.1 types and forward to COSEM runtime via accessors.
- COSEM annotations provide declarative constraints validated at registration time.

Potential circular dependencies:
- None observed among the analyzed files; dependency direction is consistently from protocol layer toward COSEM runtime.

External dependencies:
- AXDR encoder/decoder for ASN.1 serialization.
- DLMS security policies integrated via accessor interfaces.

**Section sources**
- [SelectiveAccessDescription.java:20-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L20-L75)
- [AttributeAddress.java:20-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L20-L162)
- [Selective_Access_Descriptor.java:20-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L20-L99)
- [Cosem_Attribute_Descriptor_With_Selection.java:20-102](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Cosem_Attribute_Descriptor_With_Selection.java#L20-L102)
- [CosemAttribute.java:20-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L20-L120)
- [CosemMethod.java:20-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L20-L98)

## Performance Considerations
Selective access adds overhead in several areas:
- Encoding/decoding of `Selective_Access_Descriptor` and `Cosem_Attribute_Descriptor_With_Selection`.
- Validation of selectors against declared attribute metadata.
- Potential extra computation inside getters/setters to interpret selectors and produce filtered results.
- Larger response sizes when selective access returns more data than expected by clients.

Recommendations:
- Minimize complex selector logic in getters; prefer lightweight filtering and rely on COSEM type validation where possible.
- Cache computed subsets if selectors represent recurring partitions.
- Use block transfer wisely; large responses should leverage block mechanisms already implemented in LN GET and SN READ/WRITE.
- Avoid unnecessary object allocations inside high-frequency access paths.
- Keep selectors small and meaningful to reduce parsing and interpretation costs.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- Invalid selector range: Constructing `SelectiveAccessDescription` with a selector outside 0–255 throws an illegal argument exception. Ensure selectors are within the defined range.
- Missing selective access method signature: If `@CosemAttribute` declares selectors, the corresponding getter/setter must accept `SelectiveAccessDescription`; otherwise, registration or invocation may fail.
- Ambiguous attribute IDs: Duplicate attribute IDs in a COSEM class are rejected during setup.
- Selector mismatch: If the client sends a selector not declared by the attribute, the server may deny access or return an appropriate error code.
- Authentication vs selective access: Coarse permissions (`AttributeAccessMode`, `MethodAccessMode`) are checked alongside selective access. A successful selective access check does not bypass authentication requirements.

Diagnostic tips:
- Inspect per-item results in SN READ/WRITE responses to locate failing attributes.
- Review LN block transfer responses for size-related failures.
- Verify that `accessMode` on `@CosemAttribute` and `@CosemMethod` matches the intended security posture.
- Confirm that the DLMS association has established the required authentication level before invoking selective access rules.

**Section sources**
- [SelectiveAccessDescription.java:40-60](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L40-L60)
- [CosemAttribute.java:60-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L60-L120)
- [AttributeAccessMode.java:20-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L20-L46)
- [MethodAccessMode.java:20-52](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java#L20-L52)
- [SelectivAccessServerTest.java:20-182](file://src/test/java-server/org/openmuc/jdlms/SelectivAccessServerTest.java#L20-L182)

## Conclusion
Selective access in jDLMS enables fine-grained control over attribute retrieval and modification beyond basic security suites. Clients express intent through `SelectiveAccessDescription`, which is transported via LN and SN protocols and interpreted by server-side processors. COSEM annotations declare attribute selectors and access modes, and runtime accessors enforce the policies. By combining selective access with authentication mechanisms and well-designed COSEM models, developers can implement time-based access, data masking, and conditional attribute visibility while maintaining predictable performance and robust error handling.

[No sources needed since this section summarizes without analyzing specific files]