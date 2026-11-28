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

# API 参考文档

<cite>
**本文引用的文件**   
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [ConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [SerialConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
- [EventNotificationListener.java](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [DataObject.java](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java)
- [PushSetup.java](file://src/main/java/org/openmuc/jdlms/PushSetup.java)
</cite>

## 更新摘要
**已进行的变更**   
- 新增 EventNotificationListener 接口文档，包含事件通知、信息报告和数据通知三种回调
- 更新 AuthenticationMechanism 枚举，新增 HLS7_ECDSA 认证机制
- 扩展 SecuritySuite 安全套件，新增 AES_GMC_256 加密算法和 ECDSA 支持
- 增加四个新的 SecuritySuiteBuilder 方法：setDedicatedKey、setEcPrivateKey、setEcPeerPublicKey、setGeneralProtection
- 更新 ConformanceSetting 常量，新增六个 Blue Book Ed.16 特性标志
- 增强 DataObject 类型，新增 BCD 编码支持和 BigInteger 工厂方法
- 新增 PushSetup 推送设置对象文档
- 补充 LogicalDevice.ClientAccessRights 相关配置说明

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
本文件面向 jDLMS 客户端侧 API，重点围绕以下主题：
- DlmsConnection 的公共数据访问方法：get、set、action、事件通知。
- ConnectionBuilder 链式配置：引用方式、超时、系统标题、安全套件、HDLC 参数等。
- TcpConnectionBuilder 与 SerialConnectionBuilder 的差异与具体选项。
- SecuritySuite 安全套件及 AuthenticationMechanism 认证机制的配置与约束。
- **新增** EventNotificationListener 事件监听器接口，支持事件通知、信息报告和数据通知。
- **新增** HLS7_ECDSA 认证机制和 AES_GMC_256 加密算法支持。
- **新增** PushSetup 推送设置对象和增强的 DataObject 类型支持。
- 每个 API 均提供调用模式说明与最佳实践建议（不直接粘贴源码）。

## 项目结构
jDLMS 将 DLMS/COSEM 客户端功能按层次组织：
- 顶层客户端 API：DlmsConnection、ConnectionBuilder、TcpConnectionBuilder、SerialConnectionBuilder。
- 安全能力：SecuritySuite、AuthenticationMechanism。
- 事件处理：EventNotificationListener 接口用于接收非请求型事件。
- 会话层与传输层由内部类封装，通过 Builder 暴露给使用者。

```mermaid
graph TB
    A["应用代码"] --> B["ConnectionBuilder<br/>链式配置"]
    B --> C["TcpConnectionBuilder<br/>TCP/UDP + HDLC/Wrapper"]
    B --> D["SerialConnectionBuilder<br/>串口 + HDLC"]
    C --> E["DlmsLnConnection / DlmsSnConnection<br/>构建并连接"]
    D --> E
    E --> F["DlmsConnection<br/>get/set/action/事件监听"]
    E --> G["SecuritySuite<br/>加密与认证策略"]
    F --> H["EventNotificationListener<br/>事件回调接口"]
    G --> I["HLS7_ECDSA/AES_GMC_256<br/>新安全机制"]
```

**图表来源**
- [ConnectionBuilder.java:201-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L201-L472)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

## 核心组件
本节总结对外暴露的关键 API 职责与交互边界。

- DlmsConnection：面向应用的 DLMS 操作入口，提供属性读取、属性写入、方法调用、优雅断开、事件通知监听、动态密钥更新等能力。
- ConnectionBuilder：抽象链式配置器，负责引用方式、超时、系统标题、物理设备地址、安全套件、原始消息监听、选择性访问校验开关等；最终 build() 创建已连接的 DlmsConnection。
- TcpConnectionBuilder：基于 TCP/UDP 的传输构建器，支持 HDLC 或 Wrapper 会话层，以及 UDP/TCP 传输协议选择。
- SerialConnectionBuilder：基于串口的构建器，支持 IEC 62056-21 握手与 HDLC 直连，提供波特率、握手、可选地址等配置。
- SecuritySuite：描述认证机制、加密算法与安全策略，并提供 builder 完成校验与构建。
- AuthenticationMechanism：枚举定义支持的认证级别与 HLS 变体，**新增 HLS7_ECDSA**。
- **新增** EventNotificationListener：事件通知回调接口，支持事件通知、信息报告和数据通知三种回调类型。
- **新增** PushSetup：推送设置对象，实现 DLMS 接口类 40，用于配置自动推送的数据项列表。

**章节来源**
- [DlmsConnection.java:120-220](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L120-L220)
- [ConnectionBuilder.java:1-120](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L120)
- [TcpConnectionBuilder.java:1-120](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L120)
- [SerialConnectionBuilder.java:1-120](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L120)
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

## 架构总览
DlmsConnection 在建立连接时执行 ACSE 关联协商、Initiate 协商与 HLS 认证流程，随后进入正常 COSEM 服务交互。**新增** EventNotificationListener 用于接收服务器推送的非请求事件。

```mermaid
sequenceDiagram
    participant App as "应用"
    participant Builder as "ConnectionBuilder/Tcp/Serial"
    participant Conn as "DlmsConnection"
    participant Session as "SessionLayer"
    participant Server as "DLMS 服务器"
    participant Listener as "EventNotificationListener"

    App->>Builder: 配置链式参数(build)
    Builder-->>App: 返回已连接的 DlmsConnection
    App->>Conn: get()/set()/action()
    Conn->>Session: 发送 APDU/COSEM PDU
    Session->>Server: 网络传输
    Server-->>Session: 响应
    Session-->>Conn: 解码与分发
    Conn-->>App: GetResult/AccessResultCode/MethodResult
    
    Note over Conn,Server: 连接建立阶段包含 AARQ/AARE 与 Initiate/HLS 认证
    Server-->>Session: 事件通知/信息报告
    Session-->>Listener: onEventNotification/onInformationReport
    Listener-->>App: 异步事件处理
```

**图表来源**
- [ConnectionBuilder.java:201-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L201-L472)
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [DlmsConnection.java:851-1048](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L851-L1048)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

## 详细组件分析

### DlmsConnection API 参考
DlmsConnection 是应用访问 DLMS 设备的统一入口。它提供属性读取、属性写入、方法调用、事件监听、连接管理等功能。

#### 属性读取：get
- 单属性读取
  - 方法签名：get(AttributeAddress)
  - 参数：AttributeAddress，指定类 ID、实例 OBIS 码、属性号。
  - 返回值：GetResult，包含访问结果码与数据对象。
  - 异常：IOException，可能为 FatalJDlmsException 或 ResponseTimeoutException。
- 带优先级单属性读取
  - 方法签名：get(boolean priority, AttributeAddress)
  - priority 为 true 表示高优先级请求（若设备支持）。
- 批量读取
  - 方法签名：get(boolean priority, List<AttributeAddress>)
  - 返回值：List<GetResult>，顺序与请求一致。

使用建议：
- 优先使用批量 get 减少往返开销。
- 对关键路径启用高优先级，但需确认服务端支持。
- 捕获 IOException 并区分超时与服务端错误。

**章节来源**
- [DlmsConnection.java:120-220](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L120-L220)
- [DlmsConnection.java:201-240](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L201-L240)

#### 属性写入：set
- 单属性写入
  - 方法签名：set(SetParameter)
  - SetParameter 包含目标属性与要设置的值。
  - 返回值：AccessResultCode。
- 带优先级单属性写入
  - 方法签名：set(boolean priority, SetParameter)
- 批量写入
  - 方法签名：set(boolean priority, List<SetParameter>)
  - 返回值：List<AccessResultCode>。

使用建议：
- 批量 set 提升吞吐。
- 严格校验 AccessResultCode，处理非成功状态。
- 注意"已提交值"语义，确保值已完成组装再设置。

**章节来源**
- [DlmsConnection.java:240-360](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L240-L360)

#### 方法调用：action
- 单方法调用
  - 方法签名：action(MethodParameter)
  - MethodParameter 指定目标方法与参数列表。
  - 返回值：MethodResult，包含结果码与结果数据。
- 带优先级单方法调用
  - 方法签名：action(boolean priority, MethodParameter)
- 批量方法调用
  - 方法签名：action(boolean priority, List<MethodParameter>)
  - 返回值：List<MethodResult>。

使用建议：
- 复杂业务逻辑尽量拆分为多个简单 action，便于重试与定位。
- 对返回值中的 MethodResultCode 进行分支处理。

**章节来源**
- [DlmsConnection.java:360-460](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L360-L460)

#### 事件通知：subscribeEvent
- 注册事件监听
  - 方法签名：setEventNotificationListener(EventNotificationListener)
  - 用于接收非请求型的事件通知与信息报告。
  - 传入 null 可注销监听器。
- 回调内容
  - onEventNotification：时间戳、属性描述、DataObject。
  - onInformationReport：时间戳、变量名、DataObject。
  - onDataNotification：时间戳、invokeIdAndPriority、DataObject。

**新增** EventNotificationListener 支持三种回调类型：
- **onEventNotification**：处理 IEC 62056-53 事件通知
- **onInformationReport**：处理短名称信息报告（默认忽略）
- **onDataNotification**：处理 Green Book 数据通知（默认忽略）

使用建议：
- 在连接成功后尽早注册监听器。
- 监听器实现应轻量，避免阻塞事件处理线程。
- 根据需要重写 onInformationReport 和 onDataNotification 以接收额外事件类型。

**章节来源**
- [DlmsConnection.java:720-820](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L720-L820)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

#### 连接管理
- 优雅断开
  - 方法签名：disconnect()
  - 行为：发送释放请求，等待服务端响应后关闭底层会话。
  - 异常：IOException（超时或服务端无响应）。
- 关闭连接
  - 方法签名：close()
  - 行为：关闭底层会话层。

**章节来源**
- [DlmsConnection.java:460-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L460-L520)

#### 动态密钥更新
- 更改全局认证密钥
  - 方法签名：changeClientGlobalAuthenticationKey(byte[])
- 更改全局加密密钥
  - 方法签名：changeClientGlobalEncryptionKey(byte[])

使用建议：
- 在连接运行期间安全地轮换密钥。
- 注意与 SecuritySuite 中键长度一致性。

**章节来源**
- [DlmsConnection.java:520-560](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L520-L560)

#### 内部流程要点
- 连接建立：AARQ/AARE、Initiate/InitiateResponse、HLS 挑战应答。
- PDU 收发：encodeAPdu/send/响应队列轮询，重传与超时控制。
- 协商特性：negotiatedConformance、最大 PDU 大小。
- 事件分发：事件通知与信息报告解析与回调。

```mermaid
flowchart TD
    Start(["开始"]) --> Build["构建连接<br/>ConnectionBuilder.build()"]
    Build --> Connect["connect()<br/>发起 AARQ/Initiate/HLS"]
    Connect --> Negotiate["协商特性与PDU大小"]
    Negotiate --> Ready["连接就绪"]
    Ready --> Read["get()/set()/action()"]
    Read --> Decode["解码响应/错误检查"]
    Decode --> Event["事件分发/回调"]
    Event --> End(["结束/断开"])
```

**图表来源**
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [DlmsConnection.java:851-1048](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L851-L1048)

### ConnectionBuilder 链式配置 API
ConnectionBuilder 是所有连接构建器的基类，提供统一的链式配置能力。

- 引用方式
  - setReferencingMethod(ReferencingMethod)：默认 LOGICAL，也可设为 SHORT。
- SN 映射
  - setSnObjectMapping(Map<ObisCode, SnObjectInfo>)：设置 LN→SN 映射并自动切换到 SHORT 引用。
- 安全套件
  - setSecuritySuite(SecuritySuite)：设置认证与加密配置。
- 标识与地址
  - setClientId(int)：客户端 ID，默认 16。
  - setLogicalDeviceId(int)：逻辑设备 ID，默认 1。
  - setPhysicalDeviceAddress(int)：物理设备地址（HDLC 场景相关）。
- 超时与挑战
  - setResponseTimeout(int)：响应超时毫秒数。
  - setChallengeLength(int)：挑战长度，范围 [8, 64]，默认 64。
- 系统标题
  - setSystemTitle(String manufacturerId, long deviceId)：8 字节系统标题。
- 调试与诊断
  - setRawMessageListener(RawMessageListener)：启用原始消息监听（有额外开销）。
- 选择性访问校验
  - setSelectiveAccessValidationDisabled(boolean)：禁用选择性访问校验。
- 构建
  - build()：返回已连接的 DlmsConnection。
  - buildConnection(Settings, SessionLayer)：供子类扩展使用，内部决定 DlmsLnConnection 或 DlmsSnConnection。

链式示例模式（伪代码）：
- 构造 Builder → 设置安全套件 → 设置超时 → 设置引用方式 → 调用 build()。

**章节来源**
- [ConnectionBuilder.java:1-120](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L1-L120)
- [ConnectionBuilder.java:201-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L201-L472)

### TcpConnectionBuilder 与 SerialConnectionBuilder 差异
- TcpConnectionBuilder
  - 适用介质：TCP/UDP。
  - 会话层：useHdlc() 使用 HDLC；useWrapper() 使用 Wrapper。
  - 传输协议：InetTransportProtocol.TCP 或 UDP。
  - 配置项：setInetAddress(InetAddress/String)、setPort(int)。
  - 构建：build() 根据会话层类型与传输协议选择相应 Layer。
- SerialConnectionBuilder
  - 适用介质：串口。
  - 握手：enableHandshake()/disableHandshake() 控制 IEC 62056-21 握手。
  - 可选地址：setIec21Address(String)：最大 32 字符，仅允许字母数字；启用握手。
  - 波特率：setBaudRate(int) 与 setBaudRateChangeTime(long) 互斥；前者禁用握手，后者启用握手。
  - 构建：build() 固定使用 HdlcLayer。

对比要点：
- 网络 vs 串口：TCP/UDP 需要 IP 与端口；串口需要端口名与波特率。
- 握手与地址：串口支持 IEC 21 握手与可选地址；TCP 不涉及此握手。
- 会话层：TCP 可选择 HDLC 或 Wrapper；串口固定 HDLC。

**章节来源**
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)

### SecuritySuite 与 AuthenticationMechanism
SecuritySuite 集中描述认证机制、加密算法与安全策略，并通过 builder 完成字段校验与构建。

**更新** 新增功能和增强：

- **新增认证机制**
  - HLS7_ECDSA：基于 ECDSA 签名的认证机制，支持 Green Book Ed.10 Table 42 mechanism 7
  
- **新增加密算法**
  - AES_GMC_256：AES-256-GCM 与 SHA-384 组合，支持 256 位密钥

- **新增 SecuritySuiteBuilder 方法**
  - setDedicatedKey(byte[])：设置服务专用加密密钥（DED-tagged APDUs）
  - setEcPrivateKey(PrivateKey)：设置 EC 私钥（HLS7_ECDSA 必需）
  - setEcPeerPublicKey(PublicKey)：设置对端 EC 公钥（HLS7_ECDSA 必需）
  - setGeneralProtection(boolean)：启用通用保护（general-glo/ded ciphering wrappers）

- **主要成员**
  - authenticationMechanism：认证机制枚举。
  - encryptionMechanism：加密算法枚举。
  - securityPolicy：安全策略枚举。
  - globalUnicastEncryptionKey：全局单播加密密钥。
  - authenticationKey：认证密钥。
  - password：密码（LOW 认证级别使用）。
  - dedicatedKey：服务专用密钥。
  - ecPrivateKey：EC 私钥（HLS7_ECDSA）。
  - ecPeerPublicKey：对端 EC 公钥（HLS7_ECDSA）。
  - generalProtection：是否启用通用保护。

- **SecuritySuiteBuilder**
  - setSecurityPolicy(SecurityPolicy)：显式设置策略；未设置时根据认证与加密自动推导。
  - setEncryptionMechanism(EncryptionMechanism)：设置加密算法，不能为 null。
  - setAuthenticationMechanism(AuthenticationMechanism)：设置认证级别，不能为 null。
  - setGlobalUnicastEncryptionKey(byte[])：设置加密密钥。
  - setAuthenticationKey(byte[])：设置认证密钥。
  - setPassword(byte[])：设置密码（LOW 时必须）。
  - **新增** setDedicatedKey(byte[])：设置服务专用密钥。
  - **新增** setEcPrivateKey(PrivateKey)：设置 EC 私钥。
  - **新增** setEcPeerPublicKey(PublicKey)：设置对端 EC 公钥。
  - **新增** setGeneralProtection(boolean)：启用通用保护。
  - build()：校验字段并生成 SecuritySuiteImpl。

- **安全策略 SecurityPolicy**
  - NOTHING：无加密与认证。
  - AUTHENTICATED：仅认证。
  - ENCRYPTED：仅加密。
  - AUTHENTICATED_AND_ENCRYPTED：既认证又加密。

- **加密算法 EncryptionMechanism**
  - NONE：不加密。
  - AES_GMC_128：AES-128。
  - **新增** AES_GMC_256：AES-256-GCM with SHA-384。
  - checkKeyLength：校验密钥长度，要求加密密钥与认证密钥长度一致且符合算法要求。

- **认证机制 AuthenticationMechanism**
  - ABSENT/NONE：无认证或空机制。
  - LOW：共享密码。
  - HLS2_MD5/HLS3_SHA1/HLS4_SHA256/HLS5_GMAC：HL 系列认证变体。
  - **新增** HLS7_ECDSA：ECDSA 签名认证。
  - isHlsMechanism()：判断是否为 HLS 机制。

常见组合：
- LOW 认证：设置密码，其他密钥可为空。
- HLS5_GMAC：必须同时设置认证密钥与加密密钥，且长度一致。
- **新增** HLS7_ECDSA：必须设置 EC 私钥和对端 EC 公钥，支持 P-256 和 P-384 曲线。
- **新增** AES_GMC_256：使用 256 位密钥，提供更高级别的安全性。
- 仅加密：设置加密算法与密钥，认证为 NONE。
- 认证+加密：选择 HLS 认证机制并设置对应密钥。

```mermaid
classDiagram
    class SecuritySuite {
        +byte[] getGlobalUnicastEncryptionKey()
        +byte[] getAuthenticationKey()
        +byte[] getPassword()
        +byte[] getDedicatedKey()
        +PrivateKey getEcPrivateKey()
        +PublicKey getEcPeerPublicKey()
        +boolean isGeneralProtection()
        +EncryptionMechanism getEncryptionMechanism()
        +AuthenticationMechanism getAuthenticationMechanism()
        +SecurityPolicy getSecurityPolicy()
        +static builder()
    }

    class SecuritySuiteBuilder {
        +setSecurityPolicy(policy)
        +setEncryptionMechanism(alg)
        +setAuthenticationMechanism(auth)
        +setGlobalUnicastEncryptionKey(key)
        +setAuthenticationKey(key)
        +setPassword(pwd)
        +setDedicatedKey(key)
        +setEcPrivateKey(key)
        +setEcPeerPublicKey(key)
        +setGeneralProtection(flag)
        +build()
    }

    class SecurityPolicy {
        <<enumeration>>
        NOTHING
        AUTHENTICATED
        ENCRYPTED
        AUTHENTICATED_AND_ENCRYPTED
    }

    class EncryptionMechanism {
        <<enumeration>>
        NONE
        AES_GMC_128
        AES_GMC_256
        +checkKeyLength(encKey, authKey)
    }

    class AuthenticationMechanism {
        <<enumeration>>
        ABSENT
        NONE
        LOW
        HLS2_MD5
        HLS3_SHA1
        HLS4_SHA256
        HLS5_GMAC
        HLS7_ECDSA
        +isHlsMechanism()
    }

    SecuritySuiteBuilder --> SecuritySuite : "build()"
    SecuritySuite --> SecurityPolicy : "uses"
    SecuritySuite --> EncryptionMechanism : "uses"
    SecuritySuite --> AuthenticationMechanism : "uses"
```

**图表来源**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [SecuritySuite.java:401-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L401-L578)
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)

**章节来源**
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [SecuritySuite.java:401-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L401-L578)
- [AuthenticationMechanism.java:1-134](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L134)

### 新增组件详解

#### EventNotificationListener 接口
**新增** EventNotificationListener 是处理服务器非请求事件的回调接口。

- **onEventNotification**：处理 IEC 62056-53 事件通知
  - 参数：time（毫秒时间戳）、address（属性地址）、data（通知数据）
- **onInformationReport**：处理短名称信息报告（默认忽略）
  - 参数：time（时间戳）、variableName（变量名）、data（报告数据）
- **onDataNotification**：处理 Green Book 数据通知（默认忽略）
  - 参数：time（时间戳）、invokeIdAndPriority（调用ID和优先级）、data（通知数据）

使用建议：
- 继承该接口并重写需要的回调方法。
- 在连接建立后立即注册监听器。
- 回调实现应保持轻量，避免阻塞事件处理线程。

**章节来源**
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

#### PushSetup 推送设置对象
**新增** PushSetup 实现 DLMS 接口类 40（推送设置），用于配置自动推送的数据项。

- **DEFAULT_OBIS**：默认实例 ID "0.0.40.1.0.255"
- **pushObjectList**：属性 2，存储要推送的属性描述数组
- **push()**：方法 1，读取列表中所有属性的当前值并作为事件通知发送给客户端

推送条目格式（简化版 Blue Book push object descriptor）：
- class_id：long-unsigned（类 ID）
- logical_name：octet-string（6 字节 OBIS 码）
- attribute_id：integer（属性号）

使用建议：
- 配置 pushObjectList 数组来指定需要自动推送的属性。
- 调用 push() 方法触发立即推送。
- 适合用于实时监控和告警场景。

**章节来源**
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

#### DataObject 类型增强
**增强** DataObject 新增 BCD 编码和 BigInteger 支持。

- **newBcdData(byte)**：创建 BCD 编码的数据对象
- **newUInteger64Data(BigInteger)**：创建 64 位无符号整数数据对象
- **getBigIntegerValue()**：获取 BigInteger 类型的数值

使用建议：
- 使用 newBcdData 处理 BCD 编码的十进制数据。
- 使用 newUInteger64Data 处理超出 long 范围的无符号整数。
- 使用 getBigIntegerValue 获取精确的数值表示。

**章节来源**
- [DataObject.java:258-260](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L258-L260)
- [DataObject.java:382-385](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L382-L385)
- [DataObject.java:515-525](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L515-L525)

#### ConformanceSetting 常量增强
**更新** ConformanceSetting 新增六个 Blue Book Ed.16 特性标志。

- **GENERAL_PROTECTION**：通用保护支持（Green Book 10, Table 77, bit 1）
- **GENERAL_BLOCK_TRANSFER**：通用块传输支持（bit 2）
- **DELTA_VALUE_ENCODING**：增量值编码支持（bit 6）
- **INFORMATION_REPORT**：信息报告支持（bit 15）
- **PARAMETERIZED_ACCESS**：选择性访问支持（bit 18）
- **DATA_NOTIFICATION**：数据通知支持（bit 16）
- **ACCESS**：访问服务支持（bit 17）

**章节来源**
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)

### 内部流程要点
- 连接建立：AARQ/AARE、Initiate/InitiateResponse、HLS 挑战应答。
- PDU 收发：encodeAPdu/send/响应队列轮询，重传与超时控制。
- 协商特性：negotiatedConformance、最大 PDU 大小。
- 事件分发：事件通知与信息报告解析与回调。

```mermaid
flowchart TD
    Start(["开始"]) --> Build["构建连接<br/>ConnectionBuilder.build()"]
    Build --> Connect["connect()<br/>发起 AARQ/Initiate/HLS"]
    Connect --> Negotiate["协商特性与PDU大小"]
    Negotiate --> Ready["连接就绪"]
    Ready --> Read["get()/set()/action()"]
    Read --> Decode["解码响应/错误检查"]
    Decode --> Event["事件分发/回调"]
    Event --> End(["结束/断开"])
```

**图表来源**
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [DlmsConnection.java:851-1048](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L851-L1048)

## 依赖关系分析
- DlmsConnection 依赖 Settings、SessionLayer、内部编码与 COSEM ASN.1 模型。
- ConnectionBuilder 依赖 Settings、ReferencingMethod、SecuritySuite、RawMessageListener 等。
- TcpConnectionBuilder 依赖 HdlcLayer、WrapperLayer、TcpLayer、UdpLayer。
- SerialConnectionBuilder 依赖 HdlcLayer 与 IEC 21 流控。
- SecuritySuite 依赖 AuthenticationMechanism、EncryptionMechanism、SecurityPolicy。
- **新增** EventNotificationListener 依赖 AttributeAddress 和 DataObject。
- **新增** PushSetup 依赖 CosemInterfaceObject、CosemClass、CosemAttribute、CosemMethod 注解。

```mermaid
graph LR
    CB["ConnectionBuilder"] --> CS["Settings"]
    CB --> SS["SecuritySuite"]
    CB --> RM["RawMessageListener"]
    TCB["TcpConnectionBuilder"] --> SL["SessionLayer(Hdlc/Wrapper)"]
    TCB --> TL["Transport(Tcp/Udp)"]
    SCB["SerialConnectionBuilder"] --> SL2["SessionLayer(Hdlc)"]
    DC["DlmsConnection"] --> SL
    DC --> CS
    DC --> SS
    DC --> ENL["EventNotificationListener"]
    PS["PushSetup"] --> CI["CosemInterfaceObject"]
    SS --> AM["AuthenticationMechanism"]
    SS --> EM["EncryptionMechanism"]
    SS --> SP["SecurityPolicy"]
```

**图表来源**
- [ConnectionBuilder.java:201-472](file://src/main/java/org/openmuc/jdlms/ConnectionBuilder.java#L201-L472)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [SerialConnectionBuilder.java:1-242](file://src/main/java/org/openmuc/jdlms/SerialConnectionBuilder.java#L1-L242)
- [DlmsConnection.java:120-220](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L120-L220)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)
- [PushSetup.java:1-116](file://src/main/java/org/openmuc/jdlms/PushSetup.java#L1-L116)

## 性能与可靠性考虑
- 批量操作：优先使用批量 get/set/action，降低往返次数。
- 超时与重试：合理设置 responseTimeout；关注 ResponseTimeoutException。
- 最大 PDU 大小：协商后的 maxSendPduSize 影响分片与吞吐，应避免超限。
- 原始消息监听：开启 rawMessageListener 会增加计算开销，仅在调试阶段启用。
- 选择性访问校验：必要时可禁用以提升性能，但需权衡安全性。
- 高优先级请求：谨慎使用，确认设备支持，避免拥塞。
- **新增** 事件监听：EventNotificationListener 回调应保持轻量，避免阻塞事件处理。
- **新增** 安全套件：HLS7_ECDSA 和 AES_GMC_256 提供更好的安全性，但可能有性能开销。
- **新增** 通用保护：启用 generalProtection 可能影响性能，需根据实际需求配置。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
常见问题与定位要点：
- 连接建立失败
  - 现象：抛出 CONNECTION_ESTABLISH_ERROR 或认证错误。
  - 原因：AARE 缺失、Initiate 协商失败、HLS 挑战不匹配、密钥不一致。
  - 处理：核对 System Title、认证机制、密钥长度与内容。
- 响应超时
  - 现象：ResponseTimeoutException。
  - 原因：网络延迟、服务端负载、超时设置过小。
  - 处理：增大超时、检查网络、降低并发。
- 服务端错误
  - 现象：EXCEPTION_RESPONSE 或 CONFIRMED_SERVICE_ERROR。
  - 处理：查看错误信息，修正请求参数或权限。
- 事件监听无回调
  - 现象：未收到事件通知。
  - 处理：确认已注册监听器、服务端确实推送事件、回调实现未阻塞。
- **新增** HLS7_ECDSA 配置错误
  - 现象：IllegalArgumentException "HLS mechanism 7 (ECDSA) requires an EC private key and the peer's public key"
  - 处理：确保设置了 ecPrivateKey 和 ecPeerPublicKey。
- **新增** AES_GMC_256 密钥长度错误
  - 现象：IllegalArgumentException "The key has an invalid length"
  - 处理：确保使用 256 位（32 字节）密钥。
- **新增** 事件监听器未生效
  - 现象：onInformationReport 或 onDataNotification 未被调用。
  - 处理：确认已重写相应方法，因为这两个方法默认实现为空。

**章节来源**
- [DlmsConnection.java:851-1048](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L851-L1048)
- [DlmsConnection.java:501-850](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L501-L850)
- [SecuritySuite.java:401-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L401-L436)
- [EventNotificationListener.java:1-79](file://src/main/java/org/openmuc/jdlms/EventNotificationListener.java#L1-L79)

## 结论
本文档系统化梳理了 jDLMS 客户端 API 的核心接口与用法，并更新了 M0–M6 全部新类型的最新变更：

**核心组件保持不变：**
- DlmsConnection 提供统一的属性读取、写入与方法调用入口，并支持事件监听与连接生命周期管理。
- ConnectionBuilder 提供一致的链式配置体验，覆盖引用方式、超时、系统标题、安全套件等。
- TcpConnectionBuilder 与 SerialConnectionBuilder 分别适配网络与串口场景，具备各自专属配置。

**新增重要功能：**
- **EventNotificationListener** 接口提供完整的事件处理能力，支持事件通知、信息报告和数据通知三种回调类型。
- **HLS7_ECDSA** 认证机制和 **AES_GMC_256** 加密算法提供更高级别的安全性。
- **SecuritySuite** 新增四个构建器方法，支持专用密钥、EC 密钥和通用保护配置。
- **PushSetup** 推送设置对象简化了自动推送功能的配置。
- **DataObject** 增强支持 BCD 编码和 BigInteger 精确数值处理。
- **ConformanceSetting** 新增六个 Blue Book Ed.16 特性标志。

**实际项目建议：**
- 明确安全策略与密钥管理方案，优先采用 HLS 认证与 AES-128/256 加密。
- 使用批量 API 优化性能，结合合理的超时与错误处理策略。
- 在调试阶段启用原始消息监听，生产环境关闭以降低开销。
- 针对网络与串口差异选择合适的 Builder，并正确配置握手与地址参数。
- 充分利用新增的事件处理能力和安全机制，提升应用的实时性和安全性。
- 对于高精度数值处理，使用新的 BCD 和 BigInteger 支持。

[本节为总结性内容，不直接分析具体文件]