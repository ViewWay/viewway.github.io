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

# Advanced Features

<cite>
**Referenced Files in This Document**   
- [SelectiveAccessDescription.java](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [EventNotification.java](file://src/main/java/org/openmuc/jdlms/EventNotification.java)
- [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java)
- [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java)
- [SnObjectInfo.java](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [SnInterfaceClassList.java](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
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

This document explains advanced jDLMS features relevant to real-time metering, fine-grained attribute access, short-name addressing, and outbound data push:

- **Selective Access**: Attribute-level filtering using `SelectiveAccessDescription` so meters return only requested sub-elements rather than entire arrays or tables.
- **Event Notifications**: Real-time handling of unsolicited events, information reports, and Green Book data notifications through `EventNotificationListener`.
- **Short Name Objects**: Optimized SN-based addressing for frequently accessed objects, discovery through the association object list, and management via `SnObjectInfo`.
- **Push Setup**: Configuration of COSEM interface class 40 to initiate outbound data pushes from meters to connected clients.
- **Protocol-Level Diagnostics**: Monitoring of DLMS protocol events using listener interfaces.
- **Advanced Operations**: Batch operations, high-frequency polling patterns, error handling strategies, scalability considerations, and connection-related behavior.

The documentation is grounded in the repository’s public API classes and internal implementation details visible in the source tree.

## Project Structure

The relevant code for these advanced features spans the top-level public API package and a few internal modules:

| Area | Responsibility | Key Files |
| --- | --- | --- |
| Selective access model | Defines attribute selection parameters used during parameterized access | [SelectiveAccessDescription.java](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java), [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java) |
| Event notification model | Carries event address, value, and optional timestamp | [EventNotification.java](file://src/main/java/org/openmuc/jdlms/EventNotification.java) |
| Event notification client API | Listener callbacks for unsolicited meter events | [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java), [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java) |
| Event dispatch | Decodes COSEM PDUs and invokes application listeners | [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java), [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java) |
| Short name support | SN object metadata, mapping, and optimized method/action/get/set calls | [SnObjectInfo.java](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java), [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java), [SnInterfaceClassList.java](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java) |
| Push setup | COSEM interface class 40 implementation for triggering outbound event notifications | [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java) |

```mermaid
graph TB
    Application["Application Code"] --> Api["Public API Classes"]
    Api --> Selective["SelectiveAccessDescription<br/>AttributeAddress"]
    Api --> Events["EventNotification<br/>EventNotificationListener"]
    Api --> Sn["SnObjectInfo<br/>DlmsSnConnection"]
    Api --> Push["PushSetup"]
    Api --> DlmsConn["DlmsConnection"]
    DlmsConn --> PduDecode["APdu Decoder"]
    DlmsConn --> EventDispatch["Event Dispatch Logic"]
    DlmsConn --> SnImpl["SN Address Resolution"]
```

**Diagram sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AttributeAddress.java:30-160](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L30-L160)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)

**Section sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)

## Core Components

### Selective Access Description

`SelectiveAccessDescription` represents an additional filter applied when accessing attributes on a smart meter. It contains:

- An access selector index in the range 0 to 255.
- A `DataObject` representing the actual filter parameter.

Its constructor validates that the selector is within the allowed range and throws an `IllegalArgumentException` otherwise. The class exposes getters for both fields.

This type is primarily used with `AttributeAddress`, which can carry an optional `SelectiveAccessDescription`. When present, the attribute request does not read the entire attribute; instead, it requests a selected subset.

Key characteristics:

| Property | Meaning |
| --- | --- |
| Selector | Indicates what kind of filtering is applied by the meter. |
| Parameter | Provides the concrete filter value associated with the selector. |
| Validation | Selector must be between 0 and 255 inclusive. |
| Usage context | Parameterized access, selective array/table reads, block or indexed access. |
| Protocol integration | Translates into COSEM parameterized access descriptors where supported. |

**Section sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AttributeAddress.java:30-160](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L30-L160)

### Attribute Address Integration

`AttributeAddress` extends the base COSEM resource descriptor and adds an optional `accessSelection` field. Constructors allow building addresses with or without selective access.

When selective access is present:

- The address carries both the target attribute and its filter specification.
- On SN connections, this becomes a parameterized variable access.
- If the connection does not negotiate parameterized access, selective access is rejected at the layer responsible for building the access specification.

**Section sources**
- [AttributeAddress.java:30-160](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L30-L160)
- [DlmsSnConnection.java:480-540](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L480-L540)

### Event Notification Model

`EventNotification` is an immutable carrier for unsolicited data received from a remote station:

| Field | Type | Purpose |
| --- | --- | --- |
| `attributeAddress()` | `AttributeAddress` | Identifies the COSEM object and attribute that changed. |
| `getData()` | `DataObject` | Holds the notified value. |
| `getTimestamp()` | `Long` | Optional generation time from the remote station. |
| `hasTimestamp()` | `boolean` | Indicates whether a usable timestamp was provided. |

There are two constructors: one without a timestamp and one with a timestamp. The no-timestamp variant delegates to the full constructor with a null timestamp.

**Section sources**
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)

