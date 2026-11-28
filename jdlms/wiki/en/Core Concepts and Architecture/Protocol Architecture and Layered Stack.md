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

# Protocol Architecture and Layered Stack

<cite>
**Referenced Files in This Document**   
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [InitiateRequest.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateRequest.java)
- [InitiateResponse.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateResponse.java)
- [AARQApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AARQApdu.java)
- [AAREApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AAREApdu.java)
- [ACSEApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/ACSEApdu.java)
- [Data_Notification.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Data_Notification.java)
- [General_Glo_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java)
- [General_Ded_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java)
- [General_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java)
- [General_Signing.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Signing.java)
- [General_Block_Transfer.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java)
- [cosem.asn](file://asn1/cosem/cosem.asn)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
</cite>

## Update Summary
**Changes Made**   
- Updated the APDU, COSEM PDU, and Data Flow section to enumerate the six new Green Book Edition 10 service types
- Added detailed documentation of new COSEM PDU structures: data-notification, general-glo-ciphering, general-ded-ciphering, general-ciphering, general-signing, and general-block-transfer
- Enhanced the COSEM PDU type enumeration with complete tag mappings for all new service types
- Added structural descriptions of the new ASN.1 schema definitions and their generated Java classes

## Table of Contents
1. [Introduction](#introduction)
2. [Project Structure](#project-structure)
3. [Core Components](#core-components)
4. [Architecture Overview](#architecture-overview)
5. [Detailed Component Analysis](#detailed-component-analysis)
6. [Association Handshake: ACSE AARQ/AARE and DLMS Initiate Negotiation](#association-handshake-acse-aaraqaare-and-dlms-initiate-negotiation)
7. [APDU, COSEM PDU, and Data Flow](#apdu-cosem-pdu-and-data-flow)
8. [Error Handling and Exception Propagation](#error-handling-and-exception-propagation)
9. [Performance Considerations by Transport Mechanism](#performance-considerations-by-transport-mechanism)
10. [Conclusion](#conclusion)

## Introduction
This document explains the layered protocol architecture implemented by jDLMS for DLMS/COSEM communication. The stack is organized into three logical layers:

- **Transport layer**: Provides a byte stream over TCP, UDP, or IEC 62056-21 serial links.
- **Session layer**: Wraps or frames transport bytes according to DLMS conventions (wrapper header or HDLC), performs association negotiation, security setup, and PDU routing.
- **Application layer**: Represents COSEM services such as attribute access, method invocation, and event notification.

The public entry point `DlmsConnection` orchestrates these layers, manages the request-response lifecycle, negotiates association and security, and exposes application-level methods like get, set, and action.

## Project Structure
The relevant code is split across several packages:

- `org.openmuc.jdlms`: Public API and connection orchestration (`DlmsConnection`, settings, exceptions).
- `org.openmuc.jdlms.transportlayer.client`: Transport implementations (`TcpLayer`, `UdpLayer`, `Iec21Layer`) and the `TransportLayer` interface.
- `org.openmuc.jdlms.sessionlayer.client`: Session abstractions and implementations (`WrapperLayer`, `HdlcLayer`).
- `org.openmuc.jdlms.internal`: Internal APDU handling, ASN.1 wrappers, security helpers, and COSEM types.
- `java-gen/org/openmuc/jdlms/internal/asn1/*`: Generated ASN.1 models for ACSE and COSEM PDUs.

```mermaid
graph TB
    Client["Client Application"] --> DlmsConnection["DlmsConnection<br/>Orchestrator"]
    DlmsConnection --> SessionLayer["SessionLayer<br/>WrapperLayer / HdlcLayer"]
    SessionLayer --> TransportLayer["TransportLayer<br/>TcpLayer / UdpLayer / Iec21Layer"]
    TransportLayer --> Network["TCP Socket / UDP Datagram / Serial Port"]
    DlmsConnection --> Apdu["APdu<br/>ACSE + COSEM wrapper"]
    Apdu --> CosemPdu["COSEMpdu<br/>GET/SET/ACTION/INITIATE/etc."]
```

**Diagram sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)

**Section sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)

## Core Components
- **DlmsConnection**: Abstract client-side coordinator that owns a `SessionLayer`, constructs and sends ACSE and COSEM PDUs, handles timeouts, response queues, replay protection, and provides high-level COSEM operations.
- **TransportLayer**: Abstraction over physical transports with `open()`, `close()`, timeout configuration, and input/output streams.
- **TcpLayer**: TCP socket implementation using buffered streams.
- **UdpLayer**: UDP datagram implementation that wraps datagrams in a stream-like interface.
- **Iec21Layer**: IEC 62056-21 serial link implementation with optional handshake and baud-rate negotiation.
- **SessionLayer**: Abstraction for sending and receiving transport-service-data-units (TSDUs), starting listeners, and closing resources.
- **WrapperLayer**: Implements the DLMS wrapper framing on top of an IP-based transport.
- **HdlcLayer**: Implements HDLC framing per IEC 62056-46, including sequence numbers, segmentation, and frame buffering.
- **APdu**: Encodes/decodes the outer ACSE envelope and inner COSEM payload, including encryption and raw-message capture hooks.

**Section sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)

## Architecture Overview
The jDLMS client stack composes layers vertically:

- `DlmsConnection` creates and owns a `SessionLayer`.
- `WrapperLayer` uses a `TransportLayer` for IP-based transports.
- `HdlcLayer` encapsulates serial HDLC behavior and may be used directly by higher layers when HDLC framing is required.
- `APdu` sits between session/application logic and transport serialization, handling ACSE and COSEM encoding, security processing, and raw message logging.

```mermaid
classDiagram
    class DlmsConnection {
        -SessionLayer sessionLayer
        -Settings settings
        +get(params)
        +set(params)
        +action(params)
        +disconnect()
        +connect()
        +send(pdu)
    }

    class SessionLayer {
        <<interface>>
        +startListening(listener)
        +send(data, off, len, builder)
        +close()
    }

    class WrapperLayer {
        -TransportLayer transportLayer
        +startListening(listener)
        +send(data, off, len, builder)
        +close()
    }

    class HdlcLayer {
        -HdlcConnection hdlcConnection
        +startListening(listener)
        +send(data, off, len, builder)
        +close()
    }

    class TransportLayer {
        <<interface>>
        +open()
        +isClosed() bool
        +setTimeout(timeout)
        +getInputStream()
        +getOutpuStream()
        +close()
    }

    class TcpLayer {
        -Socket socket
        +open()
        +close()
    }

    class UdpLayer {
        -DatagramSocket socket
        +open()
        +close()
    }

    class Iec21Layer {
        -SerialPort serialPort
        +open()
        +close()
    }

    class APdu {
        -ACSEApdu acseAPdu
        -COSEMpdu cosemPdu
        +encode(buffer, ...)
        +decode(bytes, ...)
    }

    DlmsConnection --> SessionLayer : "owns"
    WrapperLayer --> TransportLayer : "uses"
    HdlcLayer ..|> SessionLayer
    TcpLayer ..|> TransportLayer
    UdpLayer ..|> TransportLayer
    Iec21Layer ..|> TransportLayer
    DlmsConnection --> APdu : "encodes/decodes"
```

**Diagram sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)

## Detailed Component Analysis

### Transport Layer
The transport layer abstracts the underlying network or serial medium.

- **Interface contract**: `TransportLayer` extends `StreamAccessor`, exposing `open()`, `isClosed()`, timeout control, and stream accessors.
- **TCP**: `TcpLayer` opens a Java `Socket`, configures buffered streams, sets socket timeout, and safely closes resources. It throws an exception if opened twice.
- **UDP**: `UdpLayer` wraps a `DatagramSocket` behind `InputStream`/`OutputStream` adapters. It segments writes to fit UDP packet size and buffers incoming packets.
- **IEC 62056-21 serial**: `Iec21Layer` builds a serial port, optionally performs a handshake (address identification, baud rate negotiation), and configures data bits, parity, stop bits, and timeouts.

```mermaid
flowchart TD
    Start(["Open Transport"]) --> CheckType{"Transport Type?"}
    CheckType -->|TCP| TcpOpen["Create Socket<br/>Buffered Streams"]
    CheckType -->|UDP| UdpOpen["Create DatagramSocket<br/>Wrap Streams"]
    CheckType -->|IEC 62056-21| SerialOpen["Build SerialPort<br/>Optional Handshake"]
    TcpOpen --> Ready["Ready"]
    UdpOpen --> Ready
    SerialOpen --> Ready
    Ready --> Send["Write Bytes"]
    Ready --> Receive["Read Bytes"]
    Send --> End(["Close"])
    Receive --> End
```

**Diagram sources**
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)

**Section sources**
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)

### Session Layer
The session layer provides two main implementations:

- **WrapperLayer**: Adds a fixed-length wrapper header before each payload and starts a background reader thread. It delegates all I/O to `TransportLayer`.
- **HdlcLayer**: Implements HDLC framing, segmenting large messages, maintaining send/receive sequence numbers, and interacting with an internal HDLC connection.

```mermaid
sequenceDiagram
    participant App as "DlmsConnection"
    participant Sess as "SessionLayer"
    participant Wrap as "WrapperLayer"
    participant Hdlc as "HdlcLayer"
    participant Trans as "TransportLayer"

    App->>Sess: startListening(listener)
    alt IP transport
        Sess->>Wrap: startListening(listener)
        Wrap->>Trans: open()
        Wrap-->>App: dataReceived(...)
    else HDLC transport
        Sess->>Hdlc: startListening(listener)
        Hdlc->>Trans: open()
        Hdlc-->>App: dataReceived(...)
    end
    App->>Sess: send(TSDU)
    Sess->>Wrap: send(wrapper + TSDU)
    Sess->>Hdlc: send(HDLC frame(s))
```

**Diagram sources**
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)

**Section sources**
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)

### Application Layer Orchestration: DlmsConnection
`DlmsConnection` is the central orchestrator:

- Holds a `SessionLayer` and a response queue.
- Initializes frame counters, invoke IDs, buffer sizes, and security state.
- Exposes high-level COSEM operations (`get`, `set`, `action`) that encode COSEM requests, send them through the session layer, wait for responses, and decode results.
- Manages graceful disconnect via ACSE release.
- Performs association handshake: ACSE AARQ/AARE exchange followed by DLMS InitiateRequest/InitiateResponse negotiation.

```mermaid
sequenceDiagram
    participant App as "Client Code"
    participant Conn as "DlmsConnection"
    participant Sess as "SessionLayer"
    participant Net as "Transport"

    App->>Conn: connect()
    Conn->>Sess: startListening(listener)
    Conn->>Sess: send(AARQ + InitiateRequest)
    Sess->>Net: write(bytes)
    Net-->>Sess: read(bytes)
    Sess-->>Conn: response APDU
    Conn->>Conn: validate AARE and negotiate Initiate
    App->>Conn: get/set/action(...)
    Conn->>Sess: send(COSEM request)
    Sess->>Net: write(bytes)
    Net-->>Sess: read(bytes)
    Sess-->>Conn: COSEM response
    Conn-->>App: result
```

**Diagram sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)

**Section sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)

## Association Handshake: ACSE AARQ/AARE and DLMS Initiate Negotiation
The association process has two phases:

1. **ACSE AARQ/AARE exchange**: The client constructs an `AARQApdu` with application context name and authentication mechanism, then encodes it inside an `ACSEApdu`. The server replies with an `AAREApdu`. The decoder validates the association result and maps diagnostic information to jDLMS exceptions when necessary.
2. **DLMS InitiateRequest/InitiateResponse negotiation**: The client sends a COSEM `InitiateRequest` carrying conformance, version, and maximum receive PDU size. The server responds with `InitiateResponse`, which determines negotiated features, maximum PDU size, and referencing mode.

```mermaid
sequenceDiagram
    participant Client as "DlmsConnection"
    participant Session as "SessionLayer"
    participant Server as "DLMS Server"

    Client->>Client: Build AARQ + ContextName + AuthMechanism
    Client->>Client: Build COSEM InitiateRequest
    Client->>Session: send(ACSE AARQ + InitiateRequest)
    Session->>Server: transmit bytes
    Server-->>Session: ACSE AARE + COSEM InitiateResponse
    Session-->>Client: APDU response
    Client->>Client: Validate AARE result
    Client->>Client: Process InitiateResponse<br/>Negotiate conformance, max PDU size, referencing method
```

**Diagram sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [AARQApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AARQApdu.java)
- [AAREApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AAREApdu.java)
- [ACSEApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/ACSEApdu.java)
- [InitiateRequest.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateRequest.java)
- [InitiateResponse.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateResponse.java)

Key behaviors from the implementation:

- The client prepares `ApplicationContextName` and `MechanismName` based on configured security suite.
- For HLS mechanisms, the client generates a challenge and attaches calling AP title containing system title.
- The ACSE AARE result is validated; errors are converted to fatal exceptions with meaningful fault and exception identifiers.
- The DLMS InitiateResponse updates maximum send PDU size, negotiated conformance, and validates referencing method.

**Section sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [AARQApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AARQApdu.java)
- [AAREApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/AAREApdu.java)
- [ACSEApdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/iso/acse/ACSEApdu.java)
- [InitiateRequest.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateRequest.java)
- [InitiateResponse.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/InitiateResponse.java)

## APDU, COSEM PDU, and Data Flow
An APDU consists of an outer ACSE envelope and an inner COSEM payload. Encoding and decoding flow:

- **Encoding**: `DlmsConnection.encodeAPdu` chooses encrypted or unencrypted path. If encryption is enabled, `APdu.encode` encrypts the COSEM payload and wraps it in ACSE. Raw message builders can capture plaintext or ciphertext for diagnostics.
- **Decoding**: `APdu.decode` parses ACSE first, extracts user information where needed, validates association results, decrypts protected COSEM payloads, and reconstructs the COSEM PDU.

```mermaid
flowchart TD
    EncodeStart(["Encode Request"]) --> EncryptCheck{"Encryption Enabled?"}
    EncryptCheck -->|Yes| Encrypt["Encrypt COSEM Payload<br/>Update Tag"]
    EncryptCheck -->|No| SkipEnc["Skip Encryption"]
    Encrypt --> AcseWrap["Wrap ACSE Header"]
    SkipEnc --> AcseWrap
    AcseWrap --> SendBytes["Send via SessionLayer"]
    SendBytes --> DecodeStart(["Decode Response"])
    DecodeStart --> ParseAcse["Parse ACSE Envelope"]
    ParseAcse --> ValidateAssoc["Validate AARE Result"]
    ValidateAssoc --> DecryptCheck{"Protected COSEM?"}
    DecryptCheck -->|Yes| Decrypt["Decrypt COSEM Payload"]
    DecryptCheck -->|No| UsePlain["Use Plaintext COSEM"]
    Decrypt --> Reconstruct["Reconstruct COSEMpdu"]
    UsePlain --> Reconstruct
    Reconstruct --> ReturnResult["Return COSEM Response"]
```

**Diagram sources**
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)

