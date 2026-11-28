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

# 工具类 API

<cite>
**本文引用的文件**   
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [HexConverter.java](file://src/main/java/org/openmuc/jdlms/HexConverter.java)
- [DataObject.java](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与使用建议](#性能与使用建议)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)
10. [附录：常见用法与最佳实践](#附录常见用法与最佳实践)

## 引言
本文面向 jDLMS 的工具类 API，聚焦以下四类核心能力：
- OBIS 码解析、校验与格式化（ObisCode）
- 十六进制字符串与字节数组转换（HexConverter）
- DLMS/COSEM 数据对象的统一封装（DataObject）
- DLMS PDU 数据与 Java 对象之间的双向转换（DataConverter）

这些工具类覆盖智能电表通信中常见的地址处理、数据编码、类型判断与协议层数据交换场景。文档既提供高层说明，也给出代码级结构与流程图，帮助不同技术背景的读者快速上手。

## 项目结构
本次文档关注如下源码路径：
- org.openmuc.jdlms：顶层工具类 ObisCode、HexConverter
- org.openmuc.jdlms.datatypes：通用数据对象 DataObject
- org.openmuc.jdlms.internal：内部数据转换器 DataConverter

```mermaid
graph TB
    A["org.openmuc.jdlms"] --> B["ObisCode<br/>OBIS 码解析与格式化"]
    A --> C["HexConverter<br/>十六进制转换工具"]
    D["org.openmuc.jdlms.datatypes"] --> E["DataObject<br/>通用数据对象封装"]
    F["org.openmuc.jdlms.internal"] --> G["DataConverter<br/>PDU 与 DataObject 互转"]
    B -.-> E
    C -.-> E
    E -.-> G
```

图示来源
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [HexConverter.java:1-174](file://src/main/java/org/openmuc/jdlms/HexConverter.java#L1-L174)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

章节来源
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [HexConverter.java:1-174](file://src/main/java/org/openmuc/jdlms/HexConverter.java#L1-L174)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

## 核心组件
- ObisCode：不可变 OBIS 码对象，支持多种构造方式、格式输出、字节访问与比较哈希。
- HexConverter：无状态静态工具类，提供十六进制字符串与字节数组的相互转换、格式化输出等。
- DataObject：统一的 COSEM 数据类型容器，包含布尔、数值、字符串、时间、结构体、数组、紧凑数组等类型。
- DataConverter：将 COSEM ASN.1/AXDR 表示的 Data PDU 与 DataObject 进行双向转换，并负责复杂类型（结构体、数组、紧凑数组）的递归处理。

章节来源
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [HexConverter.java:1-174](file://src/main/java/org/openmuc/jdlms/HexConverter.java#L1-L174)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

## 架构总览
jDLMS 工具链围绕“地址—数据—协议”三要素展开：
- ObisCode 负责设备属性的 OBIS 地址语义；
- DataObject 抽象上层业务数据的统一表示；
- DataConverter 桥接 DataObject 与底层 ASN.1/AXDR 编码的 Data PDU；
- HexConverter 为调试、日志与序列化提供辅助。

```mermaid
sequenceDiagram
    participant App as "应用层"
    participant OC as "ObisCode"
    participant DO as "DataObject"
    participant DC as "DataConverter"
    participant PDU as "ASN.1/AXDR Data PDU"

    App->>OC: 创建或解析 OBIS 地址
    App->>DO: 构建业务数据对象
    App->>DC: convertDataObjectToData(DataObject)
    DC->>PDU: 生成编码后的 Data PDU
    PDU-->>DC: 返回 PDU
    DC-->>App: 返回 Data PDU

    App->>DC: convertDataToDataObject(PDU)
    DC->>DO: 生成 DataObject
    DO-->>App: 返回业务数据对象
```

图示来源
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)

## 详细组件分析

### ObisCode：OBIS 码解析与格式化
- 设计要点
  - 不可变对象，内部以 6 字节存储。
  - 支持多构造函数：按字节构造、按点分十进制字符串构造、按标准 OBIS 短格式字符串构造。
  - 提供 medium、channel 等语义访问器，以及多种格式化方法：短格式、十六进制、点分十进制。
  - 内置 Medium 枚举，映射介质类型。
- 关键行为
  - 短格式 OBIS：形如 “a-b:c.d.e*f”，字段缺失时做合理默认（例如 f 缺失视为 255）。
  - 校验：所有字节范围在 [0,255]，长度固定为 6。
  - equals/hashCode 基于字节数组内容。
- 复杂度
  - 解析正则匹配 O(1)（输入长度固定），格式化 O(1)。
  - 空间占用固定 6 字节。

```mermaid
classDiagram
    class ObisCode {
        -byte[] bytes
        +ObisCode(int,int,int,int,int,int)
        +ObisCode(String)
        +ObisCode(byte[])
        +medium() Medium
        +channel() int
        +asShortObisCodeString() String
        +asHexCodeString() String
        +bytes() byte[]
        +asDecimalString() String
        +toString() String
        +equals(Object) boolean
        +hashCode() int
    }
    class Medium {
        <<enumeration>>
        ABSTRACT
        ELECTRICITY
        HEAT_COST_ALLOCATOR
        COOLING
        HEAT
        GAS
        COLD_WATER
        HOT_WATER
        RESERVED
    }
    ObisCode --> Medium : "解析介质"
```

图示来源
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)

章节来源
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)

### HexConverter：十六进制转换工具
- 设计要点
  - 纯静态工具类，无实例化入口。
  - 提供 toHexString / appendHexString 带格式化（每 8 字节空格、每 16 字节换行）。
  - 提供 toShortHexString / appendShortHexString 紧凑十六进制输出（无前缀）。
  - fromShortHexString 将偶数长度十六进制字符串解析为字节数组。
- 关键行为
  - 校验：空串、奇数长度会抛出异常。
  - 字符集：仅允许 0-9、A-F。
- 复杂度
  - 转换 O(n)，n 为字节数。
  - 内存分配与 StringBuilder 复用策略影响 GC 压力。

```mermaid
flowchart TD
    Start(["调用 fromShortHexString"]) --> Validate["校验字符串非空且长度为偶数"]
    Validate --> Valid{"合法?"}
    Valid -->|否| ThrowErr["抛出 NumberFormatException"]
    Valid -->|是| Loop["逐两位解析十六进制"]
    Loop --> Build["组装字节数组"]
    Build --> Return["返回字节数组"]
```

图示来源
- [HexConverter.java:1-174](file://src/main/java/org/openmuc/jdlms/HexConverter.java#L1-L174)

章节来源
- [HexConverter.java:1-174](file://src/main/java/org/openmuc/jdlms/HexConverter.java#L1-L174)

### DataObject：通用数据对象封装
- 设计要点
  - 通过 Type 枚举标记具体 COSEM 类型，value 为对应 Java 值。
  - 工厂方法集中创建：布尔、数值（有符号/无符号、8/16/32/64）、浮点（32/64）、BCD、字符串（OCTET/VISIBLE/UTF8）、时间（DATE/TIME/DATE_TIME）、位串、结构体、数组、紧凑数组、NULL。
  - 类型检查：isNumber/isByteArray/isBoolean/isComplex/isCosemDateFormat/isNull 等便捷方法。
  - toString 提供层级化可视化输出，便于调试。
- 类型映射与约束
  - 数值类型含 INTEGER、LONG_INTEGER、DOUBLE_LONG、UNSIGNED、LONG_UNSIGNED、DOUBLE_LONG_UNSIGNED、LONG64、LONG64_UNSIGNED、ENUMERATE、FLOAT32、FLOAT64、BCD。
  - 字符串类型含 OCTET_STRING、VISIBLE_STRING、UTF8_STRING。
  - 复合类型含 ARRAY、STRUCTURE、COMPACT_ARRAY。
  - 时间类型含 DATE_TIME、DATE、TIME。
  - 特殊类型 NULL_DATA、BIT_STRING、BOOLEAN、DONT_CARE。
- 复杂度
  - 构造 O(1)；复杂类型的 toString 遍历子元素，最坏 O(k)（k 为元素总数）。

```mermaid
classDiagram
    class DataObject {
        -Object value
        -Type type
        +newNullData() DataObject
        +newArrayData(List~DataObject~) DataObject
        +newCompactArrayData(CompactArray) DataObject
        +newStructureData(List~DataObject~) DataObject
        +newStructureData(DataObject...) DataObject
        +newBoolData(boolean) DataObject
        +newBitStringData(BitString) DataObject
        +newInteger32Data(int) DataObject
        +newUInteger32Data(long) DataObject
        +newOctetStringData(byte[]) DataObject
        +newVisibleStringData(byte[]) DataObject
        +newUtf8StringData(byte[]) DataObject
        +newBcdData(byte) DataObject
        +newInteger8Data(byte) DataObject
        +newUInteger8Data(short) DataObject
        +newInteger16Data(short) DataObject
        +newUInteger16Data(int) DataObject
        +newInteger64Data(long) DataObject
        +newUInteger64Data(long) DataObject
        +newEnumerateData(int) DataObject
        +newFloat32Data(float) DataObject
        +newFloat64Data(double) DataObject
        +newDateTimeData(CosemDateTime) DataObject
        +newDateData(CosemDate) DataObject
        +newTimeData(CosemTime) DataObject
        +getType() Type
        +getValue() T
        +getRawValue() Object
        +isBitString() boolean
        +isNumber() boolean
        +isComplex() boolean
        +isByteArray() boolean
        +isBoolean() boolean
        +isCosemDateFormat() boolean
        +isNull() boolean
        +toString() String
    }
    class Type {
        <<enumeration>>
        NULL_DATA
        ARRAY
        STRUCTURE
        BOOLEAN
        BIT_STRING
        DOUBLE_LONG
        DOUBLE_LONG_UNSIGNED
        OCTET_STRING
        UTF8_STRING
        VISIBLE_STRING
        BCD
        INTEGER
        LONG_INTEGER
        UNSIGNED
        LONG_UNSIGNED
        COMPACT_ARRAY
        LONG64
        LONG64_UNSIGNED
        ENUMERATE
        FLOAT32
        FLOAT64
        DATE_TIME
        DATE
        TIME
        DONT_CARE
    }
    DataObject --> Type : "标记类型"
```

图示来源
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)

章节来源
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)

### DataConverter：DLMS 数据格式与 Java 对象互转
- 设计要点
  - 两个主入口：
    - convertDataToDataObject(Data pdu)：从 ASN.1/AXDR Data PDU 解码为 DataObject。
    - convertDataObjectToData(DataObject data)：将 DataObject 编码为 Data PDU。
  - 对复杂类型（ARRAY、STRUCTURE、COMPACT_ARRAY）递归处理，并结合 TypeDescription/TypeDesc 完成紧凑数组的类型描述转换。
  - 将事件通知 PDU 转换为 EventNotification，并使用 ObisCode 解析属性实例 ID。
- 主要映射
  - 简单类型：BOOL、INTEGER、LONG_INTEGER、UNSIGNED、LONG_UNSIGNED、LONG64、LONG64_UNSIGNED、FLOAT32、FLOAT64、BCD、ENUMERATE、OCTET_STRING、VISIBLE_STRING、UTF8_STRING、DATE_TIME、DATE、TIME、BIT_STRING、NULL_DATA、DONT_CARE。
  - 复合类型：ARRAY、STRUCTURE、COMPACT_ARRAY。
- 错误处理
  - 未知类型抛出 IllegalPametrizationError 或 IllegalArgumentException。
- 复杂度
  - 线性遍历数据结构，O(n)；紧凑数组额外涉及类型描述转换，仍近似线性。

```mermaid
flowchart TD
    Start(["convertDataObjectToData"]) --> CheckNull{"是否为 null 或 DONT_CARE?"}
    CheckNull -->|是| SetNull["设置 null_data"]
    CheckNull -->|否| CheckFormat{"是否 CosemDateFormat?"}
    CheckFormat -->|是| EncodeFormat["编码为 octet_string"]
    CheckFormat -->|否| CheckNumber{"是否 number?"}
    CheckNumber -->|是| EncodeNumber["根据 Type 选择整数/浮点/枚举/BCD 编码"]
    CheckNumber -->|否| CheckBytes{"是否 byte[]?"}
    CheckBytes -->|是| EncodeBytes["根据 Type 选择 OCTET/VISIBLE/UTF8 编码"]
    CheckBytes -->|否| CheckBit{"是否 BitString?"}
    CheckBit -->|是| EncodeBit["编码为 bit_string"]
    CheckBit -->|否| CheckBool{"是否 Boolean?"}
    CheckBool -->|是| EncodeBool["编码为 bool"]
    CheckBool -->|否| CheckComplex{"是否 complex?"}
    CheckComplex -->|是| EncodeComplex["结构体/数组/紧凑数组递归编码"]
    CheckComplex -->|否| End(["返回 Data"])
    SetNull --> End
    EncodeFormat --> End
    EncodeNumber --> End
    EncodeBytes --> End
    EncodeBit --> End
    EncodeBool --> End
    EncodeComplex --> End
```

图示来源
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

章节来源
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

## 依赖关系分析
- ObisCode 独立于其他工具类，仅提供地址语义与格式化。
- DataObject 依赖同包下的 COSEM 类型（BitString、CompactArray、CosemDate/CosemDateTime/CosemTime）。
- DataConverter 依赖：
  - DataObject 及其 Type 枚举
  - ASN.1/AXDR 生成的类型（Axdr*、cosem.Data 等）
  - ObisCode（用于事件通知中的实例地址）
- HexConverter 被广泛用作调试与序列化辅助，不引入业务耦合。

```mermaid
graph LR
    OC["ObisCode"] -->|事件通知解析| DC["DataConverter"]
    DO["DataObject"] -->|类型与值| DC
    DC -->|编码/解码| PDU["ASN.1/AXDR Data PDU"]
    HC["HexConverter"] -.->|调试/日志| DC
```

图示来源
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [HexConverter.java:1-174](file://src/main/java/org/openmuc/jdlms/HexConverter.java#L1-L174)

章节来源
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [HexConverter.java:1-174](file://src/main/java/org/openmuc/jdlms/HexConverter.java#L1-L174)

## 性能与使用建议
- 避免频繁创建临时字符串
  - 优先使用 appendHexString/appendShortHexString 向 StringBuilder 追加，减少中间对象。
- 批量十六进制转换
  - 使用 toHexString(bytes, offset, length) 指定区间，避免不必要拷贝。
- DataObject 构建
  - 尽量使用工厂方法，确保类型正确；对数值型构造器注意范围校验。
- DataConverter 转换
  - 对大型结构体/数组，注意 toString 的递归开销；生产环境建议使用更轻量的日志格式。
- OBIS 解析
  - 标准短格式字符串解析由正则完成，适合少量地址；高频场景可考虑缓存结果。

[本节为通用指导，不直接分析具体文件]

## 故障排查指南
- OBIS 码相关
  - 构造参数越界：单个字节不在 [0,255] 将抛出非法参数异常。
  - 短格式 OBIS 不匹配：非预期格式将抛出非法参数异常。
  - 字节数组长度不为 6：抛出非法参数异常。
- 十六进制转换
  - 奇数长度或空串传入 fromShortHexString：抛出 NumberFormatException。
  - 非法十六进制字符：抛出 NumberFormatException。
- DataObject 类型检查
  - 取值时使用 getValue() 但类型不匹配：可能抛出 ClassCastException，应先 getType()/isXxx() 检查。
  - 数值型构造器的范围校验失败：抛出非法参数异常（如 Unsigned8/Unsigned16/Unsigned32/Unsigned64/Enumeration）。
- DataConverter 转换
  - 未知类型：抛出 IllegalPametrizationError 或 IllegalArgumentException。
  - 紧凑数组类型描述不匹配：需检查 TypeDescription/TypeDesc 是否与数据一致。

章节来源
- [ObisCode.java:1-255](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L255)
- [HexConverter.java:1-174](file://src/main/java/org/openmuc/jdlms/HexConverter.java#L1-L174)
- [DataObject.java:1-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L815)
- [DataConverter.java:1-472](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L472)

## 结论
ObisCode、HexConverter、DataObject 与 DataConverter 共同构成 jDLMS 的工具链基础：
- ObisCode 提供稳定可靠的 OBIS 地址语义；
- HexConverter 提供高效的十六进制处理能力；
- DataObject 统一了 COSEM 数据类型表达；
- DataConverter 完成与协议层的无缝对接。

在实际工程中，建议先使用 ObisCode 定位资源，再以 DataObject 组织数据，最后通过 DataConverter 完成与 DLMS PDU 的转换；HexConverter 用于日志与调试。

[本节为总结性内容，不直接分析具体文件]

## 附录：常见用法与最佳实践
- OBIS 码处理
  - 从标准短格式字符串创建：使用 ObisCode(String) 解析 “a-b:c.d.e*f”。
  - 获取介质与通道：调用 medium()、channel()。
  - 输出多种格式：asShortObisCodeString()、asHexCodeString()、asDecimalString()。
  - 相等性与哈希：直接使用 equals/hashCode，无需手动比较字节数组。
- 十六进制转换
  - 打印带格式的十六进制：toHexString(bytes) 或 appendHexString(...)。
  - 紧凑十六进制：toShortHexString(bytes) 或 appendShortHexString(...)。
  - 解析十六进制字符串：fromShortHexString(hexStr)，注意偶数长度与合法字符。
- 数据对象构建与检查
  - 优先使用 newXxxData 工厂方法创建 DataObject。
  - 类型判断：isNumber/isByteArray/isBoolean/isComplex/isCosemDateFormat/isNull。
  - 安全取值：先 getType()/isXxx()，再 getValue()。
- 数据格式转换
  - DataObject -> PDU：DataConverter.convertDataObjectToData(data)。
  - PDU -> DataObject：DataConverter.convertDataToDataObject(pdu)。
  - 事件通知：DataConverter.convertNotiReqToNotification(pdu)，自动解析 ObisCode。

[本节为实践指引，不直接分析具体文件]