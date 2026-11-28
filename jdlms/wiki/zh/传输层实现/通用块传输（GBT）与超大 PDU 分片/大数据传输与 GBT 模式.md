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

# 大数据传输与 GBT 模式

<cite>
**本文引用的文件**   
- [jdlms-doc.adoc](file://src/docs/asciidoc/jdlms-doc.adoc)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [AssociationMessenger.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java)
- [GbtHelper.java](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java)
- [GbtWindowReceiver.java](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java)
- [General_Block_Transfer.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java)
- [Read_Data_Block_Access.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java)
- [Write_Data_Block_Access.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java)
- [DataBlock_SA.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [GbtWindowTest.java](file://src/test/java/org/openmuc/jdlms/internal/GbtWindowTest.java)
</cite>

## 更新摘要
**已变更内容**   
- 新增“窗口化通用块传输”小节，说明 GBT 窗口大小支持范围、`GbtHelper.blockControl()` 三参重载以及 `GbtWindowReceiver` 的累积确认、重复重确认与间隙丢弃重传确认行为。
- 更新“核心组件”“架构总览”“详细组件分析”“性能与可靠性考虑”“故障排查指南”等章节，补充窗口化 GBT 的使用场景、限制和排错建议。
- 修正原有“窗口为 1”的绝对描述，明确当前实现同时支持窗口大小为 1 的传统路径与窗口大小大于 1 的新路径。

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性考虑](#性能与可靠性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本指南聚焦 jDLMS 中面向用户的大数据量传输场景，特别是“通用块传输”和“数据块访问模式”。当前用户文档已新增相关概念章节，但 W023 仍主要描述分片协议细节；本文在此基础上补充面向实际业务的场景化说明，包括：何时使用哪种分片机制、客户端与服务端各自承担的职责、典型交互流程、常见错误及排错建议。读者无需深入 ASN.1/APDU 细节即可理解如何正确配置和使用这些能力。

**更新** 随着 Green Book Ed.10 第 7.4.4.3 节语义落地，通用块传输不再局限于窗口大小为 1 的模式；现在可以在控制字节中编码 1 到 8 的发送窗口，由接收端按窗口边界进行累积确认，并在重复或间隙到达时触发重传确认。

## 项目结构定位
jDLMS 将分片协议实现分为三类位置：
- 用户文档与示例：`src/docs/asciidoc/jdlms-doc.adoc` 等 AsciiDoc 源文件，以及编译后的 `doc/user-guide/jdlms-doc.html`。
- 长消息的通用块传输实现：由连接层在接收时自动重组，由服务器推送模块在发送时自动切块；窗口化 GBT 的控制字节构造由 `GbtHelper` 提供，窗口化接收逻辑由 `GbtWindowReceiver` 提供。
- 属性与方法的数据块访问实现：由 LN/SN 连接类负责把 GET/SET/ACTION 拆成 IEC 62056-53 定义的块结构。

```mermaid
graph TB
    A["用户应用"] --> B["DlmsConnection<br/>连接层"]
    B --> C["DlmsLnConnection<br/>长名称连接"]
    B --> D["DlmsSnConnection<br/>短名称连接"]
    B --> E["AssociationMessenger<br/>服务器推送"]
    E --> F["General_Block_Transfer<br/>通用块传输 PDU"]
    F --> H["GbtHelper<br/>控制字节与窗口解码"]
    F --> I["GbtWindowReceiver<br/>窗口化接收与确认"]
    C --> G["DataBlock_SA / Read_Data_Block_Access / Write_Data_Block_Access<br/>数据块访问结构"]
    D --> G
```

**图示来源**
- [DlmsConnection.java:1066-1182](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1066-L1182)
- [AssociationMessenger.java:82-109](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L82-L109)
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)
- [GbtWindowReceiver.java:29-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L29-L111)
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)

**章节来源**
- [jdlms-doc.adoc:97-104](file://src/docs/asciidoc/jdlms-doc.adoc#L97-L104)

## 核心组件
- 通用块传输控制工具：`GbtHelper` 提供传统窗口为 1 的控制字节构造、含窗口大小的三参重载、窗口大小解析、序列号生成与校验。
- 窗口化通用块传输接收器：`GbtWindowReceiver` 处理窗口大小大于 1 的流，实现累积确认、重复重确认与间隙丢弃后重传确认。
- 通用块传输 ASN.1 模型：`General_Block_Transfer` 描述块控制位、块编号、确认块编号和块数据。
- 连接层接收处理：`DlmsConnection` 在收到 COSEMpdu 为通用块传输时进行按序重组，并在最后块返回后重新作为普通消息处理。
- 服务器推送分片：`AssociationMessenger` 根据最大 PDU 大小把长消息切分为通用块传输块。
- LN 数据块访问：`DlmsLnConnection` 用 `DataBlock_SA` 支持 GET 响应、SET 参数、ACTION 参数的分片。
- SN 数据块访问：`DlmsSnConnection` 用 `Read_Data_Block_Access` 和 `Write_Data_Block_Access` 支持短名称读取与写入的分片。

**更新** 核心组件中新增 `GbtWindowReceiver`，并扩展 `GbtHelper` 的能力说明；窗口化路径与传统路径共享同一控制字节格式，只是窗口字段不再固定为空。

**章节来源**
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)
- [GbtWindowReceiver.java:29-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L29-L111)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [DlmsConnection.java:1066-1182](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1066-L1182)
- [AssociationMessenger.java:82-109](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L82-L109)
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)

