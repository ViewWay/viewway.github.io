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

# Client API Reference

<cite>
**Referenced Files in This Document**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [GetResult.java](file://src/main/java/org/openmuc/jdlms/GetResult.java)
- [SetParameter.java](file://src/main/java/org/openmuc/jdlms/SetParameter.java)
- [SelectiveAccessDescription.java](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java)
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)
- [RawMessageListener.java](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java)
- [RawMessageData.java](file://src/main/java/org/openmuc/jdlms/RawMessageData.java)
- [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java)
- [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [ResponseTimeoutException.java](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java)
- [JDlmsException.java](file://src/main/java/org/openmuc/jdlms/JDlmsException.java)
- [AccessResultCode.java](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java)
- [MethodResultCode.java](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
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
This document is the comprehensive client API reference for jDLMS. It focuses on the client-side DLMS/Cosem interface, with `DlmsConnection` as the primary entry point. It explains connection lifecycle management, transport configuration through builder classes, attribute access, method invocation, bulk operations, data block transfer, event notification subscription, raw message listeners, error handling, timeouts, and performance guidance.

## Project Structure
The client API lives under the main source tree:
- Public client interfaces and models: `org.openmuc.jdlms.*`
- Transport/session/builders: `TcpConnectionBuilder`, `SerialConnectionBuilder`, `ConnectionBuilder`
- Result and parameter types: `GetResult`, `SetParameter`, `MethodParameter`, `MethodResult`
- Eventing and diagnostics: `EventNotificationListener`, `RawMessageListener`, `RawMessageData`
- Settings and exceptions: `Settings`, `ResponseTimeoutException`, `JDlmsException`
- Sample usage: `sample.client.SampleClient`

```mermaid
graph TB
  Client["Application Code"] --> Builder["ConnectionBuilder<br/>TcpConnectionBuilder / SerialConnectionBuilder"]
  Builder --> Connection["DlmsConnection"]
  Connection --> SessionLayer["Session Layer"]
  Connection --> Transport["Transport Layer"]
  Connection --> Results["GetResult / MethodResult"]
  Connection --> Events["EventNotificationListener"]
  Connection --> Raw["RawMessageListener"]
```

**Diagram sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)

**Section sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L200)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)

## Core Components
- DlmsConnection: Abstract client connection exposing get, set, action, disconnect, close, authentication key updates, and event notification registration.
- ConnectionBuilder: Common builder settings such as security suite, client ID, logical device ID, physical device ID, referencing method, HDLC parameters, selective access validation, and raw message listener.
- TcpConnectionBuilder: TCP/IP transport builder supporting Wrapper or HDLC session layers over TCP or UDP.
- SerialConnectionBuilder: Serial port builder with optional IEC 62056-21 handshake and HDLC mode.
- GetResult: Wraps a COSEM GET result value and access result code.
- SetParameter: Describes an attribute address and new value for SET operations.
- SelectiveAccessDescription: Optional filter descriptor for attribute reads/writes.
- MethodParameter: Describes a remote method invocation target and its parameters.
- MethodResult: Wraps a remote ACTION result value and method result code.
- EventNotificationListener: Callback for unsolicited event notifications, information reports, and data notifications.
- RawMessageListener: Diagnostic callback for captured raw messages between client and server.
- Settings: Immutable-style client configuration accessors used by the connection layer.

**Section sources**
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [SetParameter.java:1-62](file://src/main/java/org/openmuc/jdlms/SetParameter.java#L1-L62)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

## Architecture Overview
The client builds a connection via a transport-specific builder, then uses `DlmsConnection` to perform DLMS operations. The connection handles association, authentication, request/response framing, and optionally event notifications and raw message capture.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "TcpConnectionBuilder / SerialConnectionBuilder"
    participant Conn as "DlmsConnection"
    participant SL as "SessionLayer"
    participant TL as "TransportLayer"

    App->>Builder: configure()
    App->>Builder: build()
    Builder-->>App: DlmsConnection

    App->>Conn: connect()
    Conn->>SL: startListening(listener)
    Conn->>TL: send associate/initiate
    TL-->>Conn: response
    Conn-->>App: connected

    App->>Conn: get()/set()/action()
    Conn->>SL: send request
    SL-->>Conn: response PDU
    Conn-->>App: GetResult/MethodResult/List<?>

    App->>Conn: disconnect()
    Conn->>SL: send release request
    SL-->>Conn: release response
    Conn->>SL: close()
```

**Diagram sources**
- [DlmsConnection.java:201-500](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L201-L500)
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [TcpConnectionBuilder.java:100-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L100-L187)
- [SerialConnectionBuilder.java:160-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L160-L242)

## Detailed Component Analysis

### DlmsConnection: Primary Client Interface
Responsibilities:
- Attribute access: single and bulk GET and SET.
- Remote method invocation: single and bulk ACTION.
- Lifecycle: connect (internal), disconnect, close.
- Security keys: update global authentication and encryption keys at runtime.
- Event notifications: register a listener for unsolicited events from the server.
- Internal request/response: encode/decode APDUs, manage invoke IDs, priorities, retries, and response queues.

Key methods:
- GET:
  - `get(AttributeAddress)` returns `GetResult`.
  - `get(boolean priority, List<AttributeAddress>)` returns `List<GetResult>`.
- SET:
  - `set(SetParameter)` returns `AccessResultCode`.
  - `set(List<SetParameter>)` returns `List<AccessResultCode>`.
  - Priority variants also exist.
- ACTION:
  - `action(MethodParameter)` returns `MethodResult`.
  - `action(List<MethodParameter>)` returns `List<MethodResult>`.
  - Priority variants also exist.
- Lifecycle:
  - `disconnect()` performs graceful ACSE release; throws timeout if no response, then closes.
  - `close()` closes the underlying session layer.
- Security:
  - `changeClientGlobalAuthenticationKey(byte[])`
  - `changeClientGlobalEncryptionKey(byte[])`
- Events:
  - `setEventNotificationListener(EventNotificationListener)` registers callbacks for event notifications, information reports, and data notifications.

Internal behaviors relevant to users:
- Response waiting includes retries and timeout handling.
- Supports both long-get and long-set flows through COSEM data-block mechanisms.
- Supports selected event notification types including Green Book data-notification and short-name information report.

```mermaid
classDiagram
    class DlmsConnection {
        +get(attributeAddress) GetResult
        +get(priority, params) List~GetResult~
        +setParameter(params) AccessResultCode
        +set(params) List~AccessResultCode~
        +action(methodParameter) MethodResult
        +action(params) List~MethodResult~
        +disconnect() void
        +close() void
        +changeClientGlobalAuthenticationKey(key) void
        +changeClientGlobalEncryptionKey(key) void
        +setEventNotificationListener(listener) void
    }
```

**Diagram sources**
- [DlmsConnection.java:201-500](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L201-L500)
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)

**Section sources**
- [DlmsConnection.java:201-500](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L201-L500)
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)

### Connection Builders: Transport Configuration
Common builder features (inherited from `ConnectionBuilder`):
- Security suite: `setSecuritySuite(SecuritySuite)`
- Client ID: `setClientId(int)`
- Logical device ID: `setLogicalDeviceId(int)`
- Physical device ID: `setPhysicalDeviceId(int)`
- Referencing method: `setReferencingMethod(ReferencingMethod)`
- Short-name mapping: `setSnObjectMapping(Map<ObisCode, SnObjectInfo>)`
- HDLC max information length: `setHdlcMaxInformationLength(int)`
- Selective access validation disabled: `setSelectiveAccessValidationDisabled(boolean)`
- Raw message listener: `setRawMessageListener(RawMessageListener)`

TCP/IP transport (`TcpConnectionBuilder`):
- Constructors accept `InetAddress` or host string.
- `setPort(int)`
- `useWrapper()` vs `useHdlc()` to select session layer.
- `setTranportProtocol(InetTransportProtocol.TCP|UDP)`
- `build()` constructs a `DlmsConnection` using either Wrapper+TCP/UDP or HDLC over TCP.

Serial transport (`SerialConnectionBuilder`):
- `setSerialPortName(String)`
- `setBaudRate(int)` disables IEC 62056-21 handshake.
- `setBaudRateChangeTime(long)` enables handshake with configurable delay.
- `setIec21Address(String)` enables handshake with optional address; validates format.
- `enableHandshake()` / `disableHandshake()`
- `build()` creates HDLC-based connection over serial.

```mermaid
classDiagram
    class ConnectionBuilder {
        +setSecuritySuite(suite) T
        +setClientId(id) T
        +setLogicalDeviceId(id) T
        +setPhysicalDeviceId(id) T
        +setReferencingMethod(method) T
        +setSnObjectMapping(map) T
        +setHdlcMaxInformationLength(length) void
        +setSelectiveAccessValidationDisabled(flag) void
        +setRawMessageListener(listener) T
        +build() DlmsConnection
    }
    class TcpConnectionBuilder {
        +setPort(port) TcpConnectionBuilder
        +useWrapper() TcpConnectionBuilder
        +useHdlc() TcpConnectionBuilder
        +setTranportProtocol(protocol) void
        +build() DlmsConnection
    }
    class SerialConnectionBuilder {
        +setSerialPortName(name) SerialConnectionBuilder
        +setBaudRate(bps) SerialConnectionBuilder
        +setBaudRateChangeTime(ms) SerialConnectionBuilder
        +setIec21Address(address) SerialConnectionBuilder
        +enableHandshake() SerialConnectionBuilder
        +disableHandshake() SerialConnectionBuilder
        +build() DlmsConnection
    }
    ConnectionBuilder <|-- TcpConnectionBuilder
    ConnectionBuilder <|-- SerialConnectionBuilder
```

**Diagram sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L200)

**Section sources**
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L200)

### Attribute Access Operations

#### GET Operations
- Single attribute GET returns `GetResult`.
- Bulk GET accepts a list of `AttributeAddress` and returns a list of `GetResult` in request order.
- Each `GetResult` exposes:
  - `getResultData()`: COSEM `DataObject` or null when not successful.
  - `getResultCode()`: `AccessResultCode`.
  - `requestSuccessful()`: convenience check against success.

Use cases:
- Read meter consumption values by addressing the appropriate COSEM object attributes.
- Use bulk GET to reduce round-trips when reading multiple attributes.

Error behavior:
- Network or protocol errors are thrown as checked IO exceptions (e.g., fatal exceptions or timeouts).
- Per-request failures are indicated via `AccessResultCode`.

**Section sources**
- [DlmsConnection.java:201-300](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L201-L300)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

#### SET Operations
- Single attribute SET accepts `SetParameter`, which pairs an `AttributeAddress` with a `DataObject` value.
- Bulk SET accepts a list of `SetParameter` and returns a list of `AccessResultCode`.
- Success codes indicate whether each attribute write was accepted.

Selective access:
- Some meters support selective access descriptors during read/write operations.
- `SelectiveAccessDescription` provides selector index and parameter to narrow results.

Typical usage:
- Write configuration parameters by constructing `SetParameter` objects for target attributes.

**Section sources**
- [DlmsConnection.java:300-450](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L300-L450)
- [SetParameter.java:1-62](file://src/main/java/org/openmuc/jdlms/SetParameter.java#L1-L62)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

#### Method Invocation via ACTION
- Construct `MethodParameter` specifying:
  - Class ID
  - Instance ID (OBIS code or string)
  - Method ID
  - Optional `DataObject` parameter (null-like container if not needed)
- Invoke:
  - `action(MethodParameter)` returns `MethodResult`.
  - `action(List<MethodParameter>)` returns `List<MethodResult>` for bulk invocations.
- `MethodResult` exposes:
  - `getResultData()`: return value or null on failure.
  - `getResultCode()`: `MethodResultCode`.

Typical usage:
- Invoke meter control methods, such as switching tariff modes or initiating measurements.

**Section sources**
- [DlmsConnection.java:350-450](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L350-L450)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)

### Data Block Transfer for Large Objects
Large GET/SET/ACTION operations may be split into multiple PDUs. The library handles this internally:
- Long GET: server may respond with data blocks; client requests subsequent blocks until complete.
- Long SET: client sends initial data block(s) and continues until completion.
- Long ACTION: similar multi-PDU flow for large method payloads.

Relevant indicators:
- `AccessResultCode` includes codes such as `DATA_BLOCK_UNAVAILABLE`, `LONG_GET_ABORTED`, `NO_LONG_GET_IN_PROGRESS`, `DATA_BLOCK_NUMBER_INVALID`, and related long-operation codes.
- `MethodResultCode` includes analogous codes for long actions.

Implementation notes:
- The connection tracks invoke IDs and priorities and can wait for expected responses, retrying up to a small number of times before timing out.
- Max send PDU size is negotiated and used for encoding.

```mermaid
flowchart TD
    Start(["Start Large Operation"]) --> CheckSize["Check Data Size"]
    CheckSize --> Fits{"Fits in One PDU?"}
    Fits -->|Yes| SendSingle["Send Single Request"]
    Fits -->|No| InitBlock["Send First Data Block"]
    InitBlock --> NextBlock{"More Blocks?"}
    NextBlock -->|Yes| ContinueBlocks["Send Next Data Block"]
    ContinueBlocks --> NextBlock
    NextBlock -->|No| Finalize["Finalize Operation"]
    SendSingle --> End(["Complete"])
    Finalize --> End
```

**Diagram sources**
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)

**Section sources**
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)

### Event Notification Subscription
Register an `EventNotificationListener` to receive unsolicited events:
- `onEventNotification(time, address, data)`: standard event notification with attribute address and notified value.
- `onInformationReport(time, variableName, data)`: short-name information report (default no-op; override to handle).
- `onDataNotification(time, invokeIdAndPriority, data)`: Green Book data-notification (default no-op; override to handle).

The connection decodes time stamps from various formats and forwards them to the listener. Push setup on the server side can trigger these notifications based on configured push object lists.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Conn as "DlmsConnection"
    participant Server as "Server"

    App->>Conn: setEventNotificationListener(listener)
    Server-->>Conn: EVENT_NOTIFICATION_REQUEST / INFORMATION_REPORT / DATA_NOTIFICATION
    Conn-->>App: onEventNotification(...)
    Conn-->>App: onInformationReport(...)
    Conn-->>App: onDataNotification(...)
```

**Diagram sources**
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

**Section sources**
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

### Raw Message Listener for Debugging
Enable low-level debugging by registering a `RawMessageListener`:
- `messageCaptured(RawMessageData)`: receives captured messages between client and server.
- `RawMessageData` exposes:
  - `getMessageSource()`: CLIENT or SERVER.
  - `getMessage()`: raw byte payload.
  - `getApdu()`: APDU representation including COSEM and ACSE PDUs.

Usage:
- Attach a listener via builder configuration.
- Log or inspect captured messages to troubleshoot association, authentication, and data exchange issues.

**Section sources**
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

### Complete Usage Scenarios

#### Reading Meter Consumption Values
Steps:
1. Build a TCP connection with security settings and optional raw message listener.
2. Open the connection automatically via try-with-resources.
3. Issue a GET for the desired consumption attribute address.
4. Inspect `GetResult.resultCode` and `resultData`.

Reference implementation path:
- See sample client construction and GET example.

**Section sources**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [DlmsConnection.java:201-300](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L201-L300)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)

#### Writing Configuration Parameters
Steps:
1. Create one or more `SetParameter` instances for target attributes.
2. Call `set(...)` with the list.
3. Check returned `AccessResultCode` values for each attribute.

Optional:
- Use `SelectiveAccessDescription` where supported to scope writes.

**Section sources**
- [SetParameter.java:1-62](file://src/main/java/org/openmuc/jdlms/SetParameter.java#L1-L62)
- [DlmsConnection.java:300-450](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L300-L450)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

#### Invoking Meter Control Methods
Steps:
1. Construct `MethodParameter` with target class, instance, method ID, and optional parameters.
2. Call `action(...)` with single or bulk method parameters.
3. Inspect `MethodResult.resultCode` and `resultData`.

**Section sources**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [DlmsConnection.java:350-450](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L350-L450)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)

## Dependency Analysis
High-level dependencies:
- `DlmsConnection` depends on internal session layer, APDU handling, ASN.1 COSEM structures, security processors, and response queues.
- Builders depend on settings and transport/session implementations.
- Result types wrap COSEM data and enumeration result codes.
- Eventing integrates with internal COSEM PDU types for event/notification processing.

```mermaid
graph LR
  Conn["DlmsConnection"] --> SL["SessionLayer"]
  Conn --> APDU["APdu"]
  Conn --> COSEM["COSEM PDU Types"]
  Conn --> Sec["Security Suite"]
  Conn --> Resp["ResponseQueue"]
  Conn --> Events["EventNotificationListener"]
  Builder["ConnectionBuilder*"] --> Conn
```

**Diagram sources**
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)

**Section sources**
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [ConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L200)

## Performance Considerations
- Prefer bulk operations:
  - Use bulk GET and SET to reduce network round-trips.
  - Use bulk ACTION when invoking multiple methods atomically.
- Tune HDLC and transport settings:
  - Adjust HDLC maximum information length via builder for optimal frame sizes.
  - Choose Wrapper or HDLC session layer depending on meter capabilities.
- Manage timeouts:
  - Configure response timeout via common builder settings; defaults exist but should be tuned per environment.
- Concurrency:
  - Reuse connections where possible; avoid excessive concurrent connections to the same device unless necessary.
  - Be aware that internal response queues and invoke IDs must remain consistent; misuse can cause timeouts or incorrect pairing.
- Large objects:
  - Use long GET/SET/ACTION flows; monitor result codes for block-related errors.
- Diagnostics:
  - Enable raw message listener only during troubleshooting to avoid overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and handling:
- Timeouts:
  - `ResponseTimeoutException` indicates a request timed out; connection may still be active. Retry logic exists internally with limited retries.
- Authentication and security:
  - Ensure correct security suite, mechanism, and keys. Update keys at runtime if needed.
- Association and release:
  - Graceful disconnect may fail if the server does not respond; catch exceptions and close resources.
- Access and authorization:
  - Check `AccessResultCode` and `MethodResultCode` for permission-related failures.
- Port and transport:
  - Verify TCP port, UDP/TCP selection, and serial port configuration. Validate IEC 62056-21 address patterns and handshake settings.

Exception hierarchy:
- All client exceptions extend `JDlmsException` (which extends `IOException`) with exception IDs and fault categories.
- Specific subclasses include `ResponseTimeoutException`.

**Section sources**
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)
- [JDlmsException.java:1-200](file://src/main/java/org/openmuc/jdlms/JDlmsException.java#L1-L200)
- [DlmsConnection.java:201-500](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L201-L500)
- [SerialConnectionBuilder.java:1-200](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L200)

## Conclusion
The jDLMS client API centers around `DlmsConnection` for all DLMS operations, with flexible transport configuration through `TcpConnectionBuilder` and `SerialConnectionBuilder`. Users perform attribute access via GET/SET, invoke methods via ACTION, and handle results through typed result objects. Advanced features like data block transfer, event notifications, and raw message logging enable robust integration with smart meters. Proper error handling, timeout tuning, and bulk operation usage ensure reliable and efficient communication.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Error Handling Patterns
- Wrap calls in try/catch for `IOException` and handle `ResponseTimeoutException` specifically.
- For per-request failures, inspect `AccessResultCode` or `MethodResultCode`.
- Use raw message listener to diagnose lower-layer issues.

**Section sources**
- [ResponseTimeoutException.java:1-32](file://src/main/java/org/openmuc/jdlms/ResponseTimeoutException.java#L1-L32)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)

### Timeout Configuration
- Response timeout is part of shared client settings and affects request waiting behavior.
- Tune according to meter responsiveness and network conditions.

**Section sources**
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)