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

# Event Notifications

<cite>
**Referenced Files in This Document**
- [EventNotification.java](file://src/main/java/org/openmuc/jdlms/EventNotification.java)
- [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java)
- [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java)
- [DataObject.java](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java)
- [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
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
This document explains the jDLMS event notification system from a client and server perspective. It covers how meters push real-time events, how clients register listeners, how different event types are modeled and processed, and how to integrate these mechanisms with business logic and monitoring systems. The focus is on:
- Real-time event notifications through DLMS/COSM event notification, short-name information reports, and Green Book data notifications.
- The older `EventNotification` and `DlmsEventListener` model used by some client flows.
- Filtering, payload handling with `DataObject`, asynchronous delivery, connection state, performance strategies, and error handling.

## Project Structure
The event notification system spans public API classes and internal ASN.1 processing:
- Public APIs: `EventNotification`, `DlmsEventListener`, `EventNotificationListener`, `DataObject`.
- Server-side push setup: `PushSetup`.
- Client-side reception and dispatch: `DlmsConnection`.
- Data conversion utilities: `DataConverter`.

```mermaid
graph TB
  subgraph "Client"
    A["DlmsConnection<br/>receives COSEM PDUs"]
    B["EventNotificationListener<br/>application callback"]
    C["EventNotification<br/>legacy event object"]
    D["DlmsEventListener<br/>legacy listener"]
  end

  subgraph "Server"
    E["PushSetup.push()<br/>pushes attributes"]
    F["COSEMpdu / EVENT_NOTIFICATION_Request"]
  end

  subgraph "Common Types"
    G["AttributeAddress"]
    H["DataObject"]
  end

  E --> F
  F --> A
  A --> B
  A --> C
  D --> C
  C --> H
  B --> H
```

**Diagram sources**
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)
- [PushSetup.java:40-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L40-L116)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)

**Section sources**
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)

## Core Components
- `EventNotification`: Carries an attribute address, new value (`DataObject`), and optional timestamp for legacy event flows.
- `DlmsEventListener`: Legacy listener interface for receiving `EventNotification` and connection-closed errors.
- `EventNotificationListener`: Modern listener interface for unsolicited server events, including:
  - IEC 62056-53 event notifications.
  - Short-name information reports.
  - Green Book data notifications.
- `DataObject`: Strongly typed container for values (numbers, arrays, structures, octet strings, bit strings).
- `PushSetup`: Server-side push setup object that reads configured attributes and sends them as event notifications to connected clients.
- `DlmsConnection`: Client-side connection that decodes incoming COSEM PDUs and dispatches events to registered listeners.

**Section sources**
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)

## Architecture Overview
The event notification pipeline has two main paths:

1. **Server-initiated push**: The meter/server pushes events to the client via COSEM PDU types:
   - `EVENT_NOTIFICATION_REQUEST`
   - `INFORMATIONREPORTREQUEST`
   - `DATA_NOTIFICATION`

2. **Legacy event flow**: Some client code uses `EventNotification` and `DlmsEventListener`.

```mermaid
sequenceDiagram
  participant Meter as "Meter/Server"
  participant Transport as "Transport Layer"
  participant Conn as "DlmsConnection"
  participant Listener as "EventNotificationListener"

  Meter->>Transport: "EVENT_NOTIFICATION_REQUEST"
  Transport-->>Conn: "decoded COSEMpdu"
  Conn->>Conn: "processEventPdu()"
  Conn->>Listener: "onEventNotification(time, address, data)"

  Note over Meter,Listener: Similar path for INFORMATIONREPORTREQUEST and DATA_NOTIFICATION
```

**Diagram sources**
- [DlmsConnection.java:990-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L990-L1094)
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)

## Detailed Component Analysis

### EventNotification and DlmsEventListener (Legacy Model)
`EventNotification` models a single attribute change with:
- Attribute address identifying class, OBIS instance, and attribute id.
- New value wrapped in `DataObject`.
- Optional timestamp indicating when the remote station generated the event.

`DlmsEventListener` provides:
- `onEventReceived(EventNotification)`: Called for each event.
- `connectionClosed(IOException)`: Called when the underlying client connection is closed due to I/O errors.