## 架构总览
下图展示两类大数据传输路径，以及窗口化通用块传输与传统路径的关系：

1. **服务器推送长消息**：服务端把事件通知或数据通知切分为通用块传输块；如果远端协商或实现支持窗口化 GBT，则通过控制字节的窗口字段表达窗口大小，接收端按窗口边界累积确认。
2. **属性与方法的大对象传输**：客户端调用 GET/SET/ACTION 时，如果单次 PDU 放不下，则进入数据块访问流程；SN 模式下还可通过读取数据块获取方法返回值。

```mermaid
sequenceDiagram
    participant Server as "远程 DLMS 设备"
    participant ClientConn as "DlmsConnection"
    participant App as "用户应用"
    participant ServerPush as "AssociationMessenger"
    participant LnPdu as "DlmsLnConnection"
    participant SnPdu as "DlmsSnConnection"
    participant WindowRecv as "GbtWindowReceiver"

    Note over Server,ClientConn: 场景一：服务器主动推送长消息
    Server->>ServerPush: 构造事件或数据通知
    ServerPush-->>ClientConn: General_Block_Transfer 块序列
    alt 窗口大小大于 1
        ClientConn->>WindowRecv: 按窗口边界累积确认
        WindowRecv-->>ClientConn: 重复或间隙时触发重传确认
    else 窗口大小为 1
        ClientConn->>ClientConn: 每块确认后发送下一块
    end
    ClientConn->>ClientConn: 按块编号重组
    ClientConn-->>App: 还原后的完整消息

    Note over App,Server: 场景二：GET/SET/ACTION 大对象
    App->>ClientConn: get/set/action
    ClientConn->>LnPdu: LN 数据块访问
    ClientConn->>SnPdu: SN 数据块访问
    LnPdu-->>ClientConn: 块确认与最终结果
    SnPdu-->>ClientConn: 块确认与最终结果
    ClientConn-->>App: 业务结果
```

**图示来源**
- [AssociationMessenger.java:82-109](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L82-L109)
- [DlmsConnection.java:1066-1182](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1066-L1182)
- [GbtWindowReceiver.java:62-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L62-L111)
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)

## 详细组件分析

### 窗口化通用块传输（Green Book Ed.10 第 7.4.4.3）
通用块传输的控制字节包含三部分信息：最高位表示是否最后一个块，高位三位表示发送窗口大小减一，低位四位表示序列号。窗口大小为 1 时表示传统逐块确认；窗口大小为 2 到 8 时，发送方连续发送多个块，接收方在每个窗口边界发送一次累积确认，携带最后一个按序到达的块编号。

