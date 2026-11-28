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

# Method Invocation

<cite>
**Referenced Files in This Document**   
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)
- [MethodResultCode.java](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [MethodClass.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/MethodClass.java)
- [DataObject.java](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [ResponseTimeoutException.java](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java)
- [JDlmsException.java](file://src/main/java/org/openmuc/jdlms/JDlmsException.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [ReferencingMethod.java](file://src/main/java/org/openmuc/jdlms/settings/client/ReferencingMethod.java)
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
This document explains how COSEM method invocation works in the project. It focuses on constructing method arguments, encoding parameters for DLMS/COSEM transport, interpreting execution results, and handling errors such as timeouts, parameter validation failures, and authorization problems. It also covers synchronous invocation patterns, timeout behavior, and performance considerations for high-frequency and concurrent calls.

The public API for invoking methods is exposed through `DlmsConnection`, which provides both single-method and batched method call entry points. The implementation splits into logical-network (LN) and short-name (SN) connection variants that use different DLMS services to perform actions.

## Project Structure
The method invocation capability is centered around a small set of types:

- **Method invocation model:**
  - `MethodParameter`: identifies the target object and method and carries the optional method argument.
  - `MethodResult` and `MethodResultCode`: represent the outcome of a method call.
- **Invocation API:**
  - `DlmsConnection`: abstract client API exposing `action(...)`.
  - `DlmsLnConnection`: LN implementation using confirmed ACTION requests.
  - `DlmsSnConnection`: SN implementation using read-based parameterized access when supported.
- **Data modeling:**
  - `DataObject`: generic COSEM data container used for marshalling/unmarshalling method parameters and return values.
  - `DataConverter`: converts between `DataObject` and ASN.1/AXDR COSEM wire types.
- **Transport and error handling:**
  - `Settings.responseTimeout()`: controls response timeouts.
  - `ResponseTimeoutException`, `JDlmsException`: standard exception hierarchy.
  - `APdu`: low-level APDU decoding and security checks.

```mermaid
graph TB
    Client["Client Code"] --> Conn["DlmsConnection"]
    Conn --> LnConn["DlmsLnConnection"]
    Conn --> SnConn["DlmsSnConnection"]
    Conn --> MP["MethodParameter"]
    Conn --> MR["MethodResult"]
    MR --> MRC["MethodResultCode"]
    MP --> CRD["CosemResourceDescriptor"]
    MP --> DC["DataConverter"]
    MP --> DO["DataObject"]
    Conn --> ST["Settings"]
    Conn --> RTE["ResponseTimeoutException"]
    Conn --> JEX["JDlmsException"]
    Conn --> APDU["APdu"]
```

**Diagram sources**
- [DlmsConnection.java:338-403](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L338-L403)
- [DlmsLnConnection.java:265-360](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L265-L360)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataConverter.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L120)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)
- [JDlmsException.java:1-200](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L1-L200)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)

**Section sources**
- [DlmsConnection.java:338-403](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L338-L403)
- [DlmsLnConnection.java:265-360](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L265-L360)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)

## Core Components

### MethodParameter
`MethodParameter` represents one COSEM method invocation. It extends `CosemResourceDescriptor`, so it carries:
- `classId`: COSEM interface class identifier.
- `instanceId`: COSEM instance address (`ObisCode`).
- `id`: method index within the class.
- `param`: optional method argument as a `DataObject`.

It supports several constructors:
- Direct construction with numeric class ID, string or `ObisCode` instance ID, method ID, and optional `DataObject`.
- Construction from a `MethodClass` plus instance ID and optional parameter.

Its `toDescriptor()` produces a `Cosem_Method_Descriptor` suitable for the COSEM protocol.

Key behaviors:
- A null or empty parameter is represented by `DataObject.newNullData()`.
- No built-in per-method type validation occurs in this class; callers should ensure the `DataObject` matches the expected method signature.

