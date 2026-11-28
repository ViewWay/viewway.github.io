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

# 通用 GLO/GED APDU 加密（标签 219/220/221）

<cite>
**本文引用的文件**
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [General_Glo_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java)
- [General_Ded_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java)
- [General_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [GeneralCipheringRoundTripTest.java](file://src/test/java/org/openmuc/jdlms/internal/GeneralCipheringRoundTripTest.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全性考虑](#性能与安全性考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文档聚焦 jDLMS 中对 Green Book Ed.10 §9.2.7.6 的三种通用封装实现：
- General_Glo_Ciphering（标签 219，使用全局单播密钥保护 xDLMS APDU）。
- General_DED_Ciphering（标签 220，使用专用密钥保护 xDLMS APDU）。
- General_Ciphering（标签 221，富格式通用封装，包含发起方系统标题、接收方系统标题等元数据）。

这些封装将经过 AES-GCM 保护的 xDLMS APDU 作为密文载荷嵌入 ASN.1/XDR 结构中；在解码时，jDLMS 从包装结构中提取 originator system title，将其用作 AES-GCM 解密密钥输入，从而恢复出原始内层 APDU。该机制允许接收端根据报文携带的系统标题选择正确的密钥上下文，而不是仅依赖预配置的服务端系统标题。

## 项目结构
围绕通用 GLO/GED 加密的相关代码分布在以下位置：
- APDU 编解码逻辑位于内部 `internal` 包。
- 三个包装类型由 ASN.1 编译器生成，位于 `java-gen` 目录下的 `asn1/cosem` 包中。
- 测试用例覆盖 219/220 标签的往返加解密行为。

```mermaid
graph TB
    A["APdu.java<br/>通用 GLO/GED 封装入口"] --> B["COSEMpdu.java<br/>COSEM PDU 选择器"]
    A --> C["General_Glo_Ciphering.java<br/>标签 219"]
    A --> D["General_Ded_Ciphering.java<br/>标签 220"]
    A --> E["General_Ciphering.java<br/>标签 221"]
    F["GeneralCipheringRoundTripTest.java<br/>端到端验证"] --> A
```

**图表来源**
- [APdu.java:201-435](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L435)
- [COSEMpdu.java:78-80](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L78-L80)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [General_Ciphering.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java#L1-L144)
- [GeneralCipheringRoundTripTest.java:1-118](file://src/test/java/org/openmuc/jdlms/internal/GeneralCipheringRoundTripTest.java#L1-L118)

**章节来源**
- [APdu.java:201-435](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L435)
- [GeneralCipheringRoundTripTest.java:1-118](file://src/test/java/org/openmuc/jdlms/internal/GeneralCipheringRoundTripTest.java#L1-L118)

## 核心组件
本节说明与通用 GLO/GED 加密直接相关的核心类与方法。

### APdu：通用封装编解码入口
`APdu` 是 xDLMS APDU 的高层容器，负责 ACSE 与 COSEM 两层的组装、解包以及安全处理。其通用 GLO/GED 相关能力包括：
- `encodeGeneralCiphering(buffer, frameCounter, ownSystemTitle, recipientSystemTitle, securitySuite, wrapperTag, rawMessageBuilder)`：对当前 COSEM PDU 执行 AES-GCM 加密，并将密文与发起方系统标题写入 219 或 220 包装。
- `decode(bytes, serverSystemTitle, frameCounter, securitySuite, rawMessageBuilder, replayGuard)`：检测外层标签是否为 219/220/221；若是，则先解析包装结构，再根据 originator system title 解密内层 APDU。
- `isEncrypted()`：标记 GLO/DED 变体及通用封装为已加密类型。

关键行为要点：
- 内层 APDU 使用普通 GLO/DED 加密流程，即通过 `GcmModule.processPlain` 产生带标签和长度的 AES-GCM 输出。
- 包装阶段会剥离内层 APDU 的标签与长度字段，只保留纯密文字节序列。
- 对于 219/220，包装结构只携带 `system_title` 和 `ciphered_content`；对于 221，富结构还包含 `originator_system_title`、`recipient_system_title`、`date_time`、`other_information`、`key_info` 等可选字段。
- 解码路径统一通过 `generalCipheringContentOf` 从三种包装中提取发起方系统标题和密文内容，再交给 `GcmModule.decrypt`。

**章节来源**
- [APdu.java:120-170](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L120-L170)
- [APdu.java:201-258](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L258)
- [APdu.java:299-435](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L299-L435)

### General_Glo_Ciphering：标签 219
该类表示 Green Book §9.2.7.6 中的 General_Glo_Ciphering 结构：
- 字段：`code`（缓存编码结果）、`system_title`（发起方系统标题）、`ciphered_content`（AES-GCM 密文）。
- 编码顺序：先写 `ciphered_content`，再写 `system_title`。
- 解码顺序：先读 `system_title`，再读 `ciphered_content`。

它用于全局单播密钥场景：发送端用全局密钥加密内层 APDU，并把发起方系统标题放入包装，供接收端选择对应密钥上下文。

**章节来源**
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)

### General_Ded_Ciphering：标签 220
该类结构与 General_Glo_Ciphering 相同，但语义上对应专用密钥：
- 同样包含 `system_title` 和 `ciphered_content`。
- 发送端使用专用密钥加密内层 APDU。
- 接收端依据包装中的发起方系统标题选择专用密钥上下文。

**章节来源**
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)

### General_Ciphering：标签 221
该类表示更丰富的通用封装：
- 关键字段：`transaction_id`、`originator_system_title`、`recipient_system_title`、`date_time`、`other_information`、`key_info`、`ciphered_content`。
- 编码顺序：从 `ciphered_content` 开始反向写出各字段。
- 解码顺序：按定义顺序依次读取所有字段。

虽然当前 `APdu.encodeGeneralCiphering` 方法主要面向 219/220，但解码路径支持 221，并从中提取 `originator_system_title` 与 `ciphered_content`。

**章节来源**
- [General_Ciphering.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java#L1-L144)

### COSEMpdu：包装选择器
`COSEMpdu` 维护一个选择器，决定当前 COSEM PDU 是普通业务 PDU、General_Glo_Ciphering、General_Ded_Ciphering 还是 General_Ciphering。其关键常量：
- `GENERAL_GLO_CIPHERING(219)`
- `GENERAL_DED_CIPHERING(220)`
- `GENERAL_CIPHERING(221)`

这些选择器值与 Green Book 标签一一对应。

**章节来源**
- [COSEMpdu.java:78-80](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L78-L80)
- [COSEMpdu.java:231-247](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L231-L247)
- [COSEMpdu.java:759-773](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L759-L773)
- [COSEMpdu.java:1032-1045](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1032-L1045)

## 架构总览
下图展示通用 GLO/GED 加密在发送端与接收端的整体数据流。

```mermaid
sequenceDiagram
    participant Sender as "发送端 APdu"
    participant Inner as "内层 COSEM PDU"
    participant Cipher as "AES-GCM 加密模块"
    participant Wrapper as "通用包装结构"
    participant Receiver as "接收端 APdu"
    participant Decrypt as "AES-GCM 解密模块"

    Sender->>Inner: "编码内层 xDLMS APDU"
    Sender->>Cipher: "使用系统标题与帧计数器加密"
    Cipher-->>Sender: "返回带标签长度的密文"
    Sender->>Wrapper: "剥离标签长度，写入 ciphered_content"
    Wrapper->>Wrapper: "写入 system_title / originator_system_title"
    Wrapper-->>Receiver: "传输 219/220/221 包装"
    Receiver->>Wrapper: "解析包装结构"
    Receiver->>Decrypt: "使用 originator system title 解密"
    Decrypt-->>Receiver: "恢复内层明文 APDU"
    Receiver->>Receiver: "重新解码 COSEM PDU"
```

**图表来源**
- [APdu.java:201-258](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L258)
- [APdu.java:299-435](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L299-L435)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [General_Ciphering.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java#L1-L144)

## 详细组件分析

### APdu 发送路径：encodeGeneralCiphering
该方法完成“内层加密 + 包装封装”两个阶段。

```mermaid
flowchart TD
    Start(["进入 encodeGeneralCiphering"]) --> EncodeInner["编码内层 COSEM PDU"]
    EncodeInner --> ComputeInnerTag["计算内层 GLO/DED 标签"]
    ComputeInnerTag --> EncryptInner["调用 AES-GCM 加密内层 APDU"]
    EncryptInner --> StripHeader["剥离内层 APDU 的标签与长度"]
    StripHeader --> BuildWrapper{"wrapperTag 是 220 吗？"}
    BuildWrapper -->|是| CreateDed["创建 General_Ded_Ciphering"]
    BuildWrapper -->|否| CreateGlo["创建 General_Glo_Ciphering"]
    CreateDed --> SetFields["设置 system_title 与 ciphered_content"]
    CreateGlo --> SetFields
    SetFields --> EncodeWrapper["编码 COSEMpdu 包装"]
    EncodeWrapper --> RecordRaw["记录原始消息数据"]
    RecordRaw --> End(["返回包装长度"])
```

**图表来源**
- [APdu.java:299-369](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L299-L369)
- [APdu.java:371-382](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L371-L382)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)

关键点：
- 内层标签变化规则：若原标签小于 25，则加 32；否则加 8。
- 包装不重复携带完整内层信封，而是仅保存密文字节。
- 219 与 220 的区别在于使用的对称密钥不同：前者走全局密钥，后者走专用密钥。

**章节来源**
- [APdu.java:299-382](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L299-L382)

### APdu 接收路径：decode 与通用包装解析
接收端首先判断外层标签是否为通用封装；如果是，则：
1. 解析包装 COSEM PDU。
2. 从包装中提取发起方系统标题与密文内容。
3. 使用发起方系统标题作为 AES-GCM 解密输入。
4. 得到内层明文后重新解码 COSEM PDU。

```mermaid
flowchart TD
    ReadBytes["读取原始字节"] --> CheckTag["检查外层标签"]
    CheckTag --> IsWrapper{"是否 219/220/221？"}
    IsWrapper -->|否| NormalDecode["按普通 GLO/DED 或明文流程处理"]
    IsWrapper -->|是| ParseWrapper["解析包装 COSEMpdu"]
    ParseWrapper --> ExtractContent["提取 originator system title 与 ciphered content"]
    ExtractContent --> DecryptInner["使用 originator system title 解密"]
    DecryptInner --> Reassemble["构造内层明文输入流"]
    Reassemble --> DecodeInner["解码内层 COSEM PDU"]
    NormalDecode --> Done(["完成"])
    DecodeInner --> Done
```

**图表来源**
- [APdu.java:201-258](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L258)
- [APdu.java:417-435](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L417-L435)

这里的关键设计是：**接收端不再依赖预配置的 serverSystemTitle 来决定解密密钥上下文，而是以包装中携带的 originator system title 为准**。这使多设备、多密钥上下文的 DLMS 通信更加灵活。

**章节来源**
- [APdu.java:201-258](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L258)
- [APdu.java:417-435](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L417-L435)

### 标签与类型映射
| 标签 | 名称 | 用途 | 关键字段 |
|---|---|---|---|
| 219 | General_Glo_Ciphering | 使用全局单播密钥保护内层 APDU | `system_title`、`ciphered_content` |
| 220 | General_Ded_Ciphering | 使用专用密钥保护内层 APDU | `system_title`、`ciphered_content` |
| 221 | General_Ciphering | 富格式通用封装，携带更多元数据 | `originator_system_title`、`recipient_system_title`、`date_time`、`other_information`、`key_info`、`ciphered_content` |

**章节来源**
- [COSEMpdu.java:78-80](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L78-L80)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [General_Ciphering.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java#L1-L144)

### 关于 Acknowledgement（0xDD）
在仓库中未发现名为 `Acknowledgement` 的 COSEM PDU 类，也未发现显式处理标签 `0xDD` 的通用 GLO/GED 分支。当前实现覆盖的是：
- 219：General_Glo_Ciphering
- 220：General_Ded_Ciphering
- 221：General_Ciphering

因此，“Acknowlegement（0xDD）”在当前代码库中没有独立的通用封装实现。如果未来需要支持，应在 `APdu.isEncrypted`、`APdu.decode` 的标签判断以及 `encodeGeneralCiphering` 的包装构建处扩展。

**章节来源**
- [APdu.java:120-170](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L120-L170)
- [APdu.java:201-258](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L258)
- [APdu.java:417-435](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L417-L435)

## 依赖关系分析

```mermaid
classDiagram
    class APdu {
        +encodeGeneralCiphering()
        +decode()
        +isEncrypted()
    }

    class COSEMpdu {
        +setgeneral_glo_ciphering()
        +setgeneral_ded_ciphering()
        +setgeneral_ciphering()
    }

    class General_Glo_Ciphering {
        +system_title
        +ciphered_content
    }

    class General_Ded_Ciphering {
        +system_title
        +ciphered_content
    }

    class General_Ciphering {
        +originator_system_title
        +recipient_system_title
        +ciphered_content
    }

    APdu --> COSEMpdu : "构造包装"
    COSEMpdu --> General_Glo_Ciphering : "选择 219"
    COSEMpdu --> General_Ded_Ciphering : "选择 220"
    COSEMpdu --> General_Ciphering : "选择 221"
```

**图表来源**
- [APdu.java:299-435](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L299-L435)
- [COSEMpdu.java:189-247](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L189-L247)
- [COSEMpdu.java:1032-1045](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L1032-L1045)
- [General_Glo_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Glo_Ciphering.java#L1-L96)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [General_Ciphering.java:1-144](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ciphering.java#L1-L144)

耦合性说明：
- `APdu` 是上层业务与底层安全模块之间的协调者。
- `COSEMpdu` 承担 ASN.1 选择器职责，避免外部调用方直接操作标签枚举。
- 三个包装类结构相近，便于统一处理；但它们语义不同，必须通过 `wrapperTag` 区分 219 与 220。

## 性能与安全性考虑

### 性能特性
- 内层 APDU 先进行常规 GLO/DED 加密，然后剥离标签与长度，再进行包装编码。这意味着通用封装会增加一次包装结构的序列化开销，但不会重复加密密文。
- 包装结构本身较小，主要载荷仍是内层密文；因此带宽成本主要来自内层 APDU 与 AEAD 标签。
- 解码路径会先解析包装，再解密内层，最后重新解析 COSEM PDU，存在两次 ASN.1 解析成本。

### 安全性特性
- 使用 AES-GCM 提供机密性与完整性校验。
- 通用封装通过 `system_title` 或 `originator_system_title` 绑定密钥上下文，避免接收端错误选择密钥。
- 测试覆盖了错误密钥导致解密失败的场景，表明非法密文不会被误接受。

建议：
- 保持帧计数器与系统标题一致管理。
- 在服务器侧严格校验 originator system title 与所选密钥的匹配关系。
- 对异常解密抛出明确异常，以便上层日志与监控。

[本节为一般性指导，不直接分析具体文件]

## 故障排查指南

常见问题与定位思路：
1. **收到 219/220 包装但无法解码**  
   - 检查是否正确识别标签 219/220/221。
   - 确认包装中的 `system_title` 或 `originator_system_title` 是否与预期密钥上下文匹配。
   - 核对帧计数器是否与发送端一致。

2. **解密成功但业务 PDU 解析失败**  
   - 检查内层 COSEM PDU 是否被正确重建。
   - 确认 `stripTagAndLength` 剥离后的密文边界正确。

3. **使用错误密钥仍能解码**  
   - 当前实现依赖 AES-GCM 认证标签，错误密钥通常会导致解密异常；若出现异常可接受，需检查上层是否吞掉异常。

参考测试：
- `GeneralCipheringRoundTripTest.generalGloCipheringRoundTrip` 验证标签 219 的往返。
- `GeneralCipheringRoundTripTest.generalDedCipheringRoundTripUsesTheDedicatedKey` 验证标签 220 使用专用密钥。
- `GeneralCipheringRoundTripTest.generalCipheringWithWrongKeyDoesNotDecode` 验证错误密钥应抛出异常。

**章节来源**
- [GeneralCipheringRoundTripTest.java:40-118](file://src/test/java/org/openmuc/jdlms/internal/GeneralCipheringRoundTripTest.java#L40-L118)
- [APdu.java:201-258](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L201-L258)
- [APdu.java:371-382](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L371-L382)

## 结论
jDLMS 当前对 Green Book Ed.10 §9.2.7.6 的实现集中在：
- `APdu.encodeGeneralCiphering`：对 219/220 包装进行内层 AES-GCM 加密与包装构建。
- `APdu.decode`：识别 219/220/221 包装，并根据 originator system title 解密内层 APDU。
- 生成的 ASN.1 包装类提供清晰的 `system_title` 与 `ciphered_content` 模型。
- 标签 221 的富结构支持更多元数据，但当前发送路径未直接使用。

目前未实现独立的 Acknowledgement（0xDD）通用封装。若业务需要，可在现有通用封装框架基础上扩展标签识别与包装类型。

[本节为总结性内容，不直接分析具体文件]