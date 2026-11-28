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

# 通用块传输（GBT）与超大 PDU 分片

<cite>
**本文引用的文件**   
- [GbtHelper.java](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java)
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [AssociationMessenger.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java)
</cite>

## 更新摘要
**变更内容**   
- 新增“通用保护编码路径”章节，说明 `DlmsConnection.encodeAPdu` 中通过 `useGeneralGloCiphering` 选择 general-glo-ciphering（标签 219）的发送逻辑
- 补充 SecuritySuite 中的 `generalProtection` 配置字段及其构建器方法
- 说明 AssociationMessenger 中与 DlmsConnection 对称的一般保护协商判断逻辑
- 更新依赖关系图，体现 General_Glo_Ciphering 包装器与通用块传输之间的协作关系

## 目录
1. [引言](#引言)
2. [项目结构中的 GBT 相关位置](#项目结构中的-gbt-相关位置)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [通用保护编码路径](#通用保护编码路径)
7. [依赖关系分析](#依赖关系分析)
8. [性能与行为特性](#性能与行为特性)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 引言
本文面向 jDLMS 中新增的通用块传输（General Block Transfer，简称 GBT）能力，重点说明：
- 在 `DlmsConnection` 中实现的 GBT 接收路径；
- `GbtHelper` 提供的控制字节工具；
- APDU 解码时对 GENERAL_BLOCK_TRANSFER 类型的识别；
- 协商能力枚举中新增的 `GENERAL_BLOCK_TRANSFER`；
- **新增**：当启用一般保护（general protection）时，数据 APDU 以 general-glo-ciphering（标签 219）封装发送，而非传统的 service-specific GLO ciphering。

需要特别指出的是：当前仓库证据显示 **发送方向尚未实现基于协商 PDU 大小的 GBT 分片**——现有代码实现了“接收并重组”端，用于自动将超过协商 PDU 大小的服务器响应流式分片进行重新组装。同时，新的 general protection 编码路径负责在已建立关联的数据 APDU 上应用 general-glo-ciphering 包装器。

该机制遵循 DLMS Green Book Ed.10 §7.4.4.3（GBT）以及 §9.2.7.2.4.7（general-glo-ciphering），其中明确指出：GENERAL_BLOCK_TRANSFER 的 APDU 以明文方式传输，真正的加密载荷位于 block_data 内部；而 general-glo-ciphering 则将原本平铺的 GLO 加密结果封装进 COSEMPDU 的 general_glo_ciphering 结构中。

## 项目结构中的 GBT 相关位置
| 文件 | 角色 |
|---|---|
| `src/main/java/org/openmuc/jdlms/internal/GbtHelper.java` | GBT 控制字节构造与解析工具类 |
| `src/main/java/org/openmuc/jdlms/DlmsConnection.java` | 客户端连接入口，包含 GBT 接收、确认、重组逻辑以及 general protection 编码路径 |
| `src/main/java/org/openmuc/jdlms/internal/APdu.java` | APDU 解码器，声明 GENERAL_BLOCK_TRANSFER 为非加密 COSEMPDU 类型，并提供 `encodeGeneralCiphering` 方法 |
| `src/main/java/org/openmuc/jdlms/ConformanceSetting.java` | 协商能力枚举，新增 GENERAL_BLOCK_TRANSFER 和 GENERAL_PROTECTION 位 |
| `src/main/java/org/openmuc/jdlms/SecuritySuite.java` | 安全套件配置，新增 `generalProtection` 标志及构建器方法 |
| `src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java` | 服务端关联消息处理，包含与服务端侧一致的 general protection 判断逻辑 |

```mermaid
graph TB
    A["应用调用<br/>DlmsConnection.get()/set()"] --> B["会话层<br/>SessionLayerListenerImpl.dataReceived()"]
    B --> C["APDU 解码<br/>encodeData()"]
    C --> D{"是否为 GENERAL_BLOCK_TRANSFER？"}
    D -->|是| E["handleGbtBlock()<br/>按块重组"]
    D -->|否| F["常规 COSEM PDU 路由"]
    E --> G["sendGbtAck()<br/>返回确认块"]
    E --> H["dataReceived()<br/>重组后继续处理"]
    
    I["出站编码<br/>encodeAPdu()"] --> J{"是否启用 general protection？"}
    J -->|是| K["encodeGeneralCiphering()<br/>使用标签 219"]
    J -->|否| L["传统 encode()<br/>service-specific GLO"]
```

**图表来源**
- [DlmsConnection.java:1010-1035](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1035)
- [DlmsConnection.java:1092-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1092-L1145)
- [DlmsConnection.java:860-895](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L860-L895)
- [APdu.java:100-145](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L100-L145)
- [APdu.java:351-395](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L351-L395)

**章节来源**
- [DlmsConnection.java:50-70](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L50-L70)
- [DlmsConnection.java:1010-1035](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1035)
- [APdu.java:100-145](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L100-L145)
- [ConformanceSetting.java:17-23](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L17-L23)

## 核心组件
### GbtHelper：GBT 控制字节工具
`GbtHelper` 是纯工具类，负责：
- 构造控制字节；
- 判断是否最后一个块；
- 提取序列号；
- 计算下一个序列号。

关键约束：
- 序列号范围为 1 到 15；
- 超出范围会抛出非法参数异常；
- 控制字节的最高位表示最后块；
- 低四位携带序列号；
- 窗口字段在当前实现中被描述为“窗口大小为 1”，即每块确认后发送下一块。

```mermaid
classDiagram
    class GbtHelper {
        +blockControl(lastBlock, sequenceNumber) byte
        +isLastBlock(control) boolean
        +sequenceNumber(control) int
        +nextSequence(sequenceNumber) int
    }
```

**图表来源**
- [GbtHelper.java:1-70](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L1-L70)

**章节来源**
- [GbtHelper.java:18-69](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L18-L69)

### DlmsConnection：GBT 接收、重组与 general protection 编码
`DlmsConnection` 通过内部监听器处理从会话层收到的原始字节，并在检测到 GENERAL_BLOCK_TRANSFER 时进入 GBT 接收流程。同时，其 `encodeAPdu` 方法新增了 general protection 编码路径。

主要职责包括：
- 在收到第一个块时初始化重组缓冲区；
- 校验块序号连续性；
- 对非最后块发送确认；
- 对最后块完成重组并递归调用数据接收处理；
- 在异常或断链时重置重组状态；
- **新增**：根据 `useGeneralGloCiphering` 判断是否使用 general-glo-ciphering 包装器发送数据 APDU。

```mermaid
flowchart TD
    Start(["收到 GENERAL_BLOCK_TRANSFER"]) --> InitCheck["检查是否为第 1 个块且未开始重组"]
    InitCheck -->|是| InitState["初始化重组缓冲区和期望块号"]
    InitCheck -->|否| ValidateBlock["校验块序号"]
    ValidateBlock --> Valid{"序号连续？"}
    Valid -->|否| Abort["中止重组并报错"]
    Valid -->|是| Append["写入块数据"]
    Append --> CheckLast{"是否最后块？"}
    CheckLast -->|否| SendAck["发送确认块"]
    SendAck --> NextBlock["递增期望块号"]
    NextBlock --> End(["等待下一块"])
    CheckLast -->|是| Reassemble["读取完整数据"]
    Reassemble --> Reset["清空重组状态"]
    Reset --> Reenter["递归调用 dataReceived()"]
    Reenter --> End
    
    EncodeStart["encodeAPdu()"] --> SecCheck{"securitySuite.getEncryptionMechanism() != NONE？"}
    SecCheck -->|是| GenProtCheck{"useGeneralGloCiphering()？"}
    GenProtCheck -->|是| WrapEncode["encodeGeneralCiphering()"]
    GenProtCheck -->|否| PlainEncode["encode()"]
    SecCheck -->|否| UnencEncode["unencryptedEncode()"]
```

**图表来源**
- [DlmsConnection.java:687-690](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L687-L690)
- [DlmsConnection.java:1092-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1092-L1145)
- [DlmsConnection.java:860-895](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L860-L895)

**章节来源**
- [DlmsConnection.java:687-690](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L687-L690)
- [DlmsConnection.java:1010-1035](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1035)
- [DlmsConnection.java:1092-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1092-L1145)

### APdu：GENERAL_BLOCK_TRANSFER 类型标识与 general protection 编码
`APdu.isEncrypted()` 明确将 `GENERAL_BLOCK_TRANSFER` 归类为非加密 COSEMPDU。这与 Green Book 的要求一致：GENERAL_BLOCK_TRANSFER 本身以明文传输，真正需要加解密的数据位于其 `block_data` 内。

此外，`COSEMpdu.Choices.GENERAL_BLOCK_TRANSFER` 是协议选择分支的关键标志，用于区分普通 COSEM 服务和 GBT 流。**新增**：`encodeGeneralCiphering` 方法提供 general-glo-ciphering（标签 219）和 general-ded-ciphering（标签 220）的封装逻辑。

**章节来源**
- [APdu.java:100-145](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L100-L145)
- [APdu.java:351-395](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L351-L395)

### ConformanceSetting：协商能力中的 GBT 与 general protection
`ConformanceSetting.GENERAL_BLOCK_TRANSFER` 对应 Green Book 表格 77 中的第 2 位，用于在关联阶段声明双方支持通用块传输。**新增**：`ConformanceSetting.GENERAL_PROTECTION` 对应同一表格的第 1 位，用于声明双方支持 general-glo/ded/general-ciphering 和 general-signing。

**章节来源**
- [ConformanceSetting.java:17-23](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L17-L23)
- [ConformanceSetting.java:27-30](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L27-L30)

## 架构总览
下图展示 GBT 接收路径和 general protection 编码路径在整个连接生命周期中的位置：

```mermaid
sequenceDiagram
    participant Server as "DLMS 服务器"
    participant Session as "会话层监听器"
    participant Connection as "DlmsConnection"
    participant Codec as "APdu 解码器"
    participant Gbt as "GBT 重组逻辑"
    participant App as "上层业务处理"

    Note over Server,App: 接收路径
    Server-->>Session: "明文 GENERAL_BLOCK_TRANSFER 帧"
    Session->>Connection: "dataReceived(原始字节)"
    Connection->>Codec: "encodeData()"
    Codec-->>Connection: "APDU（COSEMPDU=GENERAL_BLOCK_TRANSFER）"
    Connection->>Connection: "检测 GENERAL_BLOCK_TRANSFER"
    Connection->>Gbt: "handleGbtBlock()"
    alt "非最后块"
        Gbt->>Server: "sendGbtAck()"
        Gbt-->>Connection: "等待下一块"
    else "最后块"
        Gbt->>Gbt: "重组完整载荷"
        Gbt->>App: "dataReceived(重组后的完整数据)"
    end
    
    Note over Server,App: 发送路径
    App->>Connection: "get()/set() 请求"
    Connection->>Connection: "encodeAPdu()"
    alt "启用 general protection"
        Connection->>Codec: "encodeGeneralCiphering() (标签 219)"
        Codec-->>Server: "general-glo-ciphering 包装的 APDU"
    else "传统 GLO ciphering"
        Connection->>Codec: "encode() (service-specific)"
        Codec-->>Server: "传统加密 APDU"
    end
```

**图表来源**
- [DlmsConnection.java:1010-1035](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1035)
- [DlmsConnection.java:1092-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1092-L1145)
- [DlmsConnection.java:1131-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1131-L1145)
- [DlmsConnection.java:860-895](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L860-L895)
- [APdu.java:351-395](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L351-L395)

## 详细组件分析

### GbtHelper 的行为语义
`GbtHelper` 暴露四个静态方法：
- `blockControl(boolean lastBlock, int sequenceNumber)`：构造控制字节。若 `sequenceNumber` 不在 1 到 15 范围，则抛出非法参数异常。
- `isLastBlock(byte control)`：检查最高位是否置位。
- `sequenceNumber(byte control)`：取低四位作为序列号；若对方未设置序列号，结果可能为 0。
- `nextSequence(int sequenceNumber)`：在 15 之后回绕到 1。

复杂度方面，这些操作均为常数时间，不涉及内存分配或外部 I/O。

**章节来源**
- [GbtHelper.java:18-69](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L18-L69)

### DlmsConnection 中的 GBT 接收流程
#### 入口判定
当会话层回调 `dataReceived` 时，`DlmsConnection` 先尝试解码 APDU，然后检查 COSEMPDU 的选择分支。如果选择索引为 `GENERAL_BLOCK_TRANSFER`，则直接交给 `handleGbtBlock`，不再走常规响应队列。

#### 重组状态
重组状态由两个成员变量维护：
- `gbtReassembly`：字节数组输出流，保存已接收块；
- `gbtNextBlockNumber`：期望的下一个块号。

首次收到块号为 1 的块时创建重组缓冲区，并将期望块号设为 1。

#### 块序号校验
若尚未开始重组，或收到块的序号不等于期望块号，则终止重组并上报错误。错误消息包含实际收到的块号和期望块号。

#### 确认逻辑
若控制字节标记不是最后块，则调用 `sendGbtAck` 发送确认。确认块使用接收到的控制字节，并将 `block_number_ack` 设置为已接收的块号。随后递增期望块号，继续等待下一块。

#### 最终重组
若控制字节标记为最后块，则读取重组缓冲区的全部数据，清空重组状态，再递归调用 `dataReceived`，让后续处理逻辑把重组后的完整 APDU 当作正常消息处理。

#### 安全与解密密码
`encodeData` 中显式说明：GENERAL_BLOCK_TRANSFER 以明文传输。因此，即使启用了加密机制，这类帧也不会被外层解包为加密 COSEMPDU。真正的密文在 `block_data` 内部。

```mermaid
flowchart TD
    Entry["dataReceived()"] --> Decode["encodeData()"]
    Decode --> IsGbt{"COSEMPDU 是否为 GENERAL_BLOCK_TRANSFER？"}
    IsGbt -->|是| Handle["handleGbtBlock()"]
    IsGbt -->|否| Route["常规 COSEM 路由"]
    Handle --> FirstBlock{"是否为第 1 个块？"}
    FirstBlock -->|是| Init["初始化重组缓冲区"]
    FirstBlock -->|否| Validate["校验块号"]
    Init --> Validate
    Validate --> Ok{"块号连续？"}
    Ok -->|否| Error["中止并上报 IO 异常"]
    Ok -->|是| Write["写入块数据"]
    Write --> Last{"是否最后块？"}
    Last -->|否| Ack["sendGbtAck()"]
    Ack --> Wait["等待下一块"]
    Last -->|是| Assemble["重组完整数据"]
    Assemble --> Recurse["递归调用 dataReceived()"]
```

**图表来源**
- [DlmsConnection.java:1010-1035](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1035)
- [DlmsConnection.java:1092-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1092-L1145)

**章节来源**
- [DlmsConnection.java:1010-1035](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1035)
- [DlmsConnection.java:1092-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1092-L1145)
- [DlmsConnection.java:1131-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1131-L1145)

### APdu 中的 GBT 分类
`APdu.isEncrypted()` 明确列出 `GENERAL_BLOCK_TRANSFER` 为非加密类型。这意味着：
- 外层 APDU 不经过 COSEMPDU 加密层；
- 安全套件和帧计数主要用于其他 COSEMPDU；
- GBT 的安全语义由 `block_data` 内部的加密载荷承担。

**章节来源**
- [APdu.java:100-145](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L100-L145)

### 当前缺失的发送路径
根据现有代码检索结果，未发现以下发送相关实现：
- 没有名为 `gBtSend`、`sendGbtBlock`、`gbtSend` 的方法；
- 没有向服务器主动发送 `General_Block_Transfer` 请求的代码；
- 没有基于协商 PDU 大小对出站 APDU 进行 GBT 分片的逻辑。

因此，文档不能声称“发送方向已实现”。现有实现应准确描述为：**客户端侧的 GBT 接收与重组路径**。

**章节来源**
- [DlmsConnection.java:1010-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1145)

## 通用保护编码路径

### 概述
jDLMS 新增了一般保护（general protection）编码路径，允许在已建立关联的数据 APDU 上使用 general-glo-ciphering（标签 219）或 general-ded-ciphering（标签 220）包装器，而不是传统的 service-specific GLO ciphering。这一机制遵循 Green Book Ed.10 §9.2.7.2.4.7，其中 general protection 是可协商的符合性特性，对应符合性块第 1 位。

### 触发条件
`DlmsConnection.useGeneralGloCiphering` 方法定义了 general protection 编码路径的触发条件：
- `securitySuite.isGeneralProtection()` 返回 true；
- `aPdu.getAcseAPdu() == null`（即不是 AARQ/AARE 等 ACSE 部分）；
- `this.serverSystemTitle != null`（已通过 HLS 认证获得服务器系统标题）。

```mermaid
flowchart TD
    EncodeStart["encodeAPdu()"] --> EncMech{"encryptionMechanism != NONE？"}
    EncMech -->|否| PlainPath["unencryptedEncode()"]
    EncMech -->|是| GenProtCheck{"useGeneralGloCiphering()？"}
    GenProtCheck -->|否| TraditionalPath["encode() (service-specific GLO)"]
    GenProtCheck -->|是| GeneralPath["encodeGeneralCiphering() (标签 219)"]
    
    GenProtCheck --> Conditions{"三个条件都满足？"}
    Conditions -->|是| True["true"]
    Conditions -->|否| False["false"]
```

**图表来源**
- [DlmsConnection.java:860-895](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L860-L895)

**章节来源**
- [DlmsConnection.java:860-895](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L860-L895)

### SecuritySuite 配置
`SecuritySuite` 类新增了 `generalProtection` 布尔字段及其访问器 `isGeneralProtection()`。通过 `SecuritySuiteBuilder.setGeneralProtection(boolean)` 方法可以在构建安全套件时启用一般保护。

重要语义：
- general protection 仅在已建立的关联中使用，AARQ/AARE 仍走 service-specific GLO ciphering；
- 这是因为 general protection 仅协商应用上下文中的 xDLMS APDU 加密方式，不影响关联建立过程；
- 服务器系统标题通常通过 HLS 认证从 AARE 中获得，在此之前无法使用 general protection。

**章节来源**
- [SecuritySuite.java:46-50](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L46-L50)
- [SecuritySuite.java:113-119](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L119)
- [SecuritySuite.java:355-366](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L355-L366)

### APdu.encodeGeneralCiphering 实现
`APdu.encodeGeneralCiphering` 方法实现了 general-glo-ciphering 和 general-ded-ciphering 的封装逻辑：

1. 首先使用原有的 `encodeCosemPdu` 方法编码 COSEMPDU；
2. 获取原始标签并根据规则计算新标签（GLO ciphering 标签偏移）；
3. 使用 `GcmModule.processPlain` 对内容进行加密；
4. 剥离内层 APDU 的标签和长度信息；
5. 创建 `General_Glo_Ciphering` 或 `General_Ded_Ciphering` 包装器；
6. 将加密内容放入包装器的 `ciphered_content` 字段；
7. 使用系统标题填充包装器的 `system_title` 字段。

关键差异：
- 传统 GLO ciphering 直接在 APDU 外层添加加密标记；
- general-glo-ciphering 将加密内容封装在 COSEMPDU 的 `general_glo_ciphering` 结构中；
- general protection 包装器携带独立的系统标题，而不是使用 APDU 层的系统标题。

**章节来源**
- [APdu.java:351-395](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L351-L395)

### 服务端对称实现
`AssociationMessenger` 在服务端也实现了与客户端对称的 general protection 判断逻辑，确保两端在 association 建立过程中保持一致的处理方式。

**章节来源**
- [AssociationMessenger.java:184-194](file://src/main/java-server/org/openmuc/jdlms/internal/association/AssociationMessenger.java#L184-L194)

## 依赖关系分析
```mermaid
graph LR
    Conn["DlmsConnection"] --> Helper["GbtHelper"]
    Conn --> Apdu["APdu"]
    Conn --> Choice["COSEMpdu.Choices.GENERAL_BLOCK_TRANSFER"]
    Conn --> Settings["ConformanceSetting.GENERAL_BLOCK_TRANSFER"]
    Conn --> SecSuite["SecuritySuite.generalProtection"]
    Conn --> Session["SessionLayerListenerImpl"]
    Apdu --> Gcm["GcmModule"]
    Apdu --> Wrapper["General_Glo_Ciphering"]
    Conn --> Wrapper
```

**图表来源**
- [DlmsConnection.java:50-70](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L50-L70)
- [DlmsConnection.java:1010-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1145)
- [DlmsConnection.java:860-895](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L860-L895)
- [APdu.java:100-145](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L100-L145)
- [APdu.java:351-395](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L351-L395)
- [ConformanceSetting.java:17-23](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L17-L23)
- [SecuritySuite.java:46-50](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L46-L50)

**章节来源**
- [DlmsConnection.java:50-70](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L50-L70)
- [DlmsConnection.java:1010-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1145)
- [APdu.java:100-145](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L100-L145)
- [ConformanceSetting.java:17-23](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L17-L23)

## 性能与行为特性
- 内存占用：重组过程使用 `ByteArrayOutputStream`，会在内存中累积整个 GBT 流。对于非常大的响应，这可能成为瓶颈。
- 时间复杂度：每个块写入一次重组缓冲区；最后块触发一次完整拷贝。整体近似线性于总字节数。
- 网络行为：当前实现采用逐块确认模式，符合文档注释中“窗口大小为 1”的描述。
- 安全性：GENERAL_BLOCK_TRANSFER 外层明文，但 `block_data` 可承载加密载荷；因此不应把 GBT 视为完全明文通信。
- 健壮性：块序号不连续会立即中止重组并上报错误，避免长时间挂起。
- **新增**：general protection 编码路径相比传统 GLO ciphering 增加了额外的包装器编码开销，但提供了更结构化的加密载荷组织方式。

[本节为一般性指导，不直接分析具体代码行]

## 故障排查指南
### 收到“意外的通用块传输块”
常见原因：
- 上一个 GBT 流未完成；
- 块序号丢失或乱序；
- 对端未按顺序发送块。

定位要点：
- 检查 `handleGbtBlock` 中期望块号与实际块号不一致时的错误信息；
- 确认是否收到块号 1 的新流；
- 确认是否存在连接中断后未正确重置重组状态。

**章节来源**
- [DlmsConnection.java:1092-1125](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1092-L1125)

### GBT 确认未发出
可能原因：
- 控制字节未被识别为非最后块；
- 底层会话层发送失败；
- 网络链路断开导致 `IOException`。

定位要点：
- 检查控制字节是否由 `GbtHelper.isLastBlock` 正确判断；
- 检查 `sendGbtAck` 是否成功发送；
- 查看上层错误回调是否记录 IO 异常。

**章节来源**
- [DlmsConnection.java:1110-1145](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1110-L1145)
- [GbtHelper.java:35-43](file://src/main/java/org/openmuc/jdlms/internal/GbtHelper.java#L35-L43)

### GBT 无法触发
可能原因：
- 对端未启用 `GENERAL_BLOCK_TRANSFER` 协商能力；
- 实际响应未超过协商 PDU 大小；
- 上层未发起可能产生大响应的请求。

建议检查：
- `ConformanceSetting.GENERAL_BLOCK_TRANSFER` 是否参与协商；
- 对端能力表是否声明该位；
- 是否确实收到 GENERAL_BLOCK_TRANSFER 类型的 COSEMPDU。

**章节来源**
- [ConformanceSetting.java:17-23](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L17-L23)
- [DlmsConnection.java:1010-1035](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L1010-L1035)

### General protection 编码路径未生效
可能原因：
- `SecuritySuite` 未设置 `generalProtection = true`；
- 尚未通过 HLS 认证获得服务器系统标题；
- 正在处理 AARQ/AARE 等 ACSE 部分；
- 加密机制未启用。

建议检查：
- `securitySuite.isGeneralProtection()` 返回值；
- `aPdu.getAcseAPdu()` 是否为 null；
- `serverSystemTitle` 是否已设置；
- `useGeneralGloCiphering` 方法的判断结果。

**章节来源**
- [DlmsConnection.java:860-895](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L860-L895)
- [SecuritySuite.java:113-119](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L113-L119)

## 结论
jDLMS 当前针对通用块传输的实现集中在客户端接收侧：
- `GbtHelper` 提供 GBT 控制字节的构造与解析；
- `DlmsConnection` 在会话层回调中识别 GENERAL_BLOCK_TRANSFER，并按块重组；
- `APdu` 将 GENERAL_BLOCK_TRANSFER 明确标记为非加密外层类型；
- `ConformanceSetting` 新增 GENERAL_BLOCK_TRANSFER 和 GENERAL_PROTECTION 协商位。

**新增**：jDLMS 还实现了 general protection 编码路径，允许在已建立关联的数据 APDU 上使用 general-glo-ciphering（标签 219）包装器，替代传统的 service-specific GLO ciphering。这一功能通过 `DlmsConnection.useGeneralGloCiphering` 方法进行条件判断，并通过 `APdu.encodeGeneralCiphering` 方法实现具体的封装逻辑。

现有实现满足“接收并重组超大响应”的需求，但未发现发送方向基于协商 PDU 大小的 GBT 分片实现。若未来需要自动将超过协商 PDU 大小的出站 APDU 分片为 GBT 流，应在 `DlmsConnection` 或专用发送管线中增加发送逻辑，并与现有 `GbtHelper` 及 `General_Block_Transfer` ASN.1 类型协同。同时，general protection 编码路径为未来的 GBT 发送提供了更好的加密包装基础。

[本节为总结性内容，不直接分析具体代码行]