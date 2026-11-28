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

# DLMS/COSEM 协议基础

<cite>
**本文引用的文件**   
- [cosem.asn](file://asn1/cosem/cosem.asn)
- [iso-acse-layer.asn](file://asn1/iso-acse-layer/iso-acse-layer.asn)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [ConformanceSettingConverter.java](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
- [LnConformanceSettingTest.java](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java)
- [ConformanceBitMatrixTest.java](file://src/test/java/org/openmuc/jdlms/ConformanceBitMatrixTest.java)
</cite>

## 更新摘要
**已变更内容**   
- 新增“协商能力位与 ConformanceSetting 语义”章节，说明 DELTA_VALUE_ENCODING 和 MULTIPLE_REFERENCES 的位号修正。
- 更新“协商过程、安全套件与连接生命周期”中的能力协商部分，明确 24-bit 能力块结构、字节序与符号扩展修复。
- 更新“关键组件实现分析”，补充 `ConformanceSetting` 与 `ConformanceSettingConverter` 的职责及测试约束。
- 在“依赖关系分析”中加入协商能力枚举与转换器的依赖路径。

## 目录

1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心概念：DLMS 与 COSEM](#核心概念dlms-与-cosem)
4. [分层架构总览](#分层架构总览)
5. [协议数据单元 PDU 类型与结构](#协议数据单元pdu-类型与结构)
6. [协商过程、安全套件与连接生命周期](#协商过程安全套件与连接生命周期)
7. [协商能力位与 ConformanceSetting 语义](#协商能力位与-conformancesetting-语义)
8. [关键组件实现分析](#关键组件实现分析)
9. [依赖关系分析](#依赖关系分析)
10. [性能与扩展特性](#性能与扩展特性)
11. [故障排查指南](#故障排查指南)
12. [结论](#结论)

## 引言

DLMS（设备语言消息规范）和 COSEM（电能计量伴侣规范）是智能电网中用于电能表、集中器、网关等设备通信的事实标准。DLMS 定义应用层协议语义，包括对象模型、访问方式、服务流程和协商机制；COSEM 则描述被管理对象的抽象接口，例如逻辑设备、属性、方法和事件。两者共同构成面向能源设备的面向对象远程管理协议体系。

本仓库 jDLMS 是一个 Java 实现的 DLMS/COSEM 客户端与服务端框架，包含 ASN.1 定义、AXDR 编解码、会话层、传输层、安全套件以及示例程序。初学者可以借助该仓库理解 DLMS 的握手流程、PDU 编码、属性读写、方法调用和安全协商，并在此基础上扩展自己的智能电网应用。

## 项目结构

从代码组织看，项目采用“协议定义 + Java 实现 + 示例 + 测试”的分层结构：

- `asn1/`：存放 DLMS COSEM 与 ACSE 关联控制服务的 ASN.1 源文件，用于生成 Java 类。
- `src/main/java/org/openmuc/jdlms/`：核心协议栈，包括连接抽象、安全套件、设置接口、内部 APDU 处理、会话层、传输层等。
- `src/main/java-gen/org/openmuc/jdlms/internal/asn1/`：由 ASN.1 生成的 COSEM PDU 与 ACSE APDU 类型。
- `src/sample/`：TCP 客户端和服务端示例。
- `src/test/` 与 `src/itest/`：单元测试和集成测试。
- `doc/`：Javadoc 和用户文档。

```mermaid
graph TB
    A["asn1/"] --> B["ASN.1 定义<br/>COSEM 与 ACSE"]
    C["src/main/java/org/openmuc/jdlms/"] --> D["核心 API<br/>DlmsConnection / SecuritySuite / Settings"]
    C --> E["内部协议栈<br/>APdu / sessionlayer / transportlayer"]
    F["src/main/java-gen/org/openmuc/jdlms/internal/asn1/"] --> G["生成的 COSEM PDU 与 ACSE APDU 类型"]
    H["src/sample/"] --> I["示例客户端与服务端"]
    J["src/test/"] --> K["单元测试"]
    L["src/itest/"] --> M["集成测试"]

    B --> F
    F --> E
    D --> E
    I --> D
```

**图示来源**   
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [APdu.java:1-80](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L80)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

**章节来源**   
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [APdu.java:1-80](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L80)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

## 核心概念：DLMS 与 COSEM

### DLMS

DLMS 负责设备之间的应用层对话。它定义了：

- 应用上下文名称，标识 DLMS 应用环境。
- 协商参数，如 DLMS 版本、能力集合、最大 PDU 长度。
- 认证与安全机制，包括密码、挑战应答、GMAC、SHA1、MD5 等。
- 数据访问服务，如读取、写入、调用方法、事件通知。
- 错误码、异常响应和服务错误分类。

在 jDLMS 中，DLMS 的应用层语义通过 `DlmsConnection` 暴露给上层业务，底层则由 ACSE 和 COSEM ASN.1 类型承载。

### COSEM

COSEM 把电表等设备建模为对象，每个对象有：

- 类编号，表示对象类型。
- 实例编号，通常对应 OBIS 地址。
- 属性编号，表示对象的可访问字段。
- 方法编号，表示可执行操作。

COSEM 还支持选择性访问、数据类型、块传输、数据块结果、动作结果等概念。这些在 `cosem.asn` 中有明确定义，并被生成的 Java 类映射到具体 PDU。

**章节来源**   
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [cosem.asn:200-420](file://asn1/cosem/cosem.asn#L200-L420)

## 分层架构总览

虽然 jDLMS 主要聚焦应用层和会话层，但 DLMS/COSEM 协议族仍可映射到 OSI 参考模型：

| 层级 | 职责 | jDLMS 中的体现 |
|---|---|---|
| 物理层 | 电气介质、信号、帧同步 | 由外部串行或网络硬件提供，jDLMS 不直接实现 |
| 数据链路层 | HDLC 帧、差错控制 | `sessionlayer/hdlc` 相关类负责 HDLC 帧处理 |
| 网络层 | 路由与寻址 | 通常由 TCP/IP 或串口设备抽象承担 |
| 传输层 | 可靠数据传输 | `transportlayer` 提供流式传输抽象 |
| 会话层 | 会话建立、维护、释放 | `sessionlayer` 与 ACSE AARQ/AARE/RLRQ/RLRE 交互 |
| 应用层 | DLMS/COSEM 对象访问、协商、安全 | `DlmsConnection`、COSEM PDU、SecuritySuite |

```mermaid
graph TB
    subgraph "应用层"
        App["DLMS 应用层<br/>DlmsConnection / COSEM PDU"]
    end

    subgraph "会话层"
        Session["会话层<br/>ACSE AARQ/AARE/RLRQ/RLRE"]
    end

    subgraph "传输层"
        Transport["传输层<br/>StreamAccessor / TcpLayer / SerialLayer"]
    end

    subgraph "数据链路层"
        Link["数据链路层<br/>HDLC 帧封装"]
    end

    subgraph "物理层"
        Physical["物理层<br/>TCP / 串口 / 其他介质"]
    end

    App --> Session
    Session --> Transport
    Transport --> Link
    Link --> Physical
```

**图示来源**   
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)

**章节来源**   
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)

## 协议数据单元 PDU 类型与结构

### ACSE APDU

ACSE 负责应用进程之间的关联建立与释放。其 APDU 类型包括：

- AARQ：关联请求
- AARE：关联响应
- RLRQ：释放请求
- RLRE：释放响应

在 `iso-acse-layer.asn` 中，`ACSE_apdu` 是 CHOICE，包含上述四种 APDU。AARQ 可携带应用上下文名称、机制名称、认证值、用户信息等；AARE 返回关联结果和诊断信息。

### COSEM PDU

`cosem.asn` 中的 `COSEMpdu` 是顶层 CHOICE，涵盖以下类别：

| 类别 | 典型 PDU | 用途 |
|---|---|---|
| 明文 DLMS PDU | `initiateRequest`、`readRequest`、`writeRequest`、`get-request`、`set-request`、`action-request` | 未启用加密时的协商和数据访问 |
| 全局加密 PDU | `glo-initiateRequest`、`glo-get-request`、`glo-set-request`、`glo-action-request` 及其响应 | 使用全局密钥进行加密 |
| 专用加密 PDU | `ded-get-request`、`ded-set-request`、`ded-actionRequest` 及其响应 | 使用专用密钥或专用模式进行加密 |
| 服务错误与异常 | `confirmedServiceError`、`exception-response` | 报告服务错误或异常 |
| 其他服务 | `informationReportRequest`、`event-notification-request` | 信息上报与事件通知 |

```mermaid
classDiagram
    class COSEMpdu {
        +CHOICE "多种 COSEM PDU 类型"
        +initiateRequest
        +readRequest
        +writeRequest
        +get_request
        +set_request
        +action_request
        +glo_initiateRequest
        +glo_get_request
        +glo_set_request
        +glo_action_request
        +ded_get_request
        +ded_set_request
        +ded_actionRequest
        +confirmedServiceError
        +exception_response
    }

    class ACSEApdu {
        +CHOICE "AARQ / AARE / RLRQ / RLRE"
        +aarq
        +aare
        +rlrq
        +rlre
    }

    class APdu {
        -acseAPdu ACSEApdu
        -cosemPdu COSEMpdu
        +decode(bytes, serverSystemTitle, frameCounter, securitySuite)
        +encode(buffer, frameCounter, systemTitle, securitySuite)
        +isEncrypted() bool
    }

    APdu --> ACSEApdu : "包含"
    APdu --> COSEMpdu : "包含"
```

**图示来源**   
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [APdu.java:1-80](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L80)

### GET / SET / ACTION 操作

DLMS 支持三类主要数据访问操作：

| 操作 | 请求 | 响应 | 说明 |
|---|---|---|---|
| 读取属性 | `GET-Request` | `GET-Response` | 获取对象属性值 |
| 写入属性 | `SET-Request` | `SET-Response` | 修改对象属性值 |
| 调用方法 | `ACTION-Request` | `ACTION-Response` | 执行对象方法并返回参数 |

在 jDLMS 中，这些操作通过 `DlmsConnection.get()`、`DlmsConnection.set()`、`DlmsConnection.action()` 暴露给上层调用者。底层再转换为对应的 COSEM PDU，并由 ACSE 封装后发送。

**章节来源**   
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [cosem.asn:200-420](file://asn1/cosem/cosem.asn#L200-L420)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [DlmsConnection.java:200-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L520)
- [APdu.java:1-80](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L80)

## 协商过程、安全套件与连接生命周期

### 连接生命周期

DLMS 连接生命周期大致如下：

1. **建立传输连接**：TCP 或串口连接成功。
2. **发起关联**：客户端发送 AARQ。
3. **协商应用上下文与安全机制**：AARE 返回关联结果、诊断信息和协商参数。
4. **协商 DLMS 能力**：通过 `InitiateRequest` 和 `InitiateResponse` 协商 DLMS 版本、能力集、最大 PDU 大小。
5. **数据访问阶段**：执行 GET、SET、ACTION、事件通知等操作。
6. **释放关联**：客户端或服务端发送 RLRQ，对端回复 RLRE。
7. **关闭传输连接**。

```mermaid
sequenceDiagram
    participant Client as "客户端 DlmsConnection"
    participant Session as "会话层"
    participant Acse as "ACSE APDU"
    participant Server as "DLMS 服务端"

    Client->>Session: "启动监听并开始连接"
    Client->>Acse: "构造 AARQ<br/>应用上下文、认证机制、系统标题"
    Acse-->>Server: "发送 AARQ"
    Server-->>Acse: "返回 AARE<br/>关联结果、诊断、协商信息"
    Acse-->>Client: "解析 AARE 并验证关联结果"
    Client->>Server: "协商 DLMS InitiateRequest / InitiateResponse"
    Client->>Server: "执行 GET / SET / ACTION"
    Client->>Server: "发送 RLRQ 请求释放"
    Server-->>Client: "返回 RLRE 确认释放"
    Client->>Session: "关闭会话层"
```

**图示来源**   
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [cosem.asn:420-520](file://asn1/cosem/cosem.asn#L420-L520)
- [DlmsConnection.java:200-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L520)

### 协商过程细节

`DlmsConnection.connect()` 会：

- 根据设置获取上下文 ID，并构造应用上下文名称。
- 根据认证机制构造机制名称。
- 构建 AARQ，并填充调用方 AP 标题、认证值等信息。
- 根据不同认证机制选择挑战值生成器和密钥处理器。
- 将协商后的 COSEM PDU 放入 ACSE 的用户信息字段。

当收到 AARE 时，`APdu.validateAssociateResult()` 会检查关联结果是否为接受，否则抛出致命异常，并将 ACSE 诊断映射为 JDlms 异常。

### 安全套件协商机制

`SecuritySuite` 保存认证机制、加密机制、密码、全局单播加密密钥和认证密钥。构建器允许配置：

- 安全策略
- 加密算法
- 认证级别
- 密钥材料

在连接建立时，如果启用 HLS2_MD5、HLS3_SHA1、HLS4_SHA256 或 HLS5_GMAC，客户端会生成挑战值，并通过 AARQ 的机制名称和用户信息参与协商。随后在数据阶段，`APdu.encode()` 会根据是否加密选择明文或全局/专用加密标签，并使用 `GcmModule.processPlain()` 生成密文；`APdu.decode()` 则根据密文长度和服务器系统标题解密 COSEM PDU。

```mermaid
flowchart TD
    Start["开始连接"] --> BuildContext["构造应用上下文名称与机制名称"]
    BuildContext --> BuildAarq["构造 AARQ"]
    BuildAarq --> AuthCheck{"认证机制是否为 HLS 系列？"}
    AuthCheck -->|是| GenerateChallenge["生成挑战值"]
    GenerateChallenge --> SetApTitle["设置客户端 AP 标题"]
    SetApTitle --> SendAarq["发送 AARQ"]
    AuthCheck -->|否| SendAarq
    SendAarq --> ReceiveAare["接收 AARE"]
    ReceiveAare --> ValidateResult{"关联结果是否接受？"}
    ValidateResult -->|是| NegotiateDlms["协商 DLMS 能力"]
    ValidateResult -->|否| ThrowError["抛出关联失败异常"]
    NegotiateDlms --> DataPhase["进入数据访问阶段"]
    DataPhase --> EncryptCheck{"是否需要加密？"}
    EncryptCheck -->|是| EncodeCiphered["编码并加密 COSEM PDU"]
    EncryptCheck -->|否| EncodePlaintext["编码明文 COSEM PDU"]
    EncodeCiphered --> End["完成一次 PDU 收发"]
    EncodePlaintext --> End
```

**图示来源**   
- [DlmsConnection.java:200-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L520)
- [APdu.java:200-387](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L387)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)

**章节来源**   
- [DlmsConnection.java:200-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L520)
- [APdu.java:200-387](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L387)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)

## 协商能力位与 ConformanceSetting 语义

DLMS 协商过程中，客户端与服务端会通过能力块交换双方支持的 DLMS 功能。在 jDLMS 中，这一能力块由 `ConformanceSetting` 枚举与 `ConformanceSettingConverter` 转换器共同描述。

### ConformanceSetting 枚举

`ConformanceSetting` 将 DLMS Green Book Ed.10 Table 77 中的能力位映射为 Java 枚举常量。每个常量的索引代表其在 24-bit 能力块中的位号，而不是数组下标。例如：

- `DELTA_VALUE_ENCODING` 对应 Green Book 表 77 的 bit 6。
- `MULTIPLE_REFERENCES` 对应 Green Book 表 77 的 bit 14。
- `INFORMATION_REPORT` 与别名 `INFORMTION_REPORT` 都对应 bit 15。
- `PRIORITY_MGMT_SUPPORTED` 对应 bit 9。
- `GENERAL_PROTECTION`、`GENERAL_BLOCK_TRANSFER`、`READ`、`WRITE`、`UNCONFIRMED_WRITE` 分别对应 bit 1 至 bit 5。
- `GET`、`SET`、`SELECTIVE_ACCESS`、`EVENT_NOTIFICATION`、`ACTION` 对应 bit 19 至 bit 23。

这个枚举不仅用于声明能力，还作为能力块的编码与解码依据。因此，枚举索引必须与协议规范的位号保持一致。

**更新**  
此前审计发现 `DELTA_VALUE_ENCODING` 曾位于保留位 7，`MULTIPLE_REFERENCES` 与 `INFORMATION_REPORT` 在 bit 15 上发生冲突；现已修正为 bit 6 与 bit 14，使所有已实现能力与 Green Book Ed.10 Table 77 对齐。

**章节来源**   
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)

### ConformanceSettingConverter：24-bit 能力块转换

`ConformanceSettingConverter` 负责在 Java 能力集合与 ASN.1 生成的 `Conformance` 字节串之间转换。其关键设计点如下：

1. **固定长度与位数**：能力块长度为 3 字节，共 24 位。
2. **大端位顺序**：第 n 位（MSB-first，0 到 23）映射到掩码 `1 << (24 - (1 + n))`。
3. **字节构造时使用无符号掩码**：`conformanceSettingFor()` 中通过 `(0xff & bytes[2]) | ((0xff & bytes[1]) << 8) | ((0xff & bytes[0]) << 16)` 构造 24-bit 整数，避免 Java `byte` 的符号扩展污染高位。
4. **编码路径按位设置**：`conformanceFor()` 对所有启用的 `ConformanceSetting` 计算位移并合并到位整数，再将三个字节写入 `byte[]`。
5. **未知位忽略**：未被任何枚举常量映射的位（例如 reserved-zero 和 reserved-seven）在解码时不会抛出异常，也不会产生能力项。

```mermaid
flowchart TD
    StartConv["输入 Conformance 字节数组"] --> ReadBytes["读取 3 个字节"]
    ReadBytes --> MaskBytes["使用 0xFF 掩码避免 Java byte 符号扩展"]
    MaskBytes --> BuildBits["组合成 24-bit 整数"]
    BuildBits --> IterateEnum["遍历 ConformanceSetting 枚举"]
    IterateEnum --> CheckBit{"位是否置位？"}
    CheckBit -->|是| AddSetting["加入能力集合"]
    CheckBit -->|否| NextEnum["继续下一个枚举"]
    AddSetting --> NextEnum
    NextEnum --> ReturnSet["返回不可变能力集合"]
```

**图示来源**   
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

**章节来源**   
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

### 位号修正对协议语义的影响

本次修正主要影响两个语义点：

| 能力 | 旧语义风险 | 新语义 | 协议含义 |
|---|---|---|---|
| `DELTA_VALUE_ENCODING` | 曾被认为位于保留位 7 | 正确位于 bit 6 | 支持增量值编码 |
| `MULTIPLE_REFERENCES` | 曾与 `INFORMATION_REPORT` 共用 bit 15 | 正确位于 bit 14 | 允许服务列表请求 |
| `INFORMATION_REPORT` | 与 `MULTIPLE_REFERENCES` 冲突 | 保持独立 bit 15 | SN 连接的信息上报能力 |
| `INFORMTION_REPORT` | 拼写别名仍占用 bit 15 | 保留为废弃别名 | 向后兼容，不改变协议位布局 |

这意味着：

- 在协商阶段，客户端与服务端必须对这两个能力的位位置达成一致，否则可能误判对方是否支持增量值编码或服务列表请求。
- 在抓包分析中，仅启用 `DELTA_VALUE_ENCODING` 的能力块应为 `020000`，仅启用 `MULTIPLE_REFERENCES` 的能力块应为 `000200`。
- 全量能力块（除 reserved-zero 和 reserved-seven 外全部置位）应编码为 `7EFFFF`。

**章节来源**   
- [ConformanceBitMatrixTest.java:50-320](file://src/test/java/org/openmuc/jdlms/ConformanceBitMatrixTest.java#L50-L320)
- [LnConformanceSettingTest.java:1-65](file://src/test/java/org/openmuc/jdlms/LnConformanceSettingTest.java#L1-L65)

## 关键组件实现分析

### DlmsConnection：DLMS 客户端连接抽象

`DlmsConnection` 是上层业务与 DLMS 协议栈之间的主要入口。它持有：

- 会话层引用
- 入站 APDU 阻塞队列
- 已协商能力集
- 客户端设置
- 服务器系统标题
- 发送缓冲区
- 帧计数器和调用标识符
- COSEM 响应队列

对外暴露的核心 API 包括：

- `get(AttributeAddress)`：读取单个属性。
- `get(List<AttributeAddress>)`：批量读取属性。
- `set(SetParameter)`：写入单个属性。
- `set(List<SetParameter>)`：批量写入属性。
- `action(MethodParameter)`：调用单个方法。
- `action(List<MethodParameter>)`：批量调用方法。
- `disconnect()`：优雅释放关联。
- `close()`：关闭底层会话层。

它还提供了动态更新全局认证密钥和全局加密密钥的方法，便于长连接场景下轮换密钥。

**章节来源**   
- [DlmsConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L200)
- [DlmsConnection.java:200-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L520)

### APdu：ACSE 与 COSEM 的统一封装

`APdu` 同时持有 `ACSEApdu` 和 `COSEMpdu`，并提供：

- `decode(byte[], ...)`：从字节流解析 ACSE 与 COSEM。
- `encode(byte[], ...)`：将 COSEM 编码为 ACSE，并可选择加密。
- `isEncrypted()`：判断当前 COSEM PDU 是否属于全局或专用加密类型。
- `validateAssociateResult(APdu)`：校验 AARE 关联结果并映射诊断信息。

在解密路径中，`APdu.decode()` 会先解析 ACSE，再从 AARQ 或 AARE 的用户信息中提取 COSEM PDU；若启用加密，则使用 `GcmModule.decrypt()` 解密后再解析 COSEM。在编码路径中，`APdu.encode()` 会根据原始标签计算新标签，并用 `GcmModule.processPlain()` 生成密文，最后将 ACSE 头部包裹整个载荷。

**章节来源**   
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [APdu.java:200-387](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L387)

### ConformanceSetting：协商能力枚举

`ConformanceSetting` 是 DLMS 协商能力位的 Java 枚举表示。它的主要职责是：

- 声明每个能力对应的协议位号。
- 为 `ConformanceSettingConverter` 提供能力集合。
- 作为测试断言的依据，确保实现与 Green Book Ed.10 Table 77 一致。

需要注意，`index` 不是枚举数组下标，而是协议位号。因此不能简单用 `ordinal()` 替代 `getIndex()`。

**章节来源**   
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)

### ConformanceSettingConverter：能力块转换器

`ConformanceSettingConverter` 的核心职责是在 Java 能力集合与 ASN.1 `Conformance` 类型之间转换。它的关键行为包括：

- 将 3 字节能力块读入 24-bit 整数，并对每个字节使用 `0xFF` 掩码，避免 Java `byte` 负值的符号扩展导致高位错误。
- 对每个 `ConformanceSetting` 计算 `1 << (24 - (1 + index))`，判断该位是否置位。
- 将一组能力枚举合并为 24-bit 整数，再拆分为 3 字节输出。
- 对于未映射的保留位，解码时静默忽略。

**章节来源**   
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

### Settings：客户端设置接口

`Settings` 抽象了 DLMS 客户端所需的环境配置，包括：

- 系统标题
- 挑战长度
- 响应超时
- 客户端标识
- 逻辑设备标识
- 物理设备标识
- 动态更新认证密钥和全局加密密钥
- 安全套件
- 引用方法
- 原始消息监听器
- HDLC 最大信息长度
- 是否禁用选择性访问校验

**章节来源**   
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)

### SampleClient：示例客户端用法

`SampleClient` 演示如何：

1. 创建 IP 地址和端口。
2. 构建 `SecuritySuite`，设置密码、认证机制和加密机制。
3. 使用 `TcpConnectionBuilder` 构建连接。
4. 注册原始消息监听器以便捕获底层报文。
5. 调用 `get()` 读取 AssociationLnAttribute 的对象列表。
6. 在 try-with-resources 中自动关闭连接。

这个示例非常适合初学者快速验证 DLMS 客户端的基本数据读取流程。

**章节来源**   
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

## 依赖关系分析

jDLMS 的核心依赖关系可以概括为：

- `DlmsConnection` 依赖会话层、设置接口、安全套件和内部 APDU 处理。
- `APdu` 依赖 ACSE APDU 类型、COSEM PDU 类型、安全模块和原始消息构建器。
- `SecuritySuite` 依赖枚举类型和构建器模式。
- `ConformanceSetting` 与 `ConformanceSettingConverter` 共同描述 DLMS 协商能力块。
- ASN.1 定义生成 Java 类型，供协议栈使用。

```mermaid
graph LR
    DlmsConnection["DlmsConnection"] --> Settings["Settings"]
    DlmsConnection --> SecuritySuite["SecuritySuite"]
    DlmsConnection --> APdu["APdu"]
    APdu --> ACSE["ACSE APDU 类型"]
    APdu --> COSEM["COSEM PDU 类型"]
    Convo["ConformanceSetting"] --> Conv["ConformanceSettingConverter"]
    COSEM --> CosemAsn["cosem.asn"]
    ACSE --> AcseAsn["iso-acse-layer.asn"]
    SampleClient["SampleClient"] --> DlmsConnection
```

**图示来源**   
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [APdu.java:1-80](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L80)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

**章节来源**   
- [DlmsConnection.java:1-120](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1-L120)
- [APdu.java:1-80](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L80)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)
- [cosem.asn:1-120](file://asn1/cosem/cosem.asn#L1-L120)
- [iso-acse-layer.asn:1-120](file://asn1/iso-acse-layer/iso-acse-layer.asn#L1-L120)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

## 性能与扩展特性

### 大对象与块传输

COSEM 支持大数据块传输，例如 GET 响应中的 `DataBlock-G`、SET 和 ACTION 中的 `DataBlock-SA`。这类机制适合读取大型数据集或分块写入数据。jDLMS 通过生成的 COSEM PDU 类型承载这些结构，并在高层 API 中隐藏分块细节。

### 选择性访问

COSEM 支持选择性访问描述符，允许按条件访问属性。`Settings.selectiveAccessValidationDisabled()` 可用于关闭选择性访问校验，这在调试或兼容旧设备时可能有用。

### 原始消息监听

`RawMessageListener` 允许监听底层原始报文，便于抓包分析和调试。示例客户端已经展示了如何注册监听器。

### 可扩展性建议

- 对于高吞吐场景，优先使用批量 GET/SET，减少往返次数。
- 对于大对象，合理使用块传输。
- 对于安全敏感场景，优先使用 HLS5_GMAC 或更安全的认证机制，并启用加密。
- 对于兼容性场景，保留明文协商阶段，仅在数据阶段启用加密。
- 对于能力协商，务必确认对端是否支持 `DELTA_VALUE_ENCODING` 与 `MULTIPLE_REFERENCES`，因为它们的位位置已对齐 Green Book Ed.10 Table 77。

[本节为通用性能指导，不直接分析具体源码]

## 故障排查指南

### 关联失败

常见原因包括：

- 应用上下文名称不支持。
- 认证机制不被识别或必需但未提供。
- 认证失败。
- ACSE 服务提供者报无公共 ACSE 版本。

在 jDLMS 中，`APdu.validateAssociateResult()` 会将 AARE 的错误结果映射为致命异常，并根据诊断信息选择异常 ID。

### 断开连接超时

`DlmsConnection.disconnect()` 发送 RLRQ 后会等待服务端响应；若多次重试仍无响应，会抛出响应超时异常。应检查服务端是否正确处理释放请求，以及网络或会话层是否已断开。

### 认证与密钥问题

- LOW 认证缺少密码。
- HLS 系列认证缺少认证密钥或加密密钥。
- 加密机制设置为空。
- 服务器系统标题与客户端配置不一致。

建议在开发阶段使用示例客户端配合原始消息监听器，逐步验证 AARQ、AARE、InitiateRequest、InitiateResponse 和后续数据报文。

### 协商能力位不一致

如果客户端与服务端对 `DELTA_VALUE_ENCODING` 或 `MULTIPLE_REFERENCES` 的支持不一致，可能出现以下现象：

- 一方声明支持增量值编码，但对端实际未启用对应位。
- 服务列表请求被对端拒绝，因为 `MULTIPLE_REFERENCES` 位未置位。
- 抓包显示能力块中出现保留位 7 或 bit 15 冲突，表明实现尚未完全对齐 Table 77。

排查建议：

1. 检查 `ConformanceSetting.DELTA_VALUE_ENCODING.getIndex()` 是否为 6。
2. 检查 `ConformanceSetting.MULTIPLE_REFERENCES.getIndex()` 是否为 14。
3. 检查 `ConformanceSetting.INFORMATION_REPORT` 与 `INFORMTION_REPORT` 是否都映射到 bit 15。
4. 使用 `ConformanceSettingConverter.conformanceFor()` 编码能力块，并与预期十六进制值对比。
5. 结合原始消息监听器查看协商阶段的完整能力字节序列。

**章节来源**   
- [APdu.java:200-387](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L200-L387)
- [DlmsConnection.java:200-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L200-L520)
- [SecuritySuite.java:1-200](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L200)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)
- [ConformanceBitMatrixTest.java:50-320](file://src/test/java/org/openmuc/jdlms/ConformanceBitMatrixTest.java#L50-L320)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

## 结论

DLMS/COSEM 是智能电网中设备管理的核心协议族。DLMS 定义应用层服务和协商流程，COSEM 定义对象模型和数据访问语义。jDLMS 通过 ASN.1 定义、Java 类型生成、会话层、传输层和安全套件，为开发者提供了完整的协议栈实现。

初学者可以从 `SampleClient` 入手，理解如何构建安全套件、建立连接、读取属性；然后深入 `DlmsConnection` 与 `APdu`，掌握 AARQ/AARE 关联、InitiateRequest/InitiateResponse 协商、GET/SET/ACTION 数据访问、加密 PDU 编码与解密、以及 RLRQ/RLRE 释放流程。结合 `cosem.asn` 与 `iso-acse-layer.asn`，可以更直观地理解协议结构与 Java 实现之间的映射关系。

此外，随着 `ConformanceSetting` 与 `ConformanceSettingConverter` 的对齐修正，DLMS 协商能力位现在严格遵循 Green Book Ed.10 Table 77：`DELTA_VALUE_ENCODING` 位于 bit 6，`MULTIPLE_REFERENCES` 位于 bit 14，`INFORMATION_REPORT` 与其废弃别名共同占用 bit 15，而保留位 7 保持未映射状态。这对实现兼容性、抓包分析与协议合规测试具有重要意义。