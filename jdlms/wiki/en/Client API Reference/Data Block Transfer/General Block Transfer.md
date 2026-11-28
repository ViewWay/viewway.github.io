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

# General Block Transfer

<cite>
**Referenced Files in This Document**
- [GbtHelper.java](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java)
- [AssociationMessenger.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [General_Block_Transfer.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java)
- [DataBlock_G.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java)
- [Write_Data_Block_Access.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java)
- [WriteRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java)
- [NewApduGoldenBytesTest.java](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java)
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
This document explains the Green Book Edition 10 general block transfer (GBT) feature for oversized DLMS PDUs. The implementation streams an encoded APDU as GBT blocks with a window size of one: every block is acknowledged before the next one is sent. It covers both client and server encode/decode paths, the new `GbtHelper` utility, and SN write-data-block-access support on the server side.

The key design goals are:
- Transparent fragmentation of oversized APDUs into GBT blocks on the server side.
- Clear transport framing for GBT wrappers while carrying already ciphered payloads inside block data.
- Reliable reassembly of SN write requests using `write-data-block-access`.
- Strict sequence-number handling from 1 to 15 with wraparound.

## Project Structure
The relevant code is spread across three layers:

- ASN.1-generated COSEM PDU models: `COSEMpdu`, `General_Block_Transfer`, `DataBlock_G`, and `Write_Data_Block_Access`.
- Association-layer messaging: `AssociationMessenger`, which detects oversized APDUs and emits GBT blocks.
- Server-side service processing: `WriteRequestProcessor`, which handles SN write-data-block-access reassembly.

```mermaid
graph TB
    subgraph "ASN.1 COSEM Models"
        COSEM["COSEMpdu"]
        GBT["General_Block_Transfer"]
        DBG["DataBlock_G"]
        WDBA["Write_Data_Block_Access"]
    end

    subgraph "Server Association Layer"
        AM["AssociationMessenger"]
        WRP["WriteRequestProcessor"]
    end

    subgraph "Utility"
        GHT["GbtHelper"]
    end

    AM --> COSEM
    AM --> GBT
    AM --> GHT
    WRP --> WDBA
    WRP --> COSEM
    COSEM --> GBT
    COSEM --> DBG
```

**Diagram sources**
- [AssociationMessenger.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L1-L200)
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [DataBlock_G.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java#L1-L200)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)
- [WriteRequestProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L1-L200)
- [GbtHelper.java:1-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L70)

**Section sources**
- [AssociationMessenger.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L1-L200)
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [DataBlock_G.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java#L1-L200)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)
- [WriteRequestProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L1-L200)
- [GbtHelper.java:1-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L70)

## Core Components
- `GbtHelper`: Encodes and decodes the GBT control byte. It enforces sequence numbers 1–15, wraps to 1 after 15, exposes last-block detection, and computes the next sequence number.
- `AssociationMessenger`: Centralizes encoding, oversized-PDU detection, GBT streaming, and secure/unsecure APDU decoding.
- `COSEMpdu` and generated ASN.1 types: Provide the wire-format model for general block transfer and related COSEM structures.
- `WriteRequestProcessor`: Handles SN write-data-block-access by acknowledging intermediate blocks and reassembling the inner write request.

Key responsibilities:
| Component | Responsibility |
|---|---|
| `GbtHelper` | Control-byte construction, last-block detection, sequence-number arithmetic |
| `AssociationMessenger` | Detect oversized APDUs, stream them as GBT blocks, decode incoming APDUs including GBT wrappers |
| `COSEMpdu` | COSEM PDU choice container, includes tag 224 for general block transfer |
| `General_Block_Transfer` | ASN.1 model for GBT fields: block control, block number, block number acknowledgment, block data |
| `DataBlock_G` | ASN.1 model used elsewhere for generic data blocks; not directly used by the current GBT streaming path |
| `Write_Data_Block_Access` | ASN.1 model for SN write-data-block-access control fields |
| `WriteRequestProcessor` | Reassemble SN write-data-block-access frames and delegate the reconstructed write request to normal processing |

**Section sources**
- [GbtHelper.java:1-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L70)
- [AssociationMessenger.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L1-L200)
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [DataBlock_G.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java#L1-L200)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)
- [WriteRequestProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L1-L200)

## Architecture Overview
The GBT feature operates around two main flows: outgoing oversized APDUs streamed as GBT blocks, and incoming SN write-data-block-access requests reassembled on the server.

```mermaid
sequenceDiagram
    participant App as "Application Code"
    participant AM as "AssociationMessenger"
    participant SL as "SessionLayer"
    participant Net as "Network Transport"

    App->>AM: encodeAndSend(APDU)
    AM->>AM: encode()
    AM->>AM: apduTooLarge()
    alt Oversized
        AM->>AM: sendAsGbtBlocks(encodedAPDU)
        loop Blocks until last
            AM->>AM: construct General_Block_Transfer
            AM->>AM: plainEncode()
            AM->>SL: send(clear GBT wrapper)
            SL->>Net: transmit
        end
    else Fits
        AM->>SL: send(encrypted or clear APDU)
        SL->>Net: transmit
    end
```

**Diagram sources**
- [AssociationMessenger.java:40-120](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L40-L120)
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [GbtHelper.java:30-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L30-L70)

Incoming read/write flows involving GBT wrappers are handled by `AssociationMessenger.readNextApdu`, which recognizes GBT tag bytes and decodes them without applying the connection’s security suite because the GBT wrapper itself travels in the clear while its block data carries the already-ciphered payload.

```mermaid
flowchart TD
    Start(["Read next message"]) --> Read["sessionLayer.readNextMessage()"]
    Read --> CheckTag{"First byte is GBT tag?"}
    CheckTag -->|Yes| DecodeClear["Decode as clear APDU"]
    CheckTag -->|No| DecodeNormal["Decode through normal APDU decoder"]
    DecodeClear --> ReturnClear["Return decoded APDU"]
    DecodeNormal --> SecurityCheck{"Encryption enabled?"}
    SecurityCheck -->|No| ReturnDecoded["Return decoded APDU"]
    SecurityCheck -->|Yes| ApplySecurity["Apply security suite decoding"]
    ApplySecurity --> ReturnSecure["Return decoded APDU"]
```

**Diagram sources**
- [AssociationMessenger.java:122-170](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L122-L170)

**Section sources**
- [AssociationMessenger.java:40-170](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L40-L170)

## Detailed Component Analysis

### GbtHelper
`GbtHelper` implements the Green Book Ed.10 GBT control byte semantics:
- Bit 8 marks the last block.
- Bits 7–5 carry stream-control/window information.
- Bits 4–1 carry the sequence number from 1 to 15.
- A cleared window field means window size one.

Public behavior:
- `blockControl(lastBlock, sequenceNumber)` builds the control byte and validates sequence range.
- `isLastBlock(control)` checks the high bit.
- `sequenceNumber(control)` extracts bits 1–4.
- `nextSequence(sequenceNumber)` wraps 15 back to 1.

Complexity:
- All operations are constant-time bitwise manipulations.
- Space complexity is O(1).

Error handling:
- Invalid sequence numbers outside 1–15 throw an `IllegalArgumentException`.

Optimization opportunities:
- The helper is already minimal and efficient. Future extensions could expose window-size parsing if larger windows are needed, but the current implementation deliberately uses window size one.

**Section sources**
- [GbtHelper.java:1-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L70)

### AssociationMessenger
`AssociationMessenger` is the central coordinator for outgoing and incoming APDU handling. Its GBT-related responsibilities include:

Outgoing flow:
1. `encodeAndSend` encodes an APDU.
2. If `apduTooLarge` returns true, it calls `sendAsGbtBlocks`.
3. `sendAsGbtBlocks` calculates a chunk size based on maximum message length minus a fixed overhead.
4. It constructs `General_Block_Transfer` objects with:
   - `block_control` from `GbtHelper.blockControl`.
   - Monotonically increasing `block_number`.
   - Zeroed `block_number_ack`.
   - `block_data` containing a slice of the original encoded APDU.
5. Each block is wrapped in a `COSEMpdu` and sent using `plainEncode`, keeping the GBT wrapper in the clear.
6. Sequence numbers advance via `GbtHelper.nextSequence`.

Incoming flow:
1. `readNextApdu` reads raw bytes from the session layer.
2. If the first byte indicates a GBT tag, it decodes as clear.
3. Otherwise, it applies the connection’s security suite when encryption is enabled.

Important design notes:
- The internal buffer size is large enough to hold encoded messages plus potential fragmentation.
- GBT blocks are sent without the connection’s security suite because the block data already contains the ciphered payload.
- The method comment states that acknowledgements from the client are consumed and ignored by the association’s read loop, so calling this from any thread does not race with incoming-message reading.

```mermaid
classDiagram
    class AssociationMessenger {
        +encodeAndSend(apdu)
        +send(data)
        +readNextApdu()
        +encode(apdu)
        +getMaxMessageLength()
        +apduTooLarge(size)
        +pduSizeOf(pdu)
        -sendAsGbtBlocks(bytes)
        -plainEncode(apdu)
        -systemTitle()
    }

    class GbtHelper {
        +blockControl(lastBlock, sequenceNumber) byte
        +isLastBlock(control) boolean
        +sequenceNumber(control) int
        +nextSequence(sequenceNumber) int
    }

    class COSEMpdu {
        +setgeneral_block_transfer(gbt)
        +getChoiceIndex()
    }

    class General_Block_Transfer {
        +block_control
        +block_number
        +block_number_ack
        +block_data
    }

    AssociationMessenger --> GbtHelper : "uses"
    AssociationMessenger --> COSEMpdu : "wraps"
    COSEMpdu --> General_Block_Transfer : "contains"
```

**Diagram sources**
- [AssociationMessenger.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L1-L200)
- [GbtHelper.java:1-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L70)
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)

**Section sources**
- [AssociationMessenger.java:40-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L40-L200)

### COSEMpdu and Generated ASN.1 Types
`COSEMpdu` is the top-level COSEM PDU container. It includes:
- A `Choices` enum covering many COSEM services, including tag 224 for `GENERAL_BLOCK_TRANSFER`.
- A `general_block_transfer` field of type `General_Block_Transfer`.

`General_Block_Transfer` provides:
- `block_control`: an AXDR bit string.
- `block_number`: unsigned 32-bit block identifier.
- `block_number_ack`: unsigned 32-bit acknowledgment field.
- `block_data`: octet-string payload carrying the sliced APDU.

`DataBlock_G` is another ASN.1 structure representing generic data blocks with a `last_block` flag, `block_number`, and a result choice. It is part of the generated COSEM model but is not directly used by the current GBT streaming path.

`Write_Data_Block_Access` represents SN write-data-block-access controls:
- `last_block`: boolean flag.
- `block_number`: unsigned 16-bit block identifier.

These types provide the wire-format contract for GBT and related block-transfer mechanisms.

**Section sources**
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [DataBlock_G.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_G.java#L1-L200)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)

### SN Write-Data-Block-Access Processing
`WriteRequestProcessor` adds SN write-data-block-access support on the server side. When a `WriteRequest` uses `WRITE_DATA_BLOCK_ACCESS`, it enters `receiveBlockedWrite`:

Processing logic:
1. Initialize a buffer and expected block number 1.
2. Loop over incoming write blocks:
   - Validate the block number matches the expected value.
   - Extract the octet-string payload.
   - If `last_block` is set, stop reading further blocks.
   - Otherwise, acknowledge the received block number and read the next APDU.
3. Validate the reassembled payload starts with the correct COSEM write-request tag.
4. Decode the inner COSEM PDU and process it through the normal write path.

Acknowledgment behavior:
- Intermediate blocks receive a `WriteResponse` carrying the acknowledged block number.
- Errors produce per-item error responses.
- Mismatched block numbers indicate client abort and cause silent termination.

```mermaid
flowchart TD
    Start(["Receive WriteRequest with WRITE_DATA_BLOCK_ACCESS"]) --> Init["Initialize buffer<br/>expectedBlockNumber = 1"]
    Init --> Loop{"More blocks?"}
    Loop -->|Yes| ReadBlock["Read next APDU"]
    ReadBlock --> Validate["Validate block_number == expectedBlockNumber"]
    Validate -->|No| Abort["Abort silently"]
    Validate -->|Yes| Extract["Extract OCTET_STRING payload"]
    Extract --> Last{"last_block?"}
    Last -->|Yes| Assemble["Assemble complete write request"]
    Last -->|No| Ack["Send block number acknowledgment"]
    Ack --> Loop
    Assemble --> Decode["Decode inner COSEMpdu"]
    Decode --> Process["Delegate to normal write processing"]
    Process --> End(["Done"])
    Abort --> End
```

**Diagram sources**
- [WriteRequestProcessor.java:120-220](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L120-L220)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)

**Section sources**
- [WriteRequestProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L1-L200)

## Dependency Analysis
The GBT feature introduces controlled dependencies between components:

- `AssociationMessenger` depends on:
  - `GbtHelper` for control-byte and sequence-number handling.
  - `COSEMpdu` and `General_Block_Transfer` for constructing GBT frames.
  - `ServerConnectionData` and `SessionLayer` for transport access.
  - `SecuritySuite` and `APdu` for secure and unsecure encoding/decoding.

- `WriteRequestProcessor` depends on:
  - `Write_Data_Block_Access` for SN write-data-block-access validation.
  - `COSEMpdu` for decoding the reassembled inner write request.
  - `AssociationMessenger` for sending acknowledgments and responses.

- `COSEMpdu` is the shared wire-format boundary for all COSEM services, including general block transfer.

```mermaid
graph LR
    AM["AssociationMessenger"] --> GHT["GbtHelper"]
    AM --> COSEM["COSEMpdu"]
    COSEM --> GBT["General_Block_Transfer"]
    WRP["WriteRequestProcessor"] --> WDBA["Write_Data_Block_Access"]
    WRP --> COSEM
    WRP --> AM
```

**Diagram sources**
- [AssociationMessenger.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L1-L200)
- [WriteRequestProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L1-L200)
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)
- [GbtHelper.java:1-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L70)

**Section sources**
- [AssociationMessenger.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L1-L200)
- [WriteRequestProcessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L1-L200)
- [COSEMpdu.java:1-200](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1-L200)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)
- [GbtHelper.java:1-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L70)

## Performance Considerations
- Window size one minimizes state tracking at both ends: each block must be acknowledged before the next is sent.
- Fixed overhead estimation (`blockOverhead`) prevents fragmentation when the negotiated window is too small; in that case, the implementation falls back to sending the full APDU unchanged and lets the transport decide.
- `GbtHelper` operations are O(1) bitwise computations with no allocations beyond primitive types.
- `AssociationMessenger` maintains a reusable buffer to reduce repeated allocations during encoding.
- GBT blocks are sent in the clear wrapper with ciphered block data, avoiding additional cryptographic overhead per block.

Potential improvements:
- Make the chunk-size calculation more precise if the transport layer exposes exact PDU limits.
- Add metrics for block count, total transferred bytes, and failure rates.
- Consider configurable window sizes only if backward compatibility and conformance requirements allow it.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide
Common issues and diagnostics:

| Symptom | Likely Cause | Recommended Action |
|---|---|---|
| Client sends block N but server expects M | Wrong sequence numbering or prior block loss | Verify `GbtHelper.sequenceNumber` and `nextSequence`; check network reliability and retransmission behavior |
| Server silently stops after receiving an intermediate block | Client aborted or sent unexpected message type | Inspect whether the next APDU is a `WriteRequest` with `WRITE_DATA_BLOCK_ACCESS` |
| Reassembled payload is rejected as invalid write request | Payload does not start with expected COSEM write-request tag | Validate inner APDU encoding before reassembly |
| GBT tag not recognized | First byte mismatch or incorrect clear-path decoding | Confirm that GBT-tagged messages are decoded without applying the connection security suite |
| Oversized APDU is not fragmented | `maxMessageLength` is zero or smaller than required chunk size | Check `getMaxMessageLength` and negotiation results; verify `apduTooLarge` logic |

Validation references:
- Golden-byte tests assert that `GENERAL_BLOCK_TRANSFER` has tag 224 and round-trips correctly.
- Conformance tests include the new table entries such as `GENERAL_BLOCK_TRANSFER`.

**Section sources**
- [NewApduGoldenBytesTest.java:1-200](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L1-L200)
- [WriteRequestProcessor.java:120-220](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L120-L220)
- [AssociationMessenger.java:122-170](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L122-L170)

## Conclusion
The Green Book Edition 10 general block transfer feature in jDLMS is implemented cleanly around `AssociationMessenger` and `GbtHelper`, with explicit ASN.1 models for COSEM GBT frames and SN write-data-block-access. The design emphasizes safety and simplicity:
- Oversized APDUs are transparently streamed as GBT blocks with window size one.
- GBT wrappers travel in the clear while carrying already-ciphered payloads.
- SN write-data-block-access is supported on the server side with strict block-number validation and proper acknowledgments.
- Sequence numbers are bounded and wrapped between 1 and 15.

Future work should focus on observability, optional configurability of window size if conformance permits, and continued golden-byte coverage for edge cases.

[No sources needed since this section summarizes without analyzing specific files]