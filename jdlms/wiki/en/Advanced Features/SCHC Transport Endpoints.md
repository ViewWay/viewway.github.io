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

# SCHC Transport Endpoints

<cite>
**Referenced Files in This Document**   
- [SchcEndpoints.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java)
- [AbstractSchcEndpoint.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java)
- [SchcDeviceEndpoint.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java)
- [SchcGatewayEndpoint.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java)
- [SchcLinkLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java)
- [SchcFragmentationConfig.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java)
- [SchcEndpointStats.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java)
- [ApduListener.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java)
- [SchcEndpointConfig.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java)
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
This document describes the new transport-layer integration under `org.openmuc.jdlms.transportlayer.schc`. It provides a pluggable SCHC transport layer that integrates the existing FR engine with DLMS/COSEM APDUs over an LPWAN-style link. The package exposes:

- A factory for creating device and gateway endpoints.
- Two endpoint implementations: one for the meter (device) side and one for the network server (gateway) side.
- An abstract base class implementing compression, decompression, fragmentation, reassembly, reliability timers, and statistics.
- A pluggable `SchcLinkLayer` interface for the underlying L2 technology.
- Configuration classes for IPv6/UDP header parameters and optional fragmentation/reassembly behavior.
- Thread-safe endpoint statistics covering both compressed and fragmented traffic.

The implementation is documented as an experimental integration aligned with IEC 62056-8-12 and RFC 8724.

## Project Structure
The relevant source files live under `src/main/java/org/openmuc/jdlms/transportlayer/schc`:

| File | Role |
|---|---|
| `SchcEndpoints.java` | Factory providing `deviceEndpoint(...)` and `gatewayEndpoint(...)` builders. |
| `AbstractSchcEndpoint.java` | Shared compression/decompression, F/R state machine, timer-driven drive loop, and stats. |
| `SchcDeviceEndpoint.java` | Meter-side endpoint using UP direction semantics. |
| `SchcGatewayEndpoint.java` | Gateway-side endpoint using DOWN direction semantics. |
| `SchcLinkLayer.java` | Pluggable L2 send/receive abstraction for SCHC packets. |
| `SchcFragmentationConfig.java` | Immutable configuration for the F/R rule profile and size switch. |
| `SchcEndpointConfig.java` | Immutable IPv6/UDP header parameters used to build virtual packets. |
| `SchcEndpointStats.java` | Monotonic counters for transmitted/received packets, fragments, ACKs, aborts, and drops. |
| `ApduListener.java` | Callback receiving reconstructed DLMS APDUs. |

```mermaid
graph TB
    SchcEndpoints["SchcEndpoints<br/>Factory"] --> SchcDeviceEndpoint["SchcDeviceEndpoint<br/>UP endpoint"]
    SchcEndpoints --> SchcGatewayEndpoint["SchcGatewayEndpoint<br/>DOWN endpoint"]
    SchcDeviceEndpoint --> AbstractSchcEndpoint["AbstractSchcEndpoint<br/>shared logic"]
    SchcGatewayEndpoint --> AbstractSchcEndpoint
    AbstractSchcEndpoint --> SchcLinkLayer["SchcLinkLayer<br/>pluggable L2"]
    AbstractSchcEndpoint --> SchcEndpointStats["SchcEndpointStats<br/>counters"]
    SchcDeviceEndpoint -.-> ApduListener["ApduListener<br/>APDU callback"]
    SchcGatewayEndpoint -.-> ApduListener
    SchcEndpoints --> SchcEndpointConfig["SchcEndpointConfig<br/>IPv6/UDP headers"]
    SchcEndpoints --> SchcFragmentationConfig["SchcFragmentationConfig<br/>F/R profile + threshold"]
```

**Diagram sources**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [AbstractSchcEndpoint.java:1-719](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L719)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

**Section sources**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [AbstractSchcEndpoint.java:1-719](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L719)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

## Core Components

### Factory: `SchcEndpoints`
`SchcEndpoints` is a final utility class whose only purpose is construction. It provides overloaded methods for:

- `deviceEndpoint(context, link)` — default header config, no field computer, no F/R.
- `deviceEndpoint(context, link, config, fieldComputer)` — explicit IPv6/UDP headers and optional `FieldComputer`.
- `deviceEndpoint(context, link, frConfig)` — default headers plus F/R support.
- `deviceEndpoint(context, link, config, fieldComputer, frConfig)` — full control.
- `gatewayEndpoint(context, link, fieldComputer)` — default headers plus optional field computer.
- `gatewayEndpoint(context, link, config, fieldComputer)` — explicit headers.
- `gatewayEndpoint(context, link, fieldComputer, frConfig)` — default headers plus F/R.
- `gatewayEndpoint(context, link, config, fieldComputer, frConfig)` — full control.

Key design points:

- Both sides must share the same `SchcContext`; the context contains the rule set.
- The device endpoint compresses uplink packets with UP; the gateway endpoint compresses downlink packets with DOWN.
- Received packets are decompressed with the opposite direction because the peer performed compression.
- Optional `FieldComputer` supports `compute-*` decompression actions required by the DLMS SCHC profile.
- Optional `SchcFragmentationConfig` enables the F/R path.

**Section sources**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)

### Endpoint Base: `AbstractSchcEndpoint`
`AbstractSchcEndpoint` implements the shared lifecycle and protocol plumbing:

- Holds `SchcContext`, `SchcEndpointConfig`, `SchcLinkLayer`, optional `SchcFragmentationConfig`, and a per-endpoint `SchcEndpointStats`.
- Creates a `SchcCompressor` and `SchcDecompressor` from the shared context.
- Registers itself as the `SchcLinkLayer.Listener` during construction.
- Builds the full virtual packet, converts it into SCHC header fields, compresses or decompresses, rebuilds the packet when needed, parses the COSEM wrapper, and hands the APDU to the registered `ApduListener`.
- Implements the F/R receive dispatch order: abort → ACK for local outbound session → ACK request → data fragment.
- Drives outbound fragmentation sessions synchronously through `driveFragmentation()`.

Important responsibilities:

- **Compression path**: APDU + wrapper + configured IPv6/UDP headers → SCHC packet → send via link.
- **Decompression path**: received SCHC packet → decompress with opposite direction → rebuild packet → parse wrapper/APDU → deliver to listener.
- **Uncompressed handling**: when no compression rule matches, the residue is split at fixed DLMS field widths and rebuilt the same way.
- **Fragmentation path**: packets exceeding the effective threshold are fragmented using the configured profile.
- **Reliability model**: sender retransmits tiles based on bitmap ACKs or ACK requests, tracks retries, and sends a sender abort after exhausting `maxAckRequests`.
- **Thread model**: no threads are started. With zero retransmission timer, the whole session runs inside `sendApdu`; with a positive timer, the host must periodically call `driveFragmentation()`.

Validation and error behavior include rejecting null arguments, validating the F/R rule ID against the context, incrementing malformed/dropped counters, logging silent drops as warnings, and throwing `IllegalStateException` when a fragmentation session is still active.

**Section sources**
- [AbstractSchcEndpoint.java:1-719](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L719)

### Device Endpoint: `SchcDeviceEndpoint`
`SchcDeviceEndpoint` represents the meter side:

- Overrides `sendDirection()` to return UP.
- Receives packets from the gateway and treats them as DOWN-compressed.
- Provides `onReceive(byte[])` and the alias `onSchcPacket(byte[])` for incoming frames.
- Exposes `sendApdu(byte[], CosemWrapperHeader)` for sending uplink DLMS APDUs.

It delegates all compression, decomposition, fragmentation, and reliability logic to `AbstractSchcEndpoint`.

**Section sources**
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)

### Gateway Endpoint: `SchcGatewayEndpoint`
`SchcGatewayEndpoint` represents the network server side:

- Overrides `sendDirection()` to return DOWN.
- Receives packets from the device and treats them as UP-compressed.
- Notes that the gateway is the natural place for the DLMS SCHC profile’s `FieldComputer`.
- Provides `onReceive(byte[])`, `onSchcPacket(byte[])`, and `sendApdu(byte[], CosemWrapperHeader)`.

Like the device endpoint, it relies on `AbstractSchcEndpoint` for core behavior.