**Section sources**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [MethodClass.java:1-35](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/MethodClass.java#L1-L35)

### MethodResult and MethodResultCode
`MethodResult` wraps:
- `resultData`: optional return value as `DataObject`.
- `resultCode`: a `MethodResultCode`.

If `isSuccess()` semantics are not directly available, clients should check whether `resultCode == MethodResultCode.SUCCESS`. In that case, `resultData` may contain the return value; otherwise, it may be `null`.

`MethodResultCode` enumerates COSEM action result codes, including:
- Success
- Hardware fault
- Temporary failure
- Read/write denied
- Object undefined
- Object class inconsistent
- Object unavailable
- Type unmatched
- Scope of access violation
- Data block unavailable
- Long action aborted
- No long action in progress
- Other reason

These codes distinguish protocol-level success from application-level failures and authorization issues.

**Section sources**
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)

### DlmsConnection Action API
`DlmsConnection` exposes:
- `action(MethodParameter)`
- `action(boolean priority, MethodParameter)`
- `action(List<MethodParameter>)`
- `action(boolean priority, List<MethodParameter>)` (abstract)

Single-method convenience methods delegate to the batched version. The abstract method is implemented by LN and SN connection classes.

Important characteristics:
- `priority` indicates whether to send the request with high priority when supported.
- These methods throw `IOException`, possibly including `ResponseTimeoutException`.
- They do not provide cancellation APIs. Cancellation is limited to what the underlying transport or session layer allows.

**Section sources**
- [DlmsConnection.java:338-403](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L338-L403)

### DataModeling and Marshalling
`DataObject` is the central COSEM data container. It supports:
- Null data
- Arrays
- Structures
- Booleans
- Bit strings
- Integers and unsigned integers
- Octet strings
- Compact arrays
- Custom COSEM types via subtypes such as `CosemDate`, `CosemDateTime`, etc.

`DataConverter` converts between `DataObject` and internal COSEM `Data` structures, handling array/structure recursion, compact arrays, enums, and primitive types.

For method invocation:
- Parameters are converted from `DataObject` to COSEM `Data` before transmission.
- Return values are converted from COSEM `Data` back to `DataObject`.

**Section sources**
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataConverter.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L120)

## Architecture Overview

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Conn as "DlmsConnection"
    participant Impl as "DlmsLnConnection or DlmsSnConnection"
    participant Transport as "SessionLayer / Transport"
    participant Meter as "Meter Server"

    Client->>Conn: "action(priority, params)"
    Conn->>Impl: "action(priority, params)"
    alt LN path
        Impl->>Transport: "ACTION_Request"
        Transport->>Meter: "send PDU"
        Meter-->>Transport: "ACTION_Response"
        Transport-->>Impl: "response"
        Impl->>Impl: "decode and convert"
    else SN path
        Impl->>Transport: "ReadRequest with Parameterized_Access"
        Transport->>Meter: "send PDU"
        Meter-->>Transport: "ReadResponse"
        Transport-->>Impl: "response"
        Impl->>Impl: "map to MethodResult"
    end
    Impl-->>Conn: "List<MethodResult>"
    Conn-->>Client: "MethodResult or List<MethodResult>"
```

**Diagram sources**
- [DlmsConnection.java:338-403](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L338-L403)
- [DlmsLnConnection.java:265-360](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L265-L360)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)

## Detailed Component Analysis

### MethodParameter Construction and Validation
Recommended construction approaches:
- Use `MethodParameter(classId, obisCode, methodId)` for methods without parameters.
- Use `MethodParameter(classId, obisCode, methodId, DataObject)` for methods with parameters.
- Use `MethodParameter(methodClass, obisCodeOrStringInstance, DataObject)` when you already have a typed `MethodClass` reference.

Validation rules enforced by the stack include:
- Method index 0 is rejected for action calls.
- For LN, large method parameters can trigger block transfer; if the parameter is null but block transfer is required, an I/O error is raised.
- For SN, method invocation requires READ and PARAMETERIZED_ACCESS conformance; otherwise, all results are returned as scope-of-access violations.

Type safety for parameters is not enforced by `MethodParameter`; callers must construct appropriate `DataObject` values.

```mermaid
flowchart TD
    Start(["Create MethodParameter"]) --> Choose["Choose constructor"]
    Choose -->|No parameters| NoParam["Use DataObject.newNullData()"]
    Choose -->|With parameters| WithParam["Build DataObject<br/>array/structure/primitive"]
    NoParam --> Validate["Validate classId, instanceId, methodId"]
    WithParam --> Validate
    Validate --> Encode["Encoded later during PDU creation"]
    Encode --> End(["Ready for action()"])
