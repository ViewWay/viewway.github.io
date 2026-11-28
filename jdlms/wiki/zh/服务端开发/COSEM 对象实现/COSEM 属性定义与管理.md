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

# COSEM 属性定义与管理

<cite>
**本文引用的文件**   
- [CosemAttribute.java](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java)
- [AttributeAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java)
- [DataObject.java](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java)
- [SelectiveAccessDescription.java](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java)
- [Selective_Access_Descriptor.java](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java)
- [DataConverter.java](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [ServerBuilder.java](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java)
- [AttributeAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java)
- [GetRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java)
- [SetRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java)
- [WriteRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java)
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件总览](#核心组件总览)
4. [架构与数据流概览](#架构与数据流概览)
5. [注解 @CosemAttribute 详解](#注解-cosemattribute-详解)
6. [访问控制机制 accessMode](#访问控制机制-accessmode)
7. [数据类型约束 type 与 DataObject.Type](#数据类型约束-type-与-dataobjecttype)
8. [选择性访问 selector](#选择性访问-selector)
9. [属性 getter/setter 编写规范](#属性-gettersetter-编写规范)
10. [序列化与反序列化机制](#序列化与反序列化机制)
11. [复杂数据类型处理与错误恢复](#复杂数据类型处理与错误恢复)
12. [依赖关系分析](#依赖关系分析)
13. [性能考量与优化建议](#性能考量与优化建议)
14. [故障排查指南](#故障排查指南)
15. [结论](#结论)

## 引言
本文面向使用 jDLMS 的 COSEM 服务端开发者，系统说明如何基于注解和运行时基础设施定义、管理并访问 COSEM 属性。重点覆盖：
- @CosemAttribute 注解的 id、accessMode、type、selector 配置语义
- 属性访问控制（只读、读写、认证访问）的实现路径
- 类型约束与验证规则
- 选择性访问的分块与过滤机制
- getter/setter 方法签名规范与异常模型
- 数据在 DataObject、ASN.1 PDU、字节流之间的转换机制
- 数组、结构体等复杂类型的处理策略与错误恢复

## 项目结构定位
COSEM 属性定义与管理系统主要分布在以下位置：
- 注解与枚举定义：`src/main/java-server/org/openmuc/jdlms/CosemAttribute.java`、`src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java`
- 通用数据类型封装：`src/main/java/org/openmuc/jdlms/datatypes/DataObject.java`
- 选择性访问描述对象：`src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java`
- 属性反射装配与访问器：`src/main/java-server/org/openmuc/jdlms/ServerBuilder.java`、`src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java`
- 属性注册、校验与调用入口：`src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java`
- 协议层选择性访问解析：`GetRequestProcessor.java`、`SetRequestProcessor.java`、`WriteRequestProcessor.java`
- 类型到 ASN.1 编解码：`src/main/java/org/openmuc/jdlms/internal/DataConverter.java`
- 网络对象描述中使用的示例属性：`AssociationLnClass.java`

```mermaid
graph TB
    A["注解定义<br/>@CosemAttribute"] --> B["服务器构建器<br/>ServerBuilder"]
    B --> C["属性访问器接口与实现<br/>AttributeAccessor"]
    C --> D["属性目录与调用入口<br/>DataDirectoryImpl"]
    D --> E["协议处理器<br/>Get/Set/WriteRequestProcessor"]
    E --> F["选择性访问描述<br/>SelectiveAccessDescription"]
    D --> G["数据转换器<br/>DataConverter"]
    G --> H["数据对象<br/>DataObject"]
    E --> I["ASN.1 选择性访问描述符<br/>Selective_Access_Descriptor"]
```

**图表来源**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [ServerBuilder.java:620-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L905)
- [AttributeAccessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L1-L200)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [GetRequestProcessor.java:279-285](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L279-L285)
- [SetRequestProcessor.java:221-227](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L221-L227)
- [WriteRequestProcessor.java:225-234](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L225-L234)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [Selective_Access_Descriptor.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L1-L99)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)

**章节来源**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [ServerBuilder.java:620-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L905)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)

## 核心组件总览
- `@CosemAttribute`：声明 COSEM 属性，指定 id、访问模式、数据类型、选择性访问选择器。
- `AttributeAccessMode`：枚举属性访问限制，包括无访问、只读、写仅、读写、认证访问变体。
- `DataObject`：统一的数据容器，内部维护值和 `Type` 枚举，提供构造器、验证、字符串化。
- `SelectiveAccessDescription`：客户端选择性访问参数，包含选择器索引和过滤参数。
- `ServerBuilder`：扫描类字段和方法，装配 `AttributeAccessor`，校验注解与方法签名。
- `AttributeAccessor`：抽象属性访问接口，提供字段直接访问与反射方法调用的多种实现。
- `DataDirectoryImpl`：属性查找、写入前校验（访问模式 + 类型匹配）、调用 setter。
- `GetRequestProcessor/SetRequestProcessor/WriteRequestProcessor`：从 COSEM PDU 解析选择性访问描述，并注入到属性访问流程。
- `DataConverter`：在 `DataObject` 与 ASN.1 COSEM PDU 之间进行双向转换。

**章节来源**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [AttributeAccessMode.java:1-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L1-L46)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [ServerBuilder.java:620-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L905)
- [AttributeAccessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L1-L200)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [GetRequestProcessor.java:279-285](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L279-L285)
- [SetRequestProcessor.java:221-227](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L221-L227)
- [WriteRequestProcessor.java:225-234](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L225-L234)
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)

## 架构与数据流概览
COSEM 属性访问的整体流程如下：
1. 客户端发起 GET/SET/WRITE 请求。
2. 协议处理器从 PDU 中解析出属性地址和可选的选择性访问描述。
3. 属性目录根据逻辑设备 ID 和属性 ID 找到属性访问器。
4. 设置阶段先执行访问模式与类型校验；获取阶段返回当前值。
5. 访问器通过字段或反射方法调用业务对象的 getter/setter。
6. 数据在业务对象与 `DataObject` 之间传递；最终由 `DataConverter` 完成 ASN.1 编解码。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Proc as "协议处理器"
    participant Dir as "属性目录"
    participant Acc as "属性访问器"
    participant Obj as "业务对象"
    participant Conv as "数据转换器"

    Client->>Proc: "GET/SET 请求"
    Proc->>Proc: "解析选择性访问描述"
    Proc->>Dir: "按逻辑设备ID+属性ID查找"
    Dir->>Acc: "调用 get()/set()"
    Acc->>Obj: "反射调用 getter/setter"
    Obj-->>Acc: "DataObject 或原始值"
    Acc-->>Dir: "DataObject"
    Dir-->>Proc: "成功或访问拒绝码"
    Proc->>Conv: "如需序列化为PDU则转换"
    Conv-->>Client: "响应数据"
```

**图表来源**
- [GetRequestProcessor.java:279-285](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L279-L285)
- [SetRequestProcessor.java:221-227](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L221-L227)
- [DataDirectoryImpl.java:120-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L120-L200)
- [AttributeAccessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L1-L200)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)

**章节来源**
- [GetRequestProcessor.java:279-285](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L279-L285)
- [SetRequestProcessor.java:221-227](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L221-L227)
- [DataDirectoryImpl.java:120-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L120-L200)

## 注解 @CosemAttribute 详解
`@CosemAttribute` 用于声明 COSEM 属性，要求字段类型为 `DataObject`，并通过可选的 getter/setter 方法扩展访问行为。其关键属性如下：

| 属性 | 类型 | 默认值 | 语义与约束 |
|---|---|---|---|
| `id` | `byte` | 无默认值 | 属性编号。文档明确说明“属性 ID 必须大于 1”，ID=1 为系统保留（逻辑名/OBIS 码）。同一类内不允许重复 id。 |
| `accessMode` | `AttributeAccessMode` | `READ_AND_WRITE` | 访问控制模式，支持无访问、只读、写仅、读写、认证访问变体。 |
| `type` | `DataObject.Type` | `DONT_CARE` | 数据类型约束。若客户端写入类型不匹配，服务器拒绝写入。 |
| `selector` | `int[]` | `{}` | 选择性访问选择器列表，启用后需配合带 `SelectiveAccessDescription` 参数的 getter/setter。 |

### id 唯一性与保留属性 ID=1
- 注解文档指出：同类中“模糊的属性 ID 不被允许”，即重复 id 会触发参数非法错误。
- 同时强调：属性 ID 1 被系统保留，因此用户自定义属性必须使用大于 1 的 id。

**章节来源**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [ServerBuilder.java:620-650](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L650)

## 访问控制机制 accessMode
`AttributeAccessMode` 定义了 COSEM 属性的访问权限：
- `NO_ACCESS`：禁止访问。
- `READ_ONLY`：只读。
- `WRITE_ONLY`：仅可写。
- `READ_AND_WRITE`：可读可写。
- `AUTHENTICATED_READ_ONLY`：认证后只读。
- `AUTHENTICATED_WRITE_ONLY`：认证后仅写。
- `AUTHENTICATED_READ_AND_WRITE`：认证后可读写。

### 运行时校验位置
- **写入阶段**：`DataDirectoryImpl.checkSetAccess` 会根据 `accessMode` 判断是否允许写入，并在需要时检查安全策略是否已认证。
- **构建阶段**：`ServerBuilder.buildAttributeAccessor` 根据 `accessMode` 决定是否需要发现 getter/setter，以及选择性访问方法是否存在。

```mermaid
flowchart TD
    Start(["写入请求"]) --> CheckMode["检查 accessMode"]
    CheckMode --> ReadOnly{"READ_ONLY 或 NO_ACCESS?"}
    ReadOnly -->|是| Deny["拒绝访问"]
    ReadOnly -->|否| AuthCheck{"需要认证且未认证?"}
    AuthCheck -->|是| Deny
    AuthCheck -->|否| TypeCheck["检查 type 是否匹配"]
    TypeCheck --> TypeMatch{"类型匹配?"}
    TypeMatch -->|否| TypeMismatch["类型不匹配"]
    TypeMatch -->|是| InvokeSetter["调用 setter"]
    InvokeSetter --> End(["完成"])
    Deny --> End
    TypeMismatch --> End
```

**图表来源**
- [DataDirectoryImpl.java:160-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L160-L200)

**章节来源**
- [AttributeAccessMode.java:1-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L1-L46)
- [DataDirectoryImpl.java:160-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L160-L200)
- [ServerBuilder.java:620-700](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L700)

## 数据类型约束 type 与 DataObject.Type
`DataObject.Type` 是 COSEM 数据类型的集中枚举，涵盖：
- 基础类型：布尔、整数（8/16/32/64）、无符号整数、浮点（32/64）、BCD、枚举。
- 字符串：八位字节串、可见字符串、UTF-8 字符串。
- 复合类型：数组、结构体、紧凑数组。
- 时间类型：日期、时间、日期时间。
- 特殊类型：空数据、不确定类型。

### 类型验证规则
- `DataObject` 工厂方法对数值范围进行严格校验，例如无符号整型、枚举范围越界会抛出参数非法异常。
- 数组元素类型必须一致，否则创建数组时会抛错。
- `DataConverter` 在将 `DataObject` 转换为 ASN.1 PDU 时，依据目标 `type` 将数值、字节串、复合结构映射到对应 ASN.1 类型；若类型不支持或参数错误，会抛出非法参数或参数化错误。

```mermaid
classDiagram
    class DataObject {
        -Object value
        -Type type
        +newNullData()
        +newArrayData(List~DataObject~)
        +newStructureData(List~DataObject~)
        +newBoolData(boolean)
        +newInteger32Data(int)
        +newUInteger32Data(long)
        +newOctetStringData(byte[])
        +newEnumerateData(int)
        +newFloat32Data(float)
        +newFloat64Data(double)
        +newDateTimeData(...)
        +newDateData(...)
        +newTimeData(...)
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

    DataObject --> Type : "持有"
```

**图表来源**
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataObject.java:600-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L600-L815)

**章节来源**
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataObject.java:600-815](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L600-L815)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)

## 选择性访问 selector
选择性访问允许客户端在读取或写入属性时指定子集、分块或过滤条件。

### 配置与契约
- 在 `@CosemAttribute(selector = {...})` 中列出允许的 selector 值。
- 当 selector 非空时，getter/setter 必须接受 `SelectiveAccessDescription` 作为参数，可选地再接受连接标识。
- 构建阶段会校验方法签名是否符合选择性访问约定。

### 运行时流程
- 协议处理器从 COSEM PDU 的 `Selective_Access_Descriptor` 中提取 `access_selector` 与 `access_parameters`，构造 `SelectiveAccessDescription`。
- 属性访问器将该描述传递给业务 getter/setter。
- 业务对象根据 selector 返回分块数据或应用过滤逻辑。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Proto as "协议处理器"
    participant SelDesc as "SelectiveAccessDescription"
    participant Accessor as "属性访问器"
    participant Business as "业务 getter/setter"

    Client->>Proto: "请求携带 Selective_Access_Descriptor"
    Proto->>SelDesc: "解析 selector 与 parameter"
    Proto->>Accessor: "get/set(..., SelectiveAccessDescription)"
    Accessor->>Business: "传入 SelectiveAccessDescription"
    Business-->>Accessor: "按 selector 返回数据"
    Accessor-->>Proto: "结果"
```

**图表来源**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [Selective_Access_Descriptor.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L1-L99)
- [GetRequestProcessor.java:279-285](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L279-L285)
- [SetRequestProcessor.java:221-227](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L221-L227)
- [WriteRequestProcessor.java:225-234](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L225-L234)
- [ServerBuilder.java:820-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L820-L905)

**章节来源**
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [Selective_Access_Descriptor.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L1-L99)
- [GetRequestProcessor.java:279-285](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/GetRequestProcessor.java#L279-L285)
- [SetRequestProcessor.java:221-227](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/SetRequestProcessor.java#L221-L227)
- [WriteRequestProcessor.java:225-234](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L225-L234)
- [ServerBuilder.java:820-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L820-L905)

## 属性 getter/setter 编写规范
### 基本规则
- 字段必须为 `DataObject` 类型。
- getter 方法必须以 `get` 开头，返回 `DataObject`。
- setter 方法必须以 `set` 开头，返回 `void`，第一个参数为 `DataObject`。
- 当启用选择性访问时，getter/setter 必须接受 `SelectiveAccessDescription`；可选择性地再接受连接标识（`Long` 或 `long`）。
- 自定义 getter/setter 只能抛出 `IllegalAttributeAccessException`，以向 COSEM 层传递访问结果码。

### 构建期校验
- `ServerBuilder.checkGetMethod` / `checkSetMethod` 校验返回值、参数数量与类型。
- 若声明了 selector，则强制要求存在带 `SelectiveAccessDescription` 的方法。
- 若访问模式为只读或写仅，则相应方法缺失会触发参数非法错误。

```mermaid
flowchart TD
    Scan["扫描类方法与字段"] --> Mode{"根据 accessMode 确定所需方法"}
    Mode --> GetOnly{"只读？"}
    Mode --> SetOnly{"写仅？"}
    Mode --> Both{"读写？"}
    GetOnly --> ValidateGet["校验 getter 签名"]
    SetOnly --> ValidateSet["校验 setter 签名"]
    Both --> ValidateBoth["校验 getter 与 setter 签名"]
    ValidateGet --> SelectorCheck{"是否声明 selector？"}
    ValidateSet --> SelectorCheck
    ValidateBoth --> SelectorCheck
    SelectorCheck -->|是| RequireSel["必须提供 SelectiveAccessDescription 参数"]
    SelectorCheck -->|否| BuildAccessor["生成 AttributeAccessor"]
    RequireSel --> BuildAccessor
    BuildAccessor --> Done["完成装配"]
```

**图表来源**
- [ServerBuilder.java:620-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L905)

**章节来源**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [ServerBuilder.java:620-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L905)

## 序列化与反序列化机制
`DataConverter` 负责在 `DataObject` 与 ASN.1 COSEM PDU 之间转换。

### 反序列化：PDU → DataObject
- 根据 PDU 的 choice 分支（数组、结构体、布尔、比特串、整数、浮点、字符串、枚举、时间等），递归构造 `DataObject`。
- 对紧凑数组，解析内容描述与字节数组，构造 `CompactArray`。
- 对未知或空数据，返回空数据对象。

### 序列化：DataObject → PDU
- 根据 `DataObject.getType()` 与目标 `type` 分支，将数值、字节串、布尔、比特串、数组、结构体、紧凑数组编码为对应 ASN.1 类型。
- 对于 `CosemDateFormat`，根据目标类型映射为日期、时间或日期时间。
- 对不支持的类型或非法参数，抛出非法参数错误或参数化错误。

```mermaid
flowchart TD
    In["输入 DataObject"] --> Kind{"判断类型"}
    Kind --> Null{"空数据？"}
    Kind --> Number{"数值？"}
    Kind --> ByteArray{"字节串？"}
    Kind --> BitStr{"比特串？"}
    Kind --> Bool{"布尔？"}
    Kind --> Complex{"复合类型？"}
    Null --> OutNull["输出 null_data/dont_care"]
    Number --> NumMap["映射到整数/浮点/枚举等"]
    ByteArray --> StrMap["映射到 octet/visible/utf8"]
    BitStr --> BitOut["输出 bit_string"]
    Bool --> BoolOut["输出 bool"]
    Complex --> CompMap["数组/结构体/紧凑数组"]
    NumMap --> Out["输出 ASN.1 Data"]
    StrMap --> Out
    BitOut --> Out
    BoolOut --> Out
    CompMap --> Out
```

**图表来源**
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)

**章节来源**
- [DataConverter.java:1-200](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L1-L200)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)

## 复杂数据类型处理与错误恢复
### 数组与结构体
- 数组：`DataObject.newArrayData` 要求所有元素类型一致，否则抛参数非法异常。
- 结构体：`DataObject.newStructureData` 接受 `List<DataObject>` 或可变参数，保持顺序与类型。
- 紧凑数组：`DataObject.newCompactArrayData` 与 `CompactArray` 配合，通过类型描述与字节内容表示紧凑序列。

### 序列化中的复杂类型
- `convertComplexToPduData` 区分紧凑数组与普通数组/结构体：
  - 紧凑数组：根据类型描述生成 `TypeDescription`，并将字节内容包装为 `AxdrOctetString`。
  - 普通数组/结构体：遍历元素，递归调用 `convertDataObjectToData`。

### 错误恢复
- 构建期：字段 id 冲突、方法签名错误、缺少必要方法、selector 参数缺失，均抛出 `IllegalPametrizationError`。
- 运行期：
  - 访问模式不满足或类型不匹配：抛出 `IllegalAttributeAccessException`，附带 `AccessResultCode`。
  - 编解码类型不支持或参数非法：抛出 `IllegalArgumentException` 或 `IllegalPametrizationError`。
- 业务层：在自定义 getter/setter 中进行数据验证，若失败则抛出 `IllegalAttributeAccessException`，由框架转为 COSEM 访问结果码。

```mermaid
flowchart TD
    Start(["复杂数据写入"]) --> ValidateArray["校验数组元素类型一致性"]
    ValidateArray --> Valid{"一致？"}
    Valid -->|否| ArrayErr["抛参数非法异常"]
    Valid -->|是| Convert["转换为 ASN.1 Data"]
    Convert --> TypeSwitch{"类型分支"}
    TypeSwitch --> Compact["紧凑数组"]
    TypeSwitch --> Struct["结构体"]
    TypeSwitch --> Arr["数组"]
    Compact --> Encode["编码类型描述与字节内容"]
    Struct --> Encode
    Arr --> Encode
    Encode --> Success["成功"]
    ArrayErr --> Error["错误恢复"]
```

**图表来源**
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)

**章节来源**
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)

## 依赖关系分析
COSEM 属性系统的依赖关系呈现“注解驱动 + 反射装配 + 协议解析 + 数据转换”的层次结构：

```mermaid
graph LR
    CA["@CosemAttribute"] --> SB["ServerBuilder"]
    AA["AttributeAccessMode"] --> SB
    DO["DataObject"] --> DC["DataConverter"]
    SAD["SelectiveAccessDescription"] --> PR["协议处理器"]
    PR --> DIR["DataDirectoryImpl"]
    DIR --> ACC["AttributeAccessor"]
    ACC --> OBJ["业务对象"]
    PR --> SADes["Selective_Access_Descriptor"]
```

**图表来源**
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [AttributeAccessMode.java:1-46](file://src/main/java-server/org/openmuc/jdlms/AttributeAccessMode.java#L1-L46)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [Selective_Access_Descriptor.java:1-99](file://src/main/java-gen/org/openmuc/jdlms/internal/asn1/cosem/Selective_Access_Descriptor.java#L1-L99)
- [ServerBuilder.java:620-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L905)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [AttributeAccessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L1-L200)

**章节来源**
- [ServerBuilder.java:620-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L905)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [AttributeAccessor.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/AttributeAccessor.java#L1-L200)

## 性能考量与优化建议
- 反射开销：属性访问器在启动期通过 `ServerBuilder` 缓存反射方法，避免每次请求都反射。生产环境应确保类定义稳定，减少动态变更。
- 数据复制：`DataObject` 对字节数组通常进行克隆，防止外部修改影响内部状态。在大对象场景下，应考虑复用缓冲区或使用紧凑数组。
- 类型推断：`DataConverter` 根据 `DataObject.Type` 分支处理，尽量避免频繁创建临时对象，优先复用 ByteBuffer 与 ASN.1 类型实例。
- 选择性访问：合理设计 selector，避免在服务端做大量过滤；必要时在业务层预计算分块结果。
- 并发安全：`DataDirectoryImpl` 对部分操作加锁；在高并发场景中，注意属性值的线程安全性。

[本节为一般性指导，不直接分析具体文件]

## 故障排查指南
### 常见问题
- “属性 ID 重复”：检查 `@CosemAttribute(id)` 在同一类中是否重复。
- “必须提供 getter/setter”：确认 `accessMode` 与 selector 对应的 getter/setter 是否存在且签名正确。
- “第二个参数必须是 SelectiveAccessDescription”：启用 selector 后，getter/setter 必须包含该参数。
- “类型不匹配”：检查 `@CosemAttribute(type)` 与写入的 `DataObject.getType()` 是否一致。
- “访问被拒绝”：检查 `accessMode` 与安全策略是否满足认证要求。

### 错误类型与位置
- `IllegalPametrizationError`：注解与方法签名校验失败。
- `IllegalAttributeAccessException`：运行时访问控制或业务验证失败。
- `IllegalArgumentException` / `IllegalPametrizationError`：数据构造或编解码参数非法。

**章节来源**
- [ServerBuilder.java:620-905](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L620-L905)
- [DataDirectoryImpl.java:160-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L160-L200)
- [DataObject.java:1-200](file://src/main/java/org/openmuc/jdlms/datatypes/DataObject.java#L1-L200)
- [DataConverter.java:201-484](file://src/main/java/org/openmuc/jdlms/internal/DataConverter.java#L201-L484)

## 结论
jDLMS 的 COSEM 属性系统通过注解驱动、反射装配与协议解析形成完整闭环：
- `@CosemAttribute` 定义属性元数据，约束 id、访问模式、类型与选择性访问。
- `ServerBuilder` 在启动期完成方法签名与访问能力校验。
- `DataDirectoryImpl` 在运行期执行访问控制与类型校验。
- `AttributeAccessor` 提供统一的属性访问抽象。
- `DataConverter` 保证 `DataObject` 与 ASN.1 PDU 的一致性与可靠性。

遵循本文规范编写属性与 getter/setter，并结合选择性访问与类型约束，可以在保证 COSEM 兼容性的同时，获得清晰、可维护、可扩展的属性管理能力。