**Section sources**
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)

### Pluggable Link Layer: `SchcLinkLayer`
`SchcLinkLayer` is the transport boundary between the SCHC endpoint and the physical or virtual L2 technology:

- `send(byte[])` writes a complete SCHC packet starting with the RuleID byte.
- `setListener(Listener)` registers the endpoint as the receiver callback.
- `Listener.onReceive(byte[])` delivers incoming SCHC packets to the endpoint.

The interface deliberately treats SCHC packets as opaque octets; compression and decompression remain in the endpoint layer above it.

**Section sources**
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)

### Fragmentation Configuration: `SchcFragmentationConfig`
`SchcFragmentationConfig` is an immutable object describing the optional F/R path:

- Wraps a `SchcFrProfile`.
- Supports an automatic threshold computed from the regular tile size, RCS bits, and F/R header bytes.
- Supports an explicit threshold override in octets.
- Supports always-fragment mode so every packet receives RCS protection even if small.
- Validates its inputs and rejects null profiles and negative thresholds.
- Computes `effectiveThresholdBytes()` returning at least 1.

Both endpoints in a link must use equal profiles. The constructor of the endpoint validates that the F/R rule ID does not collide with any compression rule ID or the uncompressed rule ID.

**Section sources**
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)

### Endpoint Statistics: `SchcEndpointStats`
`SchcEndpointStats` holds monotonic, thread-safe counters for one endpoint:

- Packets: `txPackets`, `rxPackets`.
- Fragments: `txFragments`, `rxFragments`, `txRetransmittedFragments`.
- Reliability: `txAcks`, `rxAcks`, `txAckRequests`, `rxAckRequests`, `txAborts`, `rxAborts`.
- Drops: `droppedNoListener`, `droppedMalformed`.

Counters are never reset and are updated for both compressed and fragmented paths where applicable. They help diagnose missing listeners, malformed frames, excessive retransmissions, and abort conditions.

**Section sources**
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

### APDU Listener: `ApduListener`
`ApduListener` is the application-facing callback for received APDUs:

- Delivered after successful SCHC decompression and packet reconstruction.
- Carries the COSEM wrapper header and the APDU byte array.
- If no listener is registered, the endpoint still processes fragmentation reliability but counts the delivery failure in `droppedNoListener`.

**Section sources**
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

### Endpoint Header Configuration: `SchcEndpointConfig`
`SchcEndpointConfig` defines the IPv6/UDP header values used when building the uncompressed virtual packet:

- Defaults reproduce the IEC 62056-8-12 Annex A.1 sample numbers.
- Supports creation from explicit IPv6 header, UDP ports, UDP length, and UDP checksum.
- Exposes getters for the IPv6 header and a constructed UDP header.

These values must match the static targets in the shared SCHC context for compression rules to apply.

**Section sources**
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)

## Architecture Overview

### High-Level Flow

```mermaid
graph TB
    Application["Application"] --> DeviceEndpoint["SchcDeviceEndpoint.sendApdu(...)"]
    Application --> GatewayEndpoint["SchcGatewayEndpoint.sendApdu(...)"]
    DeviceEndpoint --> AbstractEndpoint["AbstractSchcEndpoint"]
    GatewayEndpoint --> AbstractEndpoint
    AbstractEndpoint --> VirtualPacket["Virtual packet builder<br/>IPv6 + UDP + Wrapper + APDU"]
    AbstractEndpoint --> Compressor["SCHC compressor"]
    AbstractEndpoint --> Decompressor["SCHC decompressor"]
    AbstractEndpoint --> Fragmenter["F/R fragmenter"]
    AbstractEndpoint --> Reassembler["F/R reassembler"]
    AbstractEndpoint --> Stats["SchcEndpointStats"]
    AbstractEndpoint --> Link["SchcLinkLayer"]
    Link --> Peer["Peer endpoint"]
    Peer --> Link
    AbstractEndpoint --> Listener["ApduListener.onApdu(...)"]
```

**Diagram sources**
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [AbstractSchcEndpoint.java:1-719](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L719)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

### Class Relationships

