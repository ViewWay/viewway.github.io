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

# Serial Port Communication

<cite>
**Referenced Files in This Document**
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [HdlcDispatcher.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java)
- [jdlms-doc.html](file://doc/user-guide/jdlms-doc.html)
</cite>

## Table of Contents
1. Introduction
2. Project Structure
3. Core Components
4. Architecture Overview
5. Detailed Component Analysis
6. Dependency Analysis
7. Performance Considerations
8. Troubleshooting Guide
9. Conclusion

## Introduction
This document explains how jDLMS uses the jRxTx library to communicate with DLMS meters over serial links. It focuses on `SerialConnectionBuilder`, `SerialSettings`, and the IEC 62056-21 transport layer implementation that wraps jRxTx. It also covers configuration options, platform-specific behavior, hardware wiring, troubleshooting, performance tuning, and error recovery strategies.

## Project Structure
The serial path in jDLMS spans several layers:
- Builder API: `SerialConnectionBuilder` configures serial parameters and HDLC addressing.
- Settings model: `SerialSettings` exposes port name, baud rate, handshake mode, and HDLC address information.
- Transport layer: `Iec21Layer` opens a jRxTx `SerialPort`, performs optional IEC 62056-21 handshake, and exposes Java streams.
- Session layer: HDLC framing and dispatch use the settings through `HdlcDispatcher`.
- User documentation: The user guide describes dependencies such as jRxTx and the supported transport modes.

```mermaid
graph TB
    A["SerialConnectionBuilder<br/>Builds SerialSettings"] --> B["SerialSettings<br/>serialPortName, baudrate,<br/>baudrateChangeDelay,<br/>iec21Handshake, iec21Address"]
    B --> C["Iec21Layer<br/>Opens jRxTx SerialPort"]
    C --> D["jRxTx SerialPort<br/>Baud, DataBits, Parity, StopBits"]
    C --> E["Transport Layer Streams<br/>InputStream / OutputStream"]
    E --> F["HdlcDispatcher<br/>Uses SerialSettings"]
    F --> G["HDLC Framing<br/>Session Layer"]
```

**Diagram sources**
- [SerialConnectionBuilder.java:37-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L242)
- [SerialSettings.java:18-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L18-L36)
- [Iec21Layer.java:38-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L38-L298)
- [HdlcDispatcher.java:29-74](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L29-L74)

**Section sources**
- [SerialConnectionBuilder.java:37-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L242)
- [SerialSettings.java:18-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L18-L36)
- [Iec21Layer.java:38-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L38-L298)
- [HdlcDispatcher.java:29-74](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L29-L74)
- [jdlms-doc.html:544-578](file://doc/user-guide/jdlms-doc.html#L544-L578)

## Core Components
- `SerialConnectionBuilder`: Configures serial port selection, handshake mode, baud rate, and baud-rate change delay; builds `SerialSettings` and an HDLC session layer.
- `SerialSettings`: Exposes serial parameters consumed by the transport and session layers.
- `Iec21Layer`: Implements the physical transport for IEC 62056-21 over RS-232/RS-485 using jRxTx. It performs optional handshake and sets data bits, parity, stop bits, and timeout.
- `HdlcDispatcher`: Uses `SerialSettings.serialPortName()` to cache and reuse serial connections.

Key responsibilities:
- Port selection: `serialPortName()` is the OS-dependent device identifier.
- Baud rate: `baudrate()` controls the final link speed when not using handshake.
- Handshake: `iec21Handshake()` selects whether to perform IEC 62056-21 mode E negotiation.
- Addressing: HDLC client/server addresses are built from logical device and physical device identifiers.

**Section sources**
- [SerialConnectionBuilder.java:37-175](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L175)
- [SerialSettings.java:18-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L18-L36)
- [Iec21Layer.java:84-150](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L84-L150)
- [HdlcDispatcher.java:71-74](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L71-L74)

## Architecture Overview
The serial communication stack in jDLMS composes multiple layers:
- Application or CLI code constructs `SerialConnectionBuilder`.
- `SerialConnectionBuilder.build()` creates `SerialSettings` and an HDLC session layer.
- When opening, `Iec21Layer` either negotiates via IEC 62056-21 handshake or directly opens a jRxTx serial port.
- Once open, higher layers send and receive frames over the resulting input/output streams.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "SerialConnectionBuilder"
    participant Settings as "SerialSettings"
    participant Session as "HDLC Session Layer"
    participant Transport as "Iec21Layer"
    participant JRXTX as "jRxTx SerialPort"

    App->>Builder: Configure port, handshake, baud rate
    App->>Builder: build()
    Builder->>Settings: Create HdlcSettingsImpl
    Builder->>Session: new HdlcLayer(Settings)
    Session->>Transport: open()
    alt IEC 62056-21 handshake enabled
        Transport->>JRXTX: Open at 300 bps, 7,E,1
        Transport-->>App: Negotiate baud rate
        Transport->>JRXTX: Switch to negotiated speed
        Transport->>JRXTX: Set 8,N,1
    else Direct mode
        Transport->>JRXTX: Open at configured baud rate
        Transport->>JRXTX: Set 8,N,1
    end
    Transport-->>Session: InputStream / OutputStream
    Session-->>App: Ready for HDLC/DLMS traffic
```

**Diagram sources**
- [SerialConnectionBuilder.java:176-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L176-L242)
- [Iec21Layer.java:120-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L120-L200)
- [Iec21Layer.java:200-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L200-L298)

## Detailed Component Analysis

### SerialConnectionBuilder Configuration
Responsibilities:
- Selects the serial port via constructor argument and `setSerialPortName`.
- Controls IEC 62056-21 handshake:
  - `enableHandshake` enables mode E handshake.
  - `disableHandshake` forces direct HDLC without handshake.
  - `setIec21Address` validates and stores an optional IEC 62056-21 address and implicitly enables handshake.
- Baud rate configuration:
  - `setBaudRate` sets explicit baud rate and disables handshake.
  - `setBaudRateChangeTime` sets handshake baud-rate change delay and enables handshake.
- Builds `SerialSettings` through its inner `HdlcSettingsImpl` and creates the HDLC session layer.

Important behaviors:
- Setting an IEC 62056-21 address triggers handshake validation and enables handshake mode.
- Explicit baud rate and handshake-related settings are mutually exclusive in practice because they toggle handshake state.
- HDLC addressing derives from logical device ID and optional physical device ID.

Configuration options summary:
- COM port selection: `serialPortName` (OS-specific).
- Baud rate: `baudrate` (used when handshake is disabled).
- Data bits: fixed to 8 during normal operation after handshake or direct mode.
- Parity: NONE during normal operation after handshake or direct mode.
- Stop bits: ONE during normal operation after handshake or direct mode.
- Flow control: Not exposed by jDLMS serial builder; handled by underlying OS/jRxTx if applicable.

Reliability considerations:
- Use handshake when meter requires IEC 62056-21 mode E negotiation.
- Tune `baudrateChangeDelay` when meters need extra time to switch speeds.

**Section sources**
- [SerialConnectionBuilder.java:37-175](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L175)
- [SerialConnectionBuilder.java:176-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L176-L242)

### SerialSettings Properties
`SerialSettings` extends `HdlcSettings` and adds serial-specific fields:
- `serialPortName()`: OS-specific serial port identifier.
- `baudrate()`: Final baud rate used when handshake is disabled.
- `baudrateChangeDelay()`: Delay in milliseconds before changing the baud rate during handshake.
- `iec21Handshake()`: Indicates whether IEC 62056-21 handshake is enabled.
- `iec21Address()`: Optional IEC 62056-21 address string used during handshake.

`HdlcSettings` adds:
- `addressPair()`: HDLC client/server address pair.
- `hdlcMaxInformationLength()`: Maximum HDLC payload size.

Impact on reliability:
- Mismatched `serialPortName` prevents connection.
- Incorrect `baudrate` causes framing errors.
- Wrong `baudrateChangeDelay` can corrupt handshake sequences.
- Enabling handshake when unnecessary may fail if the meter does not support it.
- Incorrect HDLC addressing can prevent the meter from accepting frames.

**Section sources**
- [SerialSettings.java:18-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L18-L36)
- [HdlcSettings.java:18-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L18-L29)

### Iec21Layer and jRxTx Integration
`Iec21Layer` implements the transport layer for IEC 62056-21 over serial using jRxTx:
- Imports jRxTx types: `DataBits`, `Parity`, `StopBits`, `SerialPort`, `SerialPortBuilder`.
- `setTimeout` delegates to jRxTx and maps OS incompatibility to a fatal exception.
- `open` chooses between handshake and direct modes:
  - Handshake mode:
    - Opens at 300 bps, 7 data bits, even parity, 1 stop bit.
    - Sends initial request, listens for identification message, decodes target baud character.
    - Sends ACK, sleeps for `baudrateChangeDelay`, then switches to negotiated speed.
    - After successful ACK, reconfigures to 8 data bits, no parity, 1 stop bit.
  - Direct mode:
    - Opens at `settings.baudrate()` with 8,N,1.
- `close` closes the jRxTx port.

Error handling:
- Timeout during handshake sends are wrapped into specific fatal exceptions.
- Unknown baud characters and unknown ACK messages produce detailed fatal exceptions.
- General I/O errors are propagated to callers.

```mermaid
flowchart TD
    Start(["open()"]) --> CheckHS{"IEC 62056-21 handshake?"}
    CheckHS -->|Yes| HSOpen["Open at 300 bps, 7,E,1"]
    HSOpen --> SendReq["Send request message"]
    SendReq --> ListenID["Listen for identification message"]
    ListenID --> DecodeBaud["Decode baud character"]
    DecodeBaud --> SendACK["Send ACK with baud character"]
    SendACK --> SleepWait["Sleep baudrateChangeDelay ms"]
    SleepWait --> Reconfig["Set negotiated baud, 7,E,1"]
    Reconfig --> WaitAck["listenForAck()"]
    WaitAck --> FinalConfig["Set 8,N,1"]
    CheckHS -->|No| DirectOpen["Open at settings.baudrate(), 8,N,1"]
    FinalConfig --> Done(["Streams ready"])
    DirectOpen --> Done
```

**Diagram sources**
- [Iec21Layer.java:120-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L120-L200)
- [Iec21Layer.java:200-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L200-L298)

**Section sources**
- [Iec21Layer.java:38-150](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L38-L150)
- [Iec21Layer.java:200-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L200-L298)

### HDLC Dispatch and Connection Caching
`HdlcDispatcher` checks whether the current settings implement `SerialSettings`. If so, it uses `serialPortName()` to obtain a cached connection. This avoids repeatedly opening the same serial port within the same process.

Implications:
- Ensure `serialPortName` is stable and unique per physical connection.
- Avoid mixing different serial configurations under the same port name unless intended.

**Section sources**
- [HdlcDispatcher.java:29-74](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L29-L74)

### Platform-Specific Considerations
jRxTx depends on native libraries and drivers to access serial ports. The user guide states:
- jRxTx is required only for HDLC/serial communication.
- jRxTx is a fork of RxTx and has a native part that must be installed following the project’s FAQ.

Platform notes:
- Windows: COM port names typically look like `COM1`, `COM2`, etc. Permissions are usually managed by the OS and driver installation.
- Linux: Ports often appear as `/dev/ttyS*` or `/dev/ttyUSB*`. Access often requires group membership (for example, dialout) or udev rules.
- macOS: Ports commonly appear as `/dev/cu.*` or `/dev/tty.*`. Drivers for USB-to-serial adapters may be required.

These details describe where the native dependency comes from and why it must be installed, but do not prescribe exact commands.

**Section sources**
- [jdlms-doc.html:544-578](file://doc/user-guide/jdlms-doc.html#L544-L578)

### Hardware Requirements and Cable Specifications
Supported media and concepts from the documentation:
- DLMS/COSEM supports RS-232 and RS-485.
- Optical probes can convert optical meter interfaces to RS-232.
- Over serial, the lower HDLC physical address ranges from 0 to 16383 and may be omitted on RS-232 or required on RS-485.

Practical guidance derived from these facts:
- RS-232 direct connections typically use a straight-through cable between the host and meter.
- RS-485 multi-drop networks require proper termination and differential wiring.
- Optical probe usage implies converting optical signals to RS-232 before reaching jDLMS.

Wiring advice should be validated against the meter’s manual, especially regarding polarity, termination resistors, and bus topology.

**Section sources**
- [jdlms-doc.html:702-743](file://doc/user-guide/jdlms-doc.html#L702-L743)

### Serial Configuration Examples for Popular Meter Profiles
Because meter vendors vary widely, this section provides configuration templates rather than vendor-specific claims. Match these templates to your meter’s documented serial profile.

- Direct HDLC over RS-232:
  - Disable handshake.
  - Set `baudrate` to the meter’s configured value.
  - Expect 8 data bits, no parity, 1 stop bit.
  - Use the correct OS port name.

- IEC 62056-21 Mode E over RS-232:
  - Enable handshake.
  - Provide the meter’s IEC 62056-21 address if required.
  - Let `Iec21Layer` negotiate the final baud rate.
  - Tune `baudrateChangeDelay` if the meter needs more time to switch speeds.

- RS-485 multi-drop:
  - Disable handshake if the meter communicates directly over HDLC.
  - Set `baudrate` to the shared bus speed.
  - Ensure proper RS-485 cabling and termination.
  - Configure HDLC physical and logical addresses according to the meter.

Where to configure:
- Port name: `SerialConnectionBuilder` constructor or `setSerialPortName`.
- Baud rate: `setBaudRate` when not using handshake.
- Handshake: `enableHandshake`/`disableHandshake`; `setIec21Address` implicitly enables handshake.
- Baud-rate change delay: `setBaudRateChangeTime`.

**Section sources**
- [SerialConnectionBuilder.java:69-175](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L69-L175)
- [Iec21Layer.java:120-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L120-L200)

### Best Practices for Industrial Environments
- Prefer stable wired connections (RS-485) in electrically noisy environments.
- Use shielded twisted-pair cabling and proper grounding.
- Keep cable runs short or use repeaters/isolators as needed.
- Validate the meter’s protocol mode (direct HDLC vs IEC 62056-21 handshake).
- Cache serial connections using the same `serialPortName` to avoid repeated open/close cycles.
- Monitor timeouts and retries at the application layer; the transport layer already wraps some failures in fatal exceptions.

[No sources needed since this section provides general guidance]

## Dependency Analysis
The serial path depends on jRxTx for low-level serial I/O. The following diagram shows key relationships among jDLMS classes and jRxTx.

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

    class SerialSettings {
        +serialPortName() String
        +baudrate() int
        +baudrateChangeDelay() long
        +iec21Handshake() DataFlowControl
        +iec21Address() String
    }

    class HdlcSettings {
        +addressPair() HdlcAddressPair
        +hdlcMaxInformationLength() int
    }

    class Iec21Layer {
        +setTimeout(timeout)
        +open()
        +getInputStream()
        +getOutputStream()
        +close()
    }

    class SerialPortBuilder
    class SerialPort
    class DataBits
    class Parity
    class StopBits

    SerialConnectionBuilder --> SerialSettings : "creates"
    SerialSettings <|-- HdlcSettings
    Iec21Layer --> SerialPortBuilder : "uses"
    Iec21Layer --> SerialPort : "opens"
    Iec21Layer --> DataBits : "sets"
    Iec21Layer --> Parity : "sets"
    Iec21Layer --> StopBits : "sets"
```

**Diagram sources**
- [SerialConnectionBuilder.java:37-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L242)
- [SerialSettings.java:18-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L18-L36)
- [HdlcSettings.java:18-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L18-L29)
- [Iec21Layer.java:38-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L38-L298)

**Section sources**
- [SerialConnectionBuilder.java:37-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L37-L242)
- [SerialSettings.java:18-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L18-L36)
- [HdlcSettings.java:18-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L18-L29)
- [Iec21Layer.java:38-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L38-L298)

## Performance Considerations
- Minimize repeated serial port opens: reuse connections with the same `serialPortName`.
- Choose appropriate baud rates: higher speeds reduce frame latency but increase susceptibility to noise.
- Avoid unnecessary handshake when the meter supports direct HDLC.
- Tune `baudrateChangeDelay` to match meter switching characteristics.
- Use application-layer timeouts aligned with expected response times.
- Batch operations where possible to reduce round-trips over slow serial links.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and remediation steps:

- Permission problems:
  - Symptom: Cannot open the serial port.
  - Cause: Operating system denies access to the device node.
  - Action: Install required native drivers and grant access according to your OS policy. Verify that the native part of jRxTx is installed as described in the user guide.

- Device conflicts:
  - Symptom: Port appears but communication fails.
  - Cause: Another process owns the port or incorrect configuration.
  - Action: Close other applications using the port; ensure only one jDLMS connection uses the same `serialPortName`.

- Signal integrity issues:
  - Symptom: Intermittent errors or corrupted frames.
  - Cause: Poor cabling, missing termination, excessive length, or electrical noise.
  - Action: Inspect RS-232/RS-485 wiring, add shielding and termination, shorten cables, or use isolators.

- Incorrect serial parameters:
  - Symptom: Timeouts or framing errors.
  - Cause: Baud rate, data bits, parity, or stop bits mismatch.
  - Action: Confirm meter settings; for direct mode, set `baudrate` and expect 8,N,1; for handshake mode, enable handshake and allow negotiation.

- Handshake failures:
  - Symptom: Connection establishment errors during IEC 62056-21 handshake.
  - Cause: Meter does not support handshake, wrong address, or insufficient delay.
  - Action: Disable handshake for direct HDLC meters; verify IEC 62056-21 address; increase `baudrateChangeDelay`.

- Native library compatibility:
  - Symptom: Fatal exception indicating jRxTx is incompatible with the operating system.
  - Cause: Missing or incompatible native runtime.
  - Action: Follow the user guide’s instructions to install the native part and confirm OS compatibility.

Relevant exception paths:
- Timeout during handshake request: mapped to a fatal exception identifying the failed request.
- Unknown baud character or unknown ACK: mapped to fatal exceptions with diagnostic details.
- OS incompatibility: mapped to a fatal exception indicating jRxTx compatibility issues.

**Section sources**
- [Iec21Layer.java:120-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L120-L200)
- [Iec21Layer.java:200-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L200-L298)
- [jdlms-doc.html:544-578](file://doc/user-guide/jdlms-doc.html#L544-L578)

## Conclusion
jDLMS serial communication centers on `SerialConnectionBuilder` and `SerialSettings`, which configure the OS port, baud rate, handshake behavior, and HDLC addressing. `Iec21Layer` integrates jRxTx to provide reliable transport over RS-232/RS-485, supporting both direct HDLC and IEC 62056-21 mode E handshake. Correct configuration, robust cabling, and careful error handling are essential for dependable industrial deployments.

[No sources needed since this section summarizes without analyzing specific files]