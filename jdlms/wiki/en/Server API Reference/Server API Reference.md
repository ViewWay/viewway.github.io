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

# Server API Reference

<cite>
**Referenced Files in This Document**
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [DataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java)
- [LogicalDevice.java](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java)
- [CosemClass.java](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java)
- [CosemInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java)
- [DlmsInterceptor.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInterceptor.java)
- [DlmsInvocationContext.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java)
- [ServerConnectionListener.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [ConnectionRegistry.java](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java)
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [Clock.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java)
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)
- [TcpUdpSetupClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/TcpUdpSetupClass.java)
- [Ipv4Setup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Ipv4Setup.java)
- [ServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java)
- [TcpServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java)
- [UdpServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java)
- [SerialServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/SerialServerSettings.java)
</cite>

## Update Summary
**Changes Made**
- Updated the server transport section to document UDP and HDLC serial transports added through `udpServerBuilder()` and `serialServerBuilder()`.
- Added new configuration tables for UDP and serial server builders.
- Added a dedicated section describing UDP connectionless semantics and serial HDLC framing.
- Updated architecture diagrams to include UDP and serial transport layers.
- Extended troubleshooting and conclusion sections with UDP and serial-specific notes.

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
This document describes the jDLMS server-side API for hosting DLMS/COSEM logical devices and objects, handling client connections, dispatching COSEM services, and implementing custom business logic. It focuses on:

- The main server entry point `DlmsServer`.
- The object registry contract `DataDirectory` and its implementation details.
- Logical device organization through `LogicalDevice`.
- Custom COSEM class development using `CosemClass`, `CosemInterfaceObject`, attributes, and methods.
- Request lifecycle from network reception to COSEM service dispatch and response generation.
- Built-in system classes such as association, security setup, clock, SAP assignment, TCP/UDP setup, and IPv4 setup.
- Server configuration options including TCP settings, UDP settings, HDLC serial settings, session layer factory selection, security policies, connection limits, and performance-related behavior.
- Connection lifecycle events and resource cleanup.
- Interceptor patterns for cross-cutting concerns such as logging, auditing, and access control.

## Project Structure
The server implementation is primarily under `org.openmuc.jdlms` and related internal packages:

- Public server API types are in `src/main/java-server/org/openmuc/jdlms`.
- Internal runtime components live under `src/main/java-server/org/openmuc/jdlms/internal`.
- System-level DLMS classes are under `src/main/java-server/org/openmuc/jdlms/internal/systemclasses`.
- Transport-specific server settings live under `src/main/java-server/org/openmuc/jdlms/settings/server`.

```mermaid
graph TB
  Client["DLMS Client"] --> TcpLayer["ServerTcpLayer / TCP"]
  Client --> UdpLayer["ServerUdpLayer / UDP"]
  Client --> SerialLayer["ServerSerialLayer / HDLC Serial"]
  TcpLayer --> Session["ServerSessionLayerFactory"]
  UdpLayer --> Session
  SerialLayer --> Session
  Session --> Association["Association"]
  Association --> DataDir["DataDirectoryImpl"]
  DataDir --> LogicalDevice["LogicalDevice"]
  LogicalDevice --> Objects["COSEM Objects"]
  Objects --> Attributes["Attributes and Methods"]
  DataDir --> Registry["ConnectionRegistry"]
```

**Diagram sources**
- [DlmsServer.java:18-45](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L18-L45)
- [DlmsServer.java:305-365](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L305-L365)
- [DlmsServer.java:380-414](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L380-L414)
- [DlmsServer.java:438-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L438-L502)
- [DataDirectoryImpl.java:27-40](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L27-L40)
- [ConnectionRegistry.java:18-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L18-L61)

**Section sources**
- [DlmsServer.java:18-45](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L18-L45)
- [DataDirectory.java:18-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L18-L27)

## Core Components

### DlmsServer
`DlmsServer` represents a physical DLMS/COSEM server instance. Its responsibilities include:

- Holding the transport layer used for accepting network or serial connections.
- Holding the data directory that maps logical devices and COSEM instances.
- Starting and stopping the server.
- Broadcasting event notifications to associated clients.
- Providing builders for TCP, UDP, and HDLC serial servers.