```mermaid
classDiagram
    class SchcEndpoints {
        <<utility>>
        +deviceEndpoint(...)
        +gatewayEndpoint(...)
    }

    class SchcLinkLayer {
        <<interface>>
        +send(schcPacket)
        +setListener(listener)
    }

    class Listener {
        <<interface>>
        +onReceive(schcPacket)
    }

    class SchcEndpointConfig {
        +defaultConfig()
        +of(ipv6Header, srcPort, dstPort, udpLength, udpChecksum)
        +getIpv6Header()
        +getUdpHeader()
    }

    class SchcFragmentationConfig {
        +of(profile)
        +of(profile, thresholdOverrideBytes, alwaysFragment)
        +getProfile()
        +getThresholdOverrideBytes()
        +isAlwaysFragment()
        +effectiveThresholdBytes()
    }

    class SchcEndpointStats {
        +getTxPackets()
        +getRxPackets()
        +getTxFragments()
        +getRxFragments()
        +getTxAcks()
        +getRxAcks()
        +getTxAckRequests()
        +getRxAckRequests()
        +getTxAborts()
        +getRxAborts()
        +getDroppedNoListener()
        +getDroppedMalformed()
    }

    class ApduListener {
        <<interface>>
        +onApdu(wrapperHeader, apdu)
    }

    class AbstractSchcEndpoint {
        -context
        -config
        -link
        -frConfig
        -stats
        -compressor
        -decompressor
        -reassembler
        -session
        +sendApdu(apdu, wrapperHeader)
        +onReceive(schcPacket)
        +driveFragmentation()
        +setApduListener(listener)
        +getStats()
    }

    class SchcDeviceEndpoint {
        +onReceive(schcPacket)
        +onSchcPacket(schcPacket)
        +sendApdu(apdu, wrapperHeader)
    }

    class SchcGatewayEndpoint {
        +onReceive(schcPacket)
        +onSchcPacket(schcPacket)
        +sendApdu(apdu, wrapperHeader)
    }

    SchcEndpoints --> SchcDeviceEndpoint : "creates"
    SchcEndpoints --> SchcGatewayEndpoint : "creates"
    SchcDeviceEndpoint --|> AbstractSchcEndpoint
    SchcGatewayEndpoint --|> AbstractSchcEndpoint
    AbstractSchcEndpoint ..> SchcLinkLayer : "uses"
    AbstractSchcEndpoint ..> SchcEndpointStats : "updates"
    AbstractSchcEndpoint ..> SchcEndpointConfig : "reads"
    AbstractSchcEndpoint ..> SchcFragmentationConfig : "reads"
    AbstractSchcEndpoint ..> ApduListener : "calls"
```

**Diagram sources**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [AbstractSchcEndpoint.java:1-719](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L719)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

## Detailed Component Analysis

### Outgoing APDU Flow

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Device as "SchcDeviceEndpoint"
    participant Base as "AbstractSchcEndpoint"
    participant Link as "SchcLinkLayer"
    participant Peer as "Peer Endpoint"

    App->>Device: "sendApdu(apdu, wrapperHeader)"
    Device->>Base: "sendApdu(apdu, wrapperHeader)"
    Base->>Base: "build virtual packet"
    Base->>Base: "compress SCHC packet"
    Base->>Base: "check fragmentation threshold"
    alt "Not fragmented"
        Base->>Link: "send(SCHC packet)"
        Link-->>Peer: "deliver SCHC packet"
    else "Fragmented"
        Base->>Base: "startFragmentationSession()"
        Base->>Link: "send(initial fragments)"
        Note over Base,Link: "ACKs may arrive within the same link.send call"
        Base->>Base: "driveFragmentation()"
        Base->>Link: "send(retransmissions or ACK requests)"
        Link-->>Peer: "deliver fragments/ACKs"
    end