### Event Notification Listener

`EventNotificationListener` defines callbacks for three kinds of unsolicited messages:

| Callback | Input | Purpose |
| --- | --- | --- |
| `onEventNotification(time, address, data)` | Millisecond time, attribute address, value | IEC 62056-53 event notification. |
| `onInformationReport(time, variableName, data)` | Millisecond time, short name, value | Short-name information report. Default implementation ignores it. |
| `onDataNotification(time, invokeIdAndPriority, data)` | Millisecond time, raw invoke ID and priority, optional value | Green Book data notification. Default implementation ignores it. |

This interface is registered through `DlmsConnection.setEventNotificationListener`.

**Section sources**
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)

### Protocol-Level Event Listener

`DlmsEventListener` is a legacy-style Java `EventListener` extension for receiving protocol-level events:

| Method | Meaning |
| --- | --- |
| `onEventReceived(EventNotification event)` | Receives decoded event notifications. |
| `connectionClosed(IOException e)` | Called when an `IOException` causes the underlying client connection to close. |

Unlike `EventNotificationListener`, this interface focuses more on transport-level lifecycle and diagnostics rather than structured callback categories.

**Section sources**
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

### Push Setup

`PushSetup` models COSEM interface class 40, version 0. Its simplified design supports:

- Attribute 2: an array of push object entries.
- Method 1: `push`, which reads listed attributes and sends them as event notifications to connected clients.

Each push object entry is represented as a structure containing:

| Element | Meaning |
| --- | --- |
| Class ID | COSEM class identifier. |
| Logical name | Six-byte OBIS code. |
| Attribute ID | Target attribute to read and notify. |

The `push` method:

1. Validates that the push object list exists and is an array.
2. Resolves the logical device ID from the active connection.
3. Iterates over push object entries.
4. Converts each entry into an `AttributeAddress`.
5. Reads the current value through the data directory.
6. Builds a COSEM event notification PDU.
7. Sends it to every association belonging to the owning logical device.
8. Skips clients whose connection failed and skips entries that cannot be read.

The class documents that it uses a simplified descriptor format compared to the Blue Book push object descriptor and does not model transport security attributes for IC 40.

**Section sources**
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

### Short Name Object Info

`SnObjectInfo` stores metadata required for short-name addressing:

| Property | Purpose |
| --- | --- |
| Base name | The SN address assigned to the COSEM object. |
| Class ID | COSEM class identifier. |
| Version | COSEM class version. |
| First method index and offset | Used for method and action calls under SN addressing. |

It also provides a static utility `retrieveLnSnMappingFrom(DlmsConnection)` that returns the current LN-to-SN mapping. This method requires the connection to be an instance of `DlmsSnConnection`; otherwise, it throws `IOException`.

**Section sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

## Architecture Overview

The advanced features integrate across several layers:

```mermaid
graph TB
    App["Application"] --> Selective["SelectiveAccessDescription + AttributeAddress"]
    App --> Events["EventNotificationListener"]
    App --> SnApi["SnObjectInfo"]
    App --> Push["PushSetup.push"]

    Selective --> SnConn["DlmsSnConnection.get/set/action"]
    Events --> DlmsConn["DlmsConnection.processEventPdu"]
    SnApi --> SnConn
    Push --> Registry["ConnectionRegistry"]
    Push --> Directory["DataDirectoryImpl"]

    DlmsConn --> Apdu["APdu.decode"]
    SnConn --> InterfaceMap["SnInterfaceClassList"]
```

**Diagram sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AttributeAddress.java:30-160](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L30-L160)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)

## Detailed Component Analysis

### Selective Access Flow

Selective access is most relevant when reading large attributes such as tables, arrays, or profile data. Instead of fetching the entire attribute, the client specifies a selector and parameter that tell the meter how to narrow the result.

