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

# UDP 传输层

<cite>
**本文引用的文件**   
- [UdpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [HdlcDispatcher.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java)
- [UdpLayerTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java)
</cite>

## 更新摘要
**已进行的更改**
- 更新了“数据接收流程”与“详细组件分析”，说明 `readNextPacket` 已从递归实现改为循环解析器，消除高流量下的栈溢出风险。
- 新增“稳定性与安全性增强”小节，专门记录该修复对生产环境的影响。
- 补充了高流量场景下的故障排查建议。

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性特征](#性能与可靠性特征)
8. [配置选项说明](#配置选项说明)
9. [使用示例与最佳实践](#使用示例与最佳实践)
10. [故障排查指南](#故障排查指南)
11. [结论](#结论)

## 引言
本文聚焦 jDLMS 中的 UDP 传输层，围绕 `UdpLayer` 类展开。该实现面向无连接、不可靠的 UDP 网络栈，通过 Java `DatagramSocket` 完成数据报发送与接收，并向上层提供标准的输入输出流接口。文档将解释其设计思路、配置方式、可靠性边界、使用场景以及与 TCP 的对比，帮助用户在 DLMS/COSEM 通信中选择合适的传输方式。

## 项目结构定位
UDP 传输层位于客户端传输层包下，作为 `TransportLayer` 接口的一个具体实现。它与 TCP 传输层并列，由连接构建器根据协议类型选择。

```mermaid
graph TB
    A["连接构建器<br/>TcpConnectionBuilder"] --> B["会话层包装器<br/>WrapperLayer"]
    B --> C["传输层接口<br/>TransportLayer"]
    C --> D["UDP 传输实现<br/>UdpLayer"]
    C --> E["TCP 传输实现<br/>TcpLayer"]
    D --> F["Java DatagramSocket"]
```

**图表来源**
- [TcpConnectionBuilder.java:120-150](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L150)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [UdpLayer.java:38-80](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L80)

**章节来源**
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpConnectionBuilder.java:120-150](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L150)

## 核心组件
- `UdpLayer`：UDP 传输实现，封装 `DatagramSocket`，对外暴露 `open/close/setTimeout/getInputStream/getOutpuStream/isClosed` 等能力。
- `TransportLayer`：传输层抽象接口，定义打开、关闭、状态查询等生命周期方法。
- `TcpSettings`：UDP 与 TCP 共享的网络设置接口，包含目标地址、端口和传输协议类型。
- `TcpConnectionBuilder`：连接构建器，负责根据协议类型构造 `UdpLayer` 或 `TcpLayer`。
- `HdlcDispatcher`：HDLC 会话层调度器，在某些路径中也直接创建 `UdpLayer`。
- `UdpLayerTest`：单元测试，覆盖收发、分片、超时等行为验证。

**章节来源**
- [UdpLayer.java:38-80](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L80)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpSettings.java:27-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L27-L35)
- [TcpConnectionBuilder.java:120-150](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L150)
- [HdlcDispatcher.java:60-70](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L60-L70)
- [UdpLayerTest.java:43-120](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L43-L120)

## 架构总览
`UdpLayer` 内部维护一个 `DatagramSocket`，并通过两个私有流适配器向上传递标准 I/O 语义：
- 输出流 `OStream`：将写入字节累积到最大 UDP 载荷大小后一次性发送为数据报。
- 输入流 `IStream`：按需从 socket 读取数据报，校验目标地址与端口，再提供给上层读取。

```mermaid
classDiagram
    class TransportLayer {
        +open() void
        +isClosed() boolean
    }
    class UdpLayer {
        -settings TcpSettings
        -socket DatagramSocket
        -closed boolean
        -inputStream IStream
        -outputStream OStream
        +open() void
        +setTimeout(timeout) void
        +getInputStream() DataInputStream
        +getOutpuStream() DataOutputStream
        +close() void
        +isClosed() boolean
    }
    class OStream {
        -os ByteArrayOutputStream
        +write(int) void
        +write(byte[], int, int) void
        +flush() void
    }
    class IStream {
        -is InputStream
        -lock Object
        +read() int
        +read(byte[], int, int) int
        +available() int
    }

    TransportLayer <|.. UdpLayer
    UdpLayer --> "1" TcpSettings : "配置"
    UdpLayer --> "1" DatagramSocket : "使用"
    UdpLayer --> "1" OStream : "输出"
    UdpLayer --> "1" IStream : "输入"
```

**图表来源**
- [UdpLayer.java:38-80](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L80)
- [UdpLayer.java:81-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L81-L170)
- [UdpLayer.java:171-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L171-L259)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpSettings.java:27-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L27-L35)

## 详细组件分析

### UdpLayer 设计与职责
- 无连接模型：每次 `flush()` 都基于当前配置的目标地址和端口发送独立的数据报，不建立持久连接。
- 最大单报文载荷限制：输出缓冲上限为常量 `MAX_UDP_PAYLOAD_SIZE`（65507 字节），超过该长度时按块触发 flush，从而产生多个 UDP 报文。
- 流式适配：
  - 输出侧：`OStream` 累计写入字节，达到阈值或显式 flush 时打包成 `DatagramPacket` 发送。
  - 输入侧：`IStream` 在读取为空时阻塞等待下一个数据报；读取过程对 socket 加锁，保证并发安全。
- 超时控制：通过 `setSoTimeout` 设置 socket 读取超时，未收到数据时抛出中断型 IO 异常。
- 资源清理：`close` 关闭 socket 并释放内部流资源；`isClosed` 用于外部状态判断。

**章节来源**
- [UdpLayer.java:38-80](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L80)
- [UdpLayer.java:81-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L81-L170)
- [UdpLayer.java:171-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L171-L259)

### 数据发送流程
```mermaid
flowchart TD
    Start(["调用 flush"]) --> CheckEmpty["检查输出缓冲是否为空"]
    CheckEmpty -->|是| ReturnNoop["直接返回"]
    CheckEmpty -->|否| BuildPacket["构造 DatagramPacket<br/>使用配置的目标地址与端口"]
    BuildPacket --> Send["socket.send(packet)"]
    Send --> ResetBuffer["清空输出缓冲"]
    ResetBuffer --> End(["结束"])
```

**图表来源**
- [UdpLayer.java:120-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L120-L170)

**章节来源**
- [UdpLayer.java:81-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L81-L170)

### 数据接收流程
```mermaid
flowchart TD
    ReadStart(["read()/read(...)"]) --> NeedMore{"输入缓冲为空?"}
    NeedMore -->|是| ReceiveNext["socket.receive(...)"]
    ReceiveNext --> ValidateAddr["校验源地址与端口是否匹配配置"]
    ValidateAddr -->|不匹配| ReceiveNext
    ValidateAddr -->|匹配| WrapData["将数据包装为 ByteArrayInputStream"]
    WrapData --> ReturnBytes["返回可读字节数"]
    NeedMore -->|否| ReturnBytes
```

**图表来源**
- [UdpLayer.java:171-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L171-L259)

**章节来源**
- [UdpLayer.java:171-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L171-L259)

### 稳定性与安全性增强
- **问题背景**：早期的数据报解析如果采用递归调用 `readNextPacket` 并结合调试日志打印，在高流量、短周期到达的数据报场景下可能引发调用栈不断加深，最终导致栈溢出。
- **修复方案**：将 `readNextPacket` 的实现替换为循环解析器。该方法在一个 `while(true)` 循环中持续接收数据报，丢弃来自非配置地址或端口的数据报，直到找到匹配的数据报后再将其包装为输入流返回。
- **影响范围**：
  - 消除了因递归深度过大导致的 `StackOverflowError` 风险。
  - 在高吞吐、突发流量的 UDP 环境中提升了稳定性。
  - 对上层 API 没有破坏性变更，仍表现为阻塞式读取与超时行为。
- **相关实现位置**：`IStream.readIfEmpty` 调用 `readNextPacket`，而 `readNextPacket` 内部使用循环而非递归进行数据报筛选与赋值。

**章节来源**
- [UdpLayer.java:171-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L171-L259)

### 超时处理
- 通过 `setTimeout` 设置 socket 读取超时时间。
- 当读取超时时，底层抛出中断型 IO 异常，测试用例验证了该行为。

**章节来源**
- [UdpLayer.java:60-70](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L60-L70)
- [UdpLayerTest.java:140-170](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L140-L170)

### 与连接构建器的集成
- `TcpConnectionBuilder` 根据选择的传输协议决定实例化 `TcpLayer` 或 `UdpLayer`。
- 当协议类型为 UDP 时，传入的 `TcpSettingsImpl` 提供目标地址与端口。

**章节来源**
- [TcpConnectionBuilder.java:120-150](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L150)
- [TcpConnectionBuilder.java:150-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L150-L187)

### HDLC 调度器中的 UDP 使用
- `HdlcDispatcher` 在部分场景中也会直接使用 `UdpLayer`，说明 UDP 不仅限于包装模式。

**章节来源**
- [HdlcDispatcher.java:60-70](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L60-L70)

## 依赖关系分析
- `UdpLayer` 依赖：
  - `java.net.DatagramSocket`：底层 UDP 套接字。
  - `java.net.InetAddress`：目标地址。
  - `org.openmuc.jdlms.settings.client.TcpSettings`：网络配置。
  - `org.openmuc.jdlms.transportlayer.client.TransportLayer`：实现该接口以接入统一传输抽象。
- 被依赖方：
  - `TcpConnectionBuilder`：依据协议类型选择 `UdpLayer`。
  - `HdlcDispatcher`：某些路径直接构造 `UdpLayer`。
  - `UdpLayerTest`：通过反射模拟 `TcpSettings`，验证收发与超时。

```mermaid
graph LR
    TcpConnectionBuilder --> UdpLayer
    HdlcDispatcher --> UdpLayer
    UdpLayer --> TransportLayer
    UdpLayer --> TcpSettings
    UdpLayer --> DatagramSocket
    UdpLayerTest --> UdpLayer
```

**图表来源**
- [TcpConnectionBuilder.java:120-150](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L150)
- [HdlcDispatcher.java:60-70](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L60-L70)
- [UdpLayer.java:38-80](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L80)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpSettings.java:27-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L27-L35)
- [UdpLayerTest.java:43-120](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L43-L120)

**章节来源**
- [UdpLayer.java:38-80](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L80)
- [TcpConnectionBuilder.java:120-150](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L150)
- [HdlcDispatcher.java:60-70](file://src/main/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcDispatcher.java#L60-L70)
- [UdpLayerTest.java:43-120](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L43-L120)

## 性能与可靠性特征

### 无连接传输特点
- 每个数据报独立寻址：发送端每次 flush 都会带上目标地址与端口，没有握手与状态保持。
- 低开销：避免了连接建立、维护与拥塞控制的额外开销。
- 适用短小、低延迟、可容忍丢包的交互。

### 分片与载荷限制
- 单报文最大载荷：`MAX_UDP_PAYLOAD_SIZE = 65507` 字节。
- 超出时自动分段发送：写入流会在达到阈值时触发 flush，从而产生多个 UDP 报文。
- 注意：应用层需确保“多次 UDP 报文”能被正确拼接或业务上可接受为多次传输。

**章节来源**
- [UdpLayer.java:40-50](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L40-L50)
- [UdpLayer.java:81-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L81-L170)

### 可靠性边界
- 本实现不提供重传、确认、序号、去重等可靠性机制。
- 超时检测：读取超时抛出中断型 IO 异常，上层可根据需要重试。
- 丢包检测：依赖上层逻辑判断响应缺失或错误码，自行决定重试策略。

**章节来源**
- [UdpLayer.java:60-70](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L60-L70)
- [UdpLayerTest.java:140-170](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L140-L170)

### 与 TCP 的对比
- 可靠性：TCP 提供可靠、有序、有连接的传输；UDP 不可靠且无序。
- 延迟与开销：UDP 通常更低延迟、更低 CPU 与内存开销。
- 适用场景：
  - UDP：广播、多播、实时性要求高、允许丢包的场景。
  - TCP：需要强一致性与顺序性的批量数据访问。
- 在 jDLMS 中，两者均通过 `TransportLayer` 抽象接入，便于替换与比较。

[本节为通用指导，不涉及具体源码片段]

## 配置选项说明

### 目标地址与端口
- 通过 `TcpSettings.inetAddress()` 指定目标 IP 地址。
- 通过 `TcpSettings.port()` 指定目标端口。
- `UdpLayer` 在发送数据报时使用上述两项。

**章节来源**
- [TcpSettings.java:27-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L27-L35)
- [UdpLayer.java:120-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L120-L170)

### 数据包大小限制
- 常量 `MAX_UDP_PAYLOAD_SIZE = 65507` 字节。
- 输出缓冲达到该值即触发 flush，避免单个 UDP 报文过大导致链路分片或丢弃。

**章节来源**
- [UdpLayer.java:40-50](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L40-L50)
- [UdpLayer.java:81-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L81-L170)

### 超时配置
- 通过 `UdpLayer.setTimeout(timeout)` 设置 socket 读取超时。
- 超时后读操作抛出中断型 IO 异常，可用于检测远端无响应。

**章节来源**
- [UdpLayer.java:60-70](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L60-L70)
- [UdpLayerTest.java:140-170](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L140-L170)

### 传输协议选择
- `TcpConnectionBuilder` 根据 `InetTransportProtocol` 决定使用 `UdpLayer` 或 `TcpLayer`。
- 选择 UDP 时，所有其他网络参数仍来自 `TcpSettings`。

**章节来源**
- [TcpConnectionBuilder.java:120-150](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L150)

## 使用示例与最佳实践

### 基本用法
- 通过连接构建器选择 UDP 协议，获取 `DlmsConnection`。
- 使用返回的连接进行 DLMS 属性读写或方法调用。

```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant Builder as "TcpConnectionBuilder"
    participant Layer as "UdpLayer"
    participant Socket as "DatagramSocket"

    App->>Builder: 配置目标地址、端口、协议=UDP
    Builder->>Layer: new UdpLayer(settings)
    App->>Layer: open()
    App->>Layer: getOutpuStream().write(data)
    App->>Layer: getOutpuStream().flush()
    Layer->>Socket: send(DatagramPacket)
    App->>Layer: getInputStream().read()
    Layer->>Socket: receive()
    Socket-->>Layer: 数据报
    Layer-->>App: 字节数据
```

**图表来源**
- [TcpConnectionBuilder.java:120-150](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L120-L150)
- [UdpLayer.java:38-80](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L38-L80)
- [UdpLayer.java:120-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L120-L170)
- [UdpLayer.java:171-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L171-L259)

### 大消息分片
- 写入大于 65507 字节的数据会拆分为多个 UDP 报文。
- 建议在上层保证分片数据的完整性与顺序，例如结合 DLMS 的分块机制。

**章节来源**
- [UdpLayer.java:81-170](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L81-L170)
- [UdpLayerTest.java:120-140](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L120-L140)

### 广播与多播
- 当前 `UdpLayer` 基于固定目标地址与端口发送数据报，未暴露广播或多播 API。
- 若需要广播/多播，应在更高层扩展配置或使用自定义传输实现。

[本节为概念性说明，不涉及具体源码片段]

### 最佳实践
- 合理设置超时：在网络不稳定环境中适当增加超时时间，并结合业务重试。
- 控制单次写入大小：尽量控制在 65507 字节以内，减少分片带来的复杂性。
- 关注目标地址与端口一致性：接收端只处理匹配配置的源地址与端口，避免误收。
- 区分 UDP 与 TCP：对可靠性要求高的场景优先使用 TCP；对低延迟、广播/多播需求强的场景考虑 UDP。
- 高流量场景：在高吞吐 UDP 环境中，优先使用当前循环解析器版本的 `UdpLayer`，避免历史递归实现可能引发的栈溢出问题。

[本节为通用指导，不涉及具体源码片段]

## 故障排查指南

### 常见问题
- 读取超时：检查 `setTimeout` 是否设置过短，以及远端是否响应。
- 地址或端口不匹配：接收端会忽略非配置地址/端口的数据报，检查防火墙、NAT 与路由。
- 大消息丢失：确认应用层是否正确处理多次 UDP 报文，必要时启用上层分块与确认机制。
- 资源未释放：确保调用 `close()` 释放 socket 与内部流。
- 高流量栈溢出：如仍出现栈溢出，应确认使用的是循环解析器版本 `UdpLayer`，而不是历史递归实现。

**章节来源**
- [UdpLayer.java:60-70](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L60-L70)
- [UdpLayer.java:171-259](file://src/main/java/org/openmuc/jdlms/transportlayer/client/UdpLayer.java#L171-L259)
- [UdpLayerTest.java:140-170](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L140-L170)

### 调试建议
- 开启日志：在关键收发点记录目标地址、端口、报文长度。
- 抓包验证：使用网络抓包工具确认 UDP 报文是否到达。
- 单元测试参考：对照 `UdpLayerTest` 的收发与超时用例，快速定位问题。
- 高流量压测：在高吞吐环境下验证不会触发栈溢出，并观察读取延迟与丢包率。

**章节来源**
- [UdpLayerTest.java:43-170](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerTest.java#L43-L170)

## 结论
`UdpLayer` 提供了简洁高效的 UDP 传输能力，适合低延迟、可容忍丢包的业务场景。它通过固定目标地址与端口发送数据报，并在读取时严格校验来源，保障基础安全性。由于 UDP 本身不可靠，jDLMS 的 `UdpLayer` 未内置重传与确认机制，可靠性需由上层业务承担。针对高流量场景，当前实现已通过循环解析器替代可能导致栈溢出的递归解析逻辑，进一步提升稳定性。对于需要强一致性的场景，建议优先选择 TCP；对于广播、多播或实时性更强的场景，则可选择 UDP，并在应用层补充必要的容错策略。

[本节为总结性内容，不涉及具体源码片段]