```

**Diagram sources**
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [AbstractSchcEndpoint.java:201-500](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L201-L500)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)

### Incoming Packet Dispatch

```mermaid
flowchart TD
    Start(["onReceive(frame)"]) --> Validate["Validate frame not empty"]
    Validate --> Empty{"Empty?"}
    Empty -->|Yes| DropMalformed["Increment droppedMalformed<br/>Log warning"]
    Empty -->|No| CheckFR{"Matches F/R rule id?"}
    CheckFR -->|Yes| OnFR["onFragmentationFrame(frame)"]
    CheckFR -->|No| Deliver["Deliver SCHC packet"]
    Deliver --> Decompress["Decompress with opposite direction"]
    Decompress --> Rebuild["Rebuild full packet"]
    Rebuild --> Parse["Parse wrapper header and APDU"]
    Parse --> HasListener{"ApduListener registered?"}
    HasListener -->|Yes| CallListener["Call onApdu(wrapper, apdu)"]
    HasListener -->|No| DropNoListener["Increment droppedNoListener"]
    OnFR --> HandleAbort["Check abort first"]
    HandleAbort --> HandleAck["Check ACK for local outbound session"]
    HandleAck --> HandleAckRequest["Check ACK request shape"]
    HandleAckRequest --> HandleData["Feed data fragment to reassembler"]
    HandleData --> Result{"Reassembly result"}
    Result --> Complete["COMPLETE -> decompression receive path"]
    Result --> Pending["IN_PROGRESS/WINDOW_LOST_TILES -> absorb or answer pending ACK"]
```

**Diagram sources**
- [AbstractSchcEndpoint.java:201-500](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L201-L500)

### Fragmentation Decision Logic

```mermaid
flowchart TD
    Enter(["sendApdu(apdu, wrapperHeader)"]) --> Build["Build virtual packet"]
    Build --> Headers["Convert to SCHC header fields"]
    Headers --> Compress["Compress SCHC packet"]
    Compress --> Bytes["Serialize SCHC bytes"]
    Bytes --> StatsTx["Increment txPackets"]
    StatsTx --> FrEnabled{"F/R enabled?"}
    FrEnabled -->|No| SendOne["Send single SCHC packet"]
    FrEnabled -->|Yes| Threshold["Compare bytes.length with effectiveThresholdBytes()"]
    Threshold --> Always{"alwaysFragment true?"}
    Always -->|Yes| StartSession["Start fragmentation session"]
    Always -->|No| OverLimit{"bytes.length > threshold?"}
    OverLimit -->|No| SendOne
    OverLimit -->|Yes| StartSession
    StartSession --> Drive["driveFragmentation()"]
    SendOne --> Exit(["Return"])
    Drive --> Exit
```

**Diagram sources**
- [AbstractSchcEndpoint.java:201-500](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L201-L500)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)

### Direction Semantics

| Endpoint | Local send direction | Peer compressed direction | Receive decompression direction |
|---|---:|---:|---:|
| `SchcDeviceEndpoint` | UP | DOWN | DOWN |
| `SchcGatewayEndpoint` | DOWN | UP | UP |

This follows RFC 8724 Section 7.1 and ensures bidirectional BI rule fields can reuse the same target values in both directions.

**Section sources**
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)

## Dependency Analysis

### Internal Dependencies

```mermaid
graph LR
    SchcEndpoints["SchcEndpoints"] --> SchcDeviceEndpoint
    SchcEndpoints --> SchcGatewayEndpoint
    SchcDeviceEndpoint --> AbstractSchcEndpoint
    SchcGatewayEndpoint --> AbstractSchcEndpoint
    AbstractSchcEndpoint --> SchcLinkLayer
    AbstractSchcEndpoint --> SchcEndpointStats
    AbstractSchcEndpoint --> SchcEndpointConfig
    AbstractSchcEndpoint --> SchcFragmentationConfig
    AbstractSchcEndpoint --> ApduListener
