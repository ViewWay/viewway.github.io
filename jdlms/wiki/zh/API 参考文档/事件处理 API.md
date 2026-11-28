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

# 事件处理 API

<cite>
**本文引用的文件**   
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java)
- [DlmsEventListener.java](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java)
- [EventNotification.java](file://src/main/java/org/openmuc/jdlms/EventNotification.java)
- [RawMessageListener.java](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java)
- [RawMessageData.java](file://src/main/java/org/openmuc/jdlms/RawMessageData.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [ClientServerLnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java)
</cite>

## 更新摘要
**已更改内容**   
- 新增 Green Book data-notification 支持，扩展 `EventNotificationListener` 接口。
- 记录 `onDataNotification()` 回调参数：时间戳、原始 invokeIdAndPriority、可选数据负载。
- 补充 DATA_NOTIFICATION PDU 的解析与分发流程。
- 增加测试用例中 data-notification 的使用示例与行为说明。
- 在事件类型总览中区分 COSEM event notification、information report 与 data notification。

## 目录
1. [引言](#引言)
2. [项目结构中的事件相关位置](#项目结构中的事件相关位置)
3. [核心组件总览](#核心组件总览)
4. [架构与数据流](#架构与数据流)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与线程安全注意事项](#性能与线程安全注意事项)
8. [完整示例流程](#完整示例流程)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 引言
本文件面向 jDLMS 客户端的事件处理 API，重点说明：
- COSEM 异步事件通知的订阅与分发机制。
- Green Book data-notification 的异步推送能力。
- 原始消息监听能力，用于捕获网络层与协议层消息。
- 事件对象的数据结构与字段含义。
- 连接生命周期、异常关闭回调与资源清理最佳实践。

在当前仓库中，COSEM 事件监听通过 `DlmsConnection.setEventNotificationListener(EventNotificationListener)` 注册；`EventNotificationListener` 当前统一承载三类下行事件：
1. COSEM event notification：传统属性级事件。
2. information report：短名信息报告。
3. data notification：Green Book data-notification，携带可选项时间戳、原始 invokeIdAndPriority 和可选数据负载。

此外，`DlmsEventListener` 和 `EventNotification` 是独立的旧式接口与数据结构，用于描述“远程设备发送事件”这一概念。本文会同时记录这两条路径，并明确它们在当前实现中的差异。

## 项目结构中的事件相关位置
- COSEM 事件监听入口：
  - `DlmsConnection`：负责接收来自会话层的下行数据，解析 COSEM PDU，并根据 PDU 类型调用事件监听器。
  - `EventNotificationListener`：当前主回调接口，包含 `onEventNotification`、`onInformationReport` 与新增的 `onDataNotification`。
- 原始消息监听入口：
  - `ConnectionBuilder.setRawMessageListener(...)`：在构建连接前设置。
  - `Settings.rawMessageListener()`：将监听器注入到连接运行时。
  - `DlmsConnection.SessionLayerListenerImpl.dataReceived(...)`：在网络层数据到达时构造 `RawMessageData` 并回调。
- 事件数据结构：
  - `EventNotification`：封装属性地址、新值和时间戳。
  - `RawMessageData`：封装消息来源、完整字节、APDU（含 ACSE 与 COSEM）。

**章节来源**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [EventNotificationListener.java:27-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L27-L79)
- [ConnectionBuilder.java:285-305](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L285-L305)
- [Settings.java:48-48](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L48-L48)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)

## 核心组件总览
- `DlmsConnection`
  - 抽象连接基类，维护会话层、入队队列、响应队列、安全套件、帧计数器等。
  - 提供 COSEM 事件监听注册方法，并在会话层回调中分发事件。
  - 对三种 COSEM PDU 类型分别进行事件处理：
    - `EVENT_NOTIFICATION_REQUEST`
    - `INFORMATIONREPORTREQUEST`
    - `DATA_NOTIFICATION`
- `EventNotificationListener`
  - `onEventNotification(long time, AttributeAddress address, DataObject data)`：传统 COSEM 事件通知。
  - `onInformationReport(long time, int variableName, DataObject data)`：短名信息报告。
  - `onDataNotification(long time, long invokeIdAndPriority, DataObject data)`：Green Book data-notification。
- `DlmsEventListener`
  - 面向“远程站发送事件”的通用监听器接口，包含：
    - `onEventReceived(EventNotification event)`
    - `connectionClosed(IOException e)`
- `EventNotification`
  - 不可变事件数据载体，包含：
    - 属性地址
    - 新值
    - 可选时间戳
- `RawMessageListener`
  - 原始消息监听器，捕获客户端与服务端之间的报文。
- `RawMessageData`
  - 原始消息数据载体，包含：
    - 消息来源：客户端或服务端
    - 完整报文字节数组
    - APDU：ACSE PDU 与 COSEM PDU 的封装

**章节来源**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)
- [EventNotificationListener.java:27-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L27-L79)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [RawMessageData.java:201-265](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L201-L265)

## 架构与数据流
下图展示从网络层到应用层事件分发的关键路径，包括新增的 Green Book data-notification：

```mermaid
graph TB
    subgraph "传输与会话层"
        TL["传输层<br/>TCP/UDP"] --> SL["会话层<br/>Wrapper/HDLC"]
    end

    subgraph "jDLMS 客户端"
        DC["DlmsConnection"]
        SLL["SessionLayerListenerImpl"]
        EV["事件监听器<br/>EventNotificationListener"]
        RML["原始消息监听器<br/>RawMessageListener"]
    end

    subgraph "远端 DLMS 服务器"
        SRV["DLMS/COREM 服务器"]
    end

    TL --> SL --> DC
    DC --> SLL
    SLL -->|解析 COSEM PDU| DC
    DC -->|EVENT_NOTIFICATION_REQUEST| EV
    DC -->|INFORMATIONREPORTREQUEST| EV
    DC -->|DATA_NOTIFICATION| EV
    SLL -->|捕获原始报文| RML
    SRV <---> TL
```

**图表来源**
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)

## 详细组件分析

### DlmsConnection 与 COSEM 事件分发
- 事件监听注册：
  - 通过 `setEventNotificationListener(EventNotificationListener)` 注册或注销事件监听器。
- 事件分发逻辑：
  - 会话层回调 `dataReceived(data, rawMessageBuilder)` 后，`DlmsConnection` 解析得到 COSEM PDU。
  - 对以下三种 PDU 进行事件处理：
    - `EVENT_NOTIFICATION_REQUEST`：解析属性描述符与属性值，转换为 `AttributeAddress` 与 `DataObject`，并通过 `onEventNotification` 上报。
    - `INFORMATIONREPORTREQUEST`：遍历变量访问规范与值列表，通过 `onInformationReport` 上报信息报告条目。
    - `DATA_NOTIFICATION`：解析 COSEM 日期时间、原始 `long_invoke_id_and_priority` 字段以及可选 notification body 数据，通过 `onDataNotification` 上报。
- 时间戳解码：
  - COSEM event notification 使用 AXDR GeneralizedTime 或 CosemDateTime 形式；内部尝试解码为毫秒级时间戳。
  - information report 使用 AXDR GeneralizedTime；缺失或无法解析时返回零值。
  - data notification 使用 COSEM date-time 八位组串；若为空或无法解析，则返回零值。

```mermaid
sequenceDiagram
    participant Server as "DLMS 服务器"
    participant Session as "会话层"
    participant Conn as "DlmsConnection"
    participant Listener as "EventNotificationListener"

    Server-->>Session: "EVENT_NOTIFICATION_REQUEST / INFORMATIONREPORTREQUEST / DATA_NOTIFICATION"
    Session-->>Conn: "dataReceived(data, builder)"
    Conn->>Conn: "解析 COSEM PDU"
    alt "传统事件通知"
        Conn->>Listener: "onEventNotification(时间, 属性地址, 数据)"
    else "信息报告"
        loop "遍历报告项"
            Conn->>Listener: "onInformationReport(时间, 变量编号, 数据)"
        end
    else "Green Book data-notification"
        Conn->>Listener: "onDataNotification(时间, invokeIdAndPriority, 数据)"
    end
```

**图表来源**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)

**章节来源**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)

### EventNotificationListener 接口与三类事件
`EventNotificationListener` 是当前 jDLMS 客户端事件处理的主回调接口，支持三类下行事件：

#### onEventNotification：传统 COSEM 事件通知
- 适用场景：远端设备主动上报某个属性的变化。
- 参数：
  - `time`：事件时间戳，单位毫秒；若无时间戳则为 0。
  - `address`：事件对应的 `AttributeAddress`，包含类 ID、OBIS 实例 ID、属性 ID。
  - `data`：事件携带的新值，类型为 `DataObject`。

#### onInformationReport：短名信息报告
- 适用场景：远端设备按短名变量上报指标或状态。
- 参数：
  - `time`：报告时间戳，单位毫秒；若无可用时间戳则为 0。
  - `variableName`：短名变量编号。
  - `data`：报告值，类型为 `DataObject`。

#### onDataNotification：Green Book data-notification
- 适用场景：Green Book data-notification 推送，通常用于批量或结构化数据上报。
- 参数：
  - `time`：notification 时间戳，单位毫秒；若 COSEM date-time 缺失或无法解析则为 0。
  - `invokeIdAndPriority`：原始的 `long_invoke_id_and_priority` 字段。最高位表示是否为自地址通知，第 30 位表示确认请求，低 28 位携带 invoke id。
  - `data`：notification body 中的数据值；若未携带数据负载，则为 `null`。

```mermaid
classDiagram
    class EventNotificationListener {
        +onEventNotification(time, address, data)
        +onInformationReport(time, variableName, data)
        +onDataNotification(time, invokeIdAndPriority, data)
    }

    class AttributeAddress
    class DataObject

    EventNotificationListener --> AttributeAddress : "onEventNotification 使用"
    EventNotificationListener --> DataObject : "三类事件均可能使用"
```

**图表来源**
- [EventNotificationListener.java:27-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L27-L79)

**章节来源**
- [EventNotificationListener.java:27-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L27-L79)
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)

### DlmsEventListener 与 EventNotification
- `DlmsEventListener`：
  - `onEventReceived(EventNotification event)`：当远端设备发送事件时触发。
  - `connectionClosed(IOException e)`：监听期间发生 IO 异常，底层连接自动关闭时触发。
- `EventNotification`：
  - `attributeAddress()`：事件对应的属性地址。
  - `getData()`：事件携带的新值，类型为 `DataObject`。
  - `getTimestamp()`：远端生成事件的时间戳，可能为空。
  - `hasTimestamp()`：判断是否包含时间戳。

注意：在当前实现中，COSEM 事件主路径使用的是 `EventNotificationListener`；`DlmsEventListener` 可作为更通用的事件模型参考，但并非当前 `DlmsConnection` 直接调用的主回调。

```mermaid
classDiagram
    class DlmsEventListener {
        +onEventReceived(event)
        +connectionClosed(exception)
    }

    class EventNotification {
        +attributeAddress()
        +getData()
        +getTimestamp()
        +hasTimestamp()
    }

    class AttributeAddress
    class DataObject

    DlmsEventListener --> EventNotification : "回调参数"
    EventNotification --> AttributeAddress : "包含"
    EventNotification --> DataObject : "包含"
```

**图表来源**
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)

