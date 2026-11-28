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

# Connection Lifecycle and Events

<cite>
**Referenced Files in This Document **
- [ServerConnectionListener.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java)
- [ServerConnectionInfo.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java)
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [ConnectionRegistry.java](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java)
- [ServerConnectionData.java](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java)
- [Association.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java)
- [InitialMessageProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java)
- [AssociationMessenger.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java)
- [ServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java)
- [TcpServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java)
- [ServerTcpLayer.java](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java)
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
This document explains how jDLMS servers manage the complete DLMS connection lifecycle and event handling. It covers TCP connection acceptance, DLMS association negotiation, security authentication, client disconnection, and event-driven monitoring through `ServerConnectionListener`. The primary runtime objects are:

- `Association`: represents one established DLMS association with its session layer, security context, logical device identity, and message routing.
- `ServerConnectionData`: holds per-connection state such as client ID, logical device ID, frame counter, replay guard, security suite, and PDU size limits.
- `ConnectionRegistry`: a global registry of active associations used for broadcasting event notifications by logical device.
- `ServerConnectionListener` and `ServerConnectionInfo`: the public API for receiving connection lifecycle events.
- `ServerTcpLayer`, `DlmsServer`, `InitialMessageProcessor`, and `AssociationMessenger`: supporting layers that accept TCP connections, run association state machines, encode/decode APDUs, and handle security.

The server is designed around an event-driven model: when a connection opens, negotiates association parameters, authenticates, processes requests, or closes, listeners can be notified so applications can monitor health, enforce policy, or react to client behavior.

## Project Structure
The server-side DLMS implementation lives under `src/main/java-server/org/openmuc/jdlms`. The most relevant parts for connection lifecycle and events are:

- Public server API and configuration:
  - `DlmsServer`: top-level physical device server, exposes start/close/shutdown and event/data-notification push APIs.
  - `ServerSettings`, `TcpServerSettings`: server configuration including timeouts, maximum clients, and listener.
  - `ServerConnectionListener`, `ServerConnectionInfo`: public event interfaces.

- Association and request processing:
  - `Association`: runs per-connection DLMS association logic, request dispatch, cleanup, and listener notification.
  - `InitialMessageProcessor`: parses AARQ/InitiateRequest, performs HLS challenge/response authentication, and sets up security context.
  - `AssociationMessenger`: encodes/decodes APDUs, manages encryption, frame counters, and PDU size checks.

- Transport and registry:
  - `ServerTcpLayer`: accepts TCP sockets, enforces maximum concurrent connections, and delegates each socket to an `Association`.
  - `ConnectionRegistry`: thread-safe map from connection ID to `Association`, plus queries by logical device.
  - `ServerConnectionData`: mutable per-connection data transferred across components.

```mermaid
graph TB
    Client["DLMS Client"] --> Tcp["ServerTcpLayer<br/>TCP acceptor"]
    Tcp --> Assoc["Association<br/>per-connection runner"]
    Assoc --> Init["InitialMessageProcessor<br/>AARQ + authenticate"]
    Assoc --> Messenger["AssociationMessenger<br/>encode/decode APDU"]
    Assoc --> Registry["ConnectionRegistry<br/>active associations"]
    Assoc --> DataDir["DataDirectoryImpl<br/>logical devices"]
    Server["DlmsServer<br/>server entry point"] --> Registry
    Listener["ServerConnectionListener<br/>connectionChanged()"] <-- Assoc
    Info["ServerConnectionInfo<br/>OPEN/CLOSED + metadata"] <-- Listener
```

**Diagram sources**
- [ServerTcpLayer.java](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java)
- [Association.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java)
- [InitialMessageProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java)
- [AssociationMessenger.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java)
- [ConnectionRegistry.java](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java)
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [ServerConnectionListener.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java)
- [ServerConnectionInfo.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java)

**Section sources**
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [ServerTcpLayer.java](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java)
- [Association.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java)
- [InitialMessageProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java)
- [AssociationMessenger.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java)
- [ConnectionRegistry.java](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java)
- [ServerConnectionListener.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java)
- [ServerConnectionInfo.java](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java)

