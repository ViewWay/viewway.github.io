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

# UDP Transport

<cite>
**Referenced Files in This Document**
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [Constants.java](file://src/main/java/org/openmuc/jdlms/internal/Constants.java)
- [ConsoleClientCliParser.java](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java)
- [UdpLayerTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java)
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
This document explains the UDP transport layer in jDLMS and how it integrates with the DLMS protocol stack. It covers:
- The characteristics of UDP-based communication in this implementation, including connectionless behavior, packet boundaries, ordering guarantees, and loss handling responsibilities.
- The `UdpLayer` implementation and its relationship to `TransportLayer`, `TcpSettings`, and the DLMS session layers.
- When UDP is appropriate versus TCP in metering and constrained-network scenarios.
- Configuration options available through the existing API, such as socket timeouts, datagram size limits, destination address/port selection, and current limitations around multicast.
- Error-handling strategies for unreliable networks and practical guidance for client usage.
- Troubleshooting advice for common UDP connectivity problems such as firewall filtering and NAT timeout behavior.

UDP in jDLMS is a client-side transport abstraction that wraps Java’s `DatagramSocket`. It does not implement retransmission, sequencing, or connection state management itself; those concerns remain at higher layers or application logic.

## Project Structure
The UDP transport is part of the client transport layer under `org.openmuc.jdlms.transportlayer.client`. It is selected during connection construction by `TcpConnectionBuilder`, which can build either a TCP or UDP transport inside a wrapper or HDLC session layer.

```mermaid
graph TB
    ClientApp["Client Application"]
    Builder["TcpConnectionBuilder"]
    SessionWrapper["WrapperLayer or HdlcLayer"]
    Transport["TransportLayer"]
    Udp["UdpLayer"]
    Tcp["TcpLayer"]
    Settings["TcpSettings / HdlcTcpSettings"]
    Socket["DatagramSocket"]
    Constants["DEFAULT_DLMS_PORT = 4059"]

    ClientApp --> Builder
    Builder --> SessionWrapper
    Builder --> Settings
    Builder --> Transport
    Transport --> Udp
    Transport --> Tcp
    Udp --> Socket
    Builder --> Constants
```

**Diagram sources**
- [TcpConnectionBuilder.java:23-28](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L23-L28)
- [TcpConnectionBuilder.java:61-66](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L61-L66)
- [TcpConnectionBuilder.java:118-144](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L118-L144)
- [TcpConnectionBuilder.java:168-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L168-L187)
- [Constants.java:23-23](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L23-L23)

**Section sources**
- [TcpConnectionBuilder.java:23-28](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L23-L28)
- [TcpConnectionBuilder.java:61-66](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L61-L66)
- [TcpConnectionBuilder.java:118-144](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L118-L144)
- [Constants.java:23-23](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L23-L23)

## Core Components
- `TransportLayer`: The abstract interface for physical transports. It extends `StreamAccessor` and defines lifecycle operations such as opening and closing a transport.
- `UdpLayer`: A `TransportLayer` implementation that uses `DatagramSocket` to send and receive UDP datagrams. It exposes `InputStream` and `OutputStream` over datagrams.
- `TcpSettings` and `HdlcTcpSettings`: Settings interfaces used by both TCP and UDP transports. For UDP, they provide the remote `InetAddress`, port, and transport protocol selection.
- `TcpConnectionBuilder`: Builds the DLMS connection, selects the session layer (wrapper or HDLC), and chooses between TCP and UDP transports based on configuration.
- `ConsoleClientCliParser`: Provides a command-line option to select UDP when running the console client.

Key responsibilities:
- `UdpLayer` manages the underlying `DatagramSocket`, datagram read/write loops, and peer filtering.
- `TcpConnectionBuilder` constructs settings and wires the chosen transport into the session layer.
- `TcpSettings` provides address, port, and protocol information consumed by the transport layer.

**Section sources**
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [UdpLayer.java:33-52](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L33-L52)
- [TcpSettings.java:20-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L20-L35)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)
- [TcpConnectionBuilder.java:118-144](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L118-L144)
- [ConsoleClientCliParser.java:215-216](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L215-L216)

