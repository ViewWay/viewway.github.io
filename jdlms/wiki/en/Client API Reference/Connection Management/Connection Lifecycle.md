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

# Connection Lifecycle

<cite>
**Referenced Files in This Document**   
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)
- [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java)
- [GracefulDisonnectTest.java](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java)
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
This document explains the DLMS connection lifecycle in jDLMS, focusing on how a client constructs, negotiates, uses, and tears down a connection to a DLMS server. It covers:

- The connection state machine from builder construction through association establishment to disconnection.
- Key methods: `connect()`, `disconnect()`, `close()`, plus status checks for externally exposed connections.
- Association negotiation including ACSE initialization, DLMS initiate request/response exchange, security suite selection, and authentication flows.
- Automatic reconnection and recovery strategies as implemented by this library.
- Event listener integration for monitoring unsolicited events and I/O errors.
- Best practices for multi-threaded resource management and memory leak prevention.

The implementation is layered: builders configure settings and transport/session layers; `DlmsConnection` manages protocol-level association, security, APDU framing, response queues, and event handling; concrete subclasses handle logical-name and short-name addressing semantics.

## Project Structure
The connection lifecycle spans several packages:

- Public API and connection lifecycle: `org.openmuc.jdlms`
- Settings and transport/session configuration: `org.openmuc.jdlms.settings.client`, `org.openmuc.jdlms.transportlayer.client`, `org.openmuc.jdlms.sessionlayer.client`
- ASN.1-generated COSEM and ACSE types: `java-gen/org/openmuc/jdlms/internal/asn1/...`
- Tests validating graceful disconnect behavior: `src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java`

```mermaid
graph TB
    Client["Application Code"] --> Builder["ConnectionBuilder<br/>TcpConnectionBuilder / SerialConnectionBuilder"]
    Builder --> Settings["Settings<br/>Settings / TcpSettings / HdlcSettings / SerialSettings"]
    Builder --> SessionLayer["SessionLayer<br/>HdlcLayer / WrapperLayer"]
    SessionLayer --> Transport["TransportLayer<br/>TcpLayer / UdpLayer / HDLC"]
    Builder --> Connection["DlmsConnection<br/>DlmsLnConnection / DlmsSnConnection"]
    Connection --> Protocol["COSEM / ACSE Types"]
    Connection --> ResponseQueue["ResponseQueue / APduBlockingQueue"]
```

**Diagram sources** 
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [DlmsConnection.java:1-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L1094)

**Section sources**
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

## Core Components
- `ConnectionBuilder<T>`: Base builder for configuring system title, challenge length, client ID, logical device ID, security suite, referencing method, raw message listener, and HDLC parameters. Provides `buildConnection()` which instantiates a `DlmsConnection`, calls `connect()`, and closes it on failure.
- `TcpConnectionBuilder`: Builds TCP or UDP wrapper sessions or HDLC over IP with `WrapperLayer`/`TcpLayer`/`UdpLayer`/`HdlcLayer`.
- `SerialConnectionBuilder`: Builds HDLC over serial ports, optionally using IEC 62056-21 mode E handshake.
- `DlmsConnection`: Abstract base for all DLMS connections. Manages ACSE AARQ/AARE, DLMS Initiate Request/Response, HLS authentication, APDU encoding/decoding, response queues, event notification dispatch, and graceful release via RLRE.
- `DlmsLnConnection` and `DlmsSnConnection`: Concrete implementations for logical-name and short-name addressing, respectively. They implement `get()`, `set()`, `action()` behaviors and HLS method invocation for short-name scenarios.
- `Settings` hierarchy: Centralizes connection parameters such as system title, challenge length, response timeout, client/logical/physical device IDs, security suite, raw message listener, HDLC information length, and selective access validation flag.

**Section sources**
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [DlmsConnection.java:1-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L1094)
- [DlmsLnConnection.java:1-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L719)
- [DlmsSnConnection.java:1-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L670)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

## Architecture Overview
The connection lifecycle follows these phases:

1. **Configuration**: Application configures a builder with network/serial parameters, security suite, and DLMS options.
2. **Construction**: Builder creates a `SessionLayer` (HDLC or Wrapper over TCP/UDP), then builds a `DlmsConnection` subclass (`DlmsLnConnection` or `DlmsSnConnection`).
3. **Association Establishment**: `connect()` performs ACSE AARQ/AARE and DLMS Initiate Request/Response exchanges, negotiates conformance, PDU size, and optional HLS authentication.
4. **Operational Use**: Application invokes get/set/action operations. Responses are queued and matched by invoke ID/priority.
5. **Event Handling**: Unsolicited events and data notifications are dispatched to registered listeners.
6. **Graceful Disconnection**: `disconnect()` sends an RLRE request and waits for RLRE response before cleanup.
7. **Resource Cleanup**: `close()` releases the underlying session layer.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "ConnectionBuilder"
    participant Conn as "DlmsConnection"
    participant SL as "SessionLayer"
    participant TL as "TransportLayer"
    participant Server as "DLMS Server"

    App->>Builder: Configure settings
    Builder->>SL: Build session layer
    Builder->>Conn: New connection instance
    Builder->>Conn: connect()
    Conn->>SL: startListening(listener)
    Conn->>TL: Send AARQ + InitiateRequest
    TL-->>Server: Network transport
    Server-->>TL: AARE + InitiateResponse
    TL-->>Conn: Decoded APDU
    Conn->>Conn: Validate, negotiate features/PDU size
    Conn->>Conn: HLS authentication (if configured)
    Conn-->>Builder: Connected
    Builder-->>App: Return connected connection

    App->>Conn: get()/set()/action()
    Conn->>SL: Send COSEM PDU
    SL-->>Conn: Response queued
    Conn-->>App: Result

    App->>Conn: disconnect()
    Conn->>SL: Send RLRE
    SL-->>Conn: RLRE response
    Conn->>Conn: close()
    Conn-->>App: Closed
```

**Diagram sources**
- [ConnectionBuilder.java:300-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L300-L472)
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsConnection.java:850-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L850-L1094)
- [TcpConnectionBuilder.java:120-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L187)

## Detailed Component Analysis

### Connection State Machine
The connection lifecycle can be modeled as a finite-state machine:

```mermaid
stateDiagram-v2
    [*] --> Configured : "Builder configured"
    Configured --> Constructing : "build()"
    Constructing --> Establishing : "connect()"
    Establishing --> Negotiating : "AARQ/AARE + InitiateReq/Resp"
    Negotiating --> Authenticating : "HLS flow (optional)"
    Authenticating --> Established : "Auth success or no auth"
    Established --> Using : "get()/set()/action()"
    Using --> Established : "operation completes"
    Established --> Disconnecting : "disconnect()"
    Disconnecting --> Closing : "RLRE sent"
    Closing --> Closed : "close() completed"
    Established --> Error : "I/O error / exception"
    Error --> Closing : "close() called"
    Error --> Closed : "closed"
