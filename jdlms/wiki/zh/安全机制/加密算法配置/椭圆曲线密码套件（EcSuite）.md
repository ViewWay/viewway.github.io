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

# 椭圆曲线密码套件（EcSuite）

<cite>
**本文引用的文件**   
- [EcSuite.java](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java)
- [EcSuiteTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/EcSuiteTest.java)
- [HlsProcessorEcdsa.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java)
- [HlsSecretProcessor.java](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java)
- [SecuritySuite.java](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java)
- [SecuritySuiteImpl.java](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java)
- [AuthenticationMechanism.java](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与安全性考量](#性能与安全性考量)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本文件聚焦于新增的 `EcSuite`，它是 jDLMS 安全能力中面向椭圆曲线算法的底层原语层。其职责是为 DLMS Green Book Ed.10 中的安全套件 1 与套件 2、机制 7（ECDSA 高身份认证）以及基于 X25519/XDH 的密钥协商提供统一实现。它封装了 JDK JCE 的 EC/ECDH/X25519/ECDSA 调用，向上暴露简洁的密钥生成、共享密钥派生、签名、验签和公钥恢复接口；同时为高层 HLS 认证处理器、Security Setup key_agreement 等上层逻辑提供支撑。

## 项目结构定位
`EcSuite` 位于内部安全包 `org.openmuc.jdlms.internal.security`，属于底层密码学工具类。它与以下模块形成协作关系：
- 高层认证流程：`HlsProcessorEcdsa` 通过 `EcSuite.sign` / `EcSuite.verify` 完成机制 7 的双向签名认证。
- 安全套件配置：`SecuritySuite` / `SecuritySuiteImpl` 持有 EC 私钥和对端公钥，并在构建时校验机制 7 所需的密钥材料。
- 认证机制枚举：`AuthenticationMechanism.HLS7_ECDSA` 表示机制 7，是启用 ECDSA 认证的配置入口。

```mermaid
graph TB
    EcSuite["EcSuite<br/>椭圆曲线原语"] --> HlsProcessorEcdsa["HlsProcessorEcdsa<br/>机制 7 认证处理器"]
    SecuritySuite["SecuritySuite<br/>安全套件配置"] --> HlsProcessorEcdsa
    AuthenticationMechanism["AuthenticationMechanism<br/>HLS7_ECDSA"] --> SecuritySuite
    SecuritySuiteImpl["SecuritySuiteImpl<br/>安全套件实现"] --> SecuritySuite
```

**图表来源**
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [SecuritySuite.java:201-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L578)
- [SecuritySuiteImpl.java:1-69](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L69)
- [AuthenticationMechanism.java:1-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L130)

**章节来源**
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [SecuritySuite.java:201-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L578)
- [SecuritySuiteImpl.java:1-69](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L69)
- [AuthenticationMechanism.java:1-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L130)

## 核心组件
`EcSuite` 是一个不可实例化的工具类，提供以下关键能力：
- 标准椭圆曲线名称常量：P-256、P-384、X25519。
- 密钥对生成：
  - `newKeyPair(curveName)`：基于 `EC` KeyPairGenerator 和 `ECGenParameterSpec` 生成 P-256/P-384 密钥对。
  - `newX25519KeyPair()`：基于 `XDH` KeyPairGenerator 和 `NamedParameterSpec.X25519` 生成 X25519 密钥对。
- 密钥协商：
  - `ecdh(privateKey, peerPublicKey)`：ECDH 共享密钥。
  - `x25519(privateKey, peerPublicKey)`：X25519 共享密钥。
- 签名与验签：
  - `sign(privateKey, data)`：根据密钥曲线自动选择 SHA-256withECDSA 或 SHA-384withECDSA。
  - `verify(publicKey, signatureBytes, data)`：对应验签。
- 公钥恢复：
  - `publicKeyFrom(x509Encoded)`：从 X.509 编码恢复 EC 公钥，用于导入对端在密钥协商请求中携带的公钥。

所有异常均包装为 `IOException`，以便与上层 I/O 及协议处理保持一致的错误语义。

**章节来源**
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)

## 架构总览
`EcSuite` 处于密码原语层，被上层认证与安全配置复用。下图展示从高层认证到具体椭圆曲线运算的调用链。

