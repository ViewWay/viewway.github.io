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

# COSEM Object Development

<cite>
**Referenced Files in This Document**
- [CosemClass.java](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java)
- [CosemInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java)
- [CosemAttribute.java](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java)
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [AttributeAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java)
- [MethodAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java)
- [LogicalDevice.java](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java)
- [DataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [DlmsInvocationContext.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java)
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [SampleClass.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java)
- [SnSampleClass.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java)
- [app SampleClass.java](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java)
- [TestCosemClass.java](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java)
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
This document explains how to implement custom COSEM objects for jDLMS servers. It focuses on the annotation-driven model used to define COSEM classes, attributes, and methods, and on the runtime server infrastructure that resolves OBIS addresses, dispatches GET/SET/ACTION requests, validates types and access modes, and integrates with DLMS security and selective access features.

The key concepts are:
- COSEM class definitions using `@CosemClass`.
- COSEM object instances extending `CosemInterfaceObject` (or `CosemSnInterfaceObject`) and identified by an OBIS address.
- Data attributes exposed through `@CosemAttribute`, with optional type checks, access modes, and selective access selectors.
- Callable methods exposed through `@CosemMethod`, with parameter validation and method-level access control.
- Server-side registration and dispatch via `LogicalDevice` and `DataDirectory`.
- Interceptor-based context inspection and interception through `DlmsInterceptor` and `DlmsInvocationContext`.

## Project Structure
The relevant implementation is split between client-facing public APIs, server-specific APIs under `java-server`, generated ASN.1 models, sample implementations, and integration tests. The core annotations and base classes live in the server API package, while samples demonstrate common patterns.

```mermaid
graph TB
    A["Client or Server Application"] --> B["LogicalDevice<br/>registers COSEM objects"]
    B --> C["DataDirectory<br/>dispatches xDLMS services"]
    C --> D["COSEM Object Instance<br/>extends CosemInterfaceObject"]
    D --> E["@CosemAttribute fields<br/>and get/set handlers"]
    D --> F["@CosemMethod methods<br/>callable actions"]
    C --> G["Security & Access Control<br/>AttributeAccessMode / MethodAccessMode"]
    D --> H["DlmsInterceptor<br/>optional interception"]
```

**Diagram sources**
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [AttributeAccessMode.java:1-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L1-L46)
- [MethodAccessMode.java:1-52](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java#L1-L52)
- [DlmsInvocationContext.java:1-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L1-L137)

**Section sources**
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)

## Core Components
- `@CosemClass`: Declares a Java class as a COSEM class and binds it to a COSEM class ID and version.
- `CosemInterfaceObject`: Base class for all COSEM objects; carries the instance OBIS address and optional interceptor reference.
- `@CosemAttribute`: Exposes a field as a COSEM attribute with an attribute ID, access mode, data type, and optional selective access selectors.
- `@CosemMethod`: Exposes a method as a callable COSEM action with a method ID, parameter type, and access mode.
- `AttributeAccessMode` and `MethodAccessMode`: Enumerations describing read/write and authenticated access restrictions.
- `LogicalDevice`: Logical device container holding registered COSEM objects and conformance/security settings.
- `DataDirectory` and `DataDirectoryImpl`: Server-side registry and dispatcher for COSEM resources, including attribute/method lookup and access validation.
- `DlmsInvocationContext`: Context passed to interceptors for inspecting and controlling xDLMS GET/SET/ACTION invocations.
- `ObisCode`: Immutable representation of COSEM instance addresses, supporting multiple string formats.

**Section sources**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [AttributeAccessMode.java:1-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L1-L46)
- [MethodAccessMode.java:1-52](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java#L1-L52)
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [DlmsInvocationContext.java:1-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L1-L137)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)

## Architecture Overview
The server stack uses annotations to discover COSEM objects, then maps them into internal descriptors that the dispatcher uses to resolve requests by logical device, class ID, instance OBIS address, attribute ID, or method ID.

```mermaid
sequenceDiagram
    participant Client as "DLMS Client"
    participant Server as "DLMS Server"
    participant LD as "LogicalDevice"
    participant DD as "DataDirectoryImpl"
    participant Obj as "CosemInterfaceObject"
    participant Attr as "@CosemAttribute"
    participant Meth as "@CosemMethod"

    Client->>Server: "GET/SET/ACTION request"
    Server->>LD: "Find logical device"
    LD-->>Server: "Registered COSEM objects"
    Server->>DD: "Dispatch service"
    DD->>DD: "Resolve class + instance by OBIS"
    alt Attribute access
        DD->>Obj: "Invoke get/set handler"
        Obj-->>DD: "DataObject or exception"
    else Method invocation
        DD->>Obj: "Invoke annotated method"
        Obj-->>DD: "DataObject or exception"
    end
    DD-->>Server: "Result or error code"
    Server-->>Client: "Response"
```

**Diagram sources**
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)

