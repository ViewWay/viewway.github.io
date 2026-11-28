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

# TCP Transport

<cite>
**Referenced Files in This Document**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [Constants.java](file://src/main/java/org/openmuc/jdlms/internal/Constants.java)
- [UdpLayerTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java)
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
This document explains the TCP transport layer in jDLMS, focusing on how TCP connections are built, configured, opened, closed, and observed at the DLMS protocol level. It documents `TcpConnectionBuilder`, `TcpSettings`, and `TcpLayer`, and connects them to connection lifecycle methods such as connect and disconnect. It also provides guidance for IPv4/IPv6 usage, firewall/NAT considerations, proxy limitations, reconnection strategies, troubleshooting, and performance tuning.

## Project Structure
The TCP transport is implemented across a small set of focused classes:

```mermaid
graph TB
  A["TcpConnectionBuilder<br/>Configures address, port,<br/>session layer, transport protocol"] --> B["TcpLayer<br/>TCP socket I/O"]
  A --> C["Session Layer<br/>Wrapper or HDLC over IP"]
  C --> D["Transport Layer<br/>TcpLayer or UdpLayer"]
  E["ConnectionBuilder<br/>Common settings,<br/>build() flow"] --> F["DlmsConnection<br/>connect(), disconnect(), close()"]
  G["TcpSettings<br/>inetAddress(), port(),<br/>tranportProtocol()"] --> A
  H["Constants.DEFAULT_DLMS_PORT = 4059"] --> A
```

**Diagram sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [Constants.java:22-25](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L22-L25)

**Section sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [Constants.java:22-25](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L22-L25)

## Core Components
- `TcpConnectionBuilder`: Configures remote address, port, session-layer mode (wrapper or HDLC), and underlying transport protocol (TCP or UDP). It builds a `DlmsConnection` through a shared base builder workflow.
- `TcpSettings`: Exposes network configuration: target `InetAddress`, destination port, and selected transport protocol.
- `TcpLayer`: Implements `TransportLayer` for TCP, wrapping a Java `Socket` with buffered streams and applying per-read timeouts.
- `ConnectionBuilder`: Common configuration for all transports, including response timeout, client ID, logical device ID, security suite, and more. It constructs the concrete DLMS connection and calls its connect method.
- `DlmsConnection`: Abstract DLMS connection class exposing public connect/disconnect/close semantics and managing association, authentication, and data exchange.

**Section sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)

## Architecture Overview
The TCP transport integrates into the DLMS stack as follows:

```mermaid
classDiagram
  class TcpConnectionBuilder {
    +setInetAddress(address)
    +setPort(port)
    +useWrapper()
    +useHdlc()
    +build()
  }

  class TcpSettings {
    +inetAddress()
    +port()
    +tranportProtocol()
  }

  class TcpLayer {
    -socket
    -os
    -is
    +open()
    +close()
    +setTimeout(timeout)
    +getInputStream()
    +getOutputStream()
    +isClosed()
  }

  class ConnectionBuilder {
    +setResponseTimeout(ms)
    +build()
    #buildConnection(settings, sessionLayer)
  }

  class DlmsConnection {
    +connect()
    +disconnect()
    +close()
  }

  TcpConnectionBuilder --> TcpSettings : "creates"
  TcpConnectionBuilder --> ConnectionBuilder : "extends"
  TcpConnectionBuilder --> TcpLayer : "selects"
  ConnectionBuilder --> DlmsConnection : "builds and connects"
```

**Diagram sources**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)

## Detailed Component Analysis

### TcpConnectionBuilder Configuration
- Host and address:
  - Accepts an `InetAddress` or a string host name. The string constructor resolves the host via standard DNS resolution.
  - Any valid IPv4 or IPv6 `InetAddress` can be used because the underlying `SocketFactory` handles both families.
- Port:
  - Defaults to the constant `DEFAULT_DLMS_PORT`.
  - Can be overridden via `setPort(int)`.
- Session layer:
  - Default is wrapper header mode over IP (`useWrapper()`).
  - Alternative is HDLC over IP (`useHdlc()`), which composes `HdlcLayer` over the chosen transport.
- Transport protocol:
  - Default is TCP.
  - UDP is selectable through the internal transport protocol selection path; it is not exposed as a direct builder API in this file but is represented by `InetTransportProtocol`.
- Builder defaults:
  - Client ID defaults to 16.
  - Logical device ID defaults to 1.
  - Session layer defaults to wrapper.
  - Transport protocol defaults to TCP.

Configuration entry points include:
- `setInetAddress(InetAddress)`
- Constructor accepting a host string
- `setPort(int)`
- `useWrapper()`
- `useHdlc()`
- Internal `setTranportProtocol(...)`

**Section sources**
- [TcpConnectionBuilder.java:29-118](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L29-L118)
- [Constants.java:22-25](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L22-L25)