```mermaid
sequenceDiagram
    participant App as "应用/连接层"
    participant Suite as "SecuritySuite"
    participant Processor as "HlsProcessorEcdsa"
    participant Primitive as "EcSuite"
    participant Jce as "JDK JCE"

    App->>Suite: "配置 HLS7_ECDSA 与 EC 密钥"
    App->>Processor: "发起/响应认证握手"
    Processor->>Primitive: "sign(ownPrivateKey, passMessage)"
    Primitive->>Jce: "Signature.getInstance(SHA*withECDSA)"
    Jce-->>Primitive: "返回签名字节"
    Processor-->>App: "返回机制 7 Pass"

    App->>Processor: "验证对端 Pass"
    Processor->>Primitive: "verify(peerPublicKey, receivedPass, message)"
    Primitive->>Jce: "Signature.verify()"
    Jce-->>Primitive: "布尔结果"
    Primitive-->>Processor: "true/false"
    Processor-->>App: "认证成功/失败"
```

**图表来源**
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)

## 详细组件分析

### EcSuite：椭圆曲线原语
`EcSuite` 将 JCE 的具体实现细节隐藏起来，对外只暴露与 DLMS 安全套件相关的操作。

#### 公开 API 与行为
| 方法 | 输入 | 输出 | 说明 |
|---|---|---|---|
| `newKeyPair(curveName)` | 曲线名 `CURVE_P256` 或 `CURVE_P384` | `KeyPair` | 使用 `EC` 生成器创建 EC 密钥对。 |
| `ecdh(privateKey, peerPublicKey)` | 私钥、对端公钥 | `byte[]` | ECDH 共享密钥，长度由曲线决定。 |
| `newX25519KeyPair()` | 无 | `KeyPair` | 使用 `XDH` 生成 X25519 密钥对。 |
| `x25519(privateKey, peerPublicKey)` | 私钥、对端公钥 | `byte[]` | X25519 共享密钥，固定 32 字节。 |
| `sign(privateKey, data)` | 私钥、待签名数据 | `byte[]` | ECDSA 签名；P-256 用 SHA-256，P-384 用 SHA-384。 |
| `verify(publicKey, signatureBytes, data)` | 公钥、签名、数据 | `boolean` | ECDSA 验签。 |
| `publicKeyFrom(x509Encoded)` | X.509 编码字节 | `PublicKey` | 恢复 EC 公钥。 |

#### 算法选择逻辑
`signatureAlgorithmFor` 根据密钥类型与曲线字段大小选择签名算法：
- 若为 EC 密钥且字段位宽大于 320，则使用 `SHA384withECDSA`（对应 P-384）。
- 否则使用 `SHA256withECDSA`（对应 P-256）。
- 非 EC 算法会抛出 `IOException`。

```mermaid
flowchart TD
    Start(["签名算法选择"]) --> CheckType["检查密钥算法是否包含 EC"]
    CheckType -->|否| ThrowUnsupported["抛出不支持算法异常"]
    CheckType -->|是| CheckCurve["读取 EC 曲线字段位宽"]
    CheckCurve --> Decision{"位宽 > 320 ?"}
    Decision -->|是| UseSha384["返回 SHA384withECDSA"]
    Decision -->|否| UseSha256["返回 SHA256withECDSA"]
    UseSha384 --> End(["结束"])
    UseSha256 --> End
    ThrowUnsupported --> End
```

**图表来源**
- [EcSuite.java:150-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L150-L194)

#### 复杂度与边界条件
- 时间复杂度：签名、验签、ECDH、X25519 均为常数级椭圆曲线运算；实际性能取决于平台 JCE Provider。
- 空间复杂度：输出长度为常量或随曲线尺寸增长（P-256 共享密钥约 32 字节，P-384 约 48 字节，X25519 固定 32 字节）。
- 边界条件：
  - 不提供支持的曲线或 Provider 时会抛出 `IOException`。
  - 密钥不匹配、算法不支持或编码格式错误也会抛出 `IOException`。
  - `publicKeyFrom` 仅支持 EC 公钥的 X.509 编码恢复。

**章节来源**
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)

### HlsProcessorEcdsa：机制 7 的高身份认证处理器
该处理器实现 `HlsSecretProcessor`，负责 DLMS Green Book Ed.10 Table 42 机制 7 的 Pass 生成与验证。