### Extended COSEM PDU Types
The COSEM PDU model has been extended with six new Green Book Edition 10 service types, formally recognized in the ASN.1 schema and generated codecs:

#### New Service Type Enumerations
The `COSEMpdu.Choices` enum now includes:

- **DATA_NOTIFICATION** (tag 15): Asynchronous data notification service
- **GENERAL_GLO_CIPHERING** (tag 219): General global ciphering service  
- **GENERAL_DED_CIPHERING** (tag 220): General dedicated ciphering service
- **GENERAL_CIPHERING** (tag 221): General ciphering service with key management
- **GENERAL_SIGNING** (tag 223): General signing service for message authentication
- **GENERAL_BLOCK_TRANSFER** (tag 224): General block transfer service

#### Detailed PDU Structures

**Data Notification (Tag 15)**
- Purpose: Asynchronous data notifications from server to client
- Structure: Contains long invoke ID/priority, optional date-time, and notification body with optional data value
- Used for: Real-time data updates without explicit request/response

**General Global Ciphering (Tag 219)**
- Purpose: Global ciphering for COSEM APDUs using global keys
- Structure: System title and ciphered content
- Used for: Confidentiality protection with globally shared keys

**General Dedicated Ciphering (Tag 220)**  
- Purpose: Dedicated ciphering for COSEM APDUs using dedicated keys
- Structure: System title and ciphered content
- Used for: Confidentiality protection with peer-specific keys

