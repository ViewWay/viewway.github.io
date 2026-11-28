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

# 新 APDU 字节测试与 Wire Format 校验

<cite>
**本文引用的文件**   
- [NewApduGoldenBytesTest.java](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java)
- [MalformedPduMatrixTest.java](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java)
- [HdlcLayerTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java)
- [HdlcDispatcherTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java)
- [HdlcMessageQueueTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java)
- [DataDirectoryConcurrencyTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryConcurrencyTest.java)
- [ServerHdlcInvalidFrameTest.java](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java)
- [cosem.asn](file://asn1/cosem/cosem.asn)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [General_Block_Transfer.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java)
- [Key_Info.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Key_Info.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [PduHelper.java](file://src/main/java/org/openmuc/jdlms/internal/PduHelper.java)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [HdlcDispatcher.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java)
- [HdlcMessageQueue.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueue.java)
</cite>

## 更新摘要
**变更内容**   
- 新增 MalformedPduMatrixTest，对 COSEMpdu.decode 注入超长短长度、截断 GET、非法 CHOICE 标签、空负载、单字节输入与深度达 64 的嵌套输入，并断言干净抛出 IOException，而不是挂起、无界分配或运行时崩溃。
- 新增 HdlcLayerTest，覆盖 RR 帧不推进接收序号、I 帧推进接收序号、分段服务器帧确认、重传窗口与超时等 HDLC 行为，其中部分重传用例标记为 M5 未完成。
- 新增 HdlcDispatcherTest，验证物理链路维度的连接缓存、关闭后驱逐、驱逐回调只触发一次以及不同物理链路独立缓存。
- 新增 HdlcMessageQueueTest，覆盖容量扩容、跨序列号回绕的 clearTil、仅清除已确认帧、虚假 N(R) 保护、队头未确认时不清除以及发送窗口满时的超时。
- 新增 DataDirectoryConcurrencyTest，使用多线程并发访问多个逻辑设备、建立与销毁连接，断言无死锁、无丢失操作且调用计数正确。
- 新增 ServerHdlcInvalidFrameTest，覆盖服务端 HDLC 层对未定义控制字段的 FRMR 响应、FCS 错误静默丢弃、无效帧回调区分 reject reason，以及旧版三参数解码器的静默丢弃行为。
- 在现有 NewApduGoldenBytesTest 中保留 general-block-transfer、Key-Info CHOICE 与 Conformance bit 断言，并将其作为 wire-format 与恶意输入鲁棒性两类测试的共同基线。

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本页面聚焦于 JUnit 5 测试类 `NewApduGoldenBytesTest`，它作为 DLMS Green Book 第 10 版新增 COSEM PDU choice 的权威 wire-format 参考；同时纳入本次新增的约 94 个测试，包括 MalformedPduMatrixTest 对 COSEMpdu.decode 的恶意输入矩阵，以及 HdlcLayer、HdlcDispatcher、HdlcMessageQueue、DataDirectoryConcurrency 和 ServerHdlcInvalidFrame 等覆盖重传、窗口、BCD/BigInteger、并发与无效帧场景的用例。这些测试共同构成“规范 → 生成器 → 运行时编解码 → 协议层行为 → 并发与安全边界”的回归保障。

**更新**  
新增 MalformedPduMatrixTest 与 HDLC 层、数据目录并发及服务端无效帧测试，使文档从单纯的黄金字节校验扩展到 PDU 解析鲁棒性与会话层可靠性。

## 项目结构定位
`NewApduGoldenBytesTest` 位于内部实现层的单元测试包下，属于 wire-format 回归用例；新增的 MalformedPduMatrixTest、Hdlc* 测试与 DataDirectoryConcurrencyTest、ServerHdlcInvalidFrameTest 分别覆盖 ASN.1 解码安全边界、HDLC 会话层行为、服务端帧有效性以及服务器端数据目录并发。

```mermaid
graph TB
    ASN["ASN.1 定义<br/>cosem.asn"] --> GEN["Java 生成代码<br/>COSEMpdu.java / General_Block_Transfer.java"]
    GEN --> WIRE["Wire-format 测试<br/>NewApduGoldenBytesTest.java"]
    GEN --> DECODE["PDU 解码器<br/>COSEMpdu.decode"]
    DECODE --> MAL["恶意输入矩阵<br/>MalformedPduMatrixTest.java"]
    WIRE --> RUNTIME["运行时编解码<br/>APdu.java / DataConverter.java / PduHelper.java"]
    RUNTIME --> HDLC["HDLC 会话层<br/>HdlcLayer.java / HdlcDispatcher.java / HdlcMessageQueue.java"]
    HDLC --> HT["HDLC 行为测试<br/>HdlcLayerTest.java / HdlcDispatcherTest.java / HdlcMessageQueueTest.java"]
    RUNTIME --> SERVER["服务端行为<br/>ServerHdlcInvalidFrameTest.java"]
    RUNTIME --> CONC["并发数据目录<br/>DataDirectoryConcurrencyTest.java"]
```

**图表来源**
- [cosem.asn:80-90](file://asn1/cosem/cosem.asn#L80-L90)
- [COSEMpdu.java:77-84](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L77-L84)
- [General_Block_Transfer.java:34-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L34-L115)
- [NewApduGoldenBytesTest.java:27-215](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L27-L215)
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)
- [HdlcLayer.java:1-80](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L80)
- [HdlcDispatcher.java:1-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L1-L120)
- [HdlcMessageQueue.java:1-120](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueue.java#L1-L120)

**章节来源**
- [NewApduGoldenBytesTest.java:27-215](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L27-L215)
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcDispatcherTest.java:1-140](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L140)
- [HdlcMessageQueueTest.java:1-120](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L120)
- [DataDirectoryConcurrencyTest.java:1-195](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryConcurrencyTest.java#L1-L195)
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)

## 核心组件
- **Wire-format 黄金字节测试**：通过构造具体 COSEM PDU，调用 A-XDR 编码器得到字节数组，断言首字节标签，再经 A-XDR 解码器进行往返解码，断言 choice 索引与被携带字段。
- **恶意输入鲁棒性测试**：MalformedPduMatrixTest 向 COSEMpdu.decode 注入超长短长度、截断 GET、非法 CHOICE 标签、空负载、单字节输入与深度达 64 的嵌套，断言必须抛出 IOException。
- **HDLC 会话层测试**：HdlcLayerTest 覆盖 RR/I 帧序号语义、分段确认、重传与窗口；HdlcDispatcherTest 覆盖物理链路连接缓存；HdlcMessageQueueTest 覆盖队列容量、序列回绕与超时。
- **服务端 HDLC 帧有效性测试**：ServerHdlcInvalidFrameTest 覆盖未定义控制字段的 FRMR、FCS 错误静默丢弃与无效帧回调。
- **并发数据目录测试**：DataDirectoryConcurrencyTest 模拟多线程访问多个逻辑设备与连接增删，断言无死锁与正确调用计数。
- **ASN.1 契约与生成代码**：COSEMpdu 顶层 CHOICE 声明 data-notification 与 general-* 系列 PDU 的标签；General_Block_Transfer 包含 block_control、block_number、block_number_ack 与 block_data。
- **兼容性位段**：ConformanceSetting 与 ConformanceSettingConverter 用于将 Java 枚举映射为 conformance block 字节，测试覆盖 Table 77 的新条目，包括 GENERAL_BLOCK_TRANSFER。

**更新**  
新增 MalformedPduMatrixTest、HdlcLayerTest、HdlcDispatcherTest、HdlcMessageQueueTest、DataDirectoryConcurrencyTest 与 ServerHdlcInvalidFrameTest，使核心组件从 wire-format 扩展至协议层鲁棒性与并发安全性。

**章节来源**
- [NewApduGoldenBytesTest.java:27-215](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L27-L215)
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcDispatcherTest.java:1-140](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L140)
- [HdlcMessageQueueTest.java:1-120](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L120)
- [DataDirectoryConcurrencyTest.java:1-195](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryConcurrencyTest.java#L1-L195)
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)
- [cosem.asn:80-90](file://asn1/cosem/cosem.asn#L80-L90)
- [COSEMpdu.java:77-84](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L77-L84)
- [General_Block_Transfer.java:34-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L34-L115)
- [ConformanceSetting.java:30-40](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L30-L40)

## 架构总览
测试驱动的流程可概括为三类：
1. 构造 PDU → 编码 → 断言首字节 → 解码 → 断择 choice 与字段。
2. 构造恶意输入 → 调用 COSEMpdu.decode → 断言抛出 IOException。
3. 构造 HDLC 帧/队列/连接 → 断言序号、重传、窗口、并发与无效帧处理。

```mermaid
sequenceDiagram
    participant T as "测试用例"
    participant GBT as "General_Block_Transfer"
    participant C as "COSEMpdu"
    participant E as "A-XDR 编码器"
    participant D as "A-XDR 解码器"
    participant A as "APdu(运行时)"
    participant H as "HDLC 层"
    participant Q as "HdlcMessageQueue"

    T->>GBT: "设置 block_control, block_number, block_number_ack, block_data"
    T->>C: "setgeneral_block_transfer(GBT)"
    T->>E: "调用 encode(COSEMpdu)"
    E-->>T: "返回字节数组"
    T->>T: "断言 encoded[0] == 0xE0"
    T->>D: "构造 COSEMpdu 并 decode(encoded)"
    D-->>T: "返回解码后的 COSEMpdu"
    T->>T: "断言 getChoiceIndex() == GENERAL_BLOCK_TRANSFER"

    T->>C: "decode(恶意输入)"
    C-->>T: "抛出 IOException"

    T->>H: "发送 I 帧 / 接收 RR 帧"
    H->>Q: "offerMessage / clearTil"
    Q-->>H: "窗口状态 / 超时 / 已确认帧数"
```

**图表来源**
- [NewApduGoldenBytesTest.java:148-171](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L148-L171)
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcMessageQueueTest.java:1-120](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L120)

## 详细组件分析

### 黄金字节测试类 NewApduGoldenBytesTest
该类是 wire-format 的权威测试层，职责包括：
- 对每种新增 COSEM PDU choice 构造最小但有效的负载，断言编码后首字节与 Green Book 表格一致。
- 对每个 choice 执行 round-trip 解码，断言 choice 索引及关键字段。
- 对 Key-Info CHOICE（identified-key / wrapped-key）做往返断言，确保 choice 分支与嵌套字段不丢失。
- 校验 ConformanceSetting 到 conformance block 字节的映射是否覆盖 Table 77 新增项，包括 GENERAL_BLOCK_TRANSFER。

**更新**  
保留 generalBlockTransferTagIs224 测试方法，继续验证 general-block-transfer 的首字节 `0xE0`、choice 索引、block_number 与 block_data 往返结果，并与恶意输入鲁棒性测试形成互补。

```mermaid
flowchart TD
    Start(["测试开始"]) --> Build["构造具体 COSEM PDU"]
    Build --> Encode["A-XDR 编码为字节数组"]
    Encode --> TagCheck{"首字节等于预期标签?"}
    TagCheck -->|否| Fail["测试失败"]
    TagCheck -->|是| Decode["A-XDR 解码回 COSEMpdu"]
    Decode --> ChoiceCheck{"choice 索引正确?"}
    ChoiceCheck -->|否| Fail
    ChoiceCheck --> FieldCheck["断言关键子字段"]
    FieldCheck --> RoundTripOk["往返成功"]
    RoundTripOk --> End(["测试结束"])
    Fail --> End
```

**图表来源**
- [NewApduGoldenBytesTest.java:27-60](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L27-L60)
- [NewApduGoldenBytesTest.java:148-171](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L148-L171)
- [NewApduGoldenBytesTest.java:171-215](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L171-L215)

**章节来源**
- [NewApduGoldenBytesTest.java:27-215](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L27-L215)

### 恶意输入矩阵 MalformedPduMatrixTest
该测试覆盖 COSEMpdu.decode 的健壮性，输入包括：
- OVERSIZED_SHORT_LENGTH：tag=0x0F、len=0x10，但只有 1 字节负载。
- TRUNCATED_GET_REQUEST：GET_Request 主体被截断。
- ILLEGAL_TAG：CHOICE 中没有 tag=0x55 的分支。
- EMPTY：空输入。
- SINGLE_BYTE：只有 data-notification 标签，没有长度与负载。
- DEEP_NESTING：深度达 64 的嵌套结构，由多个 tag=0x02、length=0x01 包裹最内层 data-notification。

两个参数化用例分别断言：
- pdu.decode 抛出 Exception。
- 不能抛出 RuntimeException，必须抛出 IOException，避免挂起、无界分配或无关运行时崩溃。

**更新**  
这是本次新增测试中与“wire format 校验”直接相关的鲁棒性扩展：它不仅保证合法 wire format 可往返，还保证非法 wire format 能干净失败。

```mermaid
flowchart TD
    Cases["恶意输入集合<br/>超长短长度 / 截断 / 非法标签 / 空 / 单字节 / 深度嵌套"] --> Decode["COSEMpdu.decode"]
    Decode --> IO{"抛出 IOException ?"}
    IO -->|是| Clean["干净拒绝"]
    IO -->|否| Crash["断言失败：不应抛出 RuntimeException"]
```

**图表来源**
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)

**章节来源**
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)