**章节来源**
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)

### RawMessageListener 与 RawMessageData
- 设置方式：
  - 在构建连接时使用 `ConnectionBuilder.setRawMessageListener(RawMessageListener)`。
  - 构建完成后，`Settings.rawMessageListener()` 提供运行时访问。
- 触发时机：
  - 会话层收到下行数据时，`DlmsConnection.SessionLayerListenerImpl.dataReceived(...)` 会构造 `RawMessageData` 并调用 `messageCaptured(...)`。
- 数据来源：
  - `MessageSource.CLIENT`：客户端发送的消息。
  - `MessageSource.SERVER`：服务端发送的消息。
- APDU 信息：
  - `Apdu.getCosemPdu()`：COSEM PDU，可能在优雅断开时为 null。
  - `Apdu.getAcsePdu()`：ACSE PDU，可能为 null。
- COSEM PDU：
  - `CosemPdu.getCipheredCosemPdu()`：加密后的 COSEM PDU，可能为 null。
  - `CosemPdu.getPlainCosemPdu()`：明文 COSEM PDU。

```mermaid
flowchart TD
    Start["会话层收到数据"] --> Build["构建 RawMessageData"]
    Build --> Source{"消息来源"}
    Source -->|客户端| Client["MessageSource.CLIENT"]
    Source -->|服务端| Server["MessageSource.SERVER"]
    Client --> Callback["调用 messageCaptured(rawMessageData)"]
    Server --> Callback
    Callback --> End["监听器处理完成"]
```

