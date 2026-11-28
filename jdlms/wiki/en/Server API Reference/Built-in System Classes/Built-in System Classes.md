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

# Built-in System Classes

<cite>
**Referenced Files in This Document**
- [Clock.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java)
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)
- [CosemDataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataDirectory.java)
- [Ipv4Setup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Ipv4Setup.java)
- [TcpUdpSetupClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/TcpUdpSetupClass.java)
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)
- [ImageTransfer.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ImageTransfer.java)
- [DisconnectControl.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/DisconnectControl.java)
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)
- [SpecialDaysTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SpecialDaysTable.java)
- [ActivityCalendar.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ActivityCalendar.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)
</cite>

## Update Summary
**Changes Made**
- Added documentation for new server-side system classes: PushSetup (IC40), ImageTransfer (IC18), DisconnectControl (IC70), ScriptTable (IC9), Schedule (IC10), SpecialDaysTable (IC11), and ActivityCalendar (IC20)
- Enhanced Clock section with time_zone and status attribute details
- Updated CosemDataProtection, ParameterMonitor, and Limiter sections to reflect their enhanced functionality
- Expanded architecture diagrams to include new scheduling and automation classes
- Added comprehensive usage examples and troubleshooting guidance for all new classes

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
This document explains the built-in system classes provided by jDLMS for standard DLMS functionality on the server side. These classes expose COSEM objects that support time synchronization, association management, security setup, service access point mapping, network configuration, transport layer settings, data protection, parameter monitoring, automated scheduling, image transfer operations, and disconnect control. They are used by the DLMS protocol stack to coordinate client connections, configure device capabilities, manage cryptographic context during secure sessions, and provide advanced automation features.

The classes covered here include both traditional system classes and newly added server-side implementations:
- **Traditional classes**: Clock, AssociationLnClass, AssociationSnClass, SecuritySetup, SapAssignment, CosemDataDirectory, Ipv4Setup, TcpUdpSetupClass
- **New system classes**: PushSetup (IC40), ImageTransfer (IC18), DisconnectControl (IC70), ScriptTable (IC9), Schedule (IC10), SpecialDaysTable (IC11), ActivityCalendar (IC20)
- **Enhanced classes**: CosemDataProtection (IC30), ParameterMonitor (IC65), Limiter (IC71)

## Project Structure
The system classes live under the server-side implementation package `org.openmuc.jdlms.internal.systemclasses`. Each class is annotated with its COSEM class identifier and version, and exposes attributes or methods through COSEM annotations. Some classes also depend on internal runtime components such as the data directory, logical device, and connection registry. The new scheduling and automation classes work together to provide sophisticated device control capabilities.

```mermaid
graph TB
  subgraph "System Classes"
    Clock["Clock"]
    AssocLn["AssociationLnClass"]
    AssocSn["AssociationSnClass"]
    SecSetup["SecuritySetup"]
    SapAssign["SapAssignment"]
    Ipv4["Ipv4Setup"]
    TcpUdp["TcpUdpSetupClass"]
    DataDirAnn["CosemDataDirectory"]
    PushSetup["PushSetup"]
    ImageTr["ImageTransfer"]
    DiscCtrl["DisconnectControl"]
    ScriptTbl["ScriptTable"]
    Sched["Schedule"]
    SpecDays["SpecialDaysTable"]
    ActCal["ActivityCalendar"]
    DataProt["CosemDataProtection"]
    ParamMon["ParameterMonitor"]
    Limiter["Limiter"]
  end

  subgraph "Internal Runtime"
    DataDir["DataDirectoryImpl"]
    LDev["LogicalDevice"]
    ConnData["ServerConnectionData"]
  end

  AssocLn --> DataDir
  AssocSn --> DataDir
  SecSetup --> DataDir
  SecSetup --> LDev
  SecSetup --> ConnData
  SapAssign --> DataDir
  DataDirAnn --> DataDir
  PushSetup --> DataDir
  ScriptTbl --> DataDir
  Sched --> ScriptTbl
  Sched --> SpecDays
  ActCal --> SpecDays
  DataProt --> DataDir
  ParamMon --> DataDir
  Limiter --> DataDir
```

**Diagram sources**
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)
- [CosemDataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataDirectory.java)
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)
- [SpecialDaysTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SpecialDaysTable.java)
- [ActivityCalendar.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ActivityCalendar.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)

**Section sources**
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)
- [CosemDataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataDirectory.java)
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)
- [ImageTransfer.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ImageTransfer.java)
- [DisconnectControl.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/DisconnectControl.java)
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)
- [SpecialDaysTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SpecialDaysTable.java)
- [ActivityCalendar.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ActivityCalendar.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)