### HDLC 层行为测试：HdlcLayerTest、HdlcDispatcherTest、HdlcMessageQueueTest
HdlcLayerTest 覆盖客户端 HDLC 层的关键行为：
- RR 帧只确认 I 帧，不推进接收序号。
- I 帧接收推进接收序号，下一帧 piggyback N(R)。
- 分段服务器帧立即以 RR 确认。
- 重传与超时逻辑存在，但部分用例因 M5 中断代理工作而 Disabled。

HdlcDispatcherTest 覆盖基于物理链路的连接缓存：
- 相同物理链路复用连接。
- 物理层关闭后连接从缓存驱逐。
- 驱逐回调只触发一次。
- 不同物理链路独立缓存。

HdlcMessageQueueTest 覆盖 HDLC 发送队列：
- resize 扩容并保留缓冲帧。
- clearTil 支持序列号模 8 回绕。
- 仅移除已确认帧。
- 虚假 N(R) 不会清空队头。
- 队头未确认时不清除。
- 窗口满时 offerMessage 超时抛出 IOException。

**更新**  
这些测试将 wire-format 校验从纯字节层扩展到 HDLC 会话层与消息队列，确保分块传输与长报文在真实协议语义下也能稳定运行。

```mermaid
flowchart TD
    Frame["HDLC 帧 / 队列操作"] --> Layer["HdlcLayer"]
    Frame --> Queue["HdlcMessageQueue"]
    Layer --> Dispatcher["HdlcDispatcher"]
    Layer --> Check["序号 / 窗口 / 重传断言"]
    Queue --> Check
    Dispatcher --> Cache["物理链路连接缓存"]
```

