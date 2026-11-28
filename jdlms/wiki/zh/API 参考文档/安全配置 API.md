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

# 安全配置 API

<cite>
**本文引用的文件**   
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
- [SecurityUtils.java](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java)
- [SecuritySuiteImpl.java](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java)
- [SecSuiteAccessor.java](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [ConformanceSettingConverter.java](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java)
- [NewApduGoldenBytesTest.java](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构与安全配置位置](#项目结构与安全配置位置)
3. [核心组件总览](#核心组件总览)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [协商能力位与 Green Book Ed.10 Table 77](#协商能力位与-green-book-ed10-table-77)
7. [依赖关系分析](#依赖关系分析)
8. [性能与安全性考量](#性能与安全性考量)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)
11. [附录：常见配置示例](#附录常见配置示例)

## 简介
本文档面向 jDLMS 的安全配置 API，重点说明如何通过 SecuritySuite 接口选择并配置 DLMS 连接的安全套件。文档涵盖以下主题：
- 加密机制的可选值、密钥长度要求及与策略的约束关系
- 认证机制枚举 AuthenticationMechanism 的模式含义、适用场景与兼容性
- SecurityUtils 工具类的密钥生成、校验和包装功能
- 不同安全套件组合的配置方式与兼容性注意事项
- 典型配置流程与代码路径指引
- 协商阶段使用的 ConformanceSetting 能力位，尤其是 Green Book Ed.10 Table 77 新增能力位对安全与服务能力的协商影响

需要特别说明的是：当前仓库中已实现的加密机制为 NONE 与 AES_GMC_128；认证机制包含 ABSENT、NONE、LOW、HLS2_MD5、HLS3_SHA1、HLS4_SHA256、HLS5_GMAC。因此，用户期望中的 AES_128/AES_192/AES_256 与 LOW_EAS/HIGH_EAS 命名在源码中并不存在，实际实现使用 AES_GMC_128 以及 HLSx_*、LOW 等模式。

## 项目结构与安全配置位置
与安全配置直接相关的源代码位于如下包路径：
- org.openmuc.jdlms：对外暴露的公共 API，包括 SecuritySuite、AuthenticationMechanism、SecurityUtils、ConformanceSetting
- org.openmuc.jdlms.internal：内部访问接口 SecSuiteAccessor、协商能力转换器 ConformanceSettingConverter
- test：SecurityUtilsTest、LnConformanceSettingTest、NewApduGoldenBytesTest 提供密钥包装正确性与能力位编码测试用例

```mermaid
graph TB
    A["org.openmuc.jdlms.SecuritySuite<br/>安全套件定义与构建器"] --> B["org.openmuc.jdlms.AuthenticationMechanism<br/>认证机制枚举"]
    A --> C["org.openmuc.jdlms.SecuritySuite.SecurityPolicy<br/>安全策略枚举"]
    A --> D["org.openmuc.jdlms.SecuritySuite.EncryptionMechanism<br/>加密机制枚举"]
    E["org.openmuc.jdlms.SecuritySuiteImpl<br/>SecuritySuite 实现"] --> F["org.openmuc.jdlms.internal.SecSuiteAccessor<br/>内部密钥更新接口"]
    G["org.openmuc.jdlms.SecurityUtils<br/>密钥管理与方法参数构造"] --> H["org.bouncycastle.crypto.*<br/>BouncyCastle 加解密能力"]
    I["org.openmuc.jdlms.ConformanceSetting<br/>协商能力位（Green Book Ed.10 Table 77）"] --> J["org.openmuc.jdlms.internal.ConformanceSettingConverter<br/>能力位编解码器"]
```

图示来源
- [SecuritySuite.java:1-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

章节来源
- [SecuritySuite.java:1-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

## 核心组件总览
- SecuritySuite：安全套件的核心抽象，封装加密算法、认证机制、安全策略、密钥与密码等配置项，并提供 Builder 构建安全套件实例。
- AuthenticationMechanism：描述客户端与服务端之间的认证模式，包括无认证、简单密码认证、多种哈希型 HLS 认证以及基于 GMAC 的高强度认证。
- SecuritySuite.SecurityPolicy：描述消息是否需要认证或加密的组合策略。
- SecuritySuite.EncryptionMechanism：描述传输层使用的对称加密算法及其密钥长度约束。
- SecurityUtils：提供与远程设备安全设置交互的方法参数构造、AES-CBC 加密、RFC3394 密钥包装/解包装、随机密钥生成等能力。
- SecuritySuiteImpl 与 SecSuiteAccessor：对 SecuritySuite 的内部实现进行扩展，允许运行时更新全局单播加密密钥与认证密钥。
- ConformanceSetting：用于协商通信能力的能力位枚举，对应 Green Book Ed.10 Table 77，包括 GENERAL_PROTECTION、GENERAL_BLOCK_TRANSFER、DELTA_VALUE_ENCODING、DATA_NOTIFICATION、ACCESS 等新增能力位。
- ConformanceSettingConverter：负责将能力位集合转换为 ASN.1 Conformance 对象，以及从 ASN.1 Conformance 对象解析回能力位集合。

章节来源
- [SecuritySuite.java:1-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

## 架构总览
下图展示安全配置在构建期与运行期的主要职责边界，同时体现协商能力位与安全套件的协作关系：

```mermaid
classDiagram
    class SecuritySuite {
        +getGlobalUnicastEncryptionKey()
        +getAuthenticationKey()
        +getPassword()
        +getEncryptionMechanism()
        +getAuthenticationMechanism()
        +getSecurityPolicy()
        +builder()
    }

    class SecuritySuiteBuilder {
        -authenticationMechanism
        -encryptionMechanism
        -globalUnicastEncryptionKey
        -authenticationKey
        -password
        -securityPolicy
        +setSecurityPolicy()
        +setEncryptionMechanism()
        +setAuthenticationMechanism()
        +setGlobalUnicastEncryptionKey()
        +setAuthenticationKey()
        +setPassword()
        +build()
    }

    class SecuritySuiteImpl {
        +updateGlobalUnicastEncryptionKey()
        +updateAuthentciationKey()
    }

    class SecSuiteAccessor {
        <<interface>>
        +updateGlobalUnicastEncryptionKey()
        +updateAuthentciationKey()
    }

    class AuthenticationMechanism {
        <<enum>>
        +ABSENT
        +NONE
        +LOW
        +HLS2_MD5
        +HLS3_SHA1
        +HLS4_SHA256
        +HLS5_GMAC
        +isHlsMechanism()
    }

    class EncryptionMechanism {
        <<enum>>
        +NONE
        +AES_GMC_128
        +checkKeyLength()
        +getInstance()
    }

    class SecurityPolicy {
        <<enum>>
        +NOTHING
        +AUTHENTICATED
        +ENCRYPTED
        +AUTHENTICATED_AND_ENCRYPTED
    }

    class SecurityUtils {
        +keyChangeMethodParamFor()
        +securityActivateMethodParamFor()
        +cipherWithAes128()
        +wrapAesRFC3394Key()
        +unwrapAesRFC3394Key()
        +generateAES128Key()
    }

    class ConformanceSetting {
        <<enum>>
        +GENERAL_PROTECTION
        +GENERAL_BLOCK_TRANSFER
        +DELTA_VALUE_ENCODING
        +DATA_NOTIFICATION
        +ACCESS
        +MULTIPLE_REFERENCES
        +INFORMATION_REPORT
        +PARAMETERIZED_ACCESS
        +GET
        +SET
        +SELECTIVE_ACCESS
        +EVENT_NOTIFICATION
        +ACTION
        +getIndex()
    }

    class ConformanceSettingConverter {
        +conformanceSettingFor()
        +conformanceFor()
    }

    SecuritySuite --> SecurityPolicy : "使用"
    SecuritySuite --> AuthenticationMechanism : "使用"
    SecuritySuite --> EncryptionMechanism : "使用"
    SecuritySuiteBuilder --> SecuritySuite : "构建"
    SecuritySuiteImpl --|> SecuritySuite : "继承"
    SecuritySuiteImpl ..|> SecSuiteAccessor : "实现"
    SecurityUtils --> SecurityPolicy : "写入策略"
    ConformanceSettingConverter --> ConformanceSetting : "编解码"
```

图示来源
- [SecuritySuite.java:1-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

## 详细组件分析

### SecuritySuite 与构建器
SecuritySuite 是安全配置的聚合体，包含：
- 全局单播加密密钥
- 认证密钥
- 密码（仅在 LOW 认证级别下使用）
- 加密机制
- 认证机制
- 安全策略

其内部通过 SecuritySuiteBuilder 提供链式配置：
- setSecurityPolicy：显式指定安全策略；若未指定，则根据认证机制与加密机制自动推导
- setEncryptionMechanism：设置加密算法；当前支持 NONE 与 AES_GMC_128
- setAuthenticationMechanism：设置认证机制；支持 ABSENT、NONE、LOW、HLS2_MD5、HLS3_SHA1、HLS4_SHA256、HLS5_GMAC
- setGlobalUnicastEncryptionKey：设置全局单播加密密钥；当启用加密时必填
- setAuthenticationKey：设置认证密钥；某些 HLS 模式（如 HLS5_GMAC）要求该密钥与加密密钥长度一致
- setPassword：设置密码；当使用 LOW 认证级别时必须设置

构建器在 build() 阶段执行关键校验：
- 安全策略校验：如果策略要求加密，则必须设置非 NONE 的加密机制；如果策略要求认证，则必须使用 HLS 类认证机制
- 字段校验：检查密钥长度、认证模式对应的必需字段（例如 LOW 必须提供密码，HLS5_GMAC 要求认证密钥与加密密钥均存在且长度相同）

此外，SecuritySuite 提供 newSecuritySuiteFrom 以复制现有安全套件。

章节来源
- [SecuritySuite.java:1-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L436)

#### 安全策略推导流程
```mermaid
flowchart TD
    Start(["开始构建"]) --> CheckPolicy{"是否显式设置安全策略？"}
    CheckPolicy -->|是| UsePolicy["使用显式策略"]
    CheckPolicy -->|否| IsHls{"认证机制是否为 HLS 类型？"}
    IsHls -->|是| HasEnc{"是否启用加密？"}
    HasEnc -->|是| SetAuthEnc["策略=已认证且已加密"]
    HasEnc -->|否| SetAuthOnly["策略=仅认证"]
    IsHls -->|否| HasEnc2{"是否启用加密？"}
    HasEnc2 -->|是| SetEncOnly["策略=仅加密"]
    HasEnc2 -->|否| SetNothing["策略=无"]
    UsePolicy --> Validate["字段校验"]
    SetAuthEnc --> Validate
    SetAuthOnly --> Validate
    SetEncOnly --> Validate
    SetNothing --> Validate
    Validate --> Build(["创建 SecuritySuiteImpl"])
```

图示来源
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)

### AuthenticationMechanism 枚举详解
- ABSENT：在关联请求中不携带认证机制；适用于完全无认证的链路协商
- NONE：明确不使用认证；适合测试或非敏感环境
- LOW：基于共享密码的简单认证；要求提供 password 字段
- HLS2_MD5：基于 MD5 的双向预共享密钥认证
- HLS3_SHA1：基于 SHA-1 的双向预共享密钥认证
- HLS4_SHA256：基于 SHA-256 的双向预共享密钥认证
- HLS5_GMAC：基于 GMAC 的高强度认证；要求同时提供认证密钥与加密密钥，且二者长度一致

isHlsMechanism() 方法将 HLS5_GMAC 视为 HLS 类型，其余 NONE、LOW 为非 HLS 类型。该判断用于自动推导安全策略与策略校验。

章节来源
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)

### SecuritySuite.EncryptionMechanism 与密钥长度约束
当前支持的加密机制：
- NONE：不加密
- AES_GMC_128：使用 AES 算法，密钥长度为 128 位（16 字节）

checkKeyLength() 会执行以下校验：
- 当启用加密时，加密密钥不能为空
- 如果提供了认证密钥，其长度必须与加密密钥长度一致
- 加密密钥长度必须严格匹配对应算法的要求（例如 AES_GMC_128 要求 128 位）

注意：仓库中没有实现 AES_192 或 AES_256 的加密机制；如需更高强度，应结合服务端能力评估并通过其他安全通道管理密钥。

章节来源
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)

### SecuritySuite.SecurityPolicy 策略语义
- NOTHING：既不认证也不加密
- AUTHENTICATED：对所有消息进行认证
- ENCRYPTED：对所有消息进行加密
- AUTHENTICATED_AND_ENCRYPTED：既认证又加密

辅助方法：
- isAuthenticated()：策略是否要求认证
- isEncrypted()：策略是否要求加密

这些方法与 EncryptionMechanism 和 AuthenticationMechanism 配合，确保构建出的安全套件符合预期。

章节来源
- [SecuritySuite.java:350-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L350-L436)

### SecurityUtils 工具类
SecurityUtils 提供以下能力：
- keyChangeMethodParamFor(masterKey, newKey, keyId)：构造 DLMS 全局密钥变更方法的参数，使用 RFC3394 对目标密钥进行包装后提交
- securityActivateMethodParamFor(securityPolicy)：构造激活安全策略的方法参数
- cipherWithAes128(masterKey, bytesToCipher)：使用 AES/CBC/NoPadding 进行对称加密
- wrapAesRFC3394Key(kek, key)：使用 KEK 包装密钥
- unwrapAesRFC3394Key(kek, wrappedKey)：解包装密钥
- generateAES128Key()：生成 128 位随机密钥

KeyId 枚举定义了可操作的密钥类型：
- GLOBAL_UNICAST_ENCRYPTION_KEY：全局单播加密密钥
- GLOBAL_BROADCAST_ENCRYPTION_KEY：全局广播加密密钥
- AUTHENTICATION_KEY：认证密钥

SecurityUtils 依赖 BouncyCastle 的 AESEngine 与 RFC3394WrapEngine 完成密钥包装/解包装。

章节来源
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)

#### 密钥包装与解包装流程
```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant Utils as "SecurityUtils"
    participant BC as "BouncyCastle"
    App->>Utils: wrapAesRFC3394Key(kek, key)
    Utils->>BC: RFC3394WrapEngine.init(true, kek)
    BC-->>Utils: 包装后的密钥
    Utils-->>App: 返回包装结果

    App->>Utils: unwrapAesRFC3394Key(kek, wrappedKey)
    Utils->>BC: RFC3394WrapEngine.init(false, kek)
    BC-->>Utils: 原始密钥
    Utils-->>App: 返回解包装结果
```

图示来源
- [SecurityUtils.java:100-180](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L100-L180)

### SecuritySuiteImpl 与运行时密钥更新
SecuritySuiteImpl 继承 SecuritySuite 并实现内部接口 SecSuiteAccessor，提供：
- updateGlobalUnicastEncryptionKey(newKey)：更新全局单播加密密钥
- updateAuthentciationKey(newKey)：更新认证密钥

这两个方法通常由框架在会话建立或密钥轮换过程中调用，以便在不重建整个连接的情况下替换敏感材料。

章节来源
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)

## 协商能力位与 Green Book Ed.10 Table 77

**更新** 本节新增 Green Book Ed.10 Table 77 相关能力位的说明，包括新增能力位与 MULTIPLE_REFERENCES 位编号修正的影响。

ConformanceSetting 枚举定义了 DLMS 协商阶段使用的能力位，对应 Green Book Ed.10 Table 77。本次更新新增了五个能力位：

- **GENERAL_PROTECTION**（第 1 位）：支持通用保护（general-glo/ded/general-ciphering 和 general-signing）
- **GENERAL_BLOCK_TRANSFER**（第 2 位）：支持通用块传输
- **DELTA_VALUE_ENCODING**（第 7 位）：支持增量值编码
- **DATA_NOTIFICATION**（第 16 位）：支持数据通知
- **ACCESS**（第 17 位）：支持访问服务

同时修正了 **MULTIPLE_REFERENCES** 的位编号至第 15 位（原位置有误）。

这些能力位在客户端和服务端的关联协商阶段发挥重要作用：
- 客户端在发起关联请求时，通过 ConformanceSettingConverter.conformanceFor() 将所需能力位编码为 ASN.1 Conformance 对象
- 服务端收到协商请求后，通过 ConformanceSettingConverter.conformanceSettingFor() 解析对方的能力位集合
- 双方根据协商结果决定后续通信协议的支持范围，例如是否启用 GENERAL_PROTECTION 进行通用加密/签名，是否启用 DATA_NOTIFICATION 推送数据变更等

```mermaid
flowchart TD
    Client["客户端"] --> Encode["ConformanceSettingConverter.conformanceFor()"]
    Encode --> ASN1["ASN.1 Conformance 对象"]
    ASN1 --> Network["网络传输"]
    Network --> Server["服务端"]
    Server --> Decode["ConformanceSettingConverter.conformanceSettingFor()"]
    Decode --> Capabilities["能力位集合"]
    
    subgraph "Green Book Ed.10 Table 77 能力位"
        GP["GENERAL_PROTECTION"]
        GB["GENERAL_BLOCK_TRANSFER"]
        DV["DELTA_VALUE_ENCODING"]
        DN["DATA_NOTIFICATION"]
        AC["ACCESS"]
        MR["MULTIPLE_REFERENCES (bit 15)"]
    end
    
    Capabilities --> GP
    Capabilities --> GB
    Capabilities --> DV
    Capabilities --> DN
    Capabilities --> AC
    Capabilities --> MR
```

图示来源
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

### 能力位编码规则
ConformanceSettingConverter 使用 3 字节（24 位）的 bit string 表示能力位：
- 第 1 字节包含高 8 位能力位
- 第 2 字节包含中间 8 位能力位  
- 第 3 字节包含低 8 位能力位

编码公式：`bits |= 1 << (NUM_BITS - (1 + conformanceSetting.getIndex()))`

解析公式：`if (bitsIsSet(bits, conformanceSetting))`，其中 `bitsIsSet` 通过位掩码检查对应位是否置位。

### 新增能力位的技术意义

**GENERAL_PROTECTION**：启用后支持通用保护机制，包括 general-glo（全局）、ded（专用）加密和 general-signing（通用签名），为安全配置 API 提供更强的消息完整性保护。

**GENERAL_BLOCK_TRANSFER**：启用后支持通用块传输服务，可处理大型数据对象的分块传输，提高大数据量操作的性能。

**DELTA_VALUE_ENCODING**：启用后支持增量值编码，可减少属性值的传输开销，特别适用于频繁更新的监控数据。

**DATA_NOTIFICATION**：启用后支持数据通知服务，服务器可主动向客户端推送数据变更事件，减少轮询开销。

**ACCESS**：启用后支持访问服务，提供更细粒度的数据访问控制能力。

### 能力位与安全的协同关系
- 启用 GENERAL_PROTECTION 通常与安全套件中的 ENCRYPTED 或 AUTHENTICATED_AND_ENCRYPTED 策略配合使用
- DATA_NOTIFICATION 在高安全等级环境中可能需要额外的认证机制（如 HLS5_GMAC）来保证通知的安全性
- GENERAL_BLOCK_TRANSFER 在处理大量加密数据时需要考虑密钥管理和传输效率

章节来源
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)
- [NewApduGoldenBytesTest.java:198-206](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L198-L206)

## 依赖关系分析
- SecuritySuite 强依赖 AuthenticationMechanism、EncryptionMechanism、SecurityPolicy 三个枚举，以表达配置语义与约束
- SecuritySuiteBuilder 负责组合这些枚举与密钥数据，并在 build() 时进行一致性校验
- SecurityUtils 依赖 BouncyCastle 提供的底层加密原语，但不直接修改 SecuritySuite 状态
- SecuritySuiteImpl 通过 SecSuiteAccessor 暴露内部密钥更新能力，供框架内部逻辑调用
- ConformanceSetting 与 ConformanceSettingConverter 协作实现 Green Book Ed.10 Table 77 能力位的编解码

```mermaid
graph LR
    SM["SecuritySuite"] --> AM["AuthenticationMechanism"]
    SM --> EM["EncryptionMechanism"]
    SM --> SP["SecurityPolicy"]
    SSB["SecuritySuiteBuilder"] --> SM
    SSI["SecuritySuiteImpl"] -->|实现| ISA["SecSuiteAccessor"]
    SU["SecurityUtils"] --> SP
    SU --> BC["BouncyCastle"]
    CSC["ConformanceSettingConverter"] --> CS["ConformanceSetting"]
```

图示来源
- [SecuritySuite.java:1-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [SecuritySuiteImpl.java:1-44](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L44)
- [SecSuiteAccessor.java:1-26](file://src/main/java/org/openmuc/jdlms/internal/SecSuiteAccessor.java#L1-L26)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)

## 性能与安全性考量
- 密钥长度与算法匹配：使用 AES_GMC_128 时必须提供 128 位密钥；认证密钥与加密密钥长度需保持一致，以避免构建失败
- 策略与机制一致性：当策略要求认证时，必须使用 HLS 类认证机制；当策略要求加密时，必须启用非 NONE 的加密机制
- 能力位协商优化：合理配置 ConformanceSetting 能力位，避免启用不必要的服务以提升性能
- 密钥生命周期：建议通过 SecurityUtils.keyChangeMethodParamFor 动态更新远程设备的密钥，并使用 wrapAesRFC3394Key 对密钥进行安全传输
- 随机数质量：generateAES128Key 使用 SecureRandom，保证密钥熵值；避免使用固定或弱密钥
- 算法演进：当前仓库未实现 AES_192/AES_256；如需更强算法，请结合设备能力与合规要求评估迁移方案
- Green Book Ed.10 兼容性：启用新能力位时需确保远端设备也支持相应特性，否则可能导致协商失败或服务不可用

[本节为通用指导，不直接分析具体代码文件]

## 故障排查指南
常见问题与定位思路：
- 构建抛出非法参数异常：检查是否满足策略与机制的配对要求，例如策略为 ENCRYPTED 但未设置加密算法，或策略为 AUTHENTICATED 但未使用 HLS 认证机制
- LOW 认证失败：确认已设置密码字段
- HLS5_GMAC 认证失败：确认认证密钥与加密密钥均已设置且长度一致
- 密钥包装失败：检查 KEK 是否正确传入；参考 SecurityUtilsTest 的对称性用例验证包装/解包装流程
- 协商能力位不匹配：检查 ConformanceSetting 能力位配置是否与远端设备兼容，特别是新增的 GENERAL_PROTECTION、DATA_NOTIFICATION、ACCESS 等能力位
- MULTIPLE_REFERENCES 位错误：确认使用的是修正后的第 15 位，而非旧的位置

相关实现与测试参考：
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [NewApduGoldenBytesTest.java:198-206](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L198-L206)

章节来源
- [SecuritySuite.java:201-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L436)
- [NewApduGoldenBytesTest.java:198-206](file://src/test/java/org/openmuc/jdlms/internal/NewApduGoldenBytesTest.java#L198-L206)

## 结论
jDLMS 的安全配置 API 围绕 SecuritySuite 展开，通过明确的枚举与构建器约束，确保加密机制、认证机制与安全策略之间的一致性。当前实现提供：
- 加密机制：NONE、AES_GMC_128
- 认证机制：ABSENT、NONE、LOW、HLS2_MD5、HLS3_SHA1、HLS4_SHA256、HLS5_GMAC
- 安全策略：NOTHING、AUTHENTICATED、ENCRYPTED、AUTHENTICATED_AND_ENCRYPTED
- 密钥管理工具：RFC3394 密钥包装/解包装、AES-CBC 加密、随机密钥生成
- 协商能力位：Green Book Ed.10 Table 77 完整支持，包括新增的 GENERAL_PROTECTION、GENERAL_BLOCK_TRANSFER、DELTA_VALUE_ENCODING、DATA_NOTIFICATION、ACCESS 能力位

在实际部署中，应根据远端设备能力选择合适的组合，通过 SecurityUtils 动态更新密钥，并合理配置 ConformanceSetting 能力位以提升性能和兼容性。新增的 Green Book Ed.10 能力位为现代 DLMS 通信提供了更丰富的功能选项，特别是在通用保护、数据通知和访问控制方面。

[本节为总结性内容，不直接分析具体代码文件]

## 附录：常见配置示例
以下示例以"配置步骤"的形式给出，避免直接粘贴代码内容。读者可据此在项目中编写对应 Java 代码。

- 无认证、无加密连接
  - 使用 SecuritySuite.builder()
  - 设置认证机制为 NONE
  - 设置加密机制为 NONE
  - 构建 SecuritySuite
  - 适用场景：本地调试、非敏感链路

- 简单密码认证（LOW）
  - 使用 SecuritySuite.builder()
  - 设置认证机制为 LOW
  - 设置密码字段
  - 可选择是否启用加密（若启用，需提供 128 位加密密钥）
  - 构建 SecuritySuite
  - 适用场景：基础身份校验，设备侧仅支持 LOW 认证

- 高级 HLS 认证（推荐 HLS4_SHA256 或 HLS5_GMAC）
  - 使用 SecuritySuite.builder()
  - 设置认证机制为 HLS4_SHA256 或 HLS5_GMAC
  - 如需 HLS5_GMAC，同时设置认证密钥与加密密钥，并确保两者长度一致
  - 如需启用加密，设置加密机制为 AES_GMC_128
  - 构建 SecuritySuite
  - 适用场景：生产环境、高安全等级设备

- 使用 SecurityUtils 动态更新密钥
  - 准备主密钥 KEK
  - 调用 keyChangeMethodParamFor(KEK, 新密钥, KeyId) 获取方法参数
  - 将该参数发送给远程设备的 SecuritySetupMethod.GLOBALE_KEY_TRANSFER
  - 对于密钥包装/解包装，使用 wrapAesRFC3394Key 与 unwrapAesRFC3394Key
  - 适用场景：密钥轮换、远程安全配置

- 使用 SecurityUtils 生成 128 位密钥
  - 调用 generateAES128Key()
  - 将生成的密钥作为加密密钥或认证密钥输入到 SecuritySuite.Builder
  - 适用场景：临时测试、动态密钥分配

- 配置 Green Book Ed.10 协商能力位
  - 使用 ConformanceSettingConverter.conformanceFor() 创建包含所需能力位的 Conformance 对象
  - 包含 GENERAL_PROTECTION、GENERAL_BLOCK_TRANSFER、DELTA_VALUE_ENCODING、DATA_NOTIFICATION、ACCESS 等新增能力位
  - 在关联协商阶段将这些能力位发送给对端设备
  - 适用场景：现代 DLMS 设备通信，充分利用新特性

上述示例的实现细节与校验规则请参考：
- [SecuritySuite.java:1-436](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L436)
- [AuthenticationMechanism.java:1-118](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L118)
- [SecurityUtils.java:1-202](file://src/main/java/org/openmuc/jdlms/SecurityUtils.java#L1-L202)
- [ConformanceSetting.java:1-100](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L100)
- [ConformanceSettingConverter.java:1-83](file://src/main/java/org/openmuc/jdlms/internal/ConformanceSettingConverter.java#L1-L83)