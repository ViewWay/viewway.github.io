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

# SCHC 分片与重组引擎

<cite>
**本文引用的文件**   
- [SchcFragmenter.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java)
- [SchcReassembler.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java)
- [ReliabilityMode.java](file://src/main/java/org/openmuc/jdlms/schc/fr/ReliabilityMode.java)
- [SchcFrProfile.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java)
- [SchcFragment.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java)
- [SchcAck.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java)
- [SchcAckRequest.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAckRequest.java)
- [SchcAbort.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java)
- [SchcCrc32.java](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java)
- [ReassemblyResult.java](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyResult.java)
- [ReassemblyState.java](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyState.java)
- [FrBitReader.java](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitReader.java)
- [FrBitWriter.java](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitWriter.java)
- [SchcFrRoundTripTest.java](file://src/test/java/org/openmuc/jdlms/schc/fr/SchcFrRoundTripTest.java)
- [SchcFrControlMessageTest.java](file://src/test/java/org/openmuc/jdlms/schc/fr/SchcFrControlMessageTest.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考量](#性能考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：可靠性模式对照](#附录可靠性模式对照)

## 引言
本包实现 RFC 8724 §8–§11 的 SCHC（Static Context Header Compression）分片与重组能力，提供 GBT（General Block Transfer）之外的全新可靠传输路径。它面向 LPWAN 等低带宽、高丢包场景，将上层 SCHC 数据包切分为多个 L2 帧，并通过窗口化、位图 ACK、ACK-Request 和 Abort 机制保证可靠性。

与既有 DLMS/COSEM 大对象传输不同，SCHC FR 层不直接操作 COSEM PDU，而是以“完整 SCHC 字节序列”为输入输出，由上层负责规则匹配、上下文协商与调度。

## 项目结构
`org.openmuc.jdlms.schc.fr` 包按职责划分为四层：

| 层次 | 主要类 | 职责 |
|---|---|---|
| 配置层 | `SchcFrProfile`、`ReliabilityMode` | 定义 RuleID、DTag/W/FCN/RCS 位宽、窗口大小、L2 字长、计时器参数 |
| 数据单元层 | `SchcFragment`、`ReassemblyResult`、`ReassemblyState` | 表示单个分片、重组结果与状态 |
| 引擎层 | `SchcFragmenter`、`SchcReassembler` | 发送端分片与接收端重组状态机 |
| 控制帧层 | `SchcAck`、`SchcAckRequest`、`SchcAbort` | ACK、ACK-Request、Abort 三种控制消息 |
| 比特流层 | `FrBitReader`、`FrBitWriter`、`SchcCrc32` | MSB-first 比特读写与 CRC-32 RCS 校验 |

```mermaid
graph TB
    subgraph "配置"
        Profile["SchcFrProfile"]
        Mode["ReliabilityMode"]
    end

    subgraph "数据单元"
        Fragment["SchcFragment"]
        Result["ReassemblyResult"]
        State["ReassemblyState"]
    end

    subgraph "引擎"
        Fragmenter["SchcFragmenter"]
        Reassembler["SchcReassembler"]
    end

    subgraph "控制帧"
        Ack["SchcAck"]
        AckReq["SchcAckRequest"]
        Abort["SchcAbort"]
    end

    subgraph "底层工具"
        BitReader["FrBitReader"]
        BitWriter["FrBitWriter"]
        Crc32["SchcCrc32"]
    end

    Fragmenter --> Profile
    Reassembler --> Profile
    Fragmenter --> Fragment
    Reassembler --> Fragment
    Reassembler --> Result
    Result --> State
    Ack --> Profile
    AckReq --> Profile
    Abort --> Profile
    Fragment --> BitWriter
    Ack --> BitWriter
    AckReq --> BitWriter
    Abort --> BitWriter
    Reassembler --> Crc32
    Fragment --> BitReader
    Ack --> BitReader
    AckReq --> BitReader
    Abort --> BitReader
```

**图表来源**
- [SchcFrProfile.java:1-284](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L284)
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAckRequest.java:1-149](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAckRequest.java#L1-L149)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)
- [FrBitReader.java:1-137](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitReader.java#L1-L137)
- [FrBitWriter.java:1-159](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitWriter.java#L1-L159)
- [SchcCrc32.java:1-71](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java#L1-L71)

**章节来源**
- [SchcFrProfile.java:1-284](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L284)
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)

## 核心组件
- `SchcFrProfile`：不可变的 SCHC FR 规则描述，包含 RuleID、DTag/T、W/M、FCN/N、RCS/U、windowSize、regularTileSizeBytes、l2WordBits、mode、maxAckRequests、retransmissionTimerMs、inactivityTimerMs。构建时校验字段范围及模式约束。
- `SchcFragment`：一个 SCHC L2 帧对应的内存对象，封装 RuleID/DTag/W/FCN/payload，并提供序列化 `toBytes()` 与解析 `fromBytes()`。
- `SchcFragmenter`：发送端分片器，一次 `fragment(packet)` 生成完整有序分片列表；支持按位图重传缺失分片。
- `SchcReassembler`：接收端重组器，按 `onFragment` / `onAckRequest` 推进状态机，返回 `ReassemblyResult`。
- `SchcAck` / `SchcAckRequest` / `SchcAbort`：RFC 8724 定义的三种控制帧。
- `SchcCrc32`：RFC 8724 §7.3 的 CRC-32/ISCSI 多项式，用于 RCS 校验。
- `FrBitReader` / `FrBitWriter`：MSB-first 比特流读写，所有 SCHC FR 帧均右补零至字节边界。

**章节来源**
- [SchcFrProfile.java:1-284](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L284)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAckRequest.java:1-149](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAckRequest.java#L1-L149)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)
- [SchcCrc32.java:1-71](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java#L1-L71)
- [FrBitReader.java:1-137](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitReader.java#L1-L137)
- [FrBitWriter.java:1-159](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitWriter.java#L1-L159)

## 架构总览
SCHC FR 层是“无线程、无内部定时器”的状态机引擎。上层负责：
- 创建 `SchcFrProfile` 并区分不同 RuleID/DTag 流；
- 调用 `SchcFragmenter.fragment` 得到分片序列并发送；
- 在 All-1 之后启动重传定时器；
- 收到 ACK 后调用 `fragmentsForMissing(window, bitmap)` 重发；
- 对 `SchcReassembler.onFragment` / `onAckRequest` 的结果驱动上层行为；
- 超时或异常时调用 `abort()` 或构造 `SchcAbort`。

```mermaid
sequenceDiagram
    participant Upper as "上层应用"
    participant Frag as "SchcFragmenter"
    participant Link as "链路层"
    participant Reasm as "SchcReassembler"
    participant Timer as "上层定时器"

    Upper->>Frag: fragment(schcPacket)
    Frag-->>Upper: 有序分片列表
    loop 逐帧发送
        Upper->>Link: toBytes()
        Link-->>Reasm: onFragment(fragment)
        Reasm-->>Upper: ReassemblyResult
    end
    Upper->>Timer: 在 All-1 后启动重传定时器
    alt 收到失败 ACK
        Upper->>Frag: fragmentsForMissing(window, bitmap)
        Frag-->>Upper: 缺失分片
        Upper->>Link: 重发缺失分片
    else 定时器超时
        Upper->>Link: send(SchcAckRequest)
        Link-->>Reasm: onAckRequest(ackRequest)
        Reasm-->>Upper: 优先丢失窗口的 ACK
    end
    opt 严重错误
        Upper->>Link: send(SchcAbort)
        Reasm->>Reasm: abort()
    end
```

**图表来源**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcAckRequest.java:1-149](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAckRequest.java#L1-L149)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)

## 详细组件分析

### 配置与数据模型：`SchcFrProfile` 与 `SchcFragment`
`SchcFrProfile` 通过 Builder 强制约束：
- RuleID 0–255；
- DTag/T ∈ 0–8，W/M ∈ 0–7，FCN/N ∈ 1–8；
- RCS/U ∈ 8–32 且为 8 的倍数；
- NO_ACK 要求 M=0、windowSize=0；
- ACK_ON_ERROR / ACK_ALWAYS 要求 1 ≤ windowSize < 2^N；
- l2WordBits 固定为 8。

`SchcFragment` 保存 RuleID/DTag/W/FCN/payload 及其有效位长度，支持：
- `isAll0()` / `isAll1()` 判断标记分片；
- `toBytes()` 序列化 MSB-first 帧；
- `fromBytes()` 校验头长、RuleID、All-1 至少含 U 位。

```mermaid
classDiagram
    class SchcFrProfile {
        +int ruleId
        +int dTagBits
        +int windowBits
        +int fcnBits
        +int rcsBits
        +int windowSize
        +int regularTileSizeBytes
        +int l2WordBits
        +ReliabilityMode mode
        +int maxAckRequests
        +long retransmissionTimerMs
        +long inactivityTimerMs
        +builder()
        +allOneFcn()
        +hasWindowField()
    }

    class SchcFragment {
        -SchcFrProfile profile
        -int dTag
        -int window
        -int fcn
        -byte[] payload
        -int payloadBitLength
        +getWindow() int
        +getDTag() int
        +getFcn() int
        +getPayload() byte[]
        +getPayloadBitLength() int
        +isAll0() boolean
        +isAll1() boolean
        +toBytes() byte[]
        +fromBytes(frame, profile) SchcFragment
    }

    class ReliabilityMode {
        <<enumeration>>
        NO_ACK
        ACK_ON_ERROR
        ACK_ALWAYS
    }

    SchcFragment --> SchcFrProfile : "使用"
    SchcFrProfile --> ReliabilityMode : "选择模式"
```

**图表来源**
- [SchcFrProfile.java:1-284](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L284)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [ReliabilityMode.java:1-59](file://src/main/java/org/openmuc/jdlms/schc/fr/ReliabilityMode.java#L1-L59)

**章节来源**
- [SchcFrProfile.java:1-284](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFrProfile.java#L1-L284)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [ReliabilityMode.java:1-59](file://src/main/java/org/openmuc/jdlms/schc/fr/ReliabilityMode.java#L1-L59)

### 发送端分片器：`SchcFragmenter`
分片器根据模式生成瓦片几何：

- **NO_ACK**：无 W 字段，每普通瓦片等于 `regularTileSizeBytes`；FCN 从 2^N−2 递减模 2^N−1；最后一个非空尾片放在 All-1 中。
- **ACK_ON_ERROR / ACK_ALWAYS**：按 windowSize 分窗口；每个窗口内 FCN 从 windowSize−1 递减；最后一块短于或等于瓦片大小的数据进入 All-1。

关键行为：
- `fragment(packet)` 缓存分片列表、按 (window, FCN) 索引映射，便于后续按位图重传；
- `fragmentsForMissing(window, fullBitmap)` 按 FCN 降序返回缺失瓦片，并在末窗口追加 All-1，使丢失的收尾帧也能恢复；
- 若 packet 需要窗口数超出 M 位范围，抛出非法参数异常。

时间复杂度：
- 分片：O(L)，L 为输入字节数；
- 按位图重传：O(W)，W = windowSize。

空间复杂度：
- 缓存 O(L + W)。

```mermaid
flowchart TD
    Start(["开始 fragment"]) --> CheckNull["检查输入是否为空"]
    CheckNull --> ComputeTiles["计算瓦片数量<br/>lastWindow 与 regulars"]
    ComputeTiles --> ModeCheck{"模式？"}
    ModeCheck -->|NO_ACK| NoAck["单窗口<br/>FCN 从 2^N-2 递减"]
    ModeCheck -->|ACK_ON_ERROR/ACK_ALWAYS| Windowed["按 windowSize 划分窗口<br/>FCN 从 WINDOW_SIZE-1 递减"]
    NoAck --> AddRegulars["添加普通瓦片"]
    Windowed --> AddRegulars
    AddRegulars --> AddAll1["添加 All-1 尾片"]
    AddAll1 --> Cache["缓存分片列表与 byWindowAndFcn"]
    Cache --> Return(["返回有序分片列表"])
```

**图表来源**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)

**章节来源**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)

### 接收端重组器：`SchcReassembler`
重组器维护以下状态：
- 位图集合 `bitmaps[window]`；
- 已组装缓冲区 `buf` 与已用长度 `bufUsed`；
- All-1 相关状态：是否出现、所属窗口、偏移、RCS、尾部载荷与位数；
- `finalized` 与 `aborted` 终止标志。

处理流程：
1. 已中止则返回 `ABORTED`；
2. 已完成时忽略重复分片，可能返回最终窗口成功 ACK；
3. NO_ACK 模式下直接按到达顺序拼接普通瓦片，All-1 完成重组；
4. 有 ACK 的模式下按窗口+FCN 插入瓦片，窗口结束时根据缺失情况产生 C=0 位图 ACK；
5. 收到 All-1 后拼接尾部载荷，计算 RCS 并校验；
6. 校验失败或显式 `abort()` 进入 `ABORTED`。

```mermaid
stateDiagram-v2
    [*] --> 初始
    初始 --> IN_PROGRESS : "收到普通/All-0 分片"
    IN_PROGRESS --> IN_PROGRESS : "继续接收分片"
    IN_PROGRESS --> WINDOW_LOST_TILES : "窗口结束且存在缺失"
    WINDOW_LOST_TILES --> IN_PROGRESS : "收到缺失分片"
    IN_PROGRESS --> COMPLETE : "All-1 到达且 RCS 校验通过"
    COMPLETE --> ABORTED : "RCS 失败或调用 abort()"
    IN_PROGRESS --> ABORTED : "调用 abort()"
    WINDOW_LOST_TILES --> ABORTED : "调用 abort()"
```

**图表来源**
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [ReassemblyState.java:1-48](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyState.java#L1-L48)
- [ReassemblyResult.java:1-52](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyResult.java#L1-L52)

**章节来源**
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [ReassemblyState.java:1-48](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyState.java#L1-L48)
- [ReassemblyResult.java:1-52](file://src/main/java/org/openmuc/jdlms/schc/fr/ReassemblyResult.java#L1-L52)

### 控制帧：ACK、ACK-Request、Abort
- **`SchcAck`**：Wire 格式 RuleID/DTag/W/C/Compressed Bitmap。成功 ACK（C=1）不含位图；失败 ACK（C=0）携带压缩位图，末尾多余 1 被裁剪，接收方可重建完整 WINDOW_SIZE 位图。
- **`SchcAckRequest`**：RuleID/DTag/W/FCN=0，无载荷；与 All-0 分片在比特层面等价，需上层上下文区分。
- **`SchcAbort`**：提供发送端 Abort 与接收端 Abort 两种帧，并提供 `isAbort` / `isSenderAbort` / `isReceiverAbort` 检测器。发送端 Abort 仅含零填充；接收端 Abort 在 C=1 后用 1 填充到 L2 字边界并追加一个全 1 字。

```mermaid
classDiagram
    class SchcAck {
        -SchcFrProfile profile
        -int dTag
        -int window
        -boolean success
        -boolean[] compressedBitmap
        +getWindow() int
        +getDTag() int
        +isSuccess() boolean
        +fullBitmap(profile) boolean[]
        +toBytes() byte[]
        +fromBytes(frame, profile) SchcAck
        +successAck(profile, window)
        +failureAck(profile, window, fullBitmap)
    }

    class SchcAckRequest {
        -SchcFrProfile profile
        -int dTag
        -int window
        +create(profile, window) SchcAckRequest
        +getWindow() int
        +getDTag() int
        +toBytes() byte[]
        +fromBytes(frame, profile) SchcAckRequest
    }

    class SchcAbort {
        +senderAbort(profile) byte[]
        +receiverAbort(profile) byte[]
        +isAbort(frame, profile) boolean
        +isSenderAbort(frame, profile) boolean
        +isReceiverAbort(frame, profile) boolean
    }

    SchcAck --> SchcFrProfile : "使用"
    SchcAckRequest --> SchcFrProfile : "使用"
    SchcAbort --> SchcFrProfile : "使用"
```

**图表来源**
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAckRequest.java:1-149](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAckRequest.java#L1-L149)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)

**章节来源**
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAckRequest.java:1-149](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAckRequest.java#L1-L149)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)

### 比特流与 CRC：`FrBitReader`、`FrBitWriter`、`SchcCrc32`
- `FrBitWriter`：MSB-first 写入，`toByteArray()` 右补零至字节边界；`writeBits(byte[], nBits)` 只取前 nBits。
- `FrBitReader`：MSB-first 读取，提供 `readBit()`、`readUnsignedInt(nBits)`、`readBits(nBits)`。
- `SchcCrc32`：基于 Java `CRC32`，多项式为 0xEDB88320，返回 MSB-first 四字节形式，符合 RFC 8724 §7.3 默认 U=32。

**章节来源**
- [FrBitReader.java:1-137](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitReader.java#L1-L137)
- [FrBitWriter.java:1-159](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitWriter.java#L1-L159)
- [SchcCrc32.java:1-71](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcCrc32.java#L1-L71)

## 依赖关系分析
- `SchcFragmenter` 依赖 `SchcFrProfile` 与 `SchcFragment`，并通过 `byWindowAndFcn` 哈希表维护窗口内 FCN→分片映射。
- `SchcReassembler` 依赖 `SchcFrProfile`、`SchcFragment`、`SchcAck`、`SchcAckRequest`、`SchcCrc32` 以及 `ReassemblyResult` / `ReassemblyState`。
- 所有控制帧都依赖 `FrBitWriter` / `FrBitReader` 进行字节级序列化与解析。
- 包内没有外部协议依赖；CRC 使用 JDK 内置 `java.util.zip.CRC32`。

```mermaid
graph LR
    SchcFragmenter --> SchcFrProfile
    SchcFragmenter --> SchcFragment
    SchcReassembler --> SchcFrProfile
    SchcReassembler --> SchcFragment
    SchcReassembler --> SchcAck
    SchcReassembler --> SchcAckRequest
    SchcReassembler --> SchcCrc32
    SchcReassembler --> ReassemblyResult
    SchcFragment --> FrBitWriter
    SchcAck --> FrBitWriter
    SchcAckRequest --> FrBitWriter
    SchcAbort --> FrBitWriter
    SchcFragment --> FrBitReader
    SchcAck --> FrBitReader
    SchcAckRequest --> FrBitReader
    SchcAbort --> FrBitReader
```

**图表来源**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAckRequest.java:1-149](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAckRequest.java#L1-L149)
- [SchcAbort.java:1-203](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAbort.java#L1-L203)
- [FrBitReader.java:1-137](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitReader.java#L1-L137)
- [FrBitWriter.java:1-159](file://src/main/java/org/openmuc/jdlms/schc/fr/FrBitWriter.java#L1-L159)

**章节来源**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)

## 性能考量
- 分片与重组均为线性扫描，无递归、无额外缓冲复制热点；分片器缓存当前包的瓦片映射，避免重复解析。
- `SchcReassembler` 使用可变 `byte[] buf` 复用数组，仅在扩容时重新分配，适合连续小包重组。
- CRC 计算委托给 JDK `CRC32`，JVM 通常提供硬件加速。
- 未引入线程与内部定时器，避免锁竞争与调度开销；上层可针对多流独立管理实例与定时器。
- 注意：NO_ACK 模式不提供位图重传，依赖上层超时策略；ACK_ON_ERROR 仅在窗口结束或 ACK-Request 时产生 ACK，可降低控制帧开销；ACK_ALWAYS 最严格但控制开销最大。

## 故障排查指南
常见异常与诊断要点：

| 现象 | 可能原因 | 建议排查 |
|---|---|---|
| 构造分片器时抛异常 | `profile` 为空 | 检查上层是否传入有效 `SchcFrProfile` |
| `fragment` 抛非法参数 | 包需要窗口数超过 M 位范围，或无 W 字段却有多窗口 | 增大 `windowBits` 或减小 `regularTileSizeBytes` |
| `fragmentsForMissing` 抛非法参数 | 位图长度不等于 windowSize，或窗口号不在 0..lastWindow | 核对 ACK 中的 window 与 `fullBitmap` 长度 |
| `fromBytes` 报帧太短 | 头部位宽大于实际帧长 | 检查 RuleID/DTag/W/FCN/RCS 配置与对方编码 |
| All-1 报载荷不足 | All-1 帧缺少 U 位 RCS | 检查链路层是否截断最后一帧 |
| 重组结果为 `ABORTED` | RCS 不匹配或显式 `abort()` | 检查数据完整性、CRC 配置、上层是否过早中止 |
| 重组结果为 `WINDOW_LOST_TILES` | 窗口结束仍有缺失 | 按 `pendingAck.fullBitmap()` 重传缺失瓦片 |
| ACK-Request 返回窗口 0 | 尚未收到任何瓦片 | 确认首包是否到达，或检查 RuleID/DTag 是否一致 |
| 无法区分 ACK-Request 与 All-0 | 两者比特相同 | 上层应依据发送/接收方向与上下文判断 |

**章节来源**
- [SchcFragmenter.java:1-235](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragmenter.java#L1-L235)
- [SchcReassembler.java:1-471](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcReassembler.java#L1-L471)
- [SchcFragment.java:1-192](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcFragment.java#L1-L192)
- [SchcAck.java:1-214](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAck.java#L1-L214)
- [SchcAckRequest.java:1-149](file://src/main/java/org/openmuc/jdlms/schc/fr/SchcAckRequest.java#L1-L149)

## 结论
`org.openmuc.jdlms.schc.fr` 提供了完整、可验证的 RFC 8724 SCHC 分片与重组实现。它以无线程、无内部定时器的状态机设计，把可靠性责任交给上层定时器与调度器，同时通过三种可靠性模式覆盖单向传输、按需 ACK 与严格握手三种 LPWAN 典型场景。配合测试用例中的往返、丢失恢复、控制帧格式与 CRC 向量验证，该包可作为 GBT 之外的可靠 SCHC 传输路径被上层集成。

## 附录：可靠性模式对照
| 模式 | 窗口 | ACK 行为 | 适用场景 |
|---|---|---|---|
| `NO_ACK` | 无窗口，M=0 | 从不产生 ACK | 极低开销、上层容忍丢包或依赖更高层可靠 |
| `ACK_ON_ERROR` | 固定窗口 | 仅在窗口结束缺失、All-1 到达或 ACK-Request 时返回 C=0 位图 ACK | LPWAN 常用折中 |
| `ACK_ALWAYS` | 固定窗口 | 每个窗口关闭即返回 ACK，ACK-Request 触发重传 | 高可靠、低吞吐场景 |

**章节来源**
- [ReliabilityMode.java:1-59](file://src/main/java/org/openmuc/jdlms/schc/fr/ReliabilityMode.java#L1-L59)
- [SchcFrRoundTripTest.java:1-403](file://src/test/java/org/openmuc/jdlms/schc/fr/SchcFrRoundTripTest.java#L1-L403)
- [SchcFrControlMessageTest.java:1-281](file://src/test/java/org/openmuc/jdlms/schc/fr/SchcFrControlMessageTest.java#L1-L281)