## Detailed Component Analysis

### COSEM Class Definition with `@CosemClass`
- Purpose: Mark a class as a COSEM class and bind it to a numeric COSEM class ID and version.
- Key fields:
  - `id`: COSEM class ID greater than zero.
  - `version`: COSEM class version, defaulting to zero.
- Usage pattern: Annotate your COSEM class and extend `CosemInterfaceObject` (or `CosemSnInterfaceObject`).

```mermaid
classDiagram
    class CosemClass {
        <<annotation>>
        +int id()
        +int version()
    }
    class CosemInterfaceObject {
        +ObisCode getInstanceId()
        +DlmsInterceptor getInterceptor()
    }
    class SampleClass
    class SnSampleClass

    SampleClass --|> CosemInterfaceObject : "extends"
    SnSampleClass --|> CosemSnInterfaceObject : "extends"
    SampleClass ..> CosemClass : "annotated with @CosemClass"
    SnSampleClass ..> CosemClass : "annotated with @CosemClass"
```

**Diagram sources**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)

**Section sources**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)

### COSEM Object Instances and OBIS Addressing
- `CosemInterfaceObject` stores:
  - `instanceId`: an immutable `ObisCode` identifying the object instance.
  - `interceptor`: optional interceptor chain for xDLMS services.
- OBIS addressing:
  - `ObisCode` supports decimal dot-separated strings and reduced OBIS notation.
  - It exposes byte array accessors and formatted string representations.
- Constructor options accept either a string OBIS or an `ObisCode` instance, optionally with an interceptor.

```mermaid
flowchart TD
    Start(["Create COSEM Object"]) --> ChooseAddress["Choose OBIS address"]
    ChooseAddress --> StringOBIS["String OBIS<br/>e.g. '0.0.0.2.1.255'"]
    ChooseAddress --> ObisObject["ObisCode instance"]
    StringOBIS --> Construct["Construct CosemInterfaceObject subclass"]
    ObisObject --> Construct
    Construct --> StoreId["Store instanceId"]
    StoreId --> Ready(["Ready for registration"])
```

**Diagram sources**
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)

**Section sources**
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)

### Data Attributes with `@CosemAttribute`
- Fields must be of type `DataObject`.
- Required configuration:
  - `id`: Attribute ID greater than one. Attribute ID 1 is reserved for the logical name (OBIS code).
  - Optional:
    - `accessMode`: Restriction such as read-only, write-only, authenticated variants.
    - `type`: Expected `DataObject.Type`; mismatches can be rejected at SET time.
    - `selector`: Selective access descriptor indices enabling selective access when getters/setters support `SelectiveAccessDescription`.
- Handler discovery:
  - Public getter named `getXxx` returning `DataObject`.
  - Public setter named `setXxx` accepting `DataObject`.
  - Optional overloads accepting `SelectiveAccessDescription` and/or connection identifiers for selective access and per-connection logic.
