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

# COSEM Object Model

<cite>
**Referenced Files in This Document**   
- [CosemClass.java](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java)
- [CosemInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java)
- [CosemAttribute.java](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java)
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [CosemSnInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java)
- [LogicalDevice.java](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java)
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [GetResult.java](file://src/main/java/org/openmuc/jdlms/GetResult.java)
- [SetParameter.java](file://src/main/java/org/openmuc/jdlms/SetParameter.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [EventNotification.java](file://src/main/java/org/openmuc/jdlms/EventNotification.java)
- [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java)
- [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java)
- [SampleClass.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
- [InterfaceClass.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java)
- [AttributeDirectory.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectory.java)
- [MethodDirectory.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/MethodDirectory.java)
- [CosemDate.java](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java)
- [CosemDateTime.java](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java)
- [CosemDateFormat.java](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateFormat.java)
</cite>

## Update Summary
**Changes Made**   
- Updated COSEM date-time data types section to document daylight-saving month markers support in CosemDate.
- Added detailed documentation for CosemDateTime's correct handling of deviation sentinel value 0x8000.
- Documented clock_status field treatment as unsigned per DLMS Blue Book §4.1.6.1 specifications.
- Enhanced attribute access patterns section with examples using COSEM date-time objects.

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
This document explains the COSEM object model implemented by jDLMS. It covers:
- The conceptual COSEM model: classes, instances, attributes, and methods.
- How jDLMS represents these concepts with `CosemClass`, `CosemInterfaceObject`, `CosemAttribute`, and `CosemMethod`.
- Short-name versus long-name addressing through `CosemSnInterfaceObject` and standard DLMS connections.
- Attribute access patterns, including direct attribute addressing, parameterized access via `AttributeAddress`, and method invocation via `MethodParameter`.
- Method semantics, marshalling through `DataObject`, and result handling through `GetResult` and `MethodResult`.
- OBIS addressing through `ObisCode`.
- Event notification participation using `EventNotification`, `DlmsEventListener`, and `PushSetup`.
- Practical guidance for building server-side COSEM objects and client-side access code.
- The expanded set of standard COSEM interface classes defined by `InterfaceClass`, which now covers traditional metering objects plus extensive protocol-specific interfaces for modern communication stacks.
- Advanced COSEM date-time data types supporting daylight-saving time markers and proper timezone deviation handling.

## Project Structure
The COSEM model is split between a small public API used by both clients and servers, and server-specific runtime types:
- Server-side COSEM base types and annotations live under `src/main/java-server/org/openmuc/jdlms`.
- Client and shared transport/session types live under `src/main/java/org/openmuc/jdlms`.
- Standard COSEM interface metadata, attributes, and methods live under `src/main/java/org/openmuc/jdlms/interfaceclass`.
- COSEM date-time data types are implemented in `src/main/java/org/openmuc/jdlms/datatypes`.
- Samples demonstrate how to implement a custom server class and connect from a client.

```mermaid
graph TB
    subgraph "Server Runtime"
        A["CosemInterfaceObject"]
        B["CosemSnInterfaceObject"]
        C["CosemClass annotation"]
        D["CosemAttribute annotation"]
        E["CosemMethod annotation"]
        F["LogicalDevice"]
    end

    subgraph "Standard COSEM Interfaces"
        G["InterfaceClass enum"]
        H["AttributeDirectory"]
        I["MethodDirectory"]
    end

    subgraph "Shared Public API"
        J["ObisCode"]
        K["AttributeAddress"]
        L["MethodParameter"]
        M["GetResult"]
        N["SetParameter"]
        O["MethodResult"]
        P["DlmsConnection"]
        Q["EventNotification"]
    end

    subgraph "COSEM Data Types"
        R["CosemDate"]
        S["CosemTime"]
        T["CosemDateTime"]
        U["CosemDateFormat"]
    end

    subgraph "Transport Implementations"
        V["DlmsLnConnection"]
        W["DlmsSnConnection"]
    end

    subgraph "Samples"
        X["SampleClass"]
        Y["SampleClient"]
    end

    C --> A
    D --> A
    E --> A
    B --> A
    F --> A
    G --> H
    G --> I
    J --> K
    J --> L
    K --> P
    L --> P
    P --> V
    P --> W
    Q --> P
    R --> T
    S --> T
    U --> R
    U --> S
    U --> T
    X --> A
    Y --> P
```

**Diagram sources**
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- [AttributeDirectory.java:1-97](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectory.java#L1-L97)
- [MethodDirectory.java:1-79](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/MethodDirectory.java#L1-L79)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)
- [DlmsLnConnection.java:1-300](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L300)
- [DlmsSnConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L260)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [CosemDate.java:1-292](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L1-L292)
- [CosemDateTime.java:1-326](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L1-L326)
- [CosemDateFormat.java:1-126](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateFormat.java#L1-L126)

**Section sources**
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)

## Core Components
This section introduces the fundamental COSEM concepts and their jDLMS representations.

### COSEM Classes and Instances
- A COSEM class identifies an interface such as Data Directory, Register, or Active Energy. In jDLMS, a server-side COSEM class is annotated with `@CosemClass(id, version)` and extends `CosemInterfaceObject`.
- An instance is identified by an OBIS address stored as an `ObisCode`. Every COSEM object carries its own instance ID and optional interceptor.
- Standard COSEM interfaces are centrally enumerated in `InterfaceClass`, which maps each well-known interface identifier and version to a symbolic constant.

Key responsibilities:
- `CosemInterfaceObject`: Base class providing instance identity (`ObisCode`) and interceptor access.
- `CosemClass`: Annotation declaring the COSEM class ID and version.
- `ObisCode`: Immutable six-byte OBIS address representation.
- `InterfaceClass`: Canonical registry of standard DLMS interface identifiers and versions.

**Section sources**
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

### Attributes and Methods
- Attributes are stateful properties of a COSEM object. In jDLMS, they are declared on fields of type `DataObject` and annotated with `@CosemAttribute`.
- Methods are stateless operations invoked via ACTION. They are declared as public methods annotated with `@CosemMethod`. Parameters and return values are represented as `DataObject`.
- Built-in standard attributes and methods are grouped under `interfaceclass.attribute` and `interfaceclass.method`, and many reference `InterfaceClass` constants to bind themselves to the correct DLMS interface.

Key behaviors:
- Attribute read/write can be intercepted by public getter/setter methods prefixed with `get`/`set`.
- Method parameters are described by `consumes` in the annotation; method results are returned as `DataObject`.

**Section sources**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)

### Addressing Resources
- `AttributeAddress` describes how to address an attribute: class ID, OBIS instance ID, attribute ID, and optional selection.
- `MethodParameter` describes how to invoke a method: class ID, OBIS instance ID, method ID, and optional parameter value.
- Both extend `CosemResourceDescriptor`, which stores the common triple (class ID, instance ID, resource ID).

**Section sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)

### Client-Side Access API
- `DlmsConnection` exposes unified methods for reading, writing, and invoking actions:
  - `get(AttributeAddress...)` returns `GetResult`.
  - `set(SetParameter...)` returns `AccessResultCode` or list thereof.
  - `action(MethodParameter...)` returns `MethodResult`.
- `DlmsLnConnection` implements long-name referencing.
- `DlmsSnConnection` implements short-name referencing, requiring SN object metadata.

**Section sources**
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)
- [DlmsLnConnection.java:1-300](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L300)
- [DlmsSnConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L260)

## Architecture Overview
The COSEM model separates object modeling from transport details. Clients use high-level APIs to request attribute values, set attribute values, or invoke methods. Servers expose COSEM objects registered with a logical device. Standard COSEM interfaces are enumerated through `InterfaceClass`, while application-defined objects extend the server-side base classes.

```mermaid
sequenceDiagram
    participant Client as "Application"
    participant Conn as "DlmsConnection"
    participant Impl as "DlmsLnConnection / DlmsSnConnection"
    participant Server as "Server Runtime"
    participant Obj as "CosemInterfaceObject subclass"

    Client->>Conn: get(AttributeAddress)
    Conn->>Impl: get(priority, params)
    Impl->>Server: GET PDU
    Server->>Obj: resolve attribute
    Obj-->>Server: DataObject
    Server-->>Impl: GetResult
    Impl-->>Conn: GetResult
    Conn-->>Client: GetResult

    Client->>Conn: action(MethodParameter)
    Conn->>Impl: action(priority, params)
    Impl->>Server: ACTION PDU
    Server->>Obj: invoke method
    Obj-->>Server: DataObject result
    Server-->>Impl: MethodResult
    Impl-->>Conn: MethodResult
    Conn-->>Client: MethodResult
```

**Diagram sources**
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)
- [DlmsLnConnection.java:1-300](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L300)
- [DlmsSnConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L260)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)

## Detailed Component Analysis

### COSEM Class Hierarchy and Interface Objects
jDLMS uses a simple but extensible hierarchy:
- `CosemInterfaceObject` is the base for all server-side COSEM objects.
- `CosemSnInterfaceObject` extends it for short-name addressing, carrying object name and first-method offset.
- Application classes annotate themselves with `@CosemClass` and add `@CosemAttribute` and `@CosemMethod` declarations.

```mermaid
classDiagram
    class CosemInterfaceObject {
        +getInstanceId() ObisCode
        +getInterceptor() DlmsInterceptor
    }
    class CosemSnInterfaceObject {
        +getObjectName() int
        +getFirstMethodOffset() int
    }
    class SampleClass {
        +hello() void
        +hello2(DataObject) DataObject
        +getD1() DataObject
        +setD1(DataObject) void
    }

    CosemSnInterfaceObject <|-- SampleClass : "extends"
    CosemInterfaceObject <|-- SampleClass : "extends"
```

**Diagram sources**
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)

**Section sources**
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)

### COSEM Date-Time Data Types

**Updated** Enhanced support for daylight-saving time markers and proper timezone deviation handling per DLMS Blue Book specifications.

#### CosemDate with Daylight-Saving Month Markers
The `CosemDate` class now provides comprehensive support for daylight-saving time markers:

- **Month Values**: Supports normal months (1-12), special markers (0xFD for daylight_savings_end, 0xFE for daylight_savings_begin), and not-specified marker (0xFF).
- **Validation Logic**: Properly validates month values while allowing daylight-saving markers alongside regular month numbers.
- **Calendar Integration**: When converting to Java Calendar, daylight-saving markers leave the calendar month unchanged, as these dates depend on local daylight saving rules that cannot be resolved programmatically.

Key features:
- `DAYLIGHT_SAVINGS_END = 0xFD`: Represents the end of daylight saving time period.
- `DAYLIGHT_SAVINGS_BEGIN = 0xFE`: Represents the beginning of daylight saving time period.
- Special handling in `initCalendar()` preserves month values for daylight-saving markers.

#### CosemDateTime with Correct Deviation Handling
The `CosemDateTime` class implements proper timezone deviation handling according to DLMS specifications:

- **Deviation Sentinel**: Uses 0x8000 as the sentinel value meaning "deviation not specified".
- **Range Validation**: Validates deviations within -720 to +720 minutes range, except for the sentinel value.
- **Unsigned Clock Status**: Treats clock_status as an unsigned byte value per BB §4.1.6.1 specification.

Implementation details:
- `DEVIATION_NOT_SPECIFIED = 0x8000`: Sentinel value for unspecified timezone deviation.
- `validateDeviation()`: Ensures deviation is within valid range or equals the sentinel.
- `ClockStatus` enum: Provides bit flags for clock status conditions including `INVALID_VALUE`, `DUBTFUL_VALUE`, `DIFFERENT_CLOCK_BASE`, `INVALID_CLOCK_STATUS`, and `DAYLIGHT_SAVING_ACTIVE`.

```mermaid
classDiagram
    class CosemDate {
        -byte[] octetString
        +MONTH int
        +DAYLIGHT_SAVINGS_END int
        +DAYLIGHT_SAVINGS_BEGIN int
        +get(Field) int
        +initCalendar(Calendar) void
    }
    
    class CosemTime {
        -byte[] octetString
        +HUNDREDTHS int
        +get(Field) int
    }
    
    class CosemDateTime {
        -byte[] subOctetString
        -CosemDate date
        -CosemTime time
        +DEVIATION_NOT_SPECIFIED int
        +ClockStatus enum
        +get(Field) int
        +validateDeviation(int) void
    }
    
    CosemDateTime --> CosemDate
    CosemDateTime --> CosemTime
```

**Diagram sources**
- [CosemDate.java:20-60](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L20-L60)
- [CosemDateTime.java:20-80](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L20-L80)

**Section sources**
- [CosemDate.java:1-292](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L1-L292)
- [CosemDateTime.java:1-326](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L1-L326)
- [CosemDateFormat.java:1-126](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateFormat.java#L1-L126)

### Standard COSEM Interface Catalog
The standard COSEM interface catalog is centralized in `InterfaceClass`. It currently defines approximately 100 constants rather than the original smaller set, grouping traditional metering interfaces with protocol-specific interfaces:

- Traditional metering and system interfaces include data, registers, profiles, clocks, schedules, associations, push setup, image transfer, status mapping, disconnect control, and related utility classes.
- Protocol-related interfaces include Ethernet, IPv4/IPv6, TCP/UDP, PPP, SMTP, GSM diagnostics, security setup, and modem configuration.
- Newer protocol stacks covered by the expanded enumeration include:
  - M-Bus: `MBUS_CLIENT`, `MBUS_SLAVE_PORT_SETUP`, `MBUS_MASTER_PORT_SETUP`, `DLMS_SERVER_MBUS_PORT_SETUP`, `MBUS_DIAGNOSTIC`.
  - G3-PLC: `G_3_PLC_MAC_LAYER_COUNTERS`, `G_3_PLC_MAC_SETUP`, `G_3_PLC_6LOWPAN_SETUP`, `G_3_PLC_RF_MAC_LAYER_COUNTERS`, `G_3_PLC_RF_MAC_SETUP`, `G_3_PLC_RF_6LOWPAN_SETUP`.
  - Wi-SUN: `WI_SUN_SETUP`, `WI_SUN_DIAGNOSTIC`, plus related RPL and MPL diagnostic interfaces.
  - ZigBee: `ZIG_BEE_SAS_STARTUP`, `ZIG_BEE_SAS_JOIN`, `ZIG_BEE_SAS_APS_FRAGMENTATION`, `ZIG_BEE_NETWORK_CONTROL`, `ZIG_BEE_TUNNEL_SETUP`.
  - LoRaWAN: `LORAWAN_SETUP`, `LORAWAN_DIAGNOSTIC`.
  - SCHC LPWAN: `SCHC_LPWAN_SETUP`, `SCHC_LPWAN_DIAGNOSTIC`.
  - LTE monitoring: `LTE_MONITORING`.
  - CoAP: `COAP_SETUP`, `COAP_DIAGNOSTIC`.
  - PRIME: `PRIME_PHY_LAYER_COUNTERS`, `PRIME_MAC_SETUP`, `PRIME_MAC_FUNCTIONAL_PARAMETERS`, `PRIME_MAC_COUNTERS`, `PRIME_MAC_NETWORK_ADMINISTRATION_DATA`, `PRIME_APPLICATION_IDENTIFICATION`.
  - ISO/IEC 14908: `ISO_IEC_1_4_9_0_8_IDENTIFICATION`, `ISO_IEC_1_4_9_0_8_PROTOCOL_SETUP`, `ISO_IEC_1_4_9_0_8_PROTOCOL_STATUS`, `ISO_IEC_1_4_9_0_8_DIAGNOSTIC`.
  - High-speed PLC: `HS_PLC_MAC_SETUP`, `HS_PLC_CPAS_SETUP`, `HS_PLC_IP_SSAS_SETUP`, `HS_PLC_HDLC_SSAS_SETUP`.

Several existing interface constants also received version upgrades alongside these additions, reflecting evolving DLMS Blue Book editions and vendor extensions.

Design implications:
- Consumers should treat `InterfaceClass` as the authoritative mapping between numeric DLMS interface identifiers and named constants.
- When adding support for a new protocol stack, prefer introducing a new constant instead of hard-coding magic numbers.
- Attribute and method enums in `interfaceclass.attribute` and `interfaceclass.method` should reference `InterfaceClass.interfaceClassFor(...)` so they remain consistent with the central catalog.

**Section sources**
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

### Attribute Access Patterns
There are three main ways to access attributes:
1. Direct attribute access: Use `AttributeAddress` with class ID, OBIS instance ID, and attribute ID.
2. Parameterized access: Provide a `SelectiveAccessDescription` inside `AttributeAddress` to access subsets of arrays or complex structures.
3. Method-based access: Invoke a method that reads or computes derived data not exposed as a direct attribute.

Implementation notes:
- Server-side attributes are declared on `DataObject` fields annotated with `@CosemAttribute`.
- Custom validation or transformation can be implemented via public getter/setter methods.
- `AttributeAddress.toDescriptor()` produces the wire descriptor used by GET/SET.
- COSEM date-time attributes benefit from the enhanced daylight-saving and deviation handling.

```mermaid
flowchart TD
    Start(["Attribute Access"]) --> Choose{"Access mode"}
    Choose -->|Direct| Direct["Create AttributeAddress<br/>with class, OBIS, attribute"]
    Choose -->|Parameterized| Param["Create AttributeAddress<br/>with SelectiveAccessDescription"]
    Choose -->|Method-based| MethodCall["Invoke @CosemMethod via MethodParameter"]
    Direct --> Call["Call DlmsConnection.get(...)"]
    Param --> Call
    MethodCall --> Action["Call DlmsConnection.action(...)"]
    Call --> Result["Receive GetResult"]
    Action --> MethodRes["Receive MethodResult"]
```

**Diagram sources**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)

**Section sources**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)

### Method Invocation Semantics and Marshalling
Method invocation flows through `MethodParameter` and `MethodResult`:
- `MethodParameter` holds the target method descriptor and optional parameter as `DataObject`.
- The server invokes the annotated method, passing the parameter if present.
- Return values are wrapped into `DataObject`; errors are signaled through `IllegalMethodAccessException` and mapped to `MethodResultCode`.

Marshalling/unmarshalling:
- `DataObject` is the universal payload type across DLMS services.
- `DlmsLnConnection` and `DlmsSnConnection` encode/decode PDUs and convert to/from `DataObject`.
- COSEM date-time objects are properly marshalled with daylight-saving markers and deviation handling.

```mermaid
sequenceDiagram
    participant Client as "Application"
    participant Conn as "DlmsConnection"
    participant Impl as "DlmsLnConnection / DlmsSnConnection"
    participant Server as "Server Runtime"
    participant Obj as "COSEM Method"

    Client->>Conn: action(MethodParameter)
    Conn->>Impl: action(priority, params)
    Impl->>Server: ACTION PDU with descriptor and parameter
    Server->>Obj: invoke annotated method
    Obj-->>Server: DataObject result or exception
    Server-->>Impl: MethodResult
    Impl-->>Conn: MethodResult
    Conn-->>Client: MethodResult
```

**Diagram sources**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)
- [DlmsLnConnection.java:1-300](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L300)
- [DlmsSnConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L260)

**Section sources**
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)

### OBIS Addressing and COSEM Objects
OBIS addresses uniquely identify COSEM instances:
- `ObisCode` supports construction from individual bytes, decimal strings, and reduced OBIS notation.
- `AttributeAddress` and `MethodParameter` embed `ObisCode` to target specific instances.
- `CosemInterfaceObject` stores its instance ID and provides accessors.

Practical mapping:
- Logical device objects often use well-known OBIS codes (for example, association and push setup).
- Custom metering objects typically use manufacturer-defined OBIS ranges.
- Protocol-specific COSEM objects still use OBIS addressing, even when their behavior is tied to non-metering protocols such as LTE, CoAP, ZigBee, or Wi-SUN.
- COSEM date-time attributes use OBIS addressing like any other attribute, with enhanced semantic support for daylight-saving and timezone handling.

**Section sources**
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)

### Event Notification Mechanisms
jDLMS supports event notifications as part of the DLMS event model:
- `EventNotification` carries the attribute address, new value, and optional timestamp.
- `DlmsEventListener` defines callbacks for receiving events and connection closure.
- `PushSetup` demonstrates how a server-side COSEM object can trigger event notifications by reading attributes and broadcasting them to connected associations.

```mermaid
sequenceDiagram
    participant Push as "PushSetup"
    participant Dir as "DataDirectoryImpl"
    participant Reg as "ConnectionRegistry"
    participant Assoc as "Association"
    participant Client as "Remote Client"

    Push->>Dir: get(logicalDeviceId, address, connectionId)
    Dir-->>Push: DataObject value
    Push->>Reg: iterate associations for logical device
    Reg-->>Push: Association instances
    loop For each association
        Push->>Assoc: sendEventNotification(EVENT_NOTIFICATION_Request)
        Assoc-->>Client: event notification
    end
```

**Diagram sources**
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)

**Section sources**
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

### Working with Built-in COSEM Objects
Built-in examples include:
- Association and push setup objects used for discovery and event configuration.
- Standard attribute classes defined in `interfaceclass.attribute` and methods in `interfaceclass.method`, referenced by constants in `AttributeAddress` and `MethodParameter`.
- Many built-in attribute and method enums call `InterfaceClass.interfaceClassFor(...)` to bind themselves to the central interface catalog.
- COSEM date-time objects provide robust handling of daylight-saving time markers and timezone deviations.

Typical usage:
- Clients construct `AttributeAddress` using built-in attribute constants and OBIS instance IDs.
- Servers register built-in and custom COSEM objects with `LogicalDevice.registerCosemObject`.
- Date-time attributes automatically handle daylight-saving markers (0xFD, 0xFE) and deviation sentinel (0x8000).

**Section sources**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

### Creating Custom COSEM Classes for Server Implementations
To implement a custom server-side COSEM class:
1. Extend `CosemInterfaceObject` (or `CosemSnInterfaceObject` for short-name addressing).
2. Annotate the class with `@CosemClass(id, version)`.
3. Declare state as `DataObject` fields annotated with `@CosemAttribute`.
4. Expose getters/setters if you need custom validation or computed values.
5. Define methods with `@CosemMethod`, accepting optional `DataObject` parameters and returning `DataObject`.
6. Register the instance with `LogicalDevice.registerCosemObject`.

Example reference:
- `SampleClass` shows a minimal server-side COSEM object with attributes and methods.

**Section sources**
- [SampleClass.java:1-66](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L1-L66)
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [LogicalDevice.java:201-262](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L201-L262)

### Attribute and Method Resolution Through Standard Interfaces
jDLMS resolves standard attributes and methods through directory-like mechanisms:
- `AttributeDirectory` maps `InterfaceClass` to attribute enum classes and finds attributes by attribute ID.
- `MethodDirectory` maps `InterfaceClass` to method enum classes and finds methods by method ID.
- These directories rely on `InterfaceClass` being populated with the correct identifier-to-constant mapping.

Operational implications:
- If a new interface constant is added but no corresponding attribute or method enum exists, lookup may throw `AttributeNotFoundException` or `MethodNotFoundException`.
- Existing attribute and method enums should be kept in sync with `InterfaceClass` as DLMS specifications evolve.
- Applications consuming unknown or future interface identifiers should handle `InterfaceClass.UNKNOWN` carefully, especially during backward-compatible parsing.

```mermaid
flowchart TD
    IC["InterfaceClass constant"] --> AD["AttributeDirectory"]
    IC --> MD["MethodDirectory"]
    AD --> AE["Attribute enum"]
    MD --> ME["Method enum"]
    AE --> FA["Find by attribute ID"]
    ME --> FM["Find by method ID"]
```

**Diagram sources**
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- [AttributeDirectory.java:1-97](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectory.java#L1-L97)
- [MethodDirectory.java:1-79](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/MethodDirectory.java#L1-L79)

**Section sources**
- [AttributeDirectory.java:1-97](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectory.java#L1-L97)
- [MethodDirectory.java:1-79](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/MethodDirectory.java#L1-L79)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

## Dependency Analysis
The COSEM model has clear boundaries:
- Annotations define metadata only; runtime behavior is provided by the server implementation.
- Address descriptors (`AttributeAddress`, `MethodParameter`) depend on `ObisCode` and produce ASN.1 descriptors for transport.
- Connection implementations encapsulate protocol differences between long-name and short-name modes.
- The expanded `InterfaceClass` enum serves as the central anchor for standard COSEM interface identification, while attribute and method directories provide lookup helpers.
- COSEM date-time types (`CosemDate`, `CosemTime`, `CosemDateTime`) provide specialized handling for daylight-saving markers and timezone deviations.

```mermaid
graph LR
    CC["CosemClass"] --> IO["CosemInterfaceObject"]
    CA["CosemAttribute"] --> IO
    CM["CosemMethod"] --> IO
    CSN["CosemSnInterfaceObject"] --> IO
    OA["ObisCode"] --> AA["AttributeAddress"]
    OA --> MP["MethodParameter"]
    IC["InterfaceClass"] --> AD["AttributeDirectory"]
    IC --> MD["MethodDirectory"]
    AA --> DC["DlmsConnection"]
    MP --> DC
    DC --> DLC["DlmsLnConnection"]
    DC --> DSC["DlmsSnConnection"]
    CD["CosemDate"] --> CDT["CosemDateTime"]
    CT["CosemTime"] --> CDT
    CDF["CosemDateFormat"] --> CD
    CDF --> CT
    CDF --> CDT
```

**Diagram sources**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- [AttributeDirectory.java:1-97](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectory.java#L1-L97)
- [MethodDirectory.java:1-79](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/MethodDirectory.java#L1-L79)
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)
- [DlmsLnConnection.java:1-300](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L300)
- [DlmsSnConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L260)
- [CosemDate.java:1-292](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L1-L292)
- [CosemDateTime.java:1-326](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L1-L326)
- [CosemDateFormat.java:1-126](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateFormat.java#L1-L126)

**Section sources**
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [DlmsConnection.java:1-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L260)

## Performance Considerations
- Prefer bulk operations when possible: `DlmsConnection.get` and `set` accept lists, reducing round trips.
- Use short-name addressing (`DlmsSnConnection`) only when the remote device supports it and the SN mapping is available; otherwise fall back to long-name operations.
- Avoid excessive event notifications; batch updates where feasible and rely on `PushSetup` to reduce redundant pushes.
- Handle block transfer responses carefully; large attribute values may require multiple blocks, and timeouts must be managed appropriately.
- With the expanded interface catalog, avoid unnecessary reflection over large attribute or method enums unless required; cache interface lookups when repeatedly accessing protocol-specific objects.
- COSEM date-time operations benefit from optimized encoding/decoding with proper handling of daylight-saving markers and timezone deviations.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:
- Incorrect OBIS address: Validate `ObisCode` parsing and ensure instance IDs match server registration.
- Attribute access failures: Inspect `GetResult.resultCode` and verify `AttributeAccessMode` and selective access descriptors.
- Method invocation errors: Check `MethodResult.resultCode` and ensure method parameters match the annotated `consumes` type.
- Event delivery problems: Confirm that `PushSetup` is correctly configured and that the logical device's associations are active.
- Unknown interface identifiers: If a device reports an interface ID not present in `InterfaceClass`, the lookup may return `UNKNOWN`; inspect raw interface IDs and consider updating or extending the catalog.
- Missing attribute or method definitions: `AttributeDirectory` and `MethodDirectory` may throw explicit exceptions when an attribute or method ID is not found for a given interface class.
- Date-time validation issues: Ensure daylight-saving markers (0xFD, 0xFE) are properly handled and deviation sentinel (0x8000) is recognized.
- Timezone calculation errors: Verify that clock_status is treated as unsigned and that deviation values are within the valid range.

Recommended checks:
- Verify `LogicalDevice.registerCosemObject` includes every required COSEM object.
- Ensure client security settings and server restrictions are compatible.
- Use raw message listeners to inspect actual APDUs during development.
- Compare the expected DLMS Blue Book edition with the versions declared in `InterfaceClass` and in `@CosemClass` annotations.
- Test date-time round-trip encoding/decoding to ensure daylight-saving markers and deviation handling work correctly.

**Section sources**
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- [AttributeDirectory.java:1-97](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AttributeDirectory.java#L1-L97)
- [MethodDirectory.java:1-79](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/MethodDirectory.java#L1-L79)
- [CosemDate.java:1-292](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java#L1-L292)
- [CosemDateTime.java:1-326](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java#L1-L326)

## Conclusion
The jDLMS COSEM model cleanly separates object modeling from transport concerns:
- Server-side COSEM objects are modeled with annotations and a small base class hierarchy.
- Client-side access is unified through `DlmsConnection`, supporting long-name and short-name protocols.
- OBIS addressing ties everything together, enabling precise targeting of attributes and methods.
- Event notifications integrate COSEM objects into the broader DLMS event ecosystem.
- The expanded `InterfaceClass` catalog reflects the evolution of DLMS beyond traditional metering, adding substantial support for M-Bus, G3-PLC, Wi-SUN, ZigBee, LoRaWAN, LTE monitoring, CoAP, PRIME, and ISO/IEC 14908 interfaces.
- Enhanced COSEM date-time data types provide robust support for daylight-saving time markers and proper timezone deviation handling per DLMS Blue Book specifications.

For complex metering applications, design efficient hierarchies by grouping related state into coherent COSEM classes, exposing computed values through methods, using selective access and push setups to minimize overhead, and relying on the central `InterfaceClass` registry to keep standard interface identifiers consistent across attributes, methods, and application code. The improved date-time handling ensures accurate representation of temporal data across different timezone and daylight-saving scenarios.

[No sources needed since this section summarizes without analyzing specific files]