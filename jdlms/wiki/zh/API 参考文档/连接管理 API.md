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

# 连接管理 API

<cite>
**本文引用的文件**   
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [AccessRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java)
- [ConformanceSettingConverter.java](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
</cite>

## 更新摘要
**变更内容**   
- 新增 GBT（通用块传输）适配行为说明，记录 AccessRequestProcessor 在客户端协商 GBT 时的超大 ACCESS 响应处理机制
- 更新连接生命周期方法，增加 negotiatedFeatures() 方法与 ConformanceSetting 的交互说明
- 补充 GBT 协商对连接建立和数据处理的影响

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性考虑](#性能与可靠性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文档面向 jDLMS 的连接管理 API，重点说明如何通过 ConnectionBuilder 构建不同类型的 DLMS/COSEM 连接，并对 DlmsConnection 的生命周期方法 connect()、disconnect()、close() 进行系统化说明。文档同时对比 TcpConnectionBuilder 与 SerialConnectionBuilder 的差异，给出 TCP 网络参数和串口通信参数的配置方式，并提供典型使用模式的参考路径。

**更新** 本版本新增了 GBT（通用块传输）适配行为的详细说明，包括 AccessRequestProcessor 在客户端协商 GBT 时支持通过通用块传输发送超大 ACCESS 响应，未协商时回退到 null-data 降级的行为。

本参考文档不直接粘贴代码内容，而是通过"章节来源"标注具体实现位置，便于读者在源码中进一步查阅。

## 项目结构
jDLMS 的连接管理相关代码主要位于 org.openmuc.jdlms 包下：
- 抽象连接接口与生命周期：DlmsConnection
- 连接构建器：ConnectionBuilder、TcpConnectionBuilder、SerialConnectionBuilder
- 传输与会话层设置：settings/client/TcpSettings、settings/client/SerialSettings
- 一致性设置：ConformanceSetting（包含 GENERAL_BLOCK_TRANSFER 等能力位）
- 示例客户端：sample/client/SampleClient

```mermaid
graph TB
  A["应用代码"] --> B["ConnectionBuilder<br/>链式配置"]
  B --> C["TcpConnectionBuilder<br/>TCP/UDP + Wrapper/HDLC"]
  B --> D["SerialConnectionBuilder<br/>串口 + HDLC/IEC 62056-21"]
  C --> E["SessionLayer<br/>WrapperLayer / HdlcLayer"]
  D --> F["HdlcLayer"]
  E --> G["TransportLayer<br/>TcpLayer / UdpLayer"]
  F --> H["底层 I/O（串口）"]
  G --> I["底层 I/O（网络）"]
  E -.-> J["DlmsConnection<br/>connect/disconnect/close"]
  F -.-> J
  J -.-> K["ConformanceSetting<br/>GBT 能力协商"]
```

图表来源
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [DlmsConnection.java:200-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L600)

章节来源
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)

## 核心组件
本节聚焦连接管理的核心类与方法签名、职责与返回值。

### DlmsConnection：DLMS 连接抽象
- 角色：表示一次已建立或待建立的 DLMS 会话，提供属性读取、属性写入、方法调用以及连接生命周期管理。
- 关键生命周期方法：
  - connect()
    - 作用：启动会话监听、发起关联请求、协商特性与安全套件、执行可选的 HLS 认证流程。
    - **更新** 在连接建立过程中，会解析服务器的 negotiated_conformance 并存储到 negotiatedFeatures 集合中，用于后续 GBT 能力判断。
    - 异常：IOException（底层 I/O）、JDlmsException（例如连接建立错误、认证失败）。
  - disconnect()
    - 作用：发送释放请求并等待服务端响应，随后关闭底层会话。
    - 异常：IOException；若超时则抛出 ResponseTimeoutException；若未收到预期响应可能抛出 FatalJDlmsException。
  - close()
    - 作用：关闭底层 SessionLayer。
    - 异常：IOException。
  - negotiatedFeatures()
    - **新增** 获取协商后的功能集合，包含 GENERAL_BLOCK_TRANSFER 等能力标志。
    - 返回：Set<ConformanceSetting>，表示双方协商成功的功能集。
- 业务方法摘要（非完整清单）：
  - get(...)：获取一个或多个属性值，返回 GetResult 或 List<GetResult>。
  - set(...)：设置一个或多个属性值，返回 AccessResultCode 或 List<AccessResultCode>。
  - action(...)：调用远程方法，返回 MethodResult 或 List<MethodResult>。