Key capabilities:

| Capability | Description |
|---|---|
| Start server | Starts the underlying transport layer. |
| Stop server | Closes the transport layer and releases resources. |
| Shutdown | Sends disconnect messages by closing the server; exposes an explicit shutdown operation. |
| Event notification | Sends IEC 62056-53 event notifications either as a full COSEM PDU or as a short-name information report based on the referencing method. |
| TCP builder | Creates `TcpServerBuilder` instances for configuring TCP port and session layer factory. |
| UDP builder | Creates `UdpServerBuilder` instances for configuring UDP port and general server settings. |
| Serial builder | Creates `SerialServerBuilder` instances for configuring serial port name, baud rate, and session layer factory. |

Configuration highlights:

- Default DLMS port is available through TCP and UDP no-argument static factories.
- `TcpServerSettingsImpl` encapsulates the TCP port.
- `UdpServerSettingsImpl` encapsulates the UDP port.
- `SerialServerSettingsImpl` encapsulates the serial port name and baud rate.
- TCP and serial builders support replacing the default session layer factory.
- UDP builder does not expose a session layer factory override because it uses the connection-less UDP transport profile.

Lifecycle notes:

- `start()` starts listening.
- `close()` and `shutdown()` release resources; `shutdown()` additionally notifies connected clients before closing.
- Event notifications silently skip failed client connections.

**Updated** Added UDP and HDLC serial transport builders alongside the existing TCP builder.

**Section sources**
- [DlmsServer.java:18-45](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L18-L45)
- [DlmsServer.java:47-120](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L47-L120)
- [DlmsServer.java:240-309](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L240-L309)
- [DlmsServer.java:310-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L310-L502)

### DataDirectory
`DataDirectory` is a public marker interface used to type the server’s object registry. The actual registry implementation is `DataDirectoryImpl`.

Responsibilities of `DataDirectoryImpl`:

- Stores logical devices by their integer ID.
- Tracks active connections and their per-connection security context.
- Resolves COSEM class instances by logical device and OBIS instance ID.
- Dispatches GET, SET, and ACTION requests.
- Enforces attribute and method access modes.
- Validates data types during SET operations.
- Exposes helper queries such as logical device IDs and existence checks.

Complexity considerations:

- Object lookup is generally map-based by logical device and instance ID, giving constant-time average case lookup for well-formed identifiers.
- Event notification fan-out scans registered associations filtered by logical device, which is linear in the number of active associations.

**Section sources**
- [DataDirectory.java:18-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L18-L27)
- [DataDirectoryImpl.java:27-40](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L27-L40)
- [DataDirectoryImpl.java:42-89](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L42-L89)
- [DataDirectoryImpl.java:91-144](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L91-L144)
- [DataDirectoryImpl.java:146-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L146-L200)

### LogicalDevice
`LogicalDevice` models a logical device within the physical server. It groups COSEM objects, identifies the device, configures conformance, and restricts allowed client security suites.

Key concepts:

| Concept | Meaning |
|---|---|
| Logical device ID | Integer identifier greater than zero used to route requests. |
| Logical device name | Up to 16 characters; first three characters identify the manufacturer. |
| Manufacturer ID | Exactly three ASCII characters. |
| Device ID | Five-byte identifier combined with manufacturer ID into the system title. |
| Master key | Optional 128-bit AES key used for secure key management. |
| Restrictions | Per-client mapping from client ID to `SecuritySuite`. |
| Conformance | Set of supported DLMS/COSEM services such as GET, SET, ACTION, block transfer, parameterized access, selective access, read, and write. |
| COSEM object registration | Adds one or more COSEM instances annotated with `@CosemClass`. |

Validation rules:

- Logical device name length must not exceed 16 characters.
- Logical device ID must be greater than zero.
- Manufacturer ID must be exactly three characters.
- Master key must be exactly 16 bytes.
- Client ID restrictions require a positive client ID and non-null security suite.

**Section sources**
- [LogicalDevice.java:24-93](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L24-L93)
- [LogicalDevice.java:95-199](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L95-L199)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)