`GbtHelper` 的关键能力：
- `blockControl(lastBlock, sequenceNumber)`：兼容旧行为的窗口大小为 1 的重载。
- `blockControl(lastBlock, sequenceNumber, windowSize)`：新增三参重载，支持窗口大小 1 到 8。
- `windowSize(control)`：从控制字节解析发送方窗口大小。
- `sequenceForBlockNumber(blockNumber)`：把基于 1 的块编号映射到 1 到 15 的序列号。
- `nextSequence(sequenceNumber)`：处理序列号 15 回绕到 1。

`GbtWindowReceiver` 的行为要点：
- 维护下一个期望的按序块编号、自上次窗口确认以来缓冲的块数，以及一个用于累积数据的缓冲区。
- 收到重复块时，立即发送累积确认，不改变缓冲区状态。
- 收到间隙块时，发送最后一个按序块的确认，清空窗口计数，等待发送方重传丢失块。
- 当按序块数量达到窗口大小时，发送一次累积确认。
- 当收到标记为最后一个块的块且该块已按序缓冲时，直接返回组装完成的原始数据，不再追加新的窗口确认。

```mermaid
flowchart TD
    Start["收到窗口化 GBT 块"] --> Parse["解析控制字节<br/>窗口大小、序列号、末块标志"]
    Parse --> Duplicate{"块编号小于期望值?"}
    Duplicate -->|是| ReAck["发送累积确认<br/>不修改缓冲区"]
    Duplicate -->|否| Gap{"块编号大于期望值?"}
    Gap -->|是| GapAck["发送最后一个按序块确认<br/>重置窗口计数"]
    Gap -->|否| Append["写入块数据<br/>推进期望块编号与窗口计数"]
    Append --> Last{"是否最后一个块?"}
    Last -->|是| Complete["返回重组后的完整数据"]
    Last -->|否| WindowCheck{"是否达到窗口大小?"}
    WindowCheck -->|是| SendWindowAck["发送窗口累积确认<br/>重置窗口计数"]
    WindowCheck -->|否| Wait["等待更多块"]
    ReAck --> End["结束"]
    GapAck --> End
    SendWindowAck --> End
    Complete --> End
    Wait --> End
```

**图示来源**
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)
- [GbtWindowReceiver.java:62-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L62-L111)
- [GbtWindowTest.java:59-166](file://src/test/java/org/openmuc/jdlms/internal/GbtWindowTest.java#L59-L166)

**更新** 本节新增对窗口大小 1 到 8、重复重确认、间隙丢弃后重传确认以及“最后一个块可在窗口中间完成流”的说明。

**章节来源**
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)
- [GbtWindowReceiver.java:29-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L29-L111)
- [GbtWindowTest.java:59-166](file://src/test/java/org/openmuc/jdlms/internal/GbtWindowTest.java#L59-L166)

### 通用块传输（General Block Transfer）
通用块传输用于处理超过协商 PDU 大小的 APDU，例如服务器主动推送的事件通知和数据通知。其关键要素如下：
- 块控制位：表示是否最后一个块、流控窗口编码和序列号。
- 块编号：标识块所属流。
- 确认块编号：客户端回显已收到的块编号。
- 块数据：承载原始 APDU 的一部分。

客户端侧逻辑要点：
- 当收到 COSEMpdu 选择为通用块传输时，不再直接交给上层，而是进入重组状态机。
- 第一个块初始化重组缓冲区；后续块必须按递增块编号到达。
- 非末块只确认块编号；末块确认后，重组缓冲被还原为原始消息并继续正常处理。
- 服务器侧推送逻辑根据 chunkSize 循环发送块，直到 last 标志为真。

```mermaid
flowchart TD
    Start["收到 COSEMpdu"] --> CheckType{"是否为通用块传输?"}
    CheckType -->|否| Normal["按普通消息处理"]
    CheckType -->|是| FirstBlock{"block_number 是否为 1<br/>且无重组上下文?"}
    FirstBlock -->|是| Init["创建重组缓冲区<br/>重置期望块编号"]
    FirstBlock -->|否| Continue["复用已有重组上下文"]
    Init --> Validate["检查 block_number 是否等于期望值"]
    Continue --> Validate
    Validate -->|不匹配| Abort["丢弃重组上下文<br/>等待下一个流开始"]
    Validate -->|匹配| Append["追加块数据到缓冲区"]
    Append --> Last{"是否最后一个块?"}
    Last -->|否| Ack["发送块确认"]
    Last -->|是| Reassemble["组装原始消息"]
    Reassemble --> Process["像新消息一样处理"]
    Ack --> End["等待下一块"]
    Abort --> End
    Process --> End
```

**图示来源**
- [DlmsConnection.java:1066-1182](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1066-L1182)
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)

