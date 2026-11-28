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

# Transport Layers

<cite>
**Referenced Files in This Document**
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)
- [HdlcAddressPair.java](file://src/main/java/org/openmuc/sessionlayer/hdlc/HdlcAddressPair.java)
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
10. [Appendices](#appendices)

## Introduction
This document explains the jDLMS transport layer implementations for TCP, UDP, HDLC over IP, and serial communication. It focuses on:

- The StreamAccessor abstraction and how transports implement it.
- TCP transport configuration including IPv4/IPv6 support, connection timeouts, and buffer sizing behavior.
- UDP transport characteristics and when to choose UDP versus TCP.
- HDLC framing and its use with DLMS/COSEM, including configuration and compatibility considerations.
- Serial port communication using the jRxTx library, including baud rate, parity, stop bits, and flow control.
- Transport-specific troubleshooting, performance characteristics, selection criteria, migration guidance, and common integration patterns.

The goal is to help both new and experienced users select, configure, and troubleshoot the right transport for their metering deployments.

## Project Structure
The transport-related code lives under `org.openmuc.jdlms.transportlayer` and is configured through builder classes under `org.openmuc.jdlms`. Settings are defined under `org.openmuc.jdlms.settings.client`.

```mermaid
graph TB
    TcpConnectionBuilder["TcpConnectionBuilder<br/>Configures TCP or UDP"] --> TcpLayer["TcpLayer<br/>TCP transport"]
    TcpConnectionBuilder --> UdpLayer["UdpLayer<br/>UDP transport"]
    TcpConnectionBuilder --> HdlcLayer["HdlcLayer<br/>HDLC session over TCP/IP"]
    SerialConnectionBuilder["SerialConnectionBuilder<br/>Serial + optional IEC 62056-21 handshake"] --> Iec21Layer["Iec21Layer<br/>Serial transport"]
    SerialConnectionBuilder --> HdlcLayer

    subgraph "Settings"
        TcpSettings["TcpSettings"]
        HdlcSettings["HdlcSettings"]
        HdlcTcpSettings["HdlcTcpSettings"]
        SerialSettings["SerialSettings"]
    end

    TcpSettings -.-> TcpLayer
    HdlcSettings -.-> HdlcLayer
    HdlcTcpSettings -.-> TcpLayer
    SerialSettings -.-> Iec21Layer
```

**Diagram sources**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)

**Section sources**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)

## Core Components
jDLMS exposes a small set of core abstractions that keep transports interchangeable:

- StreamAccessor: A simple interface exposing an input stream, output stream, timeout, and close semantics.
- TransportLayer: The actual transport-layer interface used by higher layers; each transport implements this.
- Builders: TcpConnectionBuilder and SerialConnectionBuilder construct connections and bind settings to transports.
- Settings interfaces: TcpSettings, HdlcSettings, HdlcTcpSettings, and SerialSettings expose configuration data to transports.

Key points:
- StreamAccessor is the conceptual abstraction for any byte stream transport.
- TransportLayer is the concrete interface implemented by TcpLayer, UdpLayer, and Iec21Layer.
- Builders encapsulate user-facing configuration and wire settings to the correct transport implementation.

**Section sources**
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)

## Architecture Overview
At runtime, application code uses builders to create a DLMS connection. For networked meters, TcpConnectionBuilder selects either TCP or UDP and optionally wraps the transport with HDLC or a wrapper header. For local serial meters, SerialConnectionBuilder configures the serial link and can negotiate IEC 62056-21 before running HDLC.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "TcpConnectionBuilder"
    participant Session as "Session Layer"
    participant Transport as "Transport Layer"
    participant Device as "Meter"

    App->>Builder: Configure address, port, protocol, HDLC or wrapper
    Builder->>Transport: Create TcpLayer or UdpLayer
    Builder->>Session: Create WrapperLayer or HdlcLayer with transport
    App->>Session: Connect and exchange DLMS messages
    Session->>Transport: Read/write bytes
    Transport->>Device: Send/receive packets over TCP/UDP/Serial
    Device-->>Transport: Responses
    Transport-->>Session: Byte streams
    Session-->>App: Application results
