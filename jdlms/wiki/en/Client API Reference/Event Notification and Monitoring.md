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

# Event Notification and Monitoring

<cite>
**Referenced Files in This Document**
- [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java)
- [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java)
- [EventNotification.java](file://src/main/java/org/openmuc/jdlms/EventNotification.java)
- [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java)
- [RawMessageListener.java](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java)
- [RawMessageData.java](file://src/main/java/org/openmuc/jdlms/RawMessageData.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [Data_Notification.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Data_Notification.java)
- [Invoke_Id_And_Priority.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Invoke_Id_And_Priority.java)
- [InvokeIdAndPrioTest.java](file://src/test/java/org/openmuc/jdlms/InvokeIdAndPrioTest.java)
</cite>

## Update Summary
**Changes Made**
- Updated EventNotificationListener section to document the new onDataNotification callback method
- Added detailed documentation for invokeIdAndPriority bit-field semantics including self-addressed high bit, confirmation-request bit 30, and low 28 bits invoke ID
- Enhanced Data Notification flow documentation with specific implementation details
- Added backward compatibility guarantee information for the new callback interface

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
This document explains how jDLMS clients handle event notification and monitoring. It focuses on:

- Receiving DLMS protocol events through listener interfaces.
- Inspecting low-level messages for debugging using raw message listeners.
- Configuring server-initiated notifications through PushSetup.
- Understanding the EventNotification structure.
- Registration patterns, thread safety considerations, filtering strategies, and performance guidance.

The intended audience includes developers integrating jDLMS with applications that need to monitor meter alarms, consumption alerts, and communication status changes.

## Project Structure
The event and monitoring capabilities span several layers:

- Public API interfaces for event and message callbacks.
- Connection logic that decodes incoming COSEM PDUs and dispatches them to listeners.
- Session-layer transport helpers that capture raw wire data.
- Configuration builders for attaching listeners.
- Server-side push setup object that triggers event notifications.

```mermaid
graph TB
    ClientApp["Client Application"]
    Builder["ConnectionBuilder"]
    Settings["Settings"]
    Conn["DlmsConnection"]
    Hdlc["HdlcLayer"]
    Wrapper["WrapperLayer"]
    RawL["RawMessageListener"]
    EvL["EventNotificationListener"]
    EvN["EventNotification"]
    Push["PushSetup"]
    DataConv["DataConverter"]

    ClientApp --> Builder
    Builder --> Settings
    Builder --> Conn
    Conn --> Hdlc
    Conn --> Wrapper
    Hdlc --> RawL
    Wrapper --> RawL
    Conn --> EvL
    EvL --> EvN
    Push --> Conn
    Conn --> DataConv
```

**Diagram sources**
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)
- [Settings.java:48-48](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L48-L48)
- [DlmsConnection.java:670-780](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L780)
- [HdlcLayer.java:182-307](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L182-L307)
- [WrapperLayer.java:91-138](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L91-L138)
- [RawMessageListener.java:19-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L19-L38)
- [EventNotificationListener.java:28-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L28-L79)
- [EventNotification.java:18-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L18-L82)
- [PushSetup.java:32-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L32-L116)
- [DataConverter.java:457-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L457-L484)

**Section sources**
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)
- [DlmsConnection.java:670-780](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L780)
- [RawMessageListener.java:19-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L19-L38)
- [EventNotificationListener.java:28-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L28-L79)

## Core Components

### DlmsEventListener
`DlmsEventListener` is a legacy-style interface for receiving events from a remote smart meter. It provides:

- `onEventReceived(EventNotification event)`: Called when the remote station sends an event.
- `connectionClosed(IOException e)`: Called when an I/O error closes the underlying client connection.

This interface is useful when you need both event delivery and explicit connection-closed signaling at one callback site.

**Section sources**
- [DlmsEventListener.java:23-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L23-L47)

### EventNotificationListener
`EventNotificationListener` is the modern callback interface for unsolicited event notifications from the server. It supports three notification types:

- `onEventNotification(long time, AttributeAddress address, DataObject data)`: Standard DLMS event notification.
- `onInformationReport(long time, int variableName, DataObject data)`: Short-name information report with default no-op implementation.
- `onDataNotification(long time, long invokeIdAndPriority, DataObject data)`: Green Book data notification with default no-op implementation.

**Updated** The interface now includes the `onDataNotification` method for handling unsolicited data notifications (Green Book data-notification). Both `onInformationReport` and `onDataNotification` have default no-op implementations, providing backward compatibility so existing implementations only need to override the methods they care about.

The `invokeIdAndPriority` parameter in `onDataNotification` contains a packed field with specific bit semantics:
- **High bit (bit 31)**: Self-addressed flag indicating the notification is addressed to this client
- **Bit 30**: Confirmation request flag indicating whether confirmation is required
- **Low 28 bits (bits 0-27)**: Invoke ID used for request-response correlation

**Section sources**
- [EventNotificationListener.java:28-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L28-L79)

### EventNotification
`EventNotification` is a value object describing a received event:

- `attributeAddress()`: Identifies the class ID, OBIS code, and attribute ID.
- `getData()`: The new attribute value as a `DataObject`.
- `getTimestamp()`, `hasTimestamp()`: Optional timestamp supplied by the server.

Note: In some conversion paths, the timestamp may be absent or replaced by local processing time.

**Section sources**
- [EventNotification.java:18-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L18-L82)
- [DataConverter.java:457-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L457-L484)

### RawMessageListener and RawMessageData
`RawMessageListener` is a low-level inspection hook for logging or analyzing every captured message between the jDLMS client and the remote meter. Its single callback is:

- `messageCaptured(RawMessageData rawMessageData)`

`RawMessageData` exposes:

- `getMessageSource()`: Whether the message originated from the client or the server.
- `getMessage()`: Complete wire bytes.
- `getApdu()`: Parsed APDU view including ACSE and COSEM parts.
- `toString()`: Human-readable debug representation.

`RawMessageData.Apdu` exposes:

- `getCosemPdu()`: COSEM PDU view.
- `getAcsePdu()`: Raw ACSE bytes.

`RawMessageData.CosemPdu` exposes:

- `getCipheredCosemPdu()`: Encrypted COSEM payload when present.
- `getPlainCosemPdu()`: Decrypted COSEM payload when available.

**Section sources**
- [RawMessageListener.java:19-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L19-L38)
- [RawMessageData.java:22-199](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L22-L199)
- [RawMessageData.java:201-265](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L201-L265)

### PushSetup
`PushSetup` represents the simplified DLMS push setup object (COSEM interface class 40). It allows the server to read configured attributes and send event notifications to connected clients.

Key behaviors:

- Default OBIS instance identifier.
- Attribute 2 holds the push object list.
- Method 1 (`push`) reads each listed attribute and broadcasts an event notification to all associated connections.
- It builds an `EVENT_NOTIFICATION_Request` and uses the connection registry to deliver it.

Important limitations noted in the source:

- The descriptor format is simplified to three elements.
- Transport security attributes are not modeled.

**Section sources**
- [PushSetup.java:32-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L32-L116)

## Architecture Overview

The event flow has two main directions:

1. **Server-initiated event notifications**: The server sends DLMS event-related PDUs; `DlmsConnection` decodes them and invokes `EventNotificationListener`.
2. **Low-level message inspection**: Transport and session layers construct `RawMessageData` and call `RawMessageListener`.

```mermaid
sequenceDiagram
    participant Meter as "Remote Meter"
    participant Conn as "DlmsConnection"
    participant Layer as "Session Layer"
    participant Raw as "RawMessageListener"
    participant App as "Application Listener"

    Meter->>Conn: "Incoming DLMS PDU"
    Conn->>Layer: "Decode PDU"
    Layer->>Raw: "messageCaptured(raw)"
    Raw-->>Layer: "Return"
    Conn->>Conn: "Dispatch EVENT_NOTIFICATION_REQUEST<br/>INFORMATIONREPORTREQUEST<br/>DATA_NOTIFICATION"
    Conn->>App: "onEventNotification / onInformationReport / onDataNotification"
```

**Diagram sources**
- [DlmsConnection.java:670-780](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L780)
- [DlmsConnection.java:995-1045](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L995-L1045)
- [HdlcLayer.java:182-307](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L182-L307)
- [WrapperLayer.java:91-138](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L91-L138)

## Detailed Component Analysis

### Event Notification Flow
When the client receives an unsolicited DLMS PDU, `DlmsConnection` identifies the PDU type and routes it:

- `EVENT_NOTIFICATION_REQUEST`: Converts the COSEM attribute descriptor and value into an `EventNotification` and calls `EventNotificationListener.onEventNotification`.
- `INFORMATIONREPORTREQUEST`: Parses variable names and values and calls `EventNotificationListener.onInformationReport`.
- `DATA_NOTIFICATION`: Parses date-time, invoke ID/priority, and optional data and calls `EventNotificationListener.onDataNotification`.

**Updated** The DATA_NOTIFICATION handling now extracts the complete `long_invoke_id_and_priority` field from the `Data_Notification` structure and passes it directly to the `onDataNotification` callback, preserving the full bit-field semantics for application processing.

```mermaid
flowchart TD
    Start(["Incoming COSEM PDU"]) --> CheckType{"PDU Type?"}
    CheckType -->|EVENT_NOTIFICATION_REQUEST| DecodeEvent["Decode descriptor and value"]
    CheckType -->|INFORMATIONREPORTREQUEST| DecodeInfo["Parse variable access specs and values"]
    CheckType -->|DATA_NOTIFICATION| DecodeData["Parse date-time, invoke ID, body"]
    DecodeEvent --> DispatchEvent["Call onEventNotification(time, address, data)"]
    DecodeInfo --> DispatchInfo["Call onInformationReport(time, variableName, data)"]
    DecodeData --> ParseInvokeId["Extract invokeIdAndPriority field"]
    ParseInvokeId --> DispatchData["Call onDataNotification(time, invokeIdAndPriority, data)"]
    DispatchEvent --> End(["Listener returns"])
    DispatchInfo --> End
    DispatchData --> End
```

**Diagram sources**
- [DlmsConnection.java:670-780](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L780)
- [DlmsConnection.java:995-1045](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L995-L1045)

**Section sources**
- [DlmsConnection.java:670-780](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L780)
- [DlmsConnection.java:995-1045](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L995-L1045)

### Callback Registration Patterns

#### Registering Event Notifications
Use `DlmsConnection.setEventNotificationListener(EventNotificationListener)` to receive unsolicited events. Implement only the notification types your application cares about. Due to the default no-op implementations for `onInformationReport` and `onDataNotification`, existing implementations remain compatible without modification.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Conn as "DlmsConnection"
    participant Listener as "EventNotificationListener"

    App->>Conn: "setEventNotificationListener(listener)"
    Note over Conn: "Stores listener reference"
    Conn->>Listener: "onEventNotification(...) / onInformationReport(...) / onDataNotification(...)"
```

**Diagram sources**
- [DlmsConnection.java:670-715](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L715)
- [EventNotificationListener.java:28-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L28-L79)

#### Registering Raw Message Inspection
Attach a raw message listener through the connection builder:

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "ConnectionBuilder"
    participant Conn as "DlmsConnection"
    participant Raw as "RawMessageListener"

    App->>Builder: "setRawMessageListener(listener)"
    Builder-->>Conn: "Create settings with listener"
    Conn->>Raw: "messageCaptured(rawMessageData)"
```

**Diagram sources**
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)
- [Settings.java:48-48](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L48-L48)
- [DlmsConnection.java:820-840](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L820-L840)
- [DlmsConnection.java:1009-1015](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1009-L1015)