```

Key transitions:

- `Configured → Constructing`: Builder builds session layer and connection instance.
- `Constructing → Establishing`: `connect()` starts listener and sends AARQ + InitiateRequest.
- `Establishing → Negotiating`: AARE received; InitiateResponse parsed; features and PDU size negotiated.
- `Negotiating → Authenticating`: If HLS mechanism is configured, client/server challenges exchanged.
- `Authenticating → Established`: Authentication verified or not required.
- `Established → Using`: Normal operations proceed.
- `Established → Disconnecting`: Graceful shutdown initiated.
- `Disconnecting → Closing`: RLRE request sent; waiting for RLRE response.
- `Closing → Closed`: Underlying session layer closed.
- `Established/Error → Closing/Closed`: Errors trigger cleanup.

**Diagram sources**
- [ConnectionBuilder.java:300-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L300-L472)
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsConnection.java:850-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L850-L1094)

**Section sources**
- [ConnectionBuilder.java:300-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L300-L472)
- [DlmsConnection.java:500-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L1094)

### ACSE Layer Initialization and DLMS Initiate Exchange
ACSE and DLMS association setup occurs inside `connect()`:

- Start listening for incoming data via `sessionLayer.startListening(...)`.
- Build AARQ with application context name and optional authentication mechanism.
- For HLS mechanisms (MD5, SHA1, SHA256, GMAC), generate a client-to-server challenge and include calling AP title.
- Wrap AARQ and COSEM InitiateRequest into a single APDU and send over the session layer.
- Wait for a response APDU, retrying up to three times on timeout.
- Validate that the response contains AARE and COSEM InitiateResponse.
- Update negotiated features, max PDU size, and buffer capacity.
- If HLS is configured, perform steps 3 and 4 of HLS authentication.

```mermaid
flowchart TD
    Start([Connect Entry]) --> StartListener["Start session layer listener"]
    StartListener --> BuildAARQ["Build AARQ with context name and mechanism"]
    BuildAARQ --> AuthMech{"Authentication mechanism?"}
    AuthMech -->|NONE/LOW/ABSENT| NoChallenge["No challenge or low auth"]
    AuthMech -->|HLS MD5/SHA1/SHA256/GMAC| GenerateChallenge["Generate client-to-server challenge"]
    GenerateChallenge --> SetAPTitle["Set calling AP title"]
    SetAPTitle --> SendInit["Send AARQ + InitiateRequest"]
    NoChallenge --> SendInit
    SendInit --> WaitForResponse["Wait for response APDU with retries"]
    WaitForResponse --> ValidateAARE{"AARE present?"}
    ValidateAARE -->|No| FailAARE["Throw connection establish error"]
    ValidateAARE -->|Yes| ParseInitResp["Parse InitiateResponse"]
    ParseInitResp --> Negotiate["Negotiate features and PDU size"]
    Negotiate --> HLSFlow{"HLS enabled?"}
    HLSFlow -->|Yes| HLSSteps["Perform HLS steps 3 and 4"]
    HLSFlow -->|No| Ready["Connection ready"]
    HLSSteps --> VerifyAuth{"Auth verified?"}
    VerifyAuth -->|No| FailAuth["Throw authentication error"]
    VerifyAuth -->|Yes| Ready
    FailAARE --> End([Connect Exit])
    FailAuth --> End
    Ready --> End
```

**Diagram sources**
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsConnection.java:850-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L850-L1094)

**Section sources**
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsConnection.java:850-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L850-L1094)

### Security Suite Selection and Authentication Flows
Security configuration is provided via `SecuritySuite` and accessed through `Settings.securitySuite()`. Supported authentication mechanisms include:

- NONE
- LOW
- HLS2_MD5
- HLS3_SHA1
- HLS4_SHA256
- HLS5_GMAC

During AARQ, the mechanism is included if not ABSENT. For HLS mechanisms:

- Client generates a random challenge of configurable length.
- Client sets calling AP title using its system title.
- On receiving AARE, the server’s responding AP title and authentication value are used.
- Steps 3 and 4 of HLS involve processing server challenge, invoking a server method to authenticate, comparing frame counters, and verifying mutual authentication.
- Failure during HLS results in `FatalJDlmsException` with appropriate fault classification.

```mermaid
classDiagram
    class SecuritySuite {
        +getAuthenticationMechanism()
        +getEncryptionMechanism()
    }
    class Settings {
        +securitySuite()
        +challengeLength()
        +systemTitle()
    }
    class DlmsConnection {
        +connect()
        -hlsProcessorFor(mechanism)
        -processInitResponse(hlsSecretProcessor, clientToServerChallenge, responseAPDU)
        -hls5Connect(hlsSecretProcessor, clientToServerChallenge, aare)
        -callHls5Auth(processedChallenge)
    }
    class HlsSecretProcessor {
        +process(challenge, suite, systemTitle, frameCounter)
    }

    Settings --> SecuritySuite : "provides"
    DlmsConnection --> Settings : "reads"
    DlmsConnection --> HlsSecretProcessor : "selects processor"
```

**Diagram sources**
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsConnection.java:850-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L850-L1094)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

**Section sources**
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsConnection.java:850-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L850-L1094)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

### Operational Operations and Response Matching
Once established, operations use `send(COSEMpdu)` which:

- Clears the response queue.
- Encodes the APDU with optional encryption and frame counter.
- Sends over the session layer and polls the response queue with retries.
- Matches responses by invoke ID and priority, allowing for correct ordering even when multiple requests are outstanding.
- Dispatches exceptions or service errors to the appropriate queue so callers receive meaningful errors.

Invoke IDs wrap modulo 16 and combine priority flags. When logical-name referencing is used, extra logic ensures the previous invoke ID is consumed before returning the next response.

```mermaid
flowchart TD
    OpStart([Operation Entry]) --> ClearQueue["Clear response queue"]
    ClearQueue --> Encode["Encode APDU with encryption if enabled"]
    Encode --> Send["Send over session layer"]
    Send --> Poll["Poll response queue with retries"]
    Poll --> MatchId{"Invoke ID matches?"}
    MatchId -->|No| ConsumePrev["Consume previous invoke ID response"]
    ConsumePrev --> Poll
    MatchId -->|Yes| Decode["Decode response type"]
    Decode --> Dispatch["Dispatch result or exception"]
    Dispatch --> OpEnd([Operation Exit])