**General Ciphering (Tag 221)**
- Purpose: Advanced ciphering service with comprehensive key management
- Structure: Transaction ID, originator/recipient system titles, optional date-time and other information, optional key info, and ciphered content
- Key Info Options: Identified key, wrapped key, or agreed key mechanisms
- Used for: Complex cryptographic scenarios requiring flexible key management

**General Signing (Tag 223)**
- Purpose: Message authentication and integrity verification
- Structure: Transaction ID, system titles, optional metadata, content, and signature
- Used for: Ensuring message authenticity and integrity without confidentiality

**General Block Transfer (Tag 224)**
- Purpose: Large data block transfer coordination
- Structure: Block control flags, block number, block number acknowledgment, and block data
- Used for: Efficient transfer of large datasets across network boundaries

### Complete COSEM PDU Tag Reference
The full COSEM PDU type enumeration includes:

**Standard DLMS PDUs:**
- INITIATEREQUEST (1), READREQUEST (5), WRITEREQUEST (6)
- INITIATERESPONSE (8), READRESPONSE (12), WRITERESPONSE (13)
- CONFIRMEDSERVICEERROR (14), UNCONFIRMEDWRITEREQUEST (22), INFORMATIONREPORTREQUEST (24)

**Global Ciphered Variants:**
- GLO_INITIATEREQUEST (33), GLO_READREQUEST (37), GLO_WRITEREQUEST (38)
- GLO_INITIATERESPONSE (40), GLO_READRESPONSE (44), GLO_WRITERESPONSE (45)

