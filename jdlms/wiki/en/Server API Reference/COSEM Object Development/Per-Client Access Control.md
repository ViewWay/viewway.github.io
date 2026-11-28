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

# Per-Client Access Control

<cite>
**Referenced Files in This Document**
- [LogicalDevice.java](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [AccessResultCode.java](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java)
- [LogicalDeviceTest.java](file://src/test/java-server/org/openmuc/jdlms/LogicalDeviceTest.java)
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
This document describes the new per-client access control system implemented for jDLMS servers. It implements the Blue Book association access_rights model for attribute and method authorization by associating fine-grained read/write and execute permissions with client IDs. The system introduces:

- Two well-known client identifiers: `PUBLIC_CLIENT_ID` (read-only) and `MANAGEMENT_CLIENT_ID` (full access).
- An API on `LogicalDevice` to add attribute and method access rights per client, class, attribute/method ID, or device-wide defaults.
- A default policy helper that configures public clients as read-only and management clients with full access.
- A `ClientAccessRights` nested type that stores per-client attribute and method descriptors and resolves effective modes.
- Integration into server-side data access so attribute writes and method calls are checked against both annotation-based and per-client policies.

The design is backward compatible: if no per-client rights are configured for a client, existing annotation-based behavior remains the fallback.

## Project Structure
The implementation lives primarily in the Java server package under `src/main/java-server`, with tests under `src/test/java-server`.

```mermaid
graph TB
    subgraph "Server Core"
        LD["LogicalDevice"]
        DDI["DataDirectoryImpl"]
        ARC["AccessResultCode"]
    end

    subgraph "Per-Client Rights Model"
        CAR["ClientAccessRights"]
        AAM["AttributeAccessMode"]
        MAM["MethodAccessMode"]
    end

    LD --> CAR
    LD --> AAM
    LD --> MAM
    DDI --> LD
    DDI --> ARC
```

**Diagram sources**
- [LogicalDevice.java:201-612](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L612)
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

**Section sources**
- [LogicalDevice.java:201-612](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L612)
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

## Core Components
- **LogicalDevice**: Holds per-client access rights, provides methods to configure them, and exposes resolution helpers used by the server layer.
- **ClientAccessRights**: Encapsulates per-client attribute and method access descriptors, including class-level and global defaults.
- **DataDirectoryImpl**: Server-side entry point that invokes COSEM attributes and methods; it enforces per-client access checks during method invocation and attribute writes.
- **AccessResultCode**: Enumerates DLMS result codes, including `READ_WRITE_DENIED` and `SCOPE_OF_ACCESS_VIOLATED`, which can be returned when access is denied.

Key responsibilities:
- Configuration API: `addAccessRight()`, `addMethodAccessRight()`, `applyDefaultAccessPolicy()`.
- Resolution API: `resolveAttributeAccessMode()`, `resolveMethodAccessMode()`.
- Default clients: `PUBLIC_CLIENT_ID = 16`, `MANAGEMENT_CLIENT_ID = 1`.

**Section sources**
- [LogicalDevice.java:201-612](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L612)
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

## Architecture Overview
The per-client access control integrates at two main points in the server stack:

1. Method execution path: before invoking a COSEM method, the server resolves per-client method access and rejects unauthorized requests.
2. Attribute write path: before writing an attribute, the server resolves per-client attribute access and denies writes not permitted by the client’s policy.

```mermaid
sequenceDiagram
    participant Client as "DLMS Client"
    participant DataDir as "DataDirectoryImpl"
    participant LD as "LogicalDevice"
    participant CAR as "ClientAccessRights"
    participant Obj as "COSEM Object"

    Client->>DataDir: Invoke method / Set attribute
    DataDir->>LD: resolveMethodAccessMode(clientId, classId, methodId, annotationMode)
    LD->>CAR: resolveMethodAccessMode(classId, methodId, annotationMode)
    CAR-->>LD: effective MethodAccessMode
    LD-->>DataDir: effective MethodAccessMode
    alt Method denied
        DataDir-->>Client: MethodResultCode.READ_WRITE_DENIED
    else Method allowed
        DataDir->>Obj: invoke method(params)
        Obj-->>DataDir: result
        DataDir-->>Client: success
    end

    Note over DataDir,LD: Attribute write uses resolveAttributeAccessMode similarly
```

**Diagram sources**
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [LogicalDevice.java:454-483](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L454-L483)
- [LogicalDevice.java:530-550](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L530-L550)

## Detailed Component Analysis

### LogicalDevice and ClientAccessRights
`LogicalDevice` is the central configuration and resolution point for per-client access. It maintains:

- A map from client ID to `ClientAccessRights`.
- Public constants for the public and management client IDs.
- Methods to set security restrictions and access rights.
- Resolution helpers consumed by the server layer.

`ClientAccessRights` stores:
- Global defaults for attribute and method modes.
- Class-scoped attribute and method modes.
- Exact attribute and method modes keyed by `(classId, id)`.

Resolution order is explicit: exact → class-wide → default → fallback.

```mermaid
classDiagram
    class LogicalDevice {
        +int PUBLIC_CLIENT_ID
        +int MANAGEMENT_CLIENT_ID
        +LogicalDevice addAccessRight(clientId, classId, attributeId, mode)
        +LogicalDevice addAccessRight(clientId, classId, mode)
        +LogicalDevice addAccessRight(clientId, mode)
        +LogicalDevice addMethodAccessRight(clientId, classId, methodId, mode)
        +LogicalDevice addMethodAccessRight(clientId, classId, mode)
        +LogicalDevice addMethodAccessRight(clientId, mode)
        +LogicalDevice applyDefaultAccessPolicy()
        +AttributeAccessMode resolveAttributeAccessMode(clientId, classId, attributeId, fallback)
        +MethodAccessMode resolveMethodAccessMode(clientId, classId, methodId, fallback)
    }

    class ClientAccessRights {
        -AttributeAccessMode defaultAttributeMode
        -MethodAccessMode defaultMethodMode
        -Map~Integer, AttributeAccessMode~ classAttributeModes
        -Map~Integer, MethodAccessMode~ classMethodModes
        -Map~Long, AttributeAccessMode~ attributeModes
        -Map~Long, MethodAccessMode~ methodModes
        -void putAttributeAccessMode(classId, attributeId, mode)
        -void putClassAttributeAccessMode(classId, mode)
        -void setDefaultAttributeAccessMode(mode)
        -void putMethodAccessMode(classId, methodId, mode)
        -void putClassMethodAccessMode(classId, mode)
        -void setDefaultMethodAccessMode(mode)
        -AttributeAccessMode resolveAttributeAccessMode(classId, attributeId, fallback)
        -MethodAccessMode resolveMethodAccessMode(classId, methodId, fallback)
        -long key(classId, id)
    }

    LogicalDevice --> ClientAccessRights : "per-client"
```

**Diagram sources**
- [LogicalDevice.java:201-612](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L612)

Key behaviors:
- Validation: All input parameters (`clientId`, `classId`, `attributeId`, `methodId`) are validated to be positive; null access modes throw an exception.
- Backward compatibility: If no `ClientAccessRights` exist for a client, resolution returns the caller-provided fallback (typically the annotation-declared mode).
- Default policy: `applyDefaultAccessPolicy()` assigns read-only attribute access and no-method access to the public client, and full attribute read/write plus method access to the management client.

**Section sources**
- [LogicalDevice.java:201-612](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L612)

### Server-Side Enforcement in DataDirectoryImpl
`DataDirectoryImpl` enforces per-client access during:

- Method invocation: It first checks the annotation-based method access mode, then calls a dedicated per-client check.
- Attribute writes: It computes per-client attribute mode and validates whether the requested write is allowed.

```mermaid
flowchart TD
    Start(["Request enters DataDirectoryImpl"]) --> CheckAnnotation["Check annotation-based access mode"]
    CheckAnnotation --> AnnotationAllowed{"Annotation allows request?"}
    AnnotationAllowed -->|No| DenyAnnotation["Deny based on annotation"]
    AnnotationAllowed -->|Yes| ResolvePerClient["Resolve per-client mode via LogicalDevice"]
    ResolvePerClient --> PerClientAllowed{"Per-client mode allows request?"}
    PerClientAllowed -->|No| DenyPerClient["Deny with READ_WRITE_DENIED"]
    PerClientAllowed -->|Yes| Execute["Execute method or write attribute"]
    Execute --> Success(["Return success"])
    DenyAnnotation --> End(["Exit"])
    DenyPerClient --> End
    Success --> End
```

**Diagram sources**
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [LogicalDevice.java:454-483](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L454-L483)

Important details:
- For methods, denial results in `IllegalMethodAccessException` with `MethodResultCode.READ_WRITE_DENIED`.
- For attribute writes, denial surfaces as `AccessResultCode.READ_WRITE_DENIED` or `AccessResultCode.SCOPE_OF_ACCESS_VIOLATED`, depending on context.
- If either `logicalDevice` or `connectionData` is absent, per-client checks are skipped, preserving prior behavior.

**Section sources**
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

### Default Access Policy and Well-Known Clients
The default policy encodes the Blue Book guidance:

- Public client (ID 16): read-only attributes, no method execution.
- Management client (ID 1): full attribute read/write, method access.

After calling `applyDefaultAccessPolicy()`, additional calls to `addAccessRight()` or `addMethodAccessRight()` override only the targeted class/attribute/method scopes.

```mermaid
flowchart TD
    Apply["applyDefaultAccessPolicy()"] --> Public["PUBLIC_CLIENT_ID=16<br/>Attributes: READ_ONLY<br/>Methods: NO_ACCESS"]
    Apply --> Management["MANAGEMENT_CLIENT_ID=1<br/>Attributes: READ_AND_WRITE<br/>Methods: ACCESS"]
    Public --> FineTune["Optional: addAccessRight/addMethodAccessRight overrides"]
    Management --> FineTune
    FineTune --> Effective["Effective per-client policy"]
```

**Diagram sources**
- [LogicalDevice.java:400-450](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L400-L450)

**Section sources**
- [LogicalDevice.java:400-450](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L400-L450)

### Access Result Codes
When access is denied:

- Method calls: `IllegalMethodAccessException` with `MethodResultCode.READ_WRITE_DENIED`.
- Attribute operations: `AccessResultCode.READ_WRITE_DENIED` or `AccessResultCode.SCOPE_OF_ACCESS_VIOLATED`.

These values are defined in the shared enumeration and should be matched by integration tests.

**Section sources**
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

## Dependency Analysis
The per-client access system has clear, low-coupling dependencies:

- `DataDirectoryImpl` depends on `LogicalDevice` to resolve effective access modes.
- `LogicalDevice` encapsulates all policy state in `ClientAccessRights`.
- Result codes come from the shared `AccessResultCode` enum.

```mermaid
graph LR
    DataDir["DataDirectoryImpl"] --> LD["LogicalDevice"]
    LD --> CAR["ClientAccessRights"]
    DataDir --> ARC["AccessResultCode"]
```

**Diagram sources**
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [LogicalDevice.java:201-612](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L612)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

**Section sources**
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [LogicalDevice.java:201-612](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L612)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

## Performance Considerations
- Lookup complexity:
  - Exact attribute/method keys use a hash map lookup in `ClientAccessRights`, yielding O(1) average time.
  - Class-wide and default modes are also constant-time lookups.
- Memory footprint:
  - Each client adds a `ClientAccessRights` instance with four maps. The number of entries equals the number of explicitly configured classes and attributes/methods.
- Resolution cost:
  - Resolution is cheap and happens once per attribute write or method call.
- Concurrency:
  - `DataDirectoryImpl` synchronizes around logical device operations in the set path. Ensure that any future mutable changes to `ClientAccessRights` remain thread-safe relative to active requests.

Recommendations:
- Prefer class-wide defaults where possible to reduce per-attribute entries.
- Avoid excessive per-attribute granularity unless required by strict security policies.
- Benchmark with realistic numbers of classes, attributes, and clients to validate latency and memory usage.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and how to diagnose them:

- Unauthorized method call returns `READ_WRITE_DENIED`:
  - Verify the method’s annotation-based access mode.
  - Confirm that per-client policy was applied via `applyDefaultAccessPolicy()` or explicit `addMethodAccessRight()` calls.
  - Check the requesting client ID matches the intended policy.

- Attribute write denied:
  - Confirm the attribute’s annotation permits writes.
  - Ensure per-client attribute access mode is not more restrictive than expected.
  - Inspect the resolved per-client mode through the resolution flow in `DataDirectoryImpl`.

- Configuration validation failures:
  - All `clientId`, `classId`, `attributeId`, and `methodId` arguments must be greater than zero.
  - Access modes must not be null.

Existing tests cover constructor validation, master key validation, and restriction parameter validation. Use them as patterns when adding tests for access rights:

- Validate negative or invalid client/class/attribute/method IDs.
- Validate null access modes.
- Assert that default policy sets correct modes for public and management clients.
- Assert that fine-grained overrides take precedence over defaults.

**Section sources**
- [LogicalDeviceTest.java:1-109](file://src/test/java-server/org/openmuc/jdlms/LogicalDeviceTest.java#L1-L109)
- [LogicalDevice.java:201-612](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L612)
- [DataDirectoryImpl.java:100-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L100-L240)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

## Conclusion
The per-client access control system extends jDLMS servers with a Blue Book-compliant association access_rights model. It enables secure, fine-grained control over COSEM attributes and methods while preserving backward compatibility. Administrators can rely on `applyDefaultAccessPolicy()` for sensible defaults and then refine permissions using the per-class and per-attribute/method APIs. Server-side enforcement ensures that both annotations and per-client policies are respected during method invocations and attribute writes.

[No sources needed since this section summarizes without analyzing specific files]