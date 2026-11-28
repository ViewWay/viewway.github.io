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

# SCHC Fragmentation and Reassembly Engine

<cite>
**Referenced Files in This Document**   
- [SchcFragmenter.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java)
- [SchcReassembler.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java)
- [ReliabilityMode.java](file://src/main/java/org/openmuc/jdlms/schc/fr/ReliabilityMode.java)
- [SchcAck.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java)
- [SchcAbort.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java)
- [SchcCrc32.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java)
- [SchcFrProfile.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java)
- [SchcFragment.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java)
- [ReassemblyState.java](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyState.java)
- [ReassemblyResult.java](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyResult.java)
- [SchcFragmentationConfig.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java)
- [SchcEndpointConfig.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java)
- [SchcFrControlMessageTest.java](file://src/test/java/org/openmuc/jdlms/schc/fr/SchcFrControlMessageTest.java)
- [SchcFrRoundTripTest.java](file://src/test/java/org/openmuc/jdlms/schc/fr/SchcFrRoundTripTest.java)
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
This document describes the SCHC fragmentation/reassembly engine implementing RFC 8724 §§8–11 for jDLMS. It supports three reliability modes:

- **No-Ack**: one-way transfer, no acknowledgment, no windowing.
- **ACK-on-Error**: windowed transfer with bitmap retransmit; ACKs are sent only when a window ends with missing tiles, on receipt of All-1, or in response to an ACK request.
- **ACK-Always**: lock-step windowed transfer where every window boundary is acknowledged.

The implementation provides tile geometry, compressed bitmap handling, RCS CRC-32 validation, explicit abort semantics, and externally driven timers. The engines themselves own no threads; the caller manages retransmission and inactivity timers.

## Project Structure
The F/R engine lives under `org.openmuc.jdlms.schc.fr`, while its transport-layer integration points live under `org.openmuc.jdlms.transportlayer.schc`. Tests cover control messages and round-trip behavior across reliability modes.

```mermaid
graph TB
    subgraph "SCHC F/R Engine"
        Profile["SchcFrProfile"]
        Mode["ReliabilityMode"]
        Fragment["SchcFragment"]
        Fragmenter["SchcFragmenter"]
        Reassembler["SchcReassembler"]
        Ack["SchcAck"]
        Abort["SchcAbort"]
        Crc["SchcCrc32"]
        Result["ReassemblyResult / ReassemblyState"]
    end

    subgraph "Transport Integration"
        FrConfig["SchcFragmentationConfig"]
        EpConfig["SchcEndpointConfig"]
    end

    Profile --> Fragmenter
    Profile --> Reassembler
    Mode --> Profile
    Fragmenter --> Fragment
    Fragmenter --> Crc
    Reassembler --> Fragment
    Reassembler --> Ack
    Reassembler --> Abort
    Reassembler --> Crc
    Reassembler --> Result
    FrConfig --> Profile
    EpConfig --> FrConfig
```

**Diagram sources**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcFrProfile.java:1-200](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L200)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)
- [SchcCrc32.java:1-71](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java#L1-L71)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)

**Section sources**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcFrProfile.java:1-200](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L200)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)

## Core Components
- **`SchcFrProfile`**: Immutable rule configuration (RuleID, DTag/T, Window/W, FCN/N, RCS/U, WINDOW_SIZE, regular tile size, L2 word size, reliability mode, timer hints). Builder enforces RFC 8724 constraints.
- **`ReliabilityMode`**: Enumerates `NO_ACK`, `ACK_ON_ERROR`, `ACK_ALWAYS`.
- **`SchcFragment`**: Represents one SCHC fragment frame including header fields and payload bits. Supports serialization and parsing.
- **`SchcFragmenter`**: Sender-side engine producing ordered fragments and bitmap-based retransmissions.
- **`SchcReassembler`**: Receiver-side state machine consuming fragments, generating ACKs, and validating the RCS.
- **`SchcAck`**: Serialized and parsed SCHC ACK frames with compressed bitmap support.
- **`SchcAbort`**: Sender and receiver abort frame builders and detectors.
- **`SchcCrc32`**: RCS CRC-32 using reflected polynomial compatible with `java.util.zip.CRC32`.
- **`ReassemblyResult` / `ReassemblyState`**: Step results from the reassembler.
- **`SchcFragmentationConfig`**: Optional transport-layer switch deciding whether to fragment by threshold or always.
- **`SchcEndpointConfig`**: IPv6/UDP header parameters used to build uncompressed virtual packets.