**章节来源**
- [DlmsConnection.java:1066-1182](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1066-L1182)
- [AssociationMessenger.java:82-109](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L82-L109)
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)

### LN 数据块访问（GET、SET、ACTION）
LN 模式使用 `DataBlock_SA` 表达数据块，分别对应：
- GET 响应中的多块数据：客户端通过 `Get_Request_Next` 拉取后续块。
- SET 参数分片：第一个块携带属性描述符，后续块仅携带数据块。
- ACTION 参数分片：第一个块携带方法描述符，后续块仅携带 p-block。

实现特点：
- 每次发送一个块后等待服务器确认；只有确认后再发送下一块。
- 若服务器未返回预期的数据块确认类型，抛出异常提示块传输未被确认。
- 如果计算出的块载荷空间小于等于 0，说明协商的最大 PDU 太小，直接报错。

```mermaid
sequenceDiagram
    participant App as "用户应用"
    participant LnPdu as "DlmsLnConnection"
    participant Remote as "远程设备"

    App->>LnPdu: get/set/action
    LnPdu->>Remote: 首个数据块请求
    Remote-->>LnPdu: 数据块响应或确认
    alt 非最后一个块
        LnPdu->>Remote: 下一块请求
        Remote-->>LnPdu: 确认
    end
    alt 最后一个块
        LnPdu-->>App: 业务结果
    end
```

**图示来源**
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DataBlock_SA.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java#L1-L109)

**章节来源**
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DataBlock_SA.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java#L1-L109)

### SN 数据块访问（短名称读取与写入）
SN 模式使用更贴近 IEC 62056-53 的数据块访问语义：
- 读取：服务器可能返回 `DATA_BLOCK_RESULT`，客户端通过 `Block_Number_Access` 请求下一个块，直到 `last_block` 为真。
- 写入：客户端将完整 `WriteRequest` 编码后切片，使用 `Write_Data_Block_Access` 逐块发送；服务器对非末块返回块编号确认。

关键点：
- SN 读取数据块时，最终一次会把所有块拼接后解码为完整 `ReadResponse`。
- SN 写入数据块时，如果服务器没有返回预期的块编号确认，会抛出异常。
- 同样需要确保 `maxSendPduSize()` 足够容纳块头开销；否则抛出不支持块传输的错误。

```mermaid
flowchart TD
    Start["SN 读取或写入"] --> CheckPdu{"能否放入单个 PDU?"}
    CheckPdu -->|能| Single["单条请求完成"]
    CheckPdu -->|不能| Split["按块大小切分"]
    Split --> SendFirst["发送首块"]
    SendFirst --> Loop{"是否最后一块?"}
    Loop -->|否| Ack["等待块编号确认"]
    Ack --> SendNext["发送下一块"]
    SendNext --> Loop
    Loop -->|是| Final["处理最终结果"]
    Single --> End["结束"]
    Final --> End
```

**图示来源**
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)
- [Read_Data_Block_Access.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java#L1-L109)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)

**章节来源**
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)
- [Read_Data_Block_Access.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java#L1-L109)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)

### 面向用户的场景化指导
本节把技术细节转译为业务决策：

| 场景 | 推荐机制 | 原因 | 用户关注点 |
|---|---|---|---|
| 远程设备主动推送大型事件或数据通知 | 通用块传输 | 属于 APDU 级分片，客户端自动重组，业务代码无需感知 | 注册事件监听器，确保超时与重连策略合理 |
| 窗口化 GBT 可用 | 窗口大小 2 到 8 的 GBT | 减少握手往返，提升高延迟链路吞吐 | 注意远端是否支持窗口化 GBT，以及窗口大小受限于 1 到 8 |
| 读取大型属性值 | LN 数据块访问或 SN 读取数据块 | 取决于连接模式与远端能力 | 关注 GET 返回的数据块结果码 |
| 写入大型属性值 | LN SET 数据块或 SN 写入数据块 | 两者都按块确认推进，避免超大请求 | 关注块确认失败与最大 PDU 设置 |
| 调用带大型参数的方法 | LN ACTION 参数分片 | 方法参数过大时使用 p-block | 关注 ACTION 参数合法性与块确认 |

**更新** 新增“窗口化 GBT 可用”场景，强调窗口大小范围 1 到 8、控制字节编码方式以及与远端能力的兼容性。

**章节来源**
- [jdlms-doc.adoc:97-104](file://src/docs/asciidoc/jdlms-doc.adoc#L97-L104)
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)
- [GbtWindowReceiver.java:29-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L29-L111)
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)