- 安全与密钥更新：
  - changeClientGlobalAuthenticationKey(byte[])：更新全局认证密钥。
  - changeClientGlobalEncryptionKey(byte[])：更新全局加密密钥。

**更新** GBT 适配行为：当服务器检测到 ACCESS 响应过大且客户端未协商 GENERAL_BLOCK_TRANSFER 能力时，AccessRequestProcessor 会自动降级为 null-data 响应，成功条目改为 OTHER_REASON 错误码，失败条目保留原错误码，确保副作用只执行一次。

章节来源
- [DlmsConnection.java:200-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L600)
- [DlmsConnection.java:590-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L590-L600)
- [DlmsConnection.java:921-921](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L921-L921)
- [AccessRequestProcessor.java:60-80](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L60-L80)

### ConnectionBuilder：链式配置基类
- 角色：用于以链式风格配置 DlmsConnection，最终由 build() 创建并自动连接。
- 常用配置方法（均返回 Builder 自身以支持链式调用）：
  - setSecuritySuite(SecuritySuite)：设置安全套件（认证机制、加密机制等），默认无认证。
  - setClientId(int)：设置客户端标识，默认 16（公共客户端）。
  - setLogicalDeviceId(int)：设置逻辑设备 ID，默认 1（管理逻辑设备）。
  - setResponseTimeout(int)：设置响应超时毫秒数，默认 5000。
  - setChallengeLength(int)：设置挑战长度，范围 [8, 64]，默认 64。
  - setPhysicalDeviceAddress(int)：设置物理设备地址，对 HDLC 链路有意义。
  - setReferencingMethod(ReferencingMethod)：设置 COSEM 对象寻址方式（逻辑/短名）。
  - setSnObjectMapping(Map<ObisCode, SnObjectInfo>)：预置短名映射，并自动切换为短名寻址。
  - setSystemTitle(String manufacturerId, long deviceId)：设置系统标题（制造商 ID 与设备 ID）。
  - setRawMessageListener(RawMessageListener)：启用原始消息监听（调试用，有额外开销）。
  - setSelectiveAccessValidationDisabled(boolean)：禁用选择性访问校验。
  - setHdlcMaxInformationLength(int)：设置 HDLC 最大信息长度。
- buildConnection(Settings, SessionLayer)：内部方法，负责根据 ReferencingMethod 选择 Ln/SN 连接，调用 connect()，并在连接失败时尝试 close()。

章节来源
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)

### TcpConnectionBuilder：TCP/UDP 连接构建器
- 角色：基于 TCP/IP 协议栈建立 DLMS 连接，支持 UDP 与 TCP 两种传输，以及 Wrapper 与 HDLC 两种会话层。
- 构造方式：
  - TcpConnectionBuilder(InetAddress)：指定远端 IP，端口默认为 DLMS 标准端口，会话层为 Wrapper，传输为 TCP。
  - TcpConnectionBuilder(String inetAddress)：从主机名字符串解析 InetAddress。
- 链式配置：
  - setInetAddress(InetAddress)：设置远端地址。
  - setPort(int)：设置端口号。
  - useHdlc()：选择 HDLC 会话层。
  - useWrapper()：选择 Wrapper 会话层。
  - setTranportProtocol(InetTransportProtocol)：设置传输协议（TCP/UDP），仅在 Wrapper 模式下生效。
- build()：
  - 生成 TcpSettingsImpl，构建 SessionLayer（WrapperLayer 或 HdlcLayer），再调用父类的 buildConnection() 完成连接。
- 设置接口：
  - TcpSettingsImpl 实现 TcpSettings，暴露 inetAddress()、port()、tranportProtocol()、addressPair()。

章节来源
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)

### SerialConnectionBuilder：串口连接构建器
- 角色：通过串口与电表通信，可选择 IEC 62056-21 Mode E 握手或直接 HDLC。
- 构造方式：
  - SerialConnectionBuilder(String serialPortName)：指定串口名称，默认波特率 9600，禁用握手。
- 链式配置：
  - setSerialPortName(String)：设置串口名。
  - setBaudRate(int)：设置波特率（会禁用握手）。
  - setBaudRateChangeTime(long)：设置握手过程中的波特率切换延迟（会启用握手）。
  - setIec21Address(String)：设置 IEC 62056-21 可选地址（启用握手并进行格式校验）。
  - enableHandshake()/disableHandshake()：显式启用/禁用握手。
- build()：
  - 生成 SerialSettings（HdlcSettingsImpl），使用 HdlcLayer 作为会话层，再通过 buildConnection() 完成连接。
