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

# DataConverter 核心机制

<cite>
**本文引用的文件**
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [DataObject.java](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java)
- [AxdrLength.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java)
- [AxdrSequenceOf.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java)
- [AxdrOctetString.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java)
- [Util.java](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/Util.java)
- [CosemDateTime.java](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDateTime.java)
- [CosemDate.java](file://src/main/java/org/openmuc/jdlms/datatypes/CosemDate.java)
- [CosemTime.java](file://src/main/java/org/openmuc/jdlms/datatypes/CosemTime.java)
- [ClockAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/ClockAttribute.java)
- [DataConverterTest.java](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java)
</cite>

## 更新摘要
**变更内容**
- 修正了 DATE_TIME、DATE、TIME 类型的 AXDR 标签处理：从通用 octet-string（tag 9）改为 ASN.1 专用 tag 25/26/27
- 确保往返编码一致性和线格式合规性
- Clock 属性模型现在接受 Set 而非单值
- 更新了测试用例以验证新的标签处理逻辑

## 目录
1. [简介](#简介)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与编码特性](#性能与编码特性)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文围绕 jDLMS 库中的 DataConverter 核心机制，系统说明 Java 对象与 DLMS COSEM 数据格式之间的双向转换流程。重点包括：
- DataConverter 如何把 ASN.1 COSEM 的 Data PDU 转换为高层 DataObject，以及反向过程。
- AXDR（Abstract Syntax Notation One XER/DER）长度编码、类型标签识别、字节序处理等关键细节。
- convertDataToDataObject() 与 convertDataObjectToData() 的核心实现路径。
- **新增**：DATE_TIME、DATE、TIME 类型使用专用 ASN.1 标签（tag 25/26/27）而非通用 octet-string。
- 类型标签识别、可变长度数据处理、嵌套结构体的递归转换。
- 实际使用示例与异常处理策略。

本说明面向具备基础网络协议或 ASN.1 知识的读者，同时尽量用直观图示和分步流程帮助理解。

## 项目结构定位
DataConverter 位于 internal 包中，负责连接高层 DataObject 模型与底层 ASN.1 COSEM 生成的 Data PDU；AXDR 相关类型位于 asn1/axdr 子包中，提供长度编码、序列类型、八位字符串等基础能力。测试用例集中在 DataConverterTest，覆盖浮点类型和日期时间类型的双向转换。

```mermaid
graph TB
    DC["DataConverter<br/>数据转换器"] --> DO["DataObject<br/>高层数据类型容器"]
    DC --> ASN_DATA["ASN COSEM Data PDU<br/>生成代码"]
    DC --> AXDR_TYPES["AXDR 基础类型<br/>AxdrLength / AxdrSequenceOf / AxdrOctetString"]
    DC --> DATE_TYPES["日期时间类型<br/>CosemDateTime / CosemDate / CosemTime"]
    DO --> AXDR_TYPES
    TEST["DataConverterTest<br/>单元测试"] --> DC
```

**图表来源**
- [DataConverter.java:20-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L484)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [AxdrLength.java:1-144](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java#L1-L144)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)

**章节来源**
- [DataConverter.java:20-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L484)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)

## 核心组件
- DataConverter：负责 Data PDU 与 DataObject 的双向转换，并维护 COSEM TypeDescription 到内部 TypeDesc 的映射。
- DataObject：高层数据类型容器，封装值与类型枚举，提供工厂方法与类型判断方法。
- AXDR 基础类型：
  - AxdrLength：实现 AXDR 长度编码/解码（定长与变长）。
  - AxdrSequenceOf：通用序列类型的编解码框架。
  - AxdrOctetString：八位字符串的编解码，配合 AxdrLength 完成长度字段处理。
  - Util：输入流读取工具，保证完整读取。
- **新增**：日期时间类型支持专用的 ASN.1 标签处理。

**章节来源**
- [DataConverter.java:20-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L484)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [AxdrLength.java:1-144](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java#L1-L144)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [Util.java:1-50](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/Util.java#L1-L50)

## 架构总览
DataConverter 是中间层，向上对接 DataObject，向下对接 ASN.1 COSEM 生成的 Data PDU 与 AXDR 基础类型。其职责可概括为：
- 解析 Data.Choices 分支，将每个分支映射为 DataObject。
- 将 DataObject 的类型与值写回对应的 Data.Choices 分支。
- 在复杂类型（数组、结构体、紧凑数组）上递归转换。
- 借助 AXDR 基础类型完成长度编码与字节序列处理。
- **新增**：正确处理 DATE_TIME、DATE、TIME 类型的专用 ASN.1 标签。

```mermaid
sequenceDiagram
    participant Client as "调用方"
    participant DC as "DataConverter"
    participant ASN as "ASN COSEM Data PDU"
    participant AXDR as "AXDR 基础类型"
    participant DO as "DataObject"

    Client->>DC: "convertDataObjectToData(DataObject)"
    DC->>DO: "获取类型与值"
    alt 数值类型
        DC->>ASN: "设置对应整数/浮点/枚举字段"
        ASN->>AXDR: "写入数值字节序列"
    else 字节串/字符串
        DC->>ASN: "设置 octet_string/visible_string/utf8_string"
        ASN->>AXDR: "写入长度与字节内容"
    else 日期时间类型
        DC->>ASN: "设置 date_time/date/time (tag 25/26/27)"
        ASN->>AXDR: "写入专用标签与编码数据"
    else 布尔/空值
        DC->>ASN: "设置 bool/null_data"
    else 复杂类型
        DC->>ASN: "构造 array/structure/compact_array"
        ASN->>AXDR: "递归序列编解码"
    end
    ASN-->>Client: "返回 Data PDU"
```

**图表来源**
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)

## 详细组件分析

### DataConverter 转换主流程
- 从 Data PDU 到 DataObject：
  - 根据 Data.Choices 分支进行类型识别，包括 ARRAY、STRUCTURE、BOOL、BIT_STRING、DOUBLE_LONG、DOUBLE_LONG_UNSIGNED、OCTET_STRING、VISIBLE_STRING、UTF8_STRING、BCD、INTEGER、LONG_INTEGER、UNSIGNED、LONG_UNSIGNED、LONG64、LONG64_UNSIGNED、ENUMERATE、FLOAT32、FLOAT64、**DATE_TIME（tag 25）**、**DATE（tag 26）**、**TIME（tag 27）**、COMPACT_ARRAY、NULL_DATA/DONT_CARE。
  - 对数组与结构体进行递归处理，逐个元素调用自身转换。
  - 对时间类型调用相应解码器（CosemDateTime/CosemDate/CosemTime）。
  - 对紧凑数组，解析 TypeDescription 并构建 CompactArray。
- 从 DataObject 到 Data PDU：
  - 先判定 null、COSEM 日期格式、数值、字节数组、BitString、Boolean、复杂类型等分支。
  - **更新**：日期时间类型使用专用的 setdate_time()/setdate()/settime() 方法，而不是通用的 octet_string。
  - 数值类型通过 convertNumberToPduData() 写入对应 ASN 字段；浮点数通过 ByteBuffer 以 IEEE 754 方式写出。
  - 字节数组通过 converByteArrayToPduData() 区分 OCTET_STRING/VISIBLE_STRING/UTF8_STRING。
  - 复杂类型通过 convertComplexToPduData() 递归处理数组、结构体与紧凑数组。
  - 针对紧凑数组，需要先将内部 TypeDesc 转换为 ASN TypeDescription。

```mermaid
flowchart TD
    Start(["进入转换"]) --> CheckNull["检查是否为空或 DONT_CARE"]
    CheckNull -->|是| SetNull["设置为 null_data"]
    CheckNull -->|否| CheckDateFormat["检查是否为 COSEM 日期格式"]
    CheckDateFormat -->|是| EncodeDate["编码为专用标签 (25/26/27)"]
    CheckDateFormat -->|否| CheckNumber["检查是否为数值"]
    CheckNumber -->|是| ConvertNumber["convertNumberToPduData()"]
    CheckNumber -->|否| CheckByteArray["检查是否为字节数组"]
    CheckByteArray -->|是| ConvertByteArr["converByteArrayToPduData()"]
    CheckByteArray -->|否| CheckBitStr["检查是否为 BitString"]
    CheckBitStr -->|是| SetBitStr["设置 bit_string"]
    CheckBitStr -->|否| CheckBool["检查是否为 Boolean"]
    CheckBool -->|是| SetBool["设置 bool"]
    CheckBool -->|否| CheckComplex["检查是否为复杂类型"]
    CheckComplex -->|是| ConvertComplex["convertComplexToPduData()"]
    CheckComplex -->|否| Default["默认处理"]
    SetNull --> End(["返回 Data PDU"])
    EncodeDate --> End
    ConvertNumber --> End
    ConvertByteArr --> End
    SetBitStr --> End
    SetBool --> End
    ConvertComplex --> End
    Default --> End
```

**图表来源**
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)

**章节来源**
- [DataConverter.java:20-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L200)
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)

### 类型标签识别机制
- Data PDU 侧：
  - 通过 Data.getChoiceIndex() 识别具体分支，如 ARRAY、STRUCTURE、FLOAT32、FLOAT64、**DATE_TIME(25)**、**DATE(26)**、**TIME(27)** 等。
  - 每种分支对应一个具体的 ASN 字段（例如 float32、float64、octet_string、date_time、date、time 等），并从中提取值。
- DataObject 侧：
  - 使用 DataObject.Type 枚举标识类型，并提供 isNumber()/isByteArray()/isComplex()/isBoolean()/isNull()/isCosemDateFormat() 等方法辅助分支判断。
- TypeDescription 与 TypeDesc：
  - 对于紧凑数组，需要将内部 TypeDesc 映射到 ASN TypeDescription，以便后续编码。
  - convert(TypeDesc) 方法按 TypeDesc.Type 递归构造 TypeDescription，处理 ARRAY、STRUCTURE、BCD、BIT_STRING、BOOL、DATE、DATE_TIME、DONT_CARE、DOUBLE_LONG、DOUBLE_LONG_UNSIGNED、ENUMERATE、FLOAT32、FLOAT64、INTEGER、LONG64、LONG64_UNSIGNED、LONG_INTEGER、LONG_UNSIGNED、NULL_DATA、OCTET_STRING、TIME、UNSIGNED、UTF8_STRING、VISIBLE_STRING。

```mermaid
classDiagram
    class DataConverter {
        +convertDataToDataObject(pdu) DataObject
        +convertDataObjectToData(data) Data
        -convert(typeDescription) TypeDescription
        -convertComplexToPduData(data, type) Data
        -converByteArrayToPduData(data, type) Data
        -convertNumberToPduData(data, type) Data
    }
    class DataObject {
        +getType() Type
        +getValue() T
        +isNumber() boolean
        +isByteArray() boolean
        +isComplex() boolean
        +isBoolean() boolean
        +isNull() boolean
        +isCosemDateFormat() boolean
    }
    class TypeDescription {
        +getChoiceIndex() Choices
    }
    class TypeDesc {
        +getType() Type
        +getValue() any
    }
    DataConverter --> DataObject : "读写"
    DataConverter --> TypeDescription : "转换"
    DataConverter --> TypeDesc : "转换"
```

**图表来源**
- [DataConverter.java:20-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L484)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)