```

**Diagram sources**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [AbstractSchcEndpoint.java:1-719](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L719)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

### Coupling and Cohesion

- `SchcEndpoints` has no state and low coupling beyond construction; it centralizes API ergonomics.
- `AbstractSchcEndpoint` is the highest-complexity component, combining compression, decompression, F/R state, timer management, and statistics. Its cohesion is high around the transport protocol but its surface area is broad.
- `SchcDeviceEndpoint` and `SchcGatewayEndpoint` are thin subclasses differing primarily in direction semantics and public aliases.
- `SchcLinkLayer` decouples the transport layer from hardware or driver details.
- `SchcEndpointConfig` and `SchcFragmentationConfig` are immutable value objects, improving safety and testability.
- `SchcEndpointStats` is a dedicated metrics component with no protocol state.

**Section sources**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [AbstractSchcEndpoint.java:1-719](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L719)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

## Performance Considerations

- **Zero-thread design**: The endpoints do not create background threads. All work occurs in the calling thread. This avoids scheduling overhead but means long-running fragmentation sessions block the caller unless `retransmissionTimerMs > 0` and `driveFragmentation()` is driven externally.
- **Synchronous link assumption**: The implementation expects `link.send` to invoke the peer listener before returning. In this model, ACKs arrive synchronously and retransmissions can occur inside the original `sendApdu` call.
- **Reentrancy guard**: The internal `driving` flag prevents recursive driving when the synchronous link triggers another `driveFragmentation` call.
- **Single session per direction**: The F/R engine pins DTag to 0, so each endpoint carries exactly one active F/R rule and serves one packet at a time per direction. Concurrent fragmented transfers on the same rule are not supported.
- **Automatic threshold**: Without an override, the effective threshold is the largest packet that fits a single All-1 fragment, minimizing RCS overhead for small packets.
- **Always-fragment mode**: Forces every packet through the F/R path, adding RCS protection but increasing header overhead.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### No APDU Is Delivered to the Application
- Verify that `setApduListener(...)` was called on the endpoint.
- Check `SchcEndpointStats.getDroppedNoListener()`; packets successfully decompressed without a listener are counted there.
- Confirm that the endpoint is actually receiving frames through `SchcLinkLayer.setListener(...)`.

**Section sources**
- [AbstractSchcEndpoint.java:201-500](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L201-L500)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

### Malformed Frames Are Dropped
- Empty frames are rejected immediately and counted in `droppedMalformed`.
- Frames matching the F/R rule ID but failing parsing or reassembly also count as malformed.
- Inspect the raw SCHC packet passed to `onReceive` and validate the RuleID byte.

**Section sources**
- [AbstractSchcEndpoint.java:201-500](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L201-L500)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

### Fragmentation Session Times Out
- If `retransmissionTimerMs == 0`, the session runs entirely inside `sendApdu`; ensure the link delivers ACKs synchronously.
- If `retransmissionTimerMs > 0`, call `driveFragmentation()` periodically until the session ends.
- Monitor `txAckRequests`, `txRetransmittedFragments`, and `txAborts` to detect whether the peer is responding.
- A sender abort is sent when `maxAckRequests` is exhausted.

**Section sources**
- [AbstractSchcEndpoint.java:201-500](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L201-L500)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

### Compression Fails or Falls Back to Uncompressed
- Ensure the shared `SchcContext` and `SchcEndpointConfig` match the peer’s rule set and IPv6/UDP targets.
- If no compression rule matches, the endpoint falls back to the uncompressed rule ID and rebuilds the packet from the residue.
- Validate that the wrapper header length equals the APDU length.

**Section sources**
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [AbstractSchcEndpoint.java:201-500](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L201-L500)

### IllegalStateError During Send
- The endpoint allows only one active fragmentation session per rule. Calling `sendApdu` while a previous fragmented session is still active throws `IllegalStateException`.
- Ensure the previous session completes before sending another packet on the same rule.

**Section sources**
- [AbstractSchcEndpoint.java:201-500](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L201-L500)

## Conclusion
The `org.openmuc.jdlms.transportlayer.schc` package adds a structured transport layer bridging DLMS/COSEM APDUs and SCHC over a pluggable link. `SchcEndpoints` provides ergonomic construction, `SchcDeviceEndpoint` and `SchcGatewayEndpoint` encapsulate direction-specific behavior, and `AbstractSchcEndpoint` implements the compression, decompression, fragmentation, reassembly, reliability, and statistics required by IEC 62056-8-12 and RFC 8724. The design favors a synchronous, zero-thread model suitable for blocking drivers or test links, while offering an external `driveFragmentation()` hook for asynchronous environments. `SchcEndpointStats` and `ApduListener` give operators visibility into protocol health and application-level delivery.

[No sources needed since this section summarizes without analyzing specific files]