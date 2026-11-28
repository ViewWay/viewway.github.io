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

# Server Setup and Configuration

<cite>
**Referenced Files in This Document**
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [ServerBuilder.java](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java)
- [TcpServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java)
- [ServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java)
- [LogicalDevice.java](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java)
- [ServerConnectionInfo.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java)
- [ServerConnectionListener.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java)
- [ServerSessionLayerFactories.java](file://src/main/java-server/org/openmuc/jdlms/sessionlayer/server/ServerSessionLayerFactories.java)
- [ConnectionRegistry.java](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java)
</cite>

## Update Summary
**Changes Made**
- Added comprehensive documentation for the new `DlmsServer.sendDataNotification` overloads
- Updated the event notification section to include both legacy EVENT_NOTIFICATION and new DATA_NOTIFICATION capabilities
- Enhanced the architecture diagram to show data notification flow
- Added detailed explanation of ConnectionRegistry-based notification delivery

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
This document explains how to set up and configure the jDLMS server for hosting DLMS/COSEM services. It focuses on:
- The main server entry point, including lifecycle methods and event notification capabilities.
- The builder pattern used to construct servers with TCP transport.
- Advanced configuration through settings interfaces.
- Practical guidance for multiple logical devices, custom session layers, startup failures, resource management, graceful shutdown, monitoring connections, container integration, and production deployment considerations.
- **New**: Comprehensive coverage of the `sendDataNotification` API for pushing Green Book data notifications to associated clients.

## Project Structure
The server-side API relevant to this documentation is located under the server-specific source tree. The key classes are:
- `DlmsServer`: physical device entry point and lifecycle owner.
- `ServerBuilder` and its nested `ServerSettingsImpl`, plus `DlmsServer.TcpServerBuilder`: construction pipeline.
- `ServerSettings` and `TcpServerSettings`: configuration contracts.
- `LogicalDevice`: per-device model, object registration, security restrictions, and conformance.
- `ServerConnectionListener` and `ServerConnectionInfo`: connection monitoring.
- `ServerSessionLayerFactories`: factory helpers for default session layer implementations.
- `ConnectionRegistry`: manages active associations and provides logical device-based lookups.

```mermaid
graph TB
  App["Application Code"] --> Builder["ServerBuilder<br/>and TcpServerBuilder"]
  Builder --> Settings["ServerSettings / TcpServerSettings"]
  Builder --> Ld["LogicalDevice"]
  Builder --> Transport["ServerTransportLayer"]
  Transport --> Server["DlmsServer"]
  Server --> Registry["ConnectionRegistry"]
  Server --> Event["Event Notification"]
  Server --> DataNotify["Data Notification"]
```

**Diagram sources**
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)
- [ServerBuilder.java:72-149](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L72-L149)
- [ServerSettings.java:18-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L18-L46)
- [TcpServerSettings.java:18-26](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java#L18-L26)
- [LogicalDevice.java:104-173](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L104-L173)

**Section sources**
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)
- [ServerBuilder.java:72-149](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L72-L149)

## Core Components
- DlmsServer hosts the DLMS/COSEM service stack and owns the underlying transport layer. It exposes lifecycle control, event notifications, and data notifications to associated clients.
- ServerBuilder constructs a server by registering LogicalDevice instances and applying ServerSettings. Its nested implementation holds timeouts, client limits, referencing method, PDU size, and connection listener.
- TcpServerBuilder specializes ServerBuilder for TCP, adding port configuration and session layer factory selection.
- ServerSettings defines general server behavior such as timeouts, maximum concurrent clients, connection listener, referencing method, and maximum receive PDU size.
- TcpServerSettings extends ServerSettings with the TCP listening port.
- LogicalDevice models a logical device (meter), including ID, name, manufacturer identifier, master key, COSEM objects, security restrictions per client ID, and conformance flags.
- ServerConnectionListener and ServerConnectionInfo enable monitoring of connection open/close events.
- ServerSessionLayerFactories provides factory helpers for default session layers.
- ConnectionRegistry maintains active associations and provides lookup by logical device for notification delivery.

