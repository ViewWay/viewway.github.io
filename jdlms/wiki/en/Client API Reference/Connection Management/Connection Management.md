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

# Connection Management

<cite>
**Referenced Files in This Document**   
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [ResponseTimeoutException.java](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java)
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
This document explains jDLMS client connection management with a focus on the `DlmsConnection` interface, the builder pattern for TCP and serial transports, connection lifecycle, state transitions, security negotiation, error handling, and resource management best practices. It is written for both newcomers and experienced users who need to configure, create, use, and close DLMS/Cosem connections reliably.

## Project Structure
The connection-related code lives under `org.openmuc.jdlms`:
- `DlmsConnection` is the abstract connection API.
- `DlmsLnConnection` and `DlmsSnConnection` are concrete implementations for long-name and short-name addressing.
- `ConnectionBuilder`, `TcpConnectionBuilder`, and `SerialConnectionBuilder` implement the builder pattern to construct connections.
- `SecuritySuite` configures authentication and encryption mechanisms.
- Transport/session layers are constructed by builders and used internally by the connection.

```mermaid
graph TB
  Client["Client Application"] --> Builder["ConnectionBuilder<br/>TcpConnectionBuilder<br/>SerialConnectionBuilder"]
  Builder --> Impl["DlmsLnConnection / DlmsSnConnection"]
  Impl --> Session["SessionLayer (HDLC or Wrapper)"]
  Session --> Transport["TransportLayer (TCP or UDP)"]
```

**Diagram sources**
- [ConnectionBuilder.java:332-370](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L332-L370)
- [TcpConnectionBuilder.java:111-170](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L111-L170)
- [SerialConnectionBuilder.java:176-201](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L176-L201)
- [DlmsConnection.java:486-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L486-L520)

**Section sources**
- [ConnectionBuilder.java:44-120](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L44-L120)
- [TcpConnectionBuilder.java:46-110](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L46-L110)
- [SerialConnectionBuilder.java:37-80](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L80)

## Core Components
- `DlmsConnection`: Abstract client connection providing DLMS operations, lifecycle methods, and key rotation APIs.
- `DlmsLnConnection`: Long-name addressing implementation.
- `DlmsSnConnection`: Short-name addressing implementation with optional SN mapping.
- `ConnectionBuilder`: Base builder holding common settings such as client ID, logical device ID, security suite, response timeout, HDLC parameters, and message listeners.
- `TcpConnectionBuilder`: TCP/UDP transport configuration and wrapper/HDLC session layer selection.
- `SerialConnectionBuilder`: Serial port configuration with optional IEC 62056-21 handshake.

**Section sources**
- [DlmsConnection.java:107-140](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L107-L140)
- [DlmsLnConnection.java:101-130](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L101-L130)
- [DlmsSnConnection.java:79-120](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L79-L120)
- [ConnectionBuilder.java:44-120](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L44-L120)
- [TcpConnectionBuilder.java:46-110](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L46-L110)
- [SerialConnectionBuilder.java:37-80](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L80)

## Architecture Overview
The connection lifecycle consists of:
- Building via a builder that selects transport and session layers.
- Establishing an association through ACSE and COSEM negotiate phases.
- Performing data access operations (GET/SET/ACTION).
- Graceful disconnect and final cleanup.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "ConnectionBuilder"
    participant Conn as "DlmsConnection"
    participant Sess as "SessionLayer"
    participant Trans as "TransportLayer"

    App->>Builder: Configure and build()
    Builder->>Conn: new Ln/Sn + connect()
    Conn->>Sess: startListening(listener)
    Conn->>Trans: send AARQ
    Trans-->>Sess: incoming APDU
    Sess-->>Conn: deliver AARE
    Conn-->>App: connected
    App->>Conn: get/set/action calls
    App->>Conn: disconnect()
    Conn->>Trans: send RLRQ
    Trans-->>Sess: release response
    Conn->>Sess: close()
