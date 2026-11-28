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

# SCHC LPWAN System Classes

<cite>
**Referenced Files in This Document**
- [SchcLpwanSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java)
- [SchcLpwanDiagnostic.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java)
- [SchcLpwanSetupAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java)
- [SchcLpwanDiagnosticAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanDiagnosticAttribute.java)
- [SchcLpwanDiagnosticMethod.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SchcLpwanDiagnosticMethod.java)
- [SchcLpwanSetupTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupTest.java)
- [SchcLpwanDiagnosticTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnosticTest.java)
- [SchcLpwanSetupLinkageTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java)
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
This document describes the Blue Book Ed. 16 §4.16.2 SCHC LPWAN system classes implemented for the jDLMS server:

- `schcLpwanSetup` (IC 126): a server-side storage and setup object that exposes LPWAN reference data, SCHC compression/decompression rules, and fragmentation parameters.
- `schcLpwanDiagnostic` (IC 127): a server-side diagnostic object exposing six read-only counters and an optional reset method.

These classes are intended to be used by the application layer driving the SCHC LPWAN adaptation layer rather than acting as autonomous engines themselves. The setup class bridges stored attributes into the experimental SCHC engine context and fragmentation profiles; the diagnostic class mirrors runtime counters updated by the server application.

## Project Structure
The implementation is split into three layers:

| Layer | Responsibility | Relevant files |
|---|---|---|
| Server system class storage | Persistent or runtime state exposed through DLMS COSEM attributes and methods | `SchcLpwanSetup.java`, `SchcLpwanDiagnostic.java` |
| Interface metadata | Attribute and method enumerations describing IC 126 and IC 127 | `SchcLpwanSetupAttribute.java`, `SchcLpwanDiagnosticAttribute.java`, `SchcLpwanDiagnosticMethod.java` |
| Tests | Unit and linkage tests validating defaults, attribute types, engine conversion, and counter behavior | `SchcLpwanSetupTest.java`, `SchcLpwanDiagnosticTest.java`, `SchcLpwanSetupLinkageTest.java` |

```mermaid
graph TB
    subgraph "Server System Classes"
        Setup["SchcLpwanSetup<br/>IC 126"]
        Diagnostic["SchcLpwanDiagnostic<br/>IC 127"]
    end

    subgraph "Interface Metadata"
        SetupAttr["SchcLpwanSetupAttribute"]
        DiagAttr["SchcLpwanDiagnosticAttribute"]
        DiagMethod["SchcLpwanDiagnosticMethod"]
    end

    subgraph "SCHC Engine Integration"
        SchcContext["SchcContext"]
        FrProfile["SchcFrProfile"]
    end

    subgraph "Tests"
        SetupTest["SchcLpwanSetupTest"]
        DiagTest["SchcLpwanDiagnosticTest"]
        LinkageTest["SchcLpwanSetupLinkageTest"]
    end

    Setup --> SetupAttr
    Diagnostic --> DiagAttr
    Diagnostic --> DiagMethod

    Setup --> SchcContext
    Setup --> FrProfile

    SetupTest --> Setup
    DiagTest --> Diagnostic
    LinkageTest --> Setup
```