## Architecture Overview
At runtime, a DLMS client built with `TcpConnectionBuilder` creates a session layer (`WrapperLayer` or `HdlcLayer`) and attaches a `TransportLayer`. When UDP is selected, `UdpLayer` becomes the transport.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Builder as "TcpConnectionBuilder"
    participant Session as "Session Layer"
    participant Transport as "TransportLayer"
    participant Udp as "UdpLayer"
    participant Socket as "DatagramSocket"

    App->>Builder: Configure address, port, UDP flag
    Builder->>Builder: Build TcpSettingsImpl
    Builder->>Session: Create WrapperLayer or HdlcLayer
    Builder->>Transport: Select TcpLayer or UdpLayer
    Transport->>Udp: Construct with TcpSettings
    Session->>Transport: open()
    Transport->>Udp: open()
    Udp->>Socket: new DatagramSocket()
    App->>Session: DLMS operations
    Session->>Transport: getOutpuStream()/getInputStream()
    Transport->>Udp: write/read datagrams
```

**Diagram sources**
- [TcpConnectionBuilder.java:118-144](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L118-L144)
- [UdpLayer.java:52-68](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L52-L68)

## Detailed Component Analysis

### UDP Characteristics in jDLMS
- Connectionless: `UdpLayer` opens a `DatagramSocket` but does not establish a persistent connection. Each datagram is sent independently to the configured destination.
- Packet boundaries: Writes are flushed as individual datagrams. The output stream buffers bytes up to the maximum UDP payload size and flushes on explicit flush calls.
- Ordering: No ordering guarantee is provided by `UdpLayer`. Higher layers must tolerate out-of-order delivery if needed.
- Reliability: There is no automatic retransmission. Lost packets are not recovered by `UdpLayer`.
- Peer filtering: Incoming datagrams from addresses or ports different than the configured `inetAddress` and port are dropped.

These properties mean that UDP in jDLMS is best suited for applications where latency and overhead matter more than guaranteed delivery, or where upper layers manage reliability.

**Section sources**
- [UdpLayer.java:38-49](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L49)
- [UdpLayer.java:140-171](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L140-L171)
- [UdpLayer.java:223-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L223-L259)

### UdpLayer Implementation
`UdpLayer` implements `TransportLayer` and exposes `DataInputStream` and `DataOutputStream`. Its internal streams handle:
- Outgoing data buffering and datagram segmentation at `MAX_UDP_PAYLOAD_SIZE`.
- Receiving datagrams into an internal buffer stream and serving reads from that buffer.
- Socket timeout configuration via `setTimeout`.
- Closing resources and marking the layer closed.

```mermaid
classDiagram
    class TransportLayer {
        +open()
        +isClosed() bool
    }
    class UdpLayer {
        +open()
        +setTimeout(timeout)
        +getInputStream() DataInputStream
        +getOutpuStream() DataOutputStream
        +close()
        +isClosed() bool
        -socket DatagramSocket
        -settings TcpSettings
        -closed boolean
    }
    class IStream {
        +read() int
        +read(byte[], int, int) int
        +available() int
        +close()
        -readNextPacket() void
        -lock Object
    }
    class OStream {
        +write(int)
        +write(byte[])
        +flush()
        +close()
        -os ByteArrayOutputStream
    }
    class TcpSettings {
        +inetAddress() InetAddress
        +port() int
        +tranportProtocol() InetTransportProtocol
    }

    UdpLayer ..|> TransportLayer
    UdpLayer --> TcpSettings : "uses"
    UdpLayer --> IStream : "creates"
    UdpLayer --> OStream : "creates"
    IStream --> UdpLayer : "references socket"
    OStream --> UdpLayer : "references socket"