## 依赖关系分析
通用块传输与数据块访问涉及以下主要依赖：

```mermaid
classDiagram
    class DlmsConnection {
        +handleGbtBlock(gbt)
        +sendGbtAck(blockNumber, incomingControl)
    }
    class AssociationMessenger {
        +sendLargeApdu(apduBytes)
    }
    class GbtHelper {
        +blockControl(lastBlock, sequenceNumber)
        +blockControl(lastBlock, sequenceNumber, windowSize)
        +windowSize(control)
        +nextSequence(sequenceNumber)
    }
    class GbtWindowReceiver {
        +processBlock(gbt, ackSender)
        +nextBlockNumber()
    }
    class General_Block_Transfer {
        +block_control
        +block_number
        +block_number_ack
        +block_data
    }
    class DlmsLnConnection {
        +sendSetAsBlocks()
        +sendActionAsBlocks()
    }
    class DlmsSnConnection {
        +sendSnSetAsBlocks()
        +sendPollRead()
    }
    class DataBlock_SA
    class Read_Data_Block_Access
    class Write_Data_Block_Access

    DlmsConnection --> General_Block_Transfer : "解析与重组"
    AssociationMessenger --> General_Block_Transfer : "发送分片"
    AssociationMessenger --> GbtHelper : "控制字节"
    DlmsConnection --> GbtWindowReceiver : "窗口化接收"
    GbtWindowReceiver --> GbtHelper : "窗口大小与末块判断"
    DlmsLnConnection --> DataBlock_SA : "LN 数据块"
    DlmsSnConnection --> Read_Data_Block_Access : "SN 读取"
    DlmsSnConnection --> Write_Data_Block_Access : "SN 写入"
```