```

**Diagram sources**
- [ConnectionBuilder.java:332-370](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L332-L370)
- [DlmsConnection.java:486-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L486-L520)
- [DlmsConnection.java:411-462](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L411-L462)

## Detailed Component Analysis

### DlmsConnection Lifecycle
`DlmsConnection` implements `AutoCloseable` and exposes the following lifecycle operations:
- `connect()`: Internal method invoked by builders after constructing the session layer. Starts listening, negotiates context, performs ACSE association, and applies security setup based on `SecuritySuite`.
- `disconnect()`: Sends a release request (`RLRQ`) and waits for a response with retries. On success, it closes underlying resources.
- `close()`: Closes the session layer and releases all associated resources.
- `isConnected()` and `isClosed()`: These are not present in the analyzed source; callers should rely on try/catch semantics around operations and ensure explicit `close()` usage. If your application requires these checks, wrap the connection in a thin facade that tracks state.

Important notes:
- `disconnect()` is synchronized and uses a retry loop when waiting for the server’s release response. If no response arrives within the configured timeout, it throws `ResponseTimeoutException`.
- `close()` simply delegates to `sessionLayer.close()`.
- During construction, if `connect()` fails, the builder attempts to call `close()` before rethrowing the original exception.

```mermaid
flowchart TD
  Start(["Build()"]) --> Connect["connect()"]
  Connect --> Listen["startListening()"]
  Listen --> Negotiate["ACSE + COSEM negotiation"]
  Negotiate --> Ready{"Negotiation OK?"}
  Ready -->|Yes| Connected["Connection ready"]
  Ready -->|No| Fail["Throw IOException"]
  Connected --> Ops["get/set/action"]
  Ops --> Disconnect["disconnect()"]
  Disconnect --> Release["Send RLRQ + wait"]
  Release --> Close["close()"]
  Fail --> Close
```

**Diagram sources**
- [ConnectionBuilder.java:332-370](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L332-L370)
- [DlmsConnection.java:411-462](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L411-L462)
- [DlmsConnection.java:486-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L486-L520)

**Section sources**
- [DlmsConnection.java:411-462](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L411-L462)
- [DlmsConnection.java:486-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L486-L520)

### Builder Pattern: Common Settings
`ConnectionBuilder` provides shared configuration options:
- Addressing and identity:
  - `setClientId(int)`
  - `setLogicalDeviceId(int)`
  - `setPhysicalDeviceAddress(int)`
  - `setReferencingMethod(ReferencingMethod)`
- Security and authentication:
  - `setSecuritySuite(SecuritySuite)`
  - `setChallengeLength(int)` with range validation [8, 64]
  - `setSystemTitle(String manufacturerId, long deviceId)`
- Runtime behavior:
  - `setResponseTimeout(int)` in milliseconds
  - `setHdlcMaxInformationLength(int)`
  - `setSelectiveAccessValidationDisabled(boolean)`
- Diagnostics:
  - `setRawMessageListener(RawMessageListener)`
- Short name support:
  - `setSnObjectMapping(Map<ObisCode, SnObjectInfo>)` automatically sets referencing method to short name.

Construction flow:
- `build()` is implemented by subclasses to assemble transport/session layers.
- The base class `buildConnection(Settings, SessionLayer)` creates either `DlmsLnConnection` or `DlmsSnConnection`, then calls `connect()` and ensures cleanup on failure.

```mermaid
classDiagram
  class ConnectionBuilder {
    +setClientId(id)
    +setLogicalDeviceId(id)
    +setPhysicalDeviceAddress(id)
    +setReferencingMethod(method)
    +setSecuritySuite(suite)
    +setChallengeLength(len)
    +setSystemTitle(mfr, id)
    +setResponseTimeout(ms)
    +setHdlcMaxInformationLength(bytes)
    +setSelectiveAccessValidationDisabled(flag)
    +setRawMessageListener(listener)
    +setSnObjectMapping(map)
    +build()
  }
  class TcpConnectionBuilder {
    +setInetAddress(addr)
    +setPort(port)
    +useHdlc()
    +useWrapper()
    +build()
  }
  class SerialConnectionBuilder {
    +setSerialPortName(name)
    +setIec21Address(address)
    +enableHandshake()
    +disableHandshake()
    +setBaudRate(bps)
    +setBaudRateChangeTime(ms)
    +build()
  }
  ConnectionBuilder <|-- TcpConnectionBuilder
  ConnectionBuilder <|-- SerialConnectionBuilder
```

**Diagram sources**
- [ConnectionBuilder.java:44-120](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L44-L120)
- [ConnectionBuilder.java:200-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L200-L472)
- [TcpConnectionBuilder.java:46-110](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L46-L110)
- [SerialConnectionBuilder.java:37-120](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L120)

**Section sources**
- [ConnectionBuilder.java:44-120](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L44-L120)
- [ConnectionBuilder.java:200-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L200-L472)

### TCP Connection Builder
`TcpConnectionBuilder` constructs a DLMS connection over TCP or UDP:
- Host/port configuration:
  - `setInetAddress(InetAddress)` or constructor overload accepting hostname string.
  - `setPort(int)`.
- Session layer selection:
  - `useHdlc()` chooses HDLC over IP.
  - `useWrapper()` chooses wrapper mode (default).
- Transport protocol:
  - `setTranportProtocol(InetTransportProtocol.TCP | UDP)`.

Under the hood:
- `build()` creates `TcpSettingsImpl`, builds the session layer (`HdlcLayer` or `WrapperLayer`), and delegates to `buildConnection(...)` which connects and returns the connection.

```mermaid
flowchart TD
  TStart["TcpConnectionBuilder.build()"] --> TSess["buildSessionLayer(settings)"]
  TSess --> Select{"Session Layer Type"}
  Select -->|HDLC| Hdlc["HdlcLayer"]
  Select -->|WRAPPER| Wrap["WrapperLayer(TcpLayer/UdpLayer)"]
  Hdlc --> TConn["buildConnection(...) -> connect()"]
  Wrap --> TConn