```

**Diagram sources**
- [TransportLayer.java:33-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L33-L48)
- [UdpLayer.java:38-52](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L52)
- [UdpLayer.java:140-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L140-L259)
- [TcpSettings.java:20-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L20-L35)

#### Outbound Flow
When writing to the output stream:
1. Bytes are appended to an internal byte array buffer.
2. On reaching the maximum UDP payload size, the buffer is flushed into a datagram.
3. Explicit `flush()` sends any buffered data as one datagram.

```mermaid
flowchart TD
    StartWrite["Write bytes to OutputStream"] --> Buffer["Append to internal buffer"]
    Buffer --> CheckSize{"Buffer size reached MAX_UDP_PAYLOAD_SIZE?"}
    CheckSize -->|Yes| Flush["Flush buffered bytes as DatagramPacket"]
    CheckSize -->|No| MoreWrites{"More writes?"}
    MoreWrites -->|Yes| Buffer
    MoreWrites -->|No| EndWrite["Return"]
    Flush --> EndWrite
```

**Diagram sources**
- [UdpLayer.java:140-171](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L140-L171)

#### Inbound Flow
When reading from the input stream:
1. If the internal buffer has no data, the layer attempts to receive the next datagram.
2. Datagrams from foreign peers are ignored.
3. Valid datagrams populate the internal buffer, and subsequent reads consume from it.
4. Socket timeouts cause read operations to throw `InterruptedIOException`.

```mermaid
flowchart TD
    StartRead["Read from InputStream"] --> HasData{"Internal buffer available?"}
    HasData -->|Yes| Consume["Consume bytes from buffer"]
    HasData -->|No| Receive["Receive DatagramPacket"]
    Receive --> ValidatePeer{"From expected InetAddress and port?"}
    ValidatePeer -->|No| Drop["Drop packet and wait for next"]
    ValidatePeer -->|Yes| Populate["Populate internal buffer"]
    Drop --> Receive
    Populate --> Consume
    Consume --> Done["Return bytes"]
```

**Diagram sources**
- [UdpLayer.java:173-222](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L173-L222)
- [UdpLayer.java:223-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L223-L259)

### Integration with DLMS Protocol Stack
`TcpConnectionBuilder` builds the DLMS connection by selecting:
- Session layer type: HDLC or wrapper.
- Transport protocol: TCP or UDP.

When UDP is selected, `UdpLayer` is instantiated with `TcpSettingsImpl`, which supplies the destination address, port, and transport protocol.

```mermaid
sequenceDiagram
    participant User as "User Code"
    participant Builder as "TcpConnectionBuilder"
    participant Settings as "TcpSettingsImpl"
    participant Session as "WrapperLayer/HdlcLayer"
    participant Transport as "UdpLayer"

    User->>Builder: setTranportProtocol(UDP)
    User->>Builder: build()
    Builder->>Settings: create TcpSettingsImpl
    Builder->>Session: buildSessionLayer(Settings)
    alt UDP selected
        Builder->>Transport: new UdpLayer(Settings)
        Session->>Transport: open()
    end