Use this model when integrating with older client APIs or when working with code paths that construct `EventNotification` objects directly.

```mermaid
classDiagram
  class EventNotification {
    +attributeAddress()
    +getData()
    +getTimestamp()
    +hasTimestamp()
  }

  class DlmsEventListener {
    <<interface>>
    +onEventReceived(event)
    +connectionClosed(e)
  }

  class DataObject {
    <<container>>
  }

  EventNotification --> DataObject : "contains"
  DlmsEventListener --> EventNotification : "receives"
```

**Diagram sources**
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)

**Section sources**
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

### EventNotificationListener (Modern Model)
`EventNotificationListener` supports three event categories:
- `onEventNotification(long time, AttributeAddress address, DataObject data)`: IEC 62056-53 event notifications.
- `onInformationReport(long time, int variableName, DataObject data)`: Short-name information reports.
- `onDataNotification(long time, long invokeIdAndPriority, DataObject data)`: Green Book data notifications.

This interface is preferred for new integrations because it separates event types clearly and exposes metadata such as timestamps and invoke IDs.

```mermaid
flowchart TD
  Start(["Incoming COSEMpdu"]) --> Type{"PDU Type"}
  Type -->|EVENT_NOTIFICATION_REQUEST| En["onEventNotification(time, address, data)"]
  Type -->|INFORMATIONREPORTREQUEST| Ir["onInformationReport(time, variableName, data)"]
  Type -->|DATA_NOTIFICATION| Dn["onDataNotification(time, invokeIdAndPriority, data)"]
  En --> End(["Application processing"])
  Ir --> End
  Dn --> End
```

**Diagram sources**
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

**Section sources**
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)

### PushSetup: Server-Side Event Generation
`PushSetup` represents the simplified push setup object (interface class 40). Its `push` method:
- Reads the configured push object list.
- For each entry, resolves the attribute address and current value using the data directory.
- Encodes the result into an `EVENT_NOTIFICATION_Request` COSEM PDU.
- Sends the PDU to all associations belonging to the owning logical device.

```mermaid
flowchart TD
  Enter(["PushSetup.push(params)"]) --> CheckList{"Push object list valid?"}
  CheckList -->|No| Fail["Return null DataObject"]
  CheckList -->|Yes| Iterate["Iterate entries"]
  Iterate --> Resolve["Resolve class_id, obis, attribute_id"]
  Resolve --> ReadValue["Read attribute value"]
  ReadValue --> Encode["Build EVENT_NOTIFICATION_Request"]
  Encode --> Send["Send to all Associations"]
  Send --> Done(["Return null DataObject"])
```

**Diagram sources**
- [PushSetup.java:40-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L40-L116)

**Section sources**
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

### Client-Side Reception and Dispatch
`DlmsConnection` receives bytes from the session layer, decodes them into APDUs and COSEM PDUs, and routes:
- Response PDUs to the response queue.
- Unsolicited event PDUs to `processEventPdu`, which converts raw data into `DataObject` and calls the appropriate `EventNotificationListener` methods.

```mermaid
sequenceDiagram
  participant Session as "SessionLayer"
  participant Conn as "DlmsConnection"
  participant Conv as "DataConverter"
  participant L as "EventNotificationListener"

  Session->>Conn: "dataReceived(bytes)"
  Conn->>Conn: "encodeData(), decode COSEMpdu"
  Conn->>Conn: "checkForErrors()"
  Conn->>Conv: "convertDataToDataObject(...)"
  Conv-->>Conn: "DataObject"
  Conn->>L: "onEventNotification / onInformationReport / onDataNotification"
```

**Diagram sources**
- [DlmsConnection.java:990-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L990-L1094)
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)

**Section sources**
- [DlmsConnection.java:990-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L990-L1094)
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)

### DataObject Payload Processing
`DataObject` is the central payload type across both legacy and modern event flows. It wraps:
- Primitive numbers and booleans.
- Arrays and structures of nested `DataObject`s.
- Octet strings and bit strings.
- Compact arrays.