```

**Diagram sources**
- [TcpConnectionBuilder.java:111-170](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L111-L170)
- [ConnectionBuilder.java:332-370](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L332-L370)

**Section sources**
- [TcpConnectionBuilder.java:46-110](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L46-L110)
- [TcpConnectionBuilder.java:111-170](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L111-L170)

### Serial Connection Builder
`SerialConnectionBuilder` supports direct HDLC or IEC 62056-21 mode E handshake over a serial port:
- Port and speed:
  - `setSerialPortName(String)`
  - `setBaudRate(int)` disables handshake and sets fixed baud rate.
  - `setBaudRateChangeTime(long)` enables handshake and configures delay during speed change.
- Handshake control:
  - `setIec21Address(String)` enables handshake with optional address field (validated).
  - `enableHandshake()` / `disableHandshake()`.

Under the hood:
- `build()` creates `HdlcSettingsImpl`, builds `HdlcLayer`, and delegates to `buildConnection(...)`.

```mermaid
flowchart TD
  SStart["SerialConnectionBuilder.build()"] --> SHdlc["HdlcLayer(settings)"]
  SHdlc --> SConn["buildConnection(...) -> connect()"]
```

**Diagram sources**
- [SerialConnectionBuilder.java:176-201](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L176-L201)
- [ConnectionBuilder.java:332-370](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L332-L370)

**Section sources**
- [SerialConnectionBuilder.java:37-120](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L120)
- [SerialConnectionBuilder.java:176-201](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L176-L201)
- [SerialConnectionBuilder.java:180-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L180-L242)

### Security Suites and Negotiation
Security is configured via `SecuritySuite` and applied during `connect()`:
- Supported mechanisms include NONE, LOW, HLS2_MD5, HLS3_SHA1, HLS4_SHA256, HLS5_GMAC.
- Challenge-based flows generate a client challenge and select the appropriate processor for the negotiated mechanism.
- Keys can be updated at runtime using `changeClientGlobalAuthenticationKey(byte[])` and `changeClientGlobalEncryptionKey(byte[])`.

```mermaid
flowchart TD
  SecStart["connect()"] --> SecCheck{"Authentication Mechanism"}
  SecCheck -->|NONE/ABSENT| SecNone["Skip auth payload"]
  SecCheck -->|LOW| SecLow["Setup password-based auth"]
  SecCheck -->|HLS*| SecHls["Generate challenge<br/>Select processor"]
  SecNone --> Assoc["Send AARQ"]
  SecLow --> Assoc
  SecHls --> Assoc