**Logical Name Referencing:**
- GET_REQUEST (192), SET_REQUEST (193), EVENT_NOTIFICATION_REQUEST (194), ACTION_REQUEST (195)
- GET_RESPONSE (196), SET_RESPONSE (197), ACTION_RESPONSE (199)

**Global Ciphered LN PDUs:**
- GLO_GET_REQUEST (200), GLO_SET_REQUEST (201), GLO_EVENT_NOTIFICATION_REQUEST (202), GLO_ACTION_REQUEST (203)
- GLO_GET_RESPONSE (204), GLO_SET_RESPONSE (205), GLO_ACTION_RESPONSE (207)

**Dedicated Ciphered LN PDUs:**
- DED_GET_REQUEST (208), DED_SET_REQUEST (209), DED_EVENT_NOTIFICATION_REQUEST (210), DED_ACTIONREQUEST (211)
- DED_GET_RESPONSE (212), DED_SET_RESPONSE (213), DED_ACTION_RESPONSE (215)

**Exception and Extended Services:**
- EXCEPTION_RESPONSE (216)
- DATA_NOTIFICATION (15) - *New*
- GENERAL_GLO_CIPHERING (219) - *New*
- GENERAL_DED_CIPHERING (220) - *New* 
- GENERAL_CIPHERING (221) - *New*
- GENERAL_SIGNING (223) - *New*
- GENERAL_BLOCK_TRANSFER (224) - *New*