**章节来源**
- [DataConverter.java:20-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L200)
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)

### 可变长度数据处理与递归转换
- 可变长度：
  - AXDR 长度编码由 AxdrLength 负责：当长度小于 128 时直接编码为单字节；否则首字节高位置 1，后续字节表示长度值的字节数。
  - AxdrSequenceOf 在编码时，若未缓存 code，则依次调用各元素的 encode()，并根据是否需要长度前缀写入长度。
  - AxdrOctetString 在编码时，如果 length==0，则使用 AxdrLength 写出长度字段，再写出内容；解码时先读长度，再读内容。
- 递归转换：
  - DataConverter.convertDataToDataObject() 对 ARRAY/STRUCTURE 逐项递归。
  - DataConverter.convertDataObjectToData() 对复杂类型（ARRAY/STRUCTURE/COMPACT_ARRAY）递归调用 setSeq() 与 convertComplexToPduData()。
  - TypeDescription 与 TypeDesc 之间也通过 convert() 递归构造。

```mermaid
flowchart TD
    S(["开始处理可变长度/递归"]) --> ReadLen["读取或计算长度"]
    ReadLen --> LenShort{"长度 < 128 ?"}
    LenShort -->|是| WriteShort["直接写入长度字节"]
    LenShort -->|否| WriteLong["写入多字节长度标记与长度值"]
    WriteShort --> Iterate["遍历元素/字节序列"]
    WriteLong --> Iterate
    Iterate --> Recurse["递归处理子元素"]
    Recurse --> Done(["结束"])
```