**图表来源**
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [RawMessageData.java:201-265](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L201-L265)

**章节来源**
- [ConnectionBuilder.java:285-305](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L285-L305)
- [Settings.java:48-48](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L48-L48)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [RawMessageData.java:201-265](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L201-L265)

### subscribeEvent() 与 unsubscribeEvent() 的文档说明
根据当前仓库源码：
- `DlmsConnection` 并未暴露名为 `subscribeEvent()` 或 `unsubscribeEvent()` 的方法。
- 实际的事件订阅方式为 `setEventNotificationListener(EventNotificationListener listener)`：
  - 传入非空监听器即表示订阅。
  - 传入 `null` 表示注销监听器。
- 如果你需要在现有 API 上实现 `subscribeEvent()` 与 `unsubscribeEvent()` 语义，可在上层封装：
  - `subscribeEvent(listener)`：调用 `setEventNotificationListener(listener)`。
  - `unsubscribeEvent()`：调用 `setEventNotificationListener(null)`。

**章节来源**
- [DlmsConnection.java:670-684](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L684)

### Green Book data-notification 处理要点
新增的 `onDataNotification()` 主要用于处理 Green Book data-notification。其处理特点如下：

- 时间戳来源：
  - 来自 `Data_Notification.date_time`，由 `decodeNotificationDateTime()` 解码为毫秒时间戳。
  - 如果 date_time 未使用、为空或无法解码为 `CosemDateTime`，则返回 0。