Data flow through layers:

- **Application layer**: User calls `get`, `set`, or `action`; `DlmsConnection` builds COSEM requests.
- **Session layer**: `WrapperLayer` adds wrapper headers; `HdlcLayer` builds HDLC frames and segments large messages.
- **Transport layer**: `TcpLayer`, `UdpLayer`, or `Iec21Layer` deliver bytes to the network or serial device.

**Section sources**
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [cosem.asn](file://asn1/cosem/cosem.asn)

## Error Handling and Exception Propagation
Errors propagate upward through well-defined layers:

- **Transport layer**:
  - TCP: Opening already-open connections raises `IOException`; socket errors surface as `IOException`.
  - UDP: Underlying datagram errors become `IOException`.
  - IEC 62056-21: Handshake failures raise `FatalJDlmsException` with specific exception IDs indicating serial compatibility or connection establishment issues.
- **Session layer**:
  - `WrapperLayer` translates EOF and I/O errors into connection interruption callbacks and ensures cleanup.
  - `HdlcLayer` throws `FatalJDlmsException` when attempting to close an already closed connection and propagates HDLC-related errors from the underlying connection.
- **Application layer**:
  - `DlmsConnection` converts failed association results from ACSE into `FatalJDlmsException` with mapped exception IDs and faults.
  - Timeout waits for responses throw `ResponseTimeoutException`.
  - Unexpected COSEM response types throw `FatalJDlmsException` with `ILLEGAL_RESPONSE`.
  - Disconnect failures raise `ResponseTimeoutException` when no release response arrives.

```mermaid
flowchart TD
    TransportErr["Transport Error"] --> SessionErr["Session Error"]
    SessionErr --> AppErr["Application Error"]
    TransportErr --> IOException["IOException"]
    SessionErr --> FatalEx["FatalJDlmsException"]
    SessionErr --> ResponseTimeout["ResponseTimeoutException"]
    AppErr --> FatalEx
    AppErr --> ResponseTimeout
```

**Diagram sources**
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)