```

**Diagram sources**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DlmsLnConnection.java:532-544](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L532-L544)

**Section sources**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [DlmsLnConnection.java:532-544](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L532-L544)

### Synchronous Method Invocation Patterns
All `action(...)` methods are synchronous:
- The calling thread blocks until the meter responds or a timeout occurs.
- There is no explicit cancel operation exposed by the API.
- High-priority requests are supported via the `priority` flag when the device supports priority management.

Timeout handling:
- `Settings.responseTimeout()` configures the timeout used by the response queue.
- On timeout, `ResponseTimeoutException` is thrown.
- Underlying I/O errors raise `JDlmsException` subclasses.

Cancellation:
- Not provided at the `action()` level.
- If a pending multi-PDU action needs to be stopped, the relevant error code is `LONG_ACTION_ABORTED`, indicating the remote side canceled a long action.

```mermaid
sequenceDiagram
    participant App as "Application Thread"
    participant Conn as "DlmsConnection"
    participant Queue as "ResponseQueue"
    participant Meter as "Meter"

    App->>Conn: "action(params)"
    Conn->>Queue: "submit request with timeout"
    Queue->>Meter: "send request"
    alt Response received
        Meter-->>Queue: "response"
        Queue-->>Conn: "resolve"
        Conn-->>App: "MethodResult(s)"
    else Timeout
        Queue-->>Conn: "timeout"
        Conn-->>App: "ResponseTimeoutException"
    end
```

**Diagram sources**
- [DlmsConnection.java:338-403](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L338-L403)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)

**Section sources**
- [DlmsConnection.java:338-403](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L338-L403)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)

### LN vs SN Method Invocation Paths

#### LN Path
- Uses confirmed `ACTION_Request` and `ACTION_Response`.
- Supports:
  - Normal single or list responses.
  - Multi-PDU p-block transfers for large method parameters or large return data.
- Validates that method index is not 0.
- Converts method parameters and return values through `DataConverter`.

#### SN Path
- Uses read-based parameterized access when the server advertises READ and PARAMETERIZED_ACCESS.
- If those capabilities are missing, all method results become scope-of-access violations.
- If multiple references are not allowed, each method is called individually.
- Maps method IDs to variable names using SN object metadata.

```mermaid
flowchart TD
    Params["List<MethodParameter>"] --> CheckSN{"SN mode?"}
    CheckSN -->|Yes| SNCheck["Check READ + PARAMETERIZED_ACCESS"]
    SNCheck -->|Missing| SNFail["Return SCOPE_OF_ACCESS_VIOLATION for all"]
    SNCheck -->|Present| SNPath["Parameterized Access ReadRequest"]
    CheckSN -->|No| LNPath["Confirmed ACTION_Request"]
    LNPath --> LargeParam{"Large parameter?"}
    LargeParam -->|Yes| Blocks["P-block transfer"]
    LargeParam -->|No| Single["Normal or list response"]
    SNPath --> Results["Convert to MethodResult[]"]
    Single --> Results
    Blocks --> Results