- invokeIdAndPriority：
  - 直接使用 `long_invoke_id_and_priority` 原始值。
  - 最高位表示 self-addressed。
  - 第 30 位表示 confirmation request。
  - 低 28 位为 invoke id。
- 数据负载：
  - 仅当 `notification_body.data_value.isUsed()` 时，才将数据转换为 `DataObject`。
  - 否则 `data` 为 `null`。
- 测试验证：
  - `ClientServerLnTest.dataNotificationIsDeliveredToClient()` 验证了 server 发送 data-notification 后，client 能正确回调 `onDataNotification()`，并可读取时间戳与 invokeIdAndPriority。

**章节来源**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [ClientServerLnTest.java:254-310](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L254-L310)

## 依赖关系分析
- `DlmsConnection` 依赖：
  - `SessionLayer`：获取下行数据。
  - `Settings`：读取安全套件、原始消息监听器、引用方法等配置。
  - `APduBlockingQueue`、`ResponseQueue`：入队与响应队列。
- `RawMessageData` 依赖：
  - `HexConverter`：用于日志输出。
  - `DatatypeConverter`：用于十六进制打印。
- `EventNotification` 依赖：
  - `AttributeAddress`、`DataObject`：事件业务数据。

```mermaid
classDiagram
    class DlmsConnection {
        +setEventNotificationListener(listener)
        -processEventPdu(pdu)
        -SessionLayerListenerImpl
    }

    class Settings {
        +rawMessageListener()
        +securitySuite()
    }

    class RawMessageListener {
        +messageCaptured(rawMessageData)
    }

    class RawMessageData {
        +getMessageSource()
        +getMessage()
        +getApdu()
    }

    class EventNotification {
        +attributeAddress()
        +getData()
        +getTimestamp()
    }

    DlmsConnection --> Settings : "读取配置"
    DlmsConnection --> RawMessageListener : "回调原始消息"
    DlmsConnection --> EventNotification : "创建事件数据"
```