### CosemClass and CosemInterfaceObject
Custom COSEM business logic is implemented by:

- Annotating a class with `@CosemClass(id, version)`.
- Extending `CosemInterfaceObject`.
- Declaring attributes and methods using COSEM annotations.
- Providing OBIS-based instance identification.

`CosemInterfaceObject` provides:

- Instance identification through string or `ObisCode`.
- An optional per-object `DlmsInterceptor` for intercepting GET, SET, and ACTION services.
- Accessors for the interceptor and instance ID.

`CosemClass` provides:

- Class ID greater than zero.
- Version number, defaulting to zero.

These two types together form the foundation for user-defined DLMS objects.

**Section sources**
- [CosemClass.java:18-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L18-L71)
- [CosemInterfaceObject.java:18-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L18-L97)

### Interceptors and Invocation Context
Interceptors implement cross-cutting concerns around COSEM attribute and method access.

`DlmsInterceptor`:

- Intercepts all xDLMS GET, SET, and ACTION calls except the get for attribute ID 1, which corresponds to logical name or instance ID retrieval.
- Receives a `DlmsInvocationContext`.
- Returns the result of `proceed()` when delegating to the actual resource.
- Can throw `DlmsAccessException` when forwarding failures.

`DlmsInvocationContext`:

- Provides the target COSEM object.
- Exposes parameters for method invocations.
- Allows parameter mutation with type validation.
- Exposes the COSEM resource descriptor.
- Exposes the reflected member, which is a field for attributes and a method for actions.
- Exposes the invoked service type: GET, SET, or ACTION.
- Exposes the current security policy.
- Executes the next handler through `proceed()`.

```mermaid
flowchart TD
  Start["Interceptor.intercept(ctx)"] --> Inspect["Inspect ctx.getXDlmsServiceType()"]
  Inspect --> Policy["Read ctx.getSecurityPolicy()"]
  Policy --> Decision{"Allow?"}
  Decision -->|No| Deny["Throw DlmsAccessException or return error"]
  Decision -->|Yes| Proceed["ctx.proceed()"]
  Proceed --> Result["Return DataObject result"]
```

