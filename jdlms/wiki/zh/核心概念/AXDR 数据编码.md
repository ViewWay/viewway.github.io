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

# AXDR 数据编码

<cite>
**本文引用的文件**   
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [DataObject.java](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java)
- [AxdrInteger.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrInteger.java)
- [AxdrBoolean.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBoolean.java)
- [AxdrOctetString.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java)
- [AxdrVisibleString.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrVisibleString.java)
- [AxdrBitString.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBitString.java)
- [AxdrSequenceOf.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java)
- [cosem.asn](file://asn1/cosem/cosem.asn)
- [DataConverterTest.java](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：类型与编码要点](#附录类型与编码要点)

## 引言
本技术文档聚焦于 jDLMS 中用于 DLMS/COSEM 数据序列化的 AXDR（ASN.1 抽象语法表示法一）实现。该项目以 Java 为载体，通过 ASN.1 定义的 COSEM 数据类型，提供平台无关、类型安全且高效的二进制序列化能力。AXDR 在此工程中作为底层字节级编码格式，将高层的 COSEM Data 模型与具体字节流相互转换；同时，DataObject 作为面向用户的统一数据容器，屏蔽了底层类型差异，使上层业务代码能够以强类型方式处理数值、字符串、布尔值、位串、时间日期以及数组和结构体等复合结构。

该项目的优势在于：
- 平台无关性：基于 Java 与 ASN.1 描述，跨 JVM 平台运行，便于客户端与服务端一致化。
- 类型安全：DataObject 明确区分数值、字符串、布尔、位串、时间与复合类型，减少运行时误用。
- 高效二进制表示：AXDR 在整数、长度、序列等场景采用紧凑编码，避免多余开销。

## 项目结构
围绕 AXDR 的核心源码分布在以下位置：
- 数据转换器：`src/main/java/org/openmuc/jdlms/internal/DataConverter.java`
- 用户态数据容器：`src/main/java/org/openmuc/jdlms/datatypes/DataObject.java`
- AXDR 基础类型实现：`src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/*`
- COSEM ASN.1 定义：`asn1/cosem/cosem.asn`
- 单元测试：`src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java`

```mermaid
graph TB
    subgraph "用户层"
        DO["DataObject<br/>统一数据容器"]
    end

    subgraph "转换层"
        DC["DataConverter<br/>双向转换"]
    end

    subgraph "ASN.1 COSEM 层"
        ASN_DATA["COSEM Data<br/>生成的 ASN.1 数据结构"]
    end

    subgraph "AXDR 类型层"
        AX_INT["AxdrInteger"]
        AX_BOOL["AxdrBoolean"]
        AX_OCT["AxdrOctetString"]
        AX_VIS["AxdrVisibleString"]
        AX_BIT["AxdrBitString"]
        AX_SEQ["AxdrSequenceOf"]
    end

    subgraph "外部依赖"
        JASN1["jASN1<br/>BerByteArrayOutputStream"]
    end

    DO --> DC
    DC --> ASN_DATA
    ASN_DATA --> AX_INT
    ASN_DATA --> AX_BOOL
    ASN_DATA --> AX_OCT
    ASN_DATA --> AX_VIS
    ASN_DATA --> AX_BIT
    ASN_DATA --> AX_SEQ
    AX_INT --> JASN1
    AX_BOOL --> JASN1
    AX_OCT --> JASN1
    AX_VIS --> JASN1
    AX_BIT --> JASN1
    AX_SEQ --> JASN1
```

**图表来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [AxdrInteger.java:1-214](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrInteger.java#L1-L214)
- [AxdrBoolean.java:1-109](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBoolean.java#L1-L109)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrVisibleString.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrVisibleString.java#L1-L31)
- [AxdrBitString.java:1-140](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBitString.java#L1-L140)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)

**章节来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)

## 核心组件
- DataObject：面向上层的统一数据对象，封装所有支持的 COSEM 数据类型，并提供工厂方法与类型查询方法。
- DataConverter：负责 DataObject 与 COSEM Data（由 ASN.1 生成）之间的双向转换，并桥接 AXDR 类型对象。
- AXDR 类型对象：AxdrInteger、AxdrBoolean、AxdrOctetString、AxdrVisibleString、AxdrBitString、AxdrSequenceOf 等，负责具体的字节编码与解码逻辑。
- COSEM ASN.1：定义 COSEM 消息和数据类型的 ASN.1 规范，驱动代码生成。

**章节来源**
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [cosem.asn:1-200](file://asn1/cosem/cosem.asn#L1-L200)

## 架构总览
从调用方到字节流的典型流程如下：

```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant DO as "DataObject"
    participant DC as "DataConverter"
    participant ASN as "COSEM Data"
    participant AX as "AXDR 类型对象"
    participant IO as "字节输出流"

    App->>DO: 构造数据对象
    App->>DC: convertDataObjectToData(data)
    DC->>DC: 判断类型分支
    alt 数值类型
        DC->>ASN: 设置对应字段
        ASN->>AX: 创建 AxdrInteger / Enum / Float...
        AX->>IO: encode() 写入字节
    else 字符串类型
        DC->>ASN: 设置 octet_string / visible_string / utf8_string
        ASN->>AX: 创建 AxdrOctetString / AxdrVisibleString
        AX->>IO: encode() 写入字节
    else 布尔类型
        DC->>ASN: 设置 bool
        ASN->>AX: 创建 AxdrBoolean
        AX->>IO: encode() 写入字节
    else 复合类型
        DC->>ASN: 设置 array / structure / compact_array
        ASN->>AX: 创建 AxdrSequenceOf 或内容包装
        AX->>IO: encode() 递归写入元素
    end
    IO-->>App: 返回编码后的字节数组
```

**图表来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [AxdrInteger.java:1-214](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrInteger.java#L1-L214)
- [AxdrBoolean.java:1-109](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBoolean.java#L1-L109)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)

## 详细组件分析

### DataObject：统一数据容器
DataObject 是上层 API 使用的核心类型容器，它通过内部枚举 Type 区分不同 COSEM 类型，并提供一系列静态工厂方法构造实例，例如：
- 布尔值：newBoolData
- 数值：newInteger8Data、newInteger16Data、newInteger32Data、newInteger64Data、newUInteger8Data、newUInteger16Data、newUInteger32Data、newUInteger64Data、newFloat32Data、newFloat64Data
- 字符串：newOctetStringData、newVisibleStringData、newUtf8StringData
- 位串：newBitStringData
- 时间日期：newDateTimeData、newDateData、newTimeData
- 枚举：newEnumerateData
- 复合：newArrayData、newStructureData、newCompactArrayData

类型校验方面：
- 数组要求子元素类型一致，否则抛出非法参数异常。
- 无符号整数构造函数进行范围检查，越界抛异常。
- 枚举值范围检查，越界抛异常。

辅助方法包括 isNumber、isByteArray、isComplex、isBoolean、isNull、isCosemDateFormat 等，帮助 DataConverter 与上层代码快速判断类型。

**章节来源**
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)

### DataConverter：双向转换中枢
DataConverter 承担两类关键任务：
1. 从 COSEM Data 解析为 DataObject（convertDataToDataObject）。
2. 从 DataObject 编码为 COSEM Data（convertDataObjectToData）。

#### 解析流程：从 COSEM Data 到 DataObject
根据 COSEM Data 的选择索引（如 ARRAY、STRUCTURE、BOOL、BIT_STRING、FLOAT32、FLOAT64、INTEGER、LONG_INTEGER、UNSIGNED、LONG_UNSIGNED、LONG64、LONG64_UNSIGNED、ENUMERATE、OCTET_STRING、VISIBLE_STRING、UTF8_STRING、BCD、DATE_TIME、DATE、TIME、COMPACT_ARRAY、NULL_DATA、DONT_CARE），逐一映射到对应的 DataObject 构造器。对于复杂类型：
- 数组与结构体：递归转换每个子元素。
- 紧凑数组：解析 TypeDescription 为 TypeDesc，再构建 CompactArray。
- 时间日期与时标：使用 CosemDateTime、CosemDate、CosemTime 解码。

#### 编码流程：从 DataObject 到 COSEM Data
根据 DataObject 的类型分派：
- DONT_CARE 或 null：设置为空或占位类型。
- CosemDateFormat：编码为八位字节串。
- 数值类型：根据具体 COSEM 类型选择 Integer8/16/32/64、Unsigned8/16/32/64、Float32/64、Enum、BCD。
- 字节数组：映射为 OCTET_STRING、VISIBLE_STRING 或 UTF8_STRING。
- 布尔：AxdrBoolean。
- 复杂类型：
  - 结构体或数组：递归遍历元素，填充 AxdrSequenceOf。
  - 紧凑数组：保存 TypeDescription 与原始字节内容。

此外，DataConverter 还包含事件通知请求到领域对象的转换方法。

```mermaid
flowchart TD
    Start(["开始"]) --> CheckNull["是否 DONT_CARE 或 null?"]
    CheckNull -->|是| SetNull["设置为空/占位"]
    CheckNull -->|否| CheckDate["是否 CosemDateFormat?"]
    CheckDate -->|是| EncodeDate["编码为 OctetString"]
    CheckDate -->|否| CheckNum["是否数值?"]
    CheckNum -->|是| EncodeNum["按 COSEM 数值类型编码"]
    CheckNum -->|否| CheckBytes["是否字节数组?"]
    CheckBytes -->|是| EncodeBytes["映射为 Octet/Visible/UTF8 String"]
    CheckBytes -->|否| CheckBool["是否布尔?"]
    CheckBool -->|是| EncodeBool["编码为 AxdrBoolean"]
    CheckBool -->|否| CheckComplex["是否复杂类型?"]
    CheckComplex -->|是| EncodeComplex["递归编码 Array/Structure/CompactArray"]
    CheckComplex -->|否| End(["结束"])
    SetNull --> End
    EncodeDate --> End
    EncodeNum --> End
    EncodeBytes --> End
    EncodeBool --> End
    EncodeComplex --> End
```

**图表来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

**章节来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

### AXDR 类型对象：字节级编码实现
- AxdrInteger：支持固定长度与可变长度编码。固定长度时按最小必要字节数写出；可变长度时先写数据字节，再写带长度的标记（最高位指示长度存在）。解码时依据最高位判断长度，并根据是否有符号位处理补码。
- AxdrBoolean：单字节编码，true 为 0x01，false 为 0x00。
- AxdrOctetString：优先写出数据字节，若未预分配长度则追加长度信息；解码时读取长度并按需分配缓冲区。
- AxdrVisibleString：继承 AxdrOctetString，语义为可见字符集。
- AxdrBitString：支持固定长度与可变长度。可变长度时先写出位数据，再附加 bit 长度；解码时计算字节长度并按位顺序还原。
- AxdrSequenceOf：抽象基类，维护元素列表。编码时逆序写出元素，必要时写入元素个数；解码时按长度循环创建子元素并填充列表。

```mermaid
classDiagram
    class AxdrType {
        +encode(stream) int
        +decode(stream) int
        +encodeAndSave(guess) void
    }

    class AxdrInteger {
        -long val
        -Long maxVal
        -Long minVal
        -byte[] code
        -boolean isFixedLength
        -boolean isUnsigned
        +encode(...)
        +decode(...)
        +getValue() long
        +setValue(long)
    }

    class AxdrBoolean {
        -boolean val
        -byte[] code
        +encode(...)
        +decode(...)
        +getValue() boolean
    }

    class AxdrOctetString {
        -byte[] octetString
        -int length
        +encode(...)
        +decode(...)
        +getValue() byte[]
    }

    class AxdrVisibleString {
    }

    class AxdrBitString {
        -byte[] bitString
        -int numBits
        -boolean fixedLength
        +encode(...)
        +decode(...)
        +getNumBits() int
        +getValue() byte[]
    }

    class AxdrSequenceOf {
        -List~AxdrType~ seqOf
        -Integer length
        +encode(...)
        +decode(...)
        +add(element)
        +get(index)
        +size() int
        +list() List
        #createListElement() AxdrType
    }

    AxdrInteger --|> AxdrType
    AxdrBoolean --|> AxdrType
    AxdrOctetString --|> AxdrType
    AxdrVisibleString --|> AxdrOctetString
    AxdrBitString --|> AxdrType
    AxdrSequenceOf --|> AxdrType
```

**图表来源**
- [AxdrInteger.java:1-214](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrInteger.java#L1-L214)
- [AxdrBoolean.java:1-109](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBoolean.java#L1-L109)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrVisibleString.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrVisibleString.java#L1-L31)
- [AxdrBitString.java:1-140](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBitString.java#L1-L140)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)

**章节来源**
- [AxdrInteger.java:1-214](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrInteger.java#L1-L214)
- [AxdrBoolean.java:1-109](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBoolean.java#L1-L109)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrVisibleString.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrVisibleString.java#L1-L31)
- [AxdrBitString.java:1-140](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBitString.java#L1-L140)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)

### 基本数据类型编码规则
- 整数（有符号与无符号）：
  - 固定长度：按最小必要字节数写出，高位在前。
  - 可变长度：先写数据字节，再写长度标记（最高位为 1 表示长度存在）。
  - 解码时按最高位判断长度，并对有符号整数执行补码处理。
- 浮点数（Float32、Float64）：
  - 通过 ByteBuffer 转换为 IEEE 754 字节序列后写入。
- 布尔值：
  - 单字节：true=0x01，false=0x00。
- 字符串：
  - 八位字节串（OCTET_STRING）：直接写出字节，必要时附带长度。
  - 可见字符串（VISIBLE_STRING）：继承八位字节串语义。
  - UTF-8 字符串：以八位字节串承载 UTF-8 字节序列。
- 位串：
  - 可变长度时，先写位数据字节，再写 bit 数量。
  - 解码时按位顺序还原，注意最后一个字节可能只使用部分位。

这些规则由 AxdrInteger、AxdrBoolean、AxdrOctetString、AxdrVisibleString、AxdrBitString 实现，并由 DataConverter 在 COSEM Data 层进行选择与组合。

**章节来源**
- [AxdrInteger.java:1-214](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrInteger.java#L1-L214)
- [AxdrBoolean.java:1-109](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBoolean.java#L1-L109)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrVisibleString.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrVisibleString.java#L1-L31)
- [AxdrBitString.java:1-140](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBitString.java#L1-L140)
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

### 复合数据类型序列化机制
- 数组（ARRAY）：
  - 使用 AxdrSequenceOf<Data> 存储多个 Data 元素，编码时逆序写出元素，必要时写入元素个数。
- 结构体（STRUCTURE）：
  - 同样使用 AxdrSequenceOf<Data>，但语义上是命名字段集合；编码顺序由字段顺序决定。
- 紧凑数组（COMPACT_ARRAY）：
  - 包含两部分：类型描述（TypeDescription）与原始数组内容（字节数组）。
  - DataConverter 会将 DataObject.CompactArray 的类型描述转换为 ASN.1 TypeDescription，并保留原始字节内容。
  - 适用于需要紧凑表示的批量数据，降低传输开销。

```mermaid
flowchart TD
    Start(["开始"]) --> TypeCheck{"DataObject 类型"}
    TypeCheck -->|ARRAY| BuildSeqA["构建 AxdrSequenceOf<Data>"]
    TypeCheck -->|STRUCTURE| BuildSeqS["构建 AxdrSequenceOf<Data>"]
    TypeCheck -->|COMPACT_ARRAY| BuildCompact["构建 SubSeq_compact_array<br/>TypeDescription + 原始字节"]
    BuildSeqA --> RecurseA["递归编码子元素"]
    BuildSeqS --> RecurseS["递归编码子元素"]
    BuildCompact --> Done(["完成"])
    RecurseA --> Done
    RecurseS --> Done
```

**图表来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)

**章节来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)

### 示例说明（路径引用）
为避免直接展示源码内容，以下给出典型用例的路径参考：
- 浮点数 32/64 的双向转换验证：[DataConverterTest.java:1-29](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L29)
- 构造 DataObject 的数值、字符串、布尔、位串、时间与复合类型：[DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- AXDR 整数的固定/可变长度编码与解码：[AxdrInteger.java:1-214](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrInteger.java#L1-L214)
- AXDR 布尔值的单字节编码：[AxdrBoolean.java:1-109](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBoolean.java#L1-L109)
- AXDR 八位字节串与可见字符串的长度处理：[AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)、[AxdrVisibleString.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrVisibleString.java#L1-L31)
- AXDR 位串的位长度与字节顺序：[AxdrBitString.java:1-140](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBitString.java#L1-L140)

## 依赖关系分析
- DataConverter 依赖：
  - DataObject（用户数据容器）
  - COSEM Data（由 ASN.1 生成的数据结构）
  - AXDR 类型对象（AxdrInteger、AxdrBoolean、AxdrOctetString、AxdrVisibleString、AxdrBitString、AxdrSequenceOf）
  - jASN1 的 BerByteArrayOutputStream（用于写入字节流）
- DataObject 依赖：
  - 各类 COSEM 数据类型的工厂方法与枚举
- AXDR 类型对象依赖：
  - AxdrLength（长度编码）
  - jASN1 的 BerByteArrayOutputStream

```mermaid
graph LR
    DC["DataConverter"] --> DO["DataObject"]
    DC --> ASN["COSEM Data"]
    ASN --> AXINT["AxdrInteger"]
    ASN --> AXBOOL["AxdrBoolean"]
    ASN --> AXOCT["AxdrOctetString"]
    ASN --> AXVIS["AxdrVisibleString"]
    ASN --> AXBIT["AxdrBitString"]
    ASN --> AXSEQ["AxdrSequenceOf"]
    AXINT --> JASN1["BerByteArrayOutputStream"]
    AXBOOL --> JASN1
    AXOCT --> JASN1
    AXVIS --> JASN1
    AXBIT --> JASN1
    AXSEQ --> JASN1
```

**图表来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [AxdrInteger.java:1-214](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrInteger.java#L1-L214)
- [AxdrBoolean.java:1-109](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBoolean.java#L1-L109)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrVisibleString.java:1-31](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrVisibleString.java#L1-L31)
- [AxdrBitString.java:1-140](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBitString.java#L1-L140)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)

**章节来源**
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

## 性能考虑
- 整数编码：
  - 固定长度整数可避免长度标记开销，适合已知范围的短整型。
  - 可变长度整数通过最高位标记长度，对常见小整数优化（例如 0..127 只需一个字节）。
- 字符串与位串：
  - 八位字节串在未指定长度时写入长度头，合理预估长度可减少重分配。
  - 位串按位长度编码，避免多余填充字节。
- 序列编码：
  - AxdrSequenceOf 在未知长度时写入元素计数；在已知长度时可跳过长度编码。
  - 逆序写出元素有助于在内存缓冲中更高效地拼接。
- 紧凑数组：
  - 使用原始字节内容与类型描述，避免逐元素编码带来的额外开销。
- 浮点数：
  - 直接使用 ByteBuffer 转换，避免中间对象过多分配。

建议实践：
- 尽可能使用固定长度整数与预分配长度的字符串。
- 大数据量时使用紧凑数组以减少元数据开销。
- 复用输出缓冲，避免频繁创建临时对象。

## 故障排查指南
常见问题与定位建议：
- 类型不匹配或非法参数：
  - DataObject 的数组构造要求子元素类型一致，否则会抛出非法参数异常。
  - 无符号整数与枚举构造函数会进行范围检查，越界抛异常。
- AXDR 解码错误：
  - AxdrOctetString 与 AxdrBitString 在读取不足时抛出 IO 异常，通常意味着输入流不完整或长度字段不正确。
  - AxdrSequenceOf 在长度与元素数量不一致时抛出 IO 异常。
- 编码未知类型：
  - DataConverter 在遇到未知的 COSEM 类型时会抛出非法参数化错误，检查 DataObject 的 Type 枚举是否正确映射。
- 调试工具：
  - DataObject.toString() 提供层级化的十六进制与可读性输出，便于查看嵌套结构与字节内容。
  - 单元测试 DataConverterTest 可用于快速验证浮点数的编解码正确性。

**章节来源**
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrBitString.java:1-140](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrBitString.java#L1-L140)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [DataConverterTest.java:1-29](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L29)

## 结论
本项目通过 DataObject、DataConverter 与 AXDR 类型对象的协作，实现了 DLMS/COSEM 数据的平台无关、类型安全与高效二进制序列化。AXDR 在整数、字符串、位串、布尔与序列等基础类型上提供了紧凑编码；DataConverter 则在 COSEM Data 层完成类型分派与组合，支持数组、结构体与紧凑数组等复合结构。结合 ASN.1 规范的严格定义与单元测试覆盖，系统具备良好的可维护性与扩展性。

## 附录：类型与编码要点
- 基本类型：
  - 整数：有符号/无符号，固定/可变长度。
  - 浮点：Float32/Float64，IEEE 754 字节序。
  - 布尔：单字节 true/false。
  - 字符串：OCTET_STRING、VISIBLE_STRING、UTF8_STRING。
  - 位串：bit 长度与字节数组。
- 复合类型：
  - 数组与结构体：AxdrSequenceOf<Data>。
  - 紧凑数组：TypeDescription + 原始字节内容。
- 类型定义来源：
  - COSEM ASN.1 定义了整数、无符号整数、枚举、OBIS 标识符、数据访问描述等基础类型，驱动代码生成。

**章节来源**
- [cosem.asn:1-200](file://asn1/cosem/cosem.asn#L1-L200)