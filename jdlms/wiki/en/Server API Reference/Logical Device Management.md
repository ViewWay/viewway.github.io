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

# Logical Device Management

<cite>
**Referenced Files in This Document**
- [LogicalDevice.java](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java)
- [DataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [ServerConnectionData.java](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [ServerBuilder.java](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java)
- [LogicalDeviceTest.java](file://src/test/java-server/org/openmuc/jdlms/LogicalDeviceTest.java)
- [DataDirectoryTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryTest.java)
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
This document explains how COSEM objects are organized and accessed through two server-side components:

- **LogicalDevice**: a logical container for related COSEM objects inside a physical device. It manages identification, naming, manufacturer identity, system title generation, security restrictions per client, conformance configuration, and object registration.
- **DataDirectory** (implemented by **DataDirectoryImpl**): the central registry that maps logical device IDs to internal COSEM class instances, resolves attribute and method access, and enforces access control based on connection-specific security context.

The documentation covers:
- Logical device identification, naming conventions, manufacturer IDs, and system title generation.
- The relationship between logical devices and physical devices.
- Data directory lookup mechanisms, versioning implications, and access control.
- Conformance settings configuration.
- Practical examples of organizing and registering objects.
- Performance considerations and best practices.

## Project Structure
The relevant code lives under the server runtime package tree:

```mermaid
graph TB
  subgraph "Public Server API"
    LD["LogicalDevice"]
    DD_IF["DataDirectory"]
    CS["ConformanceSetting"]
    CRD["CosemResourceDescriptor"]
  end

  subgraph "Internal Server Runtime"
    DD_IMPL["DataDirectoryImpl"]
    SC_DATA["ServerConnectionData"]
    SB["ServerBuilder"]
  end

  LD --> DD_IF
  DD_IMPL --> DD_IF
  DD_IMPL --> LD
  DD_IMPL --> SC_DATA
  SB --> LD
  SB --> DD_IMPL
  LD --> CS
  CRD --> DD_IMPL
```

**Diagram sources**
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [ServerConnectionData.java:1-79](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java#L1-L79)
- [ServerBuilder.java:310-376](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L310-L376)
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)

**Section sources**
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [ServerBuilder.java:310-376](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L310-L376)

## Core Components
- **LogicalDevice** represents one logical device within a physical DLMS server/meter. It stores:
  - Logical device ID.
  - Logical device name and manufacturer identifier.
  - System title derived from manufacturer ID and device ID.
  - Security restrictions per client ID.
  - A list of registered COSEM interface objects.
  - Conformance settings controlling enabled services.
- **DataDirectory** is an interface describing the server’s data directory structure. Its implementation **DataDirectoryImpl** provides:
  - Registration of logical devices.
  - Lookup of COSEM classes by OBIS instance ID.
  - Attribute and method invocation with access checks.
  - Connection-scoped security context management.
- **ServerBuilder** orchestrates application startup:
  - Registers user-defined logical devices.
  - Injects system classes into the management logical device.
  - Parses COSEM objects and builds the internal registry.

**Section sources**
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [ServerBuilder.java:310-376](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L310-L376)

## Architecture Overview
The server constructs one or more LogicalDevice instances, registers COSEM objects into each, then parses them into the internal registry. During association, the server associates a connection with a specific logical device and uses DataDirectoryImpl to resolve and execute COSEM operations under the active security context.

```mermaid
sequenceDiagram
  participant App as "Application Code"
  participant Builder as "ServerBuilder"
  participant LD as "LogicalDevice"
  participant DD as "DataDirectoryImpl"
  participant Conn as "ServerConnectionData"
  participant UserObj as "User COSEM Object"

  App->>LD: Create and configure logical device
  App->>LD: registerCosemObject(...)
  App->>Builder: registerLogicalDevice(LD)
  Builder->>DD: parseLogicalDevices()
  Builder->>DD: addLogicalDevice(ldId, CosemLogicalDevice)
  Note over Builder,DD: System classes are also registered into management LD
  Builder-->>App: DataDirectory ready

  Client->>Builder: Associate request
  Builder->>Conn: create ServerConnectionData
  Conn->>DD: addConnection(connectionId, data)

  Client->>DD: get/set/invoke(logicalDeviceId, ...)
  DD->>DD: retrieveDlmsClassInstance(ldId, obis)
  DD->>UserObj: accessor.get()/set()/invoke(...)
  UserObj-->>DD: result
  DD-->>Client: response
```

**Diagram sources**
- [ServerBuilder.java:310-376](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L310-L376)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [ServerConnectionData.java:1-79](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java#L1-L79)
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)

## Detailed Component Analysis

### LogicalDevice
LogicalDevice is the primary container for COSEM objects belonging to one logical device.

Key responsibilities:
- Identification and naming:
  - Enforces logical device ID greater than zero.
  - Enforces logical device name length up to 16 characters.
  - Requires a three-character manufacturer ID.
- System title generation:
  - Creates an 8-byte system title composed of the 3-byte manufacturer ID followed by a 5-byte device ID encoded big-endian.
- Security restrictions:
  - Stores per-client security suites keyed by client ID.
  - Validates client ID greater than zero and non-null security suite.
  - Requires master key when HLSS mechanisms or encryption are used; validation occurs during server builder setup.
- COSEM object registration:
  - Accepts single or batch registration of CosemInterfaceObject instances.
  - Duplicate OBIS instance IDs are rejected later during parsing by ServerBuilder.
- Conformance settings:
  - Default set includes GET, SET, ACTION, BLOCK_TRANSFER_WITH_GET_OR_READ, MULTIPLE_REFERENCES, READ, WRITE, SELECTIVE_ACCESS, PARAMETERIZED_ACCESS.
  - Empty argument sets all supported conformance flags.

Important constraints and validations:
- Logical device name longer than 16 characters throws an exception.
- Logical device ID less than or equal to zero throws an exception.
- Manufacturer ID must be exactly three characters.
- Master key must be exactly 128 bits (16 bytes).
- Client ID for restrictions must be greater than zero.
- Null security suite is not allowed.

Examples of typical usage patterns:
- Create a logical device with unique name and manufacturer ID.
- Register COSEM objects such as meters, switches, or custom interfaces.
- Configure conformance to enable only needed features.
- Add client-specific security restrictions and set the master key when required.

**Section sources**
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [LogicalDeviceTest.java:1-109](file://src/test/java-server/org/openmuc/jdlms/LogicalDeviceTest.java#L1-L109)
- [ServerBuilder.java:939-950](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L939-L950)

#### LogicalDevice Class Relationships
```mermaid
classDiagram
  class LogicalDevice {
    +getLogicalDeviceName() String
    +getManufacturerId() String
    +getLogicalDeviceId() int
    +getSystemTitle() byte[]
    +setMasterKey(key) LogicalDevice
    +addRestriction(clientId, securitySuite) boolean
    +registerCosemObject(...) LogicalDevice
    +getConformance() Set~ConformanceSetting~
  }

  class ConformanceSetting {
    <<enumeration>>
  }

  class CosemInterfaceObject

  LogicalDevice --> ConformanceSetting : "uses"
  LogicalDevice --> CosemInterfaceObject : "registers"
```

**Diagram sources**
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)

### DataDirectory and DataDirectoryImpl
DataDirectory is a lightweight interface describing the registry type. DataDirectoryImpl implements the actual registry behavior.

Core behaviors:
- Logical device registry:
  - Maintains a map from logical device ID to CosemLogicalDevice.
  - Provides methods to add, query, and iterate logical devices.
- COSEM object resolution:
  - CosemLogicalDevice maps OBIS instance IDs to CosemClassInstance.
  - CosemClassInstance holds attributes and methods for one COSEM object instance.
- Attribute access:
  - get(): resolves the COSEM class and attribute, checks read access rules, and invokes the accessor.
  - set(): resolves the COSEM class and attribute, validates write access and data type, and invokes the setter.
- Method invocation:
  - invokeMethod(): resolves the COSEM class and method, checks method access mode, and invokes the method.
- Security context:
  - Associates ServerConnectionData with each connection ID.
  - Uses AuthenticationMechanism and SecurityPolicy to enforce authentication-based access.

Access control highlights:
- Read access denies requests for NO_ACCESS, AUTHENTICATED_WRITE_ONLY, and WRITE_ONLY attributes unless explicitly allowed.
- Write access denies requests for READ_ONLY, NO_ACCESS, and authenticated-only modes without proper authentication.
- Methods marked NO_ACCESS are always denied; AUTHENTICATED_ACCESS requires an authenticated security policy.
- Type mismatches during set operations return TYPE_UNMATCHED.

Versioning and object organization:
- COSEM objects are identified by class ID and OBIS instance ID.
- Version information is typically represented at the COSEM interface class level; this registry does not maintain separate per-version registries but relies on class metadata and OBIS instance identity.

```mermaid
flowchart TD
  Start(["Request Entry"]) --> Resolve["Resolve COSEM Class Instance<br/>by logicalDeviceId and OBIS"]
  Resolve --> Found{"Found?"}
  Found -->|No| NotFound["Return OBJECT_UNDEFINED"]
  Found -->|Yes| AccessCheck["Check Attribute/Method Access Mode<br/>and Authentication State"]
  AccessCheck --> Allowed{"Allowed?"}
  Allowed -->|No| Denied["Return READ_WRITE_DENIED"]
  Allowed -->|Yes| Execute["Invoke Accessor/Method"]
  Execute --> Done(["Return Result"])
```

**Diagram sources**
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)

**Section sources**
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [DataDirectoryTest.java:1-31](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryTest.java#L1-L31)

### Relationship Between Logical Devices and Physical Devices
- A physical device can host multiple logical devices, each representing a distinct functional entity, service profile, or tenant.
- Each logical device has its own set of COSEM objects, conformance settings, and security restrictions.
- The server associates an incoming connection with one logical device ID. All subsequent attribute/method operations are scoped to that logical device.
- System classes such as Association and SecuritySetup are automatically injected into the management logical device during server initialization.

Practical implications:
- Organize shared infrastructure objects in the management logical device.
- Place tenant-specific or feature-specific objects in dedicated logical devices.
- Use different conformance profiles per logical device to expose different capabilities.

**Section sources**
- [ServerBuilder.java:310-376](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L310-L376)
- [ServerBuilder.java:420-451](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L420-L451)

### Conformance Settings Configuration
ConformanceSetting enumerates supported DLMS services and capabilities. LogicalDevice maintains a set of enabled conformance flags.

Configuration guidance:
- Use default conformance if you want broad compatibility.
- Narrow conformance to reduce exposed functionality, improving security and simplifying compliance.
- Typical flags include:
  - Basic operations: GET, SET, ACTION.
  - Block transfer: BLOCK_TRANSFER_WITH_GET_OR_READ.
  - Service list: MULTIPLE_REFERENCES.
  - Selective access: SELECTIVE_ACCESS, PARAMETERIZED_ACCESS.
  - SN-specific: READ, WRITE, INFORMATION_REPORT.

When configuring conformance:
- If no explicit values are provided, the logical device accepts all supported services.
- If explicit values are provided, only those services are advertised and accepted.

**Section sources**
- [LogicalDevice.java:246-260](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L246-L260)
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)

### Examples of Organization and Registration

Example pattern: Organizing objects into logical devices
- Create a management logical device for system-level services.
- Create additional logical devices for customer metering, control, or analytics.
- Register COSEM interface objects into the appropriate logical device.
- Configure conformance differently per logical device.

Example pattern: Registering COSEM objects
- Instantiate your COSEM object implementing CosemInterfaceObject.
- Call LogicalDevice.registerCosemObject with one or more objects.
- Ensure each object has a unique OBIS instance ID within the logical device.

Example pattern: Managing device-specific configurations
- Set master keys for logical devices using secure HLSS mechanisms or encryption.
- Add client-specific restrictions to limit which clients may connect and with what security suite.
- Validate that required master keys are present before starting the server.

These patterns align with the server builder workflow, which parses registered logical devices and injects system classes into the management logical device.

**Section sources**
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [ServerBuilder.java:310-376](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L310-L376)
- [ServerBuilder.java:420-451](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L420-L451)

## Dependency Analysis
LogicalDevice depends on:
- ConformanceSetting for service capability enumeration.
- CosemInterfaceObject for object registration.
- SecuritySuite for per-client restriction policies.

DataDirectoryImpl depends on:
- LogicalDevice indirectly through CosemLogicalDevice and associated metadata.
- ServerConnectionData for connection-scoped security context.
- CosemResourceDescriptor for attribute/method addressing.
- Internal accessors and method handlers for attribute and method execution.

ServerBuilder depends on:
- LogicalDevice for user-defined logical devices.
- DataDirectoryImpl for building the registry.
- System classes for management functionality.

```mermaid
graph LR
  CS["ConformanceSetting"] --> LD["LogicalDevice"]
  CRD["CosemResourceDescriptor"] --> DD_IMPL["DataDirectoryImpl"]
  LD --> DD_IMPL
  SC_DATA["ServerConnectionData"] --> DD_IMPL
  SB["ServerBuilder"] --> LD
  SB --> DD_IMPL
```

**Diagram sources**
- [ConformanceSetting.java:1-73](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L73)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [ServerConnectionData.java:1-79](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java#L1-L79)
- [ServerBuilder.java:310-376](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L310-L376)

**Section sources**
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [ServerBuilder.java:310-376](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L310-L376)

## Performance Considerations
For large object registries:
- Keep COSEM objects grouped logically by purpose and avoid excessive duplication of OBIS instance IDs across logical devices.
- Prefer SHORT referencing for SN objects where applicable; ServerBuilder skips non-SN objects when SHORT referencing is configured.
- Limit conformance to only necessary features to reduce discovery overhead.
- Avoid unnecessary attribute reads by batching requests and using selective access descriptors where possible.
- Monitor the number of connections and ensure cleanup removes connection-scoped data after association termination.

Implementation characteristics:
- Logical device lookup uses a hash map keyed by logical device ID.
- COSEM class lookup within a logical device uses a hash map keyed by OBIS instance ID.
- Attribute and method lookups use small hash maps per class instance.
- Sorting helpers exist for attribute and method listings, which implies O(n log n) cost for listing operations.

Best practices:
- Initialize logical devices once during application startup.
- Reuse LogicalDevice instances rather than recreating them per request.
- Define clear naming and OBIS allocation strategies to prevent collisions.
- Audit security settings regularly to minimize attack surface.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:

- Invalid logical device constructor parameters:
  - Name too long, invalid ID, or incorrect manufacturer ID length will throw exceptions during construction.
  - Verify name length and manufacturer ID format before creating LogicalDevice.
- Incorrect master key size:
  - Master key must be exactly 128 bits (16 bytes).
  - Use a validated key generator to produce correct-length keys.
- Missing master key for HLSS or ciphering:
  - If a logical device uses HLSS authentication or encryption, the server builder validates that a master key is set.
  - Ensure setMasterKey is called before starting the server.
- Duplicate COSEM object instance IDs:
  - Objects within the same logical device must have unique OBIS instance IDs.
  - Review COSEM object definitions and allocation strategy.
- Access denied errors:
  - READ_WRITE_DENIED indicates insufficient authentication or unsupported access mode.
  - Check attribute access modes and the connection’s authentication mechanism.
- Type mismatch on write:
  - TYPE_UNMATCHED indicates the data type does not match the attribute’s declared type.
  - Align client data types with server attribute definitions.

Validation tests demonstrate expected failures:
- LogicalDeviceTest verifies parameter validation for restrictions, constructor arguments, and master key length.

**Section sources**
- [LogicalDeviceTest.java:1-109](file://src/test/java-server/org/openmuc/jdlms/LogicalDeviceTest.java#L1-L109)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [ServerBuilder.java:939-950](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L939-L950)

## Conclusion
LogicalDevice and DataDirectory form the backbone of COSEM object organization and access in the jDLMS server:

- LogicalDevice encapsulates per-logical-device identity, security, conformance, and COSEM object registration.
- DataDirectoryImpl provides efficient lookup and access control for attributes and methods, enforcing security policies tied to active connections.
- ServerBuilder ties everything together by initializing system classes, parsing user-defined objects, and building the registry.

Following the recommended organization, conformance minimization, and security configuration practices leads to a robust, maintainable, and performant DLMS server.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Quick Reference: LogicalDevice Responsibilities
- Identity: logical device ID, name, manufacturer ID, system title.
- Security: per-client restrictions, master key management.
- Objects: COSEM object registration.
- Conformance: enabling/disabling DLMS services.

### Quick Reference: DataDirectoryImpl Responsibilities
- Registry: logical device and COSEM instance mapping.
- Access: attribute get/set and method invocation.
- Security: authentication and policy enforcement.
- Connections: connection-scoped data management.

**Section sources**
- [LogicalDevice.java:1-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L262)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [ServerConnectionData.java:1-79](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java#L1-L79)