**Diagram sources**
- [SchcLpwanSetup.java:1-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L1-L219)
- [SchcLpwanDiagnostic.java:1-185](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L1-L185)
- [SchcLpwanSetupAttribute.java:1-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L1-L75)
- [SchcLpwanDiagnosticAttribute.java:1-85](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanDiagnosticAttribute.java#L1-L85)
- [SchcLpwanDiagnosticMethod.java:1-74](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SchcLpwanDiagnosticMethod.java#L1-L74)
- [SchcLpwanSetupTest.java:1-228](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupTest.java#L1-L228)
- [SchcLpwanDiagnosticTest.java:1-150](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnosticTest.java#L1-L150)
- [SchcLpwanSetupLinkageTest.java:1-280](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L1-L280)

**Section sources**
- [SchcLpwanSetup.java:1-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L1-L219)
- [SchcLpwanDiagnostic.java:1-185](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L1-L185)
- [SchcLpwanSetupAttribute.java:1-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L1-L75)
- [SchcLpwanDiagnosticAttribute.java:1-85](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanDiagnosticAttribute.java#L1-L85)
- [SchcLpwanDiagnosticMethod.java:1-74](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SchcLpwanDiagnosticMethod.java#L1-L74)

## Core Components

### SCHC-LPWAN Setup (`schcLpwanSetup`, IC 126)
The setup class is a minimal storage-level COSEM object for Blue Book Ed. 16 §4.16.2.1. It exposes:

- Attribute 1: logical name (system-managed).
- Attribute 2: `lpwan_reference` — octet string referencing another LPWAN-specific setup object.
- Attribute 3: `schc_cd_rules` — array of SCHC rule structures.
- Attribute 4: `schc_fr_param` — structure describing fragmentation profile configuration.

It declares no methods. The class extends the COSEM SN interface object base and uses COSEM annotations to register its class ID, version, attributes, and constants.

Key behaviors:

| Behavior | Specification mapping | Implementation note |
|---|---|---|
| Default `lpwan_reference` | §4.16.2.1.2.2 | Empty byte array until configured |
| Default `schc_cd_rules` | §4.16.2.1.2.3 | Empty array; active rules may live elsewhere in the M8 engine |
| Default `schc_fr_param` | §4.16.2.1.2.4 | Fixed-size rule IDs, zero packet size, L2 word padding size 8, no rule parameters |
| Rule conversion | Bridge to experimental SCHC engine | `toSchcContext()` converts rules into `SchcContext` |
| Fragmentation conversion | Bridge to F1 engine | `toFrProfiles()` converts rule parameters into `SchcFrProfile` objects |

```mermaid
classDiagram
    class SchcLpwanSetup {
        +byte[] getLpwanReference()
        +void setLpwanReference(reference)
        +DataObject getSchcCdRules()
        +void setSchcCdRules(rules)
        +DataObject getSchcFrParam()
        +void setSchcFrParam(frParam)
        +toSchcContext() SchcContext
        +toFrProfiles() List~SchcFrProfile~
        -defaultFrParam() DataObject
        <<IC 126>>
    }

    class SchcContext {
        <<engine context>>
    }

    class SchcFrProfile {
        <<fragmentation profile>>
    }

    SchcLpwanSetup --> SchcContext : "converts schc_cd_rules"
    SchcLpwanSetup --> SchcFrProfile : "converts schc_fr_param"
```

**Diagram sources**
- [SchcLpwanSetup.java:1-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L1-L219)

**Section sources**
- [SchcLpwanSetup.java:1-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L1-L219)
- [SchcLpwanSetupAttribute.java:1-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L1-L75)
- [SchcLpwanSetupTest.java:1-228](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupTest.java#L1-L228)

### SCHC-LPWAN Diagnostic (`schcLpwanDiagnostic`, IC 127)
The diagnostic class is a read-only diagnostic object for Blue Book Ed. 16 §4.16.2.2. It exposes six dynamic counters and one optional reset method:

| Attribute | Direction | Meaning |
|---|---|---|
| `schc_packets_tx_counter` | Read-only toward clients | SCHC non-fragmented packets transmitted |
| `schc_packets_rx_counter` | Read-only toward clients | SCHC non-fragmented packets received |
| `schc_fragments_tx_counter` | Read-only toward clients | SCHC fragments transmitted |
| `schc_fragments_rx_counter` | Read-only toward clients | SCHC fragments received |
| `schc_ack_tx_counter` | Read-only toward clients | ACK frames transmitted |
| `schc_ack_rx_counter` | Read-only toward clients | ACK frames received |

All counters start at zero. The `reset` method accepts a single integer parameter equal to zero and resets all counters to zero.

```mermaid
classDiagram
    class SchcLpwanDiagnostic {
        +long getSchcPacketsTxCounter()
        +long getSchcPacketsRxCounter()
        +long getSchcFragmentsTxCounter()
        +long getSchcFragmentsRxCounter()
        +long getSchcAckTxCounter()
        +long getSchcAckRxCounter()
        +void setSchcPacketsTxCounter(counter)
        +void setSchcPacketsRxCounter(counter)
        +void setSchcFragmentsTxCounter(counter)
        +void setSchcFragmentsRxCounter(counter)
        +void setSchcAckTxCounter(counter)
        +void setSchcAckRxCounter(counter)
        +reset(data, connectionId) void
        <<IC 127>>
    }
```

**Diagram sources**
- [SchcLpwanDiagnostic.java:1-185](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L1-L185)

**Section sources**
- [SchcLpwanDiagnostic.java:1-185](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L1-L185)
- [SchcLpwanDiagnosticAttribute.java:1-85](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanDiagnosticAttribute.java#L1-L85)
- [SchcLpwanDiagnosticMethod.java:1-74](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SchcLpwanDiagnosticMethod.java#L1-L74)
- [SchcLpwanDiagnosticTest.java:1-150](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnosticTest.java#L1-L150)

## Architecture Overview
The SCHC LPWAN system classes form a small but important part of the jDLMS server’s integration with RFC 8724 / IEC 62056-8-12 SCHC behavior:

1. Application code constructs `SchcLpwanSetup` and `SchcLpwanDiagnostic` instances using their OBIS instance identifiers.
2. Application code writes COSEM attributes through standard DLMS SET operations.
3. For setup, application code calls helper conversion methods to obtain:
   - A `SchcContext` for compression/decompression.
   - A list of `SchcFrProfile` objects for fragmentation/reassembly.
4. For diagnostics, application code updates counters via setters and exposes them through GET operations.
5. Clients query attributes and invoke reset through normal DLMS access.

```mermaid
sequenceDiagram
    participant App as "Server Application"
    participant Setup as "SchcLpwanSetup"
    participant Engine as "SCHC Engine"
    participant Diag as "SchcLpwanDiagnostic"
    participant Client as "DLMS Client"

    App->>Setup: Configure lpwan_reference, schc_cd_rules, schc_fr_param
    App->>Setup: toSchcContext()
    Setup-->>App: SchcContext
    App->>Engine: Compress/decompress using context

    App->>Setup: toFrProfiles()
    Setup-->>App: List of SchcFrProfile

    App->>Diag: Update counters through setters
    Client->>Diag: GET counters
    Diag-->>Client: Counter values

    Client->>Diag: RESET(0)
    Diag-->>Client: Success
```

**Diagram sources**
- [SchcLpwanSetup.java:1-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L1-L219)
- [SchcLpwanDiagnostic.java:1-185](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L1-L185)
- [SchcLpwanSetupLinkageTest.java:1-280](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L1-L280)

## Detailed Component Analysis

### SCHC-LPWAN Setup Attribute Model
The setup object models four attributes. Logical name is managed by the COSEM framework; attributes 2–4 are declared explicitly.

| Attribute ID | Java field | Type | Access | Default | Notes |
|---|---|---|---|---|---|
| 1 | Managed by base class | Logical name | System-managed | Not set here | Standard COSEM logical name |
| 2 | `lpwanReference` | Octet string | Get/set | Empty bytes | Reference to technology-specific setup object |
| 3 | `schcCdRules` | Array | Get/set | Empty array | SCHC C/D rule structures |
| 4 | `schcFrParam` | Structure | Get/set | Default fragmentation parameters | Rule ID scheme, packet sizing, padding, timers, rule parameters |

The default fragmentation structure encodes:

- Fixed-size rule IDs.
- Zero maximum packet size.
- Eight-bit L2 word padding size.
- Zero padding bits value.
- Zero transmission delay.
- No interleaved transmission.
- Zero window size.
- Empty rule parameter array.

```mermaid
flowchart TD
    Start(["Create SchcLpwanSetup"]) --> InitRef["Initialize lpwan_reference<br/>as empty octet string"]
    InitRef --> InitRules["Initialize schc_cd_rules<br/>as empty array"]
    InitRules --> InitFr["Initialize schc_fr_param<br/>with default structure"]
    InitFr --> Ready(["Setup object ready"])
```

**Diagram sources**
- [SchcLpwanSetup.java:60-110](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L60-L110)
- [SchcLpwanSetup.java:201-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L201-L219)

**Section sources**
- [SchcLpwanSetup.java:1-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L1-L219)
- [SchcLpwanSetupAttribute.java:1-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L1-L75)
- [SchcLpwanSetupTest.java:1-228](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupTest.java#L1-L228)

### SCHC-LPWAN Diagnostic Attribute and Method Model
The diagnostic object models six counters and one method.

| Element | Identifier | Type | Mandatory | Behavior |
|---|---|---|---|---|
| Attribute 2 | `schc_packets_tx_counter` | Double-long unsigned | Yes | Count of transmitted SCHC packets |
| Attribute 3 | `schc_packets_rx_counter` | Double-long unsigned | Yes | Count of received SCHC packets |
| Attribute 4 | `schc_fragments_tx_counter` | Double-long unsigned | Yes | Count of transmitted SCHC fragments |
| Attribute 5 | `schc_fragments_rx_counter` | Double-long unsigned | Yes | Count of received SCHC fragments |
| Attribute 6 | `schc_ack_tx_counter` | Double-long unsigned | Yes | Count of transmitted ACK frames |
| Attribute 7 | `schc_ack_rx_counter` | Double-long unsigned | Yes | Count of received ACK frames |
| Method 1 | `reset` | Consumes integer | Optional per Blue Book notation | Resets all counters when parameter equals zero |

```mermaid
flowchart TD
    Start(["Reset method entry"]) --> CheckType["Validate parameter type is integer"]
    CheckType --> CheckValue{"Parameter equals zero?"}
    CheckValue -->|No| Reject["Throw illegal method access error"]
    CheckValue -->|Yes| ZeroTx["Zero schc_packets_tx_counter"]
    ZeroTx --> ZeroRx["Zero schc_packets_rx_counter"]
    ZeroRx --> ZeroFragTx["Zero schc_fragments_tx_counter"]
    ZeroFragTx --> ZeroFragRx["Zero schc_fragments_rx_counter"]
    ZeroFragRx --> ZeroAckTx["Zero schc_ack_tx_counter"]
    ZeroAckTx --> ZeroAckRx["Zero schc_ack_rx_counter"]
    ZeroAckRx --> Done(["Reset complete"])
    Reject --> Done
```

**Diagram sources**
- [SchcLpwanDiagnostic.java:60-110](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L60-L110)

**Section sources**
- [SchcLpwanDiagnostic.java:1-185](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L1-L185)
- [SchcLpwanDiagnosticAttribute.java:1-85](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanDiagnosticAttribute.java#L1-L85)
- [SchcLpwanDiagnosticMethod.java:1-74](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SchcLpwanDiagnosticMethod.java#L1-L74)
- [SchcLpwanDiagnosticTest.java:1-150](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnosticTest.java#L1-L150)

### SCHC Context Conversion Flow
The setup object does not itself compress packets. Instead, it converts stored `schc_cd_rules` into a `SchcContext` that the SCHC compressor and decompressor can consume.

```mermaid
sequenceDiagram
    participant App as "Server Application"
    participant Setup as "SchcLpwanSetup"
    participant Converter as "SchcSetupConverter"
    participant Engine as "SCHC Compressor/Decompressor"

    App->>Setup: setSchcCdRules(rules)
    App->>Setup: toSchcContext()
    Setup->>Converter: Convert array of rule structures
    Converter-->>Setup: SchcContext
    Setup-->>App: SchcContext
    App->>Engine: Compress(packet, context)
    App->>Engine: Decompress(bytes, context)
```

**Diagram sources**
- [SchcLpwanSetup.java:110-170](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L110-L170)
- [SchcLpwanSetupLinkageTest.java:1-280](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L1-L280)

**Section sources**
- [SchcLpwanSetup.java:110-170](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L110-L170)
- [SchcLpwanSetupLinkageTest.java:1-280](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L1-L280)

### Fragmentation Profile Conversion Flow
The setup object also converts the rule parameters inside `schc_fr_param` into a list of `SchcFrProfile` objects used by the fragmentation/reassembly engine.

```mermaid
flowchart TD
    Start(["Convert schc_fr_param"]) --> CountRules["Determine number of rule parameters"]
    CountRules --> Loop{"For each rule parameter"}
    Loop -->|Yes| MapRule["Map rule_id, lengths, algorithm, reliability mode, timers"]
    MapRule --> AddProfile["Add SchcFrProfile to list"]
    AddProfile --> Loop
    Loop -->|No| ReturnList["Return list of profiles"]
```

**Diagram sources**
- [SchcLpwanSetup.java:170-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L170-L200)
- [SchcLpwanSetupLinkageTest.java:1-280](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L1-L280)

**Section sources**
- [SchcLpwanSetup.java:170-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L170-L200)
- [SchcLpwanSetupLinkageTest.java:1-280](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L1-L280)

## Dependency Analysis
The two system classes depend on:

- COSEM infrastructure: `@CosemClass`, `@CosemAttribute`, `@CosemMethod`, `CosemSnInterfaceObject`.
- Data model: `DataObject` and its typed wrappers.
- SCHC engine integration: `SchcContext`, `SchcFrProfile`, `SchcSetupConverter`, `SchcFrProfile`, and related headers and contexts referenced by tests.
- Error model: `IllegalMethodAccessException`, `MethodResultCode`.

```mermaid
graph LR
    Setup["SchcLpwanSetup"] --> CosemBase["CosemSnInterfaceObject"]
    Setup --> DataObject["DataObject"]
    Setup --> SchcContext["SchcContext"]
    Setup --> SchcFrProfile["SchcFrProfile"]

    Diagnostic["SchcLpwanDiagnostic"] --> CosemBase
    Diagnostic --> DataObject
    Diagnostic --> IllegalAccess["IllegalMethodAccessException"]
    Diagnostic --> MethodResult["MethodResultCode"]

    SetupAttr["SchcLpwanSetupAttribute"] --> InterfaceClass["InterfaceClass"]
    DiagAttr["SchcLpwanDiagnosticAttribute"] --> InterfaceClass
    DiagMethod["SchcLpwanDiagnosticMethod"] --> InterfaceClass
```

**Diagram sources**
- [SchcLpwanSetup.java:1-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L1-L219)
- [SchcLpwanDiagnostic.java:1-185](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L1-L185)
- [SchcLpwanSetupAttribute.java:1-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L1-L75)
- [SchcLpwanDiagnosticAttribute.java:1-85](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanDiagnosticAttribute.java#L1-L85)
- [SchcLpwanDiagnosticMethod.java:1-74](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SchcLpwanDiagnosticMethod.java#L1-L74)

**Section sources**
- [SchcLpwanSetup.java:1-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L1-L219)
- [SchcLpwanDiagnostic.java:1-185](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L1-L185)
- [SchcLpwanSetupAttribute.java:1-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L1-L75)
- [SchcLpwanDiagnosticAttribute.java:1-85](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanDiagnosticAttribute.java#L1-L85)
- [SchcLpwanDiagnosticMethod.java:1-74](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SchcLpwanDiagnosticMethod.java#L1-L74)

## Performance Considerations
- The setup class stores `DataObject` values directly. Converting rules to `SchcContext` or `SchcFrProfile` allocates new lists and objects, so repeated conversions should be avoided if the same rule set is used frequently.
- Diagnostic counters use `DataObject` wrappers around numeric values. The getters return primitive `long` values, which avoids unnecessary allocations during attribute reads.
- Because these classes are storage and diagnostic adapters, they do not perform packet processing themselves; performance-sensitive compression, decompression, and fragmentation logic resides in the SCHC engine classes.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Setup Attribute Validation Errors
| Symptom | Likely cause | Expected behavior |
|---|---|---|
| Setting `schc_cd_rules` throws an argument exception | Value is not an array | The setter rejects non-array values |
| Setting `schc_fr_param` throws an argument exception | Value is not a structure | The setter rejects non-structure values |
| Converting rules to `SchcContext` throws an invalid argument exception | Rule structure or field descriptor violates Blue Book constraints | Exception message identifies the failing structure path |
| Converting fragmentation parameters throws an unsupported operation exception | Unsupported RCS algorithm or other profile constraint | Exception indicates unsupported conversion |

Relevant test coverage includes:

- Default attribute values.
- Round-trip storage of rule structures and fragmentation parameters.
- Rejection of wrong attribute types.
- End-to-end compression and decompression using the converted context.
- Mapping of rule parameters into fragmentation profiles.

**Section sources**
- [SchcLpwanSetupTest.java:1-228](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupTest.java#L1-L228)
- [SchcLpwanSetupLinkageTest.java:1-280](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L1-L280)

### Diagnostic Reset Errors
| Symptom | Likely cause | Expected behavior |
|---|---|---|
| Calling `reset` with a boolean or wrong type throws an illegal method access error | Parameter type mismatch | DLMS method invocation fails with type-unmatched semantics |
| Calling `reset` with a nonzero integer throws an illegal method access error | Parameter value mismatch | DLMS method invocation fails because only zero is accepted |
| Counters remain at zero after construction | No application code has updated them yet | Expected; counters are initialized to zero |

**Section sources**
- [SchcLpwanDiagnosticTest.java:1-150](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnosticTest.java#L1-L150)
- [SchcLpwanDiagnostic.java:60-110](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanDiagnostic.java#L60-L110)

## Conclusion
The `schcLpwanSetup` and `schcLpwanDiagnostic` system classes provide the Blue Book Ed. 16 §4.16.2 foundation required by the SCHC LPWAN adaptation layer:

- `schcLpwanSetup` is a configurable storage object that holds LPWAN references, SCHC rules, and fragmentation parameters, and converts them into engine-ready structures.
- `schcLpwanDiagnostic` is a read-only diagnostic object that exposes SCHC-related counters and supports a standardized reset operation.

Together with their attribute and method metadata enums, they integrate cleanly into the jDLMS COSEM server while leaving actual compression, fragmentation, and link-layer behavior to the dedicated SCHC engine components.

[No sources needed since this section summarizes without analyzing specific files]