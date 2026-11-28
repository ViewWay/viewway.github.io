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

# SCHC 配置映射与 DLMS 集成

<cite>
**本文引用的文件**   
- [SchcSetupConverter.java](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java)
- [SchcLpwanSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java)
- [SchcLpwanSetupAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java)
- [SchcSetupConverterTest.java](file://src/test/java/org/openmuc/jdlms/schc/config/SchcSetupConverterTest.java)
- [SchcLpwanSetupLinkageTest.java](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java)
- [PROTOCOL_COMPLIANCE.md](file://docs/PROTOCOL_COMPLIANCE.md)
</cite>

## 更新摘要
**变更内容**   
- 新增 `toCdRulesData` / `sampleCdRulesData` 序列化能力，将引擎上下文序列化为 Blue Book 4.16.2.1.2.3 `field_descriptor` 结构。
- 明确 `field_id_type` 的 18 个取值到 16 个 `FieldIdentifier` 的映射关系，并声明 IPv6 DevIID（7）与 AppIID（9）不可转换。
- 补充 field_id 6/8 + `field_length=128` 表示完整地址的工作方案，以及对应的测试用例。
- 扩展故障排查表与架构图，覆盖序列化方向、保留规则 id 校验及 16 行 Table 46 形状约束。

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

## 引言
本说明聚焦于 SCHC 配置映射能力：通过 `SchcSetupConverter` 把 Blue Book Ed.16 §4.16.2.1 DataObjects（`schc_cd_rules` / `schc_fr_param`）转换为 SCHC 压缩/分片引擎所需的上下文与规则；同时新增反向序列化能力，将引擎上下文写回 Blue Book 4.16.2.1.2.3 `field_descriptor` 结构。`SchcLpwanSetup` 在 DLMS IC 126 上暴露属性访问与桥接方法，使上层应用可以把 DLMS 配置双向桥接到 SCHC 引擎。文档同时覆盖协议约束、字段映射表、错误传播方式以及与现有 SCHC 引擎和测试用例的关系。

## 项目结构
本次新增与修改涉及三个主要层次：
- DLMS 接口层：IC 126 的属性枚举 `SchcLpwanSetupAttribute`，定义 logical_name、lpwan_reference、schc_cd_rules、schc_fr_param。
- 存储与桥接层：服务器端系统类 `SchcLpwanSetup`，保存并校验原始 DataObject，并提供 `toSchcContext()`、`toFrProfiles()`。
- 转换层：`SchcSetupConverter`，负责把 Blue Book 结构的 DataObject 解析为 SCHC 引擎对象，并把引擎上下文序列化回 Blue Book 结构。

```mermaid
graph TB
    subgraph "DLMS 接口层"
        Attr["SchcLpwanSetupAttribute<br/>属性枚举"]
    end

    subgraph "存储与桥接层"
        Setup["SchcLpwanSetup<br/>IC 126 实例"]
    end

    subgraph "转换层"
        Converter["SchcSetupConverter<br/>DataObject ↔ SCHC 引擎对象"]
    end

    subgraph "SCHC 引擎"
        Context["SchcContext / SchcRule / SchcFieldDescriptor"]
        FrProfile["SchcFrProfile / ReliabilityMode"]
    end

    Attr --> Setup
    Setup --> Converter
    Converter --> Context
    Converter --> FrProfile
```

**图示来源**
- [SchcLpwanSetupAttribute.java:35-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L35-L75)
- [SchcLpwanSetup.java:61-110](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L61-L110)
- [SchcSetupConverter.java:176-200](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L176-L200)

**章节来源**
- [SchcLpwanSetupAttribute.java:35-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L35-L75)
- [SchcLpwanSetup.java:61-110](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L61-L110)
- [SchcSetupConverter.java:176-200](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L176-L200)

## 核心组件
- `SchcLpwanSetupAttribute`：声明 IC 126 的四个属性，固定 class_id=126、version=0，并为逻辑名称、LPWAN 引用、CD 规则数组、FR 参数结构提供稳定访问入口。
- `SchcLpwanSetup`：实现 IC 126 的最小存储级对象，默认值遵循 Blue Book Ed.16 中未强制默认值的约定；对外暴露 `get/set` 方法以及两个关键桥接方法：
  - `toSchcContext()`：调用 `SchcSetupConverter.toContext(schcCdRules)`。
  - `toFrProfiles()`：计数 `rule_params` 后逐个调用 `SchcSetupConverter.toFrProfile(...)`。
- `SchcSetupConverter`：纯静态工具类，承担双向职责：
  - 解析 Blue Book DataObject 为 `SchcContext` + `List<SchcRule>` + `List<SchcFieldDescriptor>`。
  - 序列化 `SchcContext` 为 Blue Book `schc_cd_rules` 数组，包含每个规则的 7 元素 `field_descriptor`。
  - 生成 `List<SchcFrProfile>`，每个元素对应一个 fragmentation rule。

**章节来源**
- [SchcLpwanSetupAttribute.java:35-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L35-L75)
- [SchcLpwanSetup.java:86-160](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L86-L160)
- [SchcSetupConverter.java:176-200](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L176-L200)

## 架构总览
整体数据流从 DLMS 客户端设置的 DataObject 开始，经 `SchcLpwanSetup` 属性写入，再由转换器生成 SCHC 引擎可直接使用的对象；同时支持将引擎上下文序列化回 Blue Book 结构，用于配置导出或持久化。

```mermaid
sequenceDiagram
    participant Client as "DLMS 客户端"
    participant Setup as "SchcLpwanSetup"
    participant Converter as "SchcSetupConverter"
    participant Engine as "SCHC 引擎"

    Client->>Setup: "设置 schc_cd_rules / schc_fr_param"
    Note over Setup: "校验类型与结构尺寸"

    Client->>Setup: "toSchcContext()"
    Setup->>Converter: "toContext(schcCdRules)"
    Converter-->>Engine: "返回 SchcContext + SchcRule + FieldDescriptor"

    Client->>Setup: "toFrProfiles()"
    Setup->>Converter: "frRuleCount(...) / toFrProfile(...)"
    Converter-->>Engine: "返回 SchcFrProfile 列表"

    Client->>Converter: "toCdRulesData(context)"
    Converter-->>Client: "Blue Book schc_cd_rules 数组"
```

**图示来源**
- [SchcLpwanSetup.java:130-160](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L130-L160)
- [SchcSetupConverter.java:238-310](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L238-L310)
- [SchcSetupConverter.java:405-450](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L405-L450)

## 详细组件分析

### `SchcSetupConverter`：Blue Book DataObject 到 SCHC 引擎对象的映射与反向序列化
该类承担三项职责：
1. 将 `schc_cd_rules` 数组转换为 `SchcContext`，其中保留 rule id 0 作为非压缩回退规则。
2. 将 `schc_fr_param` 结构中的 `rule_params` 数组转换为 `SchcFrProfile` 列表。
3. 将引擎上下文序列化回 Blue Book 4.16.2.1.2.3 `field_descriptor` 结构，并通过 `sampleCdRulesData()` 提供 IEC 62056-8-12 Annex A.1 示例。

#### 新增序列化能力：`toCdRulesData` 与 `sampleCdRulesData`
- `sampleCdRulesData()`：返回基于 `DlmsSchcRules.dlmsSampleContext()` 的 `schc_cd_rules` 数组，对应 Table 46 的 16 行规则。
- `toCdRulesData(context)`：遍历引擎上下文中的规则，跳过保留的 uncompressed rule id，对每条规则的每个 `SchcFieldDescriptor` 构造 7 元素 `field_descriptor` 结构。
- 约束：仅允许 `context.uncompressedRuleId == 0`，否则抛出 `IllegalArgumentException`。

```mermaid
flowchart TD
    Start(["进入 toCdRulesData"]) --> CheckReserved{"uncompressedRuleId == 0？"}
    CheckReserved -->|否| ThrowReserved["抛出 IllegalArgumentException"]
    CheckReserved -->|是| IterateRules["遍历 context.rules"]
    IterateRules --> SkipReserved{"rule.ruleId == reserved id？"}
    SkipReserved -->|是| NextRule["跳过该规则"]
    SkipReserved -->|否| BuildDescriptors["为每条规则的 fields 构建 field_descriptor"]
    BuildDescriptors --> EmitRule["输出 schc_cd_rules_element {rule_id, field_descriptors}"]
    EmitRule --> End(["返回 schc_cd_rules 数组"])
```

**图示来源**
- [SchcSetupConverter.java:405-450](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L405-L450)

#### 关键映射表与约束
- **field_id_type 映射**：Blue Book 18 个 field_id 映射到 `FieldIdentifier`；其中 7（IPv6-DevIID）与 9（IPv6-AppIID）不能由当前引擎表示，直接抛出 `IllegalArgumentException`，要求使用 field_id 6/8 且 `field_length=128` 表示完整地址。
- **direction_indicator_type**：0→UP，1→DOWN，2→BI。
- **matching_operator_type**：0→EQUAL，1→IGNORE，2→MSB，3→MATCH_MAPPING。MSB 参数 x 在 Profile 中没有独立字段时，默认取第一个 target_value 的位长度并截断至 `field_length`。
- **compression_decompression_action_type**：not-sent/value-sent/mapping-sent/LSB/compute-length/compute-checksum/DevIID/AppIID 近似映射。compute-length 仅允许 IPv6-Length 与 UDP-Length。
- **target_value CHOICE**：
  - null-data → 空目标值列表。
  - octet-string/visible-/utf8-string → 原样使用。
  - number/boolean → 按 MSB 对齐填充到 `ceil(field_length/8)` 字节。
  - array → match-mapping 的目标值列表。
- **fr_rule_element**：
  - `rule_id_len` 必须为 8。
  - 仅支持 `rcs_algorithm=1`（CRC32），否则抛 `UnsupportedOperationException`。
  - reliability_mode 0/1/2 分别映射 NO_ACK / ACK_ON_ERROR / ACK_ALWAYS。
  - 其他字段如 window_size、padding_l2_word_size、timers 等直接映射到 F1 profile builder。

```mermaid
flowchart TD
    Start(["进入 descriptorOf"]) --> CheckSize["校验 field_descriptor 结构大小"]
    CheckSize --> ReadFid["读取 field_id"]
    ReadFid --> ValidFid{"field_id 是否可映射？"}
    ValidFid -->|否| ThrowFid["抛出 IllegalArgumentException"]
    ValidFid -->|是| ReadFields["读取 length/position/direction/target/mo/cda"]
    ReadFields --> ValidateMo["处理 MSB 匹配参数"]
    ValidateMo --> ResolveCda["根据 field_id 解析 compute-length"]
    ResolveCda --> BuildDesc["构造 SchcFieldDescriptor"]
    BuildDesc --> End(["返回字段描述符"])
```

**图示来源**
- [SchcSetupConverter.java:382-446](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L382-L446)
- [SchcSetupConverter.java:517-574](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L517-L574)

#### 复杂度与数据结构
- `toContext`：线性遍历规则数组，时间复杂度 O(R)，空间复杂度 O(R·D)，R 为规则数，D 为每条规则的字段数。
- `toFrProfile`：O(1) 单次转换；批量转换 O(N)。
- `toCdRulesData`：线性遍历引擎上下文中的规则与字段，时间复杂度 O(R·D)，空间复杂度 O(R·D)，用于生成 Blue Book 数组。
- 主要数据结构：
  - `List<DataObject>`：Blue Book DataObject 树。
  - `List<SchcRule>`：规则列表。
  - `List<SchcFieldDescriptor>`：字段描述符列表。
  - `List<SchcFrProfile>`：分片规则列表。

**章节来源**
- [SchcSetupConverter.java:176-200](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L176-L200)
- [SchcSetupConverter.java:238-310](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L238-L310)
- [SchcSetupConverter.java:382-446](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L382-L446)
- [SchcSetupConverter.java:405-450](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L405-L450)
- [SchcSetupConverter.java:517-648](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L517-L648)

### `SchcLpwanSetup`：IC 126 存储与引擎桥接
该类是 Blue Book Ed.16 4.16.2.1 的服务器端最小实现：
- 属性：
  - logical_name：逻辑名称。
  - lpwan_reference：引用 LPWAN 技术相关设置对象，初始为空 octet string。
  - schc_cd_rules：规则数组，默认空数组。
  - schc_fr_param：分片参数结构，默认包含 fixed-size rule_id_scheme、byte-aligned L2 word、无 fragmentation rules。
- 桥接方法：
  - `toSchcContext()`：委托 `SchcSetupConverter.toContext`。
  - `toFrProfiles()`：先计数再逐个转换。

```mermaid
classDiagram
    class SchcLpwanSetup {
        +byte[] getLpwanReference()
        +void setLpwanReference(reference)
        +DataObject getSchcCdRules()
        +void setSchcCdRules(rules)
        +DataObject getSchcFrParam()
        +void setSchcFrParam(frParam)
        +SchcContext toSchcContext()
        +List~SchcFrProfile~ toFrProfiles()
    }

    class SchcSetupConverter {
        +toContext(schcCdRules) SchcContext
        +frRuleCount(schcFrParam) int
        +toFrProfile(schcFrParam, index) SchcFrProfile
        +toCdRulesData(context) DataObject
        +sampleCdRulesData() DataObject
    }

    class SchcContext {
        +int uncompressedRuleId
        +rules : List~SchcRule~
    }

    class SchcFrProfile {
        +int ruleId
        +int dTagBits
        +int windowBits
        +int fcnBits
        +int rcsBits
        +int windowSize
        +int l2WordBits
        +mode : ReliabilityMode
        +int maxAckRequests
        +long retransmissionTimerMs
        +long inactivityTimerMs
    }

    SchcLpwanSetup --> SchcSetupConverter : "委托转换"
    SchcSetupConverter --> SchcContext : "创建/序列化"
    SchcSetupConverter --> SchcFrProfile : "创建"
```

**图示来源**
- [SchcLpwanSetup.java:61-160](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L61-L160)
- [SchcSetupConverter.java:238-310](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L238-L310)
- [SchcSetupConverter.java:405-450](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L405-L450)

**章节来源**
- [SchcLpwanSetup.java:61-110](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L61-L110)
- [SchcLpwanSetup.java:130-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L130-L219)

### `SchcLpwanSetupAttribute`：IC 126 属性枚举
该枚举定义 DLMS 客户端与服务端对 IC 126 属性的统一访问方式：
- CLASS_ID = 126
- CLASS_VERSION = 0
- LOGICAL_NAME = 1
- LPWAN_REFERENCE = 2
- SCHC_CD_RULES = 3
- SCHC_FR_PARAM = 4

注意：当前 `InterfaceClass` 枚举尚未包含 class_id 126，因此 `interfaceClass()` 可能解析为 UNKNOWN，但这不影响属性 ID 与名称的直接使用。

**章节来源**
- [SchcLpwanSetupAttribute.java:35-75](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/SchcLpwanSetupAttribute.java#L35-L75)

## 依赖关系分析
- `SchcLpwanSetup` 依赖：
  - `org.openmuc.jdlms.CosemClass` / `CosemSnInterfaceObject`：DLMS SN 接口对象基类。
  - `org.openmuc.jdlms.datatypes.DataObject`：Blue Book DataObject 抽象。
  - `org.openmuc.jdlms.schc.config.SchcSetupConverter`：配置转换。
  - `org.openmuc.jdlms.schc.SchcContext`：压缩上下文。
  - `org.openmuc.jdlms.schc.fr.SchcFrProfile`：分片配置。
- `SchcSetupConverter` 依赖：
  - `DataObject` / `Type`：输入模型。
  - `SchcContext` / `SchcRule` / `SchcFieldDescriptor`：压缩规则模型。
  - `FieldIdentifier` / `DirectionIndicator` / `MatchingOperator` / `Cda`：引擎字段语义。
  - `ReliabilityMode` / `SchcFrProfile`：分片模式与配置。
- 测试依赖验证端到端链路：
  - `SchcSetupConverterTest` 验证字段映射、MSB 对齐、match-mapping、方向指示器、匹配操作符，以及新增的序列化往返、Table 46 形状与保留规则 id 校验。
  - `SchcLpwanSetupLinkageTest` 验证 `toSchcContext()` 输出可被压缩/解压，并验证 `toFrProfiles()` 的分片配置。

```mermaid
graph LR
    Setup["SchcLpwanSetup"] --> Converter["SchcSetupConverter"]
    Converter --> Ctx["SchcContext / SchcRule / SchcFieldDescriptor"]
    Converter --> Fr["SchcFrProfile / ReliabilityMode"]
    Setup --> Dto["DataObject"]
    TestConv["SchcSetupConverterTest"] --> Converter
    TestLink["SchcLpwanSetupLinkageTest"] --> Setup
```

**图示来源**
- [SchcLpwanSetup.java:61-160](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetup.java#L61-L160)
- [SchcSetupConverter.java:238-310](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L238-L310)
- [SchcSetupConverterTest.java:49-200](file://src/test/java/org/openmuc/jdlms/schc/config/SchcSetupConverterTest.java#L49-L200)
- [SchcSetupConverterTest.java:675-735](file://src/test/java/org/openmuc/jdlms/schc/config/SchcSetupConverterTest.java#L675-L735)
- [SchcLpwanSetupLinkageTest.java:52-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L52-L200)

**章节来源**
- [SchcSetupConverterTest.java:49-200](file://src/test/java/org/openmuc/jdlms/schc/config/SchcSetupConverterTest.java#L49-L200)
- [SchcSetupConverterTest.java:675-735](file://src/test/java/org/openmuc/jdlms/schc/config/SchcSetupConverterTest.java#L675-L735)
- [SchcLpwanSetupLinkageTest.java:52-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L52-L200)

## 性能考虑
- 转换过程主要是线性遍历与少量数值计算，时间复杂度较低，适合在配置变更或初始化阶段执行。
- `toContext` 会构建完整的规则树，建议仅在配置变化时重建 `SchcContext`，避免每次传输都重复转换。
- `toFrProfiles` 逐条构建 `SchcFrProfile`，数量通常很少（每个 rule_param_element 一条），开销可忽略。
- `toCdRulesData` 序列化方向同样为线性复杂度，适合在导出或持久化配置时使用；由于仅输出非保留规则，数据量通常小于或等于引擎内部规则集合。
- 对无效配置的早期校验能避免后续引擎异常，减少调试成本。

[本节为通用指导，不直接分析具体代码文件]

## 故障排查指南
常见异常及定位要点：

| 问题 | 典型原因 | 异常信息特征 | 建议处理 |
|---|---|---|---|
| `field_id` 不可表示 | 使用了 7（IPv6-DevIID）或 9（IPv6-AppIID） | 包含 “field_id ... cannot be represented in the whole address field model” | 改用 field_id 6/8，`field_length=128` 表示完整地址 |
| compute-length 不支持 | 对非 IPv6-Length/UDP-Length 字段使用 compute-length | 包含 “compute-length is only supported for field_id IPv6-Length and UDP-Length” | 更换字段或改用其他 CDA |
| `rule_id_len` 不是 8 | 分片规则中 rule_id_len 不为 8 | 包含 “fragmentation engine uses 8 bit rule ids” | 设置为 8 |
| RCS 算法不受支持 | rcs_algorithm 不为 1 | 包含 “only rcs_algorithm 1 (CRC32 ...) is supported” | 改为 CRC32 |
| 结构尺寸不匹配 | Blue Book 结构元素数量不正确 | 包含 “expected the N element ... structure” | 检查 Blue Book Ed.16 对应结构定义 |
| target_value 类型不支持 | 浮点数或未知类型 | 包含 “unsupported target_value type” | 使用 octet-string、number 或 boolean |
| 保留规则 id 非 0 | 序列化时 `context.uncompressedRuleId != 0` | 包含 “Only the reserved uncompressed rule id 0 can be serialised; the parse side always reserves 0” | 确保引擎上下文使用保留 id 0，或仅从 `toContext` 解析得到的上下文进行序列化 |

所有转换失败均抛出 `IllegalArgumentException`（部分为 `UnsupportedOperationException`），消息中包含失败结构路径，例如：
- `schc_cd_rules[0].field_descriptors[2].field_id`
- `schc_fr_param.rule_params[0].rcs_algorithm`
- `schc_cd_rules[0].field_descriptors[6].field_length`（用于验证 Table 46 形状）

**章节来源**
- [SchcSetupConverter.java:382-446](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L382-L446)
- [SchcSetupConverter.java:405-450](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L405-L450)
- [SchcSetupConverter.java:517-648](file://src/main/java/org/openmuc/jdlms/schc/config/SchcSetupConverter.java#L517-L648)
- [SchcSetupConverterTest.java:675-735](file://src/test/java/org/openmuc/jdlms/schc/config/SchcSetupConverterTest.java#L675-L735)
- [SchcLpwanSetupLinkageTest.java:170-200](file://src/test/java-server/org/openmuc/jdlms/internal/systemclasses/SchcLpwanSetupLinkageTest.java#L170-L200)

## 结论
`SchcSetupConverter` 与 `SchcLpwanSetup` 共同实现了 Blue Book Ed.16 §4.16.2.1 的 DataObjects 到 SCHC 引擎配置的双向桥接：前者负责严格的数据结构与语义映射，既可从 Blue Book 解析出引擎上下文，也可把引擎上下文序列化回 `field_descriptor` 结构；后者负责 DLMS IC 126 的存储与暴露。测试覆盖了字段映射、MSB 对齐、压缩/解压往返、分片配置，以及新增的序列化往返、Table 46 形状和保留规则 id 校验，表明新增能力已经能够与现有 SCHC 压缩/分片引擎集成。当前限制主要集中在 DevIID/AppIID 单独字段的表达、compute-length 的字段范围以及 RCS 算法选择上；对于 DevIID/AppIID，应使用 field_id 6/8 配合 `field_length=128` 的完整地址编码方案。