**图示来源**
- [DlmsConnection.java:1066-1182](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1066-L1182)
- [AssociationMessenger.java:82-109](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L82-L109)
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)
- [GbtWindowReceiver.java:29-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L29-L111)
- [General_Block_Transfer.java:1-115](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Block_Transfer.java#L1-L115)
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)
- [DataBlock_SA.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/DataBlock_SA.java#L1-L109)
- [Read_Data_Block_Access.java:1-109](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Read_Data_Block_Access.java#L1-L109)
- [Write_Data_Block_Access.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Write_Data_Block_Access.java#L1-L99)

**章节来源**
- [DlmsConnection.java:1066-1182](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1066-L1182)
- [AssociationMessenger.java:82-109](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L82-L109)
- [GbtHelper.java:26-124](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L26-L124)
- [GbtWindowReceiver.java:29-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L29-L111)
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)

## 性能与可靠性考虑
- 最大 PDU 大小：块传输依赖协商后的 `maxSendPduSize()`；如果剩余载荷空间不足，实现会直接抛出“最大 PDU 大小不足以进行块传输”的错误。
- 窗口大小与往返次数：窗口大小为 1 时每个块都需要确认；窗口大小为 2 到 8 时，发送方可连续发送多个块，接收方在窗口边界累积确认，从而降低高延迟链路的往返开销。
- 窗口编码限制：控制字节的窗口字段只能表达 1 到 8 的窗口大小；超过 8 无法区分，因此实现上限为 8。
- 序列号循环：序列号为 1 到 15，超过 15 后回绕到 1；窗口化传输应结合块编号与序列号进行去重与恢复。
- 内存占用：重组过程会把多个块累积到缓冲区，最终再组装成原始消息；对于极大通知或属性值，应考虑连接池、超时与重试策略，避免长时间持有大量内存。
- 可靠性：窗口化接收器对重复块进行累积重确认，对间隙块丢弃并触发重传确认；窗口大小、重复块、间隙块和最后一个块的位置都会影响确认时机。块确认失败、块编号不连续、服务器未返回预期响应类型都会导致异常；应用层应记录原始 APDU 信息、块编号、控制字节和错误类型以便定位问题。

**更新** 性能与可靠性部分补充了窗口大小 1 到 8 的影响、累积确认对往返次数的改善、重复与间隙的处理策略，以及窗口化 GBT 特有的日志与诊断关注点。

[本节为通用性能建议，并结合 GbtHelper 与 GbtWindowReceiver 的行为进行扩展]

## 故障排查指南
常见问题与对应依据：

| 现象 | 可能原因 | 定位依据 |
|---|---|---|
| 收到通用块传输后长时间无响应 | 块编号不连续或重组上下文丢失 | 连接层要求按 `block_number` 顺序重组 |
| 服务器推送的消息无法被上层处理 | 末块未到达或末块确认失败 | 末块处理后才会重组并转发原始消息 |
| GET/SET/ACTION 报“最大 PDU 大小不足以进行块传输” | 协商 PDU 过小或块头开销估算不足 | LN/SN 连接在计算 `chunkSize` 时抛出该异常 |
| 块传输中途被拒绝 | 服务器未返回预期数据块确认类型 | LN 与 SN 实现分别在非末块后校验响应类型 |
| SN 写入完成后结果列表为空 | 服务器返回的确认子项未覆盖业务结果分支 | SN 写入结果遍历逻辑会填充默认结果 |
| 窗口化 GBT 确认不及时 | 远端未启用窗口化 GBT 或窗口大小不匹配 | `GbtWindowReceiver` 仅在窗口边界发送累积确认 |
| 窗口化 GBT 出现重复确认 | 网络重传导致重复块到达 | 重复块会触发累积重确认，不会破坏重组状态 |
| 窗口化 GBT 卡在某个块之后 | 中间块丢失，接收方丢弃间隙块并等待重传 | 间隙到达时发送最后一个按序块确认，使发送方从缺失块开始重传 |
| 窗口大小参数非法 | 使用了超出 1 到 8 范围的窗口大小 | `GbtHelper.blockControl()` 对窗口大小进行范围校验 |

**更新** 新增窗口化 GBT 相关故障条目，涵盖确认不及时、重复确认、间隙卡顿和窗口大小非法等场景。

**章节来源**
- [DlmsConnection.java:1134-1182](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1134-L1182)
- [GbtHelper.java:74-82](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L74-L82)
- [GbtWindowReceiver.java:62-111](file://src/main/java/org/openmuc/jdlms/internal/GbtWindowReceiver.java#L62-L111)
- [DlmsLnConnection.java:450-680](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L450-L680)
- [DlmsSnConnection.java:260-420](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L260-L420)

## 结论
jDLMS 的大数据传输能力由两层机制共同构成：面向 APDU 的通用块传输，以及面向 COSEM 属性的数据块访问。对用户而言，通常不需要直接操作底层块结构，而应根据业务场景选择合适的连接模式和 API：
- 处理服务器主动推送的大型通知时，优先利用通用块传输的自动重组；如果链路延迟较高且远端支持，可启用窗口化 GBT，使用 2 到 8 的窗口减少确认往返。
- 处理大型属性读取与写入时，优先使用 LN 或 SN 的数据块访问。
- 处理大型方法参数时，优先使用 LN ACTION 的参数分片。
- 维护者应在配置阶段关注最大 PDU 大小、超时与重连策略，并在日志中保留块编号、控制字节、响应类型与原始消息来源，从而快速定位大数据传输链路中的问题。

**更新** 结论中明确窗口化 GBT 的定位：它不是替代数据块访问，而是在通用块传输层提供更高效的窗口化确认机制；窗口大小范围为 1 到 8，其中 1 保持向后兼容，2 到 8 用于提升窗口化传输效率。