- 设置接口：
  - HdlcSettingsImpl 实现 SerialSettings，暴露 serialPortName()、baudrate()、baudrateChangeDelay()、iec21Handshake()、iec21Address()。

章节来源
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)

## 架构总览
下图展示从应用代码到 DLMS 服务器的整体交互流程，包括构建阶段、连接阶段与数据交换阶段，特别标注了 GBT 能力协商的过程。

```mermaid
sequenceDiagram
  participant App as "应用代码"
  participant Builder as "ConnectionBuilder/Tcp/Serial"
  participant Conn as "DlmsConnection"
  participant SL as "SessionLayer"
  participant TL as "TransportLayer"
  participant Dev as "DLMS 服务器/电表"

  App->>Builder: "setSecuritySuite()/setClientId()/... 链式配置"
  App->>Builder: "build()"
  Builder->>Conn: "new Ln/SN 连接"
  Builder->>Conn: "connect()"
  Conn->>SL: "startListening(listener)"
  Conn->>SL: "send(AARQ + InitiateRequest)"
  SL->>TL: "封装/传输"
  TL-->>Dev: "底层 I/O 发送"
  Dev-->>TL: "底层 I/O 响应"
  TL-->>SL: "返回 APDU/COSEM PDU"
  SL-->>Conn: "回调 dataReceived(...)"
  Conn->>Conn: "协商特性/HLS 认证"
  Conn->>Conn: "解析 negotiated_conformance<br/>存储到 negotiatedFeatures"
  Conn-->>Builder: "返回已连接的 DlmsConnection"
  App->>Conn: "get()/set()/action()"
  Note over Conn: "ACCESS 响应过大时检查<br/>CLIENT_GBT 能力"
  Conn->>SL: "发送业务 PDU"
  SL-->>Conn: "返回响应"
  Conn-->>App: "业务结果"
  App->>Conn: "disconnect()/close()"
```

图表来源
- [ConnectionBuilder.java:200-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L200-L472)
- [DlmsConnection.java:200-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L600)
- [DlmsConnection.java:921-921](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L921-L921)
- [AccessRequestProcessor.java:60-80](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L60-L80)

## 详细组件分析

### DlmsConnection 生命周期方法详解

#### connect()
- 功能要点：
  - 启动 SessionLayer 监听器，开始接收来自底层的 APDU。
  - 构建 AARQ（ACSE 关联请求）与 InitiateRequest（DLMS 初始化请求）。
  - 根据 SecuritySuite 的 AuthenticationMechanism 选择认证策略：NONE/LOW 或 HLS2_MD5/HLS3_SHA1/HLS4_SHA256/HLS5_GMAC。
  - 对于 HLS 系列，生成客户端挑战、携带系统标题，并与服务端进行双向挑战应答，验证身份一致性。
  - 协商 Conformance（能力集），并根据服务端指示的最大 PDU 大小调整缓冲区。
  - **更新** 解析服务器的 negotiated_conformance，通过 ConformanceSettingConverter 转换为 Set<ConformanceSetting> 并存储到 negotiatedFeatures 字段。
  - 校验 ReferencingMethod（逻辑寻址或短名寻址）。
- 可能的异常：
  - IOException：底层 I/O 错误。
  - FatalJDlmsException：连接建立失败、认证失败、期望消息缺失等。
  - ResponseTimeoutException：等待响应超时。

```mermaid
flowchart TD
  Start(["connect() 入口"]) --> Listen["启动会话监听"]
  Listen --> BuildAARQ["构建 AARQ 与 InitiateRequest"]
  BuildAARQ --> AuthCheck{"认证机制?"}
  AuthCheck -->|NONE/LOW| SendInit["发送初始化请求"]
  AuthCheck -->|HLS*| GenChallenge["生成客户端挑战/系统标题"]
  GenChallenge --> SendInit
  SendInit --> WaitResp["等待 AARE/InitiateResponse"]
  WaitResp --> Validate["校验关联确认/协商特性"]
  Validate --> ParseConformance["解析 negotiated_conformance"]
  ParseConformance --> StoreFeatures["存储到 negotiatedFeatures"]
  StoreFeatures --> HLSStep{"是否 HLS?"}
  HLSStep -->|是| HLSFlow["HLS 双向挑战应答"]
  HLSStep -->|否| Ready["连接就绪"]
  HLSFlow --> Ready
  Ready --> End(["返回已连接连接"])
```