```mermaid
sequenceDiagram
    participant Client as "Client"
    participant Attr as "AttributeAddress"
    participant Conn as "DlmsSnConnection"
    participant Meter as "Smart Meter"

    Client->>Attr: "Create address with SelectiveAccessDescription"
    Client->>Conn: "get(params)"
    Conn->>Conn: "buildAddressSpec(address)"
    Conn->>Meter: "ReadRequest with parameterized access"
    Meter-->>Conn: "ReadResponse with filtered data"
    Conn-->>Client: "GetResult"
```

**Diagram sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AttributeAddress.java:30-160](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L30-L160)
- [DlmsSnConnection.java:480-540](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L480-L540)

#### Implementation Details

In `DlmsSnConnection.buildAddressSpec`:

1. Resolve the `SnObjectInfo` for the target COSEM object.
2. Compute the SN-based variable name.
3. Check whether `accessSelection` is null.
   - If null, use a plain variable name.
   - If present, check that the connection negotiated parameterized access.
   - Convert the selector and parameter into COSEM `Parameterized_Access`.
4. Return the constructed `Variable_Access_Specification`.

If parameterized access is not negotiated but selective access is requested, the connection rejects the operation.

**Section sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AttributeAddress.java:30-160](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L30-L160)
- [DlmsSnConnection.java:480-540](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L480-L540)

### Event Notification Handling

The event notification path handles three message types:

1. **IEC 62056-53 event notification**: Attribute change notification.
2. **Information report**: Short-name information report.
3. **Green Book data notification**: Data notification with optional date/time and invoke ID.

```mermaid
sequenceDiagram
    participant Meter as "Smart Meter"
    participant APdu as "APdu"
    participant Connection as "DlmsConnection"
    participant Listener as "EventNotificationListener"

    Meter->>APdu: "Incoming bytes"
    APdu->>APdu: "Decode ACSE and COSEM PDU"
    APdu-->>Connection: "COSEMpdu"
    Connection->>Connection: "processEventPdu(pdu)"
    alt "EVENT_NOTIFICATION_REQUEST"
        Connection->>Listener: "onEventNotification(time, address, data)"
    else "INFORMATIONREPORTREQUEST"
        Connection->>Listener: "onInformationReport(time, variableName, data)"
    else "DATA_NOTIFICATION"
        Connection->>Listener: "onDataNotification(time, invokeIdAndPriority, data)"
    end
```

**Diagram sources**
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [APdu.java:201-400](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L400)
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

#### Processing Logic

`DlmsConnection.processEventPdu`:

- Returns early if no listener is registered.
- For `EVENT_NOTIFICATION_REQUEST`, decodes the attribute descriptor and value, then calls `onEventNotification`.
- For `INFORMATIONREPORTREQUEST`, iterates over variable access specifications and values, invoking `onInformationReport` for plain variable names.
- For `DATA_NOTIFICATION`, decodes optional date/time and invoke ID/priority, then invokes `onDataNotification`.

The listener methods receive timestamps in milliseconds since epoch, or zero/null when the server did not provide a usable timestamp.

**Section sources**
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

### Short Name Discovery and Mapping

Short name support replaces long COSEM object references with compact numeric names. `DlmsSnConnection` maintains a mapping from `ObisCode` to `SnObjectInfo`.

```mermaid
flowchart TD
    Start["SN Connection Created"] --> HasMapping{"Existing mapping provided?"}
    HasMapping -->|Yes| UseMapping["Use provided mapping"]
    HasMapping -->|No| InitMapping["Initialize empty mapping"]
    UseMapping --> FirstAccess["First attribute/method access"]
    InitMapping --> FirstAccess
    FirstAccess --> Lookup{"Mapping has object?"}
    Lookup -->|Yes| BuildSpec["Build SN variable access"]
    Lookup -->|No| LazyDiscovery["Lazy discovery via association object list"]
    LazyDiscovery --> StoreInfo["Store SnObjectInfo in mapping"]
    StoreInfo --> BuildSpec
    BuildSpec --> Request["Send ReadRequest/WriteRequest/Action"]
```

