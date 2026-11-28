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

# CosemClass 注解配置

<cite>
**本文引用的文件 **
- [CosemClass.java](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java)
- [ServerBuilder.java](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [SnObjectInfo.java](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java)
- [WellKnownInstanceIds.java](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java)
- [SampleClass.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java)
- [SnSampleClass.java](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java)
- [TestCosemClass.java](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构与定位](#项目结构与定位)
3. [核心组件与职责](#核心组件与职责)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能特征与可扩展性](#性能特征与可扩展性)
8. [常见配置错误与诊断](#常见配置错误与诊断)
9. [版本升级与兼容性迁移指南](#版本升级与兼容性迁移指南)
10. [结论](#结论)

## 引言
本文件聚焦于 jDLMS 中 `@CosemClass` 注解的配置、运行机制及其在 COSEM 对象发现、属性与方法注册、短名称映射和协议交互中的作用。文档重点解释以下问题：
- `@CosemClass` 如何标记一个类为 COSEM 接口对象。
- `id` 属性的约束及唯一性含义。
- `version` 属性的语义、默认值、SN 寻址中的使用方式，以及与标准类版本的关联。
- 类名、实例逻辑名称、COSEM 对象 ID 之间的映射关系。
- 包结构对对象发现的影响。
- 常见配置错误的诊断方法。
- 面向业务场景的配置示例与最佳实践。
- 版本演进时的迁移策略和兼容性检查清单。

## 项目结构与定位
该仓库采用分层与功能混合的组织方式：
- 公共 API 定义位于主源码路径下，包含客户端与服务端共享的注解、数据类型、连接与拦截器模型。
- 服务端实现位于 `java-server` 子模块，负责构建 DLMS 服务器、解析逻辑设备、扫描并注册 COSEM 对象。
- 示例代码位于 `sample` 包，演示 LN 模式与 SN 模式下如何使用 `@CosemClass`。
- 集成测试位于 `itest`，提供可复现的 COSEM 类配置样例。
- 内部运行时辅助类型位于 `internal`，包括数据目录、系统类、短名称范围等。

```mermaid
graph TB
    A["应用层<br/>业务 COSEM 类"] --> B["服务端构建器<br/>ServerBuilder"]
    B --> C["数据目录实现<br/>DataDirectoryImpl"]
    C --> D["协作用户态对象实例<br/>CosemInterfaceObject"]
    B --> E["系统类与内置服务<br/>AssociationLn / AssociationSn / SecuritySetup 等"]
    C --> F["短名称信息<br/>SnObjectInfo"]
```

**图表来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)
- [DataDirectoryImpl.java:240-330](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L240-L330)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

**章节来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)
- [DataDirectoryImpl.java:240-330](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L240-L330)

## 核心组件与职责
- `@CosemClass`：声明一个 Java 类是 COSEM 接口对象，并提供 COSEM 类 ID 和可选的版本号。
- `ServerBuilder`：在服务启动阶段遍历逻辑设备注册的 COSEM 对象，读取 `@CosemClass` 元数据，反射发现 `@CosemAttribute` 与 `@CosemMethod`，并把它们注册到数据目录。
- `DataDirectoryImpl`：维护逻辑设备、COSEM 实例、属性访问器和方法访问器的运行期索引；在请求处理时根据逻辑名称或短名称查找对应实例并执行属性读写或方法调用。
- `SnObjectInfo`：描述短名称寻址所需的基名、类 ID 和版本号，用于 LN-to-SN 映射查询。
- 示例类：`SampleClass`、`SnSampleClass`、`TestCosemClass` 展示了不同业务场景下的注解用法。

**章节来源**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)
- [DataDirectoryImpl.java:240-330](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L240-L330)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

## 架构总览
下图展示从“业务类加注解”到“服务器运行期发现并使用该 COSEM 对象”的整体流程：

```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant Builder as "ServerBuilder"
    participant LD as "LogicalDevice"
    participant DD as "DataDirectoryImpl"
    participant Instance as "CosemInterfaceObject 实例"
    participant Client as "DLMS 客户端"

    App->>LD: 注册 COSEM 对象实例
    LD-->>Builder: 返回已注册对象列表
    Builder->>Builder: 读取 @CosemClass(id, version)
    Builder->>DD: 创建 CosemClassInstance
    Builder->>DD: 反射扫描 @CosemAttribute 与 @CosemMethod
    Builder->>DD: 注册属性访问器与方法访问器
    Client->>DD: GET/SET/Action 请求
    DD->>Instance: 调用对应属性或方法
    Instance-->>Client: 返回结果或状态码
```

**图表来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)
- [DataDirectoryImpl.java:240-330](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L240-L330)

**章节来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)

## 详细组件分析

### `@CosemClass` 注解定义与作用机制
`@CosemClass` 是一个保留到运行期的类型级注解，用于声明一个类是 COSEM 接口对象。它有两个关键属性：
- `id`：COSEM 类 ID，要求大于零。它是 COSEM 协议层识别类的数值标识。
- `version`：COSEM 类版本，默认为 0；文档说明必须为正整数，但默认值为 0，因此实际使用中应显式设置合理的非负版本。

注解本身不直接参与序列化，而是由服务端构建器在启动时通过反射读取，进而生成运行期元数据。

```mermaid
classDiagram
    class CosemClass {
        +int id()
        +int version()
    }
```

**图表来源**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)