```

**Diagram sources**
- [TcpConnectionBuilder.java:118-144](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L118-L144)
- [TcpConnectionBuilder.java:168-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L168-L187)

**Section sources**
- [TcpConnectionBuilder.java:118-144](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L118-L144)
- [TcpConnectionBuilder.java:168-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L168-L187)

### UDP vs TCP: When to Use UDP
Use UDP in jDLMS when:
- Low overhead and minimal handshake cost are important.
- The application tolerates occasional packet loss and can implement retries or accept missing updates.
- Multicast is not required by the implementation, since UDP here targets a single destination.
- Protocols or devices prefer UDP datagrams for telemetry or push-style notifications.

Prefer TCP when:
- Reliable, ordered delivery is required without application-layer retry logic.
- Large, streaming data exchanges need flow control and retransmission.
- Firewalls or middleboxes require connection-oriented protocols.

Note: UDP in this implementation is unicast only. There is no multicast support in `UdpLayer`; it sends to and accepts packets from a single configured destination.

[No sources needed since this section provides general guidance]

### UDP-Specific Configuration Options
Available configuration options relevant to UDP come through `TcpSettings` and builder APIs:
- Destination address and port: Provided by `TcpSettings.inetAddress()` and `TcpSettings.port()`.
- Transport protocol selection: `TcpConnectionBuilder.setTranportProtocol(InetTransportProtocol.UDP)` enables UDP.
- Default DLMS port: `DEFAULT_DLMS_PORT = 4059`.
- Socket timeout: `UdpLayer.setTimeout(int)` configures `SO_TIMEOUT`.
- Maximum datagram size: `UdpLayer.MAX_UDP_PAYLOAD_SIZE` limits each datagram payload.

Multicast: Not supported by `UdpLayer`. It binds a local `DatagramSocket` and filters incoming packets to the configured destination.

Command-line support: The console client exposes a `-udp` flag that switches the transport protocol to UDP.

**Section sources**
- [TcpSettings.java:20-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L20-L35)
- [TcpConnectionBuilder.java:83-85](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L83-L85)
- [TcpConnectionBuilder.java:168-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L168-L187)
- [Constants.java:23-23](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L23-L23)
- [UdpLayer.java:38-41](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L41)
- [UdpLayer.java:68-74](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L68-L74)
- [ConsoleClientCliParser.java:106-106](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L106-L106)
- [ConsoleClientCliParser.java:215-216](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L215-L216)

### Error Handling Strategies
Observed error behaviors and recommended strategies:
- Socket timeout: `UdpLayer.setTimeout` sets `SO_TIMEOUT`. Blocking reads may throw `InterruptedIOException` when the timeout expires. Tests verify timeout behavior and approximate timing.
- Foreign peer filtering: Datagrams from unexpected source addresses or ports are silently dropped. This prevents cross-session interference but means replies from alternate paths will be ignored.
- Packet loss: No automatic recovery. Applications should implement retries, timeouts, and idempotent operations at the DLMS application or business layer.
- Fragmentation and large payloads: The writer splits data into multiple datagrams at `MAX_UDP_PAYLOAD_SIZE`. Applications should flush explicitly after completing logical messages to ensure boundaries align with application expectations.

Testing coverage includes:
- Sending and receiving data.
- Fragmented writes and reads.
- Boolean serialization.
- Large message fragmentation across two maximum-sized datagrams.
- Timeout behavior on the server side using `InterruptedIOException`.

**Section sources**
- [UdpLayer.java:68-74](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L68-L74)
- [UdpLayer.java:223-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L223-L259)
- [UdpLayerTest.java:110-168](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L110-L168)
- [UdpLayerTest.java:170-187](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L170-L187)

## Dependency Analysis
The following diagram shows key dependencies among UDP-related classes.

```mermaid
graph LR
    TcpConnectionBuilder --> TcpSettingsImpl
    TcpConnectionBuilder --> UdpLayer
    TcpSettingsImpl --> TcpSettings
    UdpLayer --> TcpSettings
    UdpLayer --> DatagramSocket
    ConsoleClientCliParser --> TcpConnectionBuilder