**Section sources**
- [DlmsServer.java:43-113](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L43-L113)
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)
- [ServerBuilder.java:72-149](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L72-L149)
- [ServerBuilder.java:151-340](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L151-L340)
- [ServerSettings.java:18-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L18-L46)
- [TcpServerSettings.java:18-26](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java#L18-L26)
- [LogicalDevice.java:104-173](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L104-L173)
- [LogicalDevice.java:200-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L200-L262)
- [ServerConnectionListener.java:18-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L18-L36)
- [ServerConnectionInfo.java:18-70](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java#L18-L70)
- [ServerSessionLayerFactories.java:18-49](file://src/main/java-server/org/openmuc/jdlms/sessionlayer/server/ServerSessionLayerFactories.java#L18-L49)

## Architecture Overview
At runtime, DlmsServer wraps a transport layer that accepts TCP connections, resolves logical devices, negotiates associations, and routes DLMS requests. The builder composes the server before start; once built, it immediately starts the transport layer.

```mermaid
sequenceDiagram
  participant App as "Application"
  participant Builder as "ServerBuilder/TcpServerBuilder"
  participant Ld as "LogicalDevice"
  participant Settings as "ServerSettings/TcpServerSettings"
  participant Transport as "ServerTransportLayer"
  participant Server as "DlmsServer"

  App->>Builder: registerLogicalDevices(...)
  App->>Builder: setMaxClients(...)
  App->>Builder: setInactivityTimeout(...)
  App->>Builder: setResponseTimeout(...)
  App->>Builder: setRefernceingMethod(...)
  App->>Builder: setMaxReceivePduSize(...)
  App->>Builder: setConnectionListener(...)
  App->>Builder: setTcpPort(...)
  App->>Builder: build()
  Builder->>Settings: apply properties
  Builder->>Transport: create with settings + data directory
  Builder->>Server: newServer(transport, dataDirectory)
  Server->>Transport: start()
  Server-->>App: started server instance
```

**Diagram sources**
- [ServerBuilder.java:151-340](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L151-L340)
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)

## Detailed Component Analysis

### DlmsServer Lifecycle and Event Notifications
DlmsServer is the physical device host. Its public lifecycle methods include:
- start(): starts the underlying transport layer.
- close(): closes the transport layer and releases resources.
- shutdown(): delegates to close(), signaling graceful shutdown semantics to callers.

#### Legacy Event Notifications
Legacy event notifications are sent to all currently associated clients bound to a specific logical device. The server encodes either an EVENT_NOTIFICATION or an information report depending on the association's referencing method. IO errors during delivery are silently skipped for failed connections.

#### New Data Notification API
**Updated** The server now supports two forms of data notifications for Green Book compliance:

1. **Convenience overload**: `sendDataNotification(int logicalDeviceId, long invokeIdAndPriority, DataObject data)`
   - Simple form without timestamp
   - Internally delegates to the full form with null timestamp

2. **Full overload**: `sendDataNotification(int logicalDeviceId, long invokeIdAndPriority, Calendar time, DataObject data)`
   - Complete form with optional timestamp
   - Supports self-addressed notifications and confirmation requests via invokeIdAndPriority field

Both forms push notifications through `ConnectionRegistry.byLogicalDevice(logicalDeviceId)` to every association under the target logical device. Failed connections are silently skipped during delivery.

```mermaid
flowchart TD
  Start(["sendDataNotification(ldId, invokeId, data)"]) --> BuildPdu["Build Data_Notification PDU"]
  BuildPdu --> SetTime{"Has timestamp?"}
  SetTime -->|Yes| EncodeTime["Encode CosemDateTime"]
  SetTime -->|No| SkipTime["Skip timestamp"]
  EncodeTime --> SetBody["Set notification body"]
  SkipTime --> SetBody
  SetBody --> Iterate["Get associations via ConnectionRegistry.byLogicalDevice(ldId)"]
  Iterate --> Send{"Association send success?"}
  Send -->|Yes| NextAssoc["Next Association"]
  Send -->|No| Skip["Skip failed connection"]
  Skip --> NextAssoc
  NextAssoc --> End(["Done"])
```

**Diagram sources**
- [DlmsServer.java:144-192](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L144-L192)
- [ConnectionRegistry.java:51-60](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L51-L60)

**Section sources**
- [DlmsServer.java:43-113](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L43-L113)
- [DlmsServer.java:144-192](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L144-L192)
- [ConnectionRegistry.java:51-60](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L51-L60)

### ServerBuilder and TcpServerBuilder Construction
ServerBuilder is an abstract base for constructing servers. It:
- Maintains a list of LogicalDevice instances and a management logical device.
- Holds common settings: inactivity timeout, response timeout, max clients, connection listener, referencing method, and maximum receive PDU size.
- Validates parameters (e.g., non-negative timeouts, bounded PDU size).
- Parses registered logical devices into a DataDirectory, registering system classes and COSEM objects.
- Creates a transport layer and a DlmsServer instance, then starts it.

TcpServerBuilder adds TCP-specific configuration:
- setTcpPort(int): sets the listening port.
- setSessionLayerFactory(ServerSessionLayerFactory): selects the session layer implementation.
- build(): applies settings, builds the transport layer, and returns a running DlmsServer.

```mermaid
classDiagram
  class ServerBuilder {
    -List~LogicalDevice~ logicalDevices
    -LogicalDevice managementLd
    -int inactivityTimeout
    -int responseTimeout
    -int maxClients
    -ServerConnectionListener connectionListener
    -ReferencingMethod referencingMethod
    -int serverMaxReceivePduSize
    +registerLogicalDevice(...)
    +setMaxClients(int)
    +setInactivityTimeout(int)
    +setResponseTimeout(int)
    +setRefernceingMethod(ReferencingMethod)
    +setMaxReceivePduSize(int)
    +build() DlmsServer
  }

  class TcpServerBuilder {
    -int port
    -ServerSessionLayerFactory sessionLayerFactory
    +setTcpPort(int)
    +setSessionLayerFactory(ServerSessionLayerFactory)
    +build() DlmsServer
  }

  class ServerSettings {
    <<interface>>
    +getInactivityTimeout() int
    +getResponseTimeout() int
    +getMaxClients() int
    +getConnectionListener() ServerConnectionListener
    +getReferencingMethod() ReferencingMethod
    +getServerMaxReceivePduSize() int
  }

  class TcpServerSettings {
    <<interface>>
    +getTcpPort() int
  }

  ServerBuilder <|-- TcpServerBuilder
  ServerSettings <|.. TcpServerSettings
```

**Diagram sources**
- [ServerBuilder.java:72-149](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L72-L149)
- [ServerBuilder.java:151-340](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L151-L340)
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)
- [ServerSettings.java:18-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L18-L46)
- [TcpServerSettings.java:18-26](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java#L18-L26)

**Section sources**
- [ServerBuilder.java:72-149](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L72-L149)
- [ServerBuilder.java:151-340](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L151-L340)
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)

### ServerSettings and TcpServerSettings Configuration
ServerSettings exposes:
- getInactivityTimeout(): idle connection timeout.
- getResponseTimeout(): server wait time for client responses.
- getMaxClients(): maximum concurrent clients (zero means unlimited).
- getConnectionListener(): callback for connection open/close events.
- getReferencingMethod(): SHORT or LOGICAL referencing mode.
- getServerMaxReceivePduSize(): announced maximum request PDU size.

TcpServerSettings adds:
- getTcpPort(): TCP listening port.

These are implemented by ServerBuilder.ServerSettingsImpl and DlmsServer.TcpServerSettingsImpl.

Practical implications:
- Timeouts use milliseconds semantics where applicable; zero disables the timeout.
- Maximum receive PDU size must be within [0, 0xffff].
- Connection listener enables monitoring active connections via ServerConnectionInfo.

**Section sources**
- [ServerSettings.java:18-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L18-L46)
- [TcpServerSettings.java:18-26](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java#L18-L26)
- [ServerBuilder.java:72-149](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L72-L149)

### LogicalDevice Model and Multiple Devices
LogicalDevice represents one logical device within the physical server. Key responsibilities:
- Identity: logical device ID, logical device name, manufacturer ID, device ID.
- Security: optional master key and per-client-id security restrictions.
- Objects: registration of COSEM interface objects.
- Conformance: advertised DLMS/COSEM capabilities.

The builder validates duplicate logical device IDs and ensures required keys when restrictions are configured.

```mermaid
classDiagram
  class LogicalDevice {
    -int logicalDeviceId
    -String logicalDeviceName
    -Map~Integer,SecuritySuite~ restrictions
    -Set~ConformanceSetting~ conformance
    -byte[] systemTitle
    -byte[] masterKey
    +setMasterKey(byte[])
    +addRestriction(int clientId, SecuritySuite)
    +registerCosemObject(...)
    +setConformance(ConformanceSetting...)
    +getLogicalDeviceId() int
    +getSystemTitle() byte[]
    +getRestrictions() Map~Integer,SecuritySuite~
  }
```

**Diagram sources**
- [LogicalDevice.java:104-173](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L104-L173)
- [LogicalDevice.java:200-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L200-L262)

**Section sources**
- [LogicalDevice.java:104-173](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L104-L173)
- [LogicalDevice.java:200-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L200-L262)

### Custom Session Layer Integration
ServerSessionLayerFactories provides two default factories:
- Hdlc session layer factory.
- Wrapper session layer factory.

TcpServerBuilder.setSessionLayerFactory allows injecting a custom ServerSessionLayerFactory, enabling application-specific session processing or wrapping logic.

```mermaid
sequenceDiagram
  participant App as "Application"
  participant Builder as "TcpServerBuilder"
  participant Factory as "ServerSessionLayerFactory"
  participant Layer as "ServerSessionLayer"

  App->>Builder: setSessionLayerFactory(factory)
  Builder->>Factory: newSesssionLayer(streamAccessor, settings)
  Factory-->>Builder: Layer instance
  Builder->>Builder: build()
```

**Diagram sources**
- [ServerSessionLayerFactories.java:18-49](file://src/main/java-server/org/openmuc/jdlms/sessionlayer/server/ServerSessionLayerFactories.java#L18-L49)
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)

**Section sources**
- [ServerSessionLayerFactories.java:18-49](file://src/main/java-server/org/openmuc/jdlms/sessionlayer/server/ServerSessionLayerFactories.java#L18-L49)
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)

### Monitoring Active Connections
Use ServerConnectionListener to observe connection lifecycle changes. The callback receives ServerConnectionInfo, which includes:
- Client IP address.
- Logical device address.
- Client ID.
- Status: OPEN or CLOSED.

```mermaid
flowchart TD
  NewConn["Client connects"] --> NotifyOpen["connectionChanged(Status.OPEN)"]
  CloseConn["Client disconnects"] --> NotifyClose["connectionChanged(Status.CLOSED)"]
  NotifyOpen --> Monitor["Application monitors state"]
  NotifyClose --> Monitor
```

**Diagram sources**
- [ServerConnectionListener.java:18-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L18-L36)
- [ServerConnectionInfo.java:18-70](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java#L18-L70)

**Section sources**
- [ServerConnectionListener.java:18-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L18-L36)
- [ServerConnectionInfo.java:18-70](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java#L18-L70)

## Dependency Analysis
High-level dependencies between core components:

```mermaid
graph LR
  DlmsServer --> ServerTransportLayer
  DlmsServer --> DataDirectoryImpl
  DlmsServer --> ConnectionRegistry
  ServerBuilder --> LogicalDevice
  ServerBuilder --> ServerSettings
  TcpServerBuilder --> ServerSessionLayerFactory
  ServerSessionLayerFactories --> ServerHdlcSessionLayer
  ServerSessionLayerFactories --> ServerWrapperLayer
```

**Diagram sources**
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)
- [ServerBuilder.java:151-340](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L151-L340)
- [ServerSessionLayerFactories.java:18-49](file://src/main/java-server/org/openmuc/jdlms/sessionlayer/server/ServerSessionLayerFactories.java#L18-L49)

**Section sources**
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)
- [ServerBuilder.java:151-340](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L151-L340)
- [ServerSessionLayerFactories.java:18-49](file://src/main/java-server/org/openmuc/jdlms/sessionlayer/server/ServerSessionLayerFactories.java#L18-L49)

## Performance Considerations
- Timeout tuning:
  - Inactivity timeout prevents idle connections from holding resources indefinitely.
  - Response timeout bounds waiting time for client responses.
- Connection limits:
  - Set maxClients to cap concurrent sessions and protect memory/CPU usage.
- PDU sizing:
  - Adjust maximum receive PDU size to match network constraints and avoid oversized messages.
- Referencing method:
  - SHORT referencing can reduce overhead for certain scenarios but requires proper SN table setup.
- Session layer:
  - Choose appropriate session layer factory to balance throughput and feature support.
- Data notification performance:
  - Broadcasting data notifications to all associations under a logical device can be expensive with many connected clients.
  - Consider filtering applications at the application level to reduce unnecessary broadcasts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common issues and resolutions:
- Port already in use:
  - The TCP layer will fail to bind to the configured port during start(). Change the port via TcpServerBuilder.setTcpPort or release the conflicting process.
- Invalid configuration:
  - Negative timeout values or invalid PDU sizes cause IllegalArgumentException during build(). Ensure timeouts are non-negative and PDU size is within [0, 0xffff].
- Duplicate logical device ID:
  - Registering multiple LogicalDevice instances with the same ID throws IllegalPametrizationError. Verify unique IDs.
- Missing security configuration:
  - If restrictions require authentication, ensure master keys are set for affected LogicalDevice instances.
- Resource leaks:
  - Always call close() or shutdown() on the DlmsServer instance to release transport resources.
- Data notification failures:
  - If data notifications fail to deliver, check that the logical device ID matches active associations.
  - Verify that ConnectionRegistry contains associations for the target logical device.

Startup failure flow:

```mermaid
flowchart TD
  Start(["build()"]) --> Validate["Validate settings"]
  Validate --> Valid{"Valid?"}
  Valid -->|No| ThrowErr["Throw validation exception"]
  Valid -->|Yes| CreateTransport["Create ServerTransportLayer"]
  CreateTransport --> StartTransport["start()"]
  StartTransport --> Started{"Started successfully?"}
  Started -->|No| IoErr["IOException during start"]
  Started -->|Yes| ReturnServer["Return DlmsServer"]
```

**Diagram sources**
- [ServerBuilder.java:151-340](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L151-L340)
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)

Graceful shutdown procedure:
- Call shutdown() on the DlmsServer instance to close the transport and release resources.
- Use ServerConnectionListener to track closed connections if you need application-level cleanup.

Monitoring active connections:
- Implement ServerConnectionListener and inspect ServerConnectionInfo.Status to count OPEN connections and handle CLOSE events.

**Section sources**
- [ServerBuilder.java:151-340](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L151-L340)
- [DlmsServer.java:43-113](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L43-L113)
- [DlmsServer.java:201-245](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L245)
- [ServerConnectionListener.java:18-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L18-L36)
- [ServerConnectionInfo.java:18-70](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java#L18-L70)

## Conclusion
The jDLMS server centers around DlmsServer as the lifecycle owner, with ServerBuilder and TcpServerBuilder providing a clear, validated construction path. Configure timeouts, connection limits, PDU sizes, and referencing modes through ServerSettings, add one or more LogicalDevice instances, and select a suitable session layer. 

**Enhanced capabilities**: The server now provides comprehensive data notification support through two overloaded `sendDataNotification` methods. The convenience form offers simple broadcasting without timestamps, while the full form supports Green Book-compliant notifications with optional timestamps and advanced invoke ID/priority handling. Both forms leverage ConnectionRegistry for efficient delivery to all associations under a target logical device.

Monitor connections via ServerConnectionListener, handle startup failures by validating inputs and ports, and always perform graceful shutdown through close()/shutdown(). For production, tune performance parameters according to workload and deploy with robust lifecycle management in your application container.

[No sources needed since this section summarizes without analyzing specific files]