```

**Diagram sources**
- [DlmsConnection.java:486-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L486-L520)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)

**Section sources**
- [DlmsConnection.java:486-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L486-L520)

### Practical Examples

#### TCP Connection Setup
- Use `TcpConnectionBuilder` with host and port.
- Choose session layer:
  - Default wrapper mode is suitable for most TCP scenarios.
  - Use `useHdlc()` when the meter expects HDLC framing over IP.
- Optionally set UDP transport with `setTranportProtocol(InetTransportProtocol.UDP)`.
- Apply a `SecuritySuite` for authentication/encryption.

Configuration anchors:
- Host/port: [TcpConnectionBuilder.java:64-98](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L64-L98)
- Session layer selection: [TcpConnectionBuilder.java:99-110](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L99-L110)
- Transport selection: [TcpConnectionBuilder.java:111-170](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L111-L170)

#### Serial Connection Setup
- Use `SerialConnectionBuilder` with a serial port name.
- For simple HDLC without handshake, set a fixed baud rate.
- For IEC 62056-21 mode E handshake, set an optional address and/or baud rate change time.

Configuration anchors:
- Basic serial options: [SerialConnectionBuilder.java:80-120](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L80-L120)
- Handshake controls: [SerialConnectionBuilder.java:120-176](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L120-L176)

#### Different Security Suites
- Create a `SecuritySuite` with the desired mechanism and keys.
- Pass it to the builder via `setSecuritySuite(...)`.
- For TLS-like security suites, ensure the underlying transport/session layers support the required crypto primitives.

Reference:
- Security configuration entry point: [ConnectionBuilder.java:86-98](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L86-L98)
- Security negotiation flow: [DlmsConnection.java:486-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L486-L520)

### Connection State Transitions and Reconnection
Observed behavior from the codebase:
- There is no explicit public `isConnected()` or `isClosed()` method exposed in `DlmsConnection`; applications should manage state externally if needed.
- `disconnect()` performs graceful release and then closes resources.
- Automatic reconnection is not implemented inside the library; clients must detect failures and create a new connection via the builder.

Recommended client-side approach:
- Maintain a reference to the current connection.
- On network errors, catch exceptions, close the failed connection, and rebuild/reconnect using the same builder configuration.
- Use a small retry policy with backoff at the application level for transient failures.

**Section sources**
- [DlmsConnection.java:411-462](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L411-L462)
- [DlmsConnection.java:486-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L486-L520)

### Connection Pooling Considerations
- Each `DlmsConnection` encapsulates its own session and transport layers; pooling multiple connections can increase throughput but also consumes more system resources.
- Avoid sharing a single connection across threads unless you synchronize at the application layer; the connection’s business methods may already be synchronized in some implementations, but thread-safety guarantees vary by operation.
- Prefer one connection per independent worker or a bounded pool with careful lifetime management.
- Always close pooled connections in a finally block or via try-with-resources semantics.

[No sources needed since this section provides general guidance]

## Dependency Analysis
```mermaid
graph LR
  CB["ConnectionBuilder"] --> TCB["TcpConnectionBuilder"]
  CB --> SCB["SerialConnectionBuilder"]
  TCB --> SL["SessionLayer"]
  SCB --> SL
  SL --> TL["TransportLayer"]
  Impl["DlmsLnConnection / DlmsSnConnection"] --> SL
```

**Diagram sources**
- [ConnectionBuilder.java:332-370](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L332-L370)
- [TcpConnectionBuilder.java:111-170](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L111-L170)
- [SerialConnectionBuilder.java:176-201](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L176-L201)

**Section sources**
- [ConnectionBuilder.java:332-370](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L332-L370)
- [TcpConnectionBuilder.java:111-170](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L111-L170)
- [SerialConnectionBuilder.java:176-201](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L176-L201)

## Performance Considerations
- Response timeout: tune `setResponseTimeout(int)` according to device latency and network conditions.
- HDLC frame size: adjust `setHdlcMaxInformationLength(int)` for higher throughput on stable links.
- Raw message logging: enabling `setRawMessageListener(...)` adds overhead; disable in production unless diagnosing issues.
- Security processing: stronger cryptographic suites incur CPU cost; choose the minimum sufficient strength for your environment.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common failure categories and where they arise:
- Network timeouts:
  - Occur when waiting for responses during association or disconnect.
  - Check `setResponseTimeout(int)` and network connectivity.
- Protocol negotiation issues:
  - Ensure the selected security mechanism matches the server capabilities.
  - Validate client/server system titles and addressing parameters.
- Serial handshake problems:
  - Confirm IEC 62056-21 address format and baud rate configuration.
  - Verify physical wiring and port permissions.

Relevant error types and locations:
- `ResponseTimeoutException` thrown during disconnect wait loop.
- Exceptions propagated from `connect()` during ACSE/COSEM negotiation.
- Builder validation errors (e.g., invalid challenge length).

```mermaid
flowchart TD
  EStart["Operation or Disconnect"] --> ETry["Try send/wait"]
  ETry --> EOk{"Success?"}
  EOk -->|Yes| EEnd["Return result"]
  EOk -->|No| EType{"Error type"}
  EType -->|Timeout| Timeout["ResponseTimeoutException"]
  EType -->|IO Failure| IOE["IOException"]
  EType -->|Auth/Negotiation| AuthE["JDlmsException or similar"]
  Timeout --> Cleanup["close()"]
  IOE --> Cleanup
  AuthE --> Cleanup
```

**Diagram sources**
- [DlmsConnection.java:411-462](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L411-L462)
- [ConnectionBuilder.java:332-370](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L332-L370)

**Section sources**
- [DlmsConnection.java:411-462](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L411-L462)
- [ConnectionBuilder.java:200-230](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L200-L230)

## Conclusion
Use `TcpConnectionBuilder` or `SerialConnectionBuilder` to configure transport-specific parameters, then apply common settings like addressing, security, timeouts, and HDLC options via `ConnectionBuilder`. Construct a connection with `build()`, perform operations, and always close resources explicitly. For reliability, handle timeouts and negotiation errors at the application layer, implement your own retry logic, and consider connection pooling only when necessary. Keep security configurations aligned with device capabilities and performance requirements.