**图表来源**
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcDispatcherTest.java:1-140](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L140)
- [HdlcMessageQueueTest.java:1-120](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L120)

**章节来源**
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcDispatcherTest.java:1-140](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L140)
- [HdlcMessageQueueTest.java:1-120](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L120)

### 服务端 HDLC 无效帧测试：ServerHdlcInvalidFrameTest
该测试覆盖服务端 HDLC 层对无效帧的处理：
- 未定义控制字段的帧会触发 AssociationShutdownException，并返回 FRMR，信息字段中包含被拒绝的控制字段。
- FCS 错误帧应被静默丢弃，不产生 FRMR。
- InvalidFrameHandler 可区分带 reject reason 与不带 reject reason 的无效帧。
- 旧版三参数 HdlcMessageDecoder.decode 仍保持静默丢弃无效帧的行为。

**更新**  
该测试补充了服务端侧的 wire-format 与帧格式鲁棒性，与 MalformedPduMatrixTest 的客户端/通用解码鲁棒性形成对称。

```mermaid
flowchart TD
    Input["HDLC 输入流"] --> Decoder["HdlcMessageDecoder"]
    Decoder --> Valid["有效帧 → 上层交付"]
    Decoder --> FcsError["FCS 错误 → 静默丢弃"]
    Decoder --> Undefined["未定义控制字段 → FRMR + 关闭"]
    Decoder --> Handler["InvalidFrameHandler 回调"]
```

