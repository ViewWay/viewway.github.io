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

# Data Block Transfer

<cite>
**Referenced Files in This Document**
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [PduHelper.java](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java)
- [GbtHelper.java](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java)
- [GbtWindowReceiver.java](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java)
- [DataBlock_G.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java)
- [General_Block_Transfer.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java)
- [DataBlock_SA.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java)
- [Read_Data_Block_Access.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java)
- [LnDataBlockGetTest.java](file://src/test/java/org/openmuc/jdlms/LnDataBlockGetTest.java)
- [GbtWindowTest.java](file://src/test/java/org/openmuc/jdlms/internal/GbtWindowTest.java)
</cite>

## Update Summary
**Changes Made**
- Added windowed General Block Transfer support through `GbtHelper` and `GbtWindowReceiver`.
- Introduced cumulative window-boundary acknowledgments, duplicate re-ACK handling, gap discard, and retransmit ACK logic.
- Updated block control byte encoding to include window size on bits 7–5 (Green Book Ed.10, 7.4.4.3).
- Added new section covering windowed GBT operations and their behavior.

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
This document explains the data block transfer functionality used by this DLMS stack to handle large COSEM objects and method parameters that cannot fit into a single APDU. It focuses on:

- General Block Transfer (GET-based, often called G-block transfer) for reading large attributes.
- Short-name reference block transfer for reading and writing through Read/Write services.
- P-block transfer for large ACTION method parameters.
- Automatic block segmentation, numbering, acknowledgment handling, and error recovery.
- Configuration aspects such as maximum PDU size, timeout behavior, and transfer modes.
- Practical usage patterns for event logs, historical archives, and configuration files.
- Progress monitoring and cancellation considerations.
- Performance and memory management guidance.

The implementation is layered: generated ASN.1 AXDR types model COSEM messages; `DlmsLnConnection` implements logical name referencing block transfer; `DlmsSnConnection` implements short-name referencing block transfer; and `PduHelper` supports invoke ID extraction across response variants. **Updated** The stack now also supports windowed General Block Transfer with cumulative acknowledgments, where the block-control byte encodes a sender window size of 1 to 8 on bits 7–5.

## Project Structure
The relevant code paths are:

- Logical name connection and block transfer logic: `org.openmuc.jdlms.DlmsLnConnection`.
- Short name connection and block transfer logic: `org.openmuc.jdlms.DlmsSnConnection`.
- Invoke ID helper for responses: `org.openmuc.jdlms.internal.PduHelper`.
- Windowed GBT helpers: `org.openmuc.jdlms.internal.GbtHelper` and `org.openmuc.jdlms.internal.GbtWindowReceiver`.
- Generated COSEM ASN.1 models:
  - `DataBlock_G` for GET block results.
  - `General_Block_Transfer` for generic block framing.
  - `DataBlock_SA` for short-name set/action blocks.
  - `Read_Data_Block_Access` for short-name read blocks.
- Unit tests demonstrating GET block transfer flow and windowed GBT behavior: `LnDataBlockGetTest` and `GbtWindowTest`.

```mermaid
graph TB
    Client["Client Application"] --> LNC["DlmsLnConnection<br/>Logical Name Block Transfer"]
    Client --> SNC["DlmsSnConnection<br/>Short Name Block Transfer"]
    LNC --> ASN1G["DataBlock_G<br/>GET block model"]
    LNC --> ASN1SA["DataBlock_SA<br/>SET/ACTION block model"]
    LNC --> ASN1GBT["General_Block_Transfer<br/>Generic block model"]
    LNC --> GHT["GbtHelper<br/>Windowed control byte"]
    LNC --> GWR["GbtWindowReceiver<br/>Cumulative ACKs"]
    SNC --> ASN1RDBA["Read_Data_Block_Access<br/>Read block model"]
    LNC --> Helper["PduHelper<br/>Invoke ID extraction"]
    SNC --> Helper
```

**Diagram sources**
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [DataBlock_G.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java)
- [General_Block_Transfer.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java)
- [DataBlock_SA.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java)
- [Read_Data_Block_Access.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java)
- [PduHelper.java](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java)
- [GbtHelper.java](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java)
- [GbtWindowReceiver.java](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java)

**Section sources**
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [PduHelper.java](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java)
- [DataBlock_G.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java)
- [General_Block_Transfer.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java)
- [DataBlock_SA.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java)
- [Read_Data_Block_Access.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java)
- [GbtHelper.java](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java)
- [GbtWindowReceiver.java](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java)

## Core Components
- `DlmsLnConnection`: Implements GET, SET, and ACTION operations with automatic block transfer when the encoded request or response exceeds the negotiated maximum APDU size. It handles:
  - GET responses containing a data block using `DataBlock_G`.
  - SET requests segmented into first and continuation data blocks using `DataBlock_SA`.
  - ACTION method parameters segmented into first and continuation p-blocks using `DataBlock_SA`.
- `DlmsSnConnection`: Implements Read/Write and parameterized action flows with short-name referencing. For large reads, it consumes `DATA_BLOCK_RESULT` responses and requests subsequent blocks by block number.
- `PduHelper`: Extracts the invoke ID from various COSEM response PDUs, which is important for keeping block transfer transactions consistent.
- `GbtHelper`: Encodes and decodes the General Block Transfer control byte according to Green Book Edition 10, section 7.4.4.3. Bit 8 marks the last block, bits 7–5 encode a sender window size minus one (covering sizes 1 to 8), and bits 4–1 carry the sequence number counting from 1 to 15 with wraparound. A cleared window field means a window size of one, preserving legacy per-block acknowledgment semantics.
- `GbtWindowReceiver`: Receives windowed GBT streams with window size greater than one. It buffers incoming blocks in order, sends one cumulative block-ack per window boundary carrying the highest in-order block number, re-acks duplicates without advancing state, discards out-of-order gaps, and triggers retransmission by acknowledging only the last in-order block. It returns the complete reassembled stream when the last block arrives in order.
- ASN.1 models:
  - `DataBlock_G`: Carries a `last_block` flag, a `block_number`, and either raw data or an access result.
  - `General_Block_Transfer`: Generic block structure with control bits, sequence numbers, and block data.
  - `DataBlock_SA`: Used for SET and ACTION blocks with `last_block`, `block_number`, and `raw_data`.
  - `Read_Data_Block_Access`: Used by short-name reads with `last_block`, `block_number`, and `raw_data`.

**Section sources**
- [DlmsLnConnection.java:200-450](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L200-L450)
- [DlmsLnConnection.java:450-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L719)
- [DlmsSnConnection.java:170-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L170-L430)
- [PduHelper.java:1-119](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java#L1-L119)
- [GbtHelper.java:1-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L124)
- [GbtWindowReceiver.java:1-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L1-L111)
- [DataBlock_G.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [DataBlock_SA.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java#L1-L109)
- [Read_Data_Block_Access.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java#L1-L109)

## Architecture Overview
The block transfer architecture follows IEC 62056-53 principles and Green Book Edition 10 general block transfer semantics:

- If a response contains more data than fits in one APDU, the server returns a block indicator. The client then iterates until the last block is received.
- For GET, the stack uses the G-block mechanism via `GET_Response_With_Datablock` and `DataBlock_G`.
- For SET and ACTION, the stack segments request payloads into first and continuation blocks using `DataBlock_SA`.
- For short-name referencing, the stack uses `DATA_BLOCK_RESULT` with `Read_Data_Block_Access` for reads and similar structures for writes/actions.
- **Updated** For windowed GBT, the block-control byte carries a sender window size of 1 to 8. The receiver acknowledges at window boundaries rather than after every block, improving throughput while still supporting duplicate re-ACK and gap-triggered retransmission.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Ln as "DlmsLnConnection"
    participant Transport as "SessionLayer"
    participant Device as "Remote Meter"

    App->>Ln: get(attribute)
    Ln->>Transport: send(GET_Request_Normal)
    Transport-->>Device: APDU
    Device-->>Transport: GET_Response_With_Datablock
    Transport-->>Ln: Response with first data block
    Ln->>Ln: Append raw_data to buffer
    alt last_block not set
        Ln->>Transport: send(GET_Request_Next)
        Transport-->>Device: APDU
        Device-->>Transport: GET_Response_With_Datablock
        Transport-->>Ln: Next block
        Ln->>Ln: Append raw_data to buffer
    end
    Ln-->>App: Decoded DataObject
```

**Diagram sources**
- [DlmsLnConnection.java:200-450](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L200-L450)
- [DataBlock_G.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java#L1-L200)

**Section sources**
- [DlmsLnConnection.java:200-450](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L200-L450)

## Detailed Component Analysis

### GET-Based General Block Transfer (G-Blocks)
The logical name connection automatically detects when a GET response contains a data block instead of normal data. It then:

- Preserves the original invoke ID and priority.
- Iteratively sends `GET_Request_Next` with the previous block number until `last_block` is true.
- Accumulates all `raw_data` chunks into a byte stream.
- Decodes the accumulated stream as either a single `Data` object or a list of `Get_Data_Result` depending on the original request scope.
- Handles timeouts during block transfer by sending a final request with the current block number to signal abort semantics, then rethrows the timeout.

```mermaid
flowchart TD
    Start(["Start GET"]) --> CheckResponse["Check GET response type"]
    CheckResponse -->|Normal| DecodeSingle["Decode single DataObject"]
    CheckResponse -->|List| DecodeList["Decode list of Get_Data_Result"]
    CheckResponse -->|DataBlock| InitBuffer["Initialize output buffer"]
    InitBuffer --> Append["Append block raw_data"]
    Append --> LastCheck{"Is last_block true?"}
    LastCheck -->|Yes| DecodeAccumulated["Decode accumulated bytes"]
    LastCheck -->|No| SendNext["Send GET_Request_Next with block_number"]
    SendNext --> ReceiveNext["Receive next block"]
    ReceiveNext --> Append
    DecodeAccumulated --> End(["Return decoded result"])
    DecodeSingle --> End
    DecodeList --> End
```

**Diagram sources**
- [DlmsLnConnection.java:200-450](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L200-L450)
- [DataBlock_G.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java#L1-L200)

Key behaviors:
- Block numbering starts at 1 and increments per block.
- The last block is indicated by `last_block`.
- The response choice includes either raw data or an access result.
- Timeout handling triggers an explicit abort sequence per protocol semantics.

**Section sources**
- [DlmsLnConnection.java:200-450](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L200-L450)
- [DataBlock_G.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java#L1-L200)
- [LnDataBlockGetTest.java:1-140](file://src/test/java/org/openmuc/jdlms/LnDataBlockGetTest.java#L1-L140)

### SET Request Segmentation Using Data Blocks
When a SET request value is too large for one APDU, the logical name connection segments the value:

- Encodes the full value once to compute its length.
- Computes chunk size as `maxSendPduSize() - blockOverhead`, where the overhead accounts for COSEM framing fields.
- Sends the first block using `Set_Request_With_First_Datablock`, including attribute descriptor and access selection.
- Sends continuation blocks using `Set_Request_With_Datablock`, carrying only the block payload.
- Expects `SET_RESPONSE_DATABLOCK` acknowledgments after each non-last block.
- Returns the final response after the last block.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Ln as "DlmsLnConnection"
    participant Transport as "SessionLayer"
    participant Device as "Remote Meter"

    App->>Ln: set(attribute, largeValue)
    Ln->>Ln: Encode value and compute chunk size
    Ln->>Transport: Send first data block with attribute descriptor
    Transport-->>Device: APDU
    Device-->>Transport: SET_RESPONSE_DATABLOCK
    loop Continuation blocks
        Ln->>Transport: Send continuation data block
        Transport-->>Device: APDU
        Device-->>Transport: SET_RESPONSE_DATABLOCK
    end
    Device-->>Transport: Final SET response
    Transport-->>Ln: Final response
    Ln-->>App: AccessResultCode(s)
```

**Diagram sources**
- [DlmsLnConnection.java:450-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L719)
- [DataBlock_SA.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java#L1-L109)

Important details:
- The first block carries attribute metadata and access selection.
- Continuation blocks carry only the data segment.
- A missing expected acknowledgment raises an exception indicating the server did not acknowledge the data block transfer.
- If the maximum PDU size is too small to support block transfer, an exception is raised.

**Section sources**
- [DlmsLnConnection.java:450-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L719)
- [DataBlock_SA.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java#L1-L109)

### ACTION Method Parameter Segmentation Using P-Blocks
For large ACTION parameters, the logical name connection segments method invocation parameters:

- Encodes the full parameter once.
- Splits it into chunks based on `maxSendPduSize()` minus overhead.
- Sends the first p-block using `Action_Request_With_First_Pblock`, including the method descriptor.
- Sends continuation p-blocks using `Action_Request_With_Pblock`.
- Expects `ACTION_RESPONSE_WITH_PBLOCK` acknowledgments after each non-last block.
- After completion, decodes the returned data stream into method results.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Ln as "DlmsLnConnection"
    participant Transport as "SessionLayer"
    participant Device as "Remote Meter"

    App->>Ln: action(method, largeParams)
    Ln->>Ln: Encode parameters and compute chunk size
    Ln->>Transport: Send first p-block with method descriptor
    Transport-->>Device: APDU
    Device-->>Transport: ACTION_RESPONSE_WITH_PBLOCK
    loop Continuation p-blocks
        Ln->>Transport: Send continuation p-block
        Transport-->>Device: APDU
        Device-->>Transport: ACTION_RESPONSE_WITH_PBLOCK
    end
    Device-->>Transport: Final ACTION response
    Transport-->>Ln: Final response
    Ln->>Ln: Decode return parameters
    Ln-->>App: MethodResult(s)
```

**Diagram sources**
- [DlmsLnConnection.java:450-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L719)
- [DataBlock_SA.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java#L1-L109)

Notes:
- Null large method parameters are rejected explicitly.
- Multiple-parameter ACTION calls exceeding PDU size are not supported; the stack throws an exception.

**Section sources**
- [DlmsLnConnection.java:450-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L719)

### Short-Name Reference Block Transfer for Reads
The short-name connection uses `ReadRequest` and `ReadResponse` with `DATA_BLOCK_RESULT`. When the meter returns a block:

- The stack accumulates `raw_data` from each block.
- If `last_block` is false, it requests the next block using `Block_Number_Access` with the previous block number.
- Once the last block arrives, it reconstructs the full message and decodes it into a `ReadResponse`.

```mermaid
flowchart TD
    StartSN(["Start SN Read"]) --> SendRead["Send ReadRequest"]
    SendRead --> CheckChoice{"Response choice == DATA_BLOCK_RESULT?"}
    CheckChoice -->|No| ReturnImmediate["Return immediate result"]
    CheckChoice -->|Yes| Accumulate["Accumulate raw_data"]
    Accumulate --> LastBlock{"Is last_block true?"}
    LastBlock -->|Yes| Reassemble["Reassemble full ReadResponse"]
    LastBlock -->|No| RequestNext["Request next block by block_number"]
    RequestNext --> SendRead
    Reassemble --> EndSN(["Return decoded data"])
```

**Diagram sources**
- [DlmsSnConnection.java:170-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L170-L430)
- [Read_Data_Block_Access.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java#L1-L109)

**Section sources**
- [DlmsSnConnection.java:170-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L170-L430)
- [Read_Data_Block_Access.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java#L1-L109)

### Windowed General Block Transfer Control Byte and Receiver

#### Block-Control Byte Encoding
`GbtHelper` defines the block-control byte layout for Green Book Edition 10, section 7.4.4.3:

- Bit 8 indicates whether the block is the last block of the stream.
- Bits 7–5 encode the sender window size minus one, covering window sizes 1 through 8.
- Bits 4–1 carry the sequence number, counting from 1 to 15 with wraparound.
- A cleared window field (bits 7–5 equal to zero) represents a window size of one, preserving legacy behavior where every block is acknowledged individually.
- `MIN_WINDOW_SIZE` is 1 and `MAX_WINDOW_SIZE` is 8.
- `blockControl(lastBlock, sequenceNumber)` produces the legacy window-one control byte.
- `blockControl(lastBlock, sequenceNumber, windowSize)` produces the windowed control byte.
- `windowSize(control)` extracts the sender window size from bits 7–5.
- `sequenceNumber(control)` extracts the sequence number from bits 4–1.
- `nextSequence(sequenceNumber)` wraps 15 back to 1.
- `sequenceForBlockNumber(blockNumber)` maps a 1-based block number to the corresponding 1–15 sequence number.

Invalid sequence numbers outside 1–15 or invalid window sizes outside 1–8 cause an `IllegalArgumentException`.

#### Windowed Receiver Behavior
`GbtWindowReceiver` processes a windowed GBT stream sent with a window size greater than one. It maintains:

- An internal byte buffer for in-order block data.
- The next expected in-order block number, starting at 1.
- A counter for blocks buffered since the most recent window acknowledgement.

Processing rules:

- If the incoming block number is less than the next expected number, it is a duplicate: the receiver sends a cumulative re-ACK for the last in-order block but does not advance state.
- If the incoming block number is greater than the next expected number, a gap occurred: the receiver sends a retransmission ack for the last in-order block, resets the window counter, and discards the out-of-order block.
- If the incoming block number equals the next expected number, the block is accepted: it is appended to the buffer, the next expected number is incremented, and the window counter is incremented.
- If the control byte marks the last block, the receiver returns the complete reassembled byte array.
- Otherwise, if the number of buffered blocks since the last window ack equals the window size, the receiver sends one cumulative block-ack carrying the current block number and resets the counter.

The receiver’s public interface exposes `processBlock(General_Block_Transfer, AckSender)` and `nextBlockNumber()`. `AckSender.sendAck(lastInOrderBlockNumber, incomingControl)` allows the transport layer to transmit window acknowledgements.

```mermaid
flowchart TD
    StartW(["Process windowed GBT block"]) --> ReadFields["Read control byte and block number"]
    ReadFields --> Duplicate{"blockNumber < nextExpected?"}
    Duplicate -->|Yes| ReAckDup["Re-ack last in-order block"]
    ReAckDup --> ReturnNull1["Return null"]
    Duplicate -->|No| Gap{"blockNumber > nextExpected?"}
    Gap -->|Yes| ReAckGap["Ack last in-order block to trigger retransmit"]
    ReAckGap --> ResetCounter["Reset blocksSinceAck"]
    ResetCounter --> ReturnNull2["Return null"]
    Gap -->|No| Accept["Append data to buffer"]
    Accept --> Advance["Increment nextBlockNumber and blocksSinceAck"]
    Advance --> LastBlock{"isLastBlock?"}
    LastBlock -->|Yes| Complete["Return reassembled stream"]
    LastBlock -->|No| WindowBoundary{"blocksSinceAck >= windowSize?"}
    WindowBoundary -->|Yes| WindowAck["Send cumulative window ACK"]
    WindowAck --> ResetCounter2["Reset blocksSinceAck"]
    ResetCounter2 --> ReturnNull3["Return null"]
    WindowBoundary -->|No| ReturnNull4["Return null"]
```

**Diagram sources**
- [GbtWindowReceiver.java:1-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L1-L111)
- [GbtHelper.java:1-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L124)

Behavioral characteristics validated by `GbtWindowTest`:

- Window 1 preserves the legacy control byte layout.
- Window sizes 2 through 8 are correctly encoded and decoded.
- Invalid sequence numbers and window sizes are rejected.
- With window size 4, blocks 1 through 3 are buffered without acknowledgement; block 4 closes the window and receives one cumulative ACK.
- A duplicate block triggers a cumulative re-ACK without changing the next expected block number.
- A gap causes the receiver to ACK only the last in-order block, allowing the sender to resume from the missing block.
- The last block completes the stream even when it falls inside a window, without emitting another window ACK.

**Section sources**
- [GbtHelper.java:1-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L124)
- [GbtWindowReceiver.java:1-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L1-L111)
- [GbtWindowTest.java:1-166](file://src/test/java/org/openmuc/jdlms/internal/GbtWindowTest.java#L1-L166)

### Invoke ID Handling Across Responses
The `PduHelper` class provides static methods to extract the invoke ID from different response choices for GET, SET, and ACTION. This ensures consistency when continuing block transfers, especially for GET block responses where the same invoke ID must be reused.

```mermaid
classDiagram
    class PduHelper {
        +INVALID_INVOKE_ID : int
        +invokeIdFrom(COSEMpdu) int
        +invokeIdFrom(Invoke_Id_And_Priority) int
    }

    class COSEMpdu {
        +getChoiceIndex() int
    }

    class GET_Response {
        +getChoiceIndex() int
    }

    class SET_Response {
        +getChoiceIndex() int
    }

    class ACTION_Response {
        +getChoiceIndex() int
    }

    class Invoke_Id_And_Priority {
        +getValue() int[]
    }

    PduHelper --> COSEMpdu : "reads"
    PduHelper --> GET_Response : "reads"
    PduHelper --> SET_Response : "reads"
    PduHelper --> ACTION_Response : "reads"
    PduHelper --> Invoke_Id_And_Priority : "extracts"
```

**Diagram sources**
- [PduHelper.java:1-119](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java#L1-L119)

**Section sources**
- [PduHelper.java:1-119](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java#L1-L119)

## Dependency Analysis
The block transfer components have clear responsibilities:

- `DlmsLnConnection` depends on:
  - COSEM ASN.1 request/response types for GET, SET, and ACTION.
  - `DataBlock_G`, `DataBlock_SA`, and related block types.
  - `PduHelper` for invoke ID extraction.
  - Session layer transport abstraction for sending and receiving PDUs.
- `DlmsSnConnection` depends on:
  - COSEM ASN.1 Read/Write types.
  - `Read_Data_Block_Access` for block reads.
  - Short-name mapping utilities for object resolution.
- `GbtHelper` and `GbtWindowReceiver` depend on:
  - `General_Block_Transfer` for windowed GBT frame interpretation.
  - `ByteArrayOutputStream` for buffering in-order block data.
- Generated ASN.1 models are pure data carriers and do not introduce runtime dependencies beyond encoding/decoding streams.

```mermaid
graph LR
    DlmsLn["DlmsLnConnection"] --> Dg["DataBlock_G"]
    DlmsLn --> Dsa["DataBlock_SA"]
    DlmsLn --> Gbt["General_Block_Transfer"]
    DlmsLn --> Helper["PduHelper"]
    DlmsLn --> Ght["GbtHelper"]
    DlmsLn --> Gwr["GbtWindowReceiver"]
    DlmsSn["DlmsSnConnection"] --> Rdba["Read_Data_Block_Access"]
    Gwr --> Ght
```

**Diagram sources**
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [DataBlock_G.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java)
- [DataBlock_SA.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java)
- [General_Block_Transfer.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java)
- [Read_Data_Block_Access.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java)
- [PduHelper.java](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java)
- [GbtHelper.java](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java)
- [GbtWindowReceiver.java](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java)

**Section sources**
- [DlmsLnConnection.java:200-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L200-L719)
- [DlmsSnConnection.java:170-670](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L170-L670)
- [GbtHelper.java:1-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L124)
- [GbtWindowReceiver.java:1-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L1-L111)

## Performance Considerations
- Chunk size calculation subtracts a fixed overhead from `maxSendPduSize()` before splitting data. This avoids creating oversized APDUs but can reduce throughput if the overhead estimate is inaccurate. Tune the effective chunk size by adjusting the underlying maximum PDU size.
- All block data is accumulated in memory buffers (`ByteArrayOutputStream`) before decoding. For very large objects, this increases peak memory usage.
- Timeouts during block transfer cause an explicit abort request to be sent before rethrowing the exception. This is protocol-compliant but may add latency.
- Action and SET block transfers require server acknowledgment for every non-last block. Network round-trips dominate performance for large transfers.
- Short-name reads accumulate data until the last block, then reassemble and decode the full message. This simplifies application logic but delays decoding until completion.
- **Updated** Windowed GBT improves throughput by reducing acknowledgments to one per window boundary rather than one per block. Larger windows reduce round trips but increase the amount of data buffered before acknowledgment. Window sizes 1 through 8 are supported; a window size of 1 preserves the legacy per-block acknowledgment path.
- Duplicate and out-of-order blocks are handled efficiently by the window receiver: duplicates trigger cumulative re-ACKs without buffering, and gaps trigger targeted retransmission ACKs so the sender resumes from the correct position.

Recommendations:
- Prefer larger but safe chunk sizes within device constraints to reduce round trips.
- Use windowed GBT when the remote device and network conditions benefit from reduced acknowledgment traffic.
- Avoid transferring extremely large objects over slow links without progress feedback.
- Monitor memory usage for long-running transfers and consider streaming applications that can consume partial results when possible.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and their indicators:

- GET request too large:
  - Symptom: Exception indicating the GET request PDU exceeds the maximum send PDU size.
  - Cause: Multi-reference GET requests cannot be fragmented; the stack falls back to individual GET calls or throws when a single request is too large.
  - Resolution: Split work into multiple smaller GET calls or ensure the requested attribute fits in one APDU.

- Missing data block acknowledgment:
  - Symptom: Exception stating the server did not acknowledge the data block transfer.
  - Cause: Server returned an unexpected response type during SET or ACTION block transfer.
  - Resolution: Verify device conformance and check whether the device supports block transfer for the targeted operation.

- Maximum PDU size too small:
  - Symptom: Exception stating the maximum PDU size is too small for block transfer.
  - Cause: Negotiated or configured maximum PDU size leaves insufficient room for block framing overhead.
  - Resolution: Increase the maximum PDU size or disable security mechanisms that inflate APDU size.

- Null large method parameters:
  - Symptom: Exception indicating large method parameters must not be null.
  - Cause: ACTION call with a null parameter marked as large.
  - Resolution: Provide valid method parameters or avoid triggering block transfer for null values.

- Invoke ID mismatch:
  - Symptom: Protocol errors or unexpected behavior during block continuation.
  - Cause: Incorrect reuse of invoke IDs across block requests.
  - Resolution: Use the invoke ID from the initial response; rely on `PduHelper` when extracting it manually.

- **Updated** Invalid GBT control byte arguments:
  - Symptom: `IllegalArgumentException` when constructing or interpreting windowed GBT frames.
  - Cause: Sequence number outside 1–15 or window size outside 1–8.
  - Resolution: Ensure sequence numbers wrap between 1 and 15, and use window sizes between 1 and 8.

- **Updated** Windowed GBT appears stalled or late:
  - Symptom: No acknowledgments until the window boundary, or delayed completion when the last block arrives mid-window.
  - Cause: This is expected behavior for window size greater than one; the receiver acknowledges at window boundaries and completes immediately when the last block arrives.
  - Resolution: Account for window-sized buffering in progress monitoring and timeout calculations.

**Section sources**
- [DlmsLnConnection.java:200-450](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L200-L450)
- [DlmsLnConnection.java:450-719](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L719)
- [PduHelper.java:1-119](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java#L1-L119)
- [GbtHelper.java:1-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L124)
- [GbtWindowReceiver.java:1-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L1-L111)
- [GbtWindowTest.java:1-166](file://src/test/java/org/openmuc/jdlms/internal/GbtWindowTest.java#L1-L166)

## Conclusion
This DLMS stack implements robust data block transfer mechanisms aligned with IEC 62056-53 and Green Book Edition 10:

- GET operations use G-block transfer to retrieve large attributes transparently.
- SET and ACTION operations segment large payloads into first and continuation blocks with explicit acknowledgments.
- Short-name referencing uses block results for large reads and integrates with parameterized actions.
- Windowed General Block Transfer adds cumulative window-boundary acknowledgments, duplicate re-ACK handling, gap discard, and retransmit ACK logic, with block-control bytes encoding window sizes 1 through 8 on bits 7–5.
- Configuration centers around maximum PDU size, timeout handling, negotiated conformance features, and window size selection.
- Applications should account for memory consumption, network round trips, potential cancellation points during long transfers, and the buffering behavior introduced by windowed GBT.

By understanding these mechanisms, developers can design reliable workflows for reading event logs, historical archives, and configuration files from meters while optimizing performance and managing resource usage.

[No sources needed since this section summarizes without analyzing specific files]