**Section sources**
- [DlmsConnection.java:670-715](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L715)
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)

### PushSetup Configuration for Server-Initiated Notifications
`PushSetup` is used by server-side components to configure which attributes should trigger event notifications. When its `push` method runs:

1. It validates the push object list.
2. For each entry, it resolves the logical device and attribute address.
3. It reads the current attribute value.
4. It constructs an `EVENT_NOTIFICATION_Request`.
5. It sends the notification to all associations belonging to the logical device.

```mermaid
flowchart TD
    Start(["PushSetup.push(params)"]) --> Validate["Validate push object list"]
    Validate --> Loop["Iterate entries"]
    Loop --> Resolve["Resolve logical device and attribute address"]
    Resolve --> Read["Read attribute value"]
    Read --> Build["Build EVENT_NOTIFICATION_Request"]
    Build --> Broadcast["Send to all associations"]
    Broadcast --> Next{"More entries?"}
    Next -->|Yes| Loop
    Next -->|No| Return(["Return null result"])
```

**Diagram sources**
- [PushSetup.java:79-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L79-L116)

**Section sources**
- [PushSetup.java:32-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L32-L116)

### EventNotification Structure
`EventNotification` encapsulates:

- Attribute address: class ID, OBIS instance, attribute ID.
- New value: typed as `DataObject`.
- Optional timestamp: may be absent or derived differently depending on the conversion path.