```

**Diagram sources**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)

## Detailed Component Analysis

### StreamAccessor Abstraction
StreamAccessor defines the minimal contract for accessing a physical byte stream:

- Timeout control: Allows setting a read timeout so blocking reads do not hang indefinitely.
- Input and output streams: Provides DataInputStream and DataOutputStream access.
- Lifecycle management: Supports closing the underlying resource.

Transports such as TCP, UDP, and serial implement this concept at the transport layer through TransportLayer, which extends these ideas with open/close and closed-state checks.

Practical implications:
- Timeouts are critical for reliable operation across unreliable networks (UDP) or slow serial links.
- Streams must be managed carefully to avoid resource leaks.

**Section sources**
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)

### TCP Transport: TcpLayer
TcpLayer implements TransportLayer over a standard Java Socket:

- Connection lifecycle: Opens a socket, creates buffered streams, and supports close.
- Timeout handling: Delegates socket timeout to the underlying socket.
- Buffering: Uses buffered input and output streams around the socket streams.

Configuration exposure:
- Address and port come from TcpSettings.
- IPv4 and IPv6 are supported indirectly via InetAddress; the choice depends on the InetAddress instance supplied to TcpConnectionBuilder.
- No explicit TCP options such as Nagle, keepalive, or receive/send buffers are exposed by TcpLayer itself.

Operational notes:
- Repeated open() calls are guarded against; attempting to open an already opened connection throws an exception.
- Resource cleanup attempts to close streams safely even if one fails.

Recommended tuning:
- Use appropriate DLMS-level timeouts because TcpLayer only sets socket-level read timeouts.
- Tune OS-level TCP stack parameters outside jDLMS if needed for high-throughput environments.

**Section sources**
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)

#### TCP Configuration Options
- Address and port: Set via TcpConnectionBuilder and exposed through TcpSettings.
- Protocol selection: TCP or UDP selected through TcpConnectionBuilder's transport protocol enum.
- IPv4/IPv6: Supported through InetAddress; supply IPv4 or IPv6 addresses accordingly.
- Timeouts: Controlled through the transport's setTimeout method, ultimately affecting socket read timeouts.
- Buffer sizing: TcpLayer uses buffered streams but does not expose custom buffer sizes.

**Section sources**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)

### UDP Transport: UdpLayer
UdpLayer implements TransportLayer over DatagramSocket:

- Packet-oriented model: Wraps datagrams into InputStream and OutputStream-like APIs.
- Payload limit: Defines a maximum UDP payload size constant and splits writes to respect it.
- Incoming filtering: Discards datagrams from unexpected peers or ports.
- Timeouts: Delegates to DatagramSocket timeout.

When to use UDP:
- Suitable for simple, low-latency scenarios where occasional packet loss is acceptable.
- Useful when firewalls or NAT make connectionless traffic easier than stateful TCP.
- Not recommended when message ordering, reliability, or large payloads are required unless you add your own reliability mechanisms.

Limitations:
- No built-in retransmission or sequencing.
- Large messages may be split into multiple datagrams; applications should account for fragmentation at the upper layers.
- Because UDP is connectionless, there is no persistent connection state; each write sends a datagram.

**Section sources**
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)

### HDLC Framing Over Network and Serial
HDLC is a bit-oriented framing protocol widely used in DLMS/COSEM metering. In jDLMS:

- HDLC session layer: HdlcLayer provides HDLC framing and addressing over an underlying transport.
- HDLC over TCP/IP: TcpConnectionBuilder can select HDLC session mode over TCP or UDP.
- HDLC over serial: SerialConnectionBuilder builds a direct HDLC session over a serial link.

Configuration highlights:
- HDLC addressing: HdlcAddressPair represents client and server addresses.
- Maximum information length: Exposed via HdlcSettings for MTU-like framing constraints.
- HDLC over IP: HdlcTcpSettings combines network and HDLC configuration.

Compatibility considerations:
- Ensure both ends agree on HDLC addressing and maximum frame sizes.
- When using HDLC over TCP/UDP, ensure the remote meter expects DLMS over HDLC rather than DLMS over wrapper headers.

**Section sources**
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [HdlcAddressPair.java](file://src/main/java/org/openmuc/sessionlayer/hdlc/HdlcAddressPair.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)

### Serial Communication with jRxTx
SerialConnectionBuilder configures serial communication and optionally negotiates IEC 62056-21 Mode E before starting HDLC:

- Serial port name: Configured via SerialConnectionBuilder and exposed through SerialSettings.
- Baud rate negotiation: If enabled, starts at 300 baud with 7-bit data, even parity, and 1 stop bit, then negotiates a higher baud rate.
- Direct HDLC: If handshake is disabled, opens the serial port directly with configurable baud rate and 8N1.
- Handshake address: Optional IEC 62056-21 address string validates characters and enables handshake mode.
- Baud rate change delay: Controls timing between sending the acknowledgment and changing the serial port speed.

IEC 62056-21 handshake flow:
1. Open at 300 baud, 7E1.
2. Send identification request.
3. Receive identification response containing target baud rate character.
4. Acknowledge with requested baud rate.
5. Wait for device switch time.
6. Switch to negotiated baud rate and complete handshake.
7. Continue with HDLC session.

Direct serial HDLC flow:
1. Open serial port at configured baud rate, 8N1.
2. Run HDLC framing without IEC 62056-21 negotiation.

Error handling:
- Invalid handshake responses or unknown baud characters raise specific exceptions.
- Timeout during handshake raises a connection establishment error.

**Section sources**
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)

#### Serial Port Configuration Summary
- Port name: Required for all serial connections.
- Baud rate: Configurable for direct HDLC; negotiated for IEC 62056-21 handshake.
- Data bits: 7 for initial handshake, 8 for direct HDLC.
- Parity: Even during handshake, None for direct HDLC.
- Stop bits: 1 in both modes.
- Flow control: Handshake mode acts as flow control; no hardware RTS/CTS configuration is exposed here.

**Section sources**
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)

## Dependency Analysis
The following diagram shows how builders, settings, and transport implementations relate:

```mermaid
classDiagram
    class TcpConnectionBuilder {
        +build()
        +useHdlc()
        +useWrapper()
        +setInetAddress()
        +setPort()
    }

    class SerialConnectionBuilder {
        +build()
        +setSerialPortName()
        +setBaudRate()
        +setBaudRateChangeTime()
        +setIec21Address()
        +enableHandshake()
        +disableHandshake()
    }

    class TcpLayer
    class UdpLayer
    class Iec21Layer
    class HdlcLayer

    class TcpSettings
    class HdlcSettings
    class HdlcTcpSettings
    class SerialSettings

    TcpConnectionBuilder --> TcpLayer : "creates"
    TcpConnectionBuilder --> UdpLayer : "creates"
    TcpConnectionBuilder --> HdlcLayer : "wraps transport"
    SerialConnectionBuilder --> Iec21Layer : "uses serial transport"
    SerialConnectionBuilder --> HdlcLayer : "wraps serial transport"

    TcpLayer --> TcpSettings : "reads"
    UdpLayer --> TcpSettings : "reads"
    Iec21Layer --> SerialSettings : "reads"
    HdlcLayer --> HdlcSettings : "reads"
    HdlcSettings <|-- HdlcTcpSettings : "extends"
    SerialSettings <|-- HdlcSettings : "extends"