图表来源
- [DlmsConnection.java:200-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L600)
- [DlmsConnection.java:921-921](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L921-L921)
- [ConformanceSettingConverter.java:28-42](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L28-L42)

章节来源
- [DlmsConnection.java:200-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L600)
- [DlmsConnection.java:921-921](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L921-L921)

#### disconnect()
- 行为说明：
  - 发送 RLRQ（Release Request），最多重试若干次等待 RLRP。
  - 若未收到预期响应，抛出异常；否则在 finally 中调用 close() 释放资源。
- 常见异常：
  - ResponseTimeoutException：断开超时。
  - FatalJDlmsException：服务端未响应断开请求。

章节来源
- [DlmsConnection.java:200-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L600)

#### close()
- 行为说明：
  - 直接关闭底层 SessionLayer，释放网络/串口等资源。
- 异常：
  - IOException：底层关闭失败。

章节来源
- [DlmsConnection.java:200-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L600)

### GBT（通用块传输）适配行为
**新增** AccessRequestProcessor 在处理 ACCESS 请求时实现了 GBT 适配逻辑：

- **GBT 协商检测**：通过 clientNegotiatedGeneralBlockTransfer() 方法检查客户端是否在 AARQ 中提出了 GENERAL_BLOCK_TRANSFER 能力。
- **超大响应处理**：
  - 当 ACCESS 响应超过 PDU 大小限制且客户端支持 GBT 时，直接发送完整响应，由 encodeAndSend 自动通过 general-block-transfer(224) 分块传输。
  - 当客户端不支持 GBT 时，触发降级机制：将已执行的响应降级为 null-data 列表，成功条目改为 OTHER_REASON 错误码，失败条目保留原错误码。
- **副作用保证**：降级过程中不会重新执行请求，确保 SET/ACTION 操作的副作用只执行一次。

```mermaid
flowchart TD
  ProcessAccess["处理 ACCESS 请求"] --> CheckSize{"响应大小检查"}
  CheckSize -->|正常| SendNormal["正常发送响应"]
  CheckSize -->|过大| CheckGBT{"客户端支持 GBT?"}
  CheckGBT -->|是| SendGBT["通过 GBT 分块发送"]
  CheckGBT -->|否| Fallback["降级为 null-data 响应"]
  Fallback --> Downgrade["转换成功条目为 OTHER_REASON"]
  Downgrade --> PreserveFailures["保留失败条目的错误码"]
  PreserveFailures --> SendFallback["发送降级响应"]
  SendNormal --> End(["完成"])
  SendGBT --> End
  SendFallback --> End
```

图表来源
- [AccessRequestProcessor.java:60-80](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L60-L80)
- [AccessRequestProcessor.java:320-380](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L320-L380)

章节来源
- [AccessRequestProcessor.java:60-80](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L60-L80)
- [AccessRequestProcessor.java:320-380](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L320-L380)

### ConnectionBuilder 链式 API 使用要点
- 安全套件：
  - setSecuritySuite(SecuritySuite)：可配置认证机制（如 LOW、HLS 系列）与加密机制。
  - 默认无认证；如需密码认证可使用 LOW，并使用 setPassword() 设置密码。
- 客户端与设备寻址：
  - setClientId(int)：默认 16。
  - setLogicalDeviceId(int)：默认 1。
  - setPhysicalDeviceAddress(int)：HDLC 场景下设置物理设备地址。
  - setReferencingMethod(ReferencingMethod)：控制逻辑寻址或短名寻址。
- 超时与挑战：
  - setResponseTimeout(int)：控制响应超时时间。
  - setChallengeLength(int)：控制 HLS 挑战长度，需在 [8, 64] 范围内。
- 原始消息监听：
  - setRawMessageListener(RawMessageListener)：用于调试捕获出入报文。
- 选择性访问校验：
  - setSelectiveAccessValidationDisabled(boolean)：按需禁用校验以提升兼容性。

章节来源
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)

### TcpConnectionBuilder 与 SerialConnectionBuilder 差异对比

| 维度 | TcpConnectionBuilder | SerialConnectionBuilder |
| --- | --- | --- |
| 传输介质 | TCP/UDP | 串口 |
| 会话层 | Wrapper 或 HDLC | HDLC |
| 网络参数 | 主机地址、端口、传输协议(TCP/UDP) | 不适用 |
| 串口参数 | 不适用 | 波特率、握手模式、IEC 62056-21 地址、波特率切换延时 |
| 默认行为 | 默认端口为 DLMS 标准端口；默认 Wrapper+TCP | 默认波特率 9600；默认禁用握手 |
| 典型用途 | 以太网/网络电表 | RS-232/RS-485 直连电表 |
| GBT 支持 | 通过协商的 ConformanceSetting.GENERAL_BLOCK_TRANSFER 支持 | 通过协商的 ConformanceSetting.GENERAL_BLOCK_TRANSFER 支持 |