## Core Components

### ServerConnectionListener and ServerConnectionInfo
`ServerConnectionListener` is a Java `EventListener` used to receive connection lifecycle updates. Its single callback is:

- `connectionChanged(ServerConnectionInfo connectionInfo)`

`ServerConnectionInfo` provides:

- `getClientInetAddress()`
- `getLogicalDeviceAddress()`
- `getClientId()`
- `getConnectionStatus()` returning `Status.OPEN` or `Status.CLOSED`

These interfaces expose minimal but sufficient information for monitoring and auditing. They do not expose full association internals, which keeps the event payload safe and stable.

**Section sources**
- [ServerConnectionListener.java:20-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L20-L36)
- [ServerConnectionInfo.java:20-70](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java#L20-L70)

### Association
`Association` is the central per-connection object. It implements `Runnable`, so each accepted TCP connection is processed in its own task. Responsibilities include:

- Initializing the session layer and reading the first DLMS message.
- Notifying listeners with `Status.OPEN`.
- Running initial association negotiation via `InitialMessageProcessor`.
- Setting up request processors based on logical-name or short-name referencing.
- Registering itself into `ConnectionRegistry` after successful association setup.
- Processing subsequent APDUs until a release request, error, EOF, timeout, or I/O failure occurs.
- Cleaning up by unregistering, removing the connection from the directory, closing the session layer, and notifying listeners with `Status.CLOSED`.

Important fields and methods:

- `connectionData`: mutable per-connection state.
- `associationMessenger`: APDU encoder/decoder with security support.
- `logicalDeviceId`: negotiated logical device identifier.
- `referencingMethod`: logical-name or short-name referencing.
- `sendEventNotification(COSEMpdu)`: pushes an event notification to this client.
- `startAssociation()`: main association loop.
- `isPreAuthenticationAllowed(...)`: allows HLS challenge/response and short-name association method access before authentication.
- `setUpRequestProcessors(...)`: selects LN or SN request processors.
- `initSecuritySuite(...)`: chooses the security suite from logical device restrictions.
- `notifyListener(Status)`: invokes the configured `ServerConnectionListener`.
- `sendDisconnectMessage(RLRQApdu)`: responds to client-initiated release requests.

Complexity considerations:

- Association loop reads one APDU at a time; per-request complexity depends on the selected request processor.
- Cleanup is deterministic in `finally`, ensuring registry and directory removal even on exceptions.

**Section sources**
- [Association.java:54-149](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L54-L149)
- [Association.java:151-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L151-L200)
- [Association.java:201-326](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L201-L326)

### ServerConnectionData
`ServerConnectionData` is a DTO carrying all mutable state needed during an association:

- Challenge bytes and processed challenges.
- `clientId`: client SAP.
- `logicalDeviceId`: negotiated logical device ID, initialized to `-1`.
- `serverMaxReceivePduSize`: announced server limit.
- `clientSystemTitle`: system title for encrypted sessions.
- `frameCounter`: anti-replay counter.
- `authenticated`: boolean flag indicating completed authentication.
- `clientMaxReceivePduSize`: client-announced limit.
- `securitySuite`: negotiated security suite.
- `sessionLayer`: underlying session-layer transport abstraction.
- `connectionId`: unique numeric ID assigned by the TCP layer.
- `clientReplayGuard`: per-connection replay protection guard.

Construction initializes `authenticated` to false, starts `frameCounter` at 1, and builds a default security suite.

**Section sources**
- [ServerConnectionData.java:22-79](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java#L22-L79)

### ConnectionRegistry
`ConnectionRegistry` is a static utility providing:

- `register(Long, Association)`: adds an association after successful association setup.
- `unregister(Long)`: removes it on cleanup.
- `byLogicalDevice(int)`: returns a list of associations associated with a specific logical device.

Internally it uses a `ConcurrentHashMap`, making it suitable for concurrent access from multiple association threads. The `byLogicalDevice` method scans all entries, so broadcast operations scale linearly with the number of active associations.

**Section sources**
- [ConnectionRegistry.java:22-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L22-L61)

### DlmsServer
`DlmsServer` represents a physical DLMS server device. Key responsibilities:

- Start and stop the underlying `ServerTransportLayer`.
- Provide `shutdown()` for graceful resource release.
- Broadcast event notifications to all associated clients for a given logical device:
  - `sendEventNotification(logicalDeviceId, address, data)`
  - `sendDataNotification(...)` variants.

Broadcast implementations iterate over `ConnectionRegistry.byLogicalDevice(...)` and send the appropriate COSEM PDU. Failures while sending to one client are caught and ignored so other clients still receive the notification.

**Section sources**
- [DlmsServer.java:25-120](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L25-L120)
- [DlmsServer.java:121-200](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L121-L200)

### InitialMessageProcessor
`InitialMessageProcessor` handles the first DLMS message after TCP connection establishment. It:

- Decodes the incoming APDU.
- Extracts the application context identifier.
- Looks up logical device restrictions and security suites by client ID.
- Handles unencrypted vs encrypted AARQ messages.
- Validates that the COSEM part contains an `InitiateRequest`.
- Reads client PDU size capabilities.
- Performs authentication according to `AuthenticationMechanism`:
  - `NONE`
  - `LOW`
  - HLS mechanisms: `HLS2_MD5`, `HLS3_SHA1`, `HLS4_SHA256`, `HLS5_GMAC`
- Generates server-to-client challenges for HLS flows.
- Sets `clientSystemTitle`, `processedServerToClientChallenge`, `frameCounter`, and `authenticated` appropriately.

Error conditions include invalid mechanism names, unsupported authentication mechanisms, wrong challenge lengths, missing COSEM PDUs, and unknown client IDs.

**Section sources**
- [InitialMessageProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java#L1-L200)

### AssociationMessenger
`AssociationMessenger` handles APDU encoding and decoding for an association:

- `encodeAndSend(APdu)`: encodes then sends bytes through the session layer.
- `readNextApdu()`: reads raw bytes, decodes, applies security if configured, and maintains frame counters.
- `encode(APdu)`: serializes APDUs, optionally encrypting them using the current security suite and incrementing the frame counter.
- `systemTitle()`: retrieves the logical device’s system title from the directory.
- `pduSizeTooLarge(...)`, `apduTooLarge(int)`, `getMaxMessageLength()`: help enforce client-announced PDU limits.

It reuses an internal buffer sized to accommodate large encoded PDUs and creates a per-response security suite copy when encryption is active.

**Section sources**
- [AssociationMessenger.java:20-128](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L20-L128)

### ServerSettings and TcpServerSettings
Configuration interfaces define server behavior:

- `ServerSettings`:
  - `getInactivityTimeout()`
  - `getResponseTimeout()`
  - `getMaxClients()`
  - `getConnectionListener()`
  - `getReferencingMethod()`
  - `getServerMaxReceivePduSize()`
- `TcpServerSettings` extends `ServerSettings` and adds:
  - `getTcpPort()`

These settings drive transport binding, connection limits, timeouts, listener registration, and DLMS parameter exchange.

**Section sources**
- [ServerSettings.java:20-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L20-L46)
- [TcpServerSettings.java:16-26](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java#L16-L26)

### ServerTcpLayer
`ServerTcpLayer` is the TCP transport implementation:

- Starts a `ServerSocket` on the configured port.
- Uses a single-thread executor to run the accept loop.
- Creates a cached thread pool for accepting and running associations.
- Enforces `maxPermits = getMaxClients()`; connections exceeding this limit are closed immediately.
- Wraps each socket in a `ServerSessionLayer` through `ServerSessionLayerFactory`.
- Assigns monotonically increasing `connectionId` values.
- Submits an `Association` instance to the thread pool.
- Provides `TcpSocketAccessor` for stream I/O and timeout control.
- Exposes `TcpServerConnectionInformation`, which adds the client IP address to the base connection info.

Resource cleanup closes the server socket and shuts down the executor.

**Section sources**
- [ServerTcpLayer.java:30-182](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java#L30-L182)

## Architecture Overview
The server connection lifecycle follows these phases:

1. **TCP handshake and acceptance**: `ServerTcpLayer.accept()` receives a socket, checks concurrency limits, wraps it in a session layer, assigns a connection ID, and submits an `Association`.
2. **Session initialization and OPEN event**: `Association.run()` initializes the session layer, reads the first message, and notifies listeners with `Status.OPEN`.
3. **Association negotiation**: `InitialMessageProcessor` processes AARQ and `InitiateRequest`, negotiates context identifiers, security suites, and authentication.
4. **Request dispatcher setup**: `Association.setUpRequestProcessors()` configures either logical-name or short-name request handlers.
5. **Registration**: After setup, `ConnectionRegistry.register(...)` makes the association discoverable for broadcasts.
6. **Request loop**: The association reads APDUs, dispatches them, and enforces pre-authentication rules.
7. **Release or error path**: On release request, exception, EOF, timeout, or I/O error, the association cleans up and notifies listeners with `Status.CLOSED`.

```mermaid
sequenceDiagram
    participant C as "Client"
    participant T as "ServerTcpLayer"
    participant A as "Association"
    participant S as "SessionLayer"
    participant M as "AssociationMessenger"
    participant I as "InitialMessageProcessor"
    participant R as "ConnectionRegistry"
    participant L as "ServerConnectionListener"

    C->>T: "TCP connect"
    T->>T: "Check max clients"
    T->>A: "Submit Association(sessionLayer, connectionId)"
    A->>S: "initialize()"
    A->>S: "readNextMessage()"
    A->>L: "connectionChanged(OPEN)"
    A->>I: "processInitialMessage(payload)"
    I-->>A: "AARQ / authenticated?"
    A->>M: "encodeAndSend(AARQ response)"
    A->>R: "register(connectionId, association)"
    loop "APDU processing"
        A->>M: "readNextApdu()"
        M-->>A: "COSEMpdu"
        A->>A: "dispatch request"
    end
    A->>R: "unregister(connectionId)"
    A->>L: "connectionChanged(CLOSED)"
```

**Diagram sources**
- [ServerTcpLayer.java:86-155](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java#L86-L155)
- [Association.java:66-149](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L66-L149)
- [InitialMessageProcessor.java:76-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java#L76-L200)
- [AssociationMessenger.java:38-79](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L38-L79)
- [ConnectionRegistry.java:32-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L32-L61)
- [ServerConnectionListener.java:20-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L20-L36)

## Detailed Component Analysis

### Connection Establishment Flow
The establishment flow starts at the TCP layer and ends when the association is registered.

```mermaid
flowchart TD
    Start["Accept TCP Socket"] --> CheckLimit["Check Max Clients"]
    CheckLimit -->|Exceeded| Reject["Close Socket"]
    CheckLimit -->|Within Limit| CreateSession["Create Session Layer"]
    CreateSession --> CreateAssoc["Create Association"]
    CreateAssoc --> RunAssoc["Run Association.run()"]
    RunAssoc --> InitSession["Initialize Session Layer"]
    InitSession --> ReadFirst["Read First Message"]
    ReadFirst --> NotifyOpen["Notify OPEN"]
    NotifyOpen --> ProcessInit["Process Initial Message"]
    ProcessInit --> SendAARE["Send AARQ Response"]
    SendAARE --> SetupProcessors["Setup Request Processors"]
    SetupProcessors --> Register["Register in ConnectionRegistry"]
    Register --> Loop["Enter Request Loop"]
```

**Diagram sources**
- [ServerTcpLayer.java:104-155](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java#L104-L155)
- [Association.java:66-149](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L66-L149)
- [InitialMessageProcessor.java:76-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java#L76-L200)

**Section sources**
- [ServerTcpLayer.java:86-155](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java#L86-L155)
- [Association.java:66-149](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L66-L149)

### Security Authentication Flow
Authentication is performed during initial message processing. The allowed mechanisms depend on the logical device’s security restrictions for the client ID.

```mermaid
flowchart TD
    Decode["Decode AARQ + InitiateRequest"] --> Restrictions["Lookup Restrictions by Client ID"]
    Restrictions --> Unrestricted{"No Restrictions?"}
    Unrestricted -->|Yes| AutoAuth["Set authenticated = true"]
    Unrestricted -->|No| UnknownClient{"Unknown Client ID?"}
    UnknownClient -->|Yes| Reject["Reject Association"]
    UnknownClient -->|No| Encrypted{"Encryption Required?"}
    Encrypted -->|Yes| Decrypt["Decrypt AARQ Using System Title + Frame Counter"]
    Encrypted --> ValidateInit["Validate COSEM InitiateRequest"]
    ValidateInit --> AuthMech["Match Authentication Mechanism"]
    AuthMech --> NoneAuth{"Mechanism == NONE?"}
    NoneAuth -->|Yes| AutoAuth
    NoneAuth -->|No| LowAuth{"LOW Authentication?"}
    LowAuth -->|Yes| ProcessLow["Process LOW Authentication"]
    LowAuth -->|No| HlsAuth{"HLS Authentication?"}
    HlsAuth --> GenerateChallenge["Generate Server Challenge"]
    GenerateChallenge --> SetFrameCounter["Set Frame Counter = 1"]
    SetFrameCounter --> SendResponse["Send InitiateResponse With Challenge"]
    ProcessLow --> SendResponse
    AutoAuth --> SendResponse
```

**Diagram sources**
- [InitialMessageProcessor.java:76-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java#L76-L200)
- [ServerConnectionData.java:22-79](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java#L22-L79)

**Section sources**
- [InitialMessageProcessor.java:76-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java#L76-L200)
- [ServerConnectionData.java:22-79](file://src/main/java-server/org/openmuc/jdlms/internal/ServerConnectionData.java#L22-L79)

### Event Handling Through ServerConnectionListener
Listeners are invoked in two key places:

1. Immediately after the session layer is initialized and the first message is read.
2. In the `finally` block after cleanup.

The listener notification uses `ServerConnectionInformationImpl`, populated with client ID, logical device address, and status. For TCP, the concrete implementation also exposes the client IP address.

```mermaid
classDiagram
    class ServerConnectionListener {
        +connectionChanged(connectionInfo)
    }

    class ServerConnectionInfo {
        +getClientInetAddress()
        +getLogicalDeviceAddress()
        +getClientId()
        +getConnectionStatus()
    }

    class Status {
        <<enumeration>>
        CLOSED
        OPEN
    }

    class TcpServerConnectionInformation {
        +getClientInetAddress()
    }

    class Association {
        -settings
        -serverConnectionInformation
        +run()
        -notifyListener(status)
    }

    ServerConnectionListener <.. Association : "invoked by"
    ServerConnectionInfo <.. TcpServerConnectionInformation : "implemented by"
    Status <.. ServerConnectionInfo : "returned by"
```

**Diagram sources**
- [ServerConnectionListener.java:20-36](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionListener.java#L20-L36)
- [ServerConnectionInfo.java:20-70](file://src/main/java-server/org/openmuc/jdlms/ServerConnectionInfo.java#L20-L70)
- [ServerTcpLayer.java:58-78](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java#L58-L78)
- [Association.java:286-303](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L286-L303)

**Section sources**
- [Association.java:66-90](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L66-L90)
- [Association.java:286-303](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L286-L303)
- [ServerTcpLayer.java:58-78](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java#L58-L78)

### Request Dispatch and Pre-Authentication Rules
Before authentication completes, only specific requests are allowed:

- ACTION requests are always permitted.
- READ/WRITE requests are permitted only if they use parameterized access targeting the association short-name range.

After authentication, normal request processing continues through the configured processors.

```mermaid
flowchart TD
    ReceivePdu["Receive COSEMpdu"] --> Choice{"Choice Index"}
    Choice --> Action["ACTION_REQUEST"]
    Choice --> ReadWrite{"READREQUEST or WRITEREQUEST?"}
    Action --> Allow["Allow Before Authentication"]
    ReadWrite --> Parameterized{"Parameterized Access?"}
    Parameterized -->|No| Deny["Deny Before Authentication"]
    Parameterized -->|Yes| Range{"SN Association Range?"}
    Range -->|No| Deny
    Range -->|Yes| Allow
    Allow --> Next["Continue Association Loop"]
    Deny --> Error["Throw Service Not Allowed"]
```

**Diagram sources**
- [Association.java:201-235](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L201-L235)

**Section sources**
- [Association.java:201-235](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L201-L235)

### Cleanup and Graceful Disconnection
Cleanup happens in `Association.run()`’s `finally` block:

- Unregisters from `ConnectionRegistry`.
- Removes the connection from the directory.
- Closes the session layer.
- Notifies listeners with `Status.CLOSED`.

If a client sends a release request, `sendDisconnectMessage(...)` constructs the release response, sends it, and closes the session layer.

```mermaid
flowchart TD
    End["Association.run() Exit Path"] --> Unreg["Unregister From ConnectionRegistry"]
    Unreg --> RemoveDir["Remove Connection From Directory"]
    RemoveDir --> CloseSession["Close Session Layer"]
    CloseSession --> NotifyClosed["Notify CLOSED"]
    NotifyClosed --> Done["Done"]
```

**Diagram sources**
- [Association.java:72-90](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L72-L90)
- [Association.java:305-326](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L305-L326)

**Section sources**
- [Association.java:72-90](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L72-L90)
- [Association.java:305-326](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L305-L326)

## Dependency Analysis
The main dependencies for connection lifecycle and events are:

```mermaid
graph LR
    ServerTcpLayer --> Association
    Association --> InitialMessageProcessor
    Association --> AssociationMessenger
    Association --> ConnectionRegistry
    Association --> ServerConnectionListener
    DlmsServer --> ConnectionRegistry
    ServerSettings --> ServerConnectionListener
    TcpServerSettings --> ServerSettings
```

**Diagram sources**
- [ServerTcpLayer.java:30-182](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java#L30-L182)
- [Association.java:54-149](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L54-L149)
- [InitialMessageProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java#L1-L200)
- [AssociationMessenger.java:20-128](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L20-L128)
- [ConnectionRegistry.java:22-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L22-L61)
- [DlmsServer.java:25-120](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L25-L120)
- [ServerSettings.java:20-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L20-L46)
- [TcpServerSettings.java:16-26](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java#L16-L26)

**Section sources**
- [ServerTcpLayer.java:30-182](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerTcpLayer.java#L30-L182)
- [Association.java:54-149](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L54-L149)
- [InitialMessageProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java#L1-L200)
- [AssociationMessenger.java:20-128](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L20-L128)
- [ConnectionRegistry.java:22-61](file://src/main/java-server/org/openmuc/jdlms/internal/ConnectionRegistry.java#L22-L61)
- [DlmsServer.java:25-120](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L25-L120)
- [ServerSettings.java:20-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L20-L46)
- [TcpServerSettings.java:16-26](file://src/main/java-server/org/openmuc/jdlms/settings/server/TcpServerSettings.java#L16-L26)

## Performance Considerations

### Concurrency Model
- Each accepted TCP connection runs in its own `Association` task.
- `ServerTcpLayer` uses a cached thread pool for association tasks.
- `ConnectionRegistry` uses `ConcurrentHashMap`, allowing concurrent registration and lookup.
- Broadcasting by logical device iterates all active associations, so high client counts increase broadcast cost.

Recommendations:

- Use `ServerSettings.getMaxClients()` to bound concurrent associations.
- Monitor listener execution time because listener callbacks occur during association lifecycle transitions.
- Avoid heavy work in `ServerConnectionListener.connectionChanged`; prefer asynchronous processing for expensive operations.

### Resource Limits and Backpressure
- Connections beyond `maxPermits` are rejected immediately by `ServerTcpLayer`.
- This acts as basic backpressure at the TCP accept level.
- Application-level rate limiting should consider DLMS-specific behaviors such as slow clients and long associations.

### Timeout Handling
- `ServerSettings` exposes `getInactivityTimeout()` and `getResponseTimeout()`.
- `ServerTcpLayer.TcpSocketAccessor.setTimeout(...)` applies socket-level timeouts.
- `Association.run()` catches `SocketTimeoutException`, treating it as a client being too slow.
- Ensure that application listeners and request processors respect these timeouts and avoid blocking indefinitely.

### PDU Size and Memory Usage
- `AssociationMessenger` allocates a large reusable buffer for encoding.
- `getMaxMessageLength()` derives limits from `clientMaxReceivePduSize`.
- `pduSizeTooLarge(...)` and `apduTooLarge(...)` allow early rejection of oversized responses.
- Tune `ServerSettings.getServerMaxReceivePduSize()` to balance throughput and memory consumption.

### Security Overhead
- Encryption requires creating per-response security suites and updating frame counters.
- Replay protection uses `FrameCounterReplayGuard` per connection.
- Heavy cryptographic operations should be measured and possibly offloaded where appropriate.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Connection Issues

**Client cannot associate:**
- Verify logical device restrictions and client ID mapping.
- Check that the client’s authentication mechanism matches the configured security suite.
- Confirm that challenge lengths and system titles are correct for HLS authentication.

**Association opens but fails before authentication:**
- Review pre-authentication rules: only ACTION requests and parameterized-access requests within the association short-name range are allowed.
- Ensure the client is not sending non-ACTION requests before completing the HLS challenge/response.

**Connection closes unexpectedly:**
- Check for `EOFException`, `SocketTimeoutException`, or `IOException` in association processing.
- Inspect whether the client sent a release request and whether the server responded correctly.
- Verify that cleanup removes the association from both `ConnectionRegistry` and the directory.

**Listeners not receiving events:**
- Confirm that `ServerSettings.getConnectionListener()` is set.
- Verify that `notifyListener(...)` is called with `Status.OPEN` after session initialization and `Status.CLOSED` after cleanup.
- For TCP, ensure `ServerConnectionInfo.getClientInetAddress()` is available through `TcpServerConnectionInformation`.

**Broadcast notifications fail for some clients:**
- `DlmsServer.sendEventNotification(...)` and `sendDataNotification(...)` catch `IOException` per client and continue with others.
- Treat failures as transient network issues rather than fatal server errors.

**High memory usage:**
- Investigate large PDU sizes and frequent encryption.
- Check `AssociationMessenger` buffer reuse and client PDU limits.
- Reduce `ServerSettings.getServerMaxReceivePduSize()` if clients advertise excessively large limits.

**Section sources**
- [Association.java:66-90](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L66-L90)
- [Association.java:201-235](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L201-L235)
- [Association.java:305-326](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L305-L326)
- [InitialMessageProcessor.java:76-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/InitialMessageProcessor.java#L76-L200)
- [AssociationMessenger.java:38-128](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L38-L128)
- [DlmsServer.java:61-120](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L61-L120)

## Conclusion
jDLMS server connection management centers on `Association`, which owns the per-client DLMS state machine, and `ServerConnectionListener`, which exposes connection lifecycle events to applications. `ServerTcpLayer` controls TCP acceptance and concurrency limits, `InitialMessageProcessor` negotiates association parameters and authentication, `AssociationMessenger` handles secure APDU exchange, and `ConnectionRegistry` enables logical-device-scoped broadcasts.

For production systems, configure `ServerSettings` carefully: set meaningful inactivity and response timeouts, constrain maximum clients, publish a sensible server PDU size limit, and register a robust `ServerConnectionListener`. Monitor OPEN and CLOSED events, track client identities and logical device addresses, and avoid blocking operations in listener callbacks. Under load, rely on TCP-level rejection for excess connections, enforce PDU size limits, and design event notifications to tolerate individual client failures without stopping the rest of the broadcast.