- Error handling:
  - Handlers may throw `IllegalAttributeAccessException` with specific `AccessResultCode` values to indicate validation failures or denied operations.

```mermaid
flowchart TD
    A["Client sends SET for attribute"] --> B["DataDirectoryImpl resolves attribute"]
    B --> C{"Access mode valid?"}
    C -->|No| Deny["Return READ_WRITE_DENIED"]
    C -->|Yes| D{"Type matches?"}
    D -->|No| TypeMismatch["Return TYPE_UNMATCHED"]
    D -->|Yes| E["Invoke set handler"]
    E --> F{"Handler throws exception?"}
    F -->|Yes| G["Map to AccessResultCode"]
    F -->|No| Success["Return SUCCESS"]
```

**Diagram sources**
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [AttributeAccessMode.java:1-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L1-L46)

**Section sources**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [AttributeAccessMode.java:1-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L1-L46)

### Methods with `@CosemMethod`
- Public methods annotated with `@CosemMethod` become callable COSEM actions.
- Configuration:
  - `id`: Method ID greater than zero.
  - `consumes`: Expected parameter type (`DataObject`); omit if no parameter.
  - `accessMode`: Method-level access control (`ACCESS`, `AUTHENTICATED_ACCESS`, `NO_ACCESS`).
- Invocation rules:
  - Parameter is optional; when present, it is a single `DataObject`.
  - Return value may be `DataObject` or void.
  - May throw `IllegalMethodAccessException` with a `MethodResultCode`.
- Dispatch behavior:
  - The dispatcher checks method existence, access mode, and authentication policy before invoking.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant DD as "DataDirectoryImpl"
    participant Obj as "COSEM Object"

    Client->>DD: "ACTION(methodId, parameters)"
    DD->>DD: "Resolve object and method"
    DD->>DD: "Check MethodAccessMode and security policy"
    DD->>Obj: "Invoke method(parameters)"
    Obj-->>DD: "DataObject or exception"
    DD-->>Client: "Response or MethodResultCode"
```

**Diagram sources**
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [MethodAccessMode.java:1-52](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java#L1-L52)

**Section sources**
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [MethodAccessMode.java:1-52](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java#L1-L52)

### Selective Access and Visibility
- Selective access is enabled by providing a non-empty `selector` array in `@CosemAttribute`.
- When selective access is configured, the corresponding getter/setter should accept `SelectiveAccessDescription`.
- The server enforces access based on the selected subset rather than exposing the entire attribute value.

```mermaid
flowchart TD
    Start(["GET/SET with selector"]) --> CheckSel["Check attribute selector"]
    CheckSel --> HasSel{"Selector present?"}
    HasSel -->|No| Normal["Normal attribute access"]
    HasSel -->|Yes| ValidateSel["Validate SelectiveAccessDescription"]
    ValidateSel --> ApplySel["Apply selector to value or write"]
    ApplySel --> Result(["Return filtered result"])
    Normal --> Result
```

**Diagram sources**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [app SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)

**Section sources**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [app SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)

### Data Validation and Error Handling Patterns
- Attribute validation:
  - Use `type` in `@CosemAttribute` to reject incompatible `DataObject` types during SET.
  - Perform additional business validation inside setters; throw `IllegalAttributeAccessException` with appropriate `AccessResultCode`.
- Method validation:
  - Use `consumes` in `@CosemMethod` to validate parameter types.
  - Throw `IllegalMethodAccessException` with `MethodResultCode` for business rule violations.
- Common result codes:
  - `TYPE_UNMATCHED`: Attribute type mismatch.
  - `READ_WRITE_DENIED`: Access denied due to mode or authentication.
  - `OBJECT_UNDEFINED`: Object or method not found.
  - `OTHER_REASON`: Generic failure from application logic.

**Section sources**
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)

### Example COSEM Objects

#### Simple LN Object with GET/SET and Methods
- Demonstrates:
  - Class annotation with `id`.
  - OBIS instance construction.
  - Attribute exposure with type and handler methods.
  - Methods with and without parameters.

```mermaid
classDiagram
    class SampleClass {
        +hello()
        +hello2(DataObject)
        +getD1()
        +setD1(DataObject)
    }
    SampleClass --|> CosemInterfaceObject
    SampleClass ..> CosemClass : "@CosemClass(id=99)"
    SampleClass ..> CosemAttribute : "@CosemAttribute(id=2,type=OCTET_STRING)"
    SampleClass ..> CosemMethod : "@CosemMethod(id=1),(id=2,consumes=OCTET_STRING)"