```

**Diagram sources**
- [DlmsLnConnection.java:265-360](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L265-L360)
- [DlmsLnConnection.java:532-620](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L532-L620)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)

**Section sources**
- [DlmsLnConnection.java:265-360](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L265-L360)
- [DlmsLnConnection.java:532-620](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L532-L620)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)

### Parameter Marshalling and Unmarshalling
Marshalling:
- `MethodParameter.getParameter()` is passed to `DataConverter.convertDataObjectToData()`.
- For LN, the resulting COSEM `Data` is placed into `Action_Request_Normal` or `Action_Request_With_List`.
- For large parameters, the encoded bytes are split into p-blocks.

Unmarshalling:
- Return values are decoded from COSEM `Data` into `DataObject` via `DataConverter.convertDataToDataObject()`.
- For p-block responses, the stream is decoded and each segment becomes a successful `MethodResult`.

Complex data structures:
- Use `DataObject.newStructureData(...)`, `DataObject.newArrayData(...)`, `DataObject.newCompactArrayData(...)`, and other factory methods.
- Custom COSEM types such as dates and datetimes should be constructed using the appropriate data-type classes.

**Section sources**
- [DlmsLnConnection.java:532-620](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L532-L620)
- [DlmsSnConnection.java:445-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L445-L470)
- [DataConverter.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L120)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)

### Examples of Standard Meter Methods
While this repository does not define dedicated Java wrappers for every standard meter method, you can invoke them using:
- `MethodParameter(classId, obisCode, methodId, parameterData)`
- Or `MethodParameter(methodClass, obisCode, parameterData)` where `methodClass` is a typed COSEM method constant.

Typical scenarios include:
- Load control: call the load-control interface method with a structure describing load-control profile, schedule, or activation parameters.
- Tariff switching: call the tariff-switching interface method with a tariff identifier or switching command structure.
- Communication port management: call the communication-port-management interface method with port configuration or enable/disable parameters.

In each case:
- Build the correct `DataObject` structure matching the COSEM specification for that method.
- Invoke `connection.action(methodParameter)`.
- Inspect `MethodResult.resultCode` and, when successful, decode `MethodResult.resultData`.

Note: Specific method IDs and parameter structures depend on the meter’s COSEM object definitions.

[No sources needed since this section describes usage patterns rather than analyzing specific files]

### Error Handling

#### Execution Failures
- Non-successful outcomes are represented by `MethodResultCode` values such as hardware fault, temporary failure, object undefined, type unmatched, or other reason.
- Clients should treat `SUCCESS` as successful execution and handle non-success codes accordingly.

#### Parameter Validation Errors
- LN rejects method index 0 in action calls.
- Large parameters require block transfer; null parameters in that path cause an I/O error.
- Array construction in `DataObject` enforces uniform element types.

#### Authorization Issues
- SN mode returns `SCOPE_OF_ACCESS_VIOLATION` for all method calls if READ or PARAMETERIZED_ACCESS is not negotiated.
- COSEM can also return `READ_WRITE_DENIED` or `SCOPE_OF_ACCESS_VIOLATION` depending on the context.

#### Timeouts and Connection Errors
- `ResponseTimeoutException` indicates a timeout.
- General exceptions extend `JDlmsException` and carry an `ExceptionId` and assumed `Fault` (`USER` or `SYSTEM`).

```mermaid
flowchart TD
    Call["action(...)"] --> Result{"MethodResultCode"}
    Result -->|SUCCESS| Decode["Decode resultData if present"]
    Result -->|OBJECT_UNDEFINED| Undefined["Handle missing object"]
    Result -->|TYPE_UNMATCHED| TypeErr["Fix parameter type"]
    Result -->|READ_WRITE_DENIED| Denied["Check authentication/access rights"]
    Result -->|SCOPE_OF_ACCESS_VIOLATION| Access["Check SN conformance or access policy"]
    Result -->|HARDWARE_FAULT| HW["Retry or log hardware issue"]
    Result -->|TEMPORARY_FAILURE| Retry["Consider retry with backoff"]
    Result -->|OTHER_REASON| Unknown["Investigate device-specific behavior"]