**Diagram sources**
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)
- [SnObjectInfo.java:1-140](file://src/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)

#### Mapping Initialization

`initializeLnMap`:

1. Synchronizes on the mapping to avoid concurrent initialization.
2. Reads the association object list using a special short name.
3. Parses each element into base name, class ID, version, and OBIS instance ID.
4. Stores the resulting `SnObjectInfo` in the mapping.
5. Marks the mapping as initialized.

If the association object list cannot be accessed, it raises `FatalJDlmsException`.

#### Lazy Object Discovery

For a single object lookup, `getVariableInfo` uses parameterized access against the association object list with a filter matching the requested class ID and OBIS instance ID. This avoids downloading the full mapping unless necessary.

**Section sources**
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

### Short Name Method Calls

Method calls under SN addressing are implemented by converting method identifiers into variable names derived from the base name and class-specific method offset table.

`SnInterfaceClassList` maps class ID and version pairs to default first method index and offset. For example, it includes mappings for common COSEM interface classes such as register, extended register, demand register, clock, profile generic, association SN, push setup, security setup, and others.

```mermaid
classDiagram
    class SnObjectInfo {
        +int getBaseName()
        +int getClassId()
        +int getVersion()
        +MethodIdOffsetPair getFirstMethodIdOffsetPair()
        +static Map retrieveLnSnMappingFrom(connection)
    }

    class SnInterfaceClassList {
        +static MethodIdOffsetPair firstMethodPairFor(snObjectInfo)
    }

    class DlmsSnConnection {
        -Map snObjectMapping
        +get(params)
        +set(params)
        +action(params)
        -methodVarNameFor(param, snObjectInfo, firstMethodIndexPair)
        -accessSnObjectInfo(cosemResourceDescriptor)
        -initializeLnMap()
    }

    SnInterfaceClassList --> SnObjectInfo : "uses"
    DlmsSnConnection --> SnObjectInfo : "stores and resolves"
    DlmsSnConnection --> SnInterfaceClassList : "resolves method offsets"
```

**Diagram sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

**Section sources**
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

### Push Setup Sequence

The `PushSetup.push` method simulates an outbound push initiated by the meter.

```mermaid
sequenceDiagram
    participant Client as "Connected Client"
    participant Server as "Meter Server"
    participant Push as "PushSetup"
    participant Dir as "DataDirectoryImpl"
    participant Registry as "ConnectionRegistry"
    participant Peer as "Peer Association"

    Client->>Server: "Call PushSetup.method 1"
    Server->>Push: "push(params, connectionId)"
    Push->>Dir: "Read listed attributes"
    Dir-->>Push: "Attribute values"
    Push->>Push: "Build EVENT_NOTIFICATION_REQUEST PDU"
    Push->>Registry: "Find associations by logical device"
    loop "Every connected peer"
        Push->>Peer: "sendEventNotification(pdu)"
        alt "Connection broken"
            Peer-->>Push: "IOException"
            Push->>Push: "Skip failed client"
        else "Success"
            Peer-->>Push: "Sent"
        end
    end
    Push-->>Server: "Null result"
```

**Diagram sources**
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

**Section sources**
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

## Dependency Analysis

### Public API Dependencies

| Component | Depends On | Reason |
| --- | --- | --- |
| `SelectiveAccessDescription` | `DataObject` | Carries the filter parameter. |
| `AttributeAddress` | `SelectiveAccessDescription`, `ObisCode` | Adds selective access to COSEM resource addressing. |
| `EventNotification` | `AttributeAddress`, `DataObject` | Represents a decoded event payload. |
| `EventNotificationListener` | `AttributeAddress`, `DataObject` | Application callback contract. |
| `DlmsConnection` | `EventNotificationListener`, `DataConverter`, COSEM ASN.1 types | Dispatches incoming unsolicited PDUs. |
| `SnObjectInfo` | `ObisCode`, `DlmsSnConnection`, `MethodIdOffsetPair` | Encapsulates SN metadata and mapping lookup. |
| `DlmsSnConnection` | `SnObjectInfo`, `SnInterfaceClassList`, COSEM ASN.1 types | Implements SN-based get/set/action flows. |
| `PushSetup` | `DataDirectoryImpl`, `ConnectionRegistry`, COSEM ASN.1 types | Implements COSEM IC 40 push behavior. |

```mermaid
graph LR
    SAD["SelectiveAccessDescription"] --> AA["AttributeAddress"]
    AA --> DSC["DlmsSnConnection"]
    EN["EventNotification"] --> ENL["EventNotificationListener"]
    DLMS["DlmsConnection"] --> ENL
    SOI["SnObjectInfo"] --> DSC
    SIL["SnInterfaceClassList"] --> DSC
    PS["PushSetup"] --> DIR["DataDirectoryImpl"]
    PS --> REG["ConnectionRegistry"]
```

**Diagram sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AttributeAddress.java:30-160](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L30-L160)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

**Section sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [AttributeAddress.java:30-160](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L30-L160)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [SnInterfaceClassList.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L1-L162)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

## Performance Considerations

### Selective Access Optimization