```

**Diagram sources**
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)

**Section sources**
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)

#### SN Object with Large Octet String and Method
- Demonstrates:
  - Extending `CosemSnInterfaceObject`.
  - Static `ObisCode` instance identifier.
  - Large attribute initialization and method returning `DataObject`.

```mermaid
classDiagram
    class SnSampleClass {
        +hello()
        +setD1(DataObject)
    }
    SnSampleClass --|> CosemSnInterfaceObject
    SnSampleClass ..> CosemClass : "@CosemClass(id=99,version=12)"
    SnSampleClass ..> CosemAttribute : "@CosemAttribute(id=2,type=OCTET_STRING,accessMode=READ_AND_WRITE)"
    SnSampleClass ..> CosemMethod : "@CosemMethod(id=3)"
```

**Diagram sources**
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)

**Section sources**
- [SnSampleClass.java:1-62](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L1-L62)

#### Selective Access Example
- Demonstrates:
  - `selector` usage in `@CosemAttribute`.
  - Overloaded getters/setters accepting `SelectiveAccessDescription`.
  - Read-only attribute exposure.

```mermaid
classDiagram
    class AppSampleClass {
        +hello(Long)
        +hello2(DataObject)
        +getD1(SelectiveAccessDescription)
        +setD1(DataObject, SelectiveAccessDescription, Long)
    }
    AppSampleClass --|> CosemInterfaceObject
    AppSampleClass ..> CosemClass : "@CosemClass(id=99)"
    AppSampleClass ..> CosemAttribute : "@CosemAttribute(id=2,type=OCTET_STRING,selector=1,accessMode=READ_ONLY)"
```

**Diagram sources**
- [app SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)

**Section sources**
- [app SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)

#### Integration Test COSEM Object
- Demonstrates:
  - Multiple attributes of different types.
  - Methods returning `DataObject` or throwing method exceptions.
  - Reusable constants for class ID and OBIS instance ID.

**Section sources**
- [TestCosemClass.java:1-80](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L80)

### Registration and Discovery
- Register COSEM objects with `LogicalDevice.registerCosemObject(...)`.
- The server’s `DataDirectory` implementation resolves:
  - Logical device by ID.
  - COSEM class by class ID.
  - Instance by OBIS address.
  - Attribute by ID or method by ID.

```mermaid
flowchart TD
    Reg["LogicalDevice.registerCosemObject(...)"] --> Registry["Internal registry"]
    Registry --> Resolve["Resolve by logical device + OBIS"]
    Resolve --> Dispatch["Dispatch GET/SET/ACTION"]
```

**Diagram sources**
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)

**Section sources**
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)

### Interceptors and Invocation Context
- Pass a `DlmsInterceptor` to `CosemInterfaceObject` constructors.
- Interceptors receive `DlmsInvocationContext` and can:
  - Inspect target object, member, service type, security policy, and parameters.
  - Modify parameters before invocation.
  - Call `proceed()` to execute the underlying attribute/method access.
  - Return modified results or short-circuit responses.

```mermaid
sequenceDiagram
    participant Server as "Server"
    participant Intc as "DlmsInterceptor"
    participant Ctx as "DlmsInvocationContext"
    participant Target as "COSEM Object"

    Server->>Intc: "intercept(ctx)"
    Intc->>Ctx: "Inspect service type, parameters, policy"
    Intc->>Ctx: "setParameters(newParams) (optional)"
    Intc->>Target: "ctx.proceed()"
    Target-->>Intc: "DataObject or exception"
    Intc-->>Server: "Modified result or exception"