### TcpSettings Properties
`TcpSettings` exposes:
- `inetAddress()`: Target server address (IPv4 or IPv6).
- `port()`: Destination port.
- `tranportProtocol()`: Selected transport protocol type.

`HdlcTcpSettings` extends `TcpSettings` and `HdlcSettings` to support HDLC over IP scenarios.

These properties influence:
- Which socket endpoint is created during `TcpLayer.open()`.
- Whether UDP or TCP is used by the wrapper layer when constructing the transport layer.

**Section sources**
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)

### TcpLayer Implementation
Responsibilities:
- Create a `Socket` using the default `SocketFactory` against `settings.inetAddress()` and `settings.port()`.
- Wrap input/output streams with buffering.
- Provide `setTimeout(int)` to configure socket read timeout.
- Track open/closed state.

Key behaviors:
- `open()`:
  - Creates the socket and wraps streams.
  - Throws `IOException` if the socket cannot be created or streams cannot be wrapped.
  - Sets `closed` to false upon success.
- `close()`:
  - Closes output stream, input stream, and marks the layer closed.
- `setTimeout(int)`:
  - Applies the timeout to the underlying socket read operation.
- `isClosed()`:
  - Returns whether the layer is closed.

Buffering:
- Uses `BufferedOutputStream` and `BufferedInputStream` around the socket streams. There is no public API to tune buffer sizes in `TcpLayer`; buffers are JVM-managed.

Error handling:
- If stream initialization fails after socket creation, the implementation attempts safe cleanup via a helper that closes already-opened resources.

**Section sources**
- [TcpLayer.java:21-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L21-L116)

### Connection Lifecycle
The lifecycle spans builder, session layer, transport layer, and DLMS connection:

```mermaid
sequenceDiagram
  participant App as "Application"
  participant Builder as "TcpConnectionBuilder"
  participant Base as "ConnectionBuilder"
  participant Session as "SessionLayer"
  participant Transport as "TcpLayer"
  participant Conn as "DlmsConnection"

  App->>Builder: Configure host, port, session, protocol
  App->>Builder: build()
  Builder->>Base: buildConnection(settings, sessionLayer)
  Base->>Conn: new connection instance
  Base->>Conn: connect()
  Conn->>Session: associate / negotiate
  Session->>Transport: open()
  Transport->>Transport: create Socket, wrap streams
  Transport-->>Session: ready
  Session-->>Conn: ready
  Conn-->>App: connected
  App->>Conn: use connection (read/write)
  App->>Conn: disconnect()
  Conn->>Session: release / close
  Session->>Transport: close()
  Transport->>Transport: close streams
```

Important notes:
- `ConnectionBuilder.buildConnection` invokes `connection.connect()` and ensures `close()` is called if construction throws.
- `DlmsConnection.disconnect()` performs a graceful disconnect sequence and then delegates to `close()`.
- `DlmsConnection.close()` closes the session layer, which in turn closes the transport layer.

Reconnection:
- The library does not implement automatic reconnection. Applications should handle failures by catching exceptions from DLMS operations and retrying by building a new connection.

**Diagram sources**
- [ConnectionBuilder.java:343-403](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L343-L403)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)
- [TcpLayer.java:49-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L49-L116)

**Section sources**
- [ConnectionBuilder.java:343-403](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L343-L403)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)

### IPv4 and IPv6 Support
- Address family support is delegated to `java.net.SocketFactory.getDefault().createSocket(...)`.
- Passing an IPv4 or IPv6 `InetAddress` allows the corresponding address family to be used.
- When constructing from a hostname string, DNS resolution determines the address family.

No explicit IPv4/IPv6 toggles exist in the TCP transport APIs.

**Section sources**
- [TcpLayer.java:56-70](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L56-L70)
- [TcpConnectionBuilder.java:47-66](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L47-L66)

### Connection Timeouts and Buffer Sizing
- Response timeout:
  - Configured via `ConnectionBuilder.setResponseTimeout(int)`.
  - Used by the DLMS connection layer to wait for responses.
- Socket read timeout:
  - Applied through `TcpLayer.setTimeout(int)`, which sets the socket’s SO_TIMEOUT.
- Buffer sizing:
  - `TcpLayer` uses default JDK buffered streams. No public API exists to adjust buffer sizes.

There is no dedicated TCP connect timeout option in these classes.

**Section sources**
- [ConnectionBuilder.java:247-263](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L247-L263)
- [TcpLayer.java:41-47](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L41-L47)

### Network Security Considerations
Firewall and NAT:
- Ensure outbound TCP ports are allowed from the client to the meter’s IP/port.
- Ensure inbound traffic is permitted if the meter initiates sessions.
- For NAT environments, verify that the meter listens on an accessible port and that any intermediate NAT gateway maintains long-lived TCP sessions.