**章节来源**
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)

### 运行期元数据解析流程
服务端启动时，`ServerBuilder.parseLogicalDevices()` 会：
1. 初始化 `DataDirectoryImpl`。
2. 注册系统类与管理逻辑设备。
3. 遍历每个 `LogicalDevice` 暴露的 COSEM 对象列表。
4. 根据引用模式决定是否跳过非 SN 对象。
5. 使用 `klass.getAnnotation(CosemClass.class)` 读取 `id` 与 `version`。
6. 构造 `CosemClassInstance`，并把实例与注解元数据绑定。
7. 反射扫描字段和方法，注册 `@CosemAttribute` 和 `@CosemMethod`。
8. 如果是 SN 引用模式，计算短名称范围并建立基名区间。

```mermaid
flowchart TD
    Start(["启动 ServerBuilder"]) --> Parse["parseLogicalDevices()"]
    Parse --> ForEachObj["遍历 LogicalDevice.getCosemObjects()"]
    ForEachObj --> CheckRef{"引用模式是否为 SHORT？"}
    CheckRef -->|否| ReadAnno["读取 @CosemClass"]
    CheckRef -->|是| SkipCheck["检查是否继承 CosemSnInterfaceObject"]
    SkipCheck -->|否| NextObj["跳过该对象"]
    SkipCheck -->|是| ReadAnno
    ReadAnno --> BuildInstance["构造 CosemClassInstance"]
    BuildInstance --> ScanFields["扫描 @CosemAttribute 字段"]
    ScanFields --> ScanMethods["扫描 @CosemMethod 方法"]
    ScanMethods --> SnMode{"是否 SN 引用？"}
    SnMode -->|是| SetupSn["计算短名称基名与方法偏移"]
    SnMode -->|否| Done["完成注册"]
    SetupSn --> Done
```

**图表来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)

**章节来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)

### `id` 属性的配置要求与唯一性约束
- 语义：`id` 表示 COSEM 类 ID，注解文档明确要求“大于零”。
- 运行期影响：
  - `DataDirectoryImpl.CosemClassInstance` 保存 `CosemClass` 注解实例，供后续校验与协议响应使用。
  - 在属性写入路径中，服务器会验证目标对象的类 ID 是否与请求一致，否则返回对象未定义。
- 唯一性约束：
  - 代码中没有针对同一逻辑设备内多个 COSEM 类具有相同 `id` 的直接重复检测。
  - 因此，`id` 的唯一性应由业务方保证，避免不同业务类被协议层误判为同一 COSEM 类型。
- 标准类 ID 分配规则：
  - 仓库中的系统类使用了固定类 ID，例如逻辑设备名称、安全设置、TCP/UDP 设置、SAP 分配、关联类等。
  - 这些 ID 不是由 `@CosemClass` 自动分配，而是由实现类硬编码。
  - 业务类应避免与系统类和标准 COSEM 类冲突。

```mermaid
classDiagram
    class DataDirectoryImpl_CosemClassInstance {
        +getCosemClass()
        +getInstance()
        +putAttribute()
        +getMethod()
    }
    class DataDirectoryImpl_CosemLogicalDevice {
        +put()
        +get()
        +getInstanceIds()
    }
    DataDirectoryImpl_CosemLogicalDevice --> DataDirectoryImpl_CosemClassInstance : "按 ObisCode 索引实例"
```

**图表来源**
- [DataDirectoryImpl.java:240-330](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L240-L330)

**章节来源**
- [CosemClass.java:50-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L50-L71)
- [DataDirectoryImpl.java:160-180](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L160-L180)
- [DataDirectoryImpl.java:240-330](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L240-L330)

### `version` 属性的版本管理机制
- 默认值：注解默认 `version = 0`。
- 文档语义：版本必须是正整数；结合默认值，建议业务类显式设置非负版本。
- 协议使用：
  - 在 LN 与 SN 系统中，类版本会被封装为数据对象并参与对象信息查询。
  - SN 模式下，`SnObjectInfo` 携带 `classId` 与 `version`，用于 LN-to-SN 映射。
- 向后兼容策略：
  - 当类结构发生变化时，可通过提高 `version` 表达协议版本演进。
  - 客户端或服务端应根据版本号选择兼容的数据格式或行为。
