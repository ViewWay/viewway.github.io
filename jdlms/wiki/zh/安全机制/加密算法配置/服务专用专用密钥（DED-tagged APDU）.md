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

# 服务专用专用密钥（DED-tagged APDU）

<cite>
**本文引用的文件**
- [DedicatedKeySelectionTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java)
- [GcmModule.java](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [COSEMpdu.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java)
- [General_Ded_Ciphering.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java)
- [APdu.java](file://src/main/java/org/openmuc/jdlms/internal/APdu.java)
- [CipheringTest.java](file://src/test/java/org/openmuc/jdlms/CipheringTest.java)
- [cosem.asn](file://asn1/cosem/cosem.asn)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全特性](#性能与安全特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录](#附录)

## 引言
本次提交新增面向 Green Book Edition 10 9.2.7.3 的服务专用专用加密支持。其核心目标是：在关联阶段协商并携带“服务专用专用密钥”，使客户端对 DED-tagged APDU 使用专用密钥加密，而 GLO-tagged 或明文 APDU 继续使用全局单播密钥；同时通过 DedicatedKeySelectionTest 验证该选择逻辑。现有 W026 仅覆盖通用加密算法，尚未涵盖该机制，因此本说明聚焦于新增的 DED-tagged APDU 安全通道与密钥选择策略。

## 项目结构
围绕该特性的关键代码分布在以下位置：
- ASN.1 类型定义：COSEMpdu、General_Ded_Ciphering
- 安全模块：GcmModule
- 安全套件配置：SecuritySuite
- APDU 编解码与解密入口：APdu
- 测试用例：DedicatedKeySelectionTest、CipheringTest

```mermaid
graph TB
    A["ASN.1 定义<br/>cosem.asn"] --> B["COSEMpdu<br/>java-gen"]
    A --> C["General_Ded_Ciphering<br/>java-gen"]
    D["SecuritySuite<br/>安全套件配置"] --> E["GcmModule<br/>GCM 加解密与密钥选择"]
    F["APdu<br/>APDU 解析与解密入口"] --> E
    G["DedicatedKeySelectionTest<br/>DED-tagged 密钥选择测试"] --> E
    H["CipheringTest<br/>标准示例与端到端加解密"] --> E
    B --> F
    C --> F
```

**图表来源**
- [cosem.asn:25-76](file://asn1/cosem/cosem.asn#L25-L76)
- [COSEMpdu.java:33-85](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L33-L85)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [GcmModule.java:36-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L36-L181)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [DedicatedKeySelectionTest.java:1-78](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L1-L78)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

**章节来源**
- [cosem.asn:25-76](file://asn1/cosem/cosem.asn#L25-L76)
- [COSEMpdu.java:33-85](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L33-L85)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [GcmModule.java:36-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L36-L181)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [DedicatedKeySelectionTest.java:1-78](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L1-L78)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

## 核心组件
- SecuritySuite：封装全局单播密钥、认证密钥、密码与服务专用专用密钥，并提供构建器与访问方法。其中 dedicatedKey 字段用于承载协商后的服务专用密钥。
- GcmModule：实现基于 AES-GCM 的加解密流程，并根据 APDU tag 选择专用密钥或全局单播密钥。
- COSEMpdu：定义 COSEM PDU 的 CHOICE 标签集合，包含 GLO-tagged、DED-tagged、GENERAL_GLO_CIPHERING、GENERAL_DED_CIPHERING 等。
- General_Ded_Ciphering：表示 GENERAL_DED_CIPHERING (tag 220) 的 ASN.1 结构体。
- APdu：负责 ACSE 层解析、系统标题提取、以及调用 GcmModule.decrypt 进行 APDU 解密。
- DedicatedKeySelectionTest：断言 DED-tagged APDU 应使用专用密钥，GLO-tagged 与明文 APDU 使用全局单播密钥，且未配置专用密钥时回退到全局单播密钥。
- CipheringTest：提供标准文档示例的端到端加解密校验，同时演示 InitiateRequest 中携带专用密钥的场景。

**章节来源**
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [GcmModule.java:36-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L36-L181)
- [COSEMpdu.java:33-85](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L33-L85)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [DedicatedKeySelectionTest.java:1-78](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L1-L78)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

## 架构总览
该特性将“协议语义”“密钥管理”“加解密实现”解耦：
- 协议语义由 ASN.1 与生成的 COSEMpdu/General_Ded_Ciphering 表达。
- 密钥管理集中在 SecuritySuite，支持全局单播密钥与服务专用专用密钥并存。
- 加解密由 GcmModule 统一处理，并通过 encryptionKeyFor(tag) 根据 APDU tag 决定密钥来源。
- APdu 作为高层入口，负责从 ACSE 层抽取系统标题并调用 GcmModule.decrypt。

```mermaid
sequenceDiagram
    participant Client as "客户端应用"
    participant Apdu as "APdu"
    participant Gcm as "GcmModule"
    participant Suite as "SecuritySuite"

    Client->>Apdu: "decode(bytes, securitySuite)"
    Apdu->>Apdu: "解析ACSE/COSEMPDU, 提取systemTitle"
    Apdu->>Gcm: "decrypt(cipheredApdu, systemTitle, securitySuite)"
    Gcm->>Gcm: "读取帧计数器并进行抗重放检查(可选)"
    Gcm->>Suite: "getGlobalUnicastEncryptionKey()"
    Gcm->>Gcm: "构造IV(AES-GCM)"
    Gcm-->>Apdu: "返回明文APDU"
    Apdu-->>Client: "返回解析后的COSEMpdu"
```

**图表来源**
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [GcmModule.java:36-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L36-L181)
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)

## 详细组件分析

### 密钥选择与 DED-tagged APDU 路由
GcmModule.encryptionKeyFor(securitySuite, tag) 是本次特性的核心决策点：
- 若 tag ∈ {208..215} 或 tag == 220，则视为 DED-tagged。
- 当 SecuritySuite 中存在专用密钥时，优先使用该专用密钥。
- 否则回退到全局单播加密密钥。

```mermaid
flowchart TD
    Start(["开始"]) --> ReadTag["读取APDU tag"]
    ReadTag --> IsDed{"是否为DED-tagged?<br/>tag∈[208..215] 或 tag==220"}
    IsDed -->|否| UseGlobal["使用全局单播密钥"]
    IsDed -->|是| HasDed{"是否已协商专用密钥?"}
    HasDed -->|是| UseDed["使用专用密钥"]
    HasDed -->|否| UseGlobal
    UseDed --> End(["结束"])
    UseGlobal --> End
```

**图表来源**
- [GcmModule.java:120-145](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L120-L145)

**章节来源**
- [GcmModule.java:120-145](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L120-L145)
- [DedicatedKeySelectionTest.java:35-78](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L35-L78)

### 加解密流程与 IV/AAD 构造
- processPlain：按 tag 选择密钥，组合 systemTitle + frameCounter 构造 IV，必要时构造附加关联数据 AAD，使用 AES-GCM 生成密文，并拼接长度、控制字节、帧计数器等形成最终 APDU。
- decrypt：从密文中提取 frameCounter，执行可选的抗重放检查；使用全局单播密钥和 IV 进行解密。注意此处解密入口固定使用全局密钥，属于接收侧默认路径；发送侧通过 tag 区分密钥来源。

```mermaid
flowchart TD
    S(["processPlain 入口"]) --> SelectKey["encryptionKeyFor(tag)"]
    SelectKey --> BuildIV["构造IV(systemTitle+frameCounter)"]
    BuildIV --> BuildAad{"是否需要AAD?"}
    BuildAad -->|是| MakeAad["构造AAD(controlByte+authKey)"]
    BuildAad -->|否| SkipAad["空AAD"]
    MakeAad --> GCMEnc["AES-GCM 加密"]
    SkipAad --> GCMEnc
    GCMEnc --> FormatApdu["拼接tag/长度/控制字节/帧计数/密文"]
    FormatApdu --> E(["输出密文APDU"])
```

**图表来源**
- [GcmModule.java:44-106](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L44-L106)
- [GcmModule.java:108-118](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L108-L118)

**章节来源**
- [GcmModule.java:44-118](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L44-L118)

### ASN.1 模型与标签映射
- COSEMpdu.Choices 定义了所有 COSEM PDU 的 tag 值，包括：
  - GLO-tagged：200–207
  - DED-tagged：208–215
  - GENERAL_GLO_CIPHERING：219
  - GENERAL_DED_CIPHERING：220
- General_Ded_Ciphering 对应 GENERAL_DED_CIPHERING，包含 system_title 与 ciphered_content。

```mermaid
erDiagram
  COSEMPDU {
    int tag
  }
  GENERAL_DED_CIPHERING {
    bytes code
    bytes system_title
    bytes ciphered_content
  }

  COSEMPDU ||--o{ GENERAL_DED_CIPHERING : "choice 220"
```

**图表来源**
- [COSEMpdu.java:33-85](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L33-L85)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [cosem.asn:25-76](file://asn1/cosem/cosem.asn#L25-L76)

**章节来源**
- [COSEMpdu.java:33-85](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L33-L85)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [cosem.asn:25-76](file://asn1/cosem/cosem.asn#L25-L76)

### 关联与专用密钥协商
- CipheringTest 展示了在 InitiateRequest 中携带专用密钥的方式，体现关联阶段协商专用密钥的用法。
- SecuritySuite 提供 setDedicatedKey 等构建能力，供上层在协商成功后注入专用密钥。
- APdu 在解析 ACSE 层时提取 serverSystemTitle，为后续 GCM IV 构造提供基础。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Acse as "ACSE AARQ/AARE"
    participant App as "应用层"
    participant Suite as "SecuritySuite"

    App->>App: "构建InitiateRequest并携带dedicatedKey"
    App->>Acse: "封装AARQ(userInformation)"
    Acse-->>App: "AARE(respondingAPTitle/systemTitle)"
    App->>Suite: "setDedicatedKey(negotiatedKey)"
    Note over App,Suite: "后续DED-tagged APDU使用专用密钥加密"
```

**图表来源**
- [CipheringTest.java:105-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L105-L172)
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)

**章节来源**
- [CipheringTest.java:105-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L105-L172)
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)

## 依赖关系分析
- GcmModule 依赖 SecuritySuite 获取密钥与安全策略，依赖 Bouncy Castle 实现 AES-GCM。
- APdu 依赖 GcmModule 完成解密，依赖 COSEMpdu 完成 PDU 解析。
- COSEMpdu 与 General_Ded_Ciphering 由 ASN.1 编译生成，受 cosem.asn 驱动。
- DedicatedKeySelectionTest 直接验证 GcmModule.encryptionKeyFor 的行为。
- CipheringTest 提供标准示例与 InitiateRequest 携带专用密钥的端到端场景。

```mermaid
graph LR
    Suite["SecuritySuite"] --> Gcm["GcmModule"]
    Asn["cosem.asn"] --> Gen["COSEMpdu / General_Ded_Ciphering"]
    Gen --> Apdu["APdu"]
    Apdu --> Gcm
    Test1["DedicatedKeySelectionTest"] --> Gcm
    Test2["CipheringTest"] --> Suite
    Test2 --> Gcm
```

**图表来源**
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [GcmModule.java:36-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L36-L181)
- [cosem.asn:25-76](file://asn1/cosem/cosem.asn#L25-L76)
- [COSEMpdu.java:33-85](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L33-L85)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [DedicatedKeySelectionTest.java:1-78](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L1-L78)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

**章节来源**
- [GcmModule.java:36-181](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L36-L181)
- [SecuritySuite.java:1-120](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L120)
- [APdu.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/APdu.java#L1-L200)
- [cosem.asn:25-76](file://asn1/cosem/cosem.asn#L25-L76)
- [COSEMpdu.java:33-85](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/COSEMpdu.java#L33-L85)
- [General_Ded_Ciphering.java:1-96](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/General_Ded_Ciphering.java#L1-L96)
- [DedicatedKeySelectionTest.java:1-78](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L1-L78)
- [CipheringTest.java:1-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L1-L172)

## 性能与安全特性
- 加解密复杂度：AES-GCM 的线性时间复杂度 O(n)，内存开销随输入长度增长；IV 与 AAD 的构造为常数级开销。
- 抗重放保护：GcmModule.decrypt 支持 FrameCounterReplayGuard，可校验帧计数器严格递增，符合 Green Book Ed.10 9.2.7.2.4。
- 密钥隔离：DED-tagged APDU 使用专用密钥，避免与全局单播密钥混用，提升会话间安全性。
- 兼容性：未配置专用密钥时自动回退至全局单播密钥，保证向后兼容。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- 现象：DED-tagged APDU 解密失败或验签失败。
  - 可能原因：误用全局单播密钥而非专用密钥；系统标题或帧计数器不一致；AAD 缺失或不匹配。
  - 建议：确认 SecuritySuite.getDedicatedKey() 非空；检查 systemTitle 是否与对端一致；核对 frameCounter 单调性。
- 现象：GLO-tagged APDU 使用了错误密钥。
  - 可能原因：tag 判断异常；SecuritySuite 中全局密钥为空。
  - 建议：确认 tag ∈ {200..207, 219}；确保 SecuritySuite.getGlobalUnicastEncryptionKey() 已设置。
- 现象：INITIATE_REQUEST 中专用密钥未被对端接受。
  - 可能原因：协商流程未按 Green Book 要求传递；对端不支持服务专用专用加密。
  - 建议：参考 CipheringTest 中 InitiateRequest 携带专用密钥的写法，并结合对端实现确认协商参数。

**章节来源**
- [GcmModule.java:120-145](file://src/main/java/org/openmuc/jdlms/internal/security/GcmModule.java#L120-L145)
- [DedicatedKeySelectionTest.java:35-78](file://src/test/java/org/openmuc/jdlms/internal/security/DedicatedKeySelectionTest.java#L35-L78)
- [CipheringTest.java:105-172](file://src/test/java/org/openmuc/jdlms/CipheringTest.java#L105-L172)

## 结论
该特性通过扩展 SecuritySuite 引入服务专用专用密钥，并在 GcmModule 中依据 APDU tag 精确选择密钥：DED-tagged APDU 优先使用专用密钥，其余情况使用全局单播密钥。ASN.1 模型与 COSEMpdu/General_Ded_Ciphering 提供了协议层面的支持，APdu 承担了解密入口职责，DedicatedKeySelectionTest 与 CipheringTest 覆盖了关键行为与标准示例。整体设计清晰、可扩展，并为后续更复杂的安全策略演进奠定基础。

[本节为总结，不直接分析具体文件]

## 附录
- 相关标签对照：
  - GLO-tagged：200–207
  - DED-tagged：208–215
  - GENERAL_GLO_CIPHERING：219
  - GENERAL_DED_CIPHERING：220
- 密钥优先级：
  - 发送侧：DED-tagged → 专用密钥；其他 → 全局单播密钥。
  - 接收侧：当前解密入口使用全局单播密钥，结合框架其它部分实现完整解密路径。

[本节为补充信息，不直接分析具体文件]