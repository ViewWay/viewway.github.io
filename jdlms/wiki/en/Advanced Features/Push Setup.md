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

# Push Setup

<cite>
**Referenced Files in This Document**
- [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java)
- [ClientServerLnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java)
- [SnInterfaceClassList.java](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [cosem.asn](file://asn1/cosem/cosem.asn)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java)
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [Association.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java)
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
This document explains the jDLMS push setup functionality implemented by the PushSetup object. It focuses on how to configure and use the push mechanism that reads COSEM attributes from a meter and pushes them to connected clients as event notifications. The documentation covers configuration, data flow, integration points with DLMS client and server code, security considerations, monitoring, error handling, and operational guidance for reliable deployments.

The implementation provided here is a simplified version of IEC 62056-53 interface class 40: it models the push object list and the push action, but does not implement transport-security attributes or full Blue Book push descriptor variants.

## Project Structure
Push-related functionality is primarily located in:
- Public API: `org.openmuc.jdlms.PushSetup`
- Server-side registration helpers: `org.openmuc.jdlms.internal.SnInterfaceClassList`
- ASN.1 PDU model: `org.openmuc.jdlms.internal.asn1.cosem.COSEMpdu` and `asn1/cosem/cosem.asn`
- Client notification handling: `org.openmuc.jdlms.DlmsConnection`, `org.openmuc.jdlms.EventNotificationListener`
- Server-side event delivery: `org.openmuc.jdlms.DlmsServer`, `org.openmuc.jdlms.internal.association.Association`
- Integration tests demonstrating usage: `org.openmuc.jdlms.itest.ClientServerLnTest`

```mermaid
graph TB
    subgraph "Meter Logical Device"
        PS["PushSetup<br/>IC 40"]
        LD["LogicalDevice"]
    end

    subgraph "DLMS Protocol"
        ASN["COSEMpdu<br/>EVENT-NOTIFICATION"]
        ASN1["ASN.1 Definitions<br/>cosem.asn"]
    end

    subgraph "Server"
        Srv["DlmsServer"]
        Assoc["Association"]
    end

    subgraph "Client"
        Conn["DlmsConnection"]
        Listener["EventNotificationListener"]
    end

    PS --> LD
    PS --> ASN
    ASN --> ASN1
    LD --> Srv
    Srv --> Assoc
    Conn --> Listener
    Assoc --> Conn
```

**Diagram sources**
- [PushSetup.java:35-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L35-L116)
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [COSEMpdu.java:143-171](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L143-L171)
- [DlmsServer.java:96-121](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L96-L121)
- [Association.java:133-135](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L133-L135)
- [DlmsConnection.java:676-694](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L676-L694)

**Section sources**
- [PushSetup.java:35-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L35-L116)
- [SnInterfaceClassList.java:120-140](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L120-L140)
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [ClientServerLnTest.java:80-110](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L80-L110)

## Core Components
- PushSetup (IC 40): Implements the simplified push setup object. Its attribute 2 holds an array of three-element descriptors identifying target objects. Method 1 triggers reading those attributes and broadcasting them to all associated clients as event notifications.
- SnInterfaceClassList: Registers method mapping for IC 40 so the server can route method calls correctly.
- COSEMpdu and ASN.1 definitions: Model the EVENT-NOTIFICATION request used to deliver pushed values.
- DlmsConnection and EventNotificationListener: Provide the client-side listener mechanism for receiving unsolicited event notifications.
- DlmsServer and Association: Enable the server to send event notifications to currently associated clients.

Key responsibilities:
- Configuration: Populate attribute 2 with descriptors describing which attributes should be pushed.
- Execution: Invoke method 1 to read configured attributes and broadcast their current values.
- Delivery: Use DLMS event-notification messages over existing associations.

**Section sources**
- [PushSetup.java:53-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L53-L116)
- [SnInterfaceClassList.java:120-140](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L120-L140)
- [COSEMpdu.java:143-171](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L143-L171)
- [DlmsConnection.java:676-694](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L676-L694)
- [EventNotificationListener.java:25-32](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L25-L32)
- [DlmsServer.java:96-121](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L96-L121)
- [Association.java:133-135](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L133-L135)

## Architecture Overview
The push workflow is event-driven rather than outbound network-initiated. The meter’s logical device exposes PushSetup; when its method 1 is invoked, the server reads listed attributes and broadcasts their values via DLMS event notifications to every active association under that logical device. Clients receive these notifications through a registered listener.

```mermaid
sequenceDiagram
    participant Client as "DLMS Client"
    participant Connection as "DlmsConnection"
    participant Server as "DlmsServer"
    participant Push as "PushSetup"
    participant Registry as "Association Registry"
    participant Association as "Association"

    Client->>Connection: "SET attribute 2 of PushSetup"
    Client->>Connection: "ACTION method 1 of PushSetup"
    Connection->>Server: "ACTION(40, instance, 1)"
    Server->>Push: "invoke push(params)"
    Push->>Push: "read each listed attribute"
    Push->>Registry: "get associations by logical device"
    loop "for each association"
        Registry-->>Push: "Association"
        Push->>Association: "sendEventNotification(PUSH_DATA)"
    end
    Association->>Connection: "EVENT-NOTIFICATION"
    Connection->>Client: "callback(EventNotificationListener)"
```

**Diagram sources**
- [ClientServerLnTest.java:307-326](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L307-L326)
- [PushSetup.java:78-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L78-L116)
- [DlmsServer.java:96-121](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L96-L121)
- [Association.java:133-135](file://src/main/java-server/org/openmuc/jdlms/internal/association/Association.java#L133-L135)
- [DlmsConnection.java:676-694](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L676-L694)

## Detailed Component Analysis

### PushSetup Object
PushSetup is a COSEM interface object implementing a simplified form of interface class 40. It provides:
- Attribute 2: An array of structures representing push descriptors. Each structure contains:
  - Class ID
  - OBIS instance identifier (6 bytes)
  - Attribute ID
- Method 1: Trigger that reads the listed attributes and sends their values to all associated clients as event notifications.

Implementation highlights:
- Validates that attribute 2 exists and is an array.
- Resolves each descriptor into an AttributeAddress using the DataDirectory.
- Builds an EVENT-NOTIFICATION PDU per descriptor and sends it to all associations belonging to the owning logical device.
- Silently skips descriptors whose attributes cannot be accessed and ignores broken connections.

```mermaid
classDiagram
    class PushSetup {
        +String DEFAULT_OBIS
        -DataObject pushObjectList
        -DataDirectoryImpl directory
        +PushSetup(instanceId, interceptor)
        +PushSetup(instanceId)
        +push(params, connectionId) DataObject
    }

    class CosemInterfaceObject
    class DataObject
    class DataDirectoryImpl
    class AttributeAddress
    class ObisCode
    class COSEMpdu
    class EVENT_NOTIFICATION_Request
    class Association

    PushSetup --|> CosemInterfaceObject
    PushSetup --> DataObject : "reads/writes"
    PushSetup --> DataDirectoryImpl : "resolves addresses"
    PushSetup --> AttributeAddress : "builds descriptors"
    PushSetup --> ObisCode : "parses OBIS"
    PushSetup --> COSEMpdu : "creates PDU"
    PushSetup --> EVENT_NOTIFICATION_Request : "sets notification"
    PushSetup --> Association : "sends event notification"
```

**Diagram sources**
- [PushSetup.java:53-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L53-L116)
- [COSEMpdu.java:143-171](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L143-L171)

**Section sources**
- [PushSetup.java:35-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L35-L116)

### Server Registration and Method Mapping
The server uses SnInterfaceClassList to map method identifiers for supported interface classes. For PushSetup (IC 40, version 0), it maps method 1 to the appropriate internal offset, enabling ACTION requests to reach PushSetup.push().

```mermaid
flowchart TD
    Start(["Server receives ACTION"]) --> Lookup["Lookup method mapping<br/>for IC 40 v0"]
    Lookup --> Found{"Mapping found?"}
    Found -->|Yes| Dispatch["Dispatch to PushSetup.push()"]
    Found -->|No| Error["Return method error"]
    Dispatch --> End(["Processing complete"])
    Error --> End
```

**Diagram sources**
- [SnInterfaceClassList.java:120-140](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L120-L140)

**Section sources**
- [SnInterfaceClassList.java:120-140](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L120-L140)

### Client Notification Handling
Clients register an EventNotificationListener to receive unsolicited event notifications. When the server sends an EVENT-NOTIFICATION PDU, DlmsConnection invokes the listener callback with timestamp, address, and data.

```mermaid
sequenceDiagram
    participant ClientApp as "Application Code"
    participant Connection as "DlmsConnection"
    participant Listener as "EventNotificationListener"

    ClientApp->>Connection: "setEventNotificationListener(listener)"
    Note over Connection: "Register listener"
    Connection-->>Listener: "onEvent(time, address, data)"
    Listener-->>ClientApp: "handle notification"
```

**Diagram sources**
- [DlmsConnection.java:676-694](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L676-L694)
- [EventNotificationListener.java:25-32](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L25-L32)

**Section sources**
- [DlmsConnection.java:676-694](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L676-L694)
- [EventNotificationListener.java:25-32](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L25-L32)

### ASN.1 and PDU Model
The COSEMpdu model includes fields for event-notification requests and their global/dedicated ciphered variants. The ASN.1 definition declares the top-level COSEMpdu choice including event-notification-request and related types.

```mermaid
erDiagram
    COSEMPDU {
        int event_notification_request
        AxdrOctetString glo_event_notification_request
        AxdrOctetString ded_event_notification_request
    }

    COSEMPDU ||--|| EVENT_NOTIFICATION_REQUEST : "contains"
```

**Diagram sources**
- [COSEMpdu.java:143-171](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L143-L171)
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)

**Section sources**
- [COSEMpdu.java:143-171](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L143-L171)
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)

### Usage Example Flow
The integration test demonstrates:
1. Registering PushSetup on the logical device.
2. Setting attribute 2 with a descriptor for a specific COSEM object.
3. Invoking method 1 to trigger push.
4. Receiving an event notification containing the requested attribute value.

```mermaid
sequenceDiagram
    participant Test as "Integration Test"
    participant Server as "DlmsServer"
    participant Client as "DlmsConnection"

    Test->>Server: "register PushSetup(DEFAULT_OBIS)"
    Test->>Client: "SET attribute 2 of PushSetup"
    Test->>Client: "ACTION method 1 of PushSetup"
    Client-->>Test: "METHOD result SUCCESS"
    Test->>Client: "register event notification listener"
    Client-->>Test: "event notification received"
```

**Diagram sources**
- [ClientServerLnTest.java:80-110](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L80-L110)
- [ClientServerLnTest.java:307-326](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L307-L326)

**Section sources**
- [ClientServerLnTest.java:80-110](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L80-L110)
- [ClientServerLnTest.java:307-326](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L307-L326)

## Dependency Analysis
PushSetup depends on several subsystems:
- DataDirectoryImpl: Resolves AttributeAddress to actual data values.
- ConnectionRegistry: Retrieves associations for the owning logical device.
- COSEMpdu and ASN.1 model: Encodes and transmits event-notification PDUs.
- DlmsServer and Association: Deliver notifications to active client connections.

```mermaid
graph LR
    PS["PushSetup"] --> DD["DataDirectoryImpl"]
    PS --> CR["ConnectionRegistry"]
    PS --> PDU["COSEMpdu"]
    PS --> ASN["ASN.1 Types"]
    PS --> ASOC["Association"]
    ASOC --> CL["DlmsConnection"]
```

**Diagram sources**
- [PushSetup.java:78-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L78-L116)
- [COSEMpdu.java:143-171](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L143-L171)
- [DlmsConnection.java:676-694](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L676-L694)

**Section sources**
- [PushSetup.java:78-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L78-L116)

## Performance Considerations
- Broadcasting cost: PushSetup iterates over all associations for the owning logical device. A large number of concurrent clients increases message volume and processing time.
- Descriptor iteration: Each entry in attribute 2 requires a DataDirectory lookup and PDU construction. Large lists increase CPU and memory usage.
- Network throughput: Frequent or large event notifications may saturate links. Adjust frequency and payload size accordingly.
- Blocking behavior: If sending to one association fails, other associations continue; however, excessive I/O errors can degrade performance.

Recommendations:
- Limit the number of descriptors in attribute 2 to essential attributes.
- Avoid pushing excessively large payloads; prefer streaming mechanisms where available.
- Monitor association counts and adjust polling or scheduling externally to control load.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

Common issues and resolutions:
- No event notifications received:
  - Ensure a listener is registered before invoking push.
  - Verify the client is associated with the logical device.
  - Confirm the server is sending notifications and the network path is open.

- Push returns success but no data arrives:
  - Validate attribute 2 contains valid descriptors.
  - Check that referenced attributes are readable and accessible.
  - Inspect logs for access errors during DataDirectory lookups.

- PushSetup method not found:
  - Confirm IC 40 method mapping is present in SnInterfaceClassList.
  - Verify the logical device has PushSetup registered.

- Authentication or encryption failures:
  - Ensure SecuritySuite settings match between client and server.
  - Confirm master keys and authentication mechanisms are aligned.

Operational tips:
- Use integration-test patterns to validate push setup end-to-end.
- Wrap listener callbacks in robust error handling to avoid losing events.
- Track failed descriptors and broken associations separately for diagnostics.

**Section sources**
- [ClientServerLnTest.java:307-326](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L307-L326)
- [SnInterfaceClassList.java:120-140](file://src/main/java/org/openmuc/jdlms/internal/SnInterfaceClassList.java#L120-L140)
- [PushSetup.java:78-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L78-L116)

## Conclusion
jDLMS PushSetup provides a straightforward mechanism for pushing COSEM attribute values to connected clients via event notifications. It operates within the existing DLMS association framework, relying on COSEMpdu event-notification messages. While the implementation is simplified compared to the full Blue Book specification, it offers a practical foundation for automated data collection workflows. Reliable deployment requires proper configuration of attribute 2, correct association management, secure authentication and encryption, and careful attention to performance and error handling at scale.

[No sources needed since this section summarizes without analyzing specific files]