```

**Diagram sources**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)

**Section sources**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)

## Performance Considerations
- TCP:
  - Reliable, ordered delivery with connection state.
  - Best for general-purpose DLMS communication over LAN/WAN.
  - Throughput depends on OS TCP stack and network conditions.
  - Buffered streams reduce system call overhead but do not expose custom buffer sizes.

- UDP:
  - Lower overhead per datagram and no connection setup.
  - No guarantees for delivery or order; suitable for lightweight polling or constrained environments.
  - Payload splitting occurs internally; applications should avoid very large frames.

- HDLC over TCP/UDP:
  - Adds framing overhead and addressing logic.
  - Useful when the meter expects HDLC framing rather than wrapper headers.

- Serial:
  - Low bandwidth compared to Ethernet; limited by baud rate.
  - IEC 62056-21 handshake adds latency during connection setup.
  - Direct HDLC avoids handshake overhead but requires matching device configuration.

Selection criteria:
- Prefer TCP for robustness and simplicity.
- Choose UDP only if connectionless behavior is desired and reliability is handled above the transport.
- Use HDLC when the meter requires HDLC framing.
- Use serial for local, legacy, or field devices connected via RS-232/RS-485.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### TCP Troubleshooting
Common issues:
- Firewall blocks inbound or outbound TCP traffic to the DLMS port.
- IPv4/IPv6 mismatch: supplying an IPv6 address while the device listens on IPv4, or vice versa.
- Connection timeouts caused by network latency or device unavailability.

Checks:
- Verify the meter listens on the expected address family and port.
- Confirm firewall rules allow traffic on the configured port.
- Adjust timeouts at the DLMS layer if read operations frequently time out.

**Section sources**
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)

### UDP Troubleshooting
Common issues:
- Firewalls drop datagrams or NAT changes source addresses unexpectedly.
- Unexpected peer datagrams are discarded by design.
- Fragmentation leads to incomplete message reconstruction if upper layers do not handle it.

Checks:
- Ensure the destination address and port match exactly.
- Avoid relying on UDP for large or critical messages unless you add reliability.
- Monitor for dropped packets and consider retry logic at higher layers.

**Section sources**
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)

### HDLC Troubleshooting
Common issues:
- Address mismatch between client and meter.
- Frame size incompatibilities due to different maximum information lengths.
- Using wrapper headers instead of HDLC or vice versa.

Checks:
- Verify HdlcAddressPair matches the meter's expectations.
- Align hdlcMaxInformationLength with device capabilities.
- Select HDLC session mode explicitly when connecting over TCP/UDP.

**Section sources**
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [HdlcAddressPair.java](file://src/main/java/org/openmuc/sessionlayer/hdlc/HdlcAddressPair.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)

### Serial and IEC 62056-21 Troubleshooting
Common issues:
- Incorrect serial port name or permissions.
- Mismatched baud rate, parity, or stop bits.
- Handshake failures due to wrong IEC 62056-21 address or unsupported device.
- Insufficient baud rate change delay causing the device to miss the mode switch.

Checks:
- Confirm the serial port name and process permissions.
- Disable handshake for direct HDLC if the meter does not support IEC 62056-21.
- Validate the IEC 62056-21 address format and adjust baud rate change delay if necessary.
- Watch for handshake-specific exceptions indicating timeout or invalid responses.

**Section sources**
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)

## Conclusion
jDLMS separates transport concerns through clear abstractions:

- StreamAccessor captures the essential idea of a byte stream with timeouts and lifecycle management.
- TransportLayer implementations provide concrete TCP, UDP, and serial connectivity.
- Builders encapsulate configuration and wire settings to the correct transport.
- HDLC framing integrates cleanly over both network and serial transports.

For most deployments, TCP with HDLC or wrapper headers is the safest default. UDP is appropriate for constrained or connectionless scenarios. Serial remains essential for local metering, especially where IEC 62056-21 handshake is required. Careful attention to timeouts, addressing, and framing ensures reliable interoperability across diverse metering environments.

[No sources needed since this section summarizes without analyzing specific files]

## Appendices

### Migration Guidance Between Transports
- From TCP to UDP:
  - Change transport protocol in TcpConnectionBuilder.
  - Add application-level retries and validation because UDP does not guarantee delivery.
  - Reduce message sizes to fit within UDP limits.

- From UDP to TCP:
  - Switch transport protocol back to TCP.
  - Remove custom reliability logic if unnecessary.
  - Retain timeout configuration tuned for TCP latency.

- From TCP to Serial:
  - Replace TcpConnectionBuilder with SerialConnectionBuilder.
  - Configure serial port name, baud rate, and handshake behavior.
  - Keep HDLC addressing consistent.

- From Serial to TCP:
  - Replace SerialConnectionBuilder with TcpConnectionBuilder.
  - Provide network address and port.
  - Decide whether to use HDLC or wrapper headers based on meter capabilities.

**Section sources**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)

### Common Integration Patterns
- Wrapper header over TCP:
  - Use TcpConnectionBuilder with default wrapper session layer.
  - Suitable for many modern meters that expect DLMS over TCP with wrapper headers.

- HDLC over TCP:
  - Call useHdlc on TcpConnectionBuilder.
  - Ensure HDLC addressing and frame size match the meter.

- HDLC over UDP:
  - Select UDP transport and HDLC session layer.
  - Add reliability at the application layer if needed.

- Direct HDLC over serial:
  - Disable handshake and configure baud rate.
  - Ensure the meter runs HDLC directly without IEC 62056-21.

- IEC 62056-21 handshake:
  - Provide an IEC address or enable handshake explicitly.
  - Tune baud rate change delay for older meters.

**Section sources**
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)