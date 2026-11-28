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

# 安全配置接口类（Security Setup, class_id=64 v1）

<cite>
**本文引用的文件**   
- [InterfaceClass.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java)
- [SecuritySetupAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java)
- [SecuritySetupMethod.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java)
- [SecuritySetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java)
- [WellKnownInstanceIds.java](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java)
- [SecuritySetupTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java)
- [CosemDataProtectionAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/CosemDataProtectionAttribute.java)
- [CosemDataProtectionMethod.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/CosemDataProtectionMethod.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [VersionedAttributesTest.java](file://src/test/java/org/openmuc/jdlms/interfaceclass/VersionedAttributesTest.java)
- [MetadataBatch1Test.java](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch1Test.java)
</cite>

## 更新摘要
**变更内容**   
- 补充 Security Setup 在本轮扩展中作为受控接口类的统一注册说明
- 新增 COSEM 数据保护接口类（class_id=30）相关元数据与实现文档
- 更新 VersionedAttributesTest 中的版本化校验范围
- 完善受控接口类之间的关联关系

## 目录
1. [引言](#引言)
2. [项目结构中的定位](#项目结构中的定位)
3. [核心组件总览](#核心组件总览)
4. [架构与调用关系](#架构与调用关系)
5. [属性详解：证书数组 attribute 6](#属性详解证书数组-attribute-6)
6. [方法详解](#方法详解)
7. [COSEM 数据保护接口类](#cosem-数据保护接口类)
8. [受控接口类统一注册](#受控接口类统一注册)
9. [依赖与集成点](#依赖与集成点)
10. [性能与安全性特征](#性能与安全性特征)
11. [故障排查](#故障排查)
12. [结论](#结论)

## 引言
本文件面向 DLMS/COSEM 实现中新增的 **安全配置接口类 Security Setup**，对应 Blue Book Ed.16 §4.4.7。该实现以 `@CosemClass(id = 64, version = 1)` 注册为系统类，提供：
- 只读属性：安全策略、安全套件、客户端/服务端系统标题、证书列表；
- 方法：激活安全策略、全局密钥传输、密钥协商、生成密钥对、生成证书请求、导入证书、导出证书、移除证书。

当前仓库已存在完整的枚举定义、服务器端实现和测试用例。M24 批次（GB Ed.12 §9.2.6 通用 PKI）补齐了证书管理全链：方法 5/7 早已为真实实现（PKCS#10 CSR / DER 导出），方法 6 导入时按信任锚验链并做 entity/type 分类与同用途单证书替换，方法 8 实施信任锚与自有证书删除保护；密钥协商结果（GUEK/GBEK/认证密钥）即时装入调用方活动安全套件。

**更新** 本轮扩展新增了 COSEM 数据保护接口类（class_id=30），并完善了受控接口类的统一注册机制。

## 项目结构中的定位
Security Setup 涉及三类代码：
- 接口类元数据：`InterfaceClass.SECURITY_SETUP(64, 1)`；
- 属性与方法枚举：`SecuritySetupAttribute`、`SecuritySetupMethod`；
- 服务器端系统类实现：`SecuritySetup`，作为 SN 侧系统对象实例化。

```mermaid
graph TB
    IF["接口类<br/>InterfaceClass"] --> ATTR["属性枚举<br/>SecuritySetupAttribute"]
    IF --> METH["方法枚举<br/>SecuritySetupMethod"]
    IMPL["服务器实现<br/>SecuritySetup"] --> ATTR
    IMPL --> METH
    WID["已知实例标识<br/>WellKnownInstanceIds"] --> IMPL
```

**图表来源**
- [InterfaceClass.java:54-60](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L54-L60)
- [SecuritySetupAttribute.java:16-35](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L16-L35)
- [SecuritySetupMethod.java:17-39](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L17-L39)
- [SecuritySetup.java:41-58](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L41-L58)
- [WellKnownInstanceIds.java:20-26](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L20-L26)

**章节来源**
- [InterfaceClass.java:54-60](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L54-L60)
- [WellKnownInstanceIds.java:20-26](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L20-L26)

## 核心组件总览

### 接口类与安全配置类关系
- `InterfaceClass.SECURITY_SETUP` 固定为 id=64、version=1。
- `SecuritySetupAttribute.CERTIFICATES` 对应 attribute 6，类型为数组。
- `SecuritySetupMethod` 包含 method 1~8，其中 method 3、4、6 是当前需求重点。

```mermaid
classDiagram
    class InterfaceClass {
        +SECURITY_SETUP : "id=64, version=1"
    }

    class SecuritySetupAttribute {
        +LOGICAL_NAME
        +SECURITY_POLICY
        +SECURITY_SUITE
        +CLIENT_SYSTEM_TITLE
        +SERVER_SYSTEM_TITLE
        +CERTIFICATES
        +interfaceClass()
    }

    class SecuritySetupMethod {
        +SECURITY_ACTIVATE
        +GLOBALE_KEY_TRANSFER
        +KEY_AGREEMENT
        +GENERATE_KEY_PAIR
        +GENERATE_CERTIFICATE_REQUEST
        +IMPORT_CERTIFICATE
        +EXPORT_CERTIFICATE
        +REMOVE_CERTIFICATE
        +getInterfaceClass()
    }

    class SecuritySetup {
        -securityPolicy
        -securitySuite
        -clientSystemTitle
        -serverSystemTitle
        -certificates
        -certificateStore
        -keyAgreementKeyPair
        -generatedKeyPairs
        -agreedKeys
        -activatedSecurityPolicy
        +getCertificates()
        +securityActivate(...)
        +globalKeyTransfer(...)
        +keyAgreement(...)
        +generateKeyPair(...)
        +importCertificate(...)
        +exportCertificate(...)
        +removeCertificate(...)
    }

    InterfaceClass <.. SecuritySetupAttribute : "归属"
    InterfaceClass <.. SecuritySetupMethod : "归属"
    SecuritySetup ..> SecuritySetupAttribute : "使用"
    SecuritySetup ..> SecuritySetupMethod : "使用"
```

**图表来源**
- [InterfaceClass.java:54-60](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L54-L60)
- [SecuritySetupAttribute.java:16-35](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L16-L35)
- [SecuritySetupMethod.java:17-39](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L17-L39)
- [SecuritySetup.java:41-58](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L41-L58)

**章节来源**
- [InterfaceClass.java:54-60](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L54-L60)
- [SecuritySetupAttribute.java:16-35](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L16-L35)
- [SecuritySetupMethod.java:17-39](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L17-L39)

## 架构与调用关系

### SecuritySetup 类职责图
SecuritySetup 是 COSEM 系统对象实现，负责：
- 暴露 attribute 2~6 的读取；
- 管理 X.509 证书存储；
- 维护 ECDH 临时密钥对、生成的长期密钥对、协商得到的对称密钥；
- 根据连接上下文访问 `LogicalDevice` 的安全套件信息。

```mermaid
classDiagram
    class CosemSnInterfaceObject
    class LogicalDevice
    class DataDirectoryImpl
    class ServerConnectionData
    class SecuritySetup {
        -DataObject securityPolicy
        -DataObject securitySuite
        -DataObject clientSystemTitle
        -DataObject serverSystemTitle
        -DataObject certificates
        -List certificateStore
        -KeyPair keyAgreementKeyPair
        -Map generatedKeyPairs
        -Map agreedKeys
        -int activatedSecurityPolicy
        +getCertificates()
        +securityActivate(policy, connectionId)
        +globalKeyTransfer(keyDatas, connectionId)
        +keyAgreement(request, connectionId)
        +generateKeyPair(usage, connectionId)
        +importCertificate(der, connectionId)
        +exportCertificate(identification, connectionId)
        +removeCertificate(identification, connectionId)
    }

    CosemSnInterfaceObject <|-- SecuritySetup
    SecuritySetup --> DataDirectoryImpl : "获取连接上下文"
    SecuritySetup --> LogicalDevice : "读取系统标题/主密钥"
```

**图表来源**
- [SecuritySetup.java:41-58](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L41-L58)
- [SecuritySetup.java:84-118](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L84-L118)

**章节来源**
- [SecuritySetup.java:41-58](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L41-L58)

## 属性详解：证书数组 attribute 6

attribute 6 `CERTIFICATES` 返回 `certificate_info` 结构数组，每个结构包含：
1. `certificate_entity`：按证书分类（0=server 自有、1=client、2=certification authority、3=other），依据 `DlmsCertificateType.classify` 与系统标题绑定；
2. `certificate_type`：按证书角色（0=digital signature、1=key agreement、2=TLS、3=other）；
3. `serial_number`：DER Integer TLV 形式的序列号；
4. `issuer`：签发者主体编码；
5. `subject`：主体编码；
6. `subject_alt_name`：subjectAltName 扩展的 DER TLV（含扩展 OID 与 critical 位），无该扩展时为空 OCTET STRING。

```mermaid
flowchart TD
    Start(["调用 getCertificates"]) --> LoadStore["遍历 certificateStore"]
    LoadStore --> BuildInfo["构造 certificate_info 结构"]
    BuildInfo --> Serial["序列号转为 DER Integer TLV"]
    BuildInfo --> Issuer["签发者主体编码"]
    BuildInfo --> Subject["主体编码"]
    BuildInfo --> AltName["空 subject_alt_name"]
    Serial --> AddToList["加入数组"]
    Issuer --> AddToList
    Subject --> AddToList
    AltName --> AddToList
    AddToList --> ReturnArray["返回 DataObject.ARRAY"]
```

**图表来源**
- [SecuritySetup.java:107-129](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L107-L129)
- [SecuritySetup.java:535-555](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L535-L555)

**章节来源**
- [SecuritySetupAttribute.java:24-31](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SecuritySetupAttribute.java#L24-L31)
- [SecuritySetup.java:107-129](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L107-L129)
- [SecuritySetupTest.java:201-233](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L201-L233)

## 方法详解

### method 1：安全策略激活 security_activate
- 输入：枚举类型的安全策略掩码。
- 规则：
  - 低位两个未用位必须为 0；
  - 只能增强不能削弱已激活策略；
  - 成功后更新内部激活策略状态。
- 异常：类型不匹配或未允许的策略变化抛出非法方法访问异常。

```mermaid
flowchart TD
    Enter(["进入 security_activate"]) --> CheckType["检查参数是否为枚举"]
    CheckType --> ParseMask["解析策略掩码"]
    ParseMask --> UnusedBits{"低两位是否为 0"}
    UnusedBits -->|否| RejectUnused["拒绝：未用位非零"]
    UnusedBits -->|是| WeakerCheck{"是否弱于已激活策略"}
    WeakerCheck -->|是| RejectWeaker["拒绝：策略变弱"]
    WeakerCheck -->|否| Activate["写入激活策略"]
    RejectUnused --> Exit(["退出"])
    RejectWeaker --> Exit
    Activate --> Exit
```

**图表来源**
- [SecuritySetup.java:131-204](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L131-L204)

**章节来源**
- [SecuritySetupMethod.java:21-24](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L21-L24)
- [SecuritySetup.java:131-204](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L131-L204)
- [SecuritySetupTest.java:163-180](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L163-L180)

### method 2：全局密钥传输 global_key_transfer
- 输入：密钥数据结构数组。
- 行为：按连接上下文中的客户端标识更新密钥表；广播加密密钥不被支持时会拒绝。
- 用途：为后续安全套件选择 GUEK/GBEK/KEK 等密钥做准备，当前实现主要完成基础校验与分发。

**章节来源**
- [SecuritySetupMethod.java:21-25](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L21-L25)
- [SecuritySetup.java:206-224](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L206-L224)

### method 3：密钥协商 key_agreement
这是实现 Blue Book Ed.16 §4.4.7.3.3 与 Green Book Ed.10 §9.2.3.4.6.2 的核心路径。

#### 输入输出模型
- 输入：`key_agreement_data` 数组，每项为 `(key_id, key_data)`；
- `key_id`：0=GUEK，1=GBEK，2=认证密钥，3=主密钥 KEK；
- `key_data`：对端临时公钥；
- 输出：服务器侧 `(key_id, 服务器临时公钥)` 数组。

#### 算法流程
```mermaid
sequenceDiagram
    participant Client as "DLMS 客户端"
    participant SS as "SecuritySetup.keyAgreement"
    participant Pair as "服务器临时密钥对"
    participant EC as "ECDH/P-256"
    participant KDF as "派生密钥"
    participant Store as "已协商密钥表"

    Client->>SS: "key_agreement(key_agreement_data[])"
    SS->>Pair: "获取或创建临时密钥对"
    loop 遍历每条协商请求
        SS->>EC: "计算共享秘密 Z"
        EC-->>SS: "Z"
        SS->>KDF: "SHA-256(Z) 截断至 16 字节"
        KDF-->>SS: "对称密钥"
        SS->>Store: "按 key_id 保存密钥"
        SS-->>Client: "返回 (key_id, 服务器公钥)"
    end
```

**图表来源**
- [SecuritySetup.java:226-274](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L226-L274)
- [SecuritySetup.java:276-323](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L276-L323)
- [SecuritySetup.java:325-335](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L325-L335)

#### 关键约束
- `key_id` 必须在 0~3 范围内；
- 对端公钥必须可被正确解析；
- 密钥派生为 NIST Concatenation KDF（`ConcatenationKdf`，SHA-256、128 bit、OtherInfo=AlgorithmID‖PartyUInfo‖PartyVInfo，GB Ed.10, 9.2.3.4.6.5）；
- 协商得到的 GUEK/GBEK/认证密钥即时装入调用方客户端的活动 SecuritySuite（`SecSuiteAccessor`），KEK 可经 `getAgreedKey` 查询。

**章节来源**
- [SecuritySetupMethod.java:23-24](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L23-L24)
- [SecuritySetup.java:226-335](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L226-L335)
- [SecuritySetupTest.java:78-161](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L78-L161)

### method 4：生成密钥对 generate_key_pair
- 输入：密钥用途枚举，0=数字签名，1=密钥协商，2=TLS；
- 输出：新密钥对的 X.509 编码公钥；
- 内部状态：
  - 按用途保存长期密钥对；
  - 当用途为 1 时，同步设置 ECDH 临时密钥对。

```mermaid
flowchart TD
    Enter(["generate_key_pair"]) --> ValidateUsage["校验用途枚举"]
    ValidateUsage --> Generate["使用 P-256 生成密钥对"]
    Generate --> Store["保存到用途映射"]
    Store --> IsKA{"用途是否为密钥协商"}
    IsKA -->|是| SetEphemeral["设置 ECDH 临时密钥对"]
    IsKA -->|否| SkipEphemeral["跳过"]
    SetEphemeral --> ReturnPub["返回公钥"]
    SkipEphemeral --> ReturnPub
```

**图表来源**
- [SecuritySetup.java:337-367](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L337-L367)

**章节来源**
- [SecuritySetupMethod.java:24-25](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L24-L25)
- [SecuritySetup.java:337-367](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L337-L367)
- [SecuritySetupTest.java:163-180](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L163-L180)

### method 5：生成证书请求 generate_certificate_request
基于 PKCS#10（RFC 2986）构建 CSR：主体 CN 为服务端系统标题 16 位 hex，SHA256withECDSA 签名（持有证明）。密钥对由方法 4 预先生成（usage 1 回退到首次密钥协商产生的临时对）。

**章节来源**
- [SecuritySetupMethod.java:25-26](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L25-L26)
- [SecuritySetup.java:369-376](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L369-L376)
- [SecuritySetupTest.java:245-249](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L245-L249)

### method 6：导入证书 import_certificate
- 输入：X.509 v3 证书的 DER 编码；
- 行为：解析证书并存入内部证书存储；
- 影响：attribute 6 的证书列表会随之变化。

```mermaid
flowchart TD
    Enter(["import_certificate"]) --> CheckType["校验 OCTET_STRING"]
    CheckType --> Parse["使用 X.509 CertificateFactory 解析"]
    Parse --> Success{"解析成功?"}
    Success -->|是| AddStore["加入证书存储"]
    Success -->|否| Reject["抛出 OTHER_REASON"]
    AddStore --> Exit(["完成"])
    Reject --> Exit
```

**图表来源**
- [SecuritySetup.java:378-396](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L378-L396)

**章节来源**
- [SecuritySetupMethod.java:26-27](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L26-L27)
- [SecuritySetup.java:378-396](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L378-L396)
- [SecuritySetupTest.java:201-233](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L201-L233)

### method 7：导出证书 export_certificate
按证书标识检索并返回 DER 编码：certificate_identification_by_serial（序列号 TLV+签发者）或 certificate_identification_by_entity（entity+type+system_title，端实体按系统标题匹配、CA 证书按 entity+type）。无匹配时报错。

**章节来源**
- [SecuritySetupMethod.java:27-28](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L27-L28)
- [SecuritySetup.java:398-406](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L398-L406)
- [SecuritySetupTest.java:251-261](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L251-L261)

### method 8：移除证书 remove_certificate
- 支持两种证书标识方式：
  - 按序列号和签发者主体；
  - 按实体与类型字段；
- 当前实体/类型分类未完整实现，仅能匹配"other/other"。

**章节来源**
- [SecuritySetupMethod.java:28-29](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/SecuritySetupMethod.java#L28-L29)
- [SecuritySetup.java:408-533](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L408-L533)

## COSEM 数据保护接口类

### 概述
COSEM 数据保护接口类（class_id=30, version=0）是 Blue Book Ed.16 新增的受控接口类，提供数据保护相关的属性和方法：

**属性：**
- `PROTECTION_BUFFER`（attribute 2）：OCTET_STRING 类型的保护缓冲区
- `PROTECTION_OBJECT_LIST`（attribute 3）：ARRAY 类型的保护对象列表
- `PROTECTION_PARAMETERS_GET`（attribute 4）：ARRAY 类型的 GET 保护参数
- `PROTECTION_PARAMETERS_SET`（attribute 5）：ARRAY 类型的 SET 保护参数  
- `REQUIRED_PROTECTION`（attribute 6）：ENUMERATE 类型的必需保护级别

**方法：**
- `GET_PROTECTED_ATTRIBUTES`（method 1）：获取受保护属性
- `SET_PROTECTED_ATTRIBUTES`（method 2）：设置受保护属性
- `INVOKE_PROTECTED_METHOD`（method 3）：调用受保护方法

```mermaid
classDiagram
    class CosemDataProtectionAttribute {
        +LOGICAL_NAME
        +PROTECTION_BUFFER
        +PROTECTION_OBJECT_LIST
        +PROTECTION_PARAMETERS_GET
        +PROTECTION_PARAMETERS_SET
        +REQUIRED_PROTECTION
        +interfaceClass()
    }

    class CosemDataProtectionMethod {
        +GET_PROTECTED_ATTRIBUTES
        +SET_PROTECTED_ATTRIBUTES
        +INVOKE_PROTECTED_METHOD
        +getMethodId()
        +isMandatory()
        +getMethodName()
    }

    class CosemDataProtection {
        -protectionBuffer
        -protectionObjectList
        -protectionParametersGet
        -protectionParametersSet
        -requiredProtection
        -methodActionLog
        +getProtectedAttributes()
        +setProtectedAttributes()
        +invokeProtectedMethod()
    }

    CosemDataProtectionAttribute <.. CosemDataProtection : "使用"
    CosemDataProtectionMethod <.. CosemDataProtection : "实现"
```

**图表来源**
- [CosemDataProtectionAttribute.java:16-58](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/CosemDataProtectionAttribute.java#L16-L58)
- [CosemDataProtectionMethod.java:16-63](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/CosemDataProtectionMethod.java#L16-L63)
- [CosemDataProtection.java:28-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java#L28-L200)

**章节来源**
- [CosemDataProtectionAttribute.java:16-58](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/CosemDataProtectionAttribute.java#L16-L58)
- [CosemDataProtectionMethod.java:16-63](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/CosemDataProtectionMethod.java#L16-L63)
- [CosemDataProtection.java:28-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java#L28-L200)

## 受控接口类统一注册

### InterfaceClass 枚举扩展
在本轮扩展中，多个新的受控接口类被纳入统一的 `InterfaceClass` 枚举注册，包括：

- `COSEM_DATA_PROTECTION(30, 0)` - COSEM 数据保护
- `PUSH_SETUP(40, 3)` - 推送设置
- `GSM_DIAGNOSTIC(47, 2)` - GSM 诊断
- `IPV_6_SETUP(48, 0)` - IPv6 设置
- 以及其他多个通信协议相关接口类

```mermaid
graph TB
    REG["InterfaceClass 枚举"] --> SEC["SECURITY_SETUP(64, 1)"]
    REG --> CDP["COSEM_DATA_PROTECTION(30, 0)"]
    REG --> PUSH["PUSH_SETUP(40, 3)"]
    REG --> GSM["GSM_DIAGNOSTIC(47, 2)"]
    REG --> IPV6["IPV_6_SETUP(48, 0)"]
    
    style SEC fill:#e1f5fe
    style CDP fill:#f3e5f5
    style PUSH fill:#e8f5e8
    style GSM fill:#fff3e0
    style IPV6 fill:#fce4ec
```

**图表来源**
- [InterfaceClass.java:35-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L35-L159)

**章节来源**
- [InterfaceClass.java:35-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L35-L159)

### VersionedAttributesTest 版本化校验
`VersionedAttributesTest` 负责验证各接口类的版本化和属性覆盖完整性，确保实现符合 Blue Book Ed.16 规范。虽然当前测试主要针对已升级的接口类（如 Association SN/LN、Auto Answer/Connect 等），但其设计模式为其他接口类的版本化校验提供了模板。

**章节来源**
- [VersionedAttributesTest.java:1-317](file://src/test/java/org/openmuc/jdlms/interfaceclass/VersionedAttributesTest.java#L1-L317)

## 依赖与集成点

### 已知实例标识
Security Setup 的系统对象实例 ID 为 `0.0.43.0.0.255`，由 `WellKnownInstanceIds.SECURITY_SETUP_ID` 提供。

**章节来源**
- [WellKnownInstanceIds.java:20-26](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L20-L26)

### 安全套件与密钥工具
- 使用 Bouncy Castle 进行 ECDH 解密失败处理；
- 使用 `EcSuite` 生成 P-256 密钥对、执行 ECDH、从编码恢复公钥；
- 使用 `MessageDigest` 计算 SHA-256；
- 使用 `SecurityUtils.KeyId` 将数值枚举映射到密钥类型。

**章节来源**
- [SecuritySetup.java:20-40](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L20-L40)
- [SecuritySetup.java:276-335](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L276-L335)

## 性能与安全性特征

### 时间复杂度
- 证书列表读取：与已导入证书数量线性相关；
- 密钥协商：每次请求按条目数执行一次 ECDH 和一次哈希运算；
- 密钥对生成：P-256 椭圆曲线密钥对生成开销较低，但受底层安全提供者影响；
- 证书导入：X.509 解析开销与证书大小相关；
- COSEM 数据保护操作：主要为数据结构验证和日志记录，开销较低。

### 空间复杂度
- `certificateStore`：按证书数量增长；
- `generatedKeyPairs`：最多三个用途槽位；
- `agreedKeys`：最多四个 key_id 槽位；
- 临时密钥对：每实例一个；
- COSEM 数据保护：保护缓冲区和方法动作日志随使用情况增长。

### 安全注意事项
- ECDH 共享密钥派生为标准 NIST Concatenation KDF（见上文方法 3）；
- 对端公钥上的 ECDSA 签名尚未验证；
- 已协商密钥仅保存在内存中，重启后丢失；
- 证书导出功能尚未实现，无法用于对外分发证书；
- 激活策略只能增强，避免回退到更弱策略；
- COSEM 数据保护的密码学保护逻辑尚未实现，仅提供框架和数据验证。

[本节为通用性能与安全讨论，不直接分析具体代码行]

## 故障排查

常见异常与触发条件：
- 类型不匹配：输入参数类型不符合方法签名；
- 其他原因：非法 key_id、无效证书、不支持的操作；
- 证书请求/导出为真实实现（PKCS#10 CSR / DER 检索导出）；导入在配置信任锚后执行链验证；
- 策略错误：激活策略弱于已激活策略，或未用位非零；
- COSEM 数据保护：结构验证失败、类型不匹配等操作。

测试覆盖的关键场景包括：
- 密钥协商推导结果一致性；
- 多 key_id 协商；
- 无效对端公钥与非法 key_id；
- 生成密钥对用途合法性；
- 策略增强与回退保护；
- 证书导入（含验链与同用途替换）、列出（entity/type/SAN 分类）、按序列号或实体移除（信任锚与自有证书受保护）、导入非法/断链证书拒绝；
- COSEM 数据保护的方法调用记录和结构验证。

**章节来源**
- [SecuritySetup.java:226-533](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L226-L533)
- [SecuritySetupTest.java:78-261](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetupTest.java#L78-L261)
- [CosemDataProtection.java:120-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java#L120-L200)

## 结论
Security Setup 接口类在仓库中已具备清晰的接口定义与服务器端实现骨架：
- `InterfaceClass.SECURITY_SETUP(64, 1)` 完成类注册；
- attribute 6 证书数组可按 X.509 证书动态生成；
- method 3 key_agreement 实现 P-256 ECDH + SHA-256(Z) 截断派生；
- method 4 generate_key_pair 支持 P-256 密钥对生成并联动临时密钥；
- method 6 import_certificate 完成 X.509 v3 证书导入与证书列表更新。

同时，本轮扩展新增了 COSEM 数据保护接口类（class_id=30），提供了数据保护的基础框架，并完善了受控接口类的统一注册机制。

后续完善重点包括：
- 将密钥派生升级为标准 Concatenation KDF；
- 实现对端公钥签名验证；
- 补全证书导出与证书标识分类；
- 将协商密钥与激活策略真正应用到 `LogicalDevice` 的安全套件；
- 实现 COSEM 数据保护的完整密码学保护逻辑；
- 扩展单元测试覆盖更多边界情况；
- 将 COSEM 数据保护纳入 VersionedAttributesTest 的版本化校验。

[本节为总结性内容，不直接分析具体代码行]