**Section sources**
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)

## Performance Considerations by Transport Mechanism
Choosing a transport affects latency, throughput, reliability, and overhead:

- **TCP**:
  - Provides reliable, ordered delivery.
  - Buffered streams reduce per-byte overhead.
  - Suitable for most DLMS clients communicating over IP networks.
  - Socket timeout controls blocking reads.
- **UDP**:
  - Connectionless and lower overhead but unreliable.
  - Implementation segments writes to fit datagram limits and buffers incoming packets.
  - May be appropriate for constrained environments or protocols requiring minimal connection setup.
- **IEC 62056-21 serial**:
  - Designed for direct meter serial interfaces.
  - Includes handshake and baud-rate negotiation, adding setup time.
  - Best suited for local serial connections rather than high-throughput IP scenarios.

Additional performance factors:

- **Maximum PDU size**: Negotiated via DLMS InitiateResponse; larger values allow fewer block transfers for large datasets.
- **Frame counter and replay guard**: Protects against replay attacks at the cost of cryptographic processing.
- **Response queue and timeouts**: Tunable via settings; too short timeouts increase false negatives, too long delays degrade responsiveness.

Configuration hints:

- Use `TcpSettings` to select address, port, and transport protocol for IP-based sessions.
- Use `HdlcSettings` to configure HDLC addressing and maximum information length.

**Section sources**
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)

## Conclusion
jDLMS implements a clean three-layer DLMS architecture:

- **Transport layer** abstracts TCP, UDP, and IEC 62056-21 serial transports.
- **Session layer** provides wrapper framing or HDLC framing and manages listener-based I/O.
- **Application layer** is orchestrated by `DlmsConnection`, which handles association, security negotiation, COSEM request/response flows, and event notifications.

The design keeps responsibilities separate: transport deals with bytes, session deals with framing and connectivity, and application deals with COSEM semantics. Errors are consistently propagated upward, and performance characteristics vary predictably by transport choice.

The recent extension of the COSEM PDU model with six new Green Book Edition 10 service types enhances the protocol's capabilities for modern smart metering applications, providing advanced cryptographic services, asynchronous notifications, and efficient large data transfer mechanisms while maintaining backward compatibility with existing implementations.