When converting from an `EVENT_NOTIFICATION_Request` through `DataConverter`, the implementation currently assigns local processing time rather than decoding the optional server-supplied time field. Consumers should therefore treat timestamps as best-effort metadata.

**Section sources**
- [EventNotification.java:18-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L18-L82)
- [DataConverter.java:457-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L457-L484)

### Thread Safety Considerations
The listener invocation model is straightforward:

- `DlmsConnection` stores the event notification listener reference directly.
- Incoming PDU processing invokes the listener synchronously during network processing.
- There is no internal executor or queue abstraction around listener invocation in the analyzed files.

Implications:

- Keep listener callbacks fast and non-blocking.
- Avoid heavy I/O or blocking operations inside `onEventNotification`, `onInformationReport`, or `onDataNotification`.
- If your application needs background processing, enqueue work onto a dedicated executor after minimal copying and validation.
- Be aware that exceptions thrown by listeners can propagate back into the connection processing path.

For raw message inspection:

- `RawMessageListener.messageCaptured` is also invoked from connection/session-layer processing paths.
- Do not perform expensive serialization, logging, or network operations without buffering.

**Section sources**
- [DlmsConnection.java:670-715](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L715)
- [DlmsConnection.java:995-1045](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L995-L1045)
- [HdlcLayer.java:182-307](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L182-L307)
- [WrapperLayer.java:91-138](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L91-L138)