**Diagram sources**
- [DlmsInterceptor.java:18-42](file://src/main/java-server/org/openmuc/jdlms/DlmsInterceptor.java#L18-L42)
- [DlmsInvocationContext.java:18-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L18-L137)

**Section sources**
- [DlmsInterceptor.java:18-42](file://src/main/java-server/org/openmuc/jdlms/DlmsInterceptor.java#L18-L42)
- [DlmsInvocationContext.java:18-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L18-L137)

### Built-in System Classes
jDLMS ships several standard DLMS system classes implemented as COSEM objects.

| Class | Class ID | Purpose | Key Attributes / Methods |
|---|---:|---|---|
| `AssociationLnClass` | 15 | Represents the current association state and manages association metadata. | Object list, association partners, application context name, authentication mechanism, secret, status, security setup reference. Supports selective access filtering. |
| `SecuritySetup` | 64 | Manages security policy, security suite, and key exchange. | Security policy, security suite, client system title, server system title, global key transfer method. |
| `Clock` | 8 | Implements the DLMS clock interface. | Time, time zone, status, daylight saving fields, clock base. |
| `SapAssignment` | 17 | Maps SAP values to logical device names. | Read-only SAP assignment list populated from registered logical devices. |
| `TcpUdpSetupClass` | 41 | Network stack configuration for TCP/UDP. | DL reference, IP address, multicast IP, subnet mask, gateway. |
| `Ipv4Setup` | 42 | IPv4 transport configuration. | TCP/UDP port, IP reference, MSS, number of simultaneous connections, inactivity timeout. |

Notes:

- Many system classes extend `CosemSnInterfaceObject` or `CosemInterfaceObject`.
- System classes use `@CosemClass` and `@CosemAttribute` annotations to describe DLMS semantics.
- Some system classes inject `DataDirectoryImpl` through a special annotation to access server state.

**Section sources**
- [AssociationLnClass.java:18-120](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java#L18-L120)
- [SecuritySetup.java:18-168](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L18-L168)
- [Clock.java:18-59](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java#L18-L59)
- [SapAssignment.java:18-74](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java#L18-L74)
- [TcpUdpSetupClass.java:18-50](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/TcpUdpSetupClass.java#L18-L50)
- [Ipv4Setup.java:18-49](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Ipv4Setup.java#L18-L49)

## Architecture Overview

### Server Lifecycle
```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "TcpServerBuilder / UdpServerBuilder / SerialServerBuilder"
    participant Layer as "ServerTcpLayer / ServerUdpLayer / ServerSerialLayer"
    participant Server as "DlmsServer"
    participant Transport as "Network or Serial Transport"

    App->>Builder: Create with port or serial port
    Builder->>Layer: Build with parsed logical devices
    Layer-->>App: Return DlmsServer
    App->>Server: start()
    Server->>Transport: Start listening
    Transport-->>Server: Accept client connection
    Server->>Layer: Process request through session and COSEM layers
    Layer-->>Server: Response or error
    App->>Server: shutdown()
    Server->>Transport: Close and release resources
```

**Diagram sources**
- [DlmsServer.java:240-309](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L240-L309)
- [DlmsServer.java:310-365](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L310-L365)
- [DlmsServer.java:380-414](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L380-L414)
- [DlmsServer.java:438-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L438-L502)

### COSEM Request Lifecycle
```mermaid
flowchart TD
  Receive["Receive COSEM request"] --> Resolve["Resolve logical device and object instance"]
  Resolve --> Lookup{"Instance found?"}
  Lookup -->|No| ObjectUndefined["Return OBJECT_UNDEFINED"]
  Lookup -->|Yes| AccessCheck["Check attribute/method access mode"]
  AccessCheck --> Auth{"Authentication required?"}
  Auth -->|Yes| CheckPolicy["Check security policy"]
  CheckPolicy --> PolicyOk{"Policy sufficient?"}
  PolicyOk -->|No| Denied["Return READ_WRITE_DENIED"]
  PolicyOk -->|Yes| Dispatch["Dispatch to attribute getter/setter or method"]
  Auth -->|No| Dispatch
  Dispatch --> TypeCheck{"SET type valid?"}
  TypeCheck -->|No| TypeMismatch["Return TYPE_UNMATCHED"]
  TypeCheck -->|Yes| Result["Return success or attribute/method result"]
```

**Diagram sources**
- [DataDirectoryImpl.java:42-89](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L42-L89)
- [DataDirectoryImpl.java:91-144](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L91-L144)
- [DataDirectoryImpl.java:146-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L146-L200)

## Detailed Component Analysis

### DlmsServer Configuration and Construction
`DlmsServer` exposes three builder families for different transport profiles: TCP, UDP, and HDLC serial.

#### TCP Server
TCP construction is exposed through `tcpServerBuilder(...)`.

Configuration options:

| Option | Type | Default Behavior | Notes |
|---|---|---|---|
| Port | Integer | Default DLMS port if omitted | Configured via `TcpServerSettingsImpl`. |
| Session layer factory | `ServerSessionLayerFactory` | Wrapper session layer factory | Replaceable through `setSessionLayerFactory`. |
| Logical devices | Registered through application code | None by default | Parsed and registered before building the server. |
| Security settings | Per logical device | No restriction by default unless added | Configured through `LogicalDevice.addRestriction`. |
| Connection limits | Not directly exposed in this file | Determined by lower-layer configuration | Tuned through shared `ServerSettings`. |

Construction steps:

1. Create a TCP builder with a port.
2. Optionally set a custom session layer factory.
3. Call `build()`.
4. Parse logical devices into a `DataDirectory`.
5. Construct `ServerTcpLayer` with settings and directory.
6. Return `DlmsServer`.

#### UDP Server
UDP construction is exposed through `udpServerBuilder(...)`. UDP implements the connection-less UDP transport profile defined in Green Book Ed.10 section 7.3.3.

Configuration options:

| Option | Type | Default Behavior | Notes |
|---|---|---|---|
| Port | Integer | Default DLMS port if omitted | Configured via `UdpServerSettingsImpl`. |
| General server settings | Shared `ServerSettings` | Inactivity timeout, response timeout, max clients, connection listener, referencing method | Applied through `setPropertiesTo`. |
| Logical devices | Registered through application code | None by default | Parsed and registered before building the server. |
| Session layer factory | Not exposed | N/A | UDP uses the connection-less UDP transport profile rather than a configurable wrapper or HDLC session layer factory. |

Construction steps:

1. Create a UDP builder with a port.
2. Optionally configure general server settings.
3. Call `build()`.
4. Parse logical devices into a `DataDirectory`.
5. Construct `ServerUdpLayer` with settings and directory.
6. Return `DlmsServer`.

Behavioral notes:

- Each remote socket address gets its own association.
- Associations whose clients stop sending are reclaimed after the configured inactivity timeout, or after 60 seconds if none is set.
- A client that retransmits or reconnects must re-associate.

#### HDLC Serial Server
HDLC serial construction is exposed through `serialServerBuilder(...)`. The serial link operates with HDLC framing per IEC 62056-46 and serves one client at a time.

Configuration options:

| Option | Type | Default Behavior | Notes |
|---|---|---|---|
| Serial port name | String | Required | E.g. `/dev/ttyUSB0` or `COM3`; validated as non-null and non-empty during build. |
| Baud rate | Integer | 9600 | Must be positive; line is always operated as 8 data bits, 1 stop bit, no parity. |
| Session layer factory | `ServerSessionLayerFactory` | HDLC session layer factory | Replaceable through `setSessionLayerFactory`, but defaults to HDLC. |
| General server settings | Shared `ServerSettings` | Inactivity timeout, response timeout, max clients, connection listener, referencing method | Applied through `setPropertiesTo`. |
| Logical devices | Registered through application code | None by default | Parsed and registered before building the server. |

Construction steps:

1. Create a serial builder with a serial port name.
2. Optionally set baud rate and session layer factory.
3. Call `build()`.
4. Validate the serial port name.
5. Parse logical devices into a `DataDirectory`.
6. Construct `ServerSerialLayer` with settings, directory, and session layer factory.
7. Return `DlmsServer`.

Behavioral notes:

- The serial server waits for the next client’s SNRM after a client releases the association.
- Invalid baud rates cause an argument exception.
- Missing or empty serial port names cause an argument exception during build.

**Updated** Added UDP and HDLC serial configuration and construction paths alongside the existing TCP path.

**Section sources**
- [DlmsServer.java:240-309](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L240-L309)
- [DlmsServer.java:310-365](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L310-L365)
- [DlmsServer.java:380-414](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L380-L414)
- [DlmsServer.java:438-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L438-L502)

### Data Directory and COSEM Dispatch
`DataDirectoryImpl` is the central dispatcher for COSEM operations.

GET path:

- Retrieves the logical device and COSEM class instance.
- Locates the attribute by ID.
- Checks access mode and authentication requirements.
- Invokes the attribute accessor.

SET path:

- Resolves the COSEM class instance.
- Looks up the attribute.
- Validates the incoming data type.
- Checks write access mode and authentication.
- Calls the attribute setter.

ACTION path:

- Resolves the COSEM class instance.
- Finds the method by ID.
- Checks method access mode and authentication.
- Invokes the method with parameters.

Error mapping:

- Missing object → `OBJECT_UNDEFINED`.
- Denied access → `READ_WRITE_DENIED`.
- Invalid data type → `TYPE_UNMATCHED`.

**Section sources**
- [DataDirectoryImpl.java:42-89](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L42-L89)
- [DataDirectoryImpl.java:91-144](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L91-L144)
- [DataDirectoryImpl.java:146-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L146-L200)

### Logical Device Registration Model
Logical devices organize COSEM objects and enforce per-device constraints.

Registration model:

- Application creates one or more `LogicalDevice` instances.
- Each logical device registers COSEM objects through `registerCosemObject(...)`.
- Objects must be annotated with `@CosemClass`.
- Logical device conformance can be restricted through `setConformance(...)`.
- Security restrictions can be added per client ID through `addRestriction(...)`.

Access control model:

- If no restriction is set, the server accepts connections from all client IDs.
- When restrictions exist, the server uses the configured `SecuritySuite` for each client ID.

**Section sources**
- [LogicalDevice.java:24-93](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L24-L93)
- [LogicalDevice.java:95-199](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L95-L199)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)

### Custom COSEM Class Implementation Example Pattern
To implement a custom COSEM class:

1. Annotate a class with `@CosemClass(id = ..., version = ...)`.
2. Extend `CosemInterfaceObject`.
3. Provide an OBIS-based instance ID.
4. Declare attributes using attribute annotations.
5. Declare methods using method annotations.
6. Implement getters and setters according to the attribute access mode.
7. Register the object with a `LogicalDevice`.

Example pattern outline:

```mermaid
classDiagram
    class CosemInterfaceObject {
        +getInstanceId() ObisCode
        +getInterceptor() DlmsInterceptor
    }

    class CustomBusinessClass {
        -attributeValue DataObject
        +getAttributeValue() DataObject
        +setAttributeValue(value) void
        +doAction(params) DataObject
    }

    CosemInterfaceObject <|-- CustomBusinessClass
```

**Diagram sources**
- [CosemInterfaceObject.java:18-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L18-L97)
- [CosemClass.java:18-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L18-L71)

**Section sources**
- [CosemClass.java:18-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L18-L71)
- [CosemInterfaceObject.java:18-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L18-L97)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)

### Connection Lifecycle and Monitoring
Connection monitoring is provided through `ServerConnectionListener`.

Behavior:

- Implemented by application code.
- Receives connection open and close callbacks.
- Receives `ServerConnectionInfo` containing connection details.

Active association tracking:

- `ConnectionRegistry` maintains active associations after association establishment.
- Associations are registered and unregistered by connection lifecycle hooks.
- Event notifications filter associations by logical device ID.

Resource cleanup:

- `DlmsServer.close()` closes the transport layer.
- `DlmsServer.shutdown()` closes the server and attempts to notify clients.
- Failed client sends are ignored so one broken connection does not block others.

```mermaid
stateDiagram-v2
    [*] --> Listening
    Listening --> Connected : "Client connects"
    Connected --> Associated : "Association established"
    Associated --> Disconnected : "Client disconnects"
    Connected --> Disconnected : "Connection failure"
    Associated --> Disconnected : "Server shutdown"
    Disconnected --> [*]
```

**Diagram sources**
- [ServerConnectionListener.java:18-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L18-L36)
- [ConnectionRegistry.java:18-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L18-L61)
- [DlmsServer.java:47-120](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L47-L120)

**Section sources**
- [ServerConnectionListener.java:18-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L18-L36)
- [ConnectionRegistry.java:18-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L18-L61)
- [DlmsServer.java:47-120](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L47-L120)

### Built-in System Class Examples

#### Association Logical Name Class
`AssociationLnClass` implements DLMS association management.

Highlights:

- Class ID 15, version 1.
- Exposes association state through read-only attributes.
- Supports selective access filtering for object lists.
- References the security setup object.
- Injects `DataDirectoryImpl` to query logical device state.

Use case:

- Clients read association status and partner information.
- Servers expose the current association’s security setup reference.

**Section sources**
- [AssociationLnClass.java:18-120](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java#L18-L120)

#### Security Setup
`SecuritySetup` manages security policy, suite, and key transfer.

Highlights:

- Class ID 64.
- Read-only attributes expose security policy, security suite, client system title, and server system title.
- Method `globalKeyTransfer` updates per-client keys using wrapped keys.
- Uses the master key and logical device restrictions.

Use case:

- Securely update authentication or encryption keys for a specific client.

**Section sources**
- [SecuritySetup.java:18-168](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L18-L168)

#### Clock
`Clock` implements the standard DLMS clock interface.

Highlights:

- Class ID 8.
- Attributes cover time, time zone, status, daylight saving configuration, and clock base.

Use case:

- Synchronize meter time or expose current time to authorized clients.

**Section sources**
- [Clock.java:18-59](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java#L18-L59)

#### SAP Assignment
`SapAssignment` maps SAP values to logical device names.

Highlights:

- Class ID 17.
- Read-only list generated from registered logical devices.

Use case:

- Allow clients to discover logical device names mapped to SAP identifiers.

**Section sources**
- [SapAssignment.java:18-74](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java#L18-L74)

#### TCP/UDP Setup and IPv4 Setup
`TcpUdpSetupClass` and `Ipv4Setup` expose network configuration attributes.

Highlights:

- TCP/UDP setup includes reference, IP addresses, subnet mask, and gateway.
- IPv4 setup includes port, IP reference, MSS, concurrent connection count, and inactivity timeout.

Use case:

- Configure or inspect network-related DLMS stack settings.

**Section sources**
- [TcpUdpSetupClass.java:18-50](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/TcpUdpSetupClass.java#L18-L50)
- [Ipv4Setup.java:18-49](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Ipv4Setup.java#L18-L49)

### Server Transport Profiles
jDLMS now supports three server transport profiles through dedicated builders and settings interfaces.

| Transport | Builder | Settings Interface | Primary Use Case |
|---|---|---|---|
| TCP | `TcpServerBuilder` | `TcpServerSettings` | Reliable, connection-oriented DLMS over TCP with configurable session layer. |
| UDP | `UdpServerBuilder` | `UdpServerSettings` | Connection-less DLMS over UDP datagrams per Green Book Ed.10 section 7.3.3. |
| HDLC Serial | `SerialServerBuilder` | `SerialServerSettings` | HDLC-framed DLMS over a serial line per IEC 62056-46. |

Shared configuration:

- All builders extend `ServerBuilder` and apply shared `ServerSettings` through `setPropertiesTo`.
- Shared settings include inactivity timeout, response timeout, maximum clients, connection listener, referencing method, and announced server maximum receive PDU size.

Transport-specific differences:

- TCP allows choosing between wrapper and HDLC session layer factories.
- UDP uses the connection-less UDP layer and tracks associations per remote socket address.
- HDLC serial uses the serial layer with HDLC framing and typically serves one client at a time.

**Section sources**
- [DlmsServer.java:240-309](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L240-L309)
- [DlmsServer.java:310-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L310-L502)
- [ServerSettings.java:18-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L18-L46)
- [TcpServerSettings.java:18-26](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java#L18-L26)
- [UdpServerSettings.java:18-35](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java#L18-L35)
- [SerialServerSettings.java:18-42](file://src/main/java-server/org/openmuc/jdlms/settings/server/SerialServerSettings.java#L18-L42)

## Dependency Analysis

```mermaid
graph LR
  DlmsServer["DlmsServer"] --> DataDirectoryImpl["DataDirectoryImpl"]
  DlmsServer --> TcpBuilder["TcpServerBuilder"]
  DlmsServer --> UdpBuilder["UdpServerBuilder"]
  DlmsServer --> SerialBuilder["SerialServerBuilder"]
  TcpBuilder --> ServerTcpLayer["ServerTcpLayer"]
  UdpBuilder --> ServerUdpLayer["ServerUdpLayer"]
  SerialBuilder --> ServerSerialLayer["ServerSerialLayer"]
  DataDirectoryImpl --> LogicalDevice["LogicalDevice"]
  DataDirectoryImpl --> ConnectionRegistry["ConnectionRegistry"]
  LogicalDevice --> CosemInterfaceObject["CosemInterfaceObject"]
  CosemInterfaceObject --> DlmsInterceptor["DlmsInterceptor"]
  DlmsInterceptor --> DlmsInvocationContext["DlmsInvocationContext"]
  SystemClasses["System Classes"] --> DataDirectoryImpl
```

**Diagram sources**
- [DlmsServer.java:18-45](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L18-L45)
- [DlmsServer.java:240-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L240-L502)
- [DataDirectoryImpl.java:27-40](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L27-L40)
- [ConnectionRegistry.java:18-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L18-L61)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [CosemInterfaceObject.java:18-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L18-L97)
- [DlmsInterceptor.java:18-42](file://src/main/java-server/org/openmuc/jdlms/DlmsInterceptor.java#L18-L42)
- [DlmsInvocationContext.java:18-137](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java#L18-L137)

**Section sources**
- [DlmsServer.java:18-45](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L18-L45)
- [DataDirectoryImpl.java:27-40](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L27-L40)
- [ConnectionRegistry.java:18-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L18-L61)

## Performance Considerations

- Object resolution uses map-based lookups by logical device and instance ID, which should provide efficient dispatch for typical workloads.
- Event notification broadcasts iterate over active associations; high numbers of concurrent clients increase broadcast cost.
- Attribute and method access checks are performed per request; expensive access decisions should be cached where safe.
- Large attribute lists, such as association object lists, may be built lazily and filtered selectively to reduce memory pressure.
- Connection cleanup is centralized through transport layer closure; avoid long-running blocking operations inside attribute getters or method handlers.
- UDP associations are reclaimed after inactivity timeouts, reducing stale state when clients stop sending.
- HDLC serial typically serves one client at a time, making serialization predictable but limiting concurrency on the serial link.
- UDP datagram exchange avoids HDLC framing overhead compared with serial HDLC, while TCP provides reliable delivery and ordering.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common issues and resolutions:

| Symptom | Likely Cause | Resolution |
|---|---|---|
| COSEM method returns `OBJECT_UNDEFINED` | Logical device or object instance not registered. | Verify logical device registration and COSEM object registration. |
| Attribute access returns `READ_WRITE_DENIED` | Access mode requires authentication or denies writes. | Ensure proper authentication and correct attribute access mode. |
| SET fails with `TYPE_UNMATCHED` | Incoming data type does not match declared attribute type. | Validate `DataObject` type against the attribute declaration. |
| Event notification fails for some clients | Client connection broke during send. | Handle gracefully; the server already skips failed connections. |
| Short-name information report fails | No short name registered for the notified object. | Register the object’s base name range before sending reports. |
| Server does not stop cleanly | Underlying transport still holds resources. | Call `shutdown()` or `close()` to release resources. |
| UDP client cannot associate | Wrong UDP port or missing logical device registration. | Verify `udpServerBuilder` port and logical device registration. |
| UDP association disappears unexpectedly | Client stopped sending and inactivity timeout expired. | Adjust inactivity timeout or ensure the client periodically associates. |
| Serial server throws invalid argument exception | Missing serial port name or non-positive baud rate. | Supply a valid serial port name and positive baud rate. |
| Serial communication works only for one client | HDLC serial server serves one client at a time. | Design the application around single-client serial access. |

**Section sources**
- [DataDirectoryImpl.java:42-89](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L42-L89)
- [DataDirectoryImpl.java:91-144](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L91-L144)
- [DataDirectoryImpl.java:146-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L146-L200)
- [DlmsServer.java:47-120](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L47-L120)
- [DlmsServer.java:380-414](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L380-L414)
- [DlmsServer.java:438-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L438-L502)

## Conclusion
The jDLMS server API centers on `DlmsServer` as the host, `LogicalDevice` as the organizational unit for COSEM objects, and `DataDirectoryImpl` as the runtime registry and dispatcher. Custom business logic is expressed through `@CosemClass`-annotated classes extending `CosemInterfaceObject`, with attributes and methods governed by access modes and security policies. Built-in system classes provide standard DLMS functionality such as association, security setup, clock, SAP assignment, and network configuration. Interceptors and connection listeners enable cross-cutting monitoring, logging, and lifecycle awareness.

For production deployments, choose the appropriate transport profile:

- Use TCP for reliable, connection-oriented communication with configurable session layer behavior.
- Use UDP for connection-less datagram exchange following Green Book Ed.10 section 7.3.3, accounting for per-socket association lifetime and reassociation behavior.
- Use HDLC serial for serial-line deployment following IEC 62056-46, keeping in mind single-client-at-a-time behavior and 8N1 framing.

Configure TCP ports, UDP ports, serial port names, baud rates, session layer factories, per-client security restrictions, logical device conformance, and shared server settings carefully, and ensure proper resource cleanup through `DlmsServer.shutdown()` or `close()`.

[No sources needed since this section summarizes without analyzing specific files]