**图表来源**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)
- [Settings.java:48-48](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L48-L48)
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [EventNotification.java:1-82](file://src/main/java/org/openmuc/jdlms/EventNotification.java#L1-L82)

**章节来源**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)
- [Settings.java:26-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L26-L53)

## 性能与线程安全注意事项
- 原始消息监听的性能影响：
  - `ConnectionBuilder.setRawMessageListener(...)` 注释明确指出：监听数据会带来额外计算开销。
- 线程模型建议：
  - 事件回调与原始消息回调可能由底层 I/O 线程触发。
  - 建议在监听器实现中避免阻塞操作；如需耗时处理，应转交给线程池或异步任务。
- 异常隔离：
  - 监听器实现应捕获自身异常，防止单个监听器失败影响其他监听器或连接运行。
- 时间戳处理：
  - 事件时间戳可能缺失或无法解析；使用时应先判断是否存在再消费。
- data-notification 特殊注意点：
  - `onDataNotification` 的 `data` 可能为 `null`，调用方必须先判空。
  - `invokeIdAndPriority` 是原始长整型字段，不要直接当作普通 invoke id 使用，应按位解析其语义。

**章节来源**
- [ConnectionBuilder.java:285-305](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L285-L305)
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)

## 完整示例流程
以下为“从零开始”的事件处理与原始消息监听流程说明。为避免直接粘贴源码，这里以步骤形式给出实现要点与对应源码位置。

### 1. 配置并构建连接
- 使用 `TcpConnectionBuilder` 或 `SerialConnectionBuilder` 构建连接。
- 通过 `setRawMessageListener(...)` 设置原始消息监听器。
- 构建完成后获得 `DlmsConnection` 实例。

**参考位置**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [ConnectionBuilder.java:285-305](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L285-L305)

### 2. 注册 COSEM 事件监听器
- 实现 `EventNotificationListener`。
- 在 `onEventNotification(...)` 中处理 COSEM 事件通知。
- 在 `onInformationReport(...)` 中处理信息报告条目。
- 在 `onDataNotification(...)` 中处理 Green Book data-notification。
- 调用 `DlmsConnection.setEventNotificationListener(...)` 完成注册。
- 不再需要时传入 `null` 注销监听器。

**参考位置**
- [DlmsConnection.java:670-684](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L684)
- [EventNotificationListener.java:27-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L27-L79)

### 3. 处理不同类型的 COSEM 事件
- COSEM 事件通知：
  - 从 `AttributeAddress` 获取类 ID、实例 ID、属性 ID。
  - 从 `DataObject` 获取属性新值。
  - 使用 `timestamp` 做时序判断或日志标注。
- 信息报告：
  - 遍历报告项，按变量编号匹配不同业务指标。
  - 对每个变量值进行类型转换与业务处理。
- Green Book data-notification：
  - 检查 `data` 是否为 `null`。
  - 使用 `invokeIdAndPriority` 解析 self-addressed 与 confirmation request 标志。
  - 使用 `time` 做数据上报时序标记。

**参考位置**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [EventNotificationListener.java:27-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L27-L79)
- [ClientServerLnTest.java:254-310](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L254-L310)

### 4. 处理原始消息
- 实现 `RawMessageListener.messageCaptured(...)`。
- 通过 `RawMessageData.getMessageSource()` 区分客户端与服务端。
- 通过 `RawMessageData.getMessage()` 获取完整字节。
- 通过 `RawMessageData.getApdu()` 获取结构化 APDU：
  - `getCosemPdu()` 查看 COSEM PDU。
  - `getAcsePdu()` 查看 ACSE PDU。
- 对于加密场景，可使用 `CosemPdu.getCipheredCosemPdu()` 与 `getPlainCosemPdu()` 辅助诊断。

**参考位置**
- [RawMessageListener.java:1-38](file://src/main/java/org/openmuc/jdlms/RawMessageListener.java#L1-L38)
- [RawMessageData.java:1-200](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L1-L200)
- [RawMessageData.java:201-265](file://src/main/java/org/openmuc/jdlms/RawMessageData.java#L201-L265)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)

### 5. 清理资源与连接关闭
- 如果需要使用 `DlmsEventListener.connectionClosed(...)` 语义：
  - 在监听器中捕获连接关闭异常，执行资源释放、状态重置、重连逻辑。
- 如果使用 `EventNotificationListener`：
  - 在连接关闭前应注销监听器：调用 `setEventNotificationListener(null)`。
  - 关闭连接：调用 `DlmsConnection.close()`（实现 `AutoCloseable`）。

**参考位置**
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [DlmsConnection.java:670-684](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L684)

## 故障排查指南
- 事件未触发：
  - 确认已调用 `setEventNotificationListener(...)` 且监听器不为 null。
  - 检查远端设备是否启用事件推送与信息报告。
  - 检查 PDU 类型是否为 `EVENT_NOTIFICATION_REQUEST`、`INFORMATIONREPORTREQUEST` 或 `DATA_NOTIFICATION`。
- time 为零：
  - 远端未携带时间戳或时间格式无法解析时，`onEventNotification`、`onInformationReport`、`onDataNotification` 的时间戳都可能为 0。
- data-notification 数据为空：
  - `onDataNotification` 的 `data` 可能为 `null`，需先判空。
- 原始消息无输出：
  - 确认是否在构建连接前设置了 `setRawMessageListener(...)`。
  - 注意该功能有额外性能开销，生产环境谨慎开启。
- 连接异常关闭：
  - 监听器中应处理 `IOException`，避免监听器异常传播导致问题扩大。
  - 在连接关闭后不应继续使用原连接发送命令。

**章节来源**
- [DlmsConnection.java:670-810](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L670-L810)
- [DlmsConnection.java:940-1094](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L940-L1094)
- [DlmsEventListener.java:1-47](file://src/main/java/org/openmuc/jdlms/DlmsEventListener.java#L1-L47)
- [ConnectionBuilder.java:285-305](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L285-L305)

## 结论
- jDLMS 的 COSEM 事件处理主要通过 `DlmsConnection.setEventNotificationListener(...)` 完成；当前仓库没有 `subscribeEvent()` 与 `unsubscribeEvent()` 这两个方法名，但其行为可通过传入监听器或 null 来实现订阅与注销。
- `EventNotificationListener` 是当前实现的主路径，支持三类事件：
  - COSEM event notification
  - information report
  - Green Book data-notification
- `DlmsEventListener` 与 `EventNotification` 提供了更通用的事件模型与数据结构，适合跨模块或历史兼容场景。
- `RawMessageListener` 与 `RawMessageData` 提供网络层与协议层原始消息的捕获能力，适用于调试、审计与监控。
- 在生产环境中，应重视线程安全、异常隔离、性能开销与资源清理，确保事件处理的稳定性与可观测性。
- 新增的 `onDataNotification()` 使 jDLMS 客户端能够接收 Green Book data-notification，并结合时间戳与原始 invokeIdAndPriority 字段进行业务处理。