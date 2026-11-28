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

# TCP Connections

<cite>
**Referenced Files in This Document**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
- [ConsoleClient.java](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java)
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
This document explains how jDLMS manages TCP connections for DLMS/COSEM communication. It focuses on:

- The `TcpConnectionBuilder` fluent API for configuring host, port, session layer, and transport protocol.
- The `TcpSettings` interface and the configuration parameters exposed to the connection stack.
- Connection establishment through the wrapper or HDLC session layers over TCP.
- DLMS association handshake behavior as implemented by the connection classes.
- Error handling around network I/O and connection lifecycle.
- Practical setup patterns, including basic TCP clients and resource cleanup.
- Known limitations with respect to timeouts, SSL/TLS, buffer sizes, and connection pooling.

The documentation is based strictly on the repository’s Java source code and sample usage.

## Project Structure
TCP-related client functionality lives primarily under the following packages:

- `org.openmuc.jdlms`: Builder and connection entry points (`TcpConnectionBuilder`, `ConnectionBuilder`, `DlmsConnection`).
- `org.openmuc.jdlms.settings.client`: Configuration interfaces (`Settings`, `TcpSettings`, `HdlcSettings`, `HdlcTcpSettings`).
- `org.openmuc.jdlms.transportlayer.client`: Transport implementation (`TcpLayer`).
- `org.openmuc.jdlms.sessionlayer.client`: Session implementations (`WrapperLayer`, `HdlcLayer`).
- `src/sample/java/.../sample/client`: Example client showing a basic TCP DLMS client.

```mermaid
graph TB
    App["Application Code"] --> Tcb["TcpConnectionBuilder"]
    Tcb --> Cb["ConnectionBuilder"]
    Tcb --> Ts["TcpSettingsImpl<br/>implements TcpSettings, HdlcTcpSettings"]
    Ts --> Si["SettingsImpl"]
    Si --> S["Settings"]
    Tcb --> Sl["SessionLayer"]
    Sl --> Wl["WrapperLayer"]
    Sl --> Hl["HdlcLayer"]
    Wl --> Tr["TransportLayer"]
    Tr --> Tcp["TcpLayer"]
    Dlms["DlmsConnection"] --> Sl
```

**Diagram sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [HdlcLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L200)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)

**Section sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [HdlcLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L200)

## Core Components
- `TcpConnectionBuilder`: A fluent builder that configures an IP-based DLMS client, selects either wrapper or HDLC session mode, and builds a connected `DlmsConnection`.
- `ConnectionBuilder`: Shared base logic for DLMS settings such as security suite, client ID, logical device ID, response timeout, system title, and connection construction.
- `TcpSettings`: Interface exposing remote address, port, and transport protocol from the TCP-specific settings implementation.
- `TcpLayer`: Low-level TCP socket management, including opening, reading, writing, closing, and setting read timeouts.
- `WrapperLayer`: Wrapper header framing and asynchronous reader thread; it opens the underlying transport and dispatches incoming data.
- `HdlcLayer`: HDLC session implementation used when `useHdlc()` is selected.
- `DlmsConnection` and `DlmsLnConnection`: High-level DLMS/COSEM client APIs; `build()` triggers connection and association.

Key responsibilities:

| Component | Responsibility |
|---|---|
| `TcpConnectionBuilder` | Configures remote address/port, session type (wrapper vs HDLC), and transport protocol (TCP vs UDP). Builds the connection. |
| `ConnectionBuilder.SettingsImpl` | Holds common DLMS settings: system title, challenge length, response timeout, security suite, referencing method, HDLC information length, selective access validation flag. |
| `TcpSettings` | Exposes TCP endpoint information: `inetAddress()`, `port()`, `tranportProtocol()`. |
| `TcpLayer` | Manages a single `java.net.Socket`, buffered streams, open/close, and `setSoTimeout`. |
| `WrapperLayer` | Wraps APDUs with wrapper headers, sends them, and runs a reader thread to decode incoming frames. |
| `HdlcLayer` | Implements HDLC framing and parameter negotiation when HDLC is chosen. |
| `DlmsConnection` / `DlmsLnConnection` | Implements DLMS request/response flows, block transfer, and association semantics. |