```

**Diagram sources**
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)
- [JDlmsException.java:1-200](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L1-L200)
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)

**Section sources**
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)
- [JDlmsException.java:1-200](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L1-L200)
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)

## Dependency Analysis

```mermaid
classDiagram
    class MethodParameter {
        +int classId
        +ObisCode instanceId
        +int id
        +DataObject param
        +getParameter()
        +toDescriptor()
    }

    class CosemResourceDescriptor {
        +int classId
        +ObisCode instanceId
        +int id
        +getClassId()
        +getId()
        +getInstanceId()
        +toDescriptor()
    }

    class MethodResult {
        +DataObject resultData
        +MethodResultCode resultCode
        +getResultData()
        +getResultCode()
    }

    class MethodResultCode {
        <<enumeration>>
    }

    class DlmsConnection {
        +action(priority, methodParameter)
        +action(methodParameter)
        +action(params)
        +action(priority, params)
    }

    class DlmsLnConnection {
        +action(priority, params)
        -createAndSendActionPdu()
    }

    class DlmsSnConnection {
        +action(priority, params)
        -confirmedMethdoCall()
    }

    class DataObject {
        +newNullData()
        +newArrayData()
        +newStructureData()
        +...
    }

    class DataConverter {
        +convertDataObjectToData()
        +convertDataToDataObject()
    }

    MethodParameter --> CosemResourceDescriptor : "extends"
    DlmsLnConnection --|> DlmsConnection : "implements"
    DlmsSnConnection --|> DlmsConnection : "implements"
    MethodParameter --> DataObject : "uses"
    DlmsLnConnection --> DataConverter : "uses"
    DlmsSnConnection --> DataConverter : "uses"
    MethodResult --> MethodResultCode : "uses"
```

**Diagram sources**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [DlmsConnection.java:338-403](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L338-L403)
- [DlmsLnConnection.java:265-360](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L265-L360)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataConverter.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L120)

**Section sources**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [DlmsConnection.java:338-403](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L338-L403)
- [DlmsLnConnection.java:265-360](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L265-L360)
- [DlmsSnConnection.java:311-470](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L470)

## Performance Considerations
- Prefer batched `action(List<MethodParameter>)` when the meter supports multiple references and the total PDU fits within the negotiated maximum PDU size.
- Avoid sending unnecessarily large method parameters in a single PDU; the LN implementation automatically switches to p-block transfer when required.
- Tune `Settings.responseTimeout()` to match meter latency and network conditions. Too-short timeouts increase false timeouts; too-long timeouts delay error detection.
- Limit concurrency at the application level. While connection methods are synchronized internally, creating many connections concurrently increases transport-layer contention.
- Reuse a single `DlmsConnection` for multiple method calls instead of repeatedly establishing associations.
- For high-frequency calls, minimize `DataObject` allocations by reusing structures where possible and avoiding unnecessary conversions.
- Monitor `MethodResultCode` distribution to detect device-side bottlenecks such as temporary failures or hardware faults.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common issues and recommended responses:

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| `ResponseTimeoutException` | Meter did not respond within `Settings.responseTimeout()` | Increase timeout, verify connectivity, retry with backoff, inspect lower-layer logs |
| `MethodResultCode.OBJECT_UNDEFINED` | Invalid class/instance/method combination | Verify COSEM object existence and addressing |
| `MethodResultCode.TYPE_UNMATCHED` | Parameter type mismatch | Align `DataObject` structure with COSEM method definition |
| `MethodResultCode.READ_WRITE_DENIED` or `SCOPE_OF_ACCESS_VIOLATION` | Missing authorization or unsupported SN parameterized access | Check association, security suite, and SN conformance flags |
| Parameter validation fails during LN action | Method index 0 or invalid parameter shape | Remove method index 0; validate parameter structure |
| Large parameter causes I/O error | Null parameter in block-transfer path or PDU size constraints | Provide non-null parameter; rely on automatic p-block transfer |
| SN method calls fail for all parameters | READ or PARAMETERIZED_ACCESS not negotiated | Negotiate required features or fall back to LN mode |

**Section sources**
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [DlmsLnConnection.java:532-544](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L532-L544)
- [DlmsSnConnection.java:311-370](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L311-L370)
- [JDlmsException.java:1-200](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L1-L200)

## Conclusion
Method invocation in this library is centered on `MethodParameter`, `MethodResult`, and the `DlmsConnection.action(...)` API. Parameters are modeled as `DataObject` and marshalled/unmarshalled through `DataConverter`. LN uses confirmed ACTION PDUs with optional p-block transfer, while SN uses parameterized read access when supported. Timeouts are controlled by `Settings.responseTimeout()`, and errors are expressed through `MethodResultCode` and `JDlmsException` families. For reliable high-performance usage, prefer batched calls, tune timeouts, avoid oversized single-PDU parameters, and handle both protocol and authorization errors explicitly.

[No sources needed since this section summarizes without analyzing specific files]