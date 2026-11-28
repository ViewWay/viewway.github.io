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

# 传输层 API

<cite>
**本文引用的文件**   
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [Iec21Layer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java)
- [SessionLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java)
- [HdlcLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java)
- [WrapperLayer.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java)
- [SessionLayerListener.java](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayerListener.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java)
- [SerialSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [ReferencingMethod.java](file://src/main/java/org/openmuc/jdlms/settings/client/ReferencingMethod.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
</cite>

## 目录

1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心接口与职责划分](#核心接口与职责划分)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与超时特性](#性能与超时特性)
8. [错误处理与重连最佳实践](#错误处理与重连最佳实践)
9. [自定义传输层实现指南](#自定义传输层实现指南)
10. [结论](#结论)

## 引言

本参考文档聚焦 jDLMS 的传输层 API，重点说明以下目标：

- 抽象出传输层、会话层和配置层的职责边界。
- 全面记录 `StreamAccessor`、`TransportLayer`、`SessionLayer` 等核心接口。
- 详细说明 Settings 体系，包括 `Settings`、`TcpSettings`、`HdlcSettings`、`SerialSettings` 及其扩展点。
- 解释 TCP、HDLC、串口 IEC 62056-21 模式 E 的使用方式。
- 提供自定义传输层实现、错误处理和重连机制的指导。

jDLMS 在客户端侧通过“会话层 + 传输层 + 底层流访问器”的分层设计，把 DLMS-COSEM 数据单元与具体网络或串口物理通道解耦。用户通常不需要直接操作底层字节流，而是通过构建器设置参数后创建连接；但在需要扩展新协议时，可以直接实现 `TransportLayer` 或 `SessionLayer`。

## 项目结构定位

传输层相关代码主要分布在三个包中：

| 包路径 | 职责 | 关键类型 |
|---|---|---|
| `org.openmuc.jdlms.transportlayer` | 定义底层流访问抽象 | `StreamAccessor` |
| `org.openmuc.jdlms.transportlayer.client` | 客户端传输层实现 | `TransportLayer`、`TcpLayer`、`Iec21Layer` |
| `org.openmuc.jdlms.sessionlayer.client` | 会话层抽象及实现 | `SessionLayer`、`HdlcLayer`、`WrapperLayer` |
| `org.openmuc.jdlms.settings.client` | 通用及传输特定配置 | `Settings`、`TcpSettings`、`HdlcSettings`、`SerialSettings` |
| `org.openmuc.jdlms` | 面向用户的连接构建入口 | `TcpConnectionBuilder`、`SerialConnectionBuilder` |

```mermaid
graph TB
    User["用户应用"] --> Builder["连接构建器<br/>TcpConnectionBuilder / SerialConnectionBuilder"]
    Builder --> SessionLayer["会话层<br/>SessionLayer"]
    SessionLayer --> TransportLayer["传输层<br/>TransportLayer"]
    TransportLayer --> StreamAccessor["流访问器<br/>StreamAccessor"]
    SessionLayer --> Settings["配置<br/>Settings 体系"]
    TransportLayer --> Settings
```

**图示来源**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)

**章节来源**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)

## 核心接口与职责划分

### 流访问器：`StreamAccessor`

`StreamAccessor` 是传输层对底层输入输出流的统一抽象。它实现了 `AutoCloseable`，表示该对象持有可关闭的物理或逻辑通信资源。

| 方法 | 语义 | 注意事项 |
|---|---|---|
| `setTimeout(timeout)` | 设置读取超时，单位毫秒 | 非零超时使关联输入流的阻塞读在该时间内返回；零值表示无限超时 |
| `getInputStream()` | 获取输入流 | 未连接或已关闭时应抛出异常 |
| `getOutpuStream()` | 获取输出流 | 拼写为 `getOutpuStream`，这是接口契约的一部分 |
| `close()` | 关闭底层流和连接 | 由上层生命周期管理调用 |

典型使用方式是：传输层实现内部持有底层 Socket、串口或其他 I/O 通道，并通过 `StreamAccessor` 暴露可读写的字节流。

**章节来源**
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)

### 传输层接口：`TransportLayer`

`TransportLayer` 继承 `StreamAccessor`，负责打开物理通信通道、管理连接状态，并提供发送和接收字节的能力。

| 方法 | 语义 |
|---|---|
| `open()` | 打开物理层连接 |
| `isClosed()` | 判断连接是否已关闭 |
| `setTimeout()` | 从 `StreamAccessor` 继承，控制读取超时 |
| `getInputStream()` | 从 `StreamAccessor` 继承，获取输入流 |
| `getOutpuStream()` | 从 `StreamAccessor` 继承，获取输出流 |
| `close()` | 从 `StreamAccessor` 继承，关闭连接 |

注意：`TransportLayer` 本身没有 `send()` 或 `receive()` 方法。它只提供字节流和连接生命周期；具体的帧封装、分片、应答等待等逻辑通常由上层会话层完成。

**章节来源**
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)

### 会话层接口：`SessionLayer`

`SessionLayer` 是 DLMS 会话层客户端的抽象。它向上层暴露启动监听、发送数据和关闭连接的能力。

| 方法 | 语义 |
|---|---|
| `startListening(listener)` | 启动连接监听，开始接收远端数据 |
| `send(tSdu, off, len, rawMessageBuilder)` | 发送一个传输服务数据单元 |
| `close()` | 关闭会话层资源 |

`send()` 的参数说明：

| 参数 | 含义 |
|---|---|
| `tSdu` | 要发送的数据数组 |
| `off` | 起始偏移量 |
| `len` | 数据长度 |
| `rawMessageBuilder` | 用于构造原始消息日志的数据构建器 |

`SessionLayer` 也没有 `receive()` 方法；接收是通过 `SessionLayerListener.dataReceived()` 回调通知上层。

**章节来源**
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)

