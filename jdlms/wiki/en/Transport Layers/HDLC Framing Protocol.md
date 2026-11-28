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

# HDLC Framing Protocol

<cite>
**Referenced Files in This Document**   
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [HdlcFrame.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java)
- [HdlcMessageDecoder.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java)
- [HdlcDispatcher.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java)
- [HdlcConnection.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java)
- [AbstractHdlcConnectionFactory.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/AbstractHdlcConnectionFactory.java)
- [FcsCalc.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FcsCalc.java)
- [FrameType.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameType.java)
- [HdlcAddress.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java)
- [HdlcAddressPair.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [HdlcFrameTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java)
- [FcsCalcTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/FcsCalcTest.java)
</cite>

## Update Summary
**Changes Made**
- Updated HdlcDispatcher and HdlcConnection to implement GB Ed.10 §8.4.5.6.3 inactivity time-out link release on both sides
- Enhanced HdlcMessageDecoder with unexpected-frame tolerance through InvalidFrameHandler interface
- Added detailed documentation for inactivity timeout configuration and behavior
- Updated troubleshooting section with new timeout-related guidance

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [HDLC Frame Structure and Error Detection](#hdlc-frame-structure-and-error-detection)
7. [Configuration Guide](#configuration-guide)
8. [Client-to-Server Message Flow](#client-to-server-message-flow)
9. [Compatibility Considerations](#compatibility-considerations)
10. [Troubleshooting Guide](#troubleshooting-guide)
11. [Migration from Raw Serial to Framed HDLC](#migration-from-raw-serial-to-framed-hdlc)
12. [Performance Considerations](#performance-considerations)
13. [Conclusion](#conclusion)

## Introduction
This document explains the HDLC framing implementation used by jDLMS for IEC 62056 DLMS over serial and TCP transport. It covers:

- HDLC frame structure, including address fields, control field, information field, and frame check sequence.
- Control characters and frame types used by the jDLMS HDLC layer.
- FCS-based error detection and flag handling with support for consecutive frame processing.
- Configuration through `HdlcSettings` and `HdlcTcpSettings`.
- Client-side HDLC state and message flow, including segmentation, acknowledgements, and receive-ready processing.
- **New**: Inactivity time-out link release per GB Ed.10 §8.4.5.6.3 on both client and server sides.
- **Enhanced**: Unexpected frame tolerance through the InvalidFrameHandler interface.
- Compatibility with different meter vendors such as Kampstrup, Iskra, and Landis+Gyr.
- Troubleshooting guidance for framing errors, address conflicts, timing issues, and inactivity timeouts.
- Practical migration patterns from raw serial communication to framed HDLC communication.

The implementation is focused on the client side and integrates with the DLMS session layer. The server-side HDLC support exists but this document emphasizes client configuration and behavior.

## Project Structure
The HDLC-related code is primarily located under:

- `org.openmuc.jdlms.sessionlayer.hdlc`: low-level HDLC frame, addressing, decoding, connection management, and checksum logic.
- `org.openmuc.jdlms.sessionlayer.client.HdlcLayer`: HDLC session-layer client behavior, sequencing, segmentation, and acknowledgement handling.
- `org.openmuc.jdlms.settings.client`: settings interfaces for HDLC over serial and TCP.
- `org.openmuc.jdlms.SerialConnectionBuilder` and `org.openmuc.jdlms.TcpConnectionBuilder`: builder classes that construct HDLC-capable connections.

```mermaid
graph TB
    subgraph "Client Session Layer"
        HdlcLayerNode["HdlcLayer<br/>sequencing, segmentation, RR handling"]
    end

    subgraph "HDLC Low-Level Layer"
        HdlcFrameNode["HdlcFrame<br/>frame decode/encode"]
        HdlcMessageDecoderNode["HdlcMessageDecoder<br/>flag and length handling"]
        HdlcDispatcherNode["HdlcDispatcher<br/>connection factory + inactivity timeout"]
        HdlcConnectionNode["HdlcConnection<br/>inactivity watchdog + link management"]
        FcsCalcNode["FcsCalc<br/>IEC 62056-46 FCS"]
        FrameTypeNode["FrameType<br/>control field classification"]
        HdlcAddressNode["HdlcAddress<br/>logical and physical address"]
        HdlcAddressPairNode["HdlcAddressPair<br/>source/destination pair"]
    end

    subgraph "Configuration"
        HdlcSettingsNode["HdlcSettings<br/>address pair, max information length"]
        HdlcTcpSettingsNode["HdlcTcpSettings<br/>TCP bridging settings"]
        SerialBuilderNode["SerialConnectionBuilder<br/>serial + optional IEC 62056-21 handshake"]
        TcpBuilderNode["TcpConnectionBuilder<br/>TCP or UDP with HDLC or wrapper"]
    end

    HdlcLayerNode --> HdlcFrameNode
    HdlcLayerNode --> HdlcMessageDecoderNode
    HdlcLayerNode --> HdlcDispatcherNode
    HdlcDispatcherNode --> HdlcConnectionNode
    HdlcFrameNode --> FcsCalcNode
    HdlcFrameNode --> FrameTypeNode
    HdlcFrameNode --> HdlcAddressNode
    HdlcFrameNode --> HdlcAddressPairNode
    HdlcLayerNode --> HdlcSettingsNode
    SerialBuilderNode --> HdlcSettingsNode
    TcpBuilderNode --> HdlcTcpSettingsNode
```

**Diagram sources**
- [HdlcLayer.java:1-100](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L100)
- [HdlcFrame.java:1-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L120)
- [HdlcMessageDecoder.java:1-80](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L1-L80)
- [HdlcDispatcher.java:1-186](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L1-L186)
- [HdlcConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L1-L200)
- [FcsCalc.java:1-60](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FcsCalc.java#L1-L60)
- [FrameType.java:1-62](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameType.java#L1-L62)
- [HdlcAddress.java:1-80](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L80)
- [HdlcAddressPair.java:1-40](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L40)
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)
- [SerialConnectionBuilder.java:120-200](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L120-L200)
- [TcpConnectionBuilder.java:80-160](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L80-L160)

## Core Components
- **HdlcFrame**: Encodes and decodes an HDLC frame, including frame format, addresses, control field, information field, and FCS validation. Now includes proper N(R) field handling for RR/RNR frames and conditional LLC header stripping.
- **HdlcMessageDecoder**: Reads byte streams, validates flags, extracts frames based on the length field, and delegates frame parsing to `HdlcFrame.decode`. Enhanced to handle flag bytes between consecutive frames and provides invalid frame handling capabilities through the `InvalidFrameHandler` interface.
- **HdlcDispatcher**: Connection factory that manages HDLC connections with configurable inactivity time-outs per GB Ed.10 §8.4.5.6.3. Provides default 120-second inactivity timeout and supports both TCP/UDP and serial transports.
- **HdlcConnection**: Manages individual HDLC connections with inactivity watchdog timer, physical layer activity tracking, and automatic link release when no octets are exchanged within the configured timeout period.
- **FcsCalc**: Computes the two-FCS value required by IEC 62056-46, providing update, generation, and validation methods.
- **FrameType**: Enumerates control-field frame types such as INFORMATION, RECEIVE_READY, RECEIVE_NOT_READY, DISCONNECT, FRAME_REJECT, UNNUMBERED_INFORMATION, and UNNUMBERED_ACKNOWLEDGE.
- **HdlcAddress**: Encodes and decodes logical and physical device addresses according to IEC 62056-46 address rules.
- **HdlcAddressPair**: Represents a source-destination address pair used to identify a connection and match incoming frames.
- **HdlcLayer**: Client-side HDLC session layer managing send/receive sequences, segmentation, acknowledgements, and RR/RNR handling with proper sequence number management.
- **HdlcSettings**: Interface exposing the HDLC address pair and maximum information length.
- **HdlcTcpSettings**: Extends TCP settings and HDLC settings for TCP-to-HDLC bridging scenarios.

**Updated** The HDLC stack now implements comprehensive inactivity time-out link release on both sides per GB Ed.10 §8.4.5.6.3, with HdlcDispatcher providing default 120-second timeout and HdlcConnection implementing the actual watchdog mechanism.

**Section sources**
- [HdlcFrame.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L200)
- [HdlcMessageDecoder.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L1-L200)
- [HdlcDispatcher.java:1-186](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L1-L186)
- [HdlcConnection.java:1-504](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L1-L504)
- [FcsCalc.java:1-135](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FcsCalc.java#L1-L135)
- [FrameType.java:1-62](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameType.java#L1-L62)
- [HdlcAddress.java:1-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L120)
- [HdlcAddressPair.java:1-72](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L72)
- [HdlcLayer.java:1-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L120)
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)

## Architecture Overview
The HDLC stack sits between the transport layer and the higher-level DLMS session layer. For serial connections, it can optionally negotiate IEC 62056-21 mode E before entering HDLC. For TCP connections, it operates directly over TCP or UDP using either HDLC framing or a wrapper framing mode.

**Updated** The architecture now includes comprehensive inactivity time-out management at both the dispatcher and connection levels, ensuring compliance with GB Ed.10 §8.4.5.6.3 requirements.

```mermaid
graph TB
    App["Application using DlmsConnection"]
    SessionLayer["DLMS Session Layer"]
    HdlcSession["HdlcLayer (client)"]
    HdlcDispatcher["HdlcDispatcher<br/>inactivity timeout: 120s default"]
    HdlcConnection["HdlcConnection<br/>watchdog timer"]
    Transport["Transport Layer"]
    Serial["Serial Port"]
    TcpUdp["TCP / UDP"]
    Meter["Meter Device"]

    App --> SessionLayer
    SessionLayer --> HdlcSession
    HdlcSession --> HdlcDispatcher
    HdlcDispatcher --> HdlcConnection
    HdlcConnection --> Transport
    Transport --> Serial
    Transport --> TcpUdp
    Serial --> Meter
    TcpUdp --> Meter
    
    Watchdog["Inactivity Watchdog<br/>GB Ed.10 §8.4.5.6.3"] --> HdlcConnection
```

**Diagram sources**
- [HdlcLayer.java:1-100](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L100)
- [HdlcDispatcher.java:1-186](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L1-L186)
- [HdlcConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L1-L200)
- [SerialConnectionBuilder.java:180-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L180-L242)
- [TcpConnectionBuilder.java:80-160](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L80-L160)

## Detailed Component Analysis

### HDLC Frame and Address Model
`HdlcFrame` represents a parsed HDLC frame. Its key responsibilities include:

- Parsing the frame format byte and determining whether the frame is segmented.
- Reading destination and source addresses using variable-length encoding.
- Reading the control field and mapping it to a `FrameType`.
- Extracting the information field when present with conditional LLC header stripping.
- Validating both FCS values required by IEC 62056-46.
- Providing accessors for frame type, information field, sequence numbers, segmentation status, control field, address pair, and encoded length.

**Updated** RR and RNR factory frames now properly set N(R) fields according to Green Book Ed.10 specifications, and LLC header stripping is made conditional based on actual LLC presence detection.

`HdlcAddress` supports one-byte, two-byte, and four-byte address forms. It enforces upper bounds for logical and physical IDs, encodes addresses with stop bits, and provides utilities for broadcast, no-station, and calling-address checks. `HdlcAddressPair` identifies a connection uniquely by combining source and destination addresses, with special equality semantics for calling addresses.

```mermaid
classDiagram
    class HdlcFrame {
        -frameType
        -informationField
        -sendSequence
        -receiveSequence
        -segmented
        -controlField
        -addressPair
        -length
        +decode(frame)
        +getFrameType()
        +getInformationFieldWithoutLlc()
        +getSendSequence()
        +getReceiveSequence()
        +isSegmented()
        +getAddressPair()
        +encode()
    }

    class HdlcAddress {
        -byteLength
        -logicalId
        -physicalId
        +getLogicalId()
        +getPhysicalId()
        +getLength()
        +encode()
        +decode(data, length)
        +isAllStation()
        +isNoStation()
        +isCalling()
    }

    class HdlcAddressPair {
        -source
        -destination
        +source()
        +destination()
        +switchedPair()
        +equals(o)
        +hashCode()
    }

    HdlcFrame --> HdlcAddress : "uses"
    HdlcFrame --> HdlcAddressPair : "contains"
```

**Diagram sources**
- [HdlcFrame.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L200)
- [HdlcAddress.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L200)
- [HdlcAddressPair.java:1-72](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L72)

**Section sources**
- [HdlcFrame.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L200)
- [HdlcAddress.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L200)
- [HdlcAddressPair.java:1-72](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L72)

### Enhanced HDLC Decoding Pipeline
`HdlcMessageDecoder.decode` performs streaming HDLC framing with enhanced error handling:

1. Clears any existing timeout so flag scanning does not block.
2. Reads the first flag byte and validates it.
3. Repeatedly reads the frame-format bytes and length field.
4. Validates the minimum length.
5. Reads the complete frame payload.
6. Wraps the raw frame with flags for raw-message capture if requested.
7. Reads the ending flag and validates it.
8. Calls `HdlcFrame.decode`, catching invalid frames and delegating to `InvalidFrameHandler` when provided.
9. Uses `skipFlagFill` to handle flag bytes between consecutive frames per IEC 62056-46 requirements.
10. Returns all successfully decoded frames.

**Updated** The decoder now properly handles flag octets between consecutive frames, treating them as both closing flags of one frame and opening flags of the next, as specified in Green Book Ed.10 section 8.4.1.2. The `InvalidFrameHandler` interface allows callers to decide how to react to undefined control fields or FCS errors.

```mermaid
flowchart TD
    Start(["Start decode"]) --> ReadFlag["Read starting flag"]
    ReadFlag --> ValidateFlag{"Flag equals 0x7E?"}
    ValidateFlag -->|No| ThrowInvalid["Throw HDLC invalid flag exception"]
    ValidateFlag -->|Yes| ReadFormat["Read frame format and length"]
    ReadFormat --> ValidateLength{"Length at least 2?"}
    ValidateLength -->|No| ThrowLength["Throw invalid length exception"]
    ValidateLength -->|Yes| ReadPayload["Read frame payload"]
    WrapRaw["Wrap with flags for raw message capture"]
    ReadEndFlag["Read ending flag"]
    ValidateEndFlag{"Flag equals 0x7E?"}
    ParseFrame["Parse frame via HdlcFrame.decode"]
    AddToList["Add frame to list"]
    SkipFlags["Skip flag fill between frames"]
    MoreData{"More data available?"}
    ReturnFrames(["Return frames"])

    ReadPayload --> WrapRaw --> ReadEndFlag --> ValidateEndFlag
    ValidateEndFlag -->|No| ThrowInvalid
    ValidateEndFlag -->|Yes| ParseFrame --> AddToList --> SkipFlags --> MoreData
    MoreData -->|Yes| ReadFormat
    MoreData -->|No| ReturnFrames
```

**Diagram sources**
- [HdlcMessageDecoder.java:20-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L20-L180)
- [HdlcFrame.java:80-160](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L80-L160)

**Section sources**
- [HdlcMessageDecoder.java:20-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L20-L180)

### Inactivity Time-Out Link Release Implementation
**New Section**: The HDLC stack now implements comprehensive inactivity time-out link release per GB Ed.10 §8.4.5.6.3.

`HdlcDispatcher` provides the default inactivity timeout configuration:
- Default timeout: 120 seconds (matching IEC HDLC setup IC attribute 8)
- Configurable via `setInactivityTimeout()` method
- Applied to newly created connections only
- Can be disabled by setting timeout to 0

`HdlcConnection` implements the actual watchdog mechanism:
- Tracks last physical layer activity using nanosecond precision
- Runs periodic checks (timeout/4 granularity) to detect inactivity
- Automatically releases the data link when timeout expires
- Notifies all registered listeners via `connectionInterrupted()` callback
- Closes the physical layer, triggering cleanup and cache eviction

The implementation ensures compliance with GB Ed.10 §8.4.5.6.3 by releasing the data link when no octets are sent or received within the configured timeout period.

```mermaid
stateDiagram-v2
    [*] --> Active
    Active --> Active : Activity detected
    Active --> Timeout : No activity for timeout period
    Timeout --> Released : Data link disconnected
    Released --> [*]
    
    note right of Timeout : GB Ed.10 §8.4.5.6.3<br/>Default: 120 seconds
    note right of Active : Watchdog running<br/>Activity resets timer
```

**Diagram sources**
- [HdlcDispatcher.java:40-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L40-L120)
- [HdlcConnection.java:40-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L40-L200)

**Section sources**
- [HdlcDispatcher.java:40-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L40-L120)
- [HdlcConnection.java:40-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L40-L200)

### FCS Calculation and Validation
`FcsCalc` implements the IEC 62056-46 Annex A FCS algorithm:

- Uses a precomputed lookup table keyed by a bit-reversed polynomial constant.
- Initializes FCS to `0xFFFF`.
- Updates FCS per byte.
- Produces two bytes for the FCS value.
- Validates that after including the FCS bytes, the computed FCS equals the expected good value.

This supports frames with two FCS fields, where the first FCS is automatically part of the second FCS computation.

**Section sources**
- [FcsCalc.java:1-135](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FcsCalc.java#L1-L135)
- [FcsCalcTest.java:1-97](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/FcsCalcTest.java#L1-L97)

### Frame Types and Control Field Semantics
`FrameType` defines the control-field patterns recognized by the decoder:

- INFORMATION: carries user data.
- RECEIVE_READY: acknowledges received frames without new data.
- RECEIVE_NOT_READY: indicates temporary inability to receive.
- SET_NORMAL_RESPONSEMODE: sets normal response mode.
- DISCONNECT: initiates disconnect.
- UNNUMBERED_ACKNOWLEDGE: unnumbered acknowledgment.
- DISCONNECT_MODE: disconnect mode indication.
- FRAME_REJECT: rejects a malformed or unsupported frame.
- UNNUMBERED_INFORMATION: unnumbered information frame.

Unknown control fields are mapped to `ERR_INVALID_TYPE`, which causes `HdlcFrame.decode` to throw `FrameInvalidException` with a `FrameRejectReason`.

**Section sources**
- [FrameType.java:1-62](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameType.java#L1-L62)
- [HdlcFrame.java:120-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L120-L200)

## HDLC Frame Structure and Error Detection
An HDLC frame in jDLMS contains:

- **Frame format byte**: Indicates frame format and segmentation.
- **Length field**: Length of the frame content following the length field.
- **Destination address**: Variable-length logical and optional physical address.
- **Source address**: Variable-length logical and optional physical address.
- **Control field**: Determines frame type and includes sequence bits for certain frames.
- **Information field**: Optional; carries DLMS APDU or COSEM data, sometimes preceded by LLC bytes.
- **First FCS**: Two-byte checksum covering everything up to this point.
- **Second FCS**: Two-byte checksum covering everything up to and including the first FCS.

Error detection mechanisms include:

- Flag validation: the decoder expects `0x7E` as start and end markers.
- Length validation: the length field must be at least 2.
- Address validation: address decoding enforces allowed lengths and bounds.
- Control field validation: unknown control fields raise `FrameInvalidException`.
- FCS validation: every valid frame must pass two FCS checks.
- Invalid frame handling: provides structured error reporting through `InvalidFrameHandler` interface.
- **Enhanced**: Unexpected frame tolerance allows secondary stations to respond appropriately to undefined control fields.

Tests demonstrate real-world captured frames from meters and validate FCS calculation across many patterns.

**Section sources**
- [HdlcFrame.java:80-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L80-L200)
- [HdlcMessageDecoder.java:40-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L40-L180)
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [FcsCalcTest.java:1-97](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/FcsCalcTest.java#L1-L97)

## Configuration Guide

### HdlcSettings
`HdlcSettings` exposes:

- `addressPair()`: source and destination HDLC addresses.
- `hdlcMaxInformationLength()`: maximum number of bytes allowed in an HDLC information field.

For serial connections, `SerialConnectionBuilder` creates an internal `HdlcSettingsImpl` that derives:

- Client address from the DLMS client ID.
- Server address from the logical device ID and optional physical device ID.
- Baud rate, baud-rate change delay, IEC 62056-21 handshake mode, and optional IEC 21 address.

For TCP connections, `TcpConnectionBuilder` creates an internal `TcpSettingsImpl` implementing `HdlcTcpSettings`. It provides:

- Remote IP address.
- Remote port.
- Transport protocol selection between TCP and UDP.
- HDLC address pair derived from client ID, logical device ID, and physical device ID.

Important note: `HdlcSettings` and `HdlcTcpSettings` do not expose polling mode, response timeout, or retry parameters directly. Those concerns are handled elsewhere:

- Response timeout is defined by the base `Settings.responseTimeout()` API.
- Polling behavior is typically controlled at the DLMS application level or higher layers, not by the HDLC framing layer itself.
- Retry policies are generally managed by the caller or higher-level connection management code.

```mermaid
classDiagram
    class Settings {
        +responseTimeout()
        +hdlcMaxInformationLength()
        +rawMessageListener()
    }

    class HdlcSettings {
        +addressPair()
        +hdlcMaxInformationLength()
    }

    class HdlcTcpSettings {
    }

    class SerialConnectionBuilder_HdlcSettingsImpl {
        -serialPortName
        -baudrate
        -baudrateChangeTime
        -iec21Handshake
        -iec21Address
        +serialPortName()
        +addressPair()
        +baudrate()
        +baudrateChangeDelay()
        +iec21Handshake()
        +iec21Address()
    }

    class TcpConnectionBuilder_TcpSettingsImpl {
        -inetAddress
        -port
        -transportProtocol
        +inetAddress()
        +tranportProtocol()
        +port()
        +addressPair()
    }

    Settings <|-- HdlcSettings
    HdlcSettings <|-- HdlcTcpSettings
    SerialConnectionBuilder_HdlcSettingsImpl ..|> HdlcSettings
    TcpConnectionBuilder_TcpSettingsImpl ..|> HdlcTcpSettings
```

**Diagram sources**
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)
- [SerialConnectionBuilder.java:180-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L180-L242)
- [TcpConnectionBuilder.java:120-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L187)

**Section sources**
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)
- [SerialConnectionBuilder.java:180-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L180-L242)
- [TcpConnectionBuilder.java:120-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L187)

### Inactivity Timeout Configuration
**New Section**: Configure HDLC inactivity timeouts for compliance with GB Ed.10 §8.4.5.6.3.

The default inactivity timeout is 120 seconds, matching the IEC HDLC setup IC attribute 8. Configure via:

- `HdlcDispatcher.setInactivityTimeout(long timeoutMillis)`: Sets global default for new connections
- `HdlcConnection.setInactivityTimeout(long timeoutMillis)`: Changes live connection timeout
- Set to 0 to disable the watchdog entirely

Behavior:
- Timeout restarts on every octet sent or received
- Watchdog runs periodically (timeout/4 milliseconds)
- On timeout: releases data link, notifies listeners, closes physical layer
- Particularly important for unreliable links and long idle periods

**Section sources**
- [HdlcDispatcher.java:40-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L40-L120)
- [HdlcConnection.java:40-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L40-L200)

### Address Configuration
- **Client address**: Usually derived from the DLMS client ID.
- **Server address**: Derived from logical device ID and optional physical device ID.
- **Broadcast and reserved addresses**: `HdlcAddress` provides helpers for all-station, no-station, and calling addresses. These are important for vendor-specific behaviors and event notifications.

When configuring meters:

- Use the logical device ID configured in the meter.
- Use the physical device ID only if the meter requires it for multi-drop or device identification.
- Ensure the client address does not conflict with the server address.
- Avoid using broadcast or no-station addresses as source addresses.

**Section sources**
- [HdlcAddress.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L200)
- [HdlcAddressPair.java:1-72](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L72)
- [SerialConnectionBuilder.java:180-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L180-L242)
- [TcpConnectionBuilder.java:120-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L187)

## Client-to-Server Message Flow
The client-side `HdlcLayer` manages HDLC framing around DLMS messages with proper sequence number handling:

1. **Open**: The layer opens the underlying HDLC connection and negotiates parameters such as receive information length and receive window size.
2. **Send**:
   - If the message fits within the negotiated maximum, it is sent as a single INFORMATION frame.
   - If the message exceeds the maximum, it is segmented into multiple INFORMATION frames.
   - Each INFORMATION frame carries a send sequence number and a receive sequence number.
   - Frames may include an LLC header depending on the meter's expectations.
3. **Receive**:
   - INFORMATION frames advance the expected receive sequence number.
   - Segmented frames are buffered until the final segment arrives.
   - RR frames acknowledge previously sent frames up to the indicated sequence without advancing the receive sequence.
   - The layer sends RR acknowledgements for segmented frames with proper N(R) field handling.
4. **Close**: The layer disconnects the HDLC connection and resets sequencing state.

**Updated** RR/RNR frames now properly set and handle N(R) fields according to Green Book Ed.10 specifications, ensuring correct sequence number management. The connection also monitors inactivity and automatically releases the link per GB Ed.10 §8.4.5.6.3.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant HdlcLayer as "HdlcLayer"
    participant Dispatcher as "HdlcDispatcher"
    participant Connection as "HdlcConnection"
    participant Meter as "Meter"

    App->>HdlcLayer: "startListening(listener)"
    HdlcLayer->>Dispatcher: "getHdlcConnection(settings)"
    Dispatcher->>Connection: "create connection with timeout"
    Connection-->>HdlcLayer: "open(settings)"
    Connection-->>HdlcLayer: "parameters negotiated"

    App->>HdlcLayer: "send(DLMS message)"
    alt "Message fits in one frame"
        HdlcLayer->>Connection: "send(frame)"
        Connection->>Meter: "transmit"
    else "Message too large"
        HdlcLayer->>Connection: "send(segmented INFORMATION frame)"
        Connection->>Meter: "transmit"
    end

    Note over Connection,Meter: Inactivity watchdog running<br/>(default 120s)
    
    Meter-->>Connection: "INFORMATION or RR frame"
    Connection-->>HdlcLayer: "dataReceived(frame)"
    alt "INFORMATION frame"
        HdlcLayer->>HdlcLayer: "increment receive sequence"
    else "RR/RNR frame"
        HdlcLayer->>HdlcLayer: "acknowledge up to N(R)-1"
    end
    
    alt "Segmented frame"
        HdlcLayer->>HdlcLayer: "buffer segment"
        HdlcLayer->>Connection: "send RR acknowledgement with proper N(R)"
    else "Complete frame"
        HdlcLayer->>App: "dataReceived(COSEM frame)"
    end

    Note over Connection: Watchdog detects inactivity<br/>after timeout period
    Connection->>Connection: "release data link"
    Connection->>HdlcLayer: "connectionInterrupted(event)"

    App->>HdlcLayer: "close()"
    HdlcLayer->>Connection: "disconnect(settings)"
```

**Diagram sources**
- [HdlcLayer.java:60-160](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L60-L160)
- [HdlcLayer.java:200-400](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L200-L400)
- [HdlcDispatcher.java:100-186](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L100-L186)
- [HdlcConnection.java:150-504](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L150-L504)

**Section sources**
- [HdlcLayer.java:60-160](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L60-L160)
- [HdlcLayer.java:200-400](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L200-L400)

## Compatibility Considerations
The tests and comments reference several real-meter families:

- **Kampstrup**: Initial answer frames are validated in tests.
- **Iskra**: Tests include frames from Iskra meters and verify address extraction and frame type recognition.
- **Landis+Gyr**: Comments mention captures from Landis+Gyr devices.

Vendor compatibility considerations:

- Some meters use LLC headers in the information field; the HDLC layer supports adding or omitting LLC bytes during segmentation and frame creation.
- Physical device addresses may be required for certain meters; configure the logical and physical device IDs appropriately.
- Some meters may expect specific control-field behavior or response modes; ensure the negotiated parameters match the meter's capabilities.
- Event notifications may use calling addresses or broadcast addresses; `HdlcAddress` helpers help detect these cases.
- **Enhanced**: The improved RR/RNR frame handling ensures better compatibility with meters that strictly follow Green Book Ed.10 sequence number requirements.
- **New**: Inactivity timeout compliance ensures interoperability with meters expecting GB Ed.10 §8.4.5.6.3 behavior.

**Section sources**
- [HdlcFrameTest.java:1-137](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTest.java#L1-L137)
- [HdlcAddress.java:120-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L120-L200)
- [HdlcLayer.java:100-160](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L100-L160)

## Troubleshooting Guide

### Framing Errors
Symptoms:

- Invalid flag exceptions.
- Invalid length exceptions.
- Invalid frame type exceptions.
- FCS validation failures.

Checks:

- Verify that the transport stream uses `0x7E` as the HDLC flag.
- Confirm that the length field is at least 2.
- Inspect captured frames to ensure FCS values are correct.
- Check whether the meter returns unframed data when expecting HDLC framing.
- **Enhanced**: Use the `InvalidFrameHandler` interface to get detailed error information for frames that fail decoding. Secondary stations should respond to undefined control fields with FRMR responses per GB Ed.10 §8.4.3.9.

Relevant code paths:

- Flag validation and frame reading: [HdlcMessageDecoder.java:40-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L40-L180).
- Frame parsing and FCS validation: [HdlcFrame.java:80-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L80-L200).
- FCS algorithm: [FcsCalc.java:1-135](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FcsCalc.java#L1-L135).
- Invalid frame handling: [HdlcMessageDecoder.InvalidFrameHandler](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L35-L65).

### Inactivity Timeout Issues
**New Section**: Symptoms and solutions for inactivity timeout-related problems.

Symptoms:

- Connections unexpectedly released after idle periods.
- `SocketTimeoutException` during frame reception.
- Frequent reconnection attempts.
- `connectionInterrupted()` callbacks with inactivity timeout messages.

Checks:

- Verify the inactivity timeout setting matches your application requirements.
- Ensure the default 120-second timeout is appropriate for your use case.
- Check if the meter responds frequently enough to keep the link active.
- Consider increasing timeout for slow meters or batch operations.
- Disable timeout (set to 0) only if you understand the implications.

Configuration:

- Global default: `HdlcDispatcher.instance().setInactivityTimeout(timeoutMillis)`
- Per connection: `hdlcConnection.setInactivityTimeout(timeoutMillis)`
- Disable: `setInactivityTimeout(0)`

Relevant code paths:

- Inactivity watchdog: [HdlcConnection.checkInactivity](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L150-L200)
- Watchdog configuration: [HdlcConnection.restartInactivityWatchdog](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnection.java#L100-L150)
- Dispatcher defaults: [HdlcDispatcher.DEFAULT_INACTIVITY_TIMEOUT_MILLIS](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L40-L50)

### Address Conflicts
Symptoms:

- Frames dropped due to address mismatch.
- Unexpected connection matching behavior.
- Events not delivered to the expected client.

Checks:

- Ensure client and server addresses do not overlap.
- Verify logical device ID matches the meter's configuration.
- Verify physical device ID only when required by the meter.
- Watch for calling addresses in responses; they affect address-pair equality.

Relevant code paths:

- Address encoding and validation: [HdlcAddress.java:1-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L200).
- Address-pair matching: [HdlcAddressPair.java:1-72](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L72).
- Builder-derived addresses: [SerialConnectionBuilder.java:180-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L180-L242), [TcpConnectionBuilder.java:120-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L187).

### Timing Problems
Symptoms:

- Timeouts during frame reception.
- Missed segments.
- Intermittent connectivity.

Checks:

- Adjust response timeout at the settings layer.
- Ensure the transport layer timeout is appropriate for serial or network conditions.
- Verify that the meter responds within the configured timeout.
- For serial links, confirm baud rate and handshake settings match the meter.

Relevant code paths:

- Base settings timeout API: [Settings.java:32-50](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L32-L50).
- HDLC settings interface: [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29).
- Serial handshake and baud-rate configuration: [SerialConnectionBuilder.java:80-160](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L80-L160).

### Sequence and Acknowledgement Issues
Symptoms:

- Duplicate or missing DLMS messages.
- Segmentation not completing.
- RR frames not advancing progress.

Checks:

- Confirm that INFORMATION frames advance the receive sequence.
- Confirm that RR frames acknowledge sent frames up to the indicated sequence without advancing the receive sequence.
- Check that segmented frames are buffered and concatenated correctly.
- **Enhanced**: Verify that RR/RNR frames have proper N(R) field values set according to Green Book Ed.10 specifications.

Relevant code paths:

- Sequence handling and RR processing: [HdlcLayer.java:200-400](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L200-L400).
- Send queue and acknowledgment clearing: [HdlcLayer.java:240-400](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L240-L400).
- RR/RNR frame factory methods: [HdlcFrame.newReceiveReadyFrame](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L230-L241), [HdlcFrame.newReceiveNotReadyFrame](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L280-L301).

## Migration from Raw Serial to Framed HDLC
Many legacy meter integrations communicate using raw serial bytes without HDLC framing. Migrating to jDLMS HDLC involves:

1. Identify whether the meter uses IEC 62056-21 mode E handshake.
   - If yes, enable handshake through `SerialConnectionBuilder.enableHandshake()` or `setIec21Address()`.
   - If no, disable handshake and start HDLC directly using `disableHandshake()`.
2. Configure serial parameters:
   - Set the correct serial port name.
   - Set the correct baud rate.
   - Optionally set the baud-rate change delay for handshake.
3. Configure DLMS identifiers:
   - Set the client ID, logical device ID, and physical device ID.
   - Map these to HDLC addresses through the builder.
4. Replace raw serial reads/writes with `DlmsConnection` operations built via `SerialConnectionBuilder`.
5. Validate with captured frames from the meter.
6. If moving to TCP bridging, use `TcpConnectionBuilder.useHdlc()` and configure IP, port, and transport protocol.
7. **New**: Configure appropriate inactivity timeout based on your meter's communication patterns.

```mermaid
flowchart TD
    Start(["Legacy raw serial integration"]) --> DetermineHandshake["Determine whether meter uses IEC 62056-21 handshake"]
    DetermineHandshake -->|Yes| EnableHandshake["Enable handshake and configure IEC 21 address"]
    DetermineHandshake -->|No| DisableHandshake["Disable handshake and use direct HDLC"]
    EnableHandshake --> ConfigureSerial["Configure serial port and baud rate"]
    DisableHandshake --> ConfigureSerial
    ConfigureSerial --> ConfigureIds["Configure client ID, logical device ID, physical device ID"]
    ConfigureIds --> ConfigureTimeout["Configure inactivity timeout (optional)"]
    ConfigureTimeout --> BuildConnection["Build DlmsConnection via SerialConnectionBuilder"]
    BuildConnection --> TestWithCapturedFrames["Test with captured meter frames"]
    TestWithCapturedFrames --> MigrateCalls["Replace raw serial calls with DlmsConnection API"]
    MigrateCalls --> TcpBridge["Optional: migrate to TCP bridge using TcpConnectionBuilder.useHdlc()"]
```

**Diagram sources**
- [SerialConnectionBuilder.java:80-200](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L80-L200)
- [TcpConnectionBuilder.java:80-160](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L80-L160)

**Section sources**
- [SerialConnectionBuilder.java:80-200](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L80-L200)
- [TcpConnectionBuilder.java:80-160](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L80-L160)

## Performance Considerations
- **Maximum information length**: Larger information fields reduce framing overhead but require compatible meter support.
- **Segmentation**: Large DLMS messages are segmented; ensure the meter accepts segmented frames and processes RR acknowledgements promptly.
- **Baud rate**: Higher serial baud rates improve throughput but may require careful handshake timing.
- **Network latency**: TCP bridging adds network latency; tune timeouts accordingly.
- **Raw message capture**: Enabling raw message listeners has a small overhead but is useful for diagnostics.
- **Enhanced**: The improved flag handling between consecutive frames reduces unnecessary processing overhead in high-throughput scenarios.
- **New**: Inactivity timeout configuration affects memory usage and resource cleanup; shorter timeouts free resources faster but may cause unnecessary reconnections.

[No sources needed since this section provides general guidance]

## Conclusion
jDLMS implements HDLC framing according to IEC 62056-46 with robust decoding, FCS validation, address handling, and client-side sequencing. Recent enhancements include proper N(R) field handling for RR/RNR frames, improved flag handling between consecutive frames, conditional LLC header stripping based on actual LLC presence detection, and comprehensive inactivity time-out link release per GB Ed.10 §8.4.5.6.3.

The HDLC stack now provides:
- **Inactivity timeout management**: Both HdlcDispatcher and HdlcConnection implement GB Ed.10 §8.4.5.6.3 compliance with configurable timeouts.
- **Unexpected frame tolerance**: InvalidFrameHandler interface allows sophisticated error handling for malformed or unsupported frames.
- **Enhanced compatibility**: Better support for meters following strict Green Book Ed.10 specifications.

`HdlcSettings` and `HdlcTcpSettings` provide the essential configuration surface for serial and TCP bridging scenarios. The client-side HDLC layer handles segmentation, acknowledgements, and RR processing, making it suitable for interoperating with various meter vendors. When migrating from raw serial communication, focus on handshake configuration, address mapping, timeout tuning, inactivity timeout settings, and validation against captured meter frames.

[No sources needed since this section summarizes without analyzing specific files]