Selective access reduces network traffic and memory pressure by asking the meter to return only a subset of an attribute. This is especially useful for:

- Large arrays.
- Profile tables.
- Register tables.
- Block-accessed data.

Recommended practices:

- Prefer `AttributeAddress` with `SelectiveAccessDescription` when the meter supports parameterized access.
- Avoid reading entire large attributes when only one row or range is needed.
- Validate selectors according to the specific meter’s conformance and object definitions.

### High-Frequency Polling

For high-frequency polling:

- Use batch `get` and `set` operations when supported.
- Allow multiple references only when negotiated.
- Reuse connections where possible.
- Keep event listener processing lightweight and asynchronous.
- Avoid blocking listener callbacks; delegate heavy work to worker threads.

### Memory Management

Memory usage concerns include:

- Storing full attribute values in `DataObject`.
- Caching SN mappings per connection.
- Holding event payloads in application-side queues.

Recommendations:

- Release or reuse `DataObject` instances after processing.
- Limit queued event payloads.
- Avoid retaining unnecessary copies of large arrays.
- Use selective access to reduce payload size.

### Batch Operations

`DlmsSnConnection` optimizes batch operations:

- `get` builds a single `ReadRequest` when multiple references are allowed.
- `set` builds a single `WriteRequest` when supported.
- `action` converts method calls into parameterized reads when parameterized access is negotiated.
- If multiple references are not allowed, it falls back to individual calls.

This means performance depends heavily on negotiated conformance settings.

**Section sources**
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

## Troubleshooting Guide

### Selective Access Fails

Symptoms:

- Access selection is rejected.
- Requests fail when constructing SN-based variable access.

Likely causes:

- The connection did not negotiate parameterized access.
- The meter does not support the requested selector.
- The selector or parameter is invalid for the target attribute.

Actions:

- Verify that the connection supports parameterized access.
- Check whether the meter implements selective access for the target attribute.
- Validate the selector range 0–255.
- Consult the meter’s conformance and object documentation.

**Section sources**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [DlmsSnConnection.java:480-540](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L480-L540)

### Event Notifications Are Not Received

Symptoms:

- No `onEventNotification`, `onInformationReport`, or `onDataNotification` callbacks.

Likely causes:

- No listener is registered.
- The listener filters out unwanted events.
- The meter does not send unsolicited notifications.
- Transport errors close the connection.

Actions:

- Call `setEventNotificationListener` before expecting events.
- Implement all relevant listener methods.
- Log diagnostic information in listener callbacks.
- Handle `connectionClosed` from protocol-level listeners.

**Section sources**
- [DlmsConnection.java:670-750](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L750)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

### SN Mapping Is Missing

Symptoms:

- SN-based operations fail because an object is unknown.
- `retrieveLnSnMappingFrom` throws `IOException`.

Likely causes:

- The connection is not an SN connection.
- The association object list cannot be read.
- The object is not advertised in the meter’s SN mapping.

Actions:

- Ensure the connection is a `DlmsSnConnection`.
- Check meter association capabilities.
- Inspect whether the mapping initialization succeeded.
- Use LN addressing temporarily while diagnosing SN discovery issues.

**Section sources**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

### Push Setup Does Not Notify Clients

Symptoms:

- Calling `PushSetup.push` returns successfully, but clients do not receive event notifications.

Likely causes:

- The push object list is null or not an array.
- Some listed attributes cannot be read.
- Some client connections are broken.
- The meter’s data directory cannot resolve the target attribute.

Actions:

- Validate the push object list before calling `push`.
- Check whether listed attributes are readable.
- Inspect active connections and their health.
- Review event listener registration on the affected clients.

**Section sources**
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

## Conclusion

jDLMS provides a focused set of advanced features for real-time and efficient DLMS communication:

- `SelectiveAccessDescription` enables fine-grained attribute access, reducing bandwidth and improving responsiveness when combined with parameterized access.
- `EventNotification` and `EventNotificationListener` expose unsolicited meter events, short-name information reports, and Green Book data notifications.
- `DlmsConnection` coordinates PDU decoding and listener dispatch, while `DlmsEventListener` offers a broader protocol-level event contract.
- `SnObjectInfo` and `DlmsSnConnection` implement optimized short-name addressing, lazy mapping discovery, and efficient batch operations.
- `PushSetup` models COSEM interface class 40 behavior for initiating outbound event notifications to connected clients.

For production deployments, prioritize selective access, batch operations, and careful listener design. For large-scale metering systems, combine these techniques with robust connection lifecycle management, clear error handling, and observability around event delivery and SN mapping health.