Proxy support:
- The TCP transport uses the default `SocketFactory` and does not expose proxy configuration.
- To route through a proxy, use a custom `SocketFactory` or run the application behind a transparent proxy; this requires customization outside the provided TCP transport.

Authentication and encryption:
- Authentication and encryption are handled by `SecuritySuite` and related layers, not by TCP itself.
- TCP transport only secures the socket connection; higher layers provide DLMS security features.

**Section sources**
- [TcpLayer.java:56-70](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L56-L70)
- [ConnectionBuilder.java:135-153](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L135-L153)

### Reconnection Strategies
- Automatic reconnection is not implemented.
- Recommended pattern:
  - Catch connection and response-timeout exceptions.
  - Build a new `TcpConnectionBuilder` and call `build()`.
  - Use exponential backoff and bounded retries for transient network errors.
  - On fatal errors (e.g., authentication failure), stop retrying after a limit.

**Section sources**
- [ConnectionBuilder.java:343-403](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L343-L403)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)

## Dependency Analysis
```mermaid
graph LR
  Constants["Constants.DEFAULT_DLMS_PORT"] --> TcpBuilder["TcpConnectionBuilder"]
  TcpSettings["TcpSettings"] --> TcpBuilder
  TcpBuilder --> Session["SessionLayer"]
  Session --> Transport["TransportLayer"]
  Transport --> TcpLayer["TcpLayer"]
  ConnectionBuilder["ConnectionBuilder"] --> DlmsConn["DlmsConnection"]
  TcpBuilder --> DlmsConn
```

**Diagram sources**
- [Constants.java:22-25](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L22-L25)
- [TcpConnectionBuilder.java:29-118](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L29-L118)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [TcpLayer.java:21-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L21-L116)
- [ConnectionBuilder.java:343-403](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L343-L403)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)

**Section sources**
- [TcpConnectionBuilder.java:29-118](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L29-L118)
- [TcpLayer.java:21-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L21-L116)
- [ConnectionBuilder.java:343-403](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L343-L403)

## Performance Considerations
- Throughput:
  - TCP provides reliable, ordered delivery suitable for high-throughput DLMS communication.
  - Avoid excessive reconnections; reuse connections where possible.
- Latency:
  - Tune `responseTimeout` to match expected server latency.
  - Socket read timeout affects blocking reads; misconfiguration can cause delays or premature timeouts.
- Buffers:
  - Buffered streams are used internally without tunable sizes. For extreme throughput, consider profiling JVM-level buffering and GC behavior.
- CPU overhead:
  - Enabling raw message listeners adds computation overhead; disable in production unless required for diagnostics.

When to choose TCP:
- Prefer TCP for most LAN/WAN DLMS communications requiring reliability and ordering.
- UDP is available in the codebase via the transport protocol selection, but TCP is the default and recommended baseline.

**Section sources**
- [ConnectionBuilder.java:247-263](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L247-L263)
- [TcpLayer.java:41-70](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L41-L70)

## Troubleshooting Guide

Common issues and remedies:

- Connection timeout during connect():
  - Causes: wrong host/port, firewall drop, unreachable network, DNS resolution failure.
  - Actions: verify address family (IPv4/IPv6), check DNS, confirm port reachability, inspect firewall rules.
  - Relevant code paths: socket creation and stream wrapping in `TcpLayer.open()`.

- Port binding/listening errors:
  - For clients, this usually indicates inability to connect to the remote port rather than local binding.
  - Validate that the server is listening and reachable.

- Network reachability problems:
  - Check routing, NAT translation, and intermediate proxies.
  - Remember there is no built-in proxy configuration in TCP transport.

- Response timeouts:
  - Increase `responseTimeout` if the server is slow.
  - Inspect server-side processing and DLMS association/authentication steps.

- Unexpected disconnects:
  - Handle `IOException` and `ResponseTimeoutException` gracefully.
  - Implement application-level retry with backoff and reconnect.

- Stream or socket resource leaks:
  - Always close connections via `disconnect()` followed by `close()`, or ensure exception-safe cleanup.
  - The base builder ensures `close()` is attempted when construction fails.

**Section sources**
- [TcpLayer.java:49-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L49-L116)
- [ConnectionBuilder.java:343-403](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L343-L403)
- [DlmsConnection.java:406-463](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L406-L463)

## Conclusion
jDLMS implements TCP transport through a clear separation of concerns: `TcpConnectionBuilder` configures the connection, `TcpSettings` exposes network parameters, and `TcpLayer` manages the underlying socket. The common builder and DLMS connection layers coordinate association, authentication, and request/response flows. TCP is appropriate for most DLMS deployments due to reliability and simplicity. Applications should manage reconnection, tune timeouts carefully, and account for firewall/NAT constraints. Built-in buffer sizes are not configurable; performance tuning focuses on connection reuse, timeout settings, and avoiding unnecessary logging overhead.