```

**Diagram sources**
- [DlmsInvocationContext.java:1-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L1-L137)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)

**Section sources**
- [DlmsInvocationContext.java:1-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L1-L137)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)

## Dependency Analysis
The following diagram shows the main relationships among COSEM development components:

```mermaid
classDiagram
    class CosemClass
    class CosemInterfaceObject {
        +getInstanceId()
        +getInterceptor()
    }
    class CosemAttribute
    class CosemMethod
    class AttributeAccessMode
    class MethodAccessMode
    class LogicalDevice
    class DataDirectory
    class DataDirectoryImpl
    class DlmsInvocationContext
    class ObisCode

    CosemInterfaceObject --> ObisCode : "uses"
    CosemInterfaceObject --> DlmsInvocationContext : "intercepts"
    LogicalDevice --> CosemInterfaceObject : "registers"
    DataDirectory <|-- DataDirectoryImpl
    DataDirectoryImpl --> CosemInterfaceObject : "dispatches"
    DataDirectoryImpl --> AttributeAccessMode : "validates"
    DataDirectoryImpl --> MethodAccessMode : "validates"
    CosemAttribute --> AttributeAccessMode : "declares"
    CosemMethod --> MethodAccessMode : "declares"
```

**Diagram sources**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [AttributeAccessMode.java:1-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L1-L46)
- [MethodAccessMode.java:1-52](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java#L1-L52)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [DlmsInvocationContext.java:1-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L1-L137)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)

**Section sources**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [DlmsInvocationContext.java:1-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L1-L137)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)

## Performance Considerations
- Attribute type checking is performed by the server dispatcher; use `type` in `@CosemAttribute` to avoid unnecessary conversions in business logic.
- Avoid expensive computations in getters; prefer lazy evaluation or caching where appropriate.
- For large attributes (for example, octet strings), consider selective access to reduce payload size.
- Use interceptors sparingly for cross-cutting concerns like logging or metrics; heavy interception can add overhead.
- Keep method parameters minimal; complex payloads increase serialization and validation costs.

## Troubleshooting Guide
Common issues and resolutions:
- Attribute ID conflicts:
  - Ensure each attribute has a unique ID within its class.
  - Do not use ID 1; it is reserved for the logical name.
- Method ID conflicts:
  - Ensure each method has a unique ID within its class.
- Incorrect attribute type:
  - Set `type` in `@CosemAttribute` to enforce expected `DataObject.Type`.
  - Handle `TYPE_UNMATCHED` in setters by validating inputs early.
- Access denied errors:
  - Verify `accessMode` in `@CosemAttribute` and `accessMode` in `@CosemMethod`.
  - Ensure authentication requirements are met for authenticated modes.
- Method invocation failures:
  - Confirm method signature matches `@CosemMethod.consumes`.
  - Return `DataObject` or void consistently.
- Selective access not applied:
  - Provide non-empty `selector` in `@CosemAttribute`.
  - Implement getter/setter overloads accepting `SelectiveAccessDescription`.

**Section sources**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)

## Conclusion
Implementing custom COSEM objects in jDLMS follows a clear annotation-driven contract:
- Declare the COSEM class with `@CosemClass`.
- Extend `CosemInterfaceObject` (or `CosemSnInterfaceObject`) and assign a stable OBIS address.
- Expose data through `@CosemAttribute` with type constraints, access modes, and optional selective access.
- Implement callable actions with `@CosemMethod`, validating parameters and returning structured results.
- Register objects with `LogicalDevice` and rely on `DataDirectoryImpl` for dispatch, validation, and access control.
- Optionally enhance behavior with `DlmsInterceptor` and `DlmsInvocationContext`.

This approach separates business logic from protocol details while maintaining strict adherence to DLMS semantics for addressing, typing, and access control.