- 协议演进建议：
  - 新增可选字段时优先保持原有版本不变。
  - 破坏性变更才递增版本。
  - 同时更新 SN 对象信息与客户端期望的版本范围。

```mermaid
classDiagram
    class SnObjectInfo {
        +int baseName
        +int classId
        +int version
        +getVersion()
    }
```

**图表来源**
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

**章节来源**
- [CosemClass.java:50-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L50-L71)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

### 类名、实例逻辑名称与 COSEM 对象名称映射
- 类名：Java 类名仅用于开发期和反射发现；COSEM 协议层不直接使用 Java 类名。
- 逻辑名称：COSEM 对象通常通过逻辑名称标识，例如示例类中传入的 OBIS 风格字符串。
- 实例 ID：
  - LN 模式中，对象通过逻辑名称查找。
  - SN 模式中，对象通过短名称基名和类 ID、版本进行映射。
- 已知实例 ID：
  - 仓库提供了一些系统级逻辑名称常量，如当前关联、SAP 分配、逻辑设备名称、安全设置等。
  - 这些常量体现了标准 COSEM 对象的典型逻辑名称形式。

```mermaid
graph LR
    JavaClass["Java 类名"] --> Annotation["@CosemClass(id, version)"]
    Annotation --> Meta["运行期元数据"]
    Instance["CosemInterfaceObject 实例"] --> LogicName["逻辑名称 ObisCode"]
    Instance --> ShortName["短名称基名（SN）"]
    Meta --> Protocol["COSEM 协议层"]
    LogicName --> Protocol
    ShortName --> Protocol
```

**图表来源**
- [SampleClass.java:30-40](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L30-L40)
- [SnSampleClass.java:30-45](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L30-L45)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)

**章节来源**
- [SampleClass.java:30-40](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L30-L40)
- [SnSampleClass.java:30-45](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L30-L45)
- [WellKnownInstanceIds.java:1-33](file://src/main/java/org/openmuc/jdlms/internal/WellKnownInstanceIds.java#L1-L33)

### 包结构对对象发现的影响
- 对象发现不依赖特定包名，而是依赖 `LogicalDevice` 提供的对象列表。
- 如果对象未被注册进 `LogicalDevice`，即使类上加了 `@CosemClass`，也不会被发现。
- SN 引用模式下，只有继承 SN 接口类型的对象才会被纳入短名称处理流程。
- 因此，包结构更多是工程组织方式；真正影响对象发现的是：
  - 是否在逻辑设备中注册。
  - 是否正确继承 LN 或 SN 接口对象基类。
  - 是否满足引用模式的类型约束。

**章节来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)

### 完整配置示例与使用模式
以下示例基于仓库中的真实用例，描述不同业务场景下的注解使用模式。为避免泄露具体代码内容，这里以路径引用为主。

- LN 模式自定义 COSEM 类
  - 使用 `@CosemClass(id = ...)``。
  - 继承 LN 接口对象基类。
  - 通过构造函数传递逻辑名称。
  - 示例路径：[TestCosemClass.java:25-45](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L25-L45)、[SampleClass.java:30-40](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L30-L40)。
- SN 模式自定义 COSEM 类
  - 使用 `@CosemClass(id = ..., version = ...)``。
  - 继承 SN 接口对象基类。
  - 定义短名称基名和实例 OBIS 标识。
  - 示例路径：[SnSampleClass.java:30-45](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L30-L45)。
