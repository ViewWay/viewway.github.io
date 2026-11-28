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

# Serial Connections

<cite>
**Referenced Files in This Document**
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [HdlcFrame.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java)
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
This document explains how jDLMS manages serial connections for DLMS/COSEM over HDLC framing. It focuses on:
- Building serial connections through `SerialConnectionBuilder`.
- Configuring IEC 62056-21 mode E handshake and direct HDLC transport.
- Understanding `HdlcSettings` and `HdlcTcpSettings` as the configuration contracts used by HDLC layers.
- Integrating with the jRxTx library for physical serial port access.
- Practical setup guidance, troubleshooting strategies, and performance considerations.

## Project Structure
The serial connection stack is organized across settings, transport, session, and frame layers:
- Settings define logical DLMS options and transport-specific parameters.
- Transport layer wraps a physical stream (serial or TCP).
- Session layer implements HDLC protocol state machines and message framing.
- Frame utilities encode and decode HDLC frames.

```mermaid
graph TB
    App["Application"] --> Builder["SerialConnectionBuilder"]
    Builder --> Settings["HdlcSettings / SerialSettings"]
    Settings --> HdlcLayer["HdlcLayer"]
    HdlcLayer --> Transport["Transport Layer"]
    Transport --> StreamAccessor["StreamAccessor"]
    StreamAccessor --> JrxTx["jRxTx SerialPort"]
    HdlcLayer --> HdlcFrame["HdlcFrame"]
```

**Diagram sources**
- [SerialConnectionBuilder.java:150-170](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L150-L170)
- [HdlcLayer.java:40-80](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L40-L80)
- [StreamAccessor.java:15-70](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L15-L70)
- [HdlcFrame.java:20-60](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L20-L60)

**Section sources**
- [SerialConnectionBuilder.java:20-170](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L20-L170)
- [HdlcLayer.java:1-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L120)
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)
- [HdlcFrame.java:1-80](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L80)

## Core Components
- `SerialConnectionBuilder`: Builds a DLMS connection over serial using either IEC 62056-21 mode E handshake or direct HDLC. It configures serial port name, baud rate behavior, optional IEC address, and selects the HDLC session layer.
- `HdlcSettings` and `SerialSettings`: Define HDLC-related settings such as address pair and maximum information length, plus serial-specific options like port name, baud rate, handshake, and delay.
- `HdlcTcpSettings`: Extends both TCP and HDLC settings for cases where HDLC runs over TCP.
- `Iec21Layer`: Implements the IEC 62056-21 mode E handshake over serial using jRxTx `SerialPort`, including initial low-speed negotiation and subsequent baud rate change.
- `HdlcLayer`: Implements HDLC session logic, segmentation, sequence numbers, and integration with the underlying transport.
- `HdlcFrame`: Encodes and decodes HDLC frames according to IEC 62056-46.

**Section sources**
- [SerialConnectionBuilder.java:20-170](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L20-L170)
- [SerialSettings.java:10-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L10-L36)
- [HdlcSettings.java:10-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L10-L29)
- [HdlcTcpSettings.java:10-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L10-L25)
- [Iec21Layer.java:20-120](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L20-L120)
- [HdlcLayer.java:20-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L20-L120)
- [HdlcFrame.java:20-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L20-L120)

## Architecture Overview
The end-to-end flow from application to meter uses these layers:
1. Application constructs a `SerialConnectionBuilder` and sets serial port and handshake options.
2. `build()` creates `HdlcSettingsImpl`, which implements `SerialSettings`, and instantiates an `HdlcLayer` session layer.
3. When starting, `HdlcLayer` negotiates HDLC parameters and manages segmentation and sequence numbers.
4. For serial transport, `Iec21Layer` handles physical I/O via jRxTx `SerialPort`, optionally performing the IEC 62056-21 handshake before switching to the negotiated higher baud rate.
5. HDLC frames are encoded/decoded by `HdlcFrame`, carrying DLMS data segmented as needed.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "SerialConnectionBuilder"
    participant Settings as "HdlcSettingsImpl"
    participant Session as "HdlcLayer"
    participant Transport as "Iec21Layer"
    participant Port as "jRxTx SerialPort"
    
    App->>Builder: Configure serial port and handshake
    Builder->>Settings: Create HdlcSettingsImpl
    Builder->>Session: Instantiate HdlcLayer(settings)
    App->>Session: startListening()
    Session->>Transport: open()
    alt IEC 62056-21 handshake enabled
        Transport->>Port: Open at 300 bps, 7,E,1
        Transport->>Port: Send identification request
        Port-->>Transport: Meter identifies target baud
        Transport->>Port: Acknowledge and switch baud rate
    else Direct HDLC
        Transport->>Port: Open with configured settings
    end
    Session->>Session: Negotiate HDLC parameters
    App->>Session: send(DLMS data)
    Session->>Session: Segment if necessary
    Session->>Transport: send(HDLC frame bytes)
    Transport->>Port: Write bytes
    Port-->>Transport: Read response
    Transport-->>Session: Deliver frame payload
