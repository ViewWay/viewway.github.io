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

# HDLC 传输层

<cite>
**本文引用的文件**   
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [HdlcMessageDecoder.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java)
- [HdlcSequenceNumber.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcSequenceNumber.java)
- [HdlcFrame.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java)
- [HdlcMessageQueue.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueue.java)
- [HdlcFrameSegmentBuffer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameSegmentBuffer.java)
- [HdlcParameters.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameters.java)
- [HdlcAddressPair.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java)
- [HdlcAddress.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java)
- [FrameType.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameType.java)
- [FrameRejectReason.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReason.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
</cite>

## 更新摘要
**变更内容**   
- 修复 RR/RNR 工厂帧未初始化 receiveSequence 字段，确保监督帧正确携带 N(R) 值。
- 修复相邻帧之间的连续 flag 填充未被消费的问题，改进 HdlcMessageDecoder 的 flag 处理逻辑。
- 修复 LLC 头剥离对 I-FRAGMENT/I-LAST-FRAGMENT 片段误删的问题，确保分段重组时仅首段去除 LLC 头。
- 增强 HdlcFrameSegmentBuffer 的分段处理逻辑，正确处理多段数据的 LLC 头管理。
- 优化 HdlcMessageDecoder 的 flag 跳过机制，符合 Green Book Ed.10 协议规范。

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与流量控制](#性能与流量控制)
8. [配置示例与调试技巧](#配置示例与调试技巧)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 简介
本文件围绕 jDLMS 的 HDLC 传输层，系统性解释 HDLC（High-level Data Link Control）在 DLMS/COSEM 中的作用，并深入剖析 HdlcLayer 的实现：帧封装、序列号管理、分段重组、确认与重传窗口、参数协商和错误恢复。同时记录 HdlcMessageDecoder 的输入校验机制、HdlcSequenceNumber 的工作原理、HdlcSettings 的配置要点，以及 HDLC 与底层串口或网络传输的关系。文档力求由浅入深，帮助不同技术背景的读者理解 HDLC 在 jDLMS 中的位置与行为。

HDLC 在 jDLMS 中作为会话层协议实现 IEC 62056-46，负责在 COSEM APDU 之上提供面向连接的可靠数据传输，包括帧类型识别、发送/接收序列号、分段与重组、对端确认驱动的重放机制等。它并不直接操作物理串口或 TCP 套接字，而是通过工厂与连接抽象与下层交互；串口场景下还可与 IEC 62056-21 模式 E 握手配合。

**更新** 本次更新重点修复了三处真实协议 bug：RR/RNR 工厂帧 receiveSequence 初始化问题、相邻帧间 flag 填充处理缺陷，以及分段帧 LLC 头剥离错误。这些修复显著提升了 HDLC 协议的合规性和健壮性。

## 项目结构
与 HDLC 相关的代码主要分布在以下包：
- sessionlayer.client：HdlcLayer、HdlcSequenceNumber
- sessionlayer.hdlc：HdlcFrame、HdlcParameters、HdlcMessageQueue、HdlcFrameSegmentBuffer、HdlcMessageDecoder、FrameType、HdlcAddress、HdlcAddressPair、FrameRejectReason
- settings.client：HdlcSettings、SerialSettings、TcpSettings、Settings
- transportlayer.client：Iec21Layer（串口握手适配）
- SerialConnectionBuilder：构建串口连接并装配 HdlcLayer

```mermaid
graph TB
    subgraph "会话层"
        HdlcLayer["HdlcLayer<br/>HDLC 会话实现"]
        SeqNum["HdlcSequenceNumber<br/>序列号管理"]
        MsgQ["HdlcMessageQueue<br/>发送队列"]
        SegBuf["HdlcFrameSegmentBuffer<br/>分段缓冲"]
        RetTimer["重传计时器<br/>ScheduledExecutorService"]
    end

    subgraph "HDLC 协议对象"
        Frame["HdlcFrame<br/>帧编解码"]
        Decoder["HdlcMessageDecoder<br/>流式解码与长度校验"]
        Params["HdlcParameters<br/>参数协商"]
        Addr["HdlcAddress / HdlcAddressPair<br/>地址"]
        FType["FrameType<br/>帧类型枚举"]
        FRMR["FrameRejectReason<br/>拒绝原因"]
    end

    subgraph "设置与构建"
        Settings["Settings / HdlcSettings / SerialSettings / TcpSettings"]
        Builder["SerialConnectionBuilder<br/>串口构建器"]
    end

    subgraph "传输层"
        Iec21["Iec21Layer<br/>IEC 62056-21 模式E"]
    end

    HdlcLayer --> SeqNum
    HdlcLayer --> MsgQ
    HdlcLayer --> SegBuf
    HdlcLayer --> RetTimer
    HdlcLayer --> Frame
    HdlcLayer --> Params
    HdlcLayer --> Addr
    HdlcLayer --> FType
    HdlcLayer --> FRMR
    Decoder --> Frame
    Decoder --> FRMR
    Builder --> HdlcLayer
    Builder --> Settings
    Iec21 --> Settings
```

图表来源
- [HdlcLayer.java:1-444](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L444)
- [HdlcMessageDecoder.java:1-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L1-L180)
- [HdlcSequenceNumber.java:1-40](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcSequenceNumber.java#L1-L40)
- [HdlcFrame.java:1-452](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L452)
- [HdlcMessageQueue.java:1-177](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueue.java#L1-L177)
- [HdlcFrameSegmentBuffer.java:1-91](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameSegmentBuffer.java#L1-L91)
- [HdlcParameters.java:1-246](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameters.java#L1-L246)
- [HdlcAddress.java:1-283](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L283)
- [HdlcAddressPair.java:1-72](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L72)
- [FrameType.java:1-62](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameType.java#L1-L62)
- [FrameRejectReason.java:1-149](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReason.java#L1-L149)
- [SerialConnectionBuilder.java:175-233](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L175-L233)
- [Iec21Layer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L200)

章节来源
- [SerialConnectionBuilder.java:175-233](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L175-L233)

## 核心组件
- HdlcLayer：HDLC 会话层入口，负责发起连接、参数协商、发送数据、处理接收回调、分段重组、确认与重发窗口推进，以及基于重传计时器的可靠性保障。
- HdlcMessageDecoder：从字节流中解析 HDLC 帧，校验起始/结束标志位与长度字段，显式拒绝短于两字节的帧，支持 InvalidFrameHandler 进行可插拔的非法帧处理。
- HdlcSequenceNumber：维护 0..7 循环的发送与接收序列号。
- HdlcFrame：HDLC 帧的构造与解析，包含帧头、地址、控制字段、信息字段与校验，支持 FRMR 帧生成。
- HdlcMessageQueue：带序号的可动态调整大小的发送消息队列，用于按接收方确认推进清理。
- HdlcFrameSegmentBuffer：缓存分段的 HDLC 帧，重组后输出完整 COSEM 报文。
- HdlcParameters：编码/解码 HDLC 可选参数，协商最大信息长度与窗口大小。
- HdlcAddress/HdlcAddressPair：逻辑设备地址与物理设备地址的组合。
- FrameType：HDLC 控制字节对应的帧类型（信息帧、接收就绪、帧拒绝等）。
- FrameRejectReason：FRMR 帧的信息字段，包含被拒绝的控制字段、预期序列号和拒绝原因枚举。
- Settings 系列接口：统一描述安全、超时、客户端标识、HDLC 配置与原始帧监听。
- Iec21Layer：串口链路层，支持 IEC 62056-21 模式 E 握手，之后暴露字节流给上层。

**更新** 新增了 RR/RNR 帧的 receiveSequence 正确初始化、flag 填充处理的改进，以及分段帧 LLC 头剥离的修复，显著增强了 HDLC 协议的合规性。

章节来源
- [HdlcLayer.java:1-444](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L444)
- [HdlcMessageDecoder.java:1-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L1-L180)
- [HdlcSequenceNumber.java:1-40](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcSequenceNumber.java#L1-L40)
- [HdlcFrame.java:1-452](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L452)
- [HdlcMessageQueue.java:1-177](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueue.java#L1-L177)
- [HdlcFrameSegmentBuffer.java:1-91](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameSegmentBuffer.java#L1-L91)
- [HdlcParameters.java:1-246](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameters.java#L1-L246)
- [HdlcAddress.java:1-283](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L283)
- [HdlcAddressPair.java:1-72](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L72)
- [FrameType.java:1-62](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameType.java#L1-L62)
- [FrameRejectReason.java:1-149](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReason.java#L1-L149)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

## 架构总览
jDLMS 的 HDLC 会话层位于 COSEM 应用层之下、具体传输通道之上。HdlcLayer 通过 HdlcConnectionFactory 创建 HdlcConnection，后者对接底层字节流；串口场景可通过 Iec21Layer 完成 IEC 62056-21 握手后再进入 HDLC 通信。HdlcMessageDecoder 在接收侧先做长度校验，再交由 HdlcFrame 进行结构化解析。

**更新** 新增重传计时器机制，基于 ScheduledExecutorService 周期性检查未确认帧，超过 maxRetransmissions 次重试后触发链路中止。

```mermaid
sequenceDiagram
    participant App as "上层调用者"
    participant Layer as "HdlcLayer"
    participant Timer as "重传计时器"
    participant Conn as "HdlcConnection(工厂)"
    participant Decoder as "HdlcMessageDecoder"
    participant Lower as "底层字节流"
    participant Peer as "远端设备"

    App->>Layer: startListening(listener)
    Layer->>Conn: open(settings)
    Conn->>Lower: 打开连接/握手
    Conn-->>Layer: HdlcParameters(协商结果)
    Note over Layer,Conn: 初始化发送窗口与信息长度
    Layer->>Timer: scheduleWithFixedDelay(retransmissionTimedOut)

    App->>Layer: send(COSEM数据)
    alt 超过单帧容量
        Layer->>Layer: 拆分为多段
        Layer->>Conn: 逐帧发送(INFORMATION)
    else 单帧可容纳
        Layer->>Conn: 发送单帧(INFORMATION)
    end

    Timer->>Layer: retransmissionTimedOut()
    alt 有未确认帧且未超重试次数
        Layer->>Layer: resendOutstandingFrames()
    else 超过重试次数
        Layer->>Layer: giveUp(NOK_MAX_NB_RETRIES)
    end

    Peer-->>Decoder: 字节流
    Decoder->>Decoder: 校验Flag与长度≥2
    Decoder->>Layer: HdlcFrame(INFORMATION/RR/NR/FRMR)
    Layer->>Layer: 仅I-Frame推进接收序列号
    Layer->>Conn: 必要时发送RR(确认)
    Layer-->>App: dataReceived(重组后的COSEM)
```

图表来源
- [HdlcLayer.java:80-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L80-L180)
- [HdlcMessageDecoder.java:20-109](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L20-L109)
- [Iec21Layer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L200)

## 详细组件分析

### HdlcLayer：会话层主控制器
职责与流程
- 启动时通过 HdlcConnection.open 执行参数协商，获取对方接收信息长度与接收窗口，从而确定本地发送窗口与单帧信息长度。
- 根据协商的接收窗口大小动态调整 HdlcMessageQueue 容量：如果 sendWindowSize > sendQueue.getCapacity()，则调用 resize() 扩容。
- 启动重传计时器：使用 ScheduledExecutorService 周期性执行 retransmissionTimedOut()，基于 responseTimeout() 设置超时间隔。
- 发送时先判断是否需要分段：若超出 maxMessageLength = sendInformationLength × sendWindowSize，则拆分；否则直接发送单帧。
- 每个 INFORMATION 帧携带递增的发送序列号与当前接收序列号。
- 接收回调中：
  - 收到 INFORMATION：仅在此分支推进期望接收序号；若是分段帧，写入分段缓冲；若为最后一段，触发上层数据回调，并按对方的 receive sequence 推进已确认发送帧的清理。
  - RR（接收就绪）：按对方的 receive sequence 推进清理并重放未确认帧，但不会递增期望接收序号。
  - RNR 或其他监控帧：不改变期望接收序号。
  - 分段帧会主动发送 RR 进行确认。
  - FRAME_REJECT：触发 giveUp() 中止链路。
- 关闭时释放连接、停止重传计时器与内部状态。

**更新** 新增重传可靠性机制：
- DEFAULT_MAX_RETRANSMISSIONS = 3 默认重试次数
- setMaxRetransmissions() 支持自定义重试上限
- retransmissionTimedOut() 在未确认帧存在时递增重传计数，超过阈值后调用 giveUp()
- resendOutstandingFrames() 遍历 sendQueue 重新发送所有未确认帧
- acknowledgeSendFramesTil() 在成功确认后重置重传计数器

**更新** 新增快速中止路径：
- abortLink() 直接调用 hdlcConnection.abort() 而非 disconnect()，避免在读取线程上阻塞等待 DISC 响应
- 在 connectionInterrupted() 等失败路径中使用 abortLink() 确保及时释放资源

关键点
- 分段策略：首段附加 LLC，后续段不附加 LLC。
- 确认推进：使用接收到的 receive sequence 值清理 HdlcMessageQueue 中更早的已确认帧。
- 原始帧监听：发送与中间 RR 均可以通过 RawMessageListener 暴露，便于抓包调试。

**更新** 接收路径现在明确区分帧类型：只有 INFORMATION 帧才会调用 recSeqNum.increment()，RR/RNR 等监督帧不再影响期望接收序号，避免监控帧被误认为数据帧导致序列漂移。

```mermaid
flowchart TD
    Start(["dataReceived(frame)"]) --> CheckType{"frame 是否为 INFORMATION?"}
    CheckType -->|是| IncRecv["recSeqNum.increment()<br/>推进期望接收序号"]
    CheckType -->|否| SkipInc["跳过序列号推进<br/>RR/RNR 不影响 N(R)"]
    IncRecv --> CheckSeg{"是否分段帧?"}
    SkipInc --> CheckSeg
    CheckSeg -->|是| BufferSeg["写入分段缓冲<br/>发送RR确认"]
    CheckSeg -->|否| Finalize["按receive sequence清理发送队列<br/>组装COSEM数据并回调上层"]
    BufferSeg --> Finalize
    Finalize --> End(["结束"])
    
    subgraph "重传机制"
        Timer["retransmissionTimedOut()"] --> CheckEmpty{"sendQueue.isEmpty()?"}
        CheckEmpty -->|是| ResetCount["retransmissionCount.set(0)"]
        CheckEmpty -->|否| IncRetry["retransmissionCount.incrementAndGet()"]
        IncRetry --> CheckLimit{"> maxRetransmissions?"}
        CheckLimit -->|是| GiveUp["giveUp(NOK_MAX_NB_RETRIES)"]
        CheckLimit -->|否| Resend["resendOutstandingFrames()"]
    end
```

图表来源
- [HdlcLayer.java:80-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L80-L180)
- [HdlcLayer.java:210-350](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L210-L350)

章节来源
- [HdlcLayer.java:1-444](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L444)

### HdlcMessageDecoder：帧解码与长度校验
职责与流程
- decode() 从 StreamAccessor 读取字节流，先校验起始 Flag（0x7E），再循环读取完整帧。
- readFrame() 读取长度字段与帧体：
  - 首先读取两个字节长度格式，掩码得到 length。
  - 如果 length < 2，抛出 IOException，提示"接收到的 HDLC 帧长度字段无效（必须至少为 2，以容纳帧格式字节）"。
  - 将长度格式字节与剩余数据拼接到 data 数组中，返回完整帧字节。
- 每帧结束后再次校验结束 Flag，随后调用 HdlcFrame.decode() 解析结构化帧。
- 支持 InvalidFrameHandler 接口：当 frameInvalidException 发生时，可选择处理非法帧（如服务器端发送 FRMR 响应）或直接忽略。

**更新** 安全性改进：
- 显式拒绝长度小于 2 的帧，避免后续 HdlcFrame.decode() 或数组访问出现 ArrayIndexOutOfBoundsException。
- 非法帧被吞掉但不中断解码循环，提高鲁棒性。
- 支持可插拔的非法帧处理机制，允许调用者决定如何处理不同类型的帧错误。

**更新** 新增 flag 填充处理优化：
- skipFlagFill() 方法正确处理相邻帧之间的连续 flag 填充
- 符合 Green Book Ed.10 规范，单个 flag 可同时作为前一帧的结束符和后一帧的开始符
- 对于发送端在每个帧前后都添加 flag 的情况，正确跳过额外的 flag 填充

章节来源
- [HdlcMessageDecoder.java:1-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L1-L180)

### HdlcSequenceNumber：循环序列号
- 内部维护一个 0..7 的整型值。
- increment() 返回当前值并将内部值按模 8 递增。
- 发送侧使用独立实例，接收侧也使用独立实例。

复杂度
- 时间 O(1)，空间 O(1)。

章节来源
- [HdlcSequenceNumber.java:1-40](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcSequenceNumber.java#L1-L40)

### HdlcFrame：帧编解码
- 支持多种帧类型：INFORMATION、RECEIVE_READY、RECEIVE_NOT_READY、DISCONNECT、UNNUMBERED_ACKNOWLEDGE、FRAME_REJECT 等。
- 解析过程：
  - 校验帧格式高字节。
  - 读取目的/源地址、控制字段、信息字段，计算并验证 FCS。
  - 从控制字段提取 send/receive 序列号。
- 构造方法提供 newInformationFrame/newReceiveReadyFrame/newFrameRejectFrame 等便捷方式。

**更新** 新增 FRMR 帧支持与协议修复：
- newFrameRejectFrame() 方法支持生成 FRMR 帧
- **关键修复**：newReceiveReadyFrame() 和 newReceiveNotReadyFrame() 现在正确初始化 receiveSequence 字段，确保监督帧正确携带 N(R) 值
- 结合 FrameRejectReason 提供完整的拒绝原因编码

注意
- 分段标志位影响信息字段是否携带 LLC。
- 地址解析支持 1/2/4 字节编码，遵循 EN 62056-46。
- getInformationFieldWithoutLlc() 方法现在正确处理分段帧的 LLC 头剥离。

章节来源
- [HdlcFrame.java:1-452](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L452)
- [FrameType.java:1-62](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameType.java#L1-L62)
- [HdlcAddress.java:1-283](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L283)

### HdlcMessageQueue：动态发送确认队列
- 基于 ArrayBlockingQueue 存储待发送帧及其发送序列号。
- offerMessage 带超时等待插入，避免无限堆积。
- **更新** resize(int newSize) 支持动态调整队列容量，用于根据协商结果调整发送窗口大小。
- **更新** clearTil(seq) 根据接收方确认推进清理更早帧，使用模8序列号比较算法。
- 迭代器用于在收到 RR 后重放未确认帧。

**更新** 关键改进：
- resize() 方法支持运行时调整窗口大小，保持原有元素
- clearTil() 实现符合 Green Book Ed.10 section 8.4.3.3/8.4.3.4 的模8序列号清理逻辑
- offerMessage() 增加超时保护，防止死锁

章节来源
- [HdlcMessageQueue.java:1-177](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueue.java#L1-L177)

### HdlcFrameSegmentBuffer：分段重组缓冲
- 以链表保存分段的 HdlcFrame。
- toByteArray() 将各段的信息字段拼接为完整 COSEM 报文。
- concatFramesBytes() 可用于调试，拼接出原始 HDLC 分段帧序列。

**更新** 关键修复：
- toByteArray() 方法现在正确处理分段帧的 LLC 头剥离：
  - 第一段使用 getInformationFieldWithoutLlc() 去除 LLC 头
  - 后续段直接使用 getInformationField() 保留原始数据
- 避免了之前对所有分段帧都错误地去除 LLC 头的问题
- 确保 I-FRAGMENT 和 I-LAST-FRAGMENT 片段的正确重组

章节来源
- [HdlcFrameSegmentBuffer.java:1-91](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameSegmentBuffer.java#L1-L91)

### HdlcParameters：参数协商
- 协商项：最大发送/接收信息长度、发送/接收窗口大小。
- 支持最小/最大值范围校验与编码/解码。
- 默认最大信息长度为 MAX_INFORMATION_LENGTH，最小为 MIN_INFORMATION_LENGTH；窗口范围为 MIN_WINDOW_SIZE..MAX_WINDOW_SIZE。
- 编码时对信息长度采用 1 或 2 字节变长表示，窗口大小为固定 4 字节。

章节来源
- [HdlcParameters.java:1-246](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameters.java#L1-L246)

### HdlcAddress 与 HdlcAddressPair
- HdlcAddress：支持单字节逻辑地址或双字节逻辑+物理地址，末尾置停止位。
- HdlcAddressPair：封装源/目的地址对，支持 switchedPair 用于回包映射。

章节来源
- [HdlcAddress.java:1-283](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddress.java#L1-L283)
- [HdlcAddressPair.java:1-72](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcAddressPair.java#L1-L72)

### FrameRejectReason：FRMR 帧拒绝原因
- 表示 HDLC 帧拒绝响应的信息字段。
- 包含被拒绝的控制字段、预期发送/接收序列号。
- 支持多种拒绝原因枚举：CONTOL_FIELD_UNDEFINED、INVALID_INFORMATION、INFORMATION_SIZE_EXCEEDED、INVALID_RECEIVE_SEQUENCE。
- 提供 encode()/decode() 方法进行序列化/反序列化。

**更新** 新功能：
- forRejectedFrame() 静态工厂方法支持创建 FRMR 帧
- RejectReason 枚举定义了标准的拒绝原因类型
- reasonsFor() 方法支持从字节位图解析多个拒绝原因

章节来源
- [FrameRejectReason.java:1-149](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReason.java#L1-L149)

## 依赖关系分析
- HdlcLayer 依赖：
  - HdlcSequenceNumber（发送/接收序列号）
  - HdlcMessageQueue（未确认帧队列）
  - HdlcFrameSegmentBuffer（分段重组）
  - HdlcFrame/FrameType/HdlcAddressPair（帧与地址）
  - HdlcParameters（参数协商）
  - HdlcSettings（配置与监听器）
  - HdlcConnectionFactory/HdlcConnection（与下层解耦）
  - ScheduledExecutorService（重传计时器）
- HdlcMessageDecoder 依赖：
  - HdlcFrame（结构化解析）
  - StreamAccessor（字节流访问）
  - RawMessageDataBuilder（原始帧捕获）
  - FrameRejectReason（FRMR 帧处理）
- 串口场景下：
  - SerialConnectionBuilder 组装 SerialSettings（含 HDLC 地址对、波特率、IEC 21 握手开关等），并创建 HdlcLayer。
  - Iec21Layer 实现 IEC 62056-21 模式 E 握手，暴露标准输入输出流供上层使用。

**更新** 新增依赖关系：
- HdlcLayer 新增对 ScheduledExecutorService 的依赖用于重传计时器
- HdlcMessageDecoder 新增对 FrameRejectReason 的支持
- HdlcFrame 新增 FRMR 帧生成能力

```mermaid
classDiagram
    class HdlcLayer {
        -settings : HdlcSettings
        -sendSeqNum : HdlcSequenceNumber
        -recSeqNum : HdlcSequenceNumber
        -sendQueue : HdlcMessageQueue
        -sendWindowSize : int
        -sendInformationLength : int
        -hdlcConnection : HdlcConnection
        -retransmissionCount : AtomicInteger
        -maxRetransmissions : int
        -retransmissionTimer : ScheduledExecutorService
        +startListening(listener)
        +send(tSdu, off, len, rawMessageDataBuilder)
        +close()
        +setMaxRetransmissions(n)
    }

    class HdlcMessageDecoder {
        +decode(builder, streamAccessor, timeout) List<HdlcFrame>
        +decode(builder, streamAccessor, timeout, handler) List<HdlcFrame>
        -readFrame(stream, accessor, timeout) byte[]
        -validateFlag(flag) void
        -skipFlagFill(stream) int
    }

    class HdlcMessageQueue {
        +resize(newSize)
        +offerMessage(data, seq, timeout)
        +clearTil(seq) int
        +iterator()
    }

    class HdlcFrame {
        +decode(bytes)
        +encode() bytes
        +newFrameRejectFrame(addressPair, reason, poll)
        +newReceiveReadyFrame(addressPair, receiveSeq, poll)
        +newReceiveNotReadyFrame(addressPair, receiveSeq, poll)
        +getInformationFieldWithoutLlc() byte[]
    }

    class FrameRejectReason {
        +forRejectedFrame(controlField, reasons)
        +encode() byte[]
        +decode(data) FrameRejectReason
    }

    HdlcLayer --> HdlcMessageQueue : "动态窗口"
    HdlcLayer --> ScheduledExecutorService : "重传计时器"
    HdlcMessageDecoder --> FrameRejectReason : "FRMR处理"
    HdlcFrame --> FrameRejectReason : "FRMR生成"
```

图表来源
- [HdlcLayer.java:1-444](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L444)
- [HdlcMessageDecoder.java:1-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L1-L180)
- [HdlcMessageQueue.java:1-177](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageQueue.java#L1-L177)
- [HdlcFrame.java:1-452](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L452)
- [FrameRejectReason.java:1-149](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReason.java#L1-L149)

章节来源
- [HdlcLayer.java:1-444](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L444)

## 性能与流量控制
- 分段与窗口：
  - 当 COSEM 数据超过 sendInformationLength × sendWindowSize 时会触发分段。
  - 每段 INFORMATION 帧携带 segment 标志；最后一帧清除 segment 标志。
  - **更新** 发送窗口可根据协商结果动态调整：如果 sendWindowSize > sendQueue.getCapacity()，自动调用 resize() 扩容。
- 确认与重放：
  - 收到 RR 后，依据 receive sequence 清理已确认帧并重放未确认帧。
  - 分段帧会主动发送 RR，保证流水线推进。
  - 监控帧（RR/RNR）不参与期望接收序号推进，因此不会造成序列漂移。
  - **更新** 重传机制：基于重传计时器周期性检查未确认帧，超过 maxRetransmissions 次后中止链路。
- 资源限制：
  - HdlcMessageQueue 使用有界阻塞队列，防止内存无限增长。
  - 参数协商限制最大信息长度与窗口大小，避免超大帧导致底层拥塞。
  - **更新** offerMessage() 增加超时保护，防止发送线程死锁。
- 解码健壮性：
  - HdlcMessageDecoder 在长度字段小于 2 时立即抛出异常，避免后续数组越界；非法帧被忽略而不中断解码循环。
  - **更新** 支持 InvalidFrameHandler 进行可插拔的非法帧处理。
  - **更新** 改进的 flag 填充处理，正确处理相邻帧间的连续 flag 字节。

**更新** 优化建议：
- 合理设置 hdlcMaxInformationLength 与窗口大小，匹配设备能力与链路带宽。
- 使用 RawMessageListener 监控 RR 与 INFORMATION 数量，评估吞吐瓶颈。
- 避免频繁重建连接；保持 HdlcLayer 实例复用以降低协商开销。
- 根据网络质量调整 maxRetransmissions 和 responseTimeout。
- 监控重传计数，过高可能表明链路质量问题。

[本节为通用指导，不直接分析具体文件]

## 配置示例与调试技巧

### HDLC 配置要点
- HdlcSettings：
  - addressPair()：指定客户端与服务端 HDLC 地址对。
  - hdlcMaxInformationLength()：最大信息长度。
  - rawMessageListener()：捕获原始帧用于调试。
- SerialSettings（串口扩展）：
  - serialPortName()：串口号。
  - baudrate()：波特率。
  - baudrateChangeDelay()：IEC 21 握手后波特率切换延迟。
  - iec21Handshake()：是否启用 IEC 62056-21 模式 E 握手。
  - iec21Address()：可选设备地址。
- TcpSettings：
  - inetAddress()/port()/tranportProtocol()：TCP/UDP 目标与协议选择。

章节来源
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [SerialSettings.java:1-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L1-L36)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

### 串口构建示例思路
- 使用 SerialConnectionBuilder 设置串口号、波特率或 IEC 21 握手参数。
- build() 内部会构造 SerialSettings 的 HdlcSettingsImpl，生成 HdlcAddressPair，并创建 HdlcLayer。
- 若启用握手，底层 Iec21Layer 会以 300bps 开始，交换识别消息后切换到更高波特率。

章节来源
- [SerialConnectionBuilder.java:175-233](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L175-L233)
- [Iec21Layer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L200)

### 调试技巧
- 开启 RawMessageListener：
  - 可捕获所有发送的 INFORMATION 与 RR，观察序列号变化与分段情况。
  - 结合 HdlcFrameSegmentBuffer.concatFramesBytes() 输出原始分段帧，便于协议分析仪比对。
- 检查协商参数：
  - 通过 HdlcParameters 的 toString 或日志查看协商后的最大信息长度与窗口大小。
- 监控重传行为：
  - **更新** 关注 retransmissionCount 的变化，过高表示链路不稳定。
  - 调整 maxRetransmissions 和 responseTimeout 以适应不同的网络条件。
- 常见问题定位：
  - 若出现大量重复发送，检查是否未收到 RR 或 receive sequence 未推进。
  - 若分段重组失败，确认 last segment 标志是否正确，LLC 仅出现在首段。
  - 若接收端抛出不合法长度异常，检查设备是否发送了不足两字节的帧或长度字段损坏。
  - **更新** 若收到 FRMR 帧，检查 FrameRejectReason 中的拒绝原因，通常表明设备端无法处理某些帧。

**更新** 新调试点：
- 监控 HdlcMessageQueue.resize() 调用，确认窗口大小调整是否符合预期。
- 关注 abortLink() 调用时机，通常在链路严重错误时使用。
- 使用 InvalidFrameHandler 捕获和处理非法帧，了解设备端的错误处理方式。
- **新增** 检查 HdlcFrameSegmentBuffer 的分段重组逻辑，确认 LLC 头仅在首段被正确移除。
- **新增** 验证 RR/RNR 帧的 receiveSequence 字段是否正确设置，确保监督帧的 N(R) 值有效。

章节来源
- [HdlcLayer.java:80-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L80-L180)
- [HdlcLayer.java:210-444](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L210-L444)
- [HdlcMessageDecoder.java:40-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L40-L180)
- [HdlcFrameSegmentBuffer.java:1-91](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameSegmentBuffer.java#L1-L91)
- [HdlcParameters.java:1-246](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameters.java#L1-L246)
- [FrameRejectReason.java:1-149](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReason.java#L1-L149)
- [HdlcFrame.java:225-300](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L225-L300)

## 故障排查指南
常见症状与可能原因
- 无法建立连接：
  - 串口握手失败（IEC 62056-21 模式 E）：检查波特率、数据位、校验位与设备响应。
  - 参数协商失败：核对双方最大信息长度与窗口大小是否在合法范围内。
- 数据未到达上层：
  - 分段未正确标记：确认首段带 LLC，后续段不带 LLC；last segment 标志需正确。
  - 未收到 RR：检查链路质量、设备端处理能力、接收缓冲区是否溢出。
  - 接收序列号漂移：确认只在对 INFORMATION 帧递增期望接收序号，RR/RNR 不应影响 N(R)。
- 解码异常或连接中断：
  - 收到长度字段小于 2 的帧：HdlcMessageDecoder 会抛出 IOException，需检查设备帧格式或链路干扰。
  - 非法帧导致解码异常：HdlcMessageDecoder 会忽略 FrameInvalidException，但若业务依赖严格帧格式，需在更高层处理。
- 频繁重传：
  - 接收方窗口过小或处理能力不足：增大窗口或降低发送速率。
  - 序列号错乱：检查是否误用同一序列号实例或线程安全问题。
  - **更新** 超过 maxRetransmissions 限制：检查链路稳定性，考虑增加重试次数或改善网络条件。
- **更新** FRMR 帧错误：
  - 设备拒绝特定帧：检查 FrameRejectReason 中的拒绝原因，可能是控制字段未定义、信息长度超限或序列号无效。
- **更新** 分段重组问题：
  - 分段数据丢失或损坏：检查 HdlcFrameSegmentBuffer 的 LLC 头处理逻辑，确认仅首段去除 LLC。
  - 相邻帧间 flag 处理异常：检查 HdlcMessageDecoder 的 skipFlagFill() 方法是否正确处理连续的 flag 字节。

**更新** 诊断步骤：
- 启用 RawMessageListener，捕获所有帧，分析序列号与分段标志。
- 打印 HdlcParameters 协商结果，确认窗口与长度符合预期。
- 逐步简化测试：先单帧传输，再分段传输；先禁用握手直连 HDLC，再启用 IEC 21 握手。
- 关注 HdlcMessageDecoder 的短帧异常：若出现"length field invalid"，优先检查设备端是否发送了畸形帧。
- **更新** 监控重传计数和超时事件，分析链路质量。
- **更新** 检查 HdlcMessageQueue 的动态调整，确认窗口大小是否按协商结果正确设置。
- **更新** 若出现 FRMR 错误，分析 FrameRejectReason 的具体拒绝原因，针对性地调整发送策略。
- **新增** 验证 RR/RNR 帧的 receiveSequence 字段，确保监督帧正确携带 N(R) 值。
- **新增** 检查分段重组时的 LLC 头处理，确认 getInformationFieldWithoutLlc() 仅在首段被调用。

章节来源
- [HdlcLayer.java:80-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L80-L180)
- [HdlcLayer.java:210-444](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L210-L444)
- [HdlcMessageDecoder.java:40-180](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcMessageDecoder.java#L40-L180)
- [HdlcFrame.java:1-452](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrame.java#L1-L452)
- [HdlcParameters.java:1-246](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParameters.java#L1-L246)
- [FrameRejectReason.java:1-149](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/FrameRejectReason.java#L1-L149)
- [HdlcFrameSegmentBuffer.java:1-91](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameSegmentBuffer.java#L1-L91)
- [Iec21Layer.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L200)

## 结论
jDLMS 的 HDLC 传输层通过 HdlcLayer 将 COSEM 数据可靠地封装到 HDLC 帧中，利用序列号、分段与确认机制保证数据有序交付。**更新** 本次更新显著增强了协议的合规性和健壮性：修复了 RR/RNR 工厂帧的 receiveSequence 初始化问题，确保监督帧正确携带 N(R) 值；改进了 HdlcMessageDecoder 的 flag 填充处理逻辑，符合 Green Book Ed.10 协议规范；修复了 HdlcFrameSegmentBuffer 的分段重组逻辑，确保 LLC 头仅在首段被正确移除。

HdlcMessageDecoder 在解码阶段对短帧进行显式拒绝，避免数组越界并提升鲁棒性；新增的 skipFlagFill() 方法正确处理相邻帧间的连续 flag 字节。HdlcLayer 仅在 INFORMATION 帧上推进期望接收序号，确保 RR/RNR 等监督帧不会污染序列跟踪。HdlcSequenceNumber 提供简洁的 0..7 循环序列号；HdlcParameters 协商关键参数；HdlcMessageQueue 与 HdlcFrameSegmentBuffer 分别承担未确认帧管理与分段重组。串口场景下，Iec21Layer 与 SerialConnectionBuilder 协同完成 IEC 62056-21 模式 E 握手，随后进入标准 HDLC 通信。

**更新** 通过这些协议合规性修复和可靠性加固措施，jDLMS 的 HDLC 传输层能够更好地应对网络不稳定、设备错误和异常情况，提供更健壮的 DLMS/COSEM 通信能力。通过合理配置 HdlcSettings/SerialSettings/TcpSettings，并结合 RawMessageListener 与参数日志，可有效调试和优化 HDLC 传输性能。