**图表来源**
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)

**章节来源**
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)

### 并发数据目录测试：DataDirectoryConcurrencyTest
该测试验证服务器端数据目录在多线程下的稳定性：
- 注册两个逻辑设备，每个提供带 marker 值的 AttributeAccessor。
- 多线程并发读取不同逻辑设备的属性，断言返回值与逻辑设备 ID 对应。
- 并发添加、查询、删除连接，断言无死锁、无丢失操作。
- 最终断言每个 accessor 的 invocationCounter 符合预期。

**更新**  
该测试说明 wire-format 与协议层测试之外，服务器端数据目录也必须具备并发安全性，否则高层 APDU 往返可能在并发场景下出现隐式退化。

```mermaid
flowchart TD
    Threads["多线程任务"] --> Dir["DataDirectoryImpl"]
    Dir --> LD1["逻辑设备 1"]
    Dir --> LD2["逻辑设备 2"]
    Dir --> Conn["连接增删"]
    Threads --> Assert["断言无死锁 / 无丢失 / 调用计数正确"]
```

**图表来源**
- [DataDirectoryConcurrencyTest.java:1-195](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryConcurrencyTest.java#L1-L195)

**章节来源**
- [DataDirectoryConcurrencyTest.java:1-195](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryConcurrencyTest.java#L1-L195)

### ASN.1 契约：COSEMpdu 顶层 CHOICE 与 General_Block_Transfer
ASN.1 定义了 COSEMpdu 的所有 PDU choice 及其标签，其中新增部分包括：
- data-notification 标签 15
- general-glo-ciphering 标签 219
- general-ded-ciphering 标签 220
- general-ciphering 标签 221
- general-signing 标签 223
- general-block-transfer 标签 224

General_Block_Transfer 类型包含：
- block_control：AxdrBitString，表示分块控制位
- block_number：Unsigned32，当前块编号
- block_number_ack：Unsigned32，确认块编号
- block_data：AxdrOctetString，块数据载荷

这些标签由测试直接断言，从而保证 ASN.1 定义与 Java 生成代码保持一致。

```mermaid
classDiagram
    class COSEMpdu {
        +getChoiceIndex()
        +setdata_notification(...)
        +setgeneral_glo_ciphering(...)
        +setgeneral_ded_ciphering(...)
        +setgeneral_ciphering(...)
        +setgeneral_signing(...)
        +setgeneral_block_transfer(...)
        +encode(output)
        +decode(input)
    }
    class General_Block_Transfer {
        +block_control
        +block_number
        +block_number_ack
        +block_data
        +encode(output)
        +decode(input)
    }
    COSEMpdu --> General_Block_Transfer : "GENERAL_BLOCK_TRANSFER"
```

**图表来源**
- [cosem.asn:80-90](file://asn1/cosem/cosem.asn#L80-L90)
- [COSEMpdu.java:77-84](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L77-L84)
- [General_Block_Transfer.java:34-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L34-L115)

**章节来源**
- [cosem.asn:80-90](file://asn1/cosem/cosem.asn#L80-L90)
- [COSEMpdu.java:77-84](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L77-L84)
- [General_Block_Transfer.java:34-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L34-L115)

### Key-Info CHOICE 往返断言
测试专门构造 identified-key，并通过 key_info.setValue(...) 设置到 General_Ciphering，随后解码并断言：
- key_info.choice 为 IDENTIFIED_KEY
- key_id 值与输入一致

这保证了 Key-Info 的 CHOICE 分支在编码/解码过程中未被误写或丢弃。

```mermaid
sequenceDiagram
    participant T as "测试"
    participant CI as "Identified_Key"
    participant KI as "Key_Info"
    participant GC as "General_Ciphering"
    participant CT as "COSEMpdu"

    T->>CI: "创建 Identified_Key(key_id=2)"
    T->>KI: "setidentified_key(CI)"
    T->>GC: "设置 transaction_id, system titles, key_info, ciphered_content"
    T->>CT: "setgeneral_ciphering(GC)"
    T->>CT: "encode()"
    T->>CT: "decode()"
    T->>KI: "断言 getChoiceIndex() == IDENTIFIED_KEY"
```

**图表来源**
- [NewApduGoldenBytesTest.java:172-200](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L172-L200)
- [Key_Info.java:39-40](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Key_Info.java#L39-L40)
- [Key_Info.java:102-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Key_Info.java#L102-L109)

**章节来源**
- [NewApduGoldenBytesTest.java:172-200](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L172-L200)
- [Key_Info.java:39-40](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Key_Info.java#L39-L40)
- [Key_Info.java:102-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Key_Info.java#L102-L109)

### Conformance Setting 与 Table 77 覆盖
测试不仅检查 wire-format 标签，还断言 ConformanceSetting 到 conformance block 字节的映射覆盖了 Green Book Table 77 的新增能力位，例如：
- GENERAL_PROTECTION
- GENERAL_BLOCK_TRANSFER
- DELTA_VALUE_ENCODING
- MULTIPLE_REFERENCES
- INFORMATION_REPORT
- DATA_NOTIFICATION
- ACCESS

这确保上层协商能力与新增 PDU 的可用性一致。

**更新**  
保留 GENERAL_BLOCK_TRANSFER 对应 conformance byte 位置 `0x20` 的断言，使 general-block-transfer 的能力位与其他新增 PDU 能力位在测试中得到统一覆盖。

```mermaid
flowchart TD
    S["ConformanceSetting 枚举"] --> M["ConformanceSettingConverter 映射"]
    M --> B["Conformance Block 字节"]
    B --> V["测试断言各 byte 位"]
    V --> GBT["GENERAL_BLOCK_TRANSFER → 0x20"]
```

**图表来源**
- [ConformanceSetting.java:30-40](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L30-L40)
- [NewApduGoldenBytesTest.java:199-215](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L199-L215)

**章节来源**
- [ConformanceSetting.java:30-40](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L30-L40)
- [NewApduGoldenBytesTest.java:199-215](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L199-L215)

## 依赖关系分析
测试依赖链如下：
- 测试 → COSEMpdu（生成代码）→ ASN.1 定义
- 测试 → General_Block_Transfer（生成代码）→ ASN.1 定义
- 测试 → Data/Notification_Body/AxdrOctetString/AxdrBitString 等类型
- 运行时代码 → APdu 解析 ACSE/COSEM 分层，并根据 choice 判断是否加密
- DataConverter 处理 Data 对象与 COSEM Data 之间的转换
- PduHelper 统一提取 invoke-id 等通用字段
- HDLC 层 → HdlcConnection、HdlcFrame、HdlcMessageQueue、HdlcDispatcher
- 服务端测试 → ServerHdlcSessionLayer、HdlcMessageDecoder、FrameRejectReason

**更新**  
新增 MalformedPduMatrixTest、HdlcLayerTest、HdlcDispatcherTest、HdlcMessageQueueTest、DataDirectoryConcurrencyTest 与 ServerHdlcInvalidFrameTest，使依赖链从 wire-format 扩展至协议层、服务端帧处理与并发数据目录。

```mermaid
graph LR
    TEST["NewApduGoldenBytesTest"] --> CPDU["COSEMpdu.java"]
    TEST --> GBT["General_Block_Transfer.java"]
    TEST --> TYPES["AxdrOctetString / AxdrBitString / Unsigned32"]
    MAL["MalformedPduMatrixTest"] --> CPDU
    HT["HdlcLayerTest / HdlcDispatcherTest / HdlcMessageQueueTest"] --> HL["HdlcLayer.java"]
    HT --> HD["HdlcDispatcher.java"]
    HT --> HQ["HdlcMessageQueue.java"]
    ST["ServerHdlcInvalidFrameTest"] --> HL
    CT["DataDirectoryConcurrencyTest"] --> DD["DataDirectoryImpl / LogicalDevice"]
    CPDU --> ASN["cosem.asn"]
    GBT --> ASN
    RUN["APdu.java"] --> CPDU
    RUN --> DC["DataConverter.java"]
    RUN --> PH["PduHelper.java"]
```

**图表来源**
- [NewApduGoldenBytesTest.java:27-60](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L27-L60)
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcDispatcherTest.java:1-140](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L140)
- [HdlcMessageQueueTest.java:1-120](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L120)
- [DataDirectoryConcurrencyTest.java:1-195](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryConcurrencyTest.java#L1-L195)
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)
- [APdu.java:110-125](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L110-L125)

**章节来源**
- [NewApduGoldenBytesTest.java:27-60](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L27-L60)
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcDispatcherTest.java:1-140](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L140)
- [HdlcMessageQueueTest.java:1-120](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L120)
- [DataDirectoryConcurrencyTest.java:1-195](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryConcurrencyTest.java#L1-L195)
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)
- [APdu.java:110-125](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L110-L125)

## 性能考虑
- Wire-format 测试采用内存中的字节流进行编码与解码，开销极低，适合频繁回归。
- 仅断言首字节与关键字段，避免对整个消息体做重型比较，提高可读性与稳定性。
- MalformedPduMatrixTest 的输入规模有限，最大嵌套深度为 64，重点验证安全边界而非性能压力。
- HdlcMessageQueueTest 的 offerMessage 超时防止链接卡住导致调用方阻塞，避免死锁。
- DataDirectoryConcurrencyTest 使用固定线程池与超时 Future.get，检测死锁与丢失操作，但不模拟极端高吞吐。
- General_Block_Transfer 的断言仅覆盖 block_number 与 block_data，符合 wire-format 回归的最小有效负载原则。

## 故障排查指南
当测试失败时，可按以下路径定位：
- 首字节断言失败：检查对应 COSEMpdu choice 的 setter 是否正确设置，以及 ASN.1 标签是否与 Green Book 一致。
- choice 索引断言失败：确认生成的 COSEMpdu.encode/decode 逻辑是否匹配当前 ASN.1 定义。
- Key-Info CHOICE 断言失败：检查 identified-key/wrapped-key 的设置与取值路径。
- General_Block_Transfer 往返断言失败：检查 block_control、block_number、block_number_ack 与 block_data 的设置顺序与长度。
- Conformance bit 断言失败：核对 ConformanceSetting 枚举与 ConformanceSettingConverter 的映射是否包含新增表项，特别是 GENERAL_BLOCK_TRANSFER 对应 `0x20`。
- 运行时 APdu 解密流程异常：结合 APdu.isEncrypted() 对 choice 的分类，确认该 PDU 是否被识别为加密类型；general-block-transfer 通常用于明文分块传输包装。
- MalformedPduMatrixTest 失败：如果 decode 没有抛出 IOException，而是抛出 RuntimeException 或挂起，说明 PDU 解码器对恶意输入缺乏足够防护。
- HdlcLayerTest 失败：优先检查 RR/I 帧序号语义、重传计数、超时配置与 send window；部分用例可能仍因 M5 未完成而被 Disabled。
- HdlcMessageQueueTest 失败：检查 clearTil 的模 8 序列号计算、head 保护逻辑与 offerMessage 超时。
- HdlcDispatcherTest 失败：检查物理链路 key、缓存驱逐回调与不同端口/客户端地址是否被当作不同物理链路。
- ServerHdlcInvalidFrameTest 失败：检查 FRMR 信息字段是否回显被拒绝控制字段，FCS 错误是否静默丢弃，以及旧版解码器是否仍保持静默行为。
- DataDirectoryConcurrencyTest 失败：关注 Future.get 超时、accessor invocationCounter 是否一致，以及连接增删是否导致连接数据丢失。

**更新**  
新增 MalformedPduMatrixTest、HDLC 层、消息队列、服务端的无效帧处理与数据目录并发相关排查点，使故障定位从 wire-format 扩展到协议层鲁棒性与服务器端并发安全。

**章节来源**
- [NewApduGoldenBytesTest.java:148-215](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L148-L215)
- [MalformedPduMatrixTest.java:27-95](file://src/test/java/org/openmuc/jdlms/internal/MalformedPduMatrixTest.java#L27-L95)
- [HdlcLayerTest.java:1-200](file://src/test/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayerTest.java#L1-L200)
- [HdlcMessageQueueTest.java:1-120](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueueTest.java#L1-L120)
- [HdlcDispatcherTest.java:1-140](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcherTest.java#L1-L140)
- [ServerHdlcInvalidFrameTest.java:1-200](file://src/test/java-server/org/openmuc/jdlms/sessionlayer/hdlc/ServerHdlcInvalidFrameTest.java#L1-L200)
- [DataDirectoryConcurrencyTest.java:1-195](file://src/test/java-server/org/openmuc/jdlms/internal/DataDirectoryConcurrencyTest.java#L1-L195)
- [General_Block_Transfer.java:34-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L34-L115)
- [APdu.java:110-125](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L110-L125)

## 结论
`NewApduGoldenBytesTest` 以 JUnit 5 的形式为 Green Book 新增 COSEM PDU choice 提供了稳定、明确的 wire-format 约束；新增的 MalformedPduMatrixTest 进一步确保这些 PDU 解码器对恶意输入具备鲁棒性。配合 HdlcLayerTest、HdlcDispatcherTest、HdlcMessageQueueTest、DataDirectoryConcurrencyTest 与 ServerHdlcInvalidFrameTest，jDLMS 的测试体系已从“标签与往返字节”扩展至“协议层行为、无效帧处理、窗口与重传、并发数据目录”。新增的 general-block-transfer 测试补齐了分块传输 APDU 的字节级校验，使 COSEMpdu 的 data-notification、general-*-ciphering、general-signing 与 general-block-transfer 均拥有明确的黄金字节与往返断言保障。对于维护者而言，新增任何与 COSEMpdu choice、General_Block_Transfer、Key-Info CHOICE、conformance 相关、HDLC 帧处理或服务器端并发相关的改动，都应优先通过该测试套件进行验证。