```

**Diagram sources**
- [SerialConnectionBuilder.java:150-170](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L150-L170)
- [HdlcLayer.java:40-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L40-L120)
- [Iec21Layer.java:60-120](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L60-L120)

## Detailed Component Analysis

### SerialConnectionBuilder
Purpose:
- Provides a fluent API to configure serial-based DLMS connections.
- Supports two modes:
  - IEC 62056-21 mode E handshake: automatic negotiation and baud rate change.
  - Direct HDLC: bypasses handshake and communicates immediately.

Key configuration options:
- Serial port name: identifies the COM/TTY device.
- Baud rate strategy:
  - `setBaudRate(int)`: disables handshake and uses the specified baud rate directly.
  - `setBaudRateChangeTime(long)`: enables handshake and sets the delay before changing the meter’s baud rate after acknowledgment.
- IEC 62056-21 address:
  - `setIec21Address(String)`: enables handshake and validates a max 32-character alphanumeric address.
- Handshake control:
  - `enableHandshake()`: explicitly enable IEC 62056-21 handshake.
  - `disableHandshake()`: disable handshake; use direct HDLC.

Behavioral constraints:
- Setting a fixed baud rate disables handshake.
- Using `setBaudRateChangeTime` or `setIec21Address` enables handshake.
- `build()` constructs `HdlcSettingsImpl` implementing `SerialSettings` and builds a DLMS connection backed by `HdlcLayer`.

Practical usage patterns:
- Direct HDLC over a known serial port: set port name and baud rate, then build.
- Auto-negotiation with IEC-compliant meters: provide an IEC address or use default handshake behavior, then build.

Common pitfalls:
- Conflicting configuration between fixed baud rate and handshake options.
- Incorrect IEC address format causing immediate validation errors.

**Section sources**
- [SerialConnectionBuilder.java:20-170](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L20-L170)
- [SerialConnectionBuilder.java:201-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L201-L242)

### HdlcSettings and HdlcTcpSettings
HdlcSettings:
- Defines HDLC-specific configuration:
  - Address pair: client and server addresses used in HDLC frames.
  - Maximum information length: controls segmentation boundaries.
- Inherits common DLMS settings such as security suite, timeouts, client ID, and raw message listener.

HdlcTcpSettings:
- Extends both `TcpSettings` and `HdlcSettings`, enabling HDLC over TCP scenarios.
- Useful when HDLC frames are transported over TCP sockets rather than serial ports.

Configuration impact:
- `hdlcMaxInformationLength()` influences segmentation size in `HdlcLayer`.
- Address pair affects HDLC addressing and routing within the meter network.

**Section sources**
- [HdlcSettings.java:10-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L10-L29)
- [HdlcTcpSettings.java:10-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L10-L25)
- [Settings.java:15-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L15-L53)

### SerialSettings
SerialSettings extends HDLC settings with serial transport specifics:
- `serialPortName()`: physical serial device identifier.
- `baudrate()`: target operational baud rate when not using handshake.
- `baudrateChangeDelay()`: delay applied during IEC 62056-21 handshake before changing baud rate.
- `iec21Handshake()`: indicates whether IEC 62056-21 handshake is enabled.
- `iec21Address()`: optional IEC address used during handshake.

Implementation:
- `SerialConnectionBuilder.HdlcSettingsImpl` implements `SerialSettings` and exposes the builder-configured values.

Usage:
- Used by `Iec21Layer` to decide handshake behavior and serial configuration.
- Used by `HdlcLayer` indirectly through `HdlcSettings` for address pair and max information length.

**Section sources**
- [SerialSettings.java:10-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L10-L36)
- [SerialConnectionBuilder.java:201-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L201-L242)

### Integration with jRxTx Library
The jRxTx library provides cross-platform serial port access. In jDLMS:
- `Iec21Layer` uses `org.openmuc.jrxtx.SerialPort`, `SerialPortBuilder`, `DataBits`, `Parity`, and `StopBits`.
- Initial handshake starts at 300 bps, 7 data bits, even parity, 1 stop bit, sends an identification request, and negotiates the meter’s supported baud rate.
- After acknowledgment, it switches to the negotiated baud rate and continues communication.

Important notes:
- The timeout setting on `SerialPort` can throw platform-specific exceptions wrapped as fatal exceptions.
- jRxTx abstracts OS differences but may still surface compatibility issues depending on the underlying driver.

**Section sources**
- [Iec21Layer.java:20-120](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L20-L120)

### HDLC Framing and Session Logic
HdlcLayer:
- Implements HDLC session logic per IEC 62056-46.
- Manages sequence numbers, segmentation, windowing, and reassembly.
- Exposes methods to send and receive frames and integrates with the underlying transport.

HdlcFrame:
- Encodes and decodes HDLC frames, including LLC fields, addresses, control field, information field, and FCS.
- Validates frame structure and raises invalid frame exceptions when decoding fails.

Segmentation strategy:
- If the DLMS data exceeds the negotiated maximum message length, `HdlcLayer` segments the data into multiple HDLC frames, marking the first segment with an LLC header and subsequent segments without additional LLC overhead.

```mermaid
flowchart TD
    Start(["Send DLMS Data"]) --> CheckSize["Check data length vs max message length"]
    CheckSize -->|Within limit| SendInfo["Create INFORMATION frame<br/>with LLC header"]
    CheckSize -->|Exceeds limit| Segment["Split into segments"]
    Segment --> FirstSeg["First segment includes LLC header"]
    FirstSeg --> NextSeg["Subsequent segments omit LLC header"]
    SendInfo --> Encode["Encode HDLC frame"]
    NextSeg --> Encode
    Encode --> Send["Send via transport layer"]
    Send --> End(["Complete"])