### 会话层监听器：`SessionLayerListener`

| 方法 | 语义 |
|---|---|
| `dataReceived(data, rawMessageBuilder)` | 收到对端数据时回调 |
| `connectionInterrupted(exception)` | 连接中断或发生 I/O 异常时回调 |

这个监听器是传输层或会话层把异步事件上报给上层的桥梁。

**章节来源**
- [SessionLayerListener.java:1-33](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayerListener.java#L1-L33)

## 架构总览

下图展示客户端常见调用链：构建器选择会话层和传输层，会话层负责 DLMS 语义包装，传输层负责物理通道，底层流访问器提供输入输出流。

```mermaid
classDiagram
    class StreamAccessor {
        +setTimeout(timeout)
        +getInputStream()
        +getOutpuStream()
        +close()
    }

    class TransportLayer {
        +open()
        +isClosed() boolean
    }

    class TcpLayer {
        -socket
        -os
        -is
        -closed
        -settings
        +open()
        +close()
        +setTimeout()
        +getInputStream()
        +getOutpuStream()
        +isClosed()
    }

    class Iec21Layer {
        -serialPort
        -is
        -os
        -closed
        -settings
        +open()
        +close()
        +setTimeout()
        +getInputStream()
        +getOutpuStream()
        +isClosed()
    }

    class SessionLayer {
        +startListening(listener)
        +send(tSdu, off, len, builder)
        +close()
    }

    class WrapperLayer {
        -eventListener
        -headerBuilder
        -transportLayer
        -settings
        -closed
        +startListening()
        +send()
        +close()
    }

    class HdlcLayer {
        -settings
        -hdlcConnection
        -closed
        +startListening()
        +send()
        +close()
    }

    TransportLayer <|-- TcpLayer
    TransportLayer <|-- Iec21Layer
    StreamAccessor <|.. TransportLayer
    SessionLayer <|.. WrapperLayer
    SessionLayer <|.. HdlcLayer
    WrapperLayer --> TransportLayer : "使用"
```

**图示来源**
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [Iec21Layer.java:1-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L298)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [HdlcLayer.java:1-306](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L306)

## 详细组件分析

### TCP 传输层：`TcpLayer`

`TcpLayer` 基于 Java `Socket` 实现 TCP 传输。其核心行为如下：

- 构造时保存 `TcpSettings`。
- `open()` 创建 Socket，并包装成带缓冲的 `DataOutputStream` 和 `DataInputStream`。
- `setTimeout()` 将超时传递给底层 Socket。
- `isClosed()` 维护内部 `closed` 状态。
- `close()` 关闭输出流、输入流，并标记连接关闭。

需要注意：

- `open()` 是同步方法，内部加锁保证不会重复打开。
- 如果创建输出流失败，会尝试安全关闭 Socket。
- 如果创建输入流失败，也会尝试关闭已经创建的输出流。
- `isClosed()` 只反映内部状态，实际 Socket 是否仍可用应由上层结合 I/O 异常判断。

```mermaid
flowchart TD
    Start["调用 open()"] --> CheckOpen{"是否已打开"}
    CheckOpen -->|是| ThrowError["抛出连接已打开异常"]
    CheckOpen -->|否| CreateSocket["创建 TCP Socket"]
    CreateSocket --> CreateOs["创建缓冲输出流"]
    CreateOs --> OsError{"输出流创建成功?"}
    OsError -->|否| CloseSocket["安全关闭 Socket"]
    CloseSocket --> ThrowIoException["抛出 I/O 异常"]
    OsError -->|是| CreateIs["创建缓冲输入流"]
    CreateIs --> IsError{"输入流创建成功?"}
    IsError -->|否| CloseStreams["关闭输出流并抛出异常"]
    IsError --> MarkOpen["标记连接已打开"]
    MarkOpen --> End["返回"]
```

**图示来源**
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)