- 构造函数接收本端私钥与对端公钥。
- `process(challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter)` 返回 ECDSA 签名。
- `verify(receivedPass, challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter)` 使用对端公钥验证 Pass。
- Pass 消息拼接顺序为：签署者系统标题 + 验证者系统标题 + 验证者挑战 + 签署者挑战。
- 对于缺少系统标题和挑战的旧式单参数 `process`，处理器直接抛出 `UnsupportedOperationException`，强制使用机制 7 所需的双侧信息。

```mermaid
classDiagram
    class HlsSecretProcessor {
        <<interface>>
        +process(challenge, securitySuite, systemTitle, frameCounter) byte[]
        +process(challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) byte[]
        +verify(receivedPass, challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) boolean
    }

    class HlsProcessorEcdsa {
        -PrivateKey ownPrivateKey
        -PublicKey peerPublicKey
        +process(challenge, securitySuite, systemTitle, frameCounter) byte[]
        +process(challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) byte[]
        +verify(receivedPass, challenge, securitySuite, ownSystemTitle, peerSystemTitle, ownChallenge, frameCounter) boolean
    }

    HlsProcessorEcdsa ..|> HlsSecretProcessor : "实现"
```

**图表来源**
- [HlsSecretProcessor.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L120)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)