**图表来源**
- [AxdrLength.java:1-144](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java#L1-L144)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [DataConverter.java:20-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L484)

**章节来源**
- [AxdrLength.java:1-144](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java#L1-L144)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [DataConverter.java:20-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L484)

### 字节序与数值编码
- 浮点数：
  - FLOAT32/FLOAT64 通过 ByteBuffer.allocate().putFloat()/putDouble() 写出，遵循 IEEE 754 标准与主机字节序。
- 整型/无符号整型/枚举：
  - 使用 ASN 生成的 Integer8/Integer16/Integer32/Integer64、Unsigned8/Unsigned16/Unsigned32/Unsigned64、Enum 等包装类进行赋值。
- 字节串与字符串：
  - OCTET_STRING/UTF8_STRING 使用 AxdrOctetString 存储字节序列。
  - VISIBLE_STRING 使用 AxdrVisibleString 包装字节序列。
- **新增**：日期时间类型使用专用标签编码：
  - DATE_TIME (tag 25): 使用 setdate_time() 方法
  - DATE (tag 26): 使用 setdate() 方法  
  - TIME (tag 27): 使用 settime() 方法

**章节来源**
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)

### 错误处理与异常情况
- 非法参数范围：
  - DataObject 在构造无符号整数、枚举等类型时会做范围校验，越界抛出 IllegalArgumentException。
- 未知类型：
  - DataConverter.convert() 遇到未知 TypeDesc.Type 会抛出 IllegalPametrizationError。
  - converByteArrayToPduData() 与 convertNumberToPduData() 的默认分支也会抛出 IllegalPametrizationError 或 IllegalArgumentException。
- 长度不匹配：
  - AxdrSequenceOf.encode() 当预设 length 与实际元素数量不一致时抛出 IOException。
  - AxdrOctetString.decode() 与 AxdrLength.decode() 在读取不完整时抛出 IOException。
- 输入流异常：
  - Util.readFully() 在提前到达 EOF 时抛出 EOFException。

```mermaid
flowchart TD
    EStart(["转换入口"]) --> Validate["参数与类型校验"]
    Validate -->|越界| ThrowArg["抛出 IllegalArgumentException"]
    Validate -->|未知类型| ThrowType["抛出 IllegalPametrizationError"]
    Validate -->|成功| EncodeDecode["执行编解码"]
    EncodeDecode --> IOErr{"IO 是否异常?"}
    IOErr -->|是| ThrowIO["抛出 IOException/EOFException"]
    IOErr -->|否| Success(["返回结果"])
```

**图表来源**
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrLength.java:1-144](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java#L1-L144)
- [Util.java:1-50](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/Util.java#L1-L50)

**章节来源**
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrLength.java:1-144](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java#L1-L144)
- [Util.java:1-50](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/Util.java#L1-L50)

### 实际代码示例与使用要点
- 浮点类型双向转换：
  - 创建 DataObject.newFloat32Data(1000f)，通过 DataConverter.convertDataObjectToData() 得到 Data PDU。
  - 再通过 DataConverter.convertDataToDataObject() 将 Data PDU 转回 DataObject，并以 getValue() 取回 float 值。
  - 该流程在 DataConverterTest.testFloatToData() 中得到验证。
- 双精度浮点同理：
  - DataConverterTest.testFloat64ToData() 验证 double 的往返一致性。
- **新增**：日期时间类型专用标签验证：
  - DataConverterTest.testDateTimeEncodedWithTag25NotOctetString() 验证 DATE_TIME 使用 tag 25。
  - DataConverterTest.testDateEncodedWithTag26NotOctetString() 验证 DATE 使用 tag 26。
  - DataConverterTest.testTimeEncodedWithTag27NotOctetString() 验证 TIME 使用 tag 27。
  - DataConverterTest.testDateTimeRoundTrip() 验证往返编码一致性。

参考路径：
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)

**章节来源**
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)

## 依赖关系分析
DataConverter 与以下模块存在强耦合：
- DataObject：用于高层类型与值的抽象。
- ASN COSEM 生成代码：Data、TypeDescription、各种 Integer/Unsigned/Enum 等类型。
- AXDR 基础类型：AxdrLength、AxdrSequenceOf、AxdrOctetString。
- **新增**：日期时间类型：CosemDateTime、CosemDate、CosemTime。
- 其他内部工具：IllegalPametrizationError、Constants 等（在内部包内）。

```mermaid
graph LR
    DC["DataConverter"] --> DO["DataObject"]
    DC --> ASN["ASN COSEM Data PDU 类型"]
    DC --> AXLEN["AxdrLength"]
    DC --> AXSEQ["AxdrSequenceOf"]
    DC --> AXOCT["AxdrOctetString"]
    DC --> DATE["日期时间类型"]
```

**图表来源**
- [DataConverter.java:20-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L484)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [AxdrLength.java:1-144](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java#L1-L144)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)

**章节来源**
- [DataConverter.java:20-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L20-L484)

## 性能与编码特性
- 长度编码：
  - AxdrLength 采用变长编码：短长度直接编码，长长度需额外字节描述长度本身。
- 序列编码：
  - AxdrSequenceOf 支持两种模式：预存 code（跳过重复编码）或动态编码（按需写入长度）。
- 浮点编码：
  - 通过 ByteBuffer 写出 IEEE 754 二进制，注意平台字节序一致性与传输端期望的一致性。
- **新增**：日期时间编码优化：
  - 使用专用 ASN.1 标签（25/26/27）而非通用 octet-string，提高线格式合规性。
  - 确保往返编码一致性，避免标签不匹配导致的解析问题。
- 内存分配：
  - 大量嵌套结构与可变长度可能导致临时对象增多，建议复用缓冲区或在高频路径避免不必要的装箱。

[本节为一般性指导，不直接分析特定文件]

## 故障排查指南
- 浮点精度问题：
  - 确认使用 Float32/Float64 对应 DataObject 构造方法，并在取值时使用 getValue() 获取对应类型。
  - 参考测试用例验证往返精度。
- **新增**：日期时间标签问题：
  - 确认 DATE_TIME、DATE、TIME 类型使用正确的专用标签（25/26/27）。
  - 如果出现标签不匹配，检查 DataConverter 是否正确调用了 setdate_time()/setdate()/settime() 方法。
- 类型不匹配：
  - 检查 DataObject.getType() 与 DataConverter 分支逻辑是否一致。
  - 若出现 IllegalPametrizationError，通常是因为 TypeDesc 映射到未知的 ASN 类型。
- 长度异常：
  - 检查 AxdrSequenceOf.length 是否与元素数量一致。
  - 检查 AxdrOctetString 的长度参数与字节数组长度是否一致。
- 输入流中断：
  - 若抛出 EOFException 或 IOException，检查数据完整性与边界条件。

**章节来源**
- [DataConverterTest.java:1-82](file://src/test/java/org/openmuc/jdlms/internal/DataConverterTest.java#L1-L82)
- [DataConverter.java:200-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L200-L484)
- [AxdrSequenceOf.java:1-162](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrSequenceOf.java#L1-L162)
- [AxdrOctetString.java:1-114](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/AxdrOctetString.java#L1-L114)
- [AxdrLength.java:1-144](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/AxdrLength.java#L1-L144)
- [Util.java:1-50](file://src/main/java/org/openmuc/jdlms/internal/asn1/axdr/types/Util.java#L1-L50)

## 结论
DataConverter 是 jDLMS 中连接高层数据模型与 DLMS COSEM 数据格式的关键桥梁。它通过清晰的类型识别与递归转换机制，实现了 Java 对象与 ASN.1 COSEM 数据之间的双向转换；并借助 AXDR 基础类型完成长度编码与字节序列处理。**最新的改进确保了 DATE_TIME、DATE、TIME 类型使用专用的 ASN.1 标签（25/26/27），提高了线格式合规性和往返编码一致性**。在实际使用中，应关注类型一致性、长度正确性以及浮点编码的字节序规范，并结合测试用例确保往返转换的正确性与稳定性。