```

**Diagram sources**
- [HdlcLayer.java:80-160](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L80-L160)
- [HdlcFrame.java:80-160](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L80-L160)

**Section sources**
- [HdlcLayer.java:20-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L20-L200)
- [HdlcFrame.java:20-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L20-L200)

### Configuration Options Summary
- Serial port name: required for serial connections.
- Baud rate:
  - Fixed baud rate disables handshake.
  - Handshake-enabled mode uses dynamic negotiation and configurable delay.
- IEC 62056-21 address: optional, enables handshake and must match allowed characters.
- HDLC settings:
  - Address pair derived from client ID, logical device ID, and physical device ID.
  - Max information length controls segmentation.
- Transport settings:
  - For serial, handled by `Iec21Layer` via jRxTx.
  - For TCP, extend settings with `HdlcTcpSettings`.

Note on hardware flow control:
- The analyzed code does not expose explicit hardware flow control options in `SerialConnectionBuilder` or related classes. Serial configuration in `Iec21Layer` sets data bits, stop bits, and parity programmatically. Hardware flow control would require changes to the jRxTx integration or custom transport implementation.

**Section sources**
- [SerialConnectionBuilder.java:60-150](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L60-L150)
- [SerialSettings.java:10-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L10-L36)
- [Iec21Layer.java:60-120](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L60-L120)

## Dependency Analysis
The following diagram shows key dependencies among components involved in serial HDLC communication.

```mermaid
classDiagram
    class SerialConnectionBuilder {
        +setSerialPortName(name)
        +setBaudRate(baud)
        +setBaudRateChangeTime(ms)
        +setIec21Address(address)
        +enableHandshake()
        +disableHandshake()
        +build()
    }

    class HdlcSettings {
        <<interface>>
        +addressPair()
        +hdlcMaxInformationLength()
    }

    class SerialSettings {
        <<interface>>
        +serialPortName()
        +baudrate()
        +baudrateChangeDelay()
        +iec21Handshake()
        +iec21Address()
    }

    class HdlcLayer {
        +startListening(listener)
        +send(data)
        +close()
    }

    class Iec21Layer {
        +open()
        +setTimeout(timeout)
        +getInputStream()
        +getOutpuStream()
    }

    class StreamAccessor {
        <<interface>>
        +setTimeout(timeout)
        +getInputStream()
        +getOutpuStream()
        +close()
    }

    class HdlcFrame {
        +decode(frame)
        +encode()
    }

    SerialConnectionBuilder --> HdlcSettings : "creates settings"
    SerialConnectionBuilder --> HdlcLayer : "builds session layer"
    HdlcLayer --> HdlcFrame : "uses"
    Iec21Layer ..|> StreamAccessor : "implements"
    HdlcSettings <|-- SerialSettings : "extends"
