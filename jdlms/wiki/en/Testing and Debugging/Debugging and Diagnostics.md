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

# Debugging and Diagnostics

<cite>
**Referenced Files in This Document**
- [RawMessageListener.java](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java)
- [RawMessageData.java](file://src/main/java/org/openmuc/jdlms/RawMessageData.java)
- [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java)
- [JDlmsException.java](file://src/main/java/org/openmuc/jdlms/JDlmsException.java)
- [FatalJDlmsException.java](file://src/main/java/org/openmuc/jdlms/FatalJDlmsException.java)
- [NonFatalJDlmsException.java](file://src/main/java/org/openmuc/jdlms/NonFatalJDlmsException.java)
- [ResponseTimeoutException.java](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java)
- [AccessResultCode.java](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [AssociationResult.java](file://src/main/java/org/openmuc/jdlms/internal/AssociationResult.java)
- [AssociateSourceDiagnostic.java](file://src/main/java/org/openmuc/jdlms/internal/AssociateSourceDiagnostic.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcConnection.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java)
</cite>

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure for Debugging and Diagnostics](#project-structure-for-debugging-and-diagnostics)
3. [Core Diagnostic Components](#core-diagnostic-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Dependency Analysis](#dependency-analysis)
7. [Performance Considerations](#performance-considerations)
8. [Troubleshooting Guide](#troubleshooting-guide)
9. [Conclusion](#conclusion)

## Introduction
This document explains how to implement debugging and diagnostics for jDLMS applications. It focuses on capturing raw network traffic, monitoring DLMS-level events, interpreting protocol data, handling exceptions, and diagnosing common interoperability problems. The guidance is based on the public diagnostic interfaces and internal association and transport structures in the repository.

The main topics are:
- Capturing raw traffic with `RawMessageListener`.
- Monitoring DLMS event notifications and connection lifecycle using `DlmsEventListener`.
- Parsing captured messages through `RawMessageData`, including COSEM and ACSE information.
- Handling errors with the `JDlmsException` hierarchy, especially `FatalJDlmsException` and `NonFatalJDlmsException`.
- Troubleshooting connection timeouts, authentication failures, and protocol version mismatches.
- Interpreting error responses and access result codes.
- Logging configuration approaches and production-safe diagnostics practices.

## Project Structure for Debugging and Diagnostics
The debugging surface is primarily defined by a small set of public APIs and a few internal types used during association and session processing:

- Public diagnostic APIs:
  - `RawMessageListener`: interface for receiving raw bytes and parsed APDU fragments.
  - `RawMessageData`: immutable snapshot of a captured message, including source, byte payload, and APDU structure.
  - `DlmsEventListener`: interface for receiving push-style DLMS events and connection-close notifications.
  - Exception hierarchy: `JDlmsException`, `FatalJDlmsException`, `NonFatalJDlmsException`, and `ResponseTimeoutException`.
  - Access result enumeration: `AccessResultCode`.

- Connection and settings integration:
  - `ConnectionBuilder` exposes `setRawMessageListener`.
  - `Settings` exposes `rawMessageListener()` and `responseTimeout()`.
  - `TcpConnectionBuilder` builds TCP/UDP-based DLMS connections.
  - `DlmsConnection` orchestrates association, request/response flow, and raw message callbacks.

```mermaid
graph TB
    App["Application Code"] --> Builder["ConnectionBuilder<br/>setRawMessageListener(...)"]
    Builder --> TcpBuilder["TcpConnectionBuilder"]
    TcpBuilder --> DlmsConn["DlmsConnection"]
    DlmsConn --> Settings["Settings<br/>rawMessageListener(), responseTimeout()"]
    DlmsConn --> SessionLayer["Session Layer<br/>WrapperLayer / HdlcLayer"]
    SessionLayer --> Transport["Transport Layer<br/>TCP / UDP / HDLC"]
    DlmsConn --> RawListener["RawMessageListener.messageCaptured(...)"]
    DlmsConn --> EventListener["DlmsEventListener.onEventReceived(...)"]
```

**Diagram sources**
- [ConnectionBuilder.java:64-98](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L64-L98)
- [ConnectionBuilder.java:249-298](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L249-L298)
- [TcpConnectionBuilder.java:13-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L13-L187)
- [DlmsConnection.java:80-160](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L80-L160)
- [Settings.java:14-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L14-L53)

**Section sources**
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-265](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L265)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [ConnectionBuilder.java:64-98](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L64-L98)
- [ConnectionBuilder.java:249-298](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L249-L298)
- [TcpConnectionBuilder.java:13-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L13-L187)
- [Settings.java:14-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L14-L53)

## Core Diagnostic Components
This section summarizes the primary debugging and diagnostics types.

### RawMessageListener
`RawMessageListener` is an `EventListener` invoked whenever jDLMS captures a message between the application’s client and the remote meter. Implementers receive a `RawMessageData` object containing:
- Message source: client or server.
- Raw byte array of the transmitted frame.
- Parsed APDU information, including COSEM and ACSE components where available.

Key implementation points:
- The listener must be thread-safe if multiple frames can arrive concurrently.
- Avoid expensive synchronous work inside `messageCaptured`; prefer fast logging, sampling, or asynchronous dispatching.
- Use `RawMessageData.toString()` only when needed; it formats both hex payloads and APDU structures.

**Section sources**
- [RawMessageListener.java:17-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L17-L38)

### RawMessageData
`RawMessageData` is the canonical snapshot of a captured message. Its main parts are:

| Field | Meaning | Diagnostic use |
|---|---|---|
| `messageSource` | Whether the message was sent by the client or server. | Identifies directionality in traces. |
| `message` | Complete raw bytes transmitted over the wire. | Enables low-level frame inspection, checksum verification, and transport-layer analysis. |
| `apdu` | Structured representation of the APDU. | Allows higher-level parsing of COSEM and ACSE PDUs without manual decoding. |

#### Apdu
`Apdu` holds:
- `cosemPdu`: A `CosemPdu` representing COSEM protocol data.
- `acsePdu`: Raw ACSE PDU bytes, which may be null for certain graceful disconnects.

#### CosemPdu
`CosemPdu` holds:
- `cipheredCosemPdu`: Encrypted COSEM PDU, possibly null when no encryption is applied.
- `plainCosemPdu`: Decrypted or unencrypted COSEM PDU.

These fields allow analysts to compare encrypted versus plain payloads, detect security negotiation issues, and inspect whether encryption is active as expected.

**Section sources**
- [RawMessageData.java:21-265](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L21-L265)

### DlmsEventListener
`DlmsEventListener` provides two callback methods:

| Method | Purpose |
|---|---|
| `onEventReceived(EventNotification event)` | Receives DLMS event notifications pushed by the remote station. |
| `connectionClosed(IOException e)` | Receives notification that the underlying client connection has closed due to an I/O exception. |

Use `onEventReceived` for monitoring data notifications, alarms, and push events from meters. Use `connectionClosed` for cleanup, reconnection logic, and logging the underlying I/O failure.

**Section sources**
- [DlmsEventListener.java:18-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L18-L47)

### Exception Hierarchy
jDLMS uses a structured exception model built on `JDlmsException`:

| Type | Behavior | Typical diagnostic meaning |
|---|---|---|
| `JDlmsException` | Base class for all jDLMS exceptions. Carries an `ExceptionId` and a `Fault`. | Central place to inspect structured error classification. |
| `FatalJDlmsException` | Indicates a fatal problem; connection is typically closed. | Association failures, unsupported association results, critical transport or security errors. |
| `NonFatalJDlmsException` | Indicates a recoverable or non-fatal problem; connection may still be usable. | Timeouts, partial failures, or operational errors that do not necessarily break the connection. |
| `ResponseTimeoutException` | Specific timeout for get/set/action requests. | Request did not complete within `responseTimeout`. |

Important attributes:
- `ExceptionId`: Enumerated identifier such as `CONNECTION_ESTABLISH_ERROR`, `AUTHENTICATION_ERROR`, `RESPONSE_TIMEOUT`, `UNKNOWN_ASSOCIATION_RESULT`, and many others.
- `Fault`: Either `USER` (application misconfiguration or invalid parameters) or `SYSTEM` (protocol stack or environment issue).

**Section sources**
- [JDlmsException.java:1-222](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L1-L222)
- [FatalJDlmsException.java:1-34](file://src/main/java/org/openmuc/jdlms/FatalJDlmsException.java#L1-L34)
- [NonFatalJDlmsException.java:1-34](file://src/main/java/org/openmuc/jdlms/NonFatalJDlmsException.java#L1-L34)
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)

### Access Result Codes
`AccessResultCode` enumerates DLMS method and attribute operation results returned by the remote device. Examples include success, hardware fault, temporary failure, read/write denied, object undefined, type mismatch, scope-of-access violation, block transfer problems, and long get/set abort conditions.

Diagnostic value:
- Distinguish application-level denial from transient network or device issues.
- Correlate `AccessResultCode` values with raw COSEM responses to understand whether the server accepted the request but rejected the operation.

**Section sources**
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

## Architecture Overview
The diagnostic architecture spans several layers:

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "ConnectionBuilder"
    participant Tcp as "TcpConnectionBuilder"
    participant Conn as "DlmsConnection"
    participant Session as "Session Layer"
    participant Transport as "Transport Layer"
    participant Meter as "Remote DLMS Server"
    participant Listener as "RawMessageListener"
    participant Event as "DlmsEventListener"

    App->>Builder: "Configure connection"
    Builder->>Tcp: "Build TCP/UDP session layer"
    Tcp-->>App: "DlmsConnection"
    App->>Conn: "Open and negotiate association"
    Conn->>Session: "Send association request"
    Session->>Transport: "Encode and transmit"
    Transport->>Meter: "Network packet"
    Meter-->>Transport: "Response packet"
    Transport-->>Session: "Decoded frame"
    Session-->>Conn: "COSEM/ACSE data"
    Conn->>Listener: "messageCaptured(RawMessageData)"
    Conn->>Event: "onEventReceived(event) or connectionClosed(e)"
```

**Diagram sources**
- [ConnectionBuilder.java:249-298](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L249-L298)
- [TcpConnectionBuilder.java:13-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L13-L187)
- [DlmsConnection.java:80-160](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L80-L160)
- [DlmsConnection.java:940-1015](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1015)

## Detailed Component Analysis

### Raw Traffic Capture Flow
Raw traffic capture is wired into multiple transport and session implementations. The general flow is:

1. Application sets a `RawMessageListener` through `ConnectionBuilder.setRawMessageListener`.
2. The builder stores the listener in its internal settings.
3. During send or receive operations, the session or transport layer constructs a `RawMessageData` snapshot.
4. If a listener is configured, `messageCaptured` is invoked with the snapshot.
5. The listener can inspect the raw bytes, source direction, and APDU structure.

```mermaid
flowchart TD
    Start["Request or Response Processing"] --> CheckListener{"RawMessageListener configured?"}
    CheckListener -->|No| Continue["Continue normal processing"]
    CheckListener -->|Yes| BuildData["Build RawMessageData"]
    BuildData --> Source["Set MessageSource CLIENT or SERVER"]
    Source --> Bytes["Attach raw message bytes"]
    Bytes --> Apdu["Attach Apdu with COSEM and ACSE data"]
    Apdu --> Notify["Call RawMessageListener.messageCaptured"]
    Notify --> End["Return to normal processing"]
```

**Diagram sources**
- [ConnectionBuilder.java:64-98](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L64-L98)
- [ConnectionBuilder.java:291-298](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L291-L298)
- [DlmsConnection.java:831-835](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L831-L835)
- [DlmsConnection.java:1009-1015](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1009-L1015)
- [HdlcLayer.java:182-188](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L182-L188)
- [WrapperLayer.java:91-96](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L91-L96)
- [HdlcConnection.java:105-184](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L105-L184)

**Section sources**
- [ConnectionBuilder.java:64-98](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L64-L98)
- [ConnectionBuilder.java:291-298](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L291-L298)
- [DlmsConnection.java:831-835](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L831-L835)
- [DlmsConnection.java:1009-1015](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1009-L1015)
- [HdlcLayer.java:182-188](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L182-L188)
- [WrapperLayer.java:91-96](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L91-L96)
- [HdlcConnection.java:105-184](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L105-L184)

### DLMS Event and Connection Lifecycle
`DlmsEventListener` separates DLMS-level push events from transport-level connection closure:

- `onEventReceived` handles application-oriented events coming from the remote device.
- `connectionClosed` indicates that the underlying client connection has been automatically closed after an `IOException`.

A robust diagnostic implementation should:
- Log event identifiers, OBIS codes, timestamps, and payload summaries.
- Track correlation IDs or invoke IDs when possible.
- Reconnect only after validating network reachability and authentication configuration.
- Avoid blocking the listener; offload heavy analysis to background workers.

```mermaid
stateDiagram-v2
    [*] --> Connected
    Connected --> ReceivingEvents : "DLMS events received"
    ReceivingEvents --> Connected : "event processed"
    Connected --> Closed : "IOException"
    Closed --> [*]
```

**Diagram sources**
- [DlmsEventListener.java:18-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L18-L47)

**Section sources**
- [DlmsEventListener.java:18-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L18-L47)

### Association State and Protocol Flow Diagnostics
Association failures are represented by:
- `AssociationResult`: accepted, permanently rejected, or transiently rejected.
- `AssociateSourceDiagnostic`: detailed ACSE service user and provider diagnostics, including authentication-related reasons and ACSE version compatibility.

When association fails:
- Inspect `AssociationResult` to determine rejection type.
- Inspect `AssociateSourceDiagnostic` to identify whether the failure came from the application context name, authentication mechanism, authentication failure, required authentication, or ACSE version mismatch.
- Use `JDlmsException.ExceptionId.UNKNOWN_ASSOCIATION_RESULT` as a signal that the stack encountered an unknown association result code.

```mermaid
flowchart TD
    StartAssoc["Association Exchange"] --> CheckResult{"AssociationResult known?"}
    CheckResult -->|Accepted| Proceed["Proceed to DLMS session"]
    CheckResult -->|Rejected Permanent| FatalPerm["Treat as fatal association failure"]
    CheckResult -->|Rejected Transient| Retry["Consider retry with backoff"]
    FatalPerm --> Diag["Inspect AssociateSourceDiagnostic"]
    Retry --> Diag
    Diag --> Action["Adjust authentication, keys, or protocol version"]
```

**Diagram sources**
- [AssociationResult.java:14-56](file://src/main/java/org/openmuc/jdlms/internal/AssociationResult.java#L14-L56)
- [AssociateSourceDiagnostic.java:14-94](file://src/main/java/org/openmuc/jdlms/internal/AssociateSourceDiagnostic.java#L14-L94)

**Section sources**
- [AssociationResult.java:14-56](file://src/main/java/org/openmuc/jdlms/internal/AssociationResult.java#L14-L56)
- [AssociateSourceDiagnostic.java:14-94](file://src/main/java/org/openmuc/jdlms/internal/AssociateSourceDiagnostic.java#L14-L94)

### Exception Handling Strategy
A practical strategy for handling jDLMS exceptions:

1. Catch `JDlmsException` to access structured metadata:
   - `getExceptionId()` for machine-readable categorization.
   - `getAssumedFault()` for distinguishing user configuration errors from system issues.
2. Treat `FatalJDlmsException` as terminal for the current connection:
   - Do not assume the connection remains usable.
   - Close resources, log diagnostic context, and create a new connection if appropriate.
3. Treat `NonFatalJDlmsException` as potentially recoverable:
   - Retry with caution for transient failures.
   - Avoid infinite retries for persistent configuration errors.
4. Handle `ResponseTimeoutException` separately:
   - Increase `responseTimeout` only after confirming network latency.
   - Investigate whether the server is overloaded or unreachable.
5. Always correlate exceptions with `RawMessageData` logs to distinguish transport failures from protocol-level rejections.

```mermaid
flowchart TD
    TryOperation["Perform DLMS Operation"] --> TryCatch{"Exception thrown?"}
    TryCatch -->|No| Success["Operation succeeded"]
    TryCatch -->|Yes| Classify["Classify JDlmsException"]
    Classify --> IsFatal{"Is FatalJDlmsException?"}
    IsFatal -->|Yes| CloseConn["Close connection<br/>Log fatal context"]
    IsFatal -->|No| IsTimeout{"Is ResponseTimeoutException?"}
    IsTimeout -->|Yes| AdjustTimeout["Adjust timeout or investigate latency"]
    IsTimeout -->|No| RetryOrFail["Retry conditionally or fail gracefully"]
```

**Diagram sources**
- [JDlmsException.java:14-120](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L14-L120)
- [FatalJDlmsException.java:14-34](file://src/main/java/org/openmuc/jdlms/FatalJDlmsException.java#L14-L34)
- [NonFatalJDlmsException.java:14-34](file://src/main/java/org/openmuc/jdlms/NonFatalJDlmsException.java#L14-L34)
- [ResponseTimeoutException.java:14-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L14-L32)

**Section sources**
- [JDlmsException.java:14-120](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L14-L120)
- [FatalJDlmsException.java:14-34](file://src/main/java/org/openmuc/jdlms/FatalJDlmsException.java#L14-L34)
- [NonFatalJDlmsException.java:14-34](file://src/main/java/org/openmuc/jdlms/NonFatalJDlmsException.java#L14-L34)
- [ResponseTimeoutException.java:14-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L14-L32)

### Analyzing Error Responses and Access Result Codes
When analyzing DLMS error responses:

1. Inspect the raw COSEM PDU through `RawMessageData.Apdu.CosemPdu`.
2. Check whether the COSEM PDU is ciphered or plain.
3. Look at method or attribute operation results.
4. Map application-level outcomes to `AccessResultCode`.
5. Combine this with `JDlmsException.ExceptionId` and `Fault` to separate transport, security, and application-layer problems.

Typical interpretation patterns:
- `SUCCESS`: operation completed successfully.
- `READ_WRITE_DENIED` or `SCOPE_OF_ACCESS_VIOLATED`: authorization or ACL issue.
- `OBJECT_UNDEFINED` or `TYPE_UNMATCHED`: data model or parameter mismatch.
- `TEMPORARY_FAILURE` or `DATA_BLOCK_UNAVAILABLE`: transient device or block-transfer issue.
- `LONG_GET_ABORTED` / `LONG_SET_ABORTED`: multi-PDU operation interrupted.

**Section sources**
- [RawMessageData.java:73-153](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L73-L153)
- [AccessResultCode.java:14-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L14-L104)

## Dependency Analysis
The following diagram shows how diagnostic components depend on each other:

```mermaid
classDiagram
    class ConnectionBuilder {
        +setRawMessageListener(listener)
        +setResponseTimeout(ms)
    }

    class Settings {
        +rawMessageListener()
        +responseTimeout()
    }

    class RawMessageListener {
        +messageCaptured(data)
    }

    class RawMessageData {
        +getMessageSource()
        +getMessage()
        +getApdu()
    }

    class DlmsConnection {
        +get(...)
        +set(...)
        +action(...)
    }

    class DlmsEventListener {
        +onEventReceived(event)
        +connectionClosed(exception)
    }

    class JDlmsException {
        +getExceptionId()
        +getAssumedFault()
    }

    class FatalJDlmsException
    class NonFatalJDlmsException
    class ResponseTimeoutException
    class AccessResultCode

    ConnectionBuilder --> Settings : "configures"
    Settings --> RawMessageListener : "exposes"
    DlmsConnection --> Settings : "reads"
    DlmsConnection --> RawMessageListener : "invokes"
    DlmsConnection --> DlmsEventListener : "invokes"
    DlmsConnection --> JDlmsException : "throws"
    FatalJDlmsException --|> JDlmsException
    NonFatalJDlmsException --|> JDlmsException
    ResponseTimeoutException --|> NonFatalJDlmsException
```

**Diagram sources**
- [ConnectionBuilder.java:64-98](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L64-L98)
- [ConnectionBuilder.java:249-298](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L249-L298)
- [Settings.java:14-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L14-L53)
- [DlmsConnection.java:80-160](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L80-L160)
- [JDlmsException.java:14-120](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L14-L120)
- [FatalJDlmsException.java:14-34](file://src/main/java/org/openmuc/jdlms/FatalJDlmsException.java#L14-L34)
- [NonFatalJDlmsException.java:14-34](file://src/main/java/org/openmuc/jdlms/NonFatalJDlmsException.java#L14-L34)
- [ResponseTimeoutException.java:14-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L14-L32)

**Section sources**
- [ConnectionBuilder.java:64-98](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L64-L98)
- [Settings.java:14-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L14-L53)
- [DlmsConnection.java:80-160](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L80-L160)
- [JDlmsException.java:14-120](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L14-L120)

## Performance Considerations
For production debugging:

- Keep `RawMessageListener` lightweight:
  - Avoid blocking calls.
  - Avoid full deep decoding unless necessary.
  - Prefer sampling or filtering by source, opcode, or invocation ID.
- Limit log volume:
  - Rotate logs.
  - Reduce verbosity under load.
  - Record only essential fields during normal operation; enable full dumps during incident investigation.
- Avoid duplicating large byte arrays unnecessarily:
  - `RawMessageData` already wraps raw bytes; do not copy them excessively.
- Separate diagnostic pipelines:
  - Use asynchronous queues or loggers for raw traffic.
  - Keep business logic independent from diagnostic callbacks.
- Tune `responseTimeout` carefully:
  - Increasing timeouts alone does not fix slow networks or overloaded servers.
  - Monitor latency percentiles before changing defaults.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Connection Timeouts
Symptoms:
- Operations such as get, set, or action requests time out.
- Logs show `RESPONSE_TIMEOUT`.

Likely causes:
- Network latency or packet loss.
- Server overload.
- Incorrect `responseTimeout` setting.
- HDLC or wrapper framing delays.

Recommended steps:
1. Enable `RawMessageListener` to verify whether requests leave the client and whether responses return.
2. Check `RawMessageData.MessageSource` to confirm bidirectional traffic.
3. Inspect transport-layer differences between TCP and UDP, or HDLC versus wrapper sessions.
4. Adjust `responseTimeout` only after measuring baseline latency.
5. If timeouts persist, check firewall rules, routing, and server capacity.

**Section sources**
- [ResponseTimeoutException.java:14-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L14-L32)
- [JDlmsException.java:73-120](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L73-L120)
- [DlmsConnection.java:948-954](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L948-L954)

### Authentication Failures
Symptoms:
- Association is rejected.
- ACSE diagnostics indicate authentication mechanism problems.
- `AUTHENTICATION_ERROR` or similar exception identifiers appear.

Likely causes:
- Wrong authentication level or password.
- Missing or incorrect authentication key.
- Security policy mismatch.
- Unsupported authentication mechanism.

Recommended steps:
1. Inspect `AssociateSourceDiagnostic.AcseServiceUser` values for authentication-related diagnostics.
2. Verify `SecuritySuite` configuration against the remote device’s expectations.
3. Use `RawMessageData` to confirm whether the association exchange includes expected authentication data.
4. For HLS or GMAC modes, ensure both authentication and encryption keys match the server configuration.
5. If the association result is unknown, treat it as a protocol compatibility issue.

**Section sources**
- [AssociateSourceDiagnostic.java:24-94](file://src/main/java/org/openmuc/jdlms/internal/AssociateSourceDiagnostic.java#L24-L94)
- [AssociationResult.java:33-56](file://src/main/java/org/openmuc/jdlms/internal/AssociationResult.java#L33-L56)
- [JDlmsException.java:92-120](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L92-L120)

### Protocol Version Mismatches
Symptoms:
- Association is rejected with ACSE provider diagnostics indicating no common ACSE version.
- Unknown association result or unexpected protocol behavior.

Likely causes:
- Remote device supports a different ACSE or DLMS profile.
- Misconfigured application context names.
- Incompatible security suite or conformance settings.

Recommended steps:
1. Inspect `AssociateSourceDiagnostic.AcseServiceProvider.NO_COMMON_ACSE_VERSION`.
2. Compare application context names and security policies between client and server.
3. Use raw traffic capture to validate negotiated parameters.
4. Narrow down the mismatch by testing simpler security configurations first.

**Section sources**
- [AssociateSourceDiagnostic.java:59-94](file://src/main/java/org/openmuc/jdlms/internal/AssociateSourceDiagnostic.java#L59-L94)
- [AssociationResult.java:33-56](file://src/main/java/org/openmuc/jdlms/internal/AssociationResult.java#L33-L56)

### Interpreting Access Result Codes
Use `AccessResultCode` to classify server-side operation outcomes:

- Successful operations: expect `SUCCESS`.
- Authorization issues: look for `READ_WRITE_DENIED` or `SCOPE_OF_ACCESS_VIOLATED`.
- Data model issues: look for `OBJECT_UNDEFINED`, `OBJECT_CLASS_INCONSISTENT`, or `TYPE_UNMATCHED`.
- Availability issues: look for `OBJECT_UNAVAILABLE` or `DATA_BLOCK_UNAVAILABLE`.
- Block transfer issues: look for `DATA_BLOCK_NUMBER_INVALID`, `LONG_GET_ABORTED`, or `LONG_SET_ABORTED`.

Combine these codes with raw COSEM analysis and exception metadata to decide whether to retry, correct parameters, adjust permissions, or report a device defect.

**Section sources**
- [AccessResultCode.java:14-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L14-L104)

### Diagnosing Interoperability Problems
Interoperability issues often appear as:
- Unknown association results.
- Unexpected COSEM PDUs.
- Ciphered vs plain COSEM mismatches.
- Differences in block transfer behavior.

Recommended approach:
1. Capture raw traffic with `RawMessageListener`.
2. Inspect `RawMessageData.Apdu.acsePdu` for ACSE-level details.
3. Inspect `RawMessageData.Apdu.cosemPdu.plainCosemPdu` and `cipheredCosemPdu` for COSEM-level details.
4. Correlate `AccessResultCode` values with observed behavior.
5. Validate referencing method, OBIS addresses, attribute/method parameters, and data types.

**Section sources**
- [RawMessageData.java:73-153](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L73-L153)
- [AccessResultCode.java:14-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L14-L104)

### Logging Configuration Approaches
Because jDLMS exposes diagnostic hooks rather than enforcing a single logging framework, applications should configure logging externally:

- Use a centralized logger for `RawMessageListener` output.
- Include timestamp, connection identity, message source, and a truncated summary of the payload.
- Avoid logging sensitive keys, passwords, or full cryptographic material.
- For production:
  - Disable verbose raw traffic by default.
  - Enable it only for targeted sessions or incidents.
  - Store logs securely and rotate frequently.
- For development:
  - Enable full `RawMessageData.toString()` output temporarily.
  - Save traces for offline analysis.

[No sources needed since this section provides general guidance]

## Conclusion
Effective jDLMS diagnostics rely on combining three layers of visibility:
- Raw traffic capture through `RawMessageListener` and `RawMessageData`.
- DLMS-level event monitoring through `DlmsEventListener`.
- Structured exception handling through `JDlmsException`, `FatalJDlmsException`, `NonFatalJDlmsException`, and `ResponseTimeoutException`.

By correlating raw frames, COSEM/ACSE structures, association diagnostics, access result codes, and exception metadata, engineers can reliably diagnose connection timeouts, authentication failures, protocol version mismatches, and interoperability problems. Production deployments should keep diagnostic overhead low while preserving enough context to reproduce and resolve incidents.