### Event Filtering Mechanisms
jDLMS does not provide built-in server-side event filtering in the analyzed client-side classes. Filtering should be implemented in the application layer:

- In `EventNotificationListener`, inspect `AttributeAddress` and decide whether to process the event.
- Maintain subscription state per OBIS code, alarm group, or communication status domain.
- Use lightweight filters before doing expensive work such as database writes or alerting.

Example filtering ideas:

- Filter by class ID and OBIS prefix to monitor specific meters.
- Filter by attribute ID to distinguish alarms, consumption snapshots, and communication indicators.
- Throttle duplicate events within a time window.

[No sources needed since this section provides general guidance]

### Practical Monitoring Scenarios

#### Monitoring Meter Alarms
Subscribe to event notifications and filter by the alarm-related class and attribute identifiers. When an alarm event arrives:

- Extract the OBIS code and attribute ID.
- Interpret the `DataObject` according to the meter's alarm model.
- Record the event and optionally trigger alerts.

#### Monitoring Consumption Alerts
Subscribe to consumption-related attribute notifications. Typical steps:

- Track thresholds against reported consumption values.
- Debounce repeated high-consumption alerts.
- Aggregate periodic snapshots into usage reports.

#### Monitoring Communication Status Changes
Listen for communication-related attribute updates. A typical pattern:

- Detect status transitions from connected to disconnected or vice versa.
- Update application state accordingly.
- Log connection lifecycle events alongside `connectionClosed` from `DlmsEventListener` if that listener is used.

#### Handling Green Book Data Notifications
For applications requiring Green Book data-notification support:

- Override the `onDataNotification` method to handle unsolicited data notifications.
- Parse the `invokeIdAndPriority` field to determine:
  - Self-addressed notifications (high bit set)
  - Confirmation requirements (bit 30)
  - Request-response correlation (low 28 bits invoke ID)
- Process the optional `DataObject` payload based on the notification context.

**Section sources**
- [EventNotificationListener.java:63-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L63-L79)
- [DlmsConnection.java:726-736](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L726-L736)

### Debugging Techniques Using Raw Message Listeners
Enable `RawMessageListener` through `ConnectionBuilder.setRawMessageListener`. This gives you:

- Wire-level byte arrays.
- Source direction: client or server.
- APDU-level COSEM and ACSE views.
- Optionally encrypted and decrypted COSEM payloads.

Recommended debugging workflow:

1. Enable raw message logging only during diagnostics because it adds overhead.
2. Capture a failing association or unexpected event sequence.
3. Inspect `RawMessageData.MessageSource` to determine direction.
4. Examine `RawMessageData.Apdu.getCosemPdu()` to understand COSEM service type.
5. Compare plain and ciphered COSEM payloads to verify encryption behavior.
6. Correlate raw messages with higher-level events in `EventNotificationListener`.

```mermaid
flowchart TD
    Start(["Enable RawMessageListener"]) --> Capture["Capture messageCaptured"]
    Capture --> InspectSource["Check MessageSource"]
    InspectSource --> InspectApdu["Inspect Apdu COSEM and ACSE"]
    InspectApdu --> InspectPayloads["Compare Ciphered vs Plain COSEM"]
    InspectPayloads --> Diagnose["Diagnose protocol issue"]
    Diagnose --> End(["Stop raw logging in production"])
```

**Diagram sources**
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)
- [RawMessageData.java:22-199](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L22-L199)

**Section sources**
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)
- [RawMessageData.java:22-199](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L22-L199)

## Dependency Analysis

```mermaid
classDiagram
    class DlmsConnection {
        +setEventNotificationListener(listener)
        -processEventPdu(pdu)
        -newRawMessageDataBuilder()
    }
    class EventNotificationListener {
        +onEventNotification(time, address, data)
        +onInformationReport(time, variableName, data)
        +onDataNotification(time, invokeIdAndPriority, data)
    }
    class EventNotification {
        +attributeAddress()
        +getData()
        +getTimestamp()
        +hasTimestamp()
    }
    class RawMessageListener {
        +messageCaptured(rawMessageData)
    }
    class RawMessageData {
        +getMessageSource()
        +getMessage()
        +getApdu()
    }
    class ConnectionBuilder {
        +setRawMessageListener(listener)
    }
    class PushSetup {
        +push(params, connectionId)
    }
    class DataConverter {
        +convertNotiReqToNotification(pdu)
    }
    class Data_Notification {
        +long_invoke_id_and_priority
        +date_time
        +notification_body
    }

    DlmsConnection --> EventNotificationListener : "invokes"
    DlmsConnection --> DataConverter : "decodes notifications"
    EventNotificationListener --> EventNotification : "produces"
    ConnectionBuilder --> RawMessageListener : "configures"
    DlmsConnection --> RawMessageListener : "uses via settings"
    PushSetup --> DlmsConnection : "broadcasts via connection registry"
    Data_Notification --> EventNotificationListener : "provides invokeIdAndPriority"
```