- 标准系统类
  - 系统类也使用 `@CosemClass`，类 ID 与版本由协议约定。
  - 示例路径：[System Clock Class](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java#L28-L28)、[Security Setup](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/SecuritySetup.java#L48-L48)。

**章节来源**
- [TestCosemClass.java:25-45](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L25-L45)
- [SampleClass.java:30-40](file://src/sample/java/org/openmuc/jdlms/sample/server/SampleClass.java#L30-L40)
- [SnSampleClass.java:30-45](file://src/sample/java/org/openmuc/jdlms/sample/server/SnSampleClass.java#L30-L45)

## 依赖关系分析
`@CosemClass` 的核心依赖链如下：

```mermaid
graph TB
    CC["@CosemClass"] --> SB["ServerBuilder"]
    SB --> DD["DataDirectoryImpl"]
    DD --> CI["CosemClassInstance"]
    SB --> SN["SnObjectInfo"]
    SB --> LDI["LogicalDevice"]
```

- `@CosemClass` 提供元数据。
- `ServerBuilder` 读取注解并驱动注册流程。
- `DataDirectoryImpl` 维护运行期索引。
- `SnObjectInfo` 承载 SN 寻址所需类 ID 与版本。
- `LogicalDevice` 提供对象来源。

**图表来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)
- [DataDirectoryImpl.java:240-330](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L240-L330)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

**章节来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)
- [DataDirectoryImpl.java:240-330](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L240-L330)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

## 性能特征与可扩展性
- 反射开销：对象注册阶段通过反射扫描字段与方法，属于启动期一次性成本。
- 索引结构：
  - 逻辑设备使用逻辑设备 ID 索引。
  - 每个逻辑设备内的 COSEM 实例使用逻辑名称或短名称区间索引。
  - 属性与方法使用字节级 ID 映射表。
- 扩展点：
  - 通过 `LogicalDevice` 注入新的 COSEM 对象。
  - 通过 `@CosemAttribute` 与 `@CosemMethod` 扩展对象能力。
  - 通过 SN 基名与方法偏移支持短名称批量访问。

[本节为通用性能讨论，不直接分析具体文件]

## 常见配置错误与诊断
- 未注册对象
  - 现象：客户端访问时报对象未定义。
  - 原因：COSEM 对象未加入 `LogicalDevice`，或引用模式不匹配。
  - 诊断：检查逻辑设备对象列表、LN/SN 模式选择。
- 属性 ID 使用非法值
  - 现象：服务器启动时报参数非法异常。
  - 原因：将属性 ID 设为 1，该 ID 保留给系统使用。
  - 诊断：避免把业务属性设置为 ID 1。
- 方法签名不符合预期
  - 现象：服务器启动时报参数非法异常。
  - 原因：方法返回值不是 `void` 或 `DataObject`，或参数类型不正确。
  - 诊断：检查 `@CosemMethod` 标注方法的返回类型与参数类型。
- 短名称范围重叠
  - 现象：服务器启动时报参数非法异常。
  - 原因：SN 模式下多个对象的短名称范围相交。
  - 诊断：调整短名称基名与方法偏移，确保不重叠。
- 类 ID 冲突
  - 现象：协议层可能把不同类误判为同一 COSEM 类型。
  - 原因：多个业务类设置了相同 `id`。
  - 诊断：审查所有 `@CosemClass(id = ...)`，确保全局唯一。
- 逻辑名称不一致
  - 现象：客户端无法找到对象。
  - 原因：实例逻辑名称与客户端请求不一致。
  - 诊断：核对 OBIS 风格的逻辑名称字符串。
- 类型不匹配
  - 现象：SET 操作返回类型不匹配或拒绝访问。
  - 原因：属性声明类型与实际数据不一致，或访问权限不足。
  - 诊断：检查 `@CosemAttribute` 的 `type` 与 `accessMode`。

**章节来源**
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)
- [DataDirectoryImpl.java:160-210](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L160-L210)

## 版本升级与兼容性迁移指南

### 版本管理原则
- 明确 `version` 代表 COSEM 类协议版本。
- 默认值为 0，但注解文档强调版本应为正整数，因此推荐显式设置合理版本。
- 新增可选字段或不改变既有语义的行为时，尽量保持版本不变。
- 修改既有字段语义、删除必需字段、改变访问模式等破坏性变更时，应递增版本。

### 迁移步骤
1. 评估变更是否影响协议兼容性。
2. 如需变更，确定新 `version`。
3. 同步更新：
   - `@CosemClass(version = ...)``。
   - SN 对象信息中的类版本。
   - 客户端期望的版本范围。
4. 更新系统类相关逻辑名称与短名称映射。
5. 回归测试：
   - LN 模式 GET/SET/Action。
   - SN 模式对象信息查询与短名称访问。
   - 旧客户端与新服务器的互操作性。

### 兼容性检查清单
- 所有 `@CosemClass(id = ..., version = ...)` 是否一致且无冲突。
- 业务类是否与系统类 ID 冲突。
- SN 模式下短名称基名与方法偏移是否不重叠。
- 逻辑名称是否与客户端配置一致。
- 属性类型与访问模式是否与客户端期望一致。
- 方法返回值与参数类型是否符合注解约束。
- 版本变化是否已在 LN 与 SN 两端同步处理。

**章节来源**
- [CosemClass.java:50-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L50-L71)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [ServerBuilder.java:300-520](file://src/main/java-server/org/openmuc/jdlms/ServerBuilder.java#L300-L520)

## 结论
`@CosemClass` 是 jDLMS 中定义 COSEM 接口对象的核心注解。它通过 `id` 指定协议层类标识，并通过 `version` 表达对象协议版本。服务端构建器在启动期解析该注解，反射发现属性和方法，并把它们注册到数据目录中。LN 模式依赖逻辑名称，SN 模式依赖短名称基名、类 ID 与版本。为确保稳定性，开发者应：
- 保证类 ID 全局唯一且不冲突。
- 显式设置合理的类版本。
- 正确配置逻辑名称或短名称。
- 遵循属性与方法签名约束。
- 在版本升级时同步处理 LN 与 SN 两端。

[本节为总结性内容，不直接分析具体文件]