**Section sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [HdlcLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [DlmsLnConnection.java:1-220](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L220)

## Architecture Overview
The TCP client path in jDLMS follows a layered design:

1. Application code constructs a `TcpConnectionBuilder` and configures it.
2. `build()` creates a `TcpSettingsImpl`, then chooses a session layer:
   - Wrapper session with `TcpLayer` for standard TCP DLMS.
   - HDLC session over TCP when explicitly requested.
3. `buildConnection()` instantiates a `DlmsLnConnection` or `DlmsSnConnection`, then calls `connect()`.
4. The session layer opens the transport, starts the reader thread (wrapper), and begins exchanging DLMS PDUs.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "TcpConnectionBuilder"
    participant Settings as "TcpSettingsImpl"
    participant Session as "SessionLayer"
    participant Transport as "TransportLayer"
    participant Tcp as "TcpLayer"
    participant Dlms as "DlmsConnection"

    App->>Builder: configure host, port, options
    App->>Builder: build()
    Builder->>Settings: create TcpSettingsImpl
    Builder->>Session: buildSessionLayer(settings)
    alt Wrapper over TCP
        Session-->>Transport: new TcpLayer(settings)
        Session-->>Session: new WrapperLayer(settings, tcp)
    else HDLC over TCP
        Session-->>Session: new HdlcLayer(settings)
    end
    Builder->>Dlms: buildConnection(settings, sessionLayer)
    Dlms->>Session: startListening()
    Session->>Transport: open()
    Transport->>Tcp: createSocket(address, port)
    Dlms-->>App: connected DlmsConnection
```

**Diagram sources**
- [TcpConnectionBuilder.java:83-126](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L83-L126)
- [ConnectionBuilder.java:335-372](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L335-L372)
- [WrapperLayer.java:61-77](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L61-L77)
- [TcpLayer.java:57-89](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L89)

**Section sources**
- [TcpConnectionBuilder.java:83-126](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L83-L126)
- [ConnectionBuilder.java:335-372](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L335-L372)
- [WrapperLayer.java:61-77](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L61-L77)
- [TcpLayer.java:57-89](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L89)

## Detailed Component Analysis

### TcpConnectionBuilder: Fluent API
`TcpConnectionBuilder` extends `ConnectionBuilder<TcpConnectionBuilder>` and adds:

- Host address: constructor accepts `InetAddress` or a hostname string, which resolves via `InetAddress.getByName`.
- Port: configured through `setPort`.
- Session layer selection:
  - `useWrapper()`: default wrapper session.
  - `useHdlc()`: HDLC session over TCP.
- Transport protocol selection:
  - `InetTransportProtocol.TCP`: uses `TcpLayer`.
  - `InetTransportProtocol.UDP`: uses `UdpLayer`.
  - Default is TCP.
- `build()` returns a connected `DlmsConnection`.

Important defaults:

- Default port is the DLMS well-known port.
- Default session layer is wrapper.
- Default transport protocol is TCP.

Configuration methods available through this builder include:

- `setInetAddress(InetAddress)`
- `setPort(int)`
- `useHdlc()`
- `useWrapper()`
- `setTranportProtocol(InetTransportProtocol)`

Common DLMS configuration inherited from `ConnectionBuilder` includes:

- Security suite configuration.
- Client ID and logical device ID.
- Response timeout.
- System title.
- HDLC maximum information length.
- Selective access validation toggle.
- Raw message listener.

There are no dedicated methods for connect-timeout, per-operation read/write timeouts, TLS/SSL enablement, or explicit TCP send/receive buffer size control in `TcpConnectionBuilder`.

**Section sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)

### TcpSettings: Configuration Contract
`TcpSettings` extends `Settings` and exposes:

- `inetAddress()`: remote meter Internet address.
- `port()`: remote DLMS port.
- `tranportProtocol()`: whether TCP or UDP is used.

The concrete implementation is `TcpConnectionBuilder.TcpSettingsImpl`, which also implements `HdlcTcpSettings` when HDLC addressing is relevant. It composes an `HdlcAddressPair` from the client ID and logical/physical device IDs.

Combined with `Settings`, the effective configuration surface includes:

| Parameter | Source | Meaning |
|---|---|---|
| Remote address | `TcpSettings.inetAddress()` | Target host resolved from `InetAddress` or hostname. |
| Remote port | `TcpSettings.port()` | TCP or UDP destination port. |
| Transport protocol | `TcpSettings.tranportProtocol()` | TCP or UDP. |
| Response timeout | `Settings.responseTimeout()` | Milliseconds waiting for a DLMS response. |
| Security suite | `Settings.securitySuite()` | Authentication and encryption configuration. |
| Client ID | `Settings.clientId()` | DLMS client identifier. |
| Logical device ID | `Settings.logicalDeviceId()` | Addressed logical device. |
| Physical device ID | `Settings.physicalDeviceId()` | Used with HDLC addressing. |
| HDLC max information length | `Settings.hdlcMaxInformationLength()` | Maximum HDLC payload size. |
| Selective access validation disabled | `Settings.selectiveAccessValidationDisabled()` | Controls local validation behavior. |
| System title | `Settings.systemTitle()` | Manufacturer and device identification bytes. |
| Challenge length | `Settings.challengeLength()` | Length used during authentication challenge exchange. |
| Referencing method | `Settings.referencingMethod()` | Long name vs short name addressing. |
| Raw message listener | `Settings.rawMessageListener()` | Optional callback for raw frame logging. |

Note: There are no `connectTimeout`, `readTimeout`, `writeTimeout`, TLS/SSL, or TCP buffer size fields in `TcpSettings`.

**Section sources**
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)
- [TcpConnectionBuilder.java:128-175](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L128-L175)

### Connection Establishment Flow
The connection flow is:

1. User configures `TcpConnectionBuilder`.
2. `build()` creates `TcpSettingsImpl`.
3. `buildSessionLayer()` chooses:
   - `HdlcLayer` for HDLC.
   - `WrapperLayer` with `TcpLayer` for wrapper over TCP.
4. `buildConnection()` constructs a `DlmsLnConnection` or `DlmsSnConnection` and calls `connect()`.
5. The session layer opens the transport and starts listening.
6. For wrapper over TCP, `WrapperLayer.startListening()` opens the socket and starts a background reader thread.
7. The connection becomes usable once `build()` returns.

```mermaid
flowchart TD
    Start(["Build Called"]) --> CreateSettings["Create TcpSettingsImpl"]
    CreateSettings --> ChooseSession{"Session Type?"}
    ChooseSession -->|Wrapper| BuildWrapper["Build WrapperLayer with TcpLayer"]
    ChooseSession -->|HDLC| BuildHdlc["Build HdlcLayer"]
    BuildWrapper --> BuildConnection["Build DlmsLnConnection or DlmsSnConnection"]
    BuildHdlc --> BuildConnection
    BuildConnection --> Connect["connection.connect()"]
    Connect --> OpenTransport["TransportLayer.open()"]
    OpenTransport --> Ready(["Connected DlmsConnection"])
```

**Diagram sources**
- [TcpConnectionBuilder.java:83-126](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L83-L126)
- [ConnectionBuilder.java:335-372](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L335-L372)
- [WrapperLayer.java:61-77](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L61-L77)
- [TcpLayer.java:57-89](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L89)

**Section sources**
- [TcpConnectionBuilder.java:83-126](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L83-L126)
- [ConnectionBuilder.java:335-372](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L335-L372)
- [WrapperLayer.java:61-77](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L61-L77)
- [TcpLayer.java:57-89](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L89)

### DLMS Handshake and Protocol Behavior
The repository’s DLMS client logic resides in `DlmsConnection` and its subclasses. Key observations:

- `DlmsConnection` holds the negotiated features, frame counter, invoke ID, and response queue.
- `ResponseQueue` is initialized with `settings.responseTimeout()`, so DLMS-level request-response timing is controlled by the response timeout.
- `DlmsLnConnection` handles GET operations, block transfers, and error handling for oversized requests.
- The association handshake involves lower-layer ACSE/APDU structures imported from internal ASN.1 types, but there is no explicit SSL/TLS negotiation in the TCP transport layer.

Important implications:

- DLMS response timeout is configurable through `ConnectionBuilder.setResponseTimeout(...)`.
- There is no separate connect timeout, per-operation read timeout, or write timeout API in the current builder.
- There is no TLS/SSL option in `TcpConnectionBuilder`, `TcpSettings`, or `TcpLayer`.

**Section sources**
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [DlmsLnConnection.java:1-220](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L220)
- [ConnectionBuilder.java:201-334](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L201-L334)

### Error Handling for Network Failures
Network and transport errors are handled at multiple layers:

- `TcpLayer.open()`:
  - Throws `IOException` if socket creation fails.
  - If stream wrapping fails, it closes the partially created socket and rethrows.
  - `isClosed()` tracks whether the connection has been closed.
- `WrapperLayer.ConnectionReader`:
  - Catches `EOFException` and converts it into a connection interruption event indicating that the remote host closed the socket.
  - Catches `IOException` and forwards it as a connection interruption.
  - Calls `unsaveClose()` to ensure cleanup.
- `ConnectionBuilder.buildConnection()`:
  - Wraps `connection.connect()` in try/catch.
  - On failure, attempts to close the connection before rethrowing the original exception.

```mermaid
flowchart TD
    Open["open()"] --> Socket["createSocket(address, port)"]
    Socket --> Streams["Wrap input/output streams"]
    Streams --> Success["closed = false"]
    Socket --> Error1["IOException"]
    Streams --> Error2["IOException"]
    Error1 --> CloseSock["unsaveClose(socket)"]
    Error2 --> CloseStream["unsaveClose(os)"]
    Reader["Background reader"] --> ReadLoop["Decode WrapperPdu"]
    ReadLoop --> Eof{"EOF?"}
    Eof -->|Yes| NotifyEof["Notify connectionInterrupted(EOF)"]
    Eof -->|No| Dispatch["Dispatch dataReceived()"]
    ReadLoop --> IoErr{"IOException?"}
    IoErr -->|Yes| NotifyIo["Notify connectionInterrupted(IOError)"]
```

**Diagram sources**
- [TcpLayer.java:57-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L116)
- [WrapperLayer.java:92-140](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L92-L140)
- [ConnectionBuilder.java:335-372](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L335-L372)

**Section sources**
- [TcpLayer.java:57-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L116)
- [WrapperLayer.java:92-140](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L92-L140)
- [ConnectionBuilder.java:335-372](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L335-L372)

### Practical Examples

#### Basic TCP Client Setup
The example client demonstrates:

- Resolving a loopback address.
- Creating a `SecuritySuite` with password authentication and no encryption mechanism.
- Building a `TcpConnectionBuilder` with a custom port.
- Registering a `RawMessageListener`.
- Using try-with-resources to automatically close the connection.

Reference paths:

- [SampleClient.java:23-72](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L23-L72)

#### Resource Cleanup Patterns
Recommended cleanup patterns based on the repository:

- Use try-with-resources on `DlmsConnection` so `close()` is invoked automatically.
- In console applications, register a shutdown hook to close active action processors.
- Ensure that exceptions during connection do not leak resources because `buildConnection()` attempts to close the connection on failed `connect()`.

Reference paths:

- [SampleClient.java:49-72](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L49-L72)
- [ConsoleClient.java:17-59](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClient.java#L17-L59)
- [ConnectionBuilder.java:335-372](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L335-L372)

#### SSL/TLS Configuration
Current state:

- `TcpConnectionBuilder`, `TcpSettings`, and `TcpLayer` do not expose any TLS/SSL configuration.
- `TcpLayer` uses `SocketFactory.getDefault().createSocket(...)` without overriding the socket factory.
- Therefore, TLS is not enabled through the documented TCP builder API.

If TLS is required, application code would need to provide a custom `SocketFactory` or extend the transport layer. This is outside the current builder API.

**Section sources**
- [SampleClient.java:23-72](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L23-L72)
- [TcpLayer.java:57-89](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L89)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)

#### Connection Pooling Strategies
Current state:

- `TcpLayer` maintains one `Socket` per instance.
- `WrapperLayer` owns one `TransportLayer` and one executor service.
- `DlmsConnection` instances are intended to be used directly and closed when finished.
- No built-in connection pool manager exists in `TcpConnectionBuilder` or related classes.

Recommended strategy:

- Manage a small pool of `DlmsConnection` instances at the application level.
- Reuse connections for multiple requests within a session.
- Return connections to the pool after use and close idle connections.
- Track health using `TcpLayer.isClosed()` indirectly through connection state and handle failures by replacing broken pooled connections.

[No sources needed since this section provides general guidance]

### Timeout Values
Available timeout configuration:

| Timeout | Availability | Notes |
|---|---|---|
| DLMS response timeout | Available via `ConnectionBuilder.setResponseTimeout(...)` | Used by the response queue for DLMS request-response waits. |
| TCP read timeout | Indirectly available via `TransportLayer.setTimeout(...)` | Applied after the socket is opened. Not exposed through `TcpConnectionBuilder`. |
| TCP connect timeout | Not exposed | `TcpLayer` uses default JDK connect behavior. |
| TCP write timeout | Not exposed | No write-specific timeout API is present. |
| SSL/TLS handshake timeout | Not applicable | TLS is not supported by the TCP builder API. |

**Section sources**
- [ConnectionBuilder.java:201-254](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L201-L254)
- [DlmsConnection.java:69-90](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L69-L90)
- [TcpLayer.java:37-43](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L37-L43)

### Buffer Sizes
Current state:

- `TcpLayer` wraps streams in `BufferedInputStream` and `BufferedOutputStream` using default JDK buffer sizes.
- `DlmsConnection` allocates a fixed-size internal buffer sized to `maxSendPduSize`, initially `0xffff`.
- No public API controls TCP socket send/receive buffer sizes.
- HDLC maximum information length can be configured through `setHdlcMaxInformationLength(...)`.

**Section sources**
- [TcpLayer.java:57-89](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L89)
- [DlmsConnection.java:69-90](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L69-L90)
- [ConnectionBuilder.java:134-149](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L134-L149)

## Dependency Analysis
The TCP client dependencies form a clear chain:

- `TcpConnectionBuilder` depends on `ConnectionBuilder` for shared settings and connection construction.
- `TcpConnectionBuilder` creates `TcpSettingsImpl`, which implements `TcpSettings` and optionally `HdlcTcpSettings`.
- Session layers depend on transport layers:
  - `WrapperLayer` depends on `TransportLayer`.
  - `HdlcLayer` depends on HDLC framing and HDLC connection abstraction.
- `TcpLayer` depends on `java.net.Socket` and `javax.net.SocketFactory`.
- `DlmsConnection` depends on `SessionLayer` and `Settings`.

```mermaid
classDiagram
    class TcpConnectionBuilder {
        +setInetAddress(inetAddress)
        +setPort(port)
        +useHdlc()
        +useWrapper()
        +setTranportProtocol(protocol)
        +build()
    }

    class ConnectionBuilder {
        +setResponseTimeout(ms)
        +setSecuritySuite(suite)
        +setClientId(id)
        +setLogicalDeviceId(id)
        +build()
        #buildConnection(settings, sessionLayer)
    }

    class TcpSettings {
        +inetAddress()
        +port()
        +tranportProtocol()
    }

    class Settings {
        +responseTimeout()
        +securitySuite()
        +clientId()
        +logicalDeviceId()
    }

    class WrapperLayer {
        +startListening(listener)
        +send(data)
        +close()
    }

    class HdlcLayer {
        +startListening(listener)
        +send(data)
        +close()
    }

    class TcpLayer {
        +open()
        +setTimeout(timeout)
        +getInputStream()
        +getOutpuStream()
        +isClosed()
        +close()
    }

    class DlmsConnection {
        +get(params)
        +close()
    }

    TcpConnectionBuilder --|> ConnectionBuilder
    TcpConnectionBuilder --> TcpSettings
    TcpSettings --|> Settings
    WrapperLayer --> TcpLayer
    DlmsConnection --> WrapperLayer
    DlmsConnection --> HdlcLayer
```

**Diagram sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [HdlcLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L200)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)

**Section sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [HdlcLayer.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)

## Performance Considerations
- Use a single `DlmsConnection` for multiple requests within a session to avoid repeated TCP handshakes and DLMS association overhead.
- Avoid enabling `RawMessageListener` in production unless debugging, because raw message capture adds computation overhead.
- Tune `setResponseTimeout` according to network latency and meter response characteristics.
- Prefer keeping connections alive rather than creating a new connection per request.
- If large attribute lists are retrieved, consider splitting requests to avoid oversized PDUs, as the code already falls back or throws when a GET PDU exceeds the negotiated maximum send size.

**Section sources**
- [ConnectionBuilder.java:277-307](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L277-L307)
- [DlmsLnConnection.java:54-116](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L54-L116)

## Troubleshooting Guide

### Firewall Restrictions
Symptoms:

- Connection hangs or fails during socket creation.
- `IOException` during `TcpLayer.open()`.

Likely causes:

- Outbound firewall blocking the configured port.
- Inbound firewall on the meter side not allowing the client.
- Wrong port number.

Solutions:

- Verify the remote port configured in `TcpConnectionBuilder.setPort(...)`.
- Confirm that outbound traffic to that port is allowed.
- Check meter-side firewall rules.
- Test connectivity using external tools before enabling DLMS.

**Section sources**
- [TcpLayer.java:57-89](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L89)

### DNS Resolution Failures
Symptoms:

- Failure during builder construction when passing a hostname.
- `UnknownHostException` from hostname resolution.

Likely causes:

- Invalid hostname.
- Unresolvable DNS name.
- Missing DNS configuration.

Solutions:

- Resolve the hostname externally first.
- Pass a resolved `InetAddress` instead of a hostname.
- Validate DNS configuration on the client machine.

**Section sources**
- [TcpConnectionBuilder.java:45-56](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L45-L56)

### Connection Timeouts
Symptoms:

- DLMS requests time out.
- Responses are not received within expected time.

Likely causes:

- Meter is slow or overloaded.
- Network latency is high.
- Response timeout is too low.

Solutions:

- Increase `ConnectionBuilder.setResponseTimeout(...)`.
- Reduce request complexity.
- Monitor meter performance.
- Use a persistent connection instead of reconnecting frequently.

**Section sources**
- [ConnectionBuilder.java:232-254](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L232-L254)
- [DlmsConnection.java:69-90](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L69-L90)

### Unexpected Connection Interruption
Symptoms:

- Application receives a connection interruption event.
- Background reader detects EOF or IO errors.

Likely causes:

- Remote meter closed the socket.
- Network drop.
- Intermediate proxy or firewall terminated the connection.

Solutions:

- Detect interruption events from the session layer.
- Recreate the connection.
- Retry with backoff if appropriate.
- Log raw messages only during diagnostics due to overhead.

**Section sources**
- [WrapperLayer.java:92-140](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L92-L140)
- [ConnectionBuilder.java:335-372](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L335-L372)

### Missing SSL/TLS Support
Symptoms:

- Need for encrypted TCP transport.
- No TLS configuration options available.

Explanation:

- `TcpConnectionBuilder` does not expose TLS settings.
- `TcpLayer` uses the default `SocketFactory`.
- TLS must be provided by extending or replacing the transport layer or supplying a custom socket factory.

Recommendation:

- Do not assume TLS is enabled by default.
- Implement a custom transport or socket factory if TLS is required.

**Section sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [TcpLayer.java:57-89](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L57-L89)

## Conclusion
jDLMS provides a clean, layered TCP client for DLMS/COSEM:

- `TcpConnectionBuilder` is the main entry point for configuring host, port, session layer, and transport protocol.
- `TcpSettings` exposes the TCP endpoint contract used by the session and transport layers.
- The actual TCP socket is managed by `TcpLayer`, while `WrapperLayer` or `HdlcLayer` provides the DLMS session semantics.
- DLMS response timeout is configurable, but connect timeout, per-operation read/write timeouts, TLS, and TCP buffer sizes are not exposed through the builder API.
- Resource cleanup should use try-with-resources on `DlmsConnection`, and applications should manage connection reuse at the application level.
- Common issues such as firewall restrictions, DNS failures, and timeouts have straightforward diagnostics tied to the socket and response timeout layers.