```

**Diagram sources**
- [TcpConnectionBuilder.java:118-144](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L118-L144)
- [TcpConnectionBuilder.java:168-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L168-L187)
- [TcpSettings.java:20-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L20-L35)
- [UdpLayer.java:33-49](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L33-L49)
- [ConsoleClientCliParser.java:215-216](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L215-L216)

**Section sources**
- [TcpConnectionBuilder.java:118-144](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L118-L144)
- [TcpSettings.java:20-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L20-L35)
- [UdpLayer.java:33-49](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L33-L49)
- [ConsoleClientCliParser.java:215-216](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L215-L216)

## Performance Considerations
- Datagram size limit: `MAX_UDP_PAYLOAD_SIZE` caps each datagram to the maximum safe UDP payload. Larger messages are split into multiple datagrams.
- Write batching: Writes are buffered until flush or the payload limit is reached. Frequent small writes increase overhead; batch data logically before flushing.
- Read blocking: Reads block until data arrives or the socket timeout expires. Tune `setTimeout` to balance responsiveness and CPU usage.
- No flow control: Unlike TCP, UDP does not slow down producers automatically. Producers should avoid overwhelming receivers.
- Memory allocation: Each received datagram creates a new byte array buffer. High throughput may increase GC pressure.

Recommendations:
- Align application message boundaries with explicit flush calls.
- Avoid sending excessively small datagrams repeatedly.
- Choose timeouts based on network conditions and device response characteristics.
- Monitor receiver memory and GC behavior under load.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common UDP issues and mitigation steps:

- Firewall filtering:
  - Symptom: Packets never arrive or responses are blocked.
  - Action: Ensure UDP traffic to the configured port is allowed in both directions. Verify intermediate firewalls permit UDP, not just TCP.

- NAT timeout problems:
  - Symptom: Connections appear to work initially but stop responding after idle periods.
  - Action: Send periodic keepalive messages or shorter timeouts with retries. Since UDP is connectionless, NAT mappings may expire without activity.

- Wrong destination:
  - Symptom: Responses from another IP or port are ignored.
  - Cause: `UdpLayer` drops datagrams not matching `settings.inetAddress()` and `settings.port()`.
  - Action: Verify the configured address and port match the meter’s actual UDP endpoint.

- Packet loss:
  - Symptom: Missing responses or incomplete data.
  - Cause: UDP does not guarantee delivery.
  - Action: Implement application-level retries, sequence numbers, and idempotency. Use timeouts and exponential backoff where appropriate.

- Large messages:
  - Symptom: Unexpected fragmentation or partial reads.
  - Cause: Messages larger than `MAX_UDP_PAYLOAD_SIZE` are split into multiple datagrams.
  - Action: Ensure the application reads until the complete logical message is assembled and flushes at correct boundaries.

- Timeouts:
  - Symptom: `InterruptedIOException` during read operations.
  - Cause: Socket timeout expired while waiting for a datagram.
  - Action: Increase `setTimeout` or adjust application retry logic.

- Multicast not working:
  - Symptom: Broadcasting or group traffic not received.
  - Cause: `UdpLayer` is designed for unicast and filters by destination address.
  - Action: Use a custom transport or modify the implementation to use `MulticastSocket` if multicast is required.

Practical example outline for a UDP client:
1. Create `TcpConnectionBuilder` with the meter’s IP address and default or configured port.
2. Call `setTranportProtocol(InetTransportProtocol.UDP)`.
3. Optionally call `useWrapper()` or `useHdlc()` to select the session layer.
4. Build the connection and configure timeouts as needed.
5. Perform DLMS operations and handle exceptions related to timeouts and network unreliability.

For the console client, use the `-udp` flag to enable UDP mode.

**Section sources**
- [UdpLayer.java:223-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L223-L259)
- [UdpLayerTest.java:170-187](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L170-L187)
- [ConsoleClientCliParser.java:106-106](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L106-L106)
- [ConsoleClientCliParser.java:215-216](file://src/main/java/org/openmuc/jdlms/app/client/ConsoleClientCliParser.java#L215-L216)

## Conclusion
jDLMS’s UDP transport provides a lightweight, connectionless pathway for DLMS over UDP. `UdpLayer` handles datagram I/O, peer filtering, and socket timeouts, but it does not add reliability, ordering, or multicast capabilities. Applications should choose UDP when low overhead and simplicity outweigh the need for guaranteed delivery, and should implement appropriate retry and timeout strategies at higher layers. Use TCP when ordered, reliable delivery is essential. Configuration centers on destination address and port, socket timeouts, and UDP selection through `TcpConnectionBuilder`. For multicast or advanced networking features, a custom transport layer would be necessary beyond the current `UdpLayer` design.

[No sources needed since this section summarizes without analyzing specific files]