**Section sources**
- [SchcFrProfile.java:1-200](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L200)
- [ReliabilityMode.java:1-59](file://src/main/java/org/openmuc/jdlms/schc/fr/ReliabilityMode.java#L1-L59)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)
- [SchcCrc32.java:1-71](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java#L1-L71)
- [ReassemblyState.java:1-48](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyState.java#L1-L48)
- [ReassemblyResult.java:1-52](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyResult.java#L1-L52)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)

## Architecture Overview
The sender builds a complete SCHC packet into ordered fragments through `SchcFragmenter.fragment()`. For windowed modes, it caches per-window/FCN slots so that a received ACK bitmap can be translated back into the original fragments. The receiver feeds each fragment into `SchcReassembler.onFragment()`, which updates bitmaps, buffers, and state. On window close or completion, the reassembler returns a `ReassemblyResult` carrying either a completed packet, a pending ACK, or an abort indication.

```mermaid
sequenceDiagram
    participant App as "Application"
    participant Frag as "SchcFragmenter"
    participant Link as "Link Layer"
    participant Reasm as "SchcReassembler"

    App->>Frag: "fragment(SCHC packet)"
    Frag-->>App: "ordered SchcFragment list"
    loop Send fragments
        App->>Link: "send fragment.toBytes()"
        Link-->>Reasm: "parse and deliver fragment"
        Reasm-->>App: "ReassemblyResult"
        alt Missing tiles
            App->>Frag: "fragmentsForMissing(window, bitmap)"
            Frag-->>App: "retransmit list"
        end
    end
    Note over Reasm: "On COMPLETE, optional success ACK"
```

**Diagram sources**
- [SchcFragmenter.java:60-140](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L60-L140)
- [SchcFragmenter.java:142-200](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L142-L200)
- [SchcReassembler.java:80-170](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L80-L170)
- [SchcReassembler.java:260-360](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L260-L360)

## Detailed Component Analysis

### Reliability Modes and Timer Semantics
`ReliabilityMode` defines the three RFC 8724 behaviors:

| Mode | Windowing | ACK Behavior | Tile Geometry |
|---|---|---|---|
| `NO_ACK` | None (`M=0`, `windowSize=0`) | Never | One tile per fragment; final tile travels in All-1 after RCS |
| `ACK_ON_ERROR` | Fixed windows | ACK only on window close with missing tiles, on All-1 arrival, or ACK request | Regular tiles fixed width; last tile ≤ regular width in All-1 |
| `ACK_ALWAYS` | Fixed windows | Every window close produces ACK | Same geometry as ACK-on-Error; satisfies mode constraints |

Timers (`retransmissionTimerMs`, `inactivityTimerMs`) are stored in `SchcFrProfile` but not started by the engine. The caller arms them and invokes `SchcReassembler.abort()` on inactivity expiry.

**Section sources**
- [ReliabilityMode.java:18-59](file://src/main/java/org/openmuc/jdlms/schc/fr/ReliabilityMode.java#L18-L59)
- [SchcFrProfile.java:54-110](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L54-L110)
- [SchcReassembler.java:130-170](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L130-L170)

### Fragmenter: Tile Geometry and Bitmap Retransmit
The fragmenter computes the number of tiles, assigns FCNs, and emits:

- Regular tiles in transmission order.
- An All-0 marker at FCN 0 for each non-final window (ACK-on-error and ACK-always).
- An All-1 fragment whose payload is `RCS || last tile || padding`.

It caches a map keyed by `(window, FCN)` so that `fragmentsForMissing(window, fullBitmap)` returns only the absent tiles in descending FCN order, plus the All-1 when it belongs to the queried window.

```mermaid
flowchart TD
    Start(["Start fragment(packet)"]) --> ComputeTiles["Compute tile count<br/>and lastWindow"]
    ComputeTiles --> ModeCheck{"Mode?"}
    ModeCheck -->|NO_ACK| NoAck["Single window<br/>FCN cycles from 2^N-2 downward"]
    ModeCheck -->|ACK modes| Windowed["Windows of WINDOW_SIZE tiles"]
    NoAck --> EmitRegulars["Emit regular tiles"]
    Windowed --> EmitRegulars
    EmitRegulars --> EmitAll1["Build All-1 with RCS || last tile"]
    EmitAll1 --> Cache["Cache by (window, FCN)"]
    Cache --> Return(["Return ordered fragment list"])
```

**Diagram sources**
- [SchcFragmenter.java:60-140](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L60-L140)
- [SchcFragmenter.java:201-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L201-L235)

Key behaviors:

- **NO_ACK**: `lastWindow = 0`; FCN cycle length is `2^N - 1`; first FCN is `2^N - 2`.
- **ACK-on-error / ACK-always**: FCN within a window descends from `WINDOW_SIZE - 1`; the last tile goes into All-1.
- **Bitmap retransmit**: Only supported for windowed modes; NO_ACK throws `UnsupportedOperationException`.
- **Validation**: Throws if the packet needs more windows than `M` allows.

**Section sources**
- [SchcFragmenter.java:20-59](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L20-L59)
- [SchcFragmenter.java:60-140](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L60-L140)
- [SchcFragmenter.java:142-200](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L142-L200)
- [SchcFragmenter.java:201-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L201-L235)

### Reassembler: State Machine, Window Handling, and RCS Validation
`SchcReassembler` maintains per-window bitmaps, a growing output buffer, and All-1 metadata (`all1Rcs`, `all1Tail`, `all1Offset`). Its main entry point is `onFragment(f)`:

1. If already aborted, return `ABORTED`.
2. If already finalized, ignore duplicates and optionally return a success ACK.
3. Dispatch to `onNoAckFragment` or `onWindowedFragment`.
4. Handle `onAckRequest` for explicit sender queries.
5. On window close or All-1 arrival, evaluate completion via `finalizeEligible` and `finalize`.

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> InProgress : "regular/all-0/all-1 fragment"
    InProgress --> WindowLost : "window close with missing tiles"
    InProgress --> Complete : "finalizeEligible() and RCS OK"
    InProgress --> Aborted : "RCS mismatch or abort()"
    WindowLost --> InProgress : "missing tiles recovered"
    Complete --> Finalized : "success ACK returned"
    Finalized --> DuplicateIgnored : "further fragments"
    Aborted --> Aborted : "abort()"
```

**Diagram sources**
- [SchcReassembler.java:60-170](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L60-L170)
- [SchcReassembler.java:260-360](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L260-L360)
- [ReassemblyState.java:18-48](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyState.java#L18-L48)

Important details:

- **Tile placement**: Regular tiles are placed at slot `WINDOW_SIZE - 1 - FCN`. Late regular tiles beyond the All-1 position are ignored as duplicates.
- **All-1 tail handling**: The RCS is read first; the remaining bits become `all1Tail`. Zero-only frame-padding bits aligned to the byte boundary are discarded; genuine padding content is preserved.
- **RCS validation**: `finalize` computes CRC-32 over assembled bytes and compares the low `U` bits with `all1Rcs`. Mismatch sets `aborted = true`.
- **ACK selection**: For ACK-on-error, the preferred window is the lowest numbered window with missing tiles; if none, the highest window holding tiles; if none, window 0.
- **External abort**: `abort()` clears state and transitions all future operations to `ABORTED`.

**Section sources**
- [SchcReassembler.java:20-59](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L20-L59)
- [SchcReassembler.java:80-170](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L80-L170)
- [SchcReassembler.java:201-260](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L201-L260)
- [SchcReassembler.java:260-360](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L260-L360)
- [SchcReassembler.java:360-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L360-L471)

### SCHC ACK: Compressed Bitmaps and Orientation
`SchcAck` models the wire format `RuleID | DTag | W | C | compressed bitmap`. Key properties:

- **Bitmap orientation**: Index 0 corresponds to FCN `WINDOW_SIZE - 1`; index `WINDOW_SIZE - 1` corresponds to FCN 0. A set bit means the tile was received.
- **Compression**: Trailing 1s beyond the last missing tile are cut; the compressed length is rounded up to an L2 word.
- **Expansion**: `fullBitmap(profile)` appends 1s to reconstruct the full `WINDOW_SIZE` bitmap.
- **Serialization**: Produces zero-padded byte-aligned frames; parsing validates minimum header length, RuleID match, and presence of a bitmap when `C=0`.

**Section sources**
- [SchcAck.java:18-47](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L18-L47)
- [SchcAck.java:49-120](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L49-L120)
- [SchcAck.java:122-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L122-L214)

### SCHC Abort: Sender and Receiver Forms
`SchcAbort` provides:

- **Sender-Abort**: Header with `W=all-1` and `FCN=all-1`, followed by fewer than one L2 word of zero padding. Distinguished from All-1 by absence of payload.
- **Receiver-Abort**: Header with `W=all-1` and `C=1`, followed by 1s to the L2 word boundary and exactly one all-1 L2 word.
- **Detection**: `isAbort(frame, profile)` delegates to sender/receiver checks; both validate RuleID, W, FCN/C, and trailing bits without throwing.

**Section sources**
- [SchcAbort.java:18-46](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L18-L46)
- [SchcAbort.java:48-120](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L48-L120)
- [SchcAbort.java:122-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L122-L203)

### RCS CRC-32
`SchcCrc32` implements the default U=32 field using the reflected polynomial `0xEDB88320`, compatible with `java.util.zip.CRC32`. Methods provide:

- `computeLong(data)`: Unsigned 32-bit value.
- `compute(data)`: Four-byte MSB-first array matching the All-1 wire order.

The RCS is computed over the complete SCHC packet followed by the padding bits of the last All-1 fragment, zero extended to the byte boundary.

**Section sources**
- [SchcCrc32.java:18-71](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java#L18-L71)
- [SchcFragmenter.java:201-220](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L201-L220)
- [SchcReassembler.java:300-330](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L300-L330)

### Transport Integration: Fragmentation Switch and Endpoint Configuration
`SchcFragmentationConfig` binds a `SchcFrProfile` to a fragmentation decision:

- `effectiveThresholdBytes()`: Returns an explicit override when configured, otherwise `regularTileSizeBytes + rcsBits/8 + header octets`.
- `isAlwaysFragment()`: Forces fragmentation even for small packets.
- Session model pins DTag to 0, so one endpoint carries one F/R rule and one packet at a time per direction.

`SchcEndpointConfig` supplies IPv6/UDP header values used to construct uncompressed virtual packets, including defaults reproducing IEC 62056-8-12 Annex A.1 sample numbers.

**Section sources**
- [SchcFragmentationConfig.java:18-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L18-L155)
- [SchcEndpointConfig.java:18-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L18-L135)

## Dependency Analysis
The F/R engine has clear layering:

- `SchcFragmenter` depends on `SchcFrProfile`, `SchcFragment`, and `SchcCrc32`.
- `SchcReassembler` depends on `SchcFrProfile`, `SchcFragment`, `SchcAck`, `SchcAbort`, and `SchcCrc32`.
- `SchcFragment` depends on `SchcFrProfile` and bit I/O helpers.
- `SchcAck` depends on `SchcFrProfile` and bit I/O helpers.
- `SchcAbort` depends on `SchcFrProfile` and bit I/O helpers.
- `SchcFragmentationConfig` depends on `SchcFrProfile`.
- `SchcEndpointConfig` is independent of the F/R engine except conceptually via the integration path.

```mermaid
classDiagram
    class SchcFrProfile {
        +ruleId
        +dTagBits
        +windowBits
        +fcnBits
        +rcsBits
        +windowSize
        +regularTileSizeBytes
        +l2WordBits
        +mode
        +retransmissionTimerMs
        +inactivityTimerMs
    }

    class SchcFragment {
        +getWindow()
        +getFcn()
        +getPayload()
        +toBytes()
        +fromBytes(frame, profile)
    }

    class SchcFragmenter {
        +fragment(schcPacket) List~SchcFragment~
        +fragmentsForMissing(window, fullBitmap) List~SchcFragment~
    }

    class SchcReassembler {
        +onFragment(fragment) ReassemblyResult
        +onAckRequest(req) ReassemblyResult
        +abort() void
    }

    class SchcAck {
        +getWindow()
        +isSuccess()
        +fullBitmap(profile) boolean[]
        +toBytes() byte[]
        +fromBytes(frame, profile) SchcAck
    }

    class SchcAbort {
        +senderAbort(profile) byte[]
        +receiverAbort(profile) byte[]
        +isAbort(frame, profile) boolean
    }

    class SchcCrc32 {
        +computeLong(data) long
        +compute(data) byte[]
    }

    SchcFragmenter --> SchcFrProfile
    SchcFragmenter --> SchcFragment
    SchcFragmenter --> SchcCrc32
    SchcReassembler --> SchcFrProfile
    SchcReassembler --> SchcFragment
    SchcReassembler --> SchcAck
    SchcReassembler --> SchcAbort
    SchcReassembler --> SchcCrc32
    SchcFragment --> SchcFrProfile
    SchcAck --> SchcFrProfile
    SchcAbort --> SchcFrProfile
```

**Diagram sources**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)
- [SchcCrc32.java:1-71](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java#L1-L71)
- [SchcFrProfile.java:1-200](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L200)

**Section sources**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)
- [SchcCrc32.java:1-71](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java#L1-L71)
- [SchcFrProfile.java:1-200](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L200)

## Performance Considerations
- **Memory layout**: The reassembler grows an internal byte buffer with doubling capacity; tile writes use direct array copies. This avoids per-tile object overhead but retains the full reconstructed packet until completion.
- **Bitmap storage**: Per-window boolean arrays are allocated lazily and cleared on abort. Memory usage scales with the number of concurrent windows tracked.
- **CRC computation**: RCS uses the optimized JVM CRC-32 implementation over the fully assembled packet plus All-1 tail bits once per successful finalization.
- **No background threads**: External timer ownership eliminates thread scheduling overhead and simplifies concurrency; callers must serialize access to one reassembler instance per packet.

[No sources needed since this section provides general guidance]

## Troubleshooting Guide

### Common Error Conditions
- **Null inputs**: Both fragmenter and reassembler throw `IllegalArgumentException` for null packets, fragments, profiles, or frames.
- **Too many windows**: The fragmenter rejects packets requiring more windows than `M` permits; the reassembler rejects fragments with a window exceeding `M`.
- **Invalid FCN**: Regular fragments with FCN ≥ `WINDOW_SIZE` are rejected.
- **Short regular tile**: Regular fragments shorter than `regularTileSizeBytes` are rejected.
- **Short All-1 payload**: All-1 fragments shorter than `rcsBits` are rejected.
- **ACK without bitmap**: Parsing a C=0 ACK without bitmap bits throws an exception.
- **Unknown window or bitmap size**: `fragmentsForMissing` rejects unknown windows or incorrect bitmap lengths.
- **NO_ACK misuse**: Calling bitmap retransmission or ACK methods in NO_ACK mode throws `UnsupportedOperationException`.

### Recovery Steps
- **RCS failure**: The reassembler transitions to `ABORTED`. Reset by creating a new reassembler instance for the next packet.
- **Inactivity timeout**: Call `abort()` to release state and force subsequent operations to `ABORTED`.
- **Mismatched RuleID**: Parsers reject foreign RuleIDs; verify that both endpoints use the same `SchcFrProfile.ruleId`.
- **Timer misconfiguration**: Set `retransmissionTimerMs` and `inactivityTimerMs` in the profile as hints only; ensure the upper layer actually starts and expires them.

**Section sources**
- [SchcFragmenter.java:60-140](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L60-L140)
- [SchcFragmenter.java:142-200](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L142-L200)
- [SchcReassembler.java:80-170](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L80-L170)
- [SchcReassembler.java:201-260](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L201-L260)
- [SchcAck.java:170-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L170-L214)
- [SchcFragment.java:140-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L140-L192)

## Conclusion
The SCHC fragmentation/reassembly engine provides a compact, thread-free implementation of RFC 8724 §§8–11 for jDLMS. It covers all three reliability modes, correct tile geometry, compressed bitmap handling, RCS CRC-32 validation, explicit abort frames, and externally managed timers. The transport integration layer adds a configurable fragmentation switch and reference endpoint configuration for IEC 62056-8-12 compatibility. Correct operation requires matching profiles across peers, proper timer management by the caller, and appropriate error handling for malformed or out-of-range inputs.

[No sources needed since this section summarizes without analyzing specific files]