**章节来源**
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [HlsSecretProcessor.java:1-120](file://src/main/java/org/openmuc/jdlms/internal/security/HlsSecretProcessor.java#L1-L120)

### SecuritySuite 与 SecuritySuiteImpl：安全套件配置与 EC 密钥承载
`SecuritySuite` 是安全套件的抽象配置对象，`SecuritySuiteImpl` 是其内部实现并实现访问器接口。

- 字段层面增加：
  - `ecPrivateKey`：本端 EC 私钥，用于机制 7 签名。
  - `ecPeerPublicKey`：对端 EC 公钥，用于机制 7 验签。
  - `generalProtection`：是否启用 general-glo/general-ded 包裹保护。
- 构造器与 Builder 提供：
  - `setEcPrivateKey` / `setEcPeerPublicKey`。
  - `setGeneralProtection`。
  - `build()` 最终调用 `updateEcKeys` 与 `updateGeneralProtection` 写入实现对象。
- `SecuritySuiteImpl.updateEcKeys` 允许在构建后更新 EC 密钥，便于 Security Setup 协商完成后回填对端公钥。
- Builder 的 `validateFields` 对 `HLS7_ECDSA` 要求必须同时提供本端私钥与对端公钥，否则抛出非法参数异常。

```mermaid
classDiagram
    class SecuritySuite {
        +byte[] globalUnicastEncryptionKey
        +byte[] authenticationKey
        +byte[] password
        +byte[] dedicatedKey
        +PrivateKey ecPrivateKey
        +PublicKey ecPeerPublicKey
        +boolean generalProtection
        +getEcPrivateKey() PrivateKey
        +getEcPeerPublicKey() PublicKey
        +isGeneralProtection() boolean
        +builder() SecuritySuiteBuilder
    }

    class SecuritySuiteImpl {
        +updateGlobalUnicastEncryptionKey(newKey) void
        +updateAuthentciationKey(newKey) void
        +updateEcKeys(privateKey, peerPublicKey) void
        +updateGeneralProtection(generalProtection) void
    }

    class SecuritySuiteBuilder {
        +setEcPrivateKey(key) SecuritySuiteBuilder
        +setEcPeerPublicKey(key) SecuritySuiteBuilder
        +setGeneralProtection(flag) SecuritySuiteBuilder
        +build() SecuritySuite
    }

    SecuritySuiteImpl --|> SecuritySuite
    SecuritySuiteBuilder --> SecuritySuite : "构建"
```

**图表来源**
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [SecuritySuiteImpl.java:1-69](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L69)

**章节来源**
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [SecuritySuiteImpl.java:1-69](file://src/main/java/org/openmuc/jdlms/SecuritySuiteImpl.java#L1-L69)

### AuthenticationMechanism：机制 7 的枚举入口
`AuthenticationMechanism.HLS7_ECDSA` 表示机制 7，用于标识使用 ECDSA 进行双向认证。其 `isHlsMechanism()` 将机制 7 归入 HLS 认证类别，从而让 SecuritySuite Builder 在默认策略推导时按 HLS 规则选择认证策略。

**章节来源**
- [AuthenticationMechanism.java:1-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L130)

## 依赖关系分析
`EcSuite` 的直接依赖集中在 JDK JCE 与 Java SE 基础库，不引入外部加密库；它被上层安全组件通过方法调用耦合，而非通过反射或工厂间接耦合。

```mermaid
graph LR
    EcSuite["EcSuite"] --> Jce["JDK JCE<br/>KeyPairGenerator/KeyAgreement/Signature"]
    HlsProcessorEcdsa["HlsProcessorEcdsa"] --> EcSuite
    SecuritySuite["SecuritySuite"] --> HlsProcessorEcdsa
    AuthenticationMechanism["AuthenticationMechanism"] --> SecuritySuite
```

**图表来源**
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [AuthenticationMechanism.java:1-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L130)

**章节来源**
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [SecuritySuite.java:1-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L1-L578)
- [AuthenticationMechanism.java:1-130](file://src/main/java/org/openmuc/jdlms/AuthenticationMechanism.java#L1-L130)

## 性能与安全性考量
- 性能
  - P-256 与 P-384 的 ECDSA 签名与验签开销较低，适合 DLMS 握手场景。
  - X25519 的 Diffie-Hellman 共享密钥计算通常比传统 ECDH 更快且更抗侧信道。
  - 所有运算委托给 JDK Provider，实际性能受运行时 Provider 影响。
- 安全性
  - 密钥材料通过 `SecuritySuite` 管理，避免在高层对象间泄露原始私钥。
  - `EcSuite` 统一包装 JCE 异常为 `IOException`，使调用方无需处理 JCE 细粒度异常。
  - 机制 7 的 Pass 是随机化签名，无法像对称 HMAC 那样直接重算比对，必须由验签方使用对端公钥验证。
  - 曲线选择由密钥本身决定，避免调用方误配哈希算法。
- 建议
  - 优先使用 P-256 作为默认曲线；如需更高强度使用 P-384。
  - 在需要兼容 RFC 7748 测试向量或现代曲线时选用 X25519。
  - 确保对端公钥来自可信来源，例如通过证书链或已信任的 Security Setup 交换过程。

[本节为通用指导，不直接分析具体代码文件]

## 故障排查指南
常见问题与定位方式：

| 现象 | 可能原因 | 排查步骤 |
|---|---|---|
| 初始化 EC 密钥对失败 | 未提供支持的曲线或 JCE Provider 不支持 | 检查传入曲线是否为 `CURVE_P256` 或 `CURVE_P384`；确认运行环境提供 EC 算法。 |
| ECDH 或 X25519 共享密钥失败 | 私钥与公钥不匹配、Provider 不支持相应算法 | 确认双方使用相同曲线；检查 `ecdh` 与 `x25519` 的参数顺序。 |
| ECDSA 验签失败 | 消息拼接不一致、公钥不匹配、数据被篡改 | 检查 `HlsProcessorEcdsa.passMessage` 的顺序；确认对端公钥是否正确设置。 |
| 构建 SecuritySuite 时报非法参数异常 | 机制 7 缺少 EC 私钥或对端公钥 | 检查 `setEcPrivateKey` 与 `setEcPeerPublicKey` 是否同时设置。 |
| 公钥恢复失败 | 传入的不是 EC 公钥的 X.509 编码 | 使用 `PublicKey.getEncoded()` 获取编码后再传给 `publicKeyFrom`。 |

**章节来源**
- [EcSuite.java:1-194](file://src/main/java/org/openmuc/jdlms/internal/security/EcSuite.java#L1-L194)
- [HlsProcessorEcdsa.java:1-93](file://src/main/java/org/openmuc/jdlms/internal/security/HlsProcessorEcdsa.java#L1-L93)
- [SecuritySuite.java:201-578](file://src/main/java/org/openmuc/jdlms/SecuritySuite.java#L201-L578)

## 结论
`EcSuite` 是 jDLMS 中实现椭圆曲线密码原语的核心工具类，为安全套件 1、安全套件 2 与机制 7 提供统一的 P-256/P-384 ECDSA、ECDH 以及 X25519/XDH 密钥协商与签名验签能力。它与 `HlsProcessorEcdsa`、`SecuritySuite`、`SecuritySuiteImpl` 以及 `AuthenticationMechanism` 紧密协作，构成机制 7 与 Security Setup key_agreement 的底层支撑。通过集中管理 JCE 调用、统一异常语义和按曲线自动选择哈希算法，`EcSuite` 降低了上层协议实现的复杂度，并为后续扩展更多椭圆曲线算法提供了清晰入口。

[本节为总结性内容，不直接分析具体代码文件]