章节来源
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)

### 典型使用模式与参考路径

- 基本 TCP 连接
  - 步骤：创建 TcpConnectionBuilder -> 可选 setPort()/useWrapper()/useHdlc() -> build() -> 使用 get()/set()/action() -> 自动关闭。
  - 参考：[SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)

- 带认证的 DLMS 连接（TCP）
  - 步骤：构造 SecuritySuite（设置认证机制和密码）-> 通过 setSecuritySuite() 注入 -> TcpConnectionBuilder.build()。
  - 参考：[SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)

- 串口连接（HDLC 或 IEC 62056-21 握手）
  - 步骤：SerialConnectionBuilder(serialPortName) -> 可选 setBaudRate()/setIec21Address()/enableHandshake() -> build()。
  - 参考：[SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)

- GBT 大对象传输
  - 行为：当客户端在 AARQ 中提出 GENERAL_BLOCK_TRANSFER 能力时，超大 ACCESS 响应会自动通过 GBT 分块传输。
  - 降级：如果客户端不支持 GBT，服务器会自动降级为 null-data 响应，保持向后兼容。

```mermaid
sequenceDiagram
  participant App as "应用代码"
  participant TcpB as "TcpConnectionBuilder"
  participant SerB as "SerialConnectionBuilder"
  participant Conn as "DlmsConnection"
  participant Proc as "AccessRequestProcessor"

  App->>TcpB: "new TcpConnectionBuilder(host).setPort(port).setSecuritySuite(suite)"
  TcpB->>Conn: "build() -> connect()"
  App->>SerB: "new SerialConnectionBuilder(portName).setBaudRate(baud).setIec21Address(addr)"
  SerB->>Conn: "build() -> connect()"
  App->>Conn: "get()/set()/action()"
  Conn->>Proc: "处理 ACCESS 请求"
  Proc->>Proc: "检查 GBT 能力和响应大小"
  Proc-->>Conn: "返回正常/GBT/降级响应"
  App->>Conn: "disconnect()/close()"
```

图表来源
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [AccessRequestProcessor.java:60-80](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L60-L80)

## 依赖关系分析

```mermaid
classDiagram
  class DlmsConnection {
    +connect() void
    +disconnect() void
    +close() void
    +negotiatedFeatures() Set~ConformanceSetting~
    +get(...)
    +set(...)
    +action(...)
    +changeClientGlobalAuthenticationKey(key)
    +changeClientGlobalEncryptionKey(key)
  }

  class ConnectionBuilder {
    +setSecuritySuite(suite)
    +setClientId(id)
    +setLogicalDeviceId(id)
    +setResponseTimeout(ms)
    +setChallengeLength(len)
    +setPhysicalDeviceAddress(addr)
    +setReferencingMethod(method)
    +setSnObjectMapping(map)
    +setSystemTitle(manufacturerId, deviceId)
    +setRawMessageListener(listener)
    +setSelectiveAccessValidationDisabled(flag)
    +setHdlcMaxInformationLength(len)
    +build() DlmsConnection
  }

  class TcpConnectionBuilder {
    +setInetAddress(addr)
    +setPort(port)
    +useHdlc()
    +useWrapper()
    +setTranportProtocol(proto)
    +build() DlmsConnection
  }

  class SerialConnectionBuilder {
    +setSerialPortName(name)
    +setBaudRate(baud)
    +setBaudRateChangeTime(ms)
    +setIec21Address(addr)
    +enableHandshake()
    +disableHandshake()
    +build() DlmsConnection
  }

  class ConformanceSetting {
    <<enumeration>>
    +GENERAL_BLOCK_TRANSFER
    +GENERAL_PROTECTION
    +DELTA_VALUE_ENCODING
    +DATA_NOTIFICATION
    +ACCESS
    +MULTIPLE_REFERENCES
  }

  class AccessRequestProcessor {
    +processRequest(COSEMpdu) void
    -clientNegotiatedGeneralBlockTransfer() boolean
    -unreturnableBody(Access_Response_Body) Access_Response_Body
  }

  ConnectionBuilder <|-- TcpConnectionBuilder
  ConnectionBuilder <|-- SerialConnectionBuilder
  TcpConnectionBuilder ..> TcpSettings : "实现"
  SerialConnectionBuilder ..> SerialSettings : "实现"
  TcpConnectionBuilder --> DlmsConnection : "build()"
  SerialConnectionBuilder --> DlmsConnection : "build()"
  DlmsConnection --> ConformanceSetting : "使用"
  AccessRequestProcessor --> ConformanceSetting : "检查"
```