**Diagram sources**
- [DlmsConnection.java:670-780](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L780)
- [EventNotificationListener.java:28-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L28-L79)
- [EventNotification.java:18-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L18-L82)
- [RawMessageListener.java:19-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L19-L38)
- [RawMessageData.java:22-199](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L22-L199)
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)
- [PushSetup.java:79-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L79-L116)
- [DataConverter.java:457-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L457-L484)
- [Data_Notification.java:24-45](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Data_Notification.java#L24-L45)

**Section sources**
- [DlmsConnection.java:670-780](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L780)
- [RawMessageListener.java:19-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L19-L38)
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)
- [PushSetup.java:79-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L79-L116)

## Performance Considerations

- Raw message listeners add computation because they construct `RawMessageData`, possibly encode hex strings, and may serialize payloads. The builder documentation explicitly warns that listening to data costs extra computation time.
- Event listener callbacks run during connection processing. Long-running handlers can delay network I/O and response handling.
- High-frequency event streams require:
  - Lightweight filtering at the boundary.
  - Asynchronous processing via bounded queues.
  - Rate limiting and deduplication.
  - Careful memory management for large payloads.
- Disable raw message logging in production unless actively diagnosing.
- Prefer selective subscriptions: register only the event types your application needs.
- Green Book data notifications may arrive frequently; implement efficient filtering and processing in `onDataNotification` to avoid performance degradation.

**Section sources**
- [ConnectionBuilder.java:270-310](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L270-L310)
- [DlmsConnection.java:995-1045](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L995-L1045)

## Troubleshooting Guide

Common issues and diagnostic steps:

1. **No event notifications received**
   - Verify that an `EventNotificationListener` is registered.
   - Confirm the server is configured to send event notifications.
   - Inspect raw messages to see whether `EVENT_NOTIFICATION_REQUEST`, `INFORMATIONREPORTREQUEST`, or `DATA_NOTIFICATION` PDUs arrive.

2. **Incorrect event attribute address**
   - Check `AttributeAddress` fields in the listener.
   - Compare the class ID, OBIS code, and attribute ID with the expected meter model.

3. **Missing or incorrect timestamps**
   - Understand that timestamps may be absent or approximate.
   - For `EventNotification`, check `hasTimestamp()` before interpreting time.
   - For `EventNotificationListener`, remember that zero indicates missing or unparseable time.

4. **Green Book data notification parsing issues**
   - Verify the `invokeIdAndPriority` bit-field interpretation.
   - Check the self-addressed bit (high bit) to ensure notifications are intended for this client.
   - Validate confirmation requirements (bit 30) for proper request-response handling.
   - Ensure the low 28-bit invoke ID matches expected correlation patterns.

5. **High CPU or latency spikes**
   - Reduce or disable raw message logging.
   - Move heavy processing out of listener callbacks.
   - Add filtering and throttling.

6. **Connection closed unexpectedly**
   - If using `DlmsEventListener`, handle `connectionClosed` and reconnect as appropriate.
   - Inspect raw messages near the failure point to identify protocol errors.

**Section sources**
- [DlmsEventListener.java:23-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L23-L47)
- [EventNotification.java:48-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L48-L82)
- [EventNotificationListener.java:28-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L28-L79)
- [DlmsConnection.java:670-780](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L780)

## Conclusion
jDLMS provides two complementary mechanisms for monitoring:

- High-level event notification through `EventNotificationListener`, suitable for application logic such as alarm handling, consumption tracking, and communication status monitoring.
- Low-level raw message inspection through `RawMessageListener`, suitable for protocol analysis and debugging.

The interface now includes comprehensive support for Green Book data notifications through the `onDataNotification` callback, providing full access to the invoke ID and priority bit-field for advanced request-response correlation and notification addressing.

For reliable operation under load:

- Keep listeners efficient.
- Apply filtering early.
- Use asynchronous processing for heavy work.
- Disable raw logging in normal operation.
- Treat timestamps as best-effort metadata.
- Handle Green Book data notifications efficiently with proper bit-field parsing.

Server-initiated notifications can be driven by configuring `PushSetup` on the server side, which causes the server to broadcast selected attribute changes as DLMS event notifications to connected clients.