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

# DLMS 服务器推送与未请求数据通知

<cite>
**本文引用的文件**   
- [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java)
- [EventNotification.java](file://src/main/java/org/openmuc/jdlms/EventNotification.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java)
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [jdlms-doc.adoc](file://src/docs/asciidoc/jdlms-doc.adoc)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心概念总览](#核心概念总览)
4. [架构与数据流](#架构与数据流)
5. [关键组件详解](#关键组件详解)
6. [服务端传输构建器专题](#服务端传输构建器专题)
7. [使用场景与最佳实践](#使用场景与最佳实践)
8. [依赖关系分析](#依赖关系分析)
9. [性能与可靠性考虑](#性能与可靠性考虑)
10. [故障排查指南](#故障排查指南)
11. [结论](#结论)

## 引言
本专题面向需要在 jDLMS 中处理 **DLMS/COSEM 未请求数据推送** 的用户。过去，现有用户指南对以下三个能力的覆盖不够完整：
- 客户端通过 `EventNotificationListener.onDataNotification` 接收 Green Book 的未请求 data-notification；
- 服务端通过 `DlmsServer.sendEventNotification` / `sendDataNotification` 主动推送事件和数据通知；
- 服务端传输层构建器 `DlmsServer.tcpServerBuilder`、`udpServerBuilder`、`serialServerBuilder` 的使用方式。

本文以仓库源码为依据，给出从 API 语义、调用流程到实现约束的系统说明，帮助读者正确理解并安全集成这些能力。

## 项目结构定位
该功能横跨客户端回调、服务端推送、ASN.1 消息建模以及用户指南文档：
- 客户端未请求数据回调接口位于公共 API 包；
- 服务端推送逻辑位于 server 实现包；
- ASN.1 生成的 COSEMPDU 类型被用于封装 event notification 和 data notification；
- 用户指南 AsciiDoc 已简要列出“未请求数据”“服务器推送”“服务器传输”三个章节标题，但缺少深入说明。

```mermaid
graph TB
    ClientApp["客户端应用"] --> DlmsConnection["DlmsConnection<br/>注册 EventNotificationListener"]
    DlmsConnection --> Listener["EventNotificationListener<br/>onEventNotification / onDataNotification"]
    ServerApp["服务端应用"] --> DlmsServer["DlmsServer<br/>sendEventNotification / sendDataNotification"]
    DlmsServer --> Registry["连接注册表<br/>按逻辑设备查找关联"]
    Registry --> Association["Association<br/>发送 COSEMPDU"]
    Association --> Transport["TCP / UDP / HDLC 串行传输层"]
```

**图表来源**
- [EventNotificationListener.java:41-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L41-L79)
- [DlmsConnection.java:703-755](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L703-L755)
- [DlmsServer.java:115-199](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L115-L199)
- [DlmsServer.java:242-299](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L242-L299)

**章节来源**
- [jdlms-doc.adoc:66-96](file://src/docs/asciidoc/jdlms-doc.adoc#L66-L96)

## 核心概念总览
本节区分三种容易混淆的推送语义：

| 名称 | 方向 | 典型用途 | 主要 API |
|---|---:|---|---|
| IEC 62056-53 事件通知 | 服务端 → 客户端 | 基于属性地址的属性值变化通知 | `DlmsServer.sendEventNotification`、`EventNotificationListener.onEventNotification` |
| Green Book 数据通知 | 服务端 → 客户端 | 基于 invoke-id 和优先级的未请求数据推送 | `DlmsServer.sendDataNotification`、`EventNotificationListener.onDataNotification` |
| 短名称信息报告 | 服务端 → 客户端 | 短名引用模式下的信息报告 | `DlmsServer.sendEventNotification`（内部转换为 information report） |

其中：
- **事件通知**携带属性描述符和属性值，适合“哪个属性的值变了”。
- **数据通知**携带原始 invoke-id-and-priority 字段和可选时间戳，适合“任意数据对象随业务事件推送”。
- **短名信息报告**是短名引用模式下的特殊包装：当目标逻辑设备使用短名引用时，服务器会将属性地址映射为变量名，生成 information report PDU。

**章节来源**
- [EventNotificationListener.java:41-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L41-L79)
- [DlmsServer.java:115-199](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L115-L199)
- [DlmsServer.java:201-241](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L241)

## 架构与数据流
### 客户端未请求数据接收流程
```mermaid
sequenceDiagram
    participant Meter as "远端 DLMS 设备"
    participant ClientConn as "DlmsConnection"
    participant Listener as "EventNotificationListener"
    participant App as "客户端应用"

    Meter-->>ClientConn: "收到 EVENT_NOTIFICATION 或 DATA_NOTIFICATION"
    ClientConn->>ClientConn: "解析时间戳、invoke-id、数据体"
    alt "事件通知或信息报告"
        ClientConn->>Listener: "onEventNotification(time, address, data)"
    else "Green Book 数据通知"
        ClientConn->>Listener: "onDataNotification(time, invokeIdAndPriority, data)"
    end
    Listener-->>App: "应用处理未请求数据"
```

**图表来源**
- [DlmsConnection.java:703-755](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L703-L755)
- [EventNotificationListener.java:41-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L41-L79)

### 服务端主动推送流程
```mermaid
sequenceDiagram
    participant App as "服务端应用"
    participant Server as "DlmsServer"
    participant Registry as "连接注册表"
    participant Assoc as "Association"
    participant Peer as "已关联客户端"

    App->>Server: "sendEventNotification(logicalDeviceId, address, data)"
    Server->>Registry: "按逻辑设备查找关联"
    loop "每个关联"
        Server->>Assoc: "发送 EVENT_NOTIFICATION 或 information report"
        Assoc-->>Peer: "DLMS 事件通知"
    end

    App->>Server: "sendDataNotification(logicalDeviceId, invokeIdAndPriority, time, data)"
    Server->>Registry: "按逻辑设备查找关联"
    loop "每个关联"
        Server->>Assoc: "发送 DATA_NOTIFICATION"
        Assoc-->>Peer: "DLMS 数据通知"
    end
```

**图表来源**
- [DlmsServer.java:115-199](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L115-L199)

## 关键组件详解

### 未请求数据监听接口：EventNotificationListener
`EventNotificationListener` 是客户端接收未请求数据的统一回调入口。它明确区分三类回调：

| 回调方法 | 触发条件 | 参数含义 |
|---|---|---|
| `onEventNotification` | 收到 IEC 62056-53 事件通知 | 时间戳、属性地址、属性值 |
| `onInformationReport` | 收到短名信息报告 | 时间戳、变量名、数据 |
| `onDataNotification` | 收到 Green Book 数据通知 | 时间戳、原始 invoke-id-and-priority、数据 |

默认实现中，后两个回调为空实现；因此如果只需要普通事件通知，可不重写；如果需要处理短名信息报告或未请求数据，必须显式覆写对应方法。

需要注意：
- 时间戳单位是毫秒；若远端未提供可用时间戳，则为 `0`。
- `onDataNotification` 中的 `invokeIdAndPriority` 是底层 long-invoke-id-and-priority 字段，不是高层 invoke-id。最高位表示自地址，第 30 位表示确认请求，低 28 位携带 invoke-id。
- 数据体可能为空，此时 `data` 可为 `null`。

**章节来源**
- [EventNotificationListener.java:41-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L41-L79)

### 事件通知数据模型：EventNotification
`EventNotification` 是一个不可变的数据载体，用于保存远端设备产生的事件数据。它包含：
- 属性地址；
- 新值；
- 可选时间戳。

该类提供访问属性地址、读取数据、判断是否带时间戳的方法。它更偏向于内部或旧式事件封装；当前未请求数据回调更常直接传递 `AttributeAddress` 和 `DataObject`。

**章节来源**
- [EventNotification.java:20-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L20-L82)

### 客户端连接侧的分发：DlmsConnection
`DlmsConnection` 负责：
- 持有当前注册的 `EventNotificationListener`；
- 将收到的事件通知分发到 `onEventNotification`；
- 将收到的 Green Book data-notification 分发到 `onDataNotification`。

关键点：
- 监听器通过 `setEventNotificationListener` 设置；
- 数据通知在解析出时间戳、invoke-id-and-priority 和可选数据体后，直接调用 `onDataNotification`；
- 如果连接上未注册监听器，则不会触发应用层回调。

**章节来源**
- [DlmsConnection.java:687-755](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L687-L755)

### 服务端推送 API：DlmsServer
`DlmsServer` 暴露两类主动推送方法：

#### sendEventNotification
- 向指定逻辑设备的所有已关联客户端发送事件通知；
- 如果客户端使用短名引用，则内部构造 information report，而不是标准 event notification；
- 对发送失败的连接会静默跳过，避免单个客户端失败阻塞整体推送；
- 编码失败时会抛出 `IOException`。

#### sendDataNotification
- 向指定逻辑设备的所有已关联客户端发送 Green Book data-notification；
- 支持无时间戳重载和有 `Calendar` 时间戳重载；
- 数据体允许为 `null`，表示空通知体；
- 同样对发送失败的连接静默跳过。

这两个方法都基于“逻辑设备维度”广播，而不是针对某个具体 IP 或会话。

**章节来源**
- [DlmsServer.java:115-199](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L115-L199)

### PushSetup 简化实现
`PushSetup` 是 COSEM 接口类 40 的简化建模，用于支持 push object list：
- 属性 2 保存待推送属性列表；
- 方法 1 “push” 会读取列表中属性当前值，并以事件通知形式推送给同一逻辑设备的所有连接客户端；
- 读取失败或属性访问失败的条目会被跳过；
- 该实现与 `DlmsServer.sendEventNotification` 共享相同的推送路径。

这意味着：当设备启用 push setup 时，既可以通过配置驱动自动推送，也可以由应用代码显式调用 `sendEventNotification`。

**章节来源**
- [PushSetup.java:48-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L48-L116)

## 服务端传输构建器专题
`DlmsServer` 提供三种静态构建器工厂方法，分别对应不同物理传输：

| 构建器 | 传输模型 | 适用场景 | 关键特性 |
|---|---|---|---|
| `tcpServerBuilder` | Wrapper/TCP | 传统 TCP DLMS 服务 | 可设置端口、会话层工厂；默认使用 Wrapper 会话层 |
| `udpServerBuilder` | Green Book UDP 无连接传输 | 每报文独立交换 WPDUs | 每个远程套接字地址独立关联上下文，支持空闲超时回收 |
| `serialServerBuilder` | HDLC/串行 | RS-232/RS-485 等串口场景 | 默认 8N1，一次服务一个客户端，HDLC 帧封装 |

### TcpServerBuilder
- 可通过构造函数传入端口，或使用默认 DLMS 端口；
- 支持通过 `setTcpPort` 修改端口；
- 支持通过 `setSessionLayerFactory` 切换会话层工厂；
- `build()` 创建 `ServerTcpLayer` 并启动传输层。

### UdpServerBuilder
- 适用于 Green Book Ed.10 第 7.3.3 节描述的无连接 UDP 传输；
- 每个 UDP 数据包作为独立 WPDU；
- 每个远端地址拥有独立关联上下文；
- 长时间不活跃的客户端会被回收，下次报文需重新关联。

### SerialServerBuilder
- 默认波特率为 9600；
- 串口通信始终使用 8 数据位、1 停止位、无校验；
- 波特率必须为正整数；
- 串口名不能为空；
- 默认使用 HDLC 会话层工厂。

```mermaid
flowchart TD
    Start["选择传输类型"] --> Tcp{"TCP?"}
    Tcp -->|是| TcpBuild["tcpServerBuilder(port)<br/>setTcpPort()<br/>setSessionLayerFactory()"]
    Tcp -->|否| Udp{"UDP?"}
    Udp -->|是| UdpBuild["udpServerBuilder(port)<br/>setUdpPort()"]
    Udp -->|否| Serial{"串口?"}
    Serial -->|是| SerialBuild["serialServerBuilder(name)<br/>setBaudRate()<br/>setSessionLayerFactory()"]
    Serial -->|否| Error["不支持的传输类型"]
    TcpBuild --> Build["build() 返回 DlmsServer"]
    UdpBuild --> Build
    SerialBuild --> Build
```

**图表来源**
- [DlmsServer.java:242-299](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L242-L299)
- [DlmsServer.java:300-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L300-L502)

**章节来源**
- [DlmsServer.java:242-502](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L242-L502)

## 使用场景与最佳实践

### 场景一：客户端接收未请求数据
推荐步骤：
1. 建立 `DlmsConnection`；
2. 实现 `EventNotificationListener`；
3. 覆写 `onDataNotification` 处理 Green Book 数据通知；
4. 如需要短名信息报告，也覆写 `onInformationReport`；
5. 通过 `setEventNotificationListener` 注册监听器；
6. 在回调中根据 invoke-id、数据类型和业务上下文进行路由和处理。

注意事项：
- 不要假设所有推送都有时间戳；
- 不要假设数据体一定非空；
- 回调线程行为取决于库内部实现，应避免在回调中执行耗时操作；
- 如果需要对数据通知做幂等处理，建议结合 invoke-id 或业务序列号。

### 场景二：服务端主动推送属性变化
适用场景：
- 传感器值更新；
- 报警状态变化；
- 计费周期结束后的汇总值上报。

推荐步骤：
1. 在业务逻辑中维护逻辑设备 ID；
2. 构造 `AttributeAddress` 和 `DataObject`；
3. 调用 `sendEventNotification`；
4. 如果系统使用短名引用，确保相关对象已注册短名；
5. 对异常进行日志记录，但不应因为单个客户端失败而中断整个服务。

### 场景三：服务端主动推送业务数据
适用场景：
- 非属性导向的业务事件；
- 自定义 payload 的 Green Book data-notification；
- 需要保留 invoke-id 或确认语义的上报通道。

推荐步骤：
1. 分配稳定的 invoke-id；
2. 根据是否需要时间戳选择重载；
3. 将业务数据封装为合适的 `DataObject`；
4. 调用 `sendDataNotification`；
5. 客户端在 `onDataNotification` 中解析 invoke-id 和 payload。

### 场景四：选择服务端传输
- 如果对接传统 DLMS 网关或抄表系统，优先使用 TCP；
- 如果遵循 Green Book UDP 无连接传输，使用 UDP；
- 如果部署在电表本地或通过串口直连，使用 HDLC/串行；
- UDP 场景下注意客户端重关联行为；
- 串口场景下注意物理线缆、波特率和 8N1 配置。

[本节为通用实践指导，不直接分析具体代码行]

## 依赖关系分析

```mermaid
classDiagram
    class EventNotificationListener {
        +onEventNotification(time, address, data) void
        +onInformationReport(time, variableName, data) void
        +onDataNotification(time, invokeIdAndPriority, data) void
    }

    class EventNotification {
        +attributeAddress() AttributeAddress
        +getData() DataObject
        +getTimestamp() Long
        +hasTimestamp() boolean
    }

    class DlmsConnection {
        -eventNotificationListener : EventNotificationListener
        +setEventNotificationListener(listener) void
    }

    class DlmsServer {
        +sendEventNotification(logicalDeviceId, address, data) void
        +sendDataNotification(logicalDeviceId, invokeIdAndPriority, data) void
        +sendDataNotification(logicalDeviceId, invokeIdAndPriority, time, data) void
        +tcpServerBuilder(port) TcpServerBuilder
        +udpServerBuilder(port) UdpServerBuilder
        +serialServerBuilder(name) SerialServerBuilder
    }

    class PushSetup {
        +push(params, connectionId) DataObject
    }

    DlmsConnection --> EventNotificationListener : "调用回调"
    DlmsServer --> EventNotificationListener : "间接影响客户端回调"
    PushSetup --> DlmsServer : "复用事件通知推送路径"
```

**图表来源**
- [EventNotificationListener.java:41-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L41-L79)
- [EventNotification.java:20-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L20-L82)
- [DlmsConnection.java:703-755](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L703-L755)
- [DlmsServer.java:115-199](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L115-L199)
- [PushSetup.java:84-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L84-L116)

**章节来源**
- [EventNotificationListener.java:41-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L41-L79)
- [DlmsServer.java:115-199](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L115-L199)
- [PushSetup.java:48-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L48-L116)

## 性能与可靠性考虑
- **广播推送成本**：`sendEventNotification` 和 `sendDataNotification` 会遍历逻辑设备的所有已关联客户端。逻辑设备上的连接数越多，推送开销越大。
- **异常隔离**：单个客户端发送失败不会影响其他客户端，也不会向上抛出；但编码错误仍会抛出 `IOException`。
- **大对象分片**：用户指南指出，超过协商 PDU 大小的通知会自动拆分为一般块传输块，并在客户端重组。这意味着应用不必手动分片，但仍应避免频繁推送超大对象。
- **UDP 上下文回收**：UDP 模式下长期不活跃的连接会被回收，客户端再次发送时需要重新关联；这降低了空闲资源占用，但也要求客户端具备重关联能力。
- **串口单客户端**：HDLC/串行服务器一次只服务一个客户端，不适合高并发多路接入场景。

[本节为通用性能讨论，不直接分析具体代码行]

## 故障排查指南

### 客户端没有收到 onDataNotification
可能原因：
- 未在 `DlmsConnection` 上注册 `EventNotificationListener`；
- 只实现了 `onEventNotification`，但没有覆写 `onDataNotification`；
- 远端实际发送的是 event notification，而不是 data notification；
- 网络或服务端未成功建立关联。

排查建议：
- 确认调用了 `setEventNotificationListener`；
- 同时检查 `onEventNotification` 和 `onDataNotification`；
- 使用抓包工具验证远端是否发送了 data-notification；
- 检查客户端是否处于已关联状态。

**章节来源**
- [EventNotificationListener.java:41-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L41-L79)
- [DlmsConnection.java:703-755](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L703-L755)

### 服务端推送失败但未抛异常
现象：
- 部分客户端未收到通知；
- 应用未捕获异常。

解释：
- 对于已建立连接但在发送过程中断开的客户端，实现会静默跳过；
- 这是为了避免单个失败客户端阻塞整体推送。

排查建议：
- 在服务端增加连接状态监控；
- 对 `IOException` 编码错误进行日志记录；
- 区分“编码失败”和“发送失败”两类问题。

**章节来源**
- [DlmsServer.java:115-199](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L115-L199)

### 短名模式下无法推送事件通知
现象：
- 调用 `sendEventNotification` 时报错；
- 提示没有为该对象注册短名。

解释：
- 短名引用模式下，服务器需要将属性地址转换为 variable_name；
- 如果对象不在短名表中，会抛出 `IOException`。

排查建议：
- 检查短名表是否包含目标对象；
- 检查逻辑设备 ID 是否正确；
- 确认属性编号计算符合短名规则。

**章节来源**
- [DlmsServer.java:201-241](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L201-L241)

### UDP 客户端频繁重关联
现象：
- UDP 客户端出现间歇性断开；
- 客户端需要重新发起关联。

解释：
- UDP 是无连接传输；
- 长时间不活跃的关联上下文会被回收；
- 客户端下一次报文需要重新关联。

排查建议：
- 调整空闲超时配置；
- 客户端增加保活机制；
- 服务端记录重关联次数以便分析。

**章节来源**
- [DlmsServer.java:266-275](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L275)

## 结论
jDLMS 的未请求数据推送能力由三条主线组成：
1. 客户端通过 `EventNotificationListener` 接收事件通知、短名信息报告和 Green Book 数据通知；
2. 服务端通过 `DlmsServer.sendEventNotification` 和 `sendDataNotification` 主动推送；
3. 服务端通过 `tcpServerBuilder`、`udpServerBuilder`、`serialServerBuilder` 选择 TCP、UDP 或 HDLC/串行传输。

正确使用这些 API 的关键在于：
- 明确区分事件通知与数据通知；
- 在客户端同时关注 `onEventNotification` 和 `onDataNotification`；
- 在服务端按逻辑设备维度广播，并处理短名引用差异；
- 根据部署环境选择合适的传输构建器；
- 对异常、空数据体和缺失时间戳保持健壮处理。

[本节为总结性内容，不直接分析具体文件]