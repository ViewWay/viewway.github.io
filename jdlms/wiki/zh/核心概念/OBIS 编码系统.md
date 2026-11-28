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

# OBIS 编码系统

<cite>
**本文引用的文件**   
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [jdlms-doc.adoc](file://src/docs/asciidoc/jdlms-doc.adoc)
- [example_addresses.csv](file://src/docs/asciidoc/example_addresses.csv)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构中的 OBIS 相关位置](#项目结构中的-obis-相关位置)
3. [OBIS 三层结构与字节含义](#obis-三层结构与字节含义)
4. [取值范围与编码规则](#取值范围与编码规则)
5. [解析方法与字符串格式](#解析方法与字符串格式)
6. [在 COSEM 对象识别中的作用](#在-cosem-对象识别中的作用)
7. [与 AttributeAddress 的关系](#与-attributeaddress-的关系)
8. [ObisCode API 使用指南](#obiscoding-api-使用指南)
9. [常见 OBIS 编码模式与示例](#常见-obis-编码模式与示例)
10. [依赖关系分析](#依赖关系分析)
11. [性能与实现特性](#性能与实现特性)
12. [常见问题排查](#常见问题排查)
13. [最佳实践建议](#最佳实践建议)
14. [结论](#结论)

## 引言
OBIS（Objective Identification System，目标标识系统）是 DLMS/COSEM 中用于表示逻辑名称的核心编码方式。在该代码库中，`ObisCode` 类封装了 IEC 62056-6-1 定义的 6 字节逻辑名称，并将其映射为“介质、通道、值组、处理类型、进一步分组、存储位置”等语义字段。同时，OBIS 作为 COSEM 对象的实例标识，被 `AttributeAddress`、`MethodParameter` 等高层地址描述类复用，从而完成对 COSEM 属性或方法的定位。

本技术文档面向希望理解并正确使用 jDLMS 中 OBIS 编码的开发者，重点解释三层结构、取值范围、解析方法、与 COSEM 对象识别的关系，以及 `ObisCode` 类的构造、比较、格式化等常用操作。

## 项目结构中的 OBIS 相关位置
OBIS 编码在本仓库中的核心实现位于顶层包 `org.openmuc.jdlms`：
- 核心模型：`ObisCode`
- 属性地址模型：`AttributeAddress`
- 通用资源描述基类：`CosemResourceDescriptor`
- 用户指南文档：`src/docs/asciidoc/jdlms-doc.adoc`
- 示例地址表：`src/docs/asciidoc/example_addresses.csv`

此外，OBIS 还会出现在客户端命令行处理器、SN/LN 连接层、事件通知、安全工具类等位置，但这些更多是使用方；真正定义 OBIS 语义和编码行为的是 `ObisCode`。

```mermaid
graph TB
    ObisCode["ObisCode<br/>6 字节 OBIS 逻辑名称"] --> CosemResourceDescriptor["CosemResourceDescriptor<br/>COSEM 资源描述基类"]
    CosemResourceDescriptor --> AttributeAddress["AttributeAddress<br/>属性地址"]
    CosemResourceDescriptor --> MethodParameter["MethodParameter<br/>方法参数地址"]
    AttributeAddress --> Cosem_Attribute_Descriptor["Cosem_Attribute_Descriptor<br/>ASN.1 属性描述"]
    ObisCode --> Medium["Medium 枚举<br/>介质类型"]
```

**图表来源**
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)

**章节来源**
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)

## OBIS 三层结构与字节含义
从业务语义角度，OBIS 通常被理解为多层结构。该代码库将 OBIS 的 6 个字节分别命名为 A、B、C、D、E、F，并在用户指南中给出完整语义说明：
- A：介质（Medium）
- B：通道（Channel）
- C：物理数据项抽象
- D：基于 C 的处理结果类型
- E：对 A–D 的进一步分组或分类
- F：存储位置，若无关可设为 `0xFF`

在实现层面，`ObisCode` 暴露了两个关键访问器：
- `medium()`：根据第一个字节返回 `Medium` 枚举
- `channel()`：直接读取第二个字节作为通道号

因此，虽然 C、D、E、F 没有专门的 getter，但它们都保存在内部 6 字节数组中，可通过 `bytes()` 取出后自行解析。

```mermaid
flowchart TD
    Start["OBIS 6 字节"] --> ByteA["字节 A<br/>介质"]
    Start --> ByteB["字节 B<br/>通道"]
    Start --> ByteCD["字节 C、D<br/>物理数据项与处理类型"]
    Start --> ByteE["字节 E<br/>进一步分组"]
    Start --> ByteF["字节 F<br/>存储位置"]
    ByteA --> MediumEnum["Medium 枚举"]
    ByteB --> ChannelInt["通道整数"]
    ByteCD --> PhysicalData["物理量抽象与算法结果"]
    ByteE --> Classification["分类或子组"]
    ByteF --> Storage["存储位置或无关标记"]
```

**图表来源**
- [ObisCode.java:119-125](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L119-L125)
- [ObisCode.java:213-241](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L213-L241)
- [jdlms-doc.adoc:180-260](file://src/docs/asciidoc/jdlms-doc.adoc#L180-L260)

**章节来源**
- [ObisCode.java:119-125](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L119-L125)
- [ObisCode.java:213-241](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L213-L241)
- [jdlms-doc.adoc:180-260](file://src/docs/asciidoc/jdlms-doc.adoc#L180-L260)

## 取值范围与编码规则
### 字节取值范围
每个 OBIS 字节都是 8 位无符号值，范围为 0 到 255。构造函数会对传入的整型字节调用长度检查，超出范围会抛出非法参数异常。

### 标准 OBIS 短格式
OBIS 支持短格式字符串 `A-B:C.D.E*F`：
- A：可选
- B：可选
- C：必填
- D：必填
- E：可选
- F：可选；缺失时默认解析为 `0xFF`

正则表达式约束各段为 1 到 3 位十进制数字，因此 A、B、C、D、E、F 在文本形式上最大值为 999，但实际字节上限仍为 255。

### 点分十进制格式
OBIS 还支持由 6 个十进制数用点分隔的格式，例如 `1.1.1.8.0.255`。这种格式更贴近底层 6 字节布局，适合精确控制每个字节。

### 十六进制字符串
`asHexCodeString()` 输出 12 位小写十六进制字符串，每字节两位，便于调试或与 ASN.1、原始报文对照。

### 十进制字符串
`asDecimalString()` 输出 6 个十进制字节的点分形式，这是 `toString()` 的默认表示。

```mermaid
flowchart TD
    Input["输入 OBIS 字符串"] --> FormatCheck{"是否为 6 段点分十进制"}
    FormatCheck -->|是| ParseDecimal["解析 6 个十进制字节"]
    FormatCheck -->|否| MatchPattern["匹配短格式正则"]
    MatchPattern --> ValidShort{"是否匹配短格式"}
    ValidShort -->|是| ParseShort["解析 A、B、C、D、E、F"]
    ValidShort -->|否| ThrowError["抛出非法参数异常"]
    ParseDecimal --> ValidateBytes["校验每字节 0 到 255"]
    ParseShort --> DefaultF["F 缺失时设为 255"]
    DefaultF --> ValidateBytes
    ValidateBytes --> BytesArray["生成 6 字节数组"]
```

**图表来源**
- [ObisCode.java:29-61](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L29-L61)
- [ObisCode.java:63-117](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L63-L117)
- [ObisCode.java:207-216](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L207-L216)

**章节来源**
- [ObisCode.java:29-117](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L29-L117)
- [ObisCode.java:143-191](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L143-L191)
- [ObisCode.java:207-216](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L207-L216)

## 解析方法与字符串格式
`ObisCode` 提供多种构造方式：
- 六个整型字节构造：适用于已知 A–F 值的场景
- 六字节数组构造：适用于从 ASN.1、网络报文或二进制数据恢复
- 字符串构造：支持短格式和点分十进制格式

主要格式化方法包括：
- `asShortObisCodeString()`：输出短格式；当 F 不是 `0xFF` 时包含 `*F`
- `asDecimalString()`：输出点分十进制
- `asHexCodeString()`：输出十六进制
- `bytes()`：返回内部字节副本，避免外部修改

```mermaid
classDiagram
    class ObisCode {
        -byte[] bytes
        +ObisCode(byteA, byteB, byteC, byteD, byteE, byteF)
        +ObisCode(String address)
        +ObisCode(bytes)
        +medium() Medium
        +channel() int
        +asShortObisCodeString() String
        +asDecimalString() String
        +asHexCodeString() String
        +bytes() byte[]
        +equals(obj) boolean
        +hashCode() int
    }

    class Medium {
        <<enumeration>>
        +ABSTRACT
        +ELECTRICITY
        +HEAT_COST_ALLOCATOR
        +COOLING
        +HEAT
        +GAS
        +COLD_WATER
        +HOT_WATER
        +RESERVED
        -code
        -mediumFor(code)
    }

    ObisCode --> Medium : "使用第一个字节"
```

**图表来源**
- [ObisCode.java:63-191](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L63-L191)
- [ObisCode.java:213-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L213-L255)

**章节来源**
- [ObisCode.java:63-191](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L63-L191)
- [ObisCode.java:213-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L213-L255)

## 在 COSEM 对象识别中的作用
DLMS/COSEM 将逻辑设备中的数据组织为接口类对象，每个对象有若干属性和方法。逻辑名称即 OBIS 码，用来唯一标识一个对象实例。用户指南明确指出，逻辑名称是一个 6 字节数值，例如电表时钟的逻辑名称是 `[0, 0, 1, 0, 0, 255]`。

在该实现中，COSEM 对象的实例标识通过 `ObisCode` 传递，并被以下组件消费：
- `AttributeAddress`：属性地址包含类 ID、实例 ID（OBIS）、属性 ID
- `MethodParameter`：方法参数地址包含类 ID、实例 ID（OBIS）、方法 ID
- `CosemResourceDescriptor`：作为属性地址和方法地址的共同基类，统一持有 `classId`、`instanceId`、`id`

```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant Obis as "ObisCode"
    participant Addr as "AttributeAddress"
    participant Descriptor as "CosemResourceDescriptor"
    participant Asn1 as "Cosem_Attribute_Descriptor"

    App->>Obis: "创建 OBIS 逻辑名称"
    App->>Addr: "传入类 ID、OBIS、属性 ID"
    Addr->>Descriptor: "继承实例 ID 和属性 ID"
    Addr->>Asn1: "转换为 ASN.1 属性描述"
    Note over Obis,Asn1: "OBIS 作为 COSEM 对象实例标识贯穿整个访问流程"
```

**图表来源**
- [AttributeAddress.java:25-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L25-L162)
- [CosemResourceDescriptor.java:17-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L17-L67)
- [jdlms-doc.adoc:220-260](file://src/docs/asciidoc/jdlms-doc.adoc#L220-L260)

**章节来源**
- [AttributeAddress.java:25-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L25-L162)
- [CosemResourceDescriptor.java:17-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L17-L67)
- [jdlms-doc.adoc:220-260](file://src/docs/asciidoc/jdlms-doc.adoc#L220-L260)

## 与 AttributeAddress 的关系
`AttributeAddress` 是访问 COSEM 属性的核心地址结构。它继承自 `CosemResourceDescriptor`，组合三个关键信息：
- 类 ID：接口类编号
- 实例 ID：`ObisCode`，即 OBIS 逻辑名称
- 属性 ID：属性编号

其构造函数支持多种输入形式：
- 直接使用类 ID、OBIS 字符串、属性 ID
- 直接使用类 ID、`ObisCode`、属性 ID
- 使用 `AttributeClass` 常量加实例 ID
- 增加选择性访问描述符，以访问属性的部分数据

最终，`toDescriptor()` 会将这些信息编码为 ASN.1 的 `Cosem_Attribute_Descriptor`，其中实例 ID 通过 `ObisCode.bytes()` 转为 6 字节序列。

```mermaid
classDiagram
    class CosemResourceDescriptor {
        -int classId
        -ObisCode instanceId
        -int id
        +getClassId() int
        +getId() int
        +getInstanceId() ObisCode
        #toDescriptor()
    }

    class AttributeAddress {
        -SelectiveAccessDescription accessSelection
        +getAccessSelection() SelectiveAccessDescription
        +toDescriptor() Cosem_Attribute_Descriptor
    }

    class ObisCode {
        -byte[] bytes
        +bytes() byte[]
    }

    AttributeAddress --|> CosemResourceDescriptor
    AttributeAddress --> ObisCode : "实例 ID"
    CosemResourceDescriptor --> ObisCode : "实例 ID"
```

**图表来源**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [ObisCode.java:173-191](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L173-L191)

**章节来源**
- [AttributeAddress.java:25-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L25-L162)
- [CosemResourceDescriptor.java:17-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L17-L67)

## ObisCode API 使用指南
以下是 `ObisCode` 的主要使用维度，不直接粘贴源码，而是按职责分类说明。

### 构造方式
| 构造方式 | 适用场景 | 注意事项 |
|---|---|---|
| 六个整型字节 | 已知 A–F 的值 | 每个值必须在 0 到 255 之间 |
| 六字节数组 | 从 ASN.1、报文、二进制数据恢复 | 数组长度必须为 6 |
| 短格式字符串 | 可读性强的配置或日志 | 支持 `A-B:C.D.E*F`，F 缺失时为 `0xFF` |
| 点分十进制字符串 | 精确控制每个字节 | 必须是 6 段十进制数 |

### 查询与比较
- `medium()`：返回介质枚举，可用于判断 OBIS 属于电力、燃气、冷水、热水、热计量、制冷、供热或抽象对象
- `channel()`：返回通道号，常用于多表计或多输入集中器场景
- `bytes()`：返回不可变字节副本，便于序列化或打印
- `equals()`：按字节数组内容比较两个 OBIS 是否相等
- `hashCode()`：基于字节数组哈希，适合放入集合

### 格式化输出
- `asShortObisCodeString()`：短格式；当 F 不是 `0xFF` 时追加 `*F`
- `asDecimalString()`：点分十进制；也是 `toString()` 的默认输出
- `asHexCodeString()`：12 位十六进制，适合调试和协议分析

### 与 COSEM 地址结合
典型用法是将 `ObisCode` 传给 `AttributeAddress`：
- 通过类 ID、OBIS、属性 ID 创建属性地址
- 通过 `AttributeClass` 常量简化类 ID 和属性 ID
- 通过选择性访问描述符访问属性子集

```mermaid
flowchart TD
    CreateObis["创建 ObisCode"] --> CreateAddress["创建 AttributeAddress"]
    CreateAddress --> UseInService["在 GET/SET 等服务中使用"]
    UseInService --> Encode["编码为 ASN.1 描述符"]
    Encode --> Send["发送 COSEM 请求"]
    CreateObis --> Format["格式化输出"]
    Format --> LogOrConfig["日志、配置、调试"]
```

**图表来源**
- [ObisCode.java:63-191](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L63-L191)
- [AttributeAddress.java:25-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L25-L162)

**章节来源**
- [ObisCode.java:63-191](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L63-L191)
- [AttributeAddress.java:25-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L25-L162)

## 常见 OBIS 编码模式与示例
### 标准逻辑名称
用户指南中给出了两个标准对象示例：
- SAP 分配列表：类 ID 为 `SAP_ASSIGNMENT(17)`，逻辑名称为 `0.0.41.0.0.255`
- 可见对象列表：类 ID 为 `ASSOCIATION_LN(15)`，逻辑名称为 `0.0.40.0.0.255`

这些逻辑名称的第一个字节为 0，表示抽象介质；最后一个字节为 255，表示存储位置无关。

### 时钟逻辑名称
用户指南指出，电表时钟始终可通过逻辑名称 `[0, 0, 1, 0, 0, 255]` 访问。这对应点分十进制形式 `0.0.1.0.0.255`。

### 自定义编码规则
对于非标准对象，应遵循以下规则：
- 合理设置 A 字段：优先选择已有介质枚举；若无对应介质，可使用抽象介质
- 合理设置 B 字段：区分不同输入、通道、表计
- 合理设置 C、D 字段：表达物理量抽象和处理类型
- 合理设置 E 字段：用于计费周期、子组等进一步分类
- 合理设置 F 字段：标识存储位置；若无关则使用 `0xFF`

### 示例参考路径
- 标准地址示例表：[example_addresses.csv](file://src/docs/asciidoc/example_addresses.csv)
- OBIS 语义说明：[jdlms-doc.adoc](file://src/docs/asciidoc/jdlms-doc.adoc)

**章节来源**
- [example_addresses.csv:1-4](file://src/docs/asciidoc/example_addresses.csv#L1-L4)
- [jdlms-doc.adoc:220-260](file://src/docs/asciidoc/jdlms-doc.adoc#L220-L260)

## 依赖关系分析
OBIS 在本系统中的依赖方向如下：
- `ObisCode` 是基础数据类型，不依赖其他高层模型
- `CosemResourceDescriptor` 依赖 `ObisCode` 作为实例标识
- `AttributeAddress` 依赖 `CosemResourceDescriptor` 和 `ObisCode`
- ASN.1 编解码过程最终使用 `ObisCode.bytes()` 获取 6 字节实例 ID

```mermaid
graph LR
    ObisCode["ObisCode"] --> CosemResourceDescriptor["CosemResourceDescriptor"]
    CosemResourceDescriptor --> AttributeAddress["AttributeAddress"]
    AttributeAddress --> Cosem_Attribute_Descriptor["Cosem_Attribute_Descriptor"]
```

**图表来源**
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)

**章节来源**
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)

## 性能与实现特性
- 不可变性：`ObisCode` 是不可变对象，内部字节数组对外只暴露副本
- 字节校验：构造函数对所有传入字节执行 0 到 255 的范围检查
- 字符串解析：短格式使用预编译正则表达式，点分格式使用固定长度分割
- 默认 F 值：短格式中 F 缺失时自动补为 `0xFF`
- 哈希与相等性：基于字节数组计算哈希和相等性，适合集合操作和缓存键
- 内存占用：每个 `ObisCode` 仅保存 6 字节及少量元数据，开销很小

潜在优化点：
- 若频繁解析相同短格式字符串，可在上层做缓存
- 若需要高频访问 C、D、E、F 字段，可在业务层封装辅助方法
- 若 OBIS 作为 Map 键，应确保业务层不会混淆短格式字符串与点分字符串

**章节来源**
- [ObisCode.java:29-117](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L29-L117)
- [ObisCode.java:173-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L173-L255)

## 常见问题排查
| 问题 | 可能原因 | 处理方式 |
|---|---|---|
| 构造 OBIS 时报非法参数异常 | 传入字节不在 0 到 255 之间 | 检查 A–F 值，确保不超过 255 |
| 短格式字符串解析失败 | 不符合 `A-B:C.D.E*F` 正则 | 确认 C、D 必填，其他字段可选且为 1–3 位数字 |
| F 字段意外变成 255 | 短格式未显式提供 F | 如需特定 F 值，显式写出 `*F` |
| 比较两个 OBIS 不相等 | 字符串格式不同但字节相同 | 使用 `equals()` 比较，不要直接比较字符串 |
| 日志显示 OBIS 不符合预期 | 使用了短格式或点分格式的不同表现 | 明确使用 `asShortObisCodeString()` 或 `asDecimalString()` |
| ASN.1 报文中实例 ID 不正确 | 传入了错误的 6 字节数组 | 使用 `bytes()` 检查实际字节序列 |

**章节来源**
- [ObisCode.java:63-117](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L63-L117)
- [ObisCode.java:143-191](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L143-L191)
- [ObisCode.java:207-216](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L207-L216)

## 最佳实践建议
1. 优先使用点分十进制或短格式字符串创建 OBIS，避免硬编码多个整型参数导致顺序错误。
2. 对于标准对象，优先引用用户指南和 DLMS UA 提供的标准 OBIS 码表。
3. 对于自定义对象，保持 A–F 字段语义一致，并在配置或元数据中记录业务含义。
4. 比较 OBIS 时使用 `equals()`，不要比较字符串表示。
5. 输出日志时使用明确的格式化方法：短格式用于可读性，十六进制用于协议调试。
6. 构建 `AttributeAddress` 时，尽量使用 `AttributeClass` 常量减少类 ID 和属性 ID 的错误。
7. 若 F 字段无业务意义，显式使用 `0xFF`，避免与其他存储位置混淆。
8. 在批量处理大量 OBIS 时，考虑在上层缓存解析结果或建立业务键映射。

## 结论
`ObisCode` 是 jDLMS 中 OBIS 逻辑名称的核心载体，它将 IEC 62056-6-1 的 6 字节编码封装为不可变对象，并提供介质、通道、短格式、十进制格式、十六进制格式等常用能力。在 COSEM 对象识别中，OBIS 作为实例标识被 `AttributeAddress` 和 `CosemResourceDescriptor` 复用，从而支撑属性与方法访问。正确理解 OBIS 的三层结构、取值范围、解析规则和格式化方法，是编写稳定 DLMS/COSEM 客户端和服务端代码的基础。