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

# SCHC LPWAN Adaptation Layer

<cite>
**Referenced Files in This Document**
- [SchcRule.java](file://src/main/java/org/openmuc/jdlms/schc/SchcRule.java)
- [FieldIdentifier.java](file://src/main/java/org/openmuc/jdlms/schc/FieldIdentifier.java)
- [DirectionIndicator.java](file://src/main/java/org/openmuc/jdlms/schc/DirectionIndicator.java)
- [MatchingOperator.java](file://src/main/java/org/openmuc/jdlms/schc/MatchingOperator.java)
- [Cda.java](file://src/main/java/org/openmuc/jdlms/schc/Cda.java)
- [SchcFieldDescriptor.java](file://src/main/java/org/openmuc/jdlms/schc/SchcFieldDescriptor.java)
- [SchcHeaderFields.java](file://src/main/java/org/openmuc/jdlcs/schc/SchcHeaderFields.java)
- [SchcPacket.java](file://src/main/java/org/openmuc/jdlms/schc/SchcPacket.java)
- [SchcContext.java](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java)
- [BitReader.java](file://src/main/java/org/openmuc/jdlms/schc/BitReader.java)
- [BitWriter.java](file://src/main/java/org/openmuc/jdlms/schc/BitWriter.java)
- [SchcCompressor.java](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java)
- [SchcDecompressor.java](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java)
- [FieldComputer.java](file://src/main/java/org/openmuc/jdlms/schc/FieldComputer.java)
- [DecompressedPacket.java](file://src/main/java/org/openmuc/jdlms/schc/DecompressedPacket.java)
- [Ipv6Header.java](file://src/main/java/org/openmuc/jdlms/schc/headers/Ipv6Header.java)
- [UdpHeader.java](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java)
- [CosemWrapperHeader.java](file://src/main/java/org/openmuc/jdlms/schc/headers/CosemWrapperHeader.java)
- [VirtualPacketBuilder.java](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java)
- [DlmsFieldComputer.java](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsFieldComputer.java)
- [DlmsSchcFieldIds.java](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcFieldIds.java)
- [DlmsSchcRules.java](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java)
- [SchcGoldenExampleTest.java](file://src/test/java/org/openmuc/jdlms/schc/headers/SchcGoldenExampleTest.java)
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
This document describes the entirely new RFC 8724 compression and decompression engine under `org.openmuc.jdlms.schc.*`. It covers the core Rule/FID/FL/FP/DI/MO/CDA model, MSB-first bit streams, header codecs for IPv6/UDP/COSEM-Wrapper, and the IEC 62056-8-12 Annex A golden example. The implementation is protocol-oriented: it does not assume DLMS semantics itself, but provides a profile-specific layer that maps IPv6, UDP, and COSEM wrapper headers to the generic SCHC model.

## Project Structure
The SCHC adaptation layer is organized into three conceptual layers:

| Layer | Responsibility | Main files |
|---|---|---|
| Core model | Rules, field descriptors, matching operators, actions, context, packet layout | `SchcRule`, `SchcFieldDescriptor`, `FieldIdentifier`, `DirectionIndicator`, `MatchingOperator`, `Cda`, `SchcContext`, `SchcPacket` |
| Bit stream processing | MSB-first residue construction and parsing | `BitWriter`, `BitReader` |
| Compression engines | Rule selection, residue assembly, rule lookup, residue parsing | `SchcCompressor`, `SchcDecompressor`, `FieldComputer`, `DecompressedPacket` |
| Header codecs | IPv6, UDP, COSEM wrapper, virtual packet builder | `Ipv6Header`, `UdpHeader`, `CosemWrapperHeader`, `VirtualPacketBuilder` |
| DLMS profile | Field ID mapping, sample rules, compute callback, golden example tests | `DlmsSchcFieldIds`, `DlmsSchcRules`, `DlmsFieldComputer`, `SchcGoldenExampleTest` |

```mermaid
graph TB
    subgraph "SCHC Core"
        Context["SchcContext"]
        Rule["SchcRule"]
        Descriptor["SchcFieldDescriptor"]
        FID["FieldIdentifier"]
        MO["MatchingOperator"]
        CDA["Cda"]
        DI["DirectionIndicator"]
        Packet["SchcPacket"]
        Fields["SchcHeaderFields"]
    end

    subgraph "Bit Stream Layer"
        Writer["BitWriter"]
        Reader["BitReader"]
    end

    subgraph "Compression Engines"
        Compressor["SchcCompressor"]
        Decompressor["SchcDecompressor"]
        Computer["FieldComputer"]
        Result["DecompressedPacket"]
    end

    subgraph "Header Codecs"
        IPv6["Ipv6Header"]
        UDP["UdpHeader"]
        Wrapper["CosemWrapperHeader"]
        Virtual["VirtualPacketBuilder"]
    end

    subgraph "DLMS Profile"
        Dfids["DlmsSchcFieldIds"]
        Drules["DlmsSchcRules"]
        Dcomp["DlmsFieldComputer"]
    end

    Context --> Rule
    Rule --> Descriptor
    Descriptor --> FID
    Descriptor --> MO
    Descriptor --> CDA
    Descriptor --> DI

    Compressor --> Context
    Compressor --> Fields
    Compressor --> Writer
    Compressor --> Packet

    Decompressor --> Context
    Decompressor --> Reader
    Decompressor --> Computer
    Decompressor --> Result

    Virtual --> IPv6
    Virtual --> UDP
    Virtual --> Wrapper

    Drules --> Dfids
    Drules --> Dcomp
    Dcomp --> UDP
    Dcomp --> Wrapper
```

**Diagram sources**
- [SchcContext.java:1-161](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java#L1-L161)
- [SchcRule.java:1-77](file://src/main/java/org/openmuc/jdlms/schc/SchcRule.java#L1-L77)
- [SchcFieldDescriptor.java:1-248](file://src/main/java/org/openmuc/jdlms/schc/SchcFieldDescriptor.java#L1-L248)
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [Ipv6Header.java:1-274](file://src/main/java/org/openmuc/jdlms/schc/headers/Ipv6Header.java#L1-L274)
- [UdpHeader.java:1-358](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java#L1-L358)
- [CosemWrapperHeader.java:1-199](file://src/main/java/org/openmuc/jdlms/schc/headers/CosemWrapperHeader.java#L1-L199)
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)
- [DlmsSchcFieldIds.java:1-87](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcFieldIds.java#L1-L87)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)

**Section sources**
- [SchcContext.java:1-161](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java#L1-L161)
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)

## Core Components

### Rule, Field Identifier, Length, Position, Direction, Matching Operator, and Action Model

The SCHC model centers on an immutable rule composed of ordered field descriptors. Each descriptor binds:

| Attribute | Meaning | Constraint or convention |
|---|---|---|
| `fid` | Field identifier (FID) | One of IPv6, UDP, or COSEM wrapper fields |
| `fieldLengthBits` | Field length (FL) | Zero means variable length |
| `fieldPosition` | Field position (FP) | At least one; this engine treats every present header field as FP 1 |
| `di` | Direction indicator (DI) | Up, Down, or Both |
| `targetValues` | Target value (TV) list | Single element for equality and MSB; list for match-mapping |
| `mo` | Matching operator (MO) | Equal, Ignore, MSB, Match-mapping |
| `moParameterBits` | MSB/LSB parameter x | Number of most significant bits compared or preserved |
| `cda` | Compression/decompression action (CDA) | Not-sent, Value-sent, Mapping-sent, LSB, or compute-* |

```mermaid
classDiagram
    class SchcRule {
        +int ruleId
        +List~SchcFieldDescriptor~ fields
    }

    class SchcFieldDescriptor {
        +FieldIdentifier fid
        +int fieldLengthBits
        +int fieldPosition
        +DirectionIndicator di
        +List~byte[]~ targetValues
        +MatchingOperator mo
        +int moParameterBits
        +Cda cda
    }

    class FieldIdentifier {
        <<enum>>
        +IPV6_VERSION
        +IPV6_TRAFFIC_CLASS
        +IPV6_FLOW_LABEL
        +IPV6_PAYLOAD_LENGTH
        +IPV6_NEXT_HEADER
        +IPV6_HOP_LIMIT
        +IPV6_SRC
        +IPV6_DST
        +UDP_SRC_PORT
        +UDP_DST_PORT
        +UDP_LENGTH
        +UDP_CHECKSUM
        +WRAPPER_VERSION
        +WRAPPER_CLIENT_SAP
        +WRAPPER_SERVER_SAP
        +WRAPPER_LENGTH
    }

    class DirectionIndicator {
        <<enum>>
        +UP
        +DOWN
        +BI
    }

    class MatchingOperator {
        <<enum>>
        +EQUAL
        +IGNORE
        +MSB
        +MATCH_MAPPING
    }

    class Cda {
        <<enum>>
        +NOT_SENT
        +VALUE_SENT
        +MAPPING_SENT
        +LSB
        +COMPUTE_IPV6_PLEN
        +COMPUTE_UDP_LENGTH
        +COMPUTE_UDP_CHECKSUM
    }

    SchcRule --> SchcFieldDescriptor : "ordered list"
    SchcFieldDescriptor --> FieldIdentifier : "uses"
    SchcFieldDescriptor --> DirectionIndicator : "uses"
    SchcFieldDescriptor --> MatchingOperator : "uses"
    SchcFieldDescriptor --> Cda : "uses"
```

**Diagram sources**
- [SchcRule.java:1-77](file://src/main/java/org/openmuc/jdlms/schc/SchcRule.java#L1-L77)
- [SchcFieldDescriptor.java:1-248](file://src/main/java/org/openmuc/jdlms/schc/SchcFieldDescriptor.java#L1-L248)
- [FieldIdentifier.java:1-115](file://src/main/java/org/openmuc/jdlms/schc/FieldIdentifier.java#L1-L115)
- [DirectionIndicator.java:1-50](file://src/main/java/org/openmuc/jdlms/schc/DirectionIndicator.java#L1-L50)
- [MatchingOperator.java:1-65](file://src/main/java/org/openmuc/jdlms/schc/MatchingOperator.java#L1-L65)
- [Cda.java:1-95](file://src/main/java/org/openmuc/jdlms/schc/Cda.java#L1-L95)

#### Key design points

- **Immutability**: `SchcRule`, `SchcFieldDescriptor`, `SchcContext`, and `SchcPacket` are immutable after construction. Builders copy input arrays so callers cannot mutate shared state.
- **Order matters**: The descriptor order defines rule evaluation, residue construction, and residue parsing.
- **MSB alignment**: All field values and target values are big-endian byte arrays whose first significant bit is the most significant bit of the first byte.
- **Variable-length convention**: `fieldLengthBits == 0` marks a variable-length field. Its wire representation uses a 4-bit short prefix for 0–14 bytes and a long prefix of `0b1111` followed by an 8-bit length for 15–254 bytes.
- **Direction filtering**: DI fields with `BI` apply to both directions; `UP` and `DOWN` apply only to their respective direction.

**Section sources**
- [SchcFieldDescriptor.java:1-248](file://src/main/java/org/openmuc/jdlms/schc/SchcFieldDescriptor.java#L1-L248)
- [FieldIdentifier.java:1-115](file://src/main/java/org/openmuc/jdlms/schc/FieldIdentifier.java#L1-L115)
- [Cda.java:1-95](file://src/main/java/org/openmuc/jdlms/schc/Cda.java#L1-L95)

### MSB-first Bit Streams

The engine represents compressed residues as MSB-first bit streams. `BitWriter` writes bits from the most significant side and right-pads incomplete bytes with zeros to a byte boundary. `BitReader` reads bits in the same order and returns MSB-aligned byte arrays.

```mermaid
flowchart TD
    Start(["Residue Construction"]) --> ChooseAction["Choose CDA per field descriptor"]
    ChooseAction --> NotSent{"NOT_SENT?"}
    NotSent -->|Yes| Skip["Skip residue contribution"]
    NotSent -->|No| ValueSent{"VALUE_SENT?"}
    ValueSent --> Fixed{"Fixed length?"}
    Fixed -->|Yes| WriteFixed["Write FL bits"]
    Fixed -->|No| Prefix["Write variable-length prefix"]
    Prefix --> WriteBytes["Write payload bytes"]
    ValueSent --> Mapping{"MAPPING_SENT?"}
    Mapping --> WriteIndex["Write minimal index bits"]
    ValueSent --> Lsb{"LSB?"}
    Lsb --> WriteLsb["Write FL - x least significant bits"]
    ValueSent --> Compute{"compute-*?"}
    Compute --> SkipCompute["No residue bits"]
    Skip --> End(["Right-pad to byte boundary"])
    WriteFixed --> End
    WriteBytes --> End
    WriteIndex --> End
    WriteLsb --> End
    SkipCompute --> End
```

**Diagram sources**
- [SchcCompressor.java:201-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L201-L359)
- [BitWriter.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/BitWriter.java#L1-L171)
- [BitReader.java:1-148](file://src/main/java/org/openmuc/jdlms/schc/BitReader.java#L1-L148)

**Section sources**
- [BitWriter.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/BitWriter.java#L1-L171)
- [BitReader.java:1-148](file://src/main/java/org/openmuc/jdlms/schc/BitReader.java#L1-L148)
- [SchcCompressor.java:201-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L201-L359)

### Packet and Context Model

`SchcPacket` is the L2 object: an 8-bit rule identifier followed by zero-padded residue bytes and an optional payload. `SchcContext` holds the ordered rule list and the reserved uncompressed rule identifier.

| Concept | Behavior |
|---|---|
| Compressed packet | Rule ID byte, then residue bits padded to whole bytes, then payload |
| Uncompressed fallback | Uses the context’s uncompressed rule ID and carries the full uncompressed header in the residue |
| Rule lookup | Ordered scan by rule ID |
| Rule selection | First applicable rule after direction filtering, field-set equality, and matching-operator evaluation |

**Section sources**
- [SchcPacket.java:1-129](file://src/main/java/org/openmuc/jdlms/schc/SchcPacket.java#L1-L129)
- [SchcContext.java:1-161](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java#L1-L161)

## Architecture Overview

The compression pipeline converts parsed header fields and APDU bytes into an RFC 8724-compatible SCHC packet. The decompression pipeline performs the inverse operation, returning rebuilt header fields and the remaining payload.

```mermaid
sequenceDiagram
    participant Codec as "Header codec"
    participant Builder as "VirtualPacketBuilder"
    participant Map as "DlmsSchcRules.toSchcHeaderFields"
    participant Comp as "SchcCompressor"
    participant L2 as "Lower layer"
    participant Decomp as "SchcDecompressor"
    participant Computer as "FieldComputer"
    participant Rebuild as "DlmsSchcRules.toPacketBytes"

    Codec->>Builder: Parse IPv6/UDP/COSEM-wrapper packet
    Builder-->>Codec: ParsedHeaders
    Codec->>Map: Convert headers to SCHC field set
    Map-->>Comp: SchcHeaderFields
    Comp->>Comp: Select rule from SchcContext
    Comp->>Comp: Evaluate MO against TV
    Comp->>Comp: Build residue via BitWriter
    Comp-->>L2: SchcPacket

    L2->>Decomp: L2 payload with RuleID
    Decomp->>Decomp: Lookup rule by RuleID
    Decomp->>Decomp: Parse residue via BitReader
    Decomp->>Computer: Compute-* fields if required
    Computer-->>Decomp: Rebuilt field values
    Decomp-->>Rebuild: DecompressedPacket
    Rebuild-->>Codec: Full packet bytes
```

**Diagram sources**
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [DlmsFieldComputer.java:1-151](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsFieldComputer.java#L1-L151)

**Section sources**
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)

## Detailed Component Analysis

### SCHC Compressor

The compressor implements RFC 8724 rule selection and residue construction:

1. Filter rule descriptors by direction.
2. Check that the filtered rule field set matches the packet header field set.
3. Evaluate each matching operator.
4. Build the residue according to each descriptor’s CDA.
5. Return a `SchcPacket`; if no rule applies, return the uncompressed fallback.

```mermaid
flowchart TD
    Entry(["compress(direction, fields, payload)"]) --> Validate["Validate direction and inputs"]
    Validate --> Iterate["Iterate rules in context order"]
    Iterate --> Filter["Filter descriptors by DI"]
    Filter --> FieldSet["Check field set equality"]
    FieldSet --> MatchOk{"Field set equal?"}
    MatchOk -->|No| NextRule["Try next rule"]
    MatchOk -->|Yes| Evaluate["Evaluate MO for each descriptor"]
    Evaluate --> MatchAll{"All MOs match?"}
    MatchAll -->|No| NextRule
    MatchAll -->|Yes| Residue["Build residue per CDA"]
    Residue --> Packet["Return SchcPacket(ruleId, residue, payload)"]
    NextRule --> Done{"More rules?"}
    Done -->|Yes| Iterate
    Done -->|No| Fallback["Return uncompressed fallback"]
```

**Diagram sources**
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)

Key behaviors:

- **Direction validation**: BI is rejected for packet direction because a real transmission has a specific direction.
- **Field-set equality**: The current engine stores each header field once, so FP is always 1; descriptors with FP greater than 1 can never match.
- **Match-mapping index**: The minimal number of bits addresses the matched TV list index.
- **Variable-length limit**: Values longer than 254 bytes are rejected with a compression exception.
- **Trace accumulation**: When multiple rules are skipped, the exception message accumulates skip reasons to aid debugging.

**Section sources**
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)

### SCHC Decompressor

The decompressor parses an L2 payload by rule ID and reconstructs header fields:

1. Extract the rule ID from the first byte.
2. Use the uncompressed rule ID shortcut when configured.
3. Look up the rule by ID.
4. Walk the residue twice: first to determine its bit length and payload start, second to rebuild fields.
5. Invoke `FieldComputer` for compute-* fields.
6. Return `DecompressedPacket` with rebuilt fields and payload.

```mermaid
sequenceDiagram
    participant L2 as "L2 payload"
    participant Decomp as "SchcDecompressor"
    participant Rule as "SchcContext.getRuleById"
    participant Reader as "BitReader"
    participant Computer as "FieldComputer"

    L2->>Decomp: decompress(direction, l2Payload)
    Decomp->>Decomp: Extract ruleId
    alt Uncompressed rule id
        Decomp-->>L2: Empty fields + original bytes
    else Known compressed rule
        Decomp->>Rule: Lookup rule
        Rule-->>Decomp: SchcRule
        Decomp->>Reader: Walk residue for bit length
        Decomp->>Decomp: Determine payload start
        Decomp->>Reader: Walk residue again
        alt compute-* field
            Decomp->>Computer: compute(fid, fieldsSoFar, payload)
            Computer-->>Decomp: MSB-aligned field value
        end
        Decomp-->>L2: DecompressedPacket
    else Unknown rule id
        Decomp-->>L2: SchcDecompressionException
    end
```

**Diagram sources**
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [FieldComputer.java:1-50](file://src/main/java/org/openmuc/jdlms/schc/FieldComputer.java#L1-L50)

Important details:

- **Two-pass residue walk**: Pass 1 finds the payload boundary; pass 2 rebuilds fields. This allows compute-* fields to receive the actual payload.
- **Truncated-residue detection**: If fewer bits remain than required, a decompression exception is thrown.
- **Missing computer**: A compute-* field without an injected `FieldComputer` throws a decompression exception.
- **Mapping index bounds**: An out-of-range mapping index throws a decompression exception.

**Section sources**
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [DecompressedPacket.java:1-71](file://src/main/java/org/openmuc/jdlms/schc/DecompressedPacket.java#L1-L71)

### Header Codecs: IPv6, UDP, COSEM Wrapper

The header codecs provide immutable representations and conversions between wire bytes and protocol fields.

| Codec | Wire size | Main responsibilities |
|---|---:|---|
| `Ipv6Header` | 40 octets | Version, traffic class, flow label, payload length, next header, hop limit, source address, destination address |
| `UdpHeader` | 8 octets | Source port, destination port, length, checksum; includes RFC 2460 pseudo-header checksum computation |
| `CosemWrapperHeader` | 8 octets | Version, client SAP, server SAP, length; validates version 1 |
| `VirtualPacketBuilder` | 56 octets plus APDU | Builds and parses the full IPv6/UDP/COSEM-wrapper/APDU virtual packet |

```mermaid
classDiagram
    class Ipv6Header {
        +int HEADER_LENGTH
        +int ADDRESS_LENGTH
        +int NEXT_HEADER_UDP
        +int IP_VERSION
        +create(...)
        +fromBytes(bytes)
        +toBytes()
    }

    class UdpHeader {
        +int HEADER_LENGTH
        +int NEXT_HEADER_UDP
        +create(...)
        +fromBytes(bytes)
        +toBytes()
        +computeLength(udpPayload)
        +computeChecksum(srcIpv6, dstIpv6, udpSegment)
    }

    class CosemWrapperHeader {
        +int HEADER_LENGTH
        +int VERSION_1
        +create(...)
        +fromBytes(bytes)
        +toBytes()
    }

    class VirtualPacketBuilder {
        +int TOTAL_HEADER_LENGTH
        +buildIpv6Packet(ipv6, udp, wrapper, apdu)
        +fromBytes(packet)
    }

    VirtualPacketBuilder --> Ipv6Header
    VirtualPacketBuilder --> UdpHeader
    VirtualPacketBuilder --> CosemWrapperHeader
```

**Diagram sources**
- [Ipv6Header.java:1-274](file://src/main/java/org/openmuc/jdlms/schc/headers/Ipv6Header.java#L1-L274)
- [UdpHeader.java:1-358](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java#L1-L358)
- [CosemWrapperHeader.java:1-199](file://src/main/java/org/openmuc/jdlms/schc/headers/CosemWrapperHeader.java#L1-L199)
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)

Notable behavior:

- **IPv6 first word splitting**: Version, traffic class, and flow label share the first 32-bit word during encoding and parsing.
- **UDP checksum formula**: Uses RFC 2460 pseudo-header checksum calculation over source/destination addresses, upper-layer length, next header, and UDP segment.
- **COSEM wrapper version check**: Rejects wrapper versions other than version 1.
- **Virtual packet tolerance**: Parsing tolerates the known Annex A.1 sample discrepancy where the UDP length field differs from the actual UDP segment length.

**Section sources**
- [Ipv6Header.java:1-274](file://src/main/java/org/openmuc/jdlms/schc/headers/Ipv6Header.java#L1-L274)
- [UdpHeader.java:1-358](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java#L1-L358)
- [CosemWrapperHeader.java:1-199](file://src/main/java/org/openmuc/jdlms/schc/headers/CosemWrapperHeader.java#L1-L199)
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)

### DLMS SCHC Profile: Field IDs, Rules, and Compute Callback

The DLMS profile connects the generic SCHC model to the IPv6/UDP/COSEM wrapper stack defined in IEC 62056-8-12.

| File | Role |
|---|---|
| `DlmsSchcFieldIds` | Central mapping from DLMS field names to engine `FieldIdentifier` constants |
| `DlmsSchcRules` | Builds the Annex A.1 static rule and context; converts between parsed headers and SCHC field sets |
| `DlmsFieldComputer` | Implements compute-* actions for IPv6 payload length, UDP length, and UDP checksum |

```mermaid
graph LR
    EngineFid["Engine FieldIdentifier"] --> Dfids["DlmsSchcFieldIds"]
    Dfids --> Drules["DlmsSchcRules"]
    Drules --> Dcomp["DlmsFieldComputer"]
    Dcomp --> Udp["UdpHeader.computeChecksum"]
    Dcomp --> Wrapper["CosemWrapperHeader"]
```

**Diagram sources**
- [FieldIdentifier.java:1-115](file://src/main/java/org/openmuc/jdlms/schc/FieldIdentifier.java#L1-L115)
- [DlmsSchcFieldIds.java:1-87](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcFieldIds.java#L1-L87)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)
- [DlmsFieldComputer.java:1-151](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsFieldComputer.java#L1-L151)
- [UdpHeader.java:1-358](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java#L1-L358)
- [CosemWrapperHeader.java:1-199](file://src/main/java/org/openmuc/jdlms/schc/headers/CosemWrapperHeader.java#L1-L199)

Key characteristics:

- **Centralized field ID mapping**: If the engine enum changes name, only `DlmsSchcFieldIds` needs updating.
- **Static golden rule**: Rule `0x02` matches all 16 header fields with EQUAL and NOT_SENT. The resulting SCHC packet is just rule ID `0x02` followed by the APDU.
- **Uncompressed fallback rule ID**: Rule `0x00` is reserved for uncompressed packets.
- **Compute-* reconstruction**: For compute-* CDAs, the computer derives IPv6 payload length and UDP length from the UDP/wrapper/APDU sizes and recomputes the UDP checksum using already rebuilt fields.

**Section sources**
- [DlmsSchcFieldIds.java:1-87](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcFieldIds.java#L1-L87)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)
- [DlmsFieldComputer.java:1-151](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsFieldComputer.java#L1-L151)

### IEC 62056-8-12 Annex A Golden Example

The golden example test validates the complete round trip for the IEC standard’s Annex A.1 scenario:

- Input: 69-octet packet containing IPv6, UDP, COSEM wrapper, and a 13-octet DLMS Get-Request APDU.
- Rule `0x02`: All 16 header fields are static.
- Output SCHC packet: Rule ID `0x02` plus the 13-octet APDU, no residue.
- Decompression: Rebuilds all 16 fields from rule target values and returns the APDU.
- Reconstruction: Reassembled packet equals the original golden packet byte-for-byte.

```mermaid
flowchart TD
    GoldenPacket["69-octet Annex A.1 packet"] --> Parse["Parse headers and APDU"]
    Parse --> Fields["Build SCHC header fields"]
    Fields --> Compress["Compress with rule 0x02"]
    Compress --> SchcPacket["14-octet SCHC packet: 0x02 + APDU"]
    SchcPacket --> Decompress["Decompress with rule 0x02"]
    Decompress --> Rebuilt["Rebuilt 16 fields + APDU"]
    Rebuilt --> Reassemble["Reassemble full packet"]
    Reassemble --> Verify["Verify equals original golden packet"]
```

**Diagram sources**
- [SchcGoldenExampleTest.java:1-317](file://src/test/java/org/openmuc/jdlms/schc/headers/SchcGoldenExampleTest.java#L1-L317)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)

Important notes about the standard’s sample:

- The sample UDP length is 30 while the actual UDP segment length is 29.
- The sample UDP checksum `0x3A86` is reproduced verbatim from the standard text and is not reproducible from the sample bytes with the RFC 2460 formula.
- Because the golden rule marks these fields NOT_SENT, the compression path preserves the sample values unchanged.
- The compute-* implementation follows RFC formulas rather than the sample numbers, which is correct for general traffic even though the golden example does not exercise those paths.

**Section sources**
- [SchcGoldenExampleTest.java:1-317](file://src/test/java/org/openmuc/jdlms/schc/headers/SchcGoldenExampleTest.java#L1-L317)
- [DlmsFieldComputer.java:1-151](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsFieldComputer.java#L1-L151)

## Dependency Analysis

The module has clear layering:

- **Low level**: `BitWriter` and `BitReader` operate on raw bytes.
- **Core model**: `SchcRule`, `SchcFieldDescriptor`, enums, `SchcContext`, `SchcPacket`, and `SchcHeaderFields` define the data model.
- **Engines**: `SchcCompressor` and `SchcDecompressor` implement algorithmic logic.
- **Profile**: `DlmsSchcFieldIds`, `DlmsSchcRules`, and `DlmsFieldComputer` bind the profile to concrete protocols.
- **Codecs**: `Ipv6Header`, `UdpHeader`, `CosemWrapperHeader`, and `VirtualPacketBuilder` handle protocol serialization.

```mermaid
graph TB
    Bits["BitReader / BitWriter"] --> Core["SchcModel<br/>Rule / Descriptor / Context / Packet"]
    Core --> Engines["Compressor / Decompressor"]
    Engines --> Profile["DLMS Profile<br/>FieldIds / Rules / FieldComputer"]
    Profile --> Codecs["IPv6 / UDP / COSEM Wrapper"]
    Codecs --> Test["Golden Example Test"]
```

**Diagram sources**
- [BitReader.java:1-148](file://src/main/java/org/openmuc/jdlms/schc/BitReader.java#L1-L148)
- [BitWriter.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/BitWriter.java#L1-L171)
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)
- [SchcGoldenExampleTest.java:1-317](file://src/test/java/org/openmuc/jdlms/schc/headers/SchcGoldenExampleTest.java#L1-L317)

Coupling observations:

- The core engine depends only on immutable model objects and MSB bit streams.
- Protocol semantics live outside the core engine in the profile and codec layers.
- `FieldComputer` is an extension point, keeping compute-* algorithms decoupled from the parser.
- The test layer depends on the profile and codecs to construct realistic scenarios.

**Section sources**
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)

## Performance Considerations

- **Rule selection is linear**: The compressor walks rules in order until the first match. For typical small rule tables this is efficient, but very large contexts should place the most likely rules first.
- **Field-set comparison is constant-time per descriptor**: The engine builds sets of FID+FP keys and compares them with header fields.
- **Residue construction and parsing are O(n)**: Each descriptor contributes at most one write or read operation.
- **Bit operations are low overhead**: `BitWriter` buffers bytes and only flushes on byte boundaries; `BitReader` advances a single bit index.
- **Variable-length fields add branching**: Variable-length prefix handling introduces extra checks but remains proportional to field count.
- **Memory copies**: Immutable objects defensively copy input arrays, improving safety at the cost of additional allocation.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

| Symptom | Likely cause | Resolution |
|---|---|---|
| Compression fails with “field set mismatch” | The packet header field set does not match the rule’s DI-filtered field set | Ensure the header codec supplies exactly the FIDs expected by the rule, including correct presence and FP=1 assumption |
| Compression fails with unsupported matching operator | Rule contains an MO not implemented by the engine | Use one of EQUAL, IGNORE, MSB, or MATCH_MAPPING |
| Compression fails with unsupported CDA | Rule contains a CDA not handled by the compressor | Use NOT_SENT, VALUE_SENT, MAPPING_SENT, LSB, or a supported compute-* CDA |
| Variable-length value exceeds limit | Value-sent variable field longer than 254 bytes | Extend the encoder or split/adjust the rule; the current implementation rejects larger values |
| Decompression fails with unknown rule ID | Rule ID is not present in the context | Configure the context with the correct rule table and uncompressed fallback ID |
| Decompression fails with residue truncated | Incoming SCHC packet is shorter than expected by the rule | Inspect lower-layer framing, padding, or corruption |
| Decompression fails with missing `FieldComputer` | Rule uses a compute-* CDA but no computer was injected | Provide a `FieldComputer` implementation for IPv6/UDP compute fields |
| Golden example checksum differs from computed value | Sample packet contains non-reproducible sample numbers | Use NOT_SENT for those fields in the golden rule; do not rely on compute-* for the exact sample bytes |

**Section sources**
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [DlmsFieldComputer.java:1-151](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsFieldComputer.java#L1-L151)
- [SchcGoldenExampleTest.java:1-317](file://src/test/java/org/openmuc/jdlms/schc/headers/SchcGoldenExampleTest.java#L1-L317)

## Conclusion
The SCHC LPWAN adaptation layer cleanly separates RFC 8724 semantics from protocol-specific assumptions. The core model captures Rule/FID/FL/FP/DI/MO/CDA precisely, while MSB-first bit streams ensure deterministic residue encoding and decoding. The IPv6/UDP/COSEM wrapper codecs and the DLMS profile provide a complete bridge to IEC 62056-8-12 Annex A, validated by the golden example. The architecture leaves room for future extensions such as more complex profiles, additional compute-* algorithms, and richer field-position handling, while preserving a stable, testable core.