**章节来源**
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)

### 串口 IEC 62056-21 模式 E：`Iec21Layer`

`Iec21Layer` 实现串口物理层，对应 IEC 62056-21 模式 E。它使用 jrxtx 提供的 `SerialPort` 进行串口通信，并根据 `SerialSettings` 决定是否启用握手流程。

关键流程：

1. 如果启用了 IEC 21 握手：
   - 以固定初始参数建立串口连接。
   - 发送请求消息。
   - 监听设备标识信息。
   - 根据响应确定波特率。
   - 发送确认消息。
   - 等待设备切换波特率。
   - 切换到最终波特率和帧格式。
2. 如果没有启用握手：
   - 直接使用 `SerialSettings` 中的参数建立串口连接。

超时处理方面：

- `setTimeout()` 通过 `serialPort.setSerialPortTimeout()` 设置串口读取超时。
- 握手过程中如果发生超时或 I/O 异常，会包装为 `FatalJDlmsException`，并包含原始消息十六进制信息。

```mermaid
sequenceDiagram
    participant App as "应用"
    participant Layer as "Iec21Layer"
    participant Serial as "串口设备"

    App->>Layer: "open()"
    alt "启用 IEC 21 握手"
        Layer->>Serial: "以初始参数建立连接"
        Layer->>Serial: "发送请求消息"
        Serial-->>Layer: "返回标识信息"
        Layer->>Serial: "发送确认消息"
        Layer->>Layer: "等待波特率切换延迟"
        Layer->>Serial: "切换到目标波特率和帧格式"
    else "禁用握手"
        Layer->>Serial: "按 SerialSettings 直接建立连接"
    end
    Layer-->>App: "连接打开"
```

**图示来源**
- [Iec21Layer.java:1-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L298)
- [SerialSettings.java:1-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L1-L36)

**章节来源**
- [Iec21Layer.java:1-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L298)
- [SerialSettings.java:1-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L1-L36)

### HDLC 会话层：`HdlcLayer`

`HdlcLayer` 实现 DLMS HDLC 会话层（IEC 62056-46）。它负责：

- 序列号管理。
- 发送窗口和信息帧长度协商。
- 大消息分段。
- 发送队列和缓冲。
- 通过底层 `HdlcConnection` 发送帧。
- 接收回调组装数据并通知监听器。

发送逻辑要点：

- 如果待发送数据超过最大消息长度，则分段发送。
- 第一段添加 LLC，后续段不添加 LLC。
- 每次发送前构造 HDLC 信息帧。
- 可选地通过 `RawMessageListener` 捕获原始消息。

```mermaid
flowchart TD
    Send["send(tSdu, off, len)"] --> CheckLength{"是否超过最大消息长度"}
    CheckLength -->|否| SingleFrame["发送单帧"]
    CheckLength -->|是| Segment["分段发送"]
    SingleFrame --> Encode["编码 HDLC 信息帧"]
    Segment --> EncodeFirst["发送第一段<br/>添加 LLC"]
    EncodeFirst --> Loop{"是否还有剩余数据"}
    Loop -->|是| EncodeNext["发送后续段<br/>不添加 LLC"]
    EncodeNext --> Loop
    Loop -->|否| Done["完成"]
    Encode --> Buffer["加入发送队列"]
    Buffer --> Notify["可选记录原始消息"]
    Notify --> Transmit["发送给底层 HDLC 连接"]
```

**图示来源**
- [HdlcLayer.java:1-306](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L306)

**章节来源**
- [HdlcLayer.java:1-306](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L306)

### Wrapper 会话层：`WrapperLayer`

`WrapperLayer` 是更常见的网络会话层实现。它负责：

- 在 DLMS 数据前加上 Wrapper 头部。
- 通过 `TransportLayer` 的输出流发送数据。
- 启动独立线程读取远端响应。
- 解析 `WrapperPdu` 后回调 `SessionLayerListener`。

典型交互顺序：

```mermaid
sequenceDiagram
    participant Upper as "上层 DLMS 逻辑"
    participant Wrapper as "WrapperLayer"
    participant Transport as "TransportLayer"
    participant Remote as "远端设备"

    Upper->>Wrapper: "startListening(listener)"
    Wrapper->>Transport: "open()"
    Wrapper->>Wrapper: "启动读取线程"

    Upper->>Wrapper: "send(payload)"
    Wrapper->>Wrapper: "构造 Wrapper 头部"
    Wrapper->>Transport: "写入头部+负载"
    Transport-->>Remote: "TCP/UDP 发送"

    Remote-->>Transport: "返回响应"
    Transport-->>Wrapper: "读取字节流"
    Wrapper->>Wrapper: "解析 WrapperPdu"
    Wrapper-->>Upper: "dataReceived(data)"
```

**图示来源**
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)

**章节来源**
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)

### 配置体系：Settings

#### 基础配置：`Settings`

`Settings` 是通用 DLMS 客户端配置接口，包含安全、引用方法和原始消息监听能力。

| 属性或方法 | 含义 |
|---|---|
| `systemTitle()` | 系统标题 |
| `challengeLength()` | 挑战长度 |
| `responseTimeout()` | 响应超时 |
| `clientId()` | 客户端 ID |
| `logicalDeviceId()` | 逻辑设备 ID |
| `physicalDeviceId()` | 物理设备 ID |
| `updateAuthenticationKey(key)` | 更新认证密钥 |
| `updateGlobalEncryptionKey(key)` | 更新全局加密密钥 |
| `securitySuite()` | 安全套件 |
| `referencingMethod()` | COSEM 对象的寻址方法 |
| `rawMessageListener()` | 原始消息监听器 |
| `hdlcMaxInformationLength()` | HDLC 最大信息长度 |
| `selectiveAccessValidationDisabled()` | 是否禁用选择性访问校验 |

#### TCP 配置：`TcpSettings`

`TcpSettings` 继承 `Settings`，增加网络地址、端口和传输协议。

| 属性 | 含义 |
|---|---|
| `inetAddress()` | 远端 IP 地址 |
| `port()` | 远端端口 |
| `tranportProtocol()` | 传输协议枚举 |

#### HDLC 配置：`HdlcSettings`

`HdlcSettings` 继承 `Settings`，增加 HDLC 地址对和最大信息长度。

| 属性 | 含义 |
|---|---|
| `addressPair()` | HDLC 源地址和目标地址对 |
| `hdlcMaxInformationLength()` | HDLC 最大信息长度 |

#### 串口配置：`SerialSettings`

`SerialSettings` 继承 `HdlcSettings`，进一步描述串口和 IEC 62056-21 握手参数。

| 属性 | 含义 |
|---|---|
| `serialPortName()` | 串口名称 |
| `baudrate()` | 波特率 |
| `baudrateChangeDelay()` | 波特率切换延迟 |
| `iec21Handshake()` | IEC 21 握手开关 |
| `iec21Address()` | IEC 21 可选地址 |

#### HDLC over TCP 配置：`HdlcTcpSettings`

`HdlcTcpSettings` 同时继承 `TcpSettings` 和 `HdlcSettings`，表示通过 TCP 承载 HDLC。

#### 引用方法：`ReferencingMethod`

| 值 | 含义 |
|---|---|
| `LOGICAL` | 使用逻辑名称寻址，长度为 6 字节 |
| `SHORT` | 使用短名称寻址，13 位地址，前 3 位不使用 |

**章节来源**
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [SerialSettings.java:1-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L1-L36)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)
- [ReferencingMethod.java:1-42](file://src/main/java/org/openmuc/jdlms/settings/client/ReferencingMethod.java#L1-L42)

## 依赖关系分析

### 类层次关系

```mermaid
classDiagram
    class Settings {
        +systemTitle()
        +challengeLength()
        +responseTimeout()
        +clientId()
        +logicalDeviceId()
        +physicalDeviceId()
        +updateAuthenticationKey()
        +updateGlobalEncryptionKey()
        +securitySuite()
        +referencingMethod()
        +rawMessageListener()
        +hdlcMaxInformationLength()
        +selectiveAccessValidationDisabled()
    }

    class TcpSettings
    class HdlcSettings
    class SerialSettings
    class HdlcTcpSettings

    class StreamAccessor {
        +setTimeout()
        +getInputStream()
        +getOutpuStream()
        +close()
    }

    class TransportLayer
    class TcpLayer
    class Iec21Layer

    class SessionLayer {
        +startListening()
        +send()
        +close()
    }

    class WrapperLayer
    class HdlcLayer

    Settings <|-- TcpSettings
    Settings <|-- HdlcSettings
    HdlcSettings <|-- SerialSettings
    TcpSettings <|-- HdlcTcpSettings
    StreamAccessor <|-- TransportLayer
    TransportLayer <|-- TcpLayer
    TransportLayer <|-- Iec21Layer
    SessionLayer <|-- WrapperLayer
    SessionLayer <|-- HdlcLayer
```

**图示来源**
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [HdlcSettings.java:1-29](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcSettings.java#L1-L29)
- [SerialSettings.java:1-36](file://src/main/java/org/openmuc/jdlms/settings/client/SerialSettings.java#L1-L36)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [Iec21Layer.java:1-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L298)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [HdlcLayer.java:1-306](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L306)

### 构建器与实现映射

| 构建器 | 默认会话层 | 传输层选择 | 适用场景 |
|---|---|---|---|
| `TcpConnectionBuilder` | `WrapperLayer` | TCP 或 UDP | 以太网 DLMS |
| `TcpConnectionBuilder.useHdlc()` | `HdlcLayer` | TCP 或 UDP | 通过 TCP 承载 HDLC |
| `SerialConnectionBuilder` | `HdlcLayer` | 串口 IEC 21 或直接 HDLC | 串口 DLMS |

**章节来源**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)

## 性能与超时特性

### 超时模型

| 层级 | 超时来源 | 行为 |
|---|---|---|
| `StreamAccessor` | `setTimeout(timeout)` | 控制底层输入流阻塞读取的最长时间 |
| `TcpLayer` | 底层 Socket | 超时时可能产生 Socket 超时异常 |
| `Iec21Layer` | 串口驱动 | 超时时可能抛出特定 JDlms 异常 |
| `WrapperLayer` | 读取线程 | 连接中断时回调 `connectionInterrupted` |
| 上层 DLMS | `responseTimeout()` | 由更高层决定业务级响应超时 |

### 性能建议

- 合理设置 `responseTimeout()`，避免过长等待导致应用线程阻塞。
- TCP 场景中优先使用 `WrapperLayer`，因为它直接读写流，开销较低。
- HDLC 场景中注意 `sendInformationLength` 和发送窗口大小对吞吐量的影响。
- 串口场景中，握手过程涉及多次往返和波特率切换，应预留足够时间。
- 对于长消息，HDLC 会自动分段，但会增加帧数量和网络开销。

[本节为通用性能指导，不直接分析具体源码行]

## 错误处理与重连最佳实践

### 已知错误来源

| 组件 | 错误情况 | 处理方式 |
|---|---|---|
| `TcpLayer.open()` | 连接已打开 | 抛出 I/O 异常 |
| `TcpLayer.open()` | 创建输出流或输入流失败 | 尝试安全关闭资源后抛出异常 |
| `Iec21Layer` | 串口不兼容或握手失败 | 抛出 `FatalJDlmsException` |
| `WrapperLayer` 读取线程 | 远端关闭连接 | 回调 `connectionInterrupted(EOFException)` |
| `WrapperLayer` 读取线程 | 其他 I/O 异常 | 回调 `connectionInterrupted(IOException)` |
| `HdlcLayer.close()` | 连接已关闭 | 抛出连接已关闭异常 |

### 推荐的重连策略

1. **捕获连接中断**  
   在 `SessionLayerListener.connectionInterrupted()` 中区分 EOF 和普通 I/O 异常。EOF 通常表示远端主动关闭；普通 I/O 异常可能表示网络抖动或设备不可用。

2. **重试前清理资源**  
   不要复用已关闭的 `TransportLayer` 或 `SessionLayer`。每次重连应重新创建构建器、会话层和传输层。

3. **指数退避**  
   连续失败时逐步增大重试间隔，避免快速反复连接造成资源耗尽。

4. **限制重试次数**  
   设置最大重试次数和最长重试时间，防止无限重试。

5. **区分可恢复错误**  
   仅对暂时性错误重试，例如网络超时、连接断开；认证失败、配置错误不应自动重试。

6. **监控原始消息**  
   通过 `RawMessageListener` 记录失败前后的原始报文，便于定位协议层问题。

7. **关闭顺序**  
   先关闭会话层，再关闭传输层；若底层已经关闭，应避免重复关闭引发异常。

**章节来源**
- [WrapperLayer.java:1-164](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/WrapperLayer.java#L1-L164)
- [HdlcLayer.java:1-306](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/HdlcLayer.java#L1-L306)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [Iec21Layer.java:1-298](file://src/main/java/org/openmuc/jdlms/transportlayer/client/Iec21Layer.java#L1-L298)

## 自定义传输层实现指南

### 何时需要自定义传输层

你需要实现自定义 `TransportLayer` 的场景包括：

- 支持新的物理介质，例如光纤、无线模块、私有总线。
- 需要对接现有中间件或网关。
- 需要替换底层 I/O 框架。
- 需要在传输层增加协议适配，例如自定义帧头、压缩、加密。

如果你只需要改变会话层行为，例如更换 DLMS 封装格式，应优先考虑实现 `SessionLayer`。

### 实现 `TransportLayer` 的步骤

1. **继承 `TransportLayer`**  
   实现 `open()`、`isClosed()`，以及 `StreamAccessor` 的方法。

2. **管理连接状态**  
   使用内部布尔字段跟踪连接是否打开，并在 `open()` 和 `close()` 中更新。

3. **暴露输入输出流**  
   `getInputStream()` 和 `getOutpuStream()` 必须返回当前有效连接的流。

4. **支持超时**  
   `setTimeout()` 应把超时传递给底层 I/O 通道。

5. **正确处理资源释放**  
   `close()` 必须关闭所有底层资源，并允许重复调用或至少保证幂等。

6. **考虑线程安全**  
   如果多个线程可能并发调用 `open()`、`send()`、`close()`，应在关键路径加锁。

7. **与 `Settings` 集成**  
   如果需要网络参数，可以定义新的 `Settings` 子类，或在现有 `Settings` 基础上扩展。

### 实现 `SessionLayer` 的步骤

1. **继承 `SessionLayer`**  
   实现 `startListening()`、`send()`、`close()`。

2. **定义监听器回调**  
   使用 `SessionLayerListener.dataReceived()` 上报数据，使用 `connectionInterrupted()` 上报连接异常。

3. **处理消息生命周期**  
   发送方负责封装、分片、确认；接收方负责解析、重组、去重。

4. **保持与传输层解耦**  
   会话层不应假设底层一定是 TCP 或串口；只通过 `TransportLayer` 或 `StreamAccessor` 访问字节流。

5. **记录原始消息**  
   如果上层需要调试，可通过 `RawMessageListener` 记录原始报文。

### 自定义示例骨架说明

由于文档要求不提供具体代码片段，以下以步骤形式说明自定义实现的要点：

| 步骤 | 内容 |
|---|---|
| 第一步 | 定义新的 `CustomSettings`，继承 `Settings` 并增加传输特定参数 |
| 第二步 | 实现 `CustomTransportLayer`，继承 `TransportLayer` |
| 第三步 | 在 `open()` 中建立底层连接，并初始化输入输出流 |
| 第四步 | 在 `setTimeout()` 中设置底层读取超时 |
| 第五步 | 在 `close()` 中关闭底层连接，并重置状态 |
| 第六步 | 如果需要新会话层，实现 `CustomSessionLayer` |
| 第七步 | 在 `send()` 中封装协议帧并写入输出流 |
| 第八步 | 启动读取线程或异步任务，解析响应并回调监听器 |
| 第九步 | 在连接构建器中注册新的会话层和传输层组合 |

**章节来源**
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [SessionLayer.java:1-65](file://src/main/java/org/openmuc/jdlms/sessionlayer/client/SessionLayer.java#L1-L65)
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

## 结论

jDLMS 的传输层 API 通过清晰的分层设计，将 DLMS 会话语义与物理传输通道分离：

- `StreamAccessor` 抽象底层流访问。
- `TransportLayer` 管理物理连接、输入输出流和超时。
- `SessionLayer` 管理 DLMS 会话数据单元、分片和事件回调。
- `Settings` 体系提供通用和安全相关的配置，`TcpSettings`、`HdlcSettings`、`SerialSettings` 分别表达不同传输介质的参数。

对于大多数用户，推荐使用 `TcpConnectionBuilder` 和 `SerialConnectionBuilder`；对于需要扩展新协议的开发者，可以实现 `TransportLayer` 或 `SessionLayer`，并结合 `Settings` 子接口传递传输特定参数。错误处理方面，应重点关注连接中断、超时和资源释放，并采用有界重试与指数退避策略。

[本节为总结性内容，不直接分析具体源码行]