When handling events:
- Inspect `DataObject.getType()` to determine structure.
- Extract values using the appropriate getters for the target domain (e.g., numeric readings, status flags, structured alarm descriptors).
- Convert to application-specific models only after filtering and validation.

```mermaid
classDiagram
  class DataObject {
    +getType()
    +getValue()
    +newNullData()
    +newArrayData(...)
    +newStructureData(...)
    +newBoolData(...)
    +newInteger32Data(...)
    +newUInteger32Data(...)
    +newOctetStringData(...)
  }

  class EventNotification {
    +getData() DataObject
  }

  class EventNotificationListener {
    +onEventNotification(..., DataObject)
    +onInformationReport(..., DataObject)
    +onDataNotification(..., DataObject)
  }

  EventNotification --> DataObject
  EventNotificationListener --> DataObject
```

**Diagram sources**
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

**Section sources**
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

## Dependency Analysis
Key relationships:
- `DlmsConnection` depends on `EventNotificationListener` for modern event callbacks and on `DataConverter` for decoding.
- `PushSetup` constructs COSEM PDUs and relies on the connection registry to send events to associated clients.
- `EventNotification` and `DlmsEventListener` are legacy abstractions decoupled from the modern listener interface but still useful for backward compatibility.

```mermaid
graph LR
  Conn["DlmsConnection"] --> L["EventNotificationListener"]
  Conn --> Conv["DataConverter"]
  PS["PushSetup"] --> COSEM["COSEMpdu / EVENT_NOTIFICATION_Request"]
  EN["EventNotification"] --> DO["DataObject"]
  EL["DlmsEventListener"] --> EN
```

**Diagram sources**
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)
- [PushSetup.java:40-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L40-L116)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

**Section sources**
- [DlmsConnection.java:688-737](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L688-L737)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

## Performance Considerations
High-frequency events require careful design to avoid blocking the network thread and to minimize memory pressure:

- Offload work: Do not perform heavy computations inside `EventNotificationListener` callbacks. Dispatch to a background executor or an unbounded work queue bounded by backpressure.
- Avoid synchronous I/O in handlers: Do not call blocking DLMS operations from event callbacks; they can stall event delivery.
- Minimize allocations: Reuse buffers where possible; avoid unnecessary conversions from `DataObject` until needed.
- Filter early: Apply filters based on attribute address, variable name, or invocation priority before deeper processing.
- Timeouts and queues: Use timeouts for any follow-up requests triggered by events. Ensure response queues do not grow unbounded.
- Connection resilience: Treat `connectionClosed` and exceptions as signals to re-establish sessions and resynchronize state.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:

- No events received:
  - Verify that `setEventNotificationListener` is called before connecting.
  - Confirm that the server is configured to send event notifications or that the meter is pushing via its own mechanism.
  - Check that the correct event type is being handled (`onEventNotification`, `onInformationReport`, `onDataNotification`).

- Wrong or null payloads:
  - Validate `DataObject.getType()` and handle `NULL_DATA` or unexpected structures.
  - Ensure the meter’s pushed attributes match expected types.

- Connection drops during events:
  - Implement `connectionClosed` for legacy listeners and monitor `IOException` in modern listeners’ surrounding infrastructure.
  - Reconnect and resynchronize state after recovery.

- High CPU or latency spikes:
  - Move processing off the event delivery thread.
  - Add batching or throttling for high-frequency events.
  - Profile `DataObject` conversion and downstream serialization.

- Errors from malformed PDUs:
  - Handle exceptions thrown while decoding or converting data.
  - Log diagnostic information without exposing sensitive data.

**Section sources**
- [DlmsConnection.java:990-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L990-L1094)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

## Conclusion
jDLMS supports both legacy and modern event notification patterns. For new integrations, prefer `EventNotificationListener` to handle IEC 62056-53 event notifications, short-name information reports, and Green Book data notifications. Use `EventNotification` and `DlmsEventListener` for backward compatibility. Always filter and process payloads with `DataObject` efficiently, offload heavy work, manage connection state carefully, and implement robust error handling for resilient event-driven applications.

[No sources needed since this section summarizes without analyzing specific files]