```

**Diagram sources**
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)

**Section sources**
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)

### Graceful Disconnection and Resource Cleanup
`disconnect()` performs a graceful release:

- Constructs a Release Request (RLRQ) with reason NORMAL.
- Encodes and sends the RLRE over the session layer.
- Waits for the server’s RLRE response, retrying up to three times on timeout.
- Throws `ResponseTimeoutException` if no response arrives.
- In all cases, `close()` is invoked in a finally block to ensure cleanup.

`close()` simply delegates to `sessionLayer.close()`. There is no explicit `isConnected()` or `isClosed()` API in `DlmsConnection`; clients should track their own connection state based on successful construction and absence of errors, or rely on exceptions indicating broken connections.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Conn as "DlmsConnection"
    participant SL as "SessionLayer"

    App->>Conn: disconnect()
    Conn->>Conn: Build RLRQ with reason NORMAL
    Conn->>SL: Send RLRE
    SL-->>Conn: Receive RLRE response
    Conn->>Conn: close()
    Conn->>SL: close()
    Conn-->>App: Return
```

**Diagram sources**
- [DlmsConnection.java:200-500](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L500)
- [GracefulDisonnectTest.java:1-142](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java#L1-L142)

**Section sources**
- [DlmsConnection.java:200-500](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L500)
- [GracefulDisonnectTest.java:1-142](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java#L1-L142)

### Event Listener Integration
jDLMS supports two kinds of event-related integration:

1. **Unsolicited Event Notifications**: Applications register an `EventNotificationListener` via `setEventNotificationListener(...)`. Incoming EVENT_NOTIFICATION_REQUEST, INFORMATIONREPORTREQUEST, and DATA_NOTIFICATION PDUs are decoded and dispatched to the listener.
2. **Raw Message Logging**: Applications can set a `RawMessageListener` via builder configuration to capture raw byte arrays for both incoming and outgoing messages. This aids debugging but adds overhead.
3. **DLMS Event Listener Interface**: `DlmsEventListener` defines callbacks for remote station events and connection closure due to I/O exceptions. While `DlmsConnection` internally uses `SessionLayerListener` for transport-layer events, applications can integrate higher-level monitoring by observing exceptions and connection states at the application level.

```mermaid
classDiagram
    class DlmsConnection {
        +setEventNotificationListener(listener)
        -processEventPdu(pdu)
    }
    class EventNotificationListener {
        +onEventNotification(time, address, data)
        +onInformationReport(time, variableName, value)
        +onDataNotification(time, invokeIdAndPriority, data)
    }
    class RawMessageListener {
        +messageCaptured(rawMessageData)
    }
    class DlmsEventListener {
        +onEventReceived(event)
        +connectionClosed(exception)
    }

    DlmsConnection --> EventNotificationListener : "dispatches"
    DlmsConnection --> RawMessageListener : "logs raw bytes"
    DlmsEventListener <.. DlmsConnection : "application-level integration"
```

**Diagram sources**
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

**Section sources**
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

### Logical-Name vs Short-Name Connections
- `DlmsLnConnection`: Implements logical-name addressing semantics. Supports GET list operations, block transfer for large responses, and HLS method invocation via Association Ln Method.
- `DlmsSnConnection`: Implements short-name addressing semantics. Uses SN object mapping and specialized constants for association object lists and HLS methods. It handles Read/Write responses and block transfers differently than LN mode.

Both subclasses inherit connection lifecycle management from `DlmsConnection` and override operational behaviors while sharing association, security, and event handling logic.

```mermaid
classDiagram
    class DlmsConnection {
        <<abstract>>
        +connect()
        +disconnect()
        +close()
        +changeClientGlobalAuthenticationKey(key)
        +changeClientGlobalEncryptionKey(key)
        +setEventNotificationListener(listener)
        #send(pdu)
        #invokeIdAndPriorityFor(priority)
        #newInitReq()
    }
    class DlmsLnConnection {
        +get(priority, params)
        +set(priority, params)
        +action(priority, params)
        #createGetPdu(id, params)
        #readBlocksGet(response)
    }
    class DlmsSnConnection {
        +get(highPriority, params)
        -sendPollRead(pdu)
        -convertReadResponseToGetResult(data)
    }
    DlmsLnConnection --|> DlmsConnection
    DlmsSnConnection --|> DlmsConnection
```

**Diagram sources**
- [DlmsConnection.java:1-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L1094)
- [DlmsLnConnection.java:1-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L719)
- [DlmsSnConnection.java:1-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L670)

**Section sources**
- [DlmsLnConnection.java:1-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L719)
- [DlmsSnConnection.java:1-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L670)

## Dependency Analysis
The following diagram shows key dependencies among connection lifecycle components:

```mermaid
graph LR
    ConnectionBuilder --> TcpConnectionBuilder
    ConnectionBuilder --> SerialConnectionBuilder
    ConnectionBuilder --> DlmsLnConnection
    ConnectionBuilder --> DlmsSnConnection
    TcpConnectionBuilder --> Settings
    SerialConnectionBuilder --> Settings
    DlmsConnection --> Settings
    DlmsConnection --> SessionLayer
    SessionLayer --> TransportLayer
    DlmsLnConnection --> DlmsConnection
    DlmsSnConnection --> DlmsConnection
```

**Diagram sources**
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [DlmsConnection.java:1-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L1094)

**Section sources**
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [DlmsConnection.java:1-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L1094)

## Performance Considerations
- **Response Timeout**: Tune `responseTimeout` in builder settings to balance responsiveness and resilience against slow devices. Zero disables timeouts and blocks indefinitely.
- **PDU Size Negotiation**: After receiving InitiateResponse, the client updates its buffer to match the server’s maximum receive PDU size. Ensure your application does not send oversized GET requests; otherwise, LN mode may split or raise a non-fatal exception.
- **Encryption Overhead**: Enabling encryption increases CPU usage and requires careful key management. Disable encryption only in trusted environments.
- **Raw Message Listener**: Enable only for debugging; it incurs extra computation and memory allocation per message.
- **Frame Counter Replay Guard**: Each connection maintains a fresh replay guard to protect against replay attacks. Do not reuse connections across unrelated security contexts.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remedies:

- **Association Timeout**: If AARE or InitiateResponse is not received within the configured timeout, a connection establish error is thrown. Check network connectivity, server availability, and correct port/address configuration.
- **Authentication Failure**: HLS mismatch, wrong system title, incorrect challenge length, or tampered keys will cause authentication errors. Verify security suite configuration and keys.
- **Disconnect Timeout**: If the server does not respond to RLRE within the timeout, `disconnect()` throws a timeout exception. Retry after ensuring the server is reachable.
- **I/O Errors During Listening**: Exceptions in the session layer propagate to the response queue or incoming APDU queue. Applications should catch `IOException`, `FatalJDlmsException`, and `ResponseTimeoutException` to recover or log diagnostics.
- **Memory Leaks**: Always call `close()` after use. Builder’s `buildConnection()` attempts to close the connection if `connect()` fails, but application code must still close successfully constructed connections.

Validation references:

- Graceful disconnect behavior is validated by tests that construct RLRE sequences and assert expected reasons.

**Section sources**
- [DlmsConnection.java:200-500](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L500)
- [DlmsConnection.java:500-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L500-L850)
- [DlmsConnection.java:850-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L850-L1094)
- [GracefulDisonnectTest.java:1-142](file://src/test/java/org/openmuc/jdlms/GracefulDisonnectTest.java#L1-L142)

## Conclusion
The jDLMS connection lifecycle is centered around a builder-driven configuration model and a robust `DlmsConnection` implementation that handles ACSE association, DLMS initiate negotiation, HLS authentication, operational request/response matching, event dispatch, and graceful release. Applications should:

- Configure builders carefully for transport, session, and DLMS parameters.
- Handle association and authentication failures explicitly.
- Monitor unsolicited events and raw messages for debugging.
- Manage connection state externally and always close connections.
- Avoid automatic reconnection within the library itself; instead, implement retry policies at the application layer based on observed exceptions.

[No sources needed since this section summarizes without analyzing specific files]