## Core Components
- **Clock**: Exposes time synchronization attributes including current time, timezone offset, clock status, daylight saving configuration, and clock base. It is a short-name interface object used by applications to synchronize device time.
- **AssociationLnClass**: Manages long-name-based associations, exposing object lists, partner information, application context, authentication mechanism, secret handling, association status, and a reference to SecuritySetup.
- **AssociationSnClass**: Manages short-name-based associations, providing object and access-right lists, HLS authentication reply support, and bulk attribute reads by logical name.
- **SecuritySetup**: Provides security policy, security suite, client/server system titles, and global key transfer for cryptographic keys wrapped using AES key wrapping.
- **SapAssignment**: Maps service access points to logical device names for discovery and routing at the server.
- **CosemDataDirectory**: Annotation indicating that a field holds the internal COSEM object registry used by system classes.
- **Ipv4Setup**: Network-level configuration for TCP/UDP ports, IP references, MSS, concurrent connections, and inactivity timeouts.
- **TcpUdpSetupClass**: Transport-layer configuration for DL reference, IP address, multicast address, subnet mask, and gateway address.
- **PushSetup (IC40)**: Implements push notification functionality, allowing devices to send DataNotification APDUs containing monitored attribute values to configured destinations.
- **ImageTransfer (IC18)**: Handles firmware image transfer operations, supporting block-by-block image download, verification, and activation with state management.
- **DisconnectControl (IC70)**: Controls physical disconnect units like circuit breakers or valves, managing connection states and remote/local disconnect/reconnect operations.
- **ScriptTable (IC9)**: Stores executable scripts that can perform attribute writes or method invocations against COSEM objects.
- **Schedule (IC10)**: Manages scheduled execution of scripts based on time, date, weekday, and special day criteria.
- **SpecialDaysTable (IC11)**: Defines special calendar dates (holidays, maintenance days) that can trigger specific scheduled actions.
- **ActivityCalendar (IC20)**: Manages seasonal activity profiles with active/passive calendar switching for automated device behavior.
- **CosemDataProtection (IC30)**: Provides AES-GCM based protection for COSEM data with authentication, encryption, or combined modes.
- **ParameterMonitor (IC65)**: Monitors specified parameters for changes and maintains change history with timestamps and digest calculations.
- **Limiter (IC71)**: Enforces operational limits on device parameters to prevent unsafe or unauthorized modifications.

**Section sources**
- [Clock.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java)
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)
- [CosemDataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataDirectory.java)
- [Ipv4Setup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Ipv4Setup.java)
- [TcpUdpSetupClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/TcpUdpSetupClass.java)
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)
- [ImageTransfer.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ImageTransfer.java)
- [DisconnectControl.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/DisconnectControl.java)
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)
- [SpecialDaysTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SpecialDaysTable.java)
- [ActivityCalendar.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ActivityCalendar.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)

## Architecture Overview
The system classes integrate into the DLMS server runtime through COSEM annotations and internal registries. Long-name and short-name association objects control how clients discover and authenticate against devices. SecuritySetup coordinates cryptographic material and policies per connection. SapAssignment provides service access point mapping for logical devices. Ipv4Setup and TcpUdpSetupClass describe network and transport settings exposed to management clients.

The new scheduling classes create a powerful automation framework where ScriptTable defines actions, Schedule orchestrates timing, SpecialDaysTable provides calendar context, and ActivityCalendar manages seasonal behavior patterns. PushSetup enables event-driven notifications, while ImageTransfer handles firmware updates, DisconnectControl manages physical connections, and the enhanced security and monitoring classes provide robust protection and observability.

```mermaid
sequenceDiagram
  participant Client as "DLMS Client"
  participant AssocLn as "AssociationLnClass"
  participant AssocSn as "AssociationSnClass"
  participant SecSetup as "SecuritySetup"
  participant Dir as "DataDirectoryImpl"
  participant Dev as "LogicalDevice"
  participant Sched as "Schedule"
  participant Script as "ScriptTable"

  Client->>AssocLn: GET object list
  AssocLn-->>Client: Array of COSEM objects
  Client->>AssocSn: READ_BY_LOGICAL_NAME
  AssocSn->>Dir: Resolve attributes by OBIS
  Dir-->>AssocSn: Attribute values
  AssocSn-->>Client: Results structure
  Client->>SecSetup: GLOBAL_KEY_TRANSFER
  SecSetup->>Dev: Access master key and restrictions
  SecSetup-->>Client: Success or error
  Note over Sched,Script: Automated scheduling workflow
  Sched->>Script: execute(script_id, params)
  Script->>Dir: Perform attribute/method operations
```

**Diagram sources**
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)

## Detailed Component Analysis

### Clock
Clock implements the standard DLMS time synchronization object. It exposes:
- Time
- Timezone (time_zone)
- Clock status
- Daylight saving begin/end
- Daylight saving deviation
- Daylight saving enabled
- Clock base