```

**Diagram sources**
- [SerialConnectionBuilder.java:20-170](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L20-L170)
- [HdlcSettings.java:10-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L10-L29)
- [SerialSettings.java:10-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L10-L36)
- [HdlcLayer.java:20-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L20-L120)
- [Iec21Layer.java:20-120](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L20-L120)
- [StreamAccessor.java:15-70](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L15-L70)
- [HdlcFrame.java:20-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L20-L120)

**Section sources**
- [SerialConnectionBuilder.java:20-170](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L20-L170)
- [HdlcLayer.java:20-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L20-L120)
- [Iec21Layer.java:20-120](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L20-L120)
- [StreamAccessor.java:15-70](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L15-L70)
- [HdlcFrame.java:20-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L20-L120)

## Performance Considerations
- Segmentation size: Larger information lengths reduce overhead but increase memory usage and latency. Tune `hdlcMaxInformationLength()` based on meter capabilities and available memory.
- Timeouts: Adjust response timeouts to balance reliability and responsiveness. Too short timeouts cause unnecessary retries; too long delays stall applications.
- Baud rate negotiation: Using handshake allows optimal speed selection but adds initial latency. For stable environments, direct high baud rates may be preferable.
- Throughput: Minimize small frequent messages; batch operations where possible to amortize HDLC overhead.
- jRxTx driver stability: Ensure the correct jRxTx native libraries are installed for your platform to avoid performance penalties due to driver fallbacks.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and resolutions:
- No response from meter:
  - Verify serial port name and permissions.
  - Confirm baud rate matches meter configuration or use handshake mode.
  - Check that the IEC 62056-21 address is valid when handshake is enabled.
- Timeouts during handshake:
  - Inspect the initial 300 bps communication path.
  - Validate cable connections and ensure the meter supports mode E handshake.
  - Review exception types thrown during `open()`; they indicate handshake failures.
- Invalid HDLC frames:
  - Inspect raw frames captured via `RawMessageListener`.
  - Verify frame integrity and address correctness.
  - Check for interference or incorrect cabling causing corruption.
- Platform-specific errors:
  - jRxTx may throw OS-incompatible exceptions when setting timeouts or accessing serial ports.
  - Install appropriate drivers and verify jRxTx compatibility with the operating system.

Relevant error handling paths:
- Handshake establishment errors are wrapped in fatal exceptions indicating communication failure.
- Frame decoding errors raise invalid frame exceptions with diagnostic details.

**Section sources**
- [Iec21Layer.java:60-120](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L60-L120)
- [HdlcFrame.java:120-200](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L120-L200)

## Conclusion
jDLMS provides a structured approach to serial HDLC communication:
- `SerialConnectionBuilder` offers a clear API for configuring serial and handshake behavior.
- `HdlcSettings` and `SerialSettings` encapsulate HDLC and serial parameters used throughout the stack.
- `Iec21Layer` integrates jRxTx for robust serial access and IEC 62056-21 handshake support.
- `HdlcLayer` and `HdlcFrame` implement HDLC protocol semantics and frame handling.

For best results:
- Choose handshake mode for meters requiring IEC 62056-21 negotiation.
- Use direct HDLC for known, stable serial configurations.
- Tune segmentation and timeouts for performance.
- Monitor raw messages for diagnostics and validate platform-specific driver compatibility.

[No sources needed since this section summarizes without analyzing specific files]