图表来源
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [AccessRequestProcessor.java:1-404](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L1-L404)

## 性能与可靠性考虑
- 响应超时：
  - 通过 setResponseTimeout(int) 控制；值为 0 时表示阻塞等待。
  - 在网络不稳定或高延迟环境下建议适当增大超时。
- 原始消息监听：
  - setRawMessageListener(...) 会增加编码/解码与回调开销，生产环境谨慎开启。
- PDU 大小协商：
  - connect() 会根据服务端协商的最大接收 PDU 大小动态调整缓冲，避免分片过多。
- **GBT 优化**：
  - 当客户端支持 GENERAL_BLOCK_TRANSFER 时，超大 ACCESS 响应会通过 GBT 分块传输，提高大数据量处理的效率。
  - GBT 包装采用明文外层传输，绕过安全套件的重复加解密开销。
- 重试与健壮性：
  - 连接建立与断开过程内置有限重试逻辑；若仍失败，应结合日志与 RawMessageListener 定位问题。

## 故障排查指南
- 连接建立失败
  - 现象：connect() 抛出 FatalJDlmsException 或 ResponseTimeoutException。
  - 排查点：
    - 检查 SecuritySuite 的认证机制与密码是否正确。
    - 检查系统标题、客户端 ID、逻辑/物理设备地址是否与设备匹配。
    - 打开 setRawMessageListener() 查看 AARQ/AARE 与 Initiate 交互。
    - **更新** 检查 negotiated_conformance 中的 GENERAL_BLOCK_TRANSFER 位是否正确协商。
- 断开超时
  - 现象：disconnect() 抛出 ResponseTimeoutException。
  - 排查点：
    - 检查网络连通性与设备状态。
    - 确认服务端是否正常处理 RLRQ。
- 串口通信问题
  - 现象：SerialConnectionBuilder 无法建立连接。
  - 排查点：
    - 确认串口名、波特率与握手模式是否与设备一致。
    - 若启用 IEC 62056-21 握手，确保 iec21Address 符合规则且与设备侧一致。
- 选择性访问限制
  - 现象：部分属性读/写被拒绝。
  - 排查点：
    - 根据需要调用 setSelectiveAccessValidationDisabled(true)，或在设备侧放宽访问策略。
- **GBT 相关问题**
  - 现象：ACCESS 响应过大导致连接中断或数据不完整。
  - 排查点：
    - 检查客户端是否支持 GENERAL_BLOCK_TRANSFER 能力。
    - 观察 AccessRequestProcessor 的降级逻辑是否被触发。
    - 确认 GBT 分块传输的块大小和网络稳定性。

章节来源
- [DlmsConnection.java:200-600](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L600)
- [DlmsConnection.java:921-921](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L921-L921)
- [AccessRequestProcessor.java:60-80](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/AccessRequestProcessor.java#L60-L80)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [ConnectionBuilder.java:1-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L472)

## 结论
- DlmsConnection 提供了统一的 DLMS 会话抽象，其 connect()/disconnect()/close() 构成完整的生命周期管理，新增的 negotiatedFeatures() 方法暴露了协商后的功能集合。
- ConnectionBuilder 及其子类 TcpConnectionBuilder、SerialConnectionBuilder 采用链式配置，分别覆盖网络与串口两类物理介质，并通过 Settings 接口对外暴露必要参数。
- **更新** GBT（通用块传输）适配行为确保了在大对象传输场景下的兼容性和性能：当客户端支持 GENERAL_BLOCK_TRANSFER 时，超大 ACCESS 响应通过 GBT 分块传输；不支持时自动降级为 null-data 响应，保持向后兼容。
- 典型用法遵循"构建 -> 配置 -> 连接 -> 业务操作 -> 关闭"的模式；建议在开发期开启原始消息监听以便排障，在生产环境合理设置超时与重试策略。
- 开发者可以通过检查 ConformanceSetting.GENERAL_BLOCK_TRANSFER 来了解当前连接的 GBT 能力，从而优化大数据量处理的策略。