It is a short-name interface object bound to a well-known instance path and uses COSEM attributes to represent each setting.

Usage example
- Synchronize device time:
  - Configure time, timezone, and daylight saving parameters via SET operations on Clock attributes.
  - Verify clock status after updates to ensure synchronization is active.

Configuration requirements
- Ensure timezone and daylight saving parameters match the deployment region.
- Set clock status appropriately to indicate whether the device time is synchronized.

Security implications
- Time synchronization should be performed over an authenticated session when clocks affect auditability or cryptographic validity windows.

Troubleshooting
- If clock status indicates unsynchronized, verify timezone and daylight saving configuration and reapply time updates.

```mermaid
classDiagram
  class Clock {
    +octetString time
    +long64 timeZone
    +unsigned status
    +octetString daylightSavingBegin
    +octetString daylightSavingEnd
    +integer daylightSavingDevication
    +boolean daylightSavingEnabled
    +enumerate clockBase
  }
```

**Diagram sources**
- [Clock.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java)

**Section sources**
- [Clock.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java)

### AssociationLnClass
AssociationLnClass manages long-name addressing associations. Key responsibilities include:
- Object list generation and filtering by access rights, class list, object ID list, or single object ID.
- Reporting association partners, application context name, authentication mechanism, and xDLMS context info.
- Managing a secret attribute for association security.
- Providing a read-only reference to SecuritySetup.
- Integrating with the internal data directory to resolve logical devices and COSEM instances.

Usage example
- Discover available COSEM objects:
  - Read the object list attribute; optionally apply selective access filters to narrow results.
- Inspect association state:
  - Read association status and related attributes to confirm successful association.

Configuration requirements
- Ensure SecuritySetup is configured before establishing associations.
- Provide appropriate authentication mechanisms and secrets as required by the security policy.

Security implications
- The secret attribute and association status are sensitive; restrict access to authenticated users.
- Filtering behavior must correctly enforce access rights to prevent unauthorized enumeration.

Troubleshooting
- Type mismatches in selective access parameters cause access exceptions; validate structures and types.
- If object list filtering returns unexpected results, check selector values and OBIS codes.

```mermaid
flowchart TD
  Start(["GetObjectList"]) --> Sel{"SelectiveAccessDescription?"}
  Sel -->|No| BuildFull["Build full object list"]
  Sel -->|Yes| FilterBy["Filter by selector"]
  BuildFull --> ReturnObj["Return object array"]
  FilterBy --> CheckSel["Check selector type"]
  CheckSel --> Rights["Exclude access rights"]
  CheckSel --> ClassList["Filter by class list"]
  CheckSel --> IdList["Filter by object ID list"]
  CheckSel --> SingleId["Filter by single object ID"]
  Rights --> ReturnObj
  ClassList --> ReturnObj
  IdList --> ReturnObj
  SingleId --> ReturnObj
```

**Diagram sources**
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)

**Section sources**
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)

### AssociationSnClass
AssociationSnClass manages short-name addressing associations. It provides:
- Object list and access rights list with selective access support.
- A method to read attributes by logical name for multiple attributes at once.
- Support for HLS (HLS Authentication) reply processing.
- Integration with the data directory to resolve COSEM attributes and perform GET operations.

Usage example
- Bulk read attributes by logical name:
  - Call the read-by-logical-name method with a list of attribute descriptors containing class ID, OBIS code, and attribute index.
- Discover accessible objects:
  - Read object list and access rights list to determine permitted operations.

Configuration requirements
- Ensure logical device registration and OBIS mappings are correct so attribute resolution succeeds.
- Configure HLS authentication if required by the deployment.

Security implications
- Attribute access goes through the data directory; scope violations result in method errors.
- HLS reply processing should be protected and validated against expected formats.

Troubleshooting
- Method type mismatch errors occur when input arrays or structures are malformed.
- Scope-of-access violations indicate insufficient permissions for requested attributes.

```mermaid
sequenceDiagram
  participant Client as "DLMS Client"
  participant AssocSn as "AssociationSnClass"
  participant Dir as "DataDirectoryImpl"

  Client->>AssocSn: READ_BY_LOGICAL_NAME(attributeDescriptors)
  AssocSn->>Dir: GET(classId, obis, attributeIndex, connectionId)
  Dir-->>AssocSn: AttributeValue or error
  AssocSn-->>Client: Structure of results
```

**Diagram sources**
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)

**Section sources**
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)

### SecuritySetup
SecuritySetup exposes the security context for a connection and supports global key transfer. Responsibilities include:
- Reporting security policy and security suite for the active connection.
- Exposing client and server system titles.
- Processing global key transfer requests to update authentication or unicast encryption keys per client.

Usage example
- Establish secure session:
  - Use GLOBAL_KEY_TRANSFER to deliver wrapped keys from the client to the server.
- Inspect security settings:
  - Read security policy and suite to understand negotiated algorithms and policies.

Configuration requirements
- Provide a valid master key in LogicalDevice; it is used to unwrap incoming keys.
- Ensure client and server system titles are consistent with the deployment.

Security implications
- Only authenticated callers can invoke global key transfer.
- Broadcast encryption keys are intentionally rejected; only unicast keys are supported.
- Wrapping algorithm must match AES RFC3394 expectations.

Troubleshooting
- Invalid cipher text during key unwrapping causes method failures; verify wrapping and master key.
- Type mismatches in key transfer payloads lead to method errors; ensure correct structure and enumerations.

```mermaid
flowchart TD
  Start(["GLOBAL_KEY_TRANSFER"]) --> Validate["Validate payload structure"]
  Validate --> TypesOk{"Types OK?"}
  TypesOk -->|No| ErrType["Return TYPE_UNMATCHED"]
  TypesOk -->|Yes| Unwrap["Unwrap key with master key"]
  Unwrap --> UnwrapOk{"Unwrap success?"}
  UnwrapOk -->|No| ErrCipher["Return OTHER_REASON"]
  UnwrapOk -->|Yes| Apply["Update client security suite key"]
  Apply --> End(["Success"])
  ErrType --> End
  ErrCipher --> End
```

**Diagram sources**
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)

**Section sources**
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)

### PushSetup (IC40)
PushSetup implements the DLMS push notification interface class, enabling devices to proactively send DataNotification APDUs containing monitored attribute values to configured destinations. It manages:
- Push object list defining which attributes to monitor and send
- Communication windows and retry logic for reliable delivery
- Destination and method configuration for push notifications
- Protection parameters for secure push operations
- Confirmation tracking for confirmed push operations

Usage example
- Configure push notifications:
  - Set push_object_list with attributes to monitor
  - Configure send_destination_and_method for notification delivery
  - Set communication_window for timing constraints
- Trigger push operations:
  - Call the push method to initiate notification sending
  - Monitor last_confirmation_date_time for confirmation status

Configuration requirements
- Ensure destination connectivity and proper SAP assignment
- Configure appropriate protection parameters for security
- Set reasonable retry counts and delay intervals

Security implications
- Push operations may expose sensitive data; configure protection parameters appropriately
- Restrict push method access to authorized users only
- Validate destination addresses to prevent unauthorized notifications

Troubleshooting
- Empty push_object_list disables push operations
- Connection failures may indicate incorrect destination configuration
- Protection parameter mismatches cause push operation failures

```mermaid
flowchart TD
  Start(["push() method"]) --> CheckConfig{"isPushConfigured()?"}
  CheckConfig -->|No| Error["Throw OTHER_REASON"]
  CheckConfig -->|Yes| GetDevice["Get logical device ID"]
  GetDevice --> DeviceOk{"Device found?"}
  DeviceOk -->|No| ObjError["Throw OBJECT_UNDEFINED"]
  DeviceOk -->|Yes| DoPush["Execute doPush()"]
  DoPush --> BuildBody["Build push body from monitored attributes"]
  BuildBody --> SendNotify["Send DataNotification via DlmsServer"]
  SendNotify --> TrackConfirm["Track confirmation status"]
  TrackConfirm --> Complete(["Push completed"])
```

**Diagram sources**
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)

**Section sources**
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)

### ImageTransfer (IC18)
ImageTransfer implements the DLMS image transfer interface class, managing firmware image download, verification, and activation processes. It provides:
- Image block size configuration and block status tracking
- State machine for image transfer lifecycle management
- Block-by-block image transfer with integrity verification
- Activation hooks for post-transfer operations

Usage example
- Initialize image transfer:
  - Call image_transfer_initiate with image size and identifier
  - Configure image_block_size for optimal transfer performance
- Transfer image blocks:
  - Use image_block_transfer to send individual blocks
  - Monitor image_transferred_blocks_status for progress
- Verify and activate:
  - Call image_verify to validate image integrity
  - Use image_activate to complete the firmware update process

Configuration requirements
- Ensure sufficient storage space for the target image
- Configure appropriate block sizes for network conditions
- Implement ImageVerifier hook for custom integrity checks
- Provide ImageActivator hook for post-activation tasks

Security implications
- Image verification is critical for firmware security
- Restrict image transfer methods to authorized users only
- Validate image signatures before activation

Troubleshooting
- Image transfer disabled state prevents all operations
- Block transfer errors indicate corruption or incomplete transfers
- Verification failures suggest image integrity issues

```mermaid
stateDiagram-v2
  [*] --> NotInitiated
  NotInitiated --> Initiated : image_transfer_initiate()
  Initiated --> VerificationInitiated : image_verify()
  Initiated --> VerificationSuccessful : verify_success
  Initiated --> VerificationFailed : verify_failure
  VerificationInitiated --> VerificationSuccessful : verify_success
  VerificationInitiated --> VerificationFailed : verify_failure
  VerificationSuccessful --> ActivationInitiated : image_activate()
  VerificationFailed --> [*]
  ActivationInitiated --> ActivationSuccessful : activate_success
  ActivationInitiated --> ActivationFailed : activate_failure
  ActivationSuccessful --> [*]
  ActivationFailed --> [*]
```

**Diagram sources**
- [ImageTransfer.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ImageTransfer.java)

**Section sources**
- [ImageTransfer.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ImageTransfer.java)

### DisconnectControl (IC70)
DisconnectControl implements the DLMS disconnect control interface class, managing physical disconnect units like circuit breakers or valves. It provides:
- Control state management (Disconnected, Connected, Ready_for_reconnection)
- Remote disconnect/reconnect operations
- Manual and local disconnect/reconnect triggers
- Output state control for physical devices

Usage example
- Configure disconnect control:
  - Set control_mode to define allowed operations
  - Configure control_state for initial state
- Perform disconnect operations:
  - Use remote_disconnect and remote_reconnect methods
  - Trigger manual/local operations via driver entries
- Monitor device state:
  - Check output_state for actual device condition
  - Monitor control_state for operational status

Configuration requirements
- Set appropriate control_mode based on safety requirements
- Connect Runnable hooks for actual device control
- Configure timeout values for automatic reconnection attempts

Security implications
- Physical disconnect operations have safety implications
- Restrict disconnect methods to authorized operators only
- Implement proper interlocks to prevent unsafe operations

Troubleshooting
- Control mode (0) makes disconnect control always connected
- State transitions must follow Blue Book specification rules
- Hook failures indicate problems with physical device connection

```mermaid
flowchart TD
  Start(["Operation Request"]) --> CheckMode{"control_mode == 0?"}
  CheckMode -->|Yes| NoEffect["No effect (always connected)"]
  CheckMode -->|No| Transition["Apply state transition"]
  Transition --> ValidState{"Valid transition?"}
  ValidState -->|No| Error["Reject operation"]
  ValidState -->|Yes| UpdateState["Update control_state"]
  UpdateState --> UpdateOutput["Update output_state"]
  UpdateOutput --> ExecuteHooks["Execute Runnable hooks"]
  ExecuteHooks --> Complete(["Operation complete"])
```

**Diagram sources**
- [DisconnectControl.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/DisconnectControl.java)

**Section sources**
- [DisconnectControl.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/DisconnectControl.java)

### ScriptTable (IC9)
ScriptTable implements the DLMS script table interface class, storing executable scripts that can perform attribute writes or method invocations against COSEM objects. It provides:
- Script storage with script identifiers and action specifications
- Script execution engine with logging capabilities
- Support for attribute write and method invocation actions
- Execution log for audit and debugging purposes

Usage example
- Define scripts:
  - Create script entries with script_identifier and action_specifications
  - Configure actions to write attributes or invoke methods
- Execute scripts:
  - Call execute method with script identifier and parameters
  - Monitor execution_log for operation outcomes

Configuration requirements
- Ensure referenced objects exist and are accessible
- Configure appropriate access rights for script operations
- Set up logging for compliance and debugging

Security implications
- Scripts can modify device state; restrict script creation and execution
- Validate script content to prevent malicious operations
- Audit script execution for security compliance

Troubleshooting
- Unknown script_identifier executes no actions
- Action specification errors indicate invalid object references
- Execution failures logged in execution_log for diagnosis

**Section sources**
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)

### Schedule (IC10)
Schedule implements the DLMS schedule interface class, managing scheduled execution of scripts based on time, date, weekday, and special day criteria. It provides:
- Schedule entry management with enable/disable controls
- Time-based and date-based scheduling logic
- Weekday and special day matching
- Integration with ScriptTable for script execution

Usage example
- Create scheduled entries:
  - Define schedule_table_entry with script reference and timing criteria
  - Set switch_time, validity window, and weekday specifications
- Manage schedules:
  - Use enable/disable methods to control entry activation
  - Insert/delete entries dynamically
- Execute due scripts:
  - Call dueScriptsFor() to find scripts due at specific times
  - Use executeDue() to run scheduled operations

Configuration requirements
- Ensure referenced scripts exist in ScriptTable
- Configure proper date/time wildcards for recurring schedules
- Set up SpecialDaysTable for holiday-specific scheduling

Security implications
- Scheduled operations can affect device state; restrict schedule modification
- Validate schedule entries to prevent unintended operations
- Audit schedule execution for compliance

Troubleshooting
- Entry not due indicates timing or date matching issues
- Script execution failures logged in associated logs
- Wildcard configuration errors prevent proper matching

**Section sources**
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)

### SpecialDaysTable (IC11)
SpecialDaysTable implements the DLMS special days table interface class, defining special calendar dates (holidays, maintenance days) that can trigger specific scheduled actions. It provides:
- Special day entry management with date and day_id
- Date wildcard support for recurring patterns
- Integration with Schedule for special day matching

Usage example
- Define special days:
  - Add spec_day_entry with specialday_date and day_id
  - Use date wildcards for recurring holidays
- Query special days:
  - Call specialDayFor() to get day_id for specific dates
  - Use effectiveScriptsFor() to get scripts due for special days

Configuration requirements
- Ensure date format follows COSEM specifications
- Configure appropriate day_id values for different special day types
- Maintain consistency between SpecialDaysTable and Schedule entries

Security implications
- Special day definitions can affect automated operations
- Restrict special day modification to authorized users
- Audit changes to special day configurations

Troubleshooting
- Date parsing errors indicate malformed COSEM date format
- Missing day_id returns 0 (no special day)
- Wildcard conflicts can cause unexpected matches

**Section sources**
- [SpecialDaysTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SpecialDaysTable.java)

### ActivityCalendar (IC20)
ActivityCalendar implements the DLMS activity calendar interface class, managing seasonal activity profiles with active/passive calendar switching for automated device behavior. It provides:
- Active and passive calendar profiles with seasonal variations
- Season profile management with week and day profiles
- Automatic passive calendar activation based on time
- Integration with Schedule for script execution

Usage example
- Configure activity calendar:
  - Set season_profile with week_name and day_id mappings
  - Configure day_profile_table_active and day_profile_table_passive
- Manage calendar switching:
  - Call activatePassiveCalendar() to switch calendars
  - Use autoActivateIfDue() for automatic switching
- Determine active profile:
  - Call activeDayProfileFor() to get current day profile

Configuration requirements
- Ensure season_start dates cover the entire year
- Configure proper week_name to day_id mappings
- Set activate_passive_calendar_time for automatic switching

Security implications
- Calendar changes affect automated device behavior
- Restrict calendar modification to authorized users
- Validate profile consistency across seasons

Troubleshooting
- Season overlap causes undefined behavior
- Missing day_id returns default profile
- Wildcard date handling requires careful configuration

**Section sources**
- [ActivityCalendar.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ActivityCalendar.java)

### CosemDataProtection (IC30)
CosemDataProtection provides AES-GCM based protection for COSEM data with authentication, encryption, or combined modes. It supports:
- Protection buffer for temporary encrypted data storage
- Object list for selective attribute protection
- Protection parameters for get/set operations
- Required protection enforcement for security policy compliance

Usage example
- Configure protection:
  - Set protection_parameters_get and protection_parameters_set
  - Define protection_object_list for monitored attributes
- Protect data:
  - Write to protection_buffer for automatic protection
  - Use get_protected_attributes and set_protected_attributes methods
- Monitor protection:
  - Check required_protection for policy compliance
  - Review protection_buffer for intermediate values

Configuration requirements
- Configure appropriate protection types (authentication, encryption, combined)
- Set up symmetric keys for GCM operations
- Ensure protection parameters meet required_protection policy

Security implications
- Protected data provides confidentiality and integrity
- Key management is critical for protection effectiveness
- Protection bypass attempts are detected and blocked

Troubleshooting
- Protection parameter mismatches cause operation failures
- Key provisioning issues prevent protection/unprotection
- Buffer overflow indicates insufficient protection_buffer size

**Section sources**
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)

### ParameterMonitor (IC65)
ParameterMonitor monitors specified parameters for changes and maintains change history with timestamps and digest calculations. It provides:
- Parameter list management with add/delete operations
- Change detection and capture with timestamps
- Digest calculation for parameter value integrity
- Pending notifications for asynchronous processing

Usage example
- Configure monitoring:
  - Add parameters to parameter_list
  - Set parameter_list_name for identification
- Monitor changes:
  - Check changed_parameter for latest change
  - Review capture_time for change timestamp
- Process notifications:
  - Use getPendingNotifications() for async processing
  - Clear pending notifications after processing

Configuration requirements
- Ensure referenced parameters are accessible
- Configure hash algorithm for digest calculation
- Set up notification processing for pending changes

Security implications
- Parameter changes may indicate unauthorized modifications
- Digest validation ensures parameter integrity
- Monitoring logs provide audit trail for security analysis

Troubleshooting
- Parameter access errors indicate permission issues
- Digest mismatches suggest data corruption
- Notification processing failures require error handling

**Section sources**
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)

### Limiter (IC71)
Limiter enforces operational limits on device parameters to prevent unsafe or unauthorized modifications. It provides:
- Limit definition and management for various parameter types
- Real-time limit checking during parameter operations
- Violation detection and response handling
- Integration with other system classes for coordinated limiting

Usage example
- Configure limits:
  - Define limit values for critical parameters
  - Set violation response actions
- Monitor violations:
  - Check limit status and violation history
  - Review limit enforcement logs
- Adjust limits:
  - Dynamically modify limits based on operating conditions
  - Override limits for maintenance operations

Configuration requirements
- Set appropriate limit values based on device specifications
- Configure violation response strategies
- Ensure limit definitions cover all critical parameters

Security implications
- Limits prevent unsafe device operation
- Limit override requires elevated privileges
- Violation logging provides security audit capability

Troubleshooting
- Limit definition errors indicate configuration problems
- False positive violations require limit adjustment
- Response action failures need handler investigation

**Section sources**
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)

### SapAssignment
SapAssignment maps service access points to logical device names. It lazily builds a list of assignments by iterating registered logical devices.

Usage example
- Discover logical devices:
  - Read the SAP assignment list to obtain mappings between SAP identifiers and device names.

Configuration requirements
- Ensure all logical devices are registered in the data directory; otherwise they will not appear in the list.

Security implications
- The list is read-only and exposes device naming information; consider access controls if device enumeration must be restricted.

Troubleshooting
- Empty list indicates no logical devices are registered; check device initialization and registration.

```mermaid
flowchart TD
  Start(["GetSapAssignmentList"]) --> Cached{"List cached?"}
  Cached -->|Yes| Return["Return cached array"]
  Cached -->|No| Iterate["Iterate logical device IDs"]
  Iterate --> Build["Build structure(SAP, logical device name)"]
  Build --> Cache["Cache array"]
  Cache --> Return
```

**Diagram sources**
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)

**Section sources**
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)

### CosemDataDirectory
CosemDataDirectory is an annotation used to mark fields that hold the internal COSEM object registry. System classes use this registry to resolve logical devices, attributes, and connection-specific data.

Role
- Indicates dependency injection of the data directory into system classes.
- Enables dynamic lookup of COSEM instances and connection metadata.

Usage example
- Inject the data directory into system classes through framework wiring; consumers do not instantiate it directly.

Security implications
- The data directory is central to access control; misuse can bypass intended restrictions.

Troubleshooting
- Missing or incorrect data directory wiring leads to null references or failed lookups in system classes.

**Section sources**
- [CosemDataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataDirectory.java)

### Ipv4Setup
Ipv4Setup describes IPv4-related network configuration for the device:
- TCP/UDP port
- IP reference
- Maximum segment size (MSS)
- Number of simultaneous connections
- Inactivity timeout

Usage example
- Configure network endpoints and connection limits via SET operations on Ipv4Setup attributes.
- Monitor these values to ensure alignment with deployment constraints.

Configuration requirements
- Port numbers must be available and not conflict with other services.
- Timeout values should balance responsiveness with resource usage.

Security implications
- Open ports increase attack surface; restrict allowed addresses and enforce authentication.

Troubleshooting
- Connection failures may indicate misconfigured ports or timeouts; validate network stack and firewall rules.

**Section sources**
- [Ipv4Setup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Ipv4Setup.java)

### TcpUdpSetupClass
TcpUdpSetupClass represents transport-layer network settings:
- DL reference
- IP address
- Multicast IP address
- Subnet mask
- Gateway IP address

Usage example
- Configure IP networking parameters to enable TCP/UDP communication.
- Use DL reference to associate transport settings with specific DL layers.

Configuration requirements
- IP address, subnet mask, and gateway must form a valid network configuration.
- Multicast address must be reachable within the network topology.

Security implications
- Incorrect network configuration can expose unintended interfaces; validate routing and multicast reachability.

Troubleshooting
- Connectivity issues often stem from wrong IP or gateway settings; verify with network diagnostics.

**Section sources**
- [TcpUdpSetupClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/TcpUdpSetupClass.java)

## Dependency Analysis
The following diagram shows how system classes depend on internal runtime components and interact with each other.

```mermaid
graph LR
  AssocLn["AssociationLnClass"] --> DataDir["DataDirectoryImpl"]
  AssocSn["AssociationSnClass"] --> DataDir
  SecSetup["SecuritySetup"] --> DataDir
  SecSetup --> LDev["LogicalDevice"]
  SapAssign["SapAssignment"] --> DataDir
  DataDirAnn["CosemDataDirectory"] --> DataDir
  PushSetup["PushSetup"] --> DataDir
  ScriptTbl["ScriptTable"] --> DataDir
  Sched["Schedule"] --> ScriptTbl
  Sched --> SpecDays["SpecialDaysTable"]
  ActCal["ActivityCalendar"] --> SpecDays
  DataProt["CosemDataProtection"] --> DataDir
  ParamMon["ParameterMonitor"] --> DataDir
  Limiter["Limiter"] --> DataDir
```

**Diagram sources**
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)
- [CosemDataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataDirectory.java)
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)
- [SpecialDaysTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SpecialDaysTable.java)
- [ActivityCalendar.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ActivityCalendar.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)

**Section sources**
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)
- [CosemDataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataDirectory.java)
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)
- [SpecialDaysTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SpecialDaysTable.java)
- [ActivityCalendar.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ActivityCalendar.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)

## Performance Considerations
- Object list building: AssociationLnClass builds the full object list lazily and caches it; repeated reads avoid regeneration.
- Selective access: Filters reduce payload size but add validation overhead; prefer targeted selectors when possible.
- Bulk reads: AssociationSnClass batched attribute reads reduce round trips but require correct descriptor structures.
- SecuritySetup key unwrap: Cryptographic operations are relatively expensive; minimize unnecessary key transfers.
- Push notifications: Batch attribute monitoring reduces network overhead; configure appropriate communication windows.
- Image transfer: Optimize block size for network conditions; implement efficient block caching.
- Scheduling: Pre-compute due scripts for performance; use lazy evaluation for complex date matching.
- Data protection: AES-GCM operations are CPU intensive; cache protected data when possible.
- Parameter monitoring: Efficient change detection algorithms minimize processing overhead.

## Troubleshooting Guide
Common issues and resolutions:
- Clock synchronization fails:
  - Verify timezone and daylight saving configuration; check clock status for synchronization indication.
- Association object list filtering errors:
  - Ensure selective access parameters have correct types and structures; invalid selectors raise access exceptions.
- AssociationSnClass attribute read errors:
  - Validate descriptor arrays and OBIS codes; scope violations indicate insufficient permissions.
- SecuritySetup key transfer failures:
  - Confirm wrapped key format and master key correctness; broadcast encryption keys are rejected.
- SapAssignment empty list:
  - Ensure logical devices are registered in the data directory.
- Ipv4Setup and TcpUdpSetupClass connectivity problems:
  - Validate IP addresses, subnet masks, gateways, and port availability; check firewall and routing.
- PushSetup notification failures:
  - Check destination configuration and network connectivity; verify protection parameters match security policy.
- ImageTransfer state machine errors:
  - Verify image size matches actual firmware; ensure block sequence integrity.
- DisconnectControl operation failures:
  - Check control mode restrictions; validate state transition rules.
- ScriptTable execution errors:
  - Verify script syntax and object references; check execution_log for detailed error information.
- Schedule timing issues:
  - Validate date/time wildcards; ensure SpecialDaysTable entries are properly configured.
- ActivityCalendar profile conflicts:
  - Check season overlap definitions; verify day_id mappings are consistent.
- CosemDataProtection operation failures:
  - Verify key provisioning; ensure protection parameters meet required_protection policy.
- ParameterMonitor change detection issues:
  - Check parameter access permissions; validate hash algorithm configuration.
- Limiter false positive violations:
  - Review limit definitions; adjust thresholds based on operating conditions.

**Section sources**
- [Clock.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java)
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [SapAssignment.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SapAssignment.java)
- [Ipv4Setup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Ipv4Setup.java)
- [TcpUdpSetupClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/TcpUdpSetupClass.java)
- [PushSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/PushSetup.java)
- [ImageTransfer.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ImageTransfer.java)
- [DisconnectControl.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/DisconnectControl.java)
- [ScriptTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ScriptTable.java)
- [Schedule.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Schedule.java)
- [SpecialDaysTable.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SpecialDaysTable.java)
- [ActivityCalendar.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ActivityCalendar.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)

## Conclusion
jDLMS provides a comprehensive set of built-in system classes that implement essential DLMS functions on the server side. Clock handles time synchronization, AssociationLnClass and AssociationSnClass manage long-name and short-name associations respectively, SecuritySetup configures cryptographic contexts, SapAssignment maps service access points, and Ipv4Setup and TcpUdpSetupClass define network and transport settings. 

The newly added system classes significantly enhance jDLMS capabilities: PushSetup enables event-driven notifications, ImageTransfer supports firmware updates, DisconnectControl manages physical device connections, and the scheduling trio (ScriptTable, Schedule, SpecialDaysTable, ActivityCalendar) provides sophisticated automation capabilities. The enhanced security and monitoring classes (CosemDataProtection, ParameterMonitor, Limiter) offer robust protection, observability, and operational safety.

Correct configuration and careful handling of security-sensitive operations are crucial for reliable operation. When issues arise, focus on attribute types, access rights, cryptographic inputs, network configuration, scheduling logic, and operational limits to diagnose and resolve problems. The modular design of these system classes allows for flexible deployment scenarios ranging from simple metering applications to complex industrial automation systems.