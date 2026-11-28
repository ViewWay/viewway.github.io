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

# COSEM 对象实现

<cite>
**本文引用的文件**   
- [CosemInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java)
- [CosemClass.java](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java)
- [DataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [CosemSnInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java)
- [SampleClass.java](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java)
- [ProfileGenericClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java)
- [Credit.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Credit.java)
- [Account.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Account.java)
- [Charge.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Charge.java)
- [CompactData.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CompactData.java)
- [CosemDataProtection.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java)
- [Limiter.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java)
- [ParameterMonitor.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java)
- [MbusClient.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/MbusClient.java)
- [LorawanSetup.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanSetup.java)
- [LorawanDiagnostic.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanDiagnostic.java)
</cite>

## 更新摘要
**已完成的变更**   
- 新增“系统内置 COSEM 对象分类”总览，将 ProfileGeneric v1、Payment-domain（Credit/Account/Charge）、数据压缩与保护类、监控限制类、通信接口类分组说明。
- 新增“ProfileGeneric v1（class_id=7）”子章节，记录属性、方法与缓冲排序语义。
- 新增“Payment-domain：Account、Credit、Charge（class_id=111/112/113）”子章节，记录三类对象的状态机与计费语义。
- 新增“CompactData（class_id=62）与 CosemDataProtection（class_id=30）”子章节，记录紧凑数组编码与受保护数据访问模式。
- 新增“Limiter（class_id=71）与 ParameterMonitor（class_id=65）”子章节，记录阈值配置与参数清单管理。
- 新增“MbusClient（class_id=72）”子章节，记录 M-Bus 客户端属性、方法调用状态与密钥状态。
- 新增“LoRaWAN Setup（class_id=128）与 LoRaWAN Diagnostic（class_id=129）”子章节，记录设备类、连接状态与诊断计数器。
- 在架构图中补充系统类继承关系与 DataDirectory 引用关系。

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [系统内置 COSEM 对象分类](#系统内置-cosem-对象分类)
7. [依赖关系分析](#依赖关系分析)
8. [性能与内存优化](#性能与内存优化)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 简介
本文件面向在 jDLMS 服务端扩展自定义 COSEM 对象的开发者，系统性说明以下主题：
- CosemInterfaceObject 接口的设计理念、继承模式以及实例标识管理。
- CosemClass 注解的属性含义及配置方式。
- 系统内置 COSEM 对象的实现模式与用户自定义对象的扩展方法。
- SampleClass 示例的完整解析，包括属性定义、方法实现和业务封装。
- COSEM 对象的注册机制与数据目录（DataDirectory）管理方式。
- 对象生命周期管理与内存优化最佳实践。
- 新增系统类：ProfileGeneric v1、Payment-domain 三类、CompactData、CosemDataProtection、Limiter、ParameterMonitor、MbusClient、LoRaWAN 等对象属性、方法与状态机语义。

## 项目结构
围绕 COSEM 对象的核心代码主要分布在以下位置：
- 顶层抽象基类与注解：
  - org.openmuc.jdlms.CosemInterfaceObject：所有 COSEM 对象的抽象基类。
  - org.openmuc.jdlms.CosemClass：声明 COSEM 类元信息。
  - org.openmuc.jdlms.DataDirectory：服务器数据目录的类型接口。
  - org.openmuc.jdlms.CosemSnInterfaceObject：短命名场景下的扩展基类。
- 数据目录实现：
  - org.openmuc.jdlms.internal.DataDirectoryImpl：逻辑设备、对象实例、方法与属性的注册和访问中心。
- 示例：
  - org.openmuc.jdlms.app.server.SampleClass：一个完整的 COSEM 示例类。
- 系统内置 COSEM 对象：
  - org.openmuc.jdlms.internal.systemclasses.*：包含 ProfileGenericClass、Account、Credit、Charge、CompactData、CosemDataProtection、Limiter、ParameterMonitor、MbusClient、LorawanSetup、LorawanDiagnostic 等实现。

```mermaid
graph TB
    A["CosemInterfaceObject<br/>COSEM 对象抽象基类"] --> B["CosemClass<br/>COSEM 类注解"]
    A --> C["CosemSnInterfaceObject<br/>短命名扩展基类"]
    D["DataDirectory<br/>数据目录接口"] --> E["DataDirectoryImpl<br/>数据目录实现"]
    F["SampleClass<br/>示例 COSEM 类"] --> A
    E --> F
    G["ProfileGenericClass<br/>class_id=7"] --> A
    H["Account / Credit / Charge<br/>class_id=111/112/113"] --> C
    I["CompactData / CosemDataProtection<br/>class_id=62/30"] --> C
    J["Limiter / ParameterMonitor<br/>class_id=71/65"] --> C
    K["MbusClient / LorawanSetup / LorawanDiagnostic<br/>class_id=72/128/129"] --> C
    E --> G
    E --> H
    E --> I
    E --> J
    E --> K
```

图示来源
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)
- [ProfileGenericClass.java:59-68](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L59-L68)
- [Account.java:40-54](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Account.java#L40-L54)
- [Credit.java:35-47](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Credit.java#L35-L47)
- [Charge.java:39-52](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Charge.java#L39-L52)
- [CompactData.java:46-55](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CompactData.java#L46-L55)
- [CosemDataProtection.java:37-45](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java#L37-L45)
- [Limiter.java:31-38](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java#L31-L38)
- [ParameterMonitor.java:37-45](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java#L37-L45)
- [MbusClient.java:39-55](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/MbusClient.java#L39-L55)
- [LorawanSetup.java:36-48](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanSetup.java#L36-L48)
- [LorawanDiagnostic.java:34-46](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanDiagnostic.java#L34-L46)

## 核心组件
本节聚焦 COSEM 对象体系中的关键构件及其职责边界。

- CosemInterfaceObject
  - 所有 COSEM 对象必须继承的抽象基类。
  - 负责维护对象的实例标识（OBIS 编码）以及可选的拦截器。
  - 提供获取实例标识与拦截器的方法，供上层访问与鉴权使用。

- CosemClass
  - 标注在 COSEM 类上的注解，用于向框架声明该类为 COSEM 类型。
  - 包含类 ID 与版本号等元信息，是对象目录发现与描述的基础。

- DataDirectory 与 DataDirectoryImpl
  - DataDirectory 是服务器端数据目录的接口类型。
  - DataDirectoryImpl 实现了逻辑设备、对象实例、方法与属性的注册、查找与访问控制，是 COSEM 对象的生命周期与调度中枢。

- CosemSnInterfaceObject
  - 针对短命名场景的扩展基类，增加对象基础名与方法偏移量等能力。

- SampleClass
  - 展示如何声明 COSEM 类、属性与方法，以及如何通过构造函数传入 OBIS 实例标识和拦截器。

**Section sources**   
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)

## 架构总览
下图展示了 COSEM 对象在服务器端的整体调用路径：客户端发起 GET/SET/ACTION 请求，由 DataDirectoryImpl 根据逻辑设备 ID 与资源描述定位到具体对象实例，再路由到对应的属性或方法，最终返回结果。系统内置类通常继承 CosemSnInterfaceObject，并通过 @CosemClass 暴露 class_id、version、属性与方法。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant Server as "服务端"
    participant Dir as "DataDirectoryImpl"
    participant LDev as "逻辑设备"
    participant Inst as "对象实例"
    participant Attr as "属性访问器"
    participant Meth as "方法访问器"

    Client->>Server: "GET / SET / ACTION 请求"
    Server->>Dir: "按逻辑设备ID与资源描述查找对象"
    Dir->>LDev: "取得逻辑设备"
    LDev-->>Dir: "对象实例映射表"
    Dir->>Inst: "定位对象实例"
    alt "属性访问"
        Dir->>Attr: "校验并调用属性访问器"
        Attr-->>Dir: "返回属性值或错误码"
        Dir-->>Server: "属性访问结果"
    else "方法调用"
        Dir->>Meth: "校验并调用方法访问器"
        Meth-->>Dir: "返回方法结果或错误码"
        Dir-->>Server: "方法调用结果"
    end
    Server-->>Client: "响应"
```

图示来源
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)

## 详细组件分析

### CosemInterfaceObject：对象抽象基类
- 设计要点
  - 统一承载实例标识（OBIS）与拦截器，避免子类重复实现。
  - 提供多种构造形式以适配字符串与 ObisCode 两种实例标识输入。
  - 对外暴露只读访问器，保证实例标识与拦截器不被外部篡改。
- 继承模式
  - 所有自定义 COSEM 对象均应直接继承该类。
  - 如需短命名支持，可改为继承 CosemSnInterfaceObject，间接继承该基类。
- 关键点
  - 实例标识作为对象唯一键，参与数据目录索引与寻址。
  - 拦截器可用于在属性读写与方法调用前后插入通用逻辑。

```mermaid
classDiagram
    class CosemInterfaceObject {
        -instanceId : ObisCode
        -interceptor : DlmsInterceptor
        +CosemInterfaceObject(instanceId, interceptor)
        +getInterceptor() DlmsInterceptor
        +getInstanceId() ObisCode
    }
    class CosemSnInterfaceObject {
        -objectName : int
        -firstMethodOffset : int
        +getObjectName() int
        +getFirstMethodOffset() int
    }
    CosemSnInterfaceObject --|> CosemInterfaceObject : "继承"
```

图示来源
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)

**Section sources**   
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)

### CosemClass：COSEM 类注解
- 作用
  - 标记某个 Java 类为 COSEM 类型，使框架能够识别并注册。
- 关键属性
  - id：COSEM 类标识，需为正整数。
  - version：COSEM 类版本，默认值为 0。
- 使用建议
  - 每个业务 COSEM 类都应添加该注解，并赋予稳定且唯一的类 ID。
  - 当需要兼容不同版本时，通过 version 字段进行演进管理。

```mermaid
flowchart TD
    Start(["声明 COSEM 类"]) --> Annotate["@CosemClass(id=..., version=...)"]
    Annotate --> Validate{"id 是否为正整数"}
    Validate -->|否| Error["抛出参数异常或拒绝注册"]
    Validate -->|是| Register["纳入对象目录"]
    Register --> End(["完成"])
```

图示来源
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)

**Section sources**   
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)

### DataDirectory 与 DataDirectoryImpl：对象注册与数据目录
- DataDirectory
  - 仅作为类型接口，约束服务器数据目录的结构。
- DataDirectoryImpl
  - 内部维护逻辑设备映射、连接上下文、对象实例缓存。
  - 提供对象实例的增删查改、属性读取与写入、方法调用的统一入口。
  - 对属性与方法进行访问权限校验，并结合安全套件判断认证状态。

```mermaid
classDiagram
    class DataDirectory {
    }
    class DataDirectoryImpl {
        -logicalDeviceMap : Map~Integer, CosemLogicalDevice~
        -connectionsData : Map~Long, ServerConnectionData~
        +addLogicalDevice(id, device)
        +get(logicalDeviceId, attributeAddress, connectionId)
        +set(logicalDeviceId, setParameter, connectionId)
        +invokeMethod(logicalDeviceId, params, connectionId)
    }
    class CosemLogicalDevice {
        -classes : Map~ObisCode, CosemClassInstance~
        +put(key, instance)
        +get(key) CosemClassInstance
    }
    class CosemClassInstance {
        -attributesMap : Map~Byte, Attribute~
        -methodsMap : Map~Byte, MethodAccessor~
        -instance : CosemInterfaceObject
        -cosemClass : CosemClass
        +putAttribute(id, attr)
        +putMethod(id, accessor)
        +getAttribute(id)
        +getMethod(id)
    }
    DataDirectoryImpl ..> CosemLogicalDevice : "包含"
    CosemLogicalDevice ..> CosemClassInstance : "包含"
    CosemClassInstance ..> CosemInterfaceObject : "持有实例"
    CosemClassInstance ..> CosemClass : "持有类元信息"
```

图示来源
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)

**Section sources**   
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)

### CosemSnInterfaceObject：短命名扩展
- 适用场景
  - 当使用短命名（Short Naming）时，对象需要通过基础名称与方法偏移量进行寻址。
- 新增能力
  - objectName：对象基础名。
  - firstMethodOffset：从最后一个属性到第一个方法的偏移量。
- 与基类的关系
  - 继承自 CosemInterfaceObject，复用实例标识与拦截器管理能力。

```mermaid
classDiagram
    class CosemSnInterfaceObject {
        -objectName : int
        -firstMethodOffset : int
        +CosemSnInterfaceObject(objectName, instanceId, firstMethodOffset, interceptor)
        +getObjectName() int
        +getFirstMethodOffset() int
    }
    CosemSnInterfaceObject --|> CosemInterfaceObject : "继承"
```

图示来源
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)

**Section sources**   
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)

### SampleClass：示例类完整解析
- 类级别注解
  - @CosemClass(id = 99)：将该类声明为 COSEM 类，类 ID 为 99。
- 属性定义
  - 通过 @CosemAttribute 声明属性 ID、数据类型、选择器与访问模式。
  - 示例中属性 d1 被定义为只读，并在 getter 中返回固定字节串数据。
- 方法实现
  - hello：无参方法，接收连接 ID，打印调用信息。
  - hello2：接收 DataObject 参数，演示参数消费与非法访问错误返回。
- 构造与实例化
  - 构造函数传入 OBIS 形式的实例标识与拦截器，确保对象可在数据目录中被正确寻址。
- 业务封装
  - 将业务逻辑封装在属性访问器与方法中，保持与协议层解耦。

```mermaid
classDiagram
    class SampleClass {
        +hello(conId)
        +hello2(datO) DataObject
        +getD1(sel) DataObject
        +setD1(d1, sel, connId) void
        -d1 : DataObject
    }
    SampleClass --|> CosemInterfaceObject : "继承"
```

图示来源
- [SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)

**Section sources**   
- [SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)

### 属性与方法访问流程
属性 GET/SET 与方法 ACTION 的统一处理流程如下：

```mermaid
flowchart TD
    Start(["收到请求"]) --> Resolve["根据逻辑设备ID与资源描述定位对象"]
    Resolve --> Found{"是否找到对象?"}
    Found -->|否| ErrObj["返回 OBJECT_UNDEFINED"]
    Found -->|是| CheckType["检查属性/方法是否存在"]
    CheckType --> TypeFound{"是否存在?"}
    TypeFound -->|否| ErrObj
    TypeFound -->|是| AccessCheck["检查访问权限与安全策略"]
    AccessCheck --> AuthOK{"认证通过?"}
    AuthOK -->|否| ErrDenied["返回 READ_WRITE_DENIED"]
    AuthOK -->|是| Dispatch["分发到属性访问器或方法访问器"]
    Dispatch --> Result["返回成功或业务错误码"]
    ErrObj --> End(["结束"])
    ErrDenied --> End
    Result --> End
```

图示来源
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)

**Section sources**   
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)

## 系统内置 COSEM 对象分类
本节按功能域对新增的系统内置 COSEM 对象进行分类说明，并指出它们在 COSEM 对象实现中的作用、属性集合、方法行为以及状态机语义。

```mermaid
graph TB
    Core["COSEM 对象核心<br/>CosemInterfaceObject / CosemSnInterfaceObject"] --> Prof["ProfileGeneric v1<br/>class_id=7"]
    Core --> PayA["Account<br/>class_id=111"]
    Core --> PayC["Credit<br/>class_id=112"]
    Core --> PayCh["Charge<br/>class_id=113"]
    Core --> Comp["CompactData<br/>class_id=62"]
    Core --> Prot["CosemDataProtection<br/>class_id=30"]
    Core --> Lim["Limiter<br/>class_id=71"]
    Core --> Mon["ParameterMonitor<br/>class_id=65"]
    Core --> Mbus["MbusClient<br/>class_id=72"]
    Core --> LoraS["LorawanSetup<br/>class_id=128"]
    Core --> LoraD["LorawanDiagnostic<br/>class_id=129"]
    DD["DataDirectoryImpl"] --> Prof
    DD --> PayA
    DD --> PayC
    DD --> PayCh
    DD --> Comp
    DD --> Prot
    DD --> Lim
    DD --> Mon
    DD --> Mbus
    DD --> LoraS
    DD --> LoraD
```

图示来源
- [ProfileGenericClass.java:59-68](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L59-L68)
- [Account.java:40-54](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Account.java#L40-L54)
- [Credit.java:35-47](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Credit.java#L35-L47)
- [Charge.java:39-52](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Charge.java#L39-L52)
- [CompactData.java:46-55](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CompactData.java#L46-L55)
- [CosemDataProtection.java:37-45](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java#L37-L45)
- [Limiter.java:31-38](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java#L31-L38)
- [ParameterMonitor.java:37-45](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java#L37-L45)
- [MbusClient.java:39-55](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/MbusClient.java#L39-L55)
- [LorawanSetup.java:36-48](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanSetup.java#L36-L48)
- [LorawanDiagnostic.java:34-46](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanDiagnostic.java#L34-L46)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)

### ProfileGeneric v1（class_id=7）
ProfileGenericClass 是 DLMS Blue Book Ed.16 4.3.6 定义的 Profile Generic 接口实现，class_id=7，version=1。它主要用于周期性采集其他 COSEM 对象的属性值，并将当前值与时间戳写入缓冲区。

- 关键属性
  - buffer：只读数组，保存最近采集的记录；每条记录包含被采集对象当前值与时间戳。
  - captureObjects：采集目标列表。
  - capturePeriod：采集周期。
  - sortMethod：排序方式，包括 FIFO、LIFO、最大优先、最小优先、最接近零、最远离零等。
  - sortObject：采集对象引用，结构体包含 class_id、logical_name、attribute_index。
  - entriesInUse：已使用条目数。
  - profileEntries：最大条目数。
- 关键方法
  - reset：清空缓冲区。
  - capture：读取 sortObject 指向的对象属性值，并与 Clock 对象的时间戳组合后写入 buffer。
- 状态与语义
  - 不维护持久状态机，但通过 sortMethod 与 sortObject 控制采集顺序与目标。
  - 若未配置 sort_object 或引用对象未知，capture 会抛出非法方法访问异常。
  - 时间戳优先取自 Clock 对象（class_id=8，实例 0.0.1.0.0.255），否则使用系统时间。
- 数据目录依赖
  - 通过 @CosemDataDirectory 注入 DataDirectoryImpl，以便根据 class_id、instanceId 与 attributeId 查询目标对象。

```mermaid
flowchart TD
    Start(["capture 调用"]) --> ReadSort["读取 sortObject"]
    ReadSort --> Valid{"sortObject 有效?"}
    Valid -->|否| Err["抛出 IllegalMethodAccessException"]
    Valid -->|是| ReadValue["读取目标对象属性值"]
    ReadValue --> GetTime["读取 Clock 时间戳"]
    GetTime --> Append["追加到 buffer"]
    Append --> UpdateCount["更新 entriesInUse"]
    UpdateCount --> End(["返回"])
```

图示来源
- [ProfileGenericClass.java:161-171](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L161-L171)
- [ProfileGenericClass.java:308-308](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L308-L308)
- [ProfileGenericClass.java:570-600](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L570-L600)

**Section sources**   
- [ProfileGenericClass.java:59-68](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L59-L68)
- [ProfileGenericClass.java:161-171](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L161-L171)
- [ProfileGenericClass.java:570-600](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L570-L600)

### Payment-domain：Account、Credit、Charge（class_id=111/112/113）
Payment-domain 由 Account、Credit、Charge 三个短命名 COSEM 对象组成，分别对应账户、信用额度与计费规则。它们继承 CosemSnInterfaceObject，并通过 @CosemClass 声明 class_id 与 version。

#### Account（class_id=111）
Account 是支付域的账户对象，保存账户模式、状态、可用信用、债务、参考列表与货币信息等。

- 关键属性
  - accountModeAndStatus：账户模式与状态结构体。
  - currentCreditInUse、currentCreditStatus：当前正在使用的信用数量与位图状态。
  - availableCredit、amountToClear、clearanceThreshold：可用信用、待清除金额、清除阈值。
  - aggregatedDebt：聚合债务。
  - creditReferenceList、chargeReferenceList：Credit 与 Charge 对象引用列表。
  - creditChargeConfiguration、tokenGatewayConfiguration：配置数组。
  - accountActivationTime、accountClosureTime：激活与关闭时间。
  - currency：货币结构体。
  - lowCreditThreshold、nextCreditAvailableThreshold：低信用阈值与下一次信用可用阈值。
  - maxProvision、maxProvisionPeriod：最大预授信与周期。
- 关键方法
  - activateAccount：将账户状态设置为 Active。
  - closeAccount：将账户状态设置为 Closed。
  - resetAccount：重置账户。
- 状态机语义
  - account_mode_and_status 中的 account_status 元素支持 New、Active、Closed 三种状态。
  - payment_mode 支持 Credit mode 与 Prepayment mode。
  - 实际动态属性计算（如汇总 Credit 与 Charge）由上层支付应用负责，该类仅存储与返回配置值。

**Section sources**   
- [Account.java:40-54](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Account.java#L40-L54)
- [Account.java:54-193](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Account.java#L54-L193)

#### Credit（class_id=112）
Credit 表示一次信用额度，包括当前余额、类型、优先级、预警阈值、上限、配置位、状态、预设金额、可用阈值与周期。

- 关键属性
  - currentCreditAmount：当前信用余额。
  - creditType：信用类型，包括 token、reserved、emergency、time_based、consumption_based。
  - priority、warningThreshold、limit：优先级、预警阈值与上限。
  - creditConfiguration：位串配置，例如是否需要确认才能选择或调用。
  - creditStatus：状态枚举，包括 Enabled、Selectable、Selected/Invoked、In use、Exhausted。
  - presetCreditAmount、creditAvailableThreshold、period：预设金额、可用阈值与周期。
- 关键方法
  - updateAmount：调整当前信用余额，并根据新余额更新 creditStatus。
  - setAmountToValue：设置绝对余额，并返回旧值。
  - invokeCredit：触发信用调用，驱动状态机进入 Selected/Invoked 或 In use 等状态。
- 状态机语义
  - credit_status 遵循 DLMS UA 1000-1-2 4.6.3.5.8 的状态表，updateAmount 与 invokeCredit 共同驱动状态迁移。
  - configurationBitSet 支持按位检查是否需要确认等配置。

**Section sources**   
- [Credit.java:35-47](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Credit.java#L35-L47)
- [Credit.java:47-169](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Credit.java#L47-L169)

#### Charge（class_id=113）
Charge 表示计费规则，包括已付总额、计费类型、优先级、主动与被动单位计费结构、激活时间、周期、配置、最后采集时间与金额、剩余总额与比例。

- 关键属性
  - totalAmountPaid：已付总额。
  - chargeType：计费类型，包括 consumption_based、time_based、payment_event_based。
  - unitChargeActive、unitChargePassive：主动与被动单位计费结构。
  - unitChargeActivationTime、period：激活时间与周期。
  - chargeConfiguration：配置位串，例如百分比计费、连续计费。
  - lastCollectionTime、lastCollectionAmount：上次采集时间与金额。
  - totalAmountRemaining、proportion：剩余总额与比例。
- 关键方法
  - updateUnitCharge：更新 passive 结构中的 charge_table，支持覆盖或追加元素。
  - activatePassiveUnitCharge：将 passive 复制到 active。
  - collect：执行采集，更新 totalAmountPaid、lastCollectionTime、lastCollectionAmount。
  - updateTotalAmountRemaining、setTotalAmountRemaining：更新剩余总额。
- 计费语义
  - unit_charge_active/passive 结构体中的 charge_table 用于表达单价表；updateUnitCharge 维护该表结构。
  - 该类保留配置与统计值，但不实现完整计量应用逻辑。

**Section sources**   
- [Charge.java:39-52](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Charge.java#L39-L52)
- [Charge.java:52-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Charge.java#L52-L200)

### CompactData（class_id=62）与 CosemDataProtection（class_id=30）
CompactData 与 CosemDataProtection 都属于数据访问增强类：前者用于紧凑编码多属性采样数据，后者用于受保护的数据与受保护的方法调用包装。

#### CompactData（class_id=62）
CompactData 实现 DLMS UA 1000-1 Part 2 Ed.16 4.3.10，使用 CompactArray 编码捕获多个 COSEM 对象属性值。

- 关键属性
  - compactBuffer：紧凑编码后的八位字节串。
  - captureObjects：要捕获的属性引用列表。
  - templateId：模板标识。
  - templateDescription：类型模板，描述被捕获属性的数据类型序列。
  - captureMethod：显式捕获或隐式捕获。
- 关键方法
  - reset：清空 compactBuffer。
  - capture：读取 captureObjects 指定属性，按 templateDescription 编码后写入 compactBuffer。
- 捕获语义
  - 若 capture_method 为隐式，则在读取 compact_buffer 前自动捕获。
  - 修改 capture_objects 会清空 compactBuffer 与 templateDescription，并在条件允许时立即重建模板。
  - dataDirectory 用于根据 class_id、logical_name、attribute_index 读取目标属性。

**Section sources**   
- [CompactData.java:46-55](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CompactData.java#L46-L55)
- [CompactData.java:55-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CompactData.java#L55-L200)

#### CosemDataProtection（class_id=30）
CosemDataProtection 实现 DLMS UA 1000-1 Part 2 Ed.16 4.4.9，提供受保护属性与受保护方法调用的最小实现。

- 关键属性
  - protectionBuffer：受保护数据。
  - protectionObjectList：参与保护的对象属性列表。
  - protectionParametersGet、protectionParametersSet：GET/SET 保护参数。
  - requiredProtection：所需保护类型。
- 关键方法
  - getProtectedAttributes：返回受保护参数与当前 protectionBuffer。
  - setProtectedAttributes：校验请求结构并写入 protectionBuffer。
  - invokeProtectedMethod：校验 object_method、protection_parameters 与 protected_method_invocation_parameters，记录日志并返回空返回值。
- 行为特征
  - 当前实现只做结构与类型校验、日志记录与回显，不实现真正的加密验证或解密。
  - methodActionLog 保存最近的方法调用成功或失败记录。

**Section sources**   
- [CosemDataProtection.java:37-45](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java#L37-L45)
- [CosemDataProtection.java:45-209](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java#L45-L209)

### Limiter（class_id=71）与 ParameterMonitor（class_id=65）
Limiter 与 ParameterMonitor 属于监控与限制类：前者用于阈值监控与紧急预案，后者用于参数清单与完整性校验。

#### Limiter（class_id=71）
Limiter 是纯存储型实现，保存被监控值引用、正常/活动/紧急阈值、持续时间、紧急预案、组 ID 列表与动作。

- 关键属性
  - monitoredValue：value_definition 结构体。
  - thresholdActive、thresholdNormal、thresholdEmergency：三类阈值。
  - minOverThresholdDuration、minUnderThresholdDuration：超阈/低于阈的最小持续时间。
  - emergencyProfile、emergencyProfileGroupIdList、emergencyProfileActive：紧急预案与激活标志。
  - actions：超限动作结构体。
- 状态语义
  - 该类不实现值监控与动作执行，只存储配置值；实际监控与应用逻辑由上层实现。

**Section sources**   
- [Limiter.java:31-38](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java#L31-L38)
- [Limiter.java:38-169](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java#L38-L169)

#### ParameterMonitor（class_id=65）
ParameterMonitor 维护被监控参数列表、列表名称、哈希算法、值摘要与参数值结构。

- 关键属性
  - changedParameter：最近变化的参数。
  - captureTime：变化值捕获时间。
  - parameterList：参数列表元素数组。
  - parameterListName：参数列表名称。
  - hashAlgorithmId：哈希算法标识。
  - parameterValueDigest：参数值摘要。
  - parameterValues：参数值结构体。
- 关键方法
  - addParameter：向 parameterList 添加元素，重复元素保持不变。
  - deleteParameter：删除指定元素，不存在则失败。
- 行为语义
  - 自动捕获 changed_parameter 与 digest 计算未实现；该方法主要负责列表维护与结构校验。

**Section sources**   
- [ParameterMonitor.java:37-45](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java#L37-L45)
- [ParameterMonitor.java:45-219](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java#L45-L219)

### MbusClient（class_id=72）
MbusClient 是 EN 13757 系列标准相关的 M-Bus 客户端接口实现，class_id=72，version=2。

- 关键属性
  - mbusPortReference、captureDefinition、capturePeriod：端口引用、采集定义与周期。
  - primaryAddress、identificationNumber、manufacturerId、version、deviceType、accessNumber：设备地址与身份。
  - status、alarm、configuration、encryptionKeyStatus、configurationExtension：状态、告警、配置与密钥状态。
  - invocationStatus：方法调用状态数组。
- 关键方法
  - slaveInstall、slaveDeinstall、capture、resetAlarm、synchronizeClock、dataSend、setEncryptionKey、transferKey、transferSecurityInformation、invocationsReset。
- 行为语义
  - 地址管理、invocation_status 记账与 encryption_key_status 跟踪在本实现中完成。
  - 实际 M-Bus 从设备通信不在范围内；部分方法记录成功调用状态或返回空安全信息。

**Section sources**   
- [MbusClient.java:39-55](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/MbusClient.java#L39-L55)
- [MbusClient.java:55-200](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/MbusClient.java#L55-L200)

### LoRaWAN Setup（class_id=128）与 LoRaWAN Diagnostic（class_id=129）
LoRaWAN Setup 与 Diagnostic 分别描述 LoRaWAN 设备的配置与诊断计数器。

#### LorawanSetup（class_id=128）
LorawanSetup 镜像 LoRaWAN 1.0.3 设备的参数化，包括设备类、连接状态、发射功率、ADR、区域参数、设备操作、调制解调器版本、devAddr、加入策略与组播参数。

- 关键属性
  - deviceClass：Class A/B/C。
  - state：未连接、连接中、曾连接、已连接、连接错误。
  - maxTransmitEirpSetting、adrMode、regionalParameters、deviceOperation、modemVersions、devAddr、joinStrategy、multicastsParameters。
- 关键方法
  - disconnectFromNetwork：断开网络，状态设为 Connecting。
  - changeClass：切换 Class A/B/C。
  - changeRegion：修改区域参数，要求处于非连接状态。
- 状态语义
  - state 反映 LoRaWAN 网络连接状态；changeRegion 在 CONNECTED 状态下会被拒绝。

**Section sources**   
- [LorawanSetup.java:36-48](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanSetup.java#L36-L48)
- [LorawanSetup.java:48-212](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanSetup.java#L48-L212)

#### LorawanDiagnostic（class_id=129）
LorawanDiagnostic 提供内部错误码与上下行帧计数、MAC 命令计数、丢包率、RSSI 与 SNR 等诊断指标。

- 关键属性
  - internalErrorCode、outFramesUCounter、outFramesCCounter、inFramesUCounter、inFramesCCounter。
  - inMacCommandCounter、inMacAnsErrorCounter、inMacIgnoredCounter。
  - inPer、inMeanRssiRx1、inMeanSnrRx1、inMeanRssiRx2、inMeanSnrRx2。
- 关键方法
  - reset：将所有计数器清零。
- 行为语义
  - 所有诊断计数器初始为零结构，由服务器应用通过 setter 发布测量值。

**Section sources**   
- [LorawanDiagnostic.java:34-46](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanDiagnostic.java#L34-L46)
- [LorawanDiagnostic.java:46-230](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanDiagnostic.java#L46-L230)

## 依赖关系分析
- 组件耦合
  - CosemInterfaceObject 是对象模型的核心，被 SampleClass 等具体对象继承。
  - DataDirectoryImpl 依赖 CosemInterfaceObject 的实例，并通过 CosemClass 注解获取类元信息。
  - CosemSnInterfaceObject 扩展了短命名相关的能力，同时复用基类的实例标识与拦截器。
  - 新增系统类大多继承 CosemSnInterfaceObject，并由 DataDirectoryImpl 统一管理。
- 外部依赖
  - ObisCode：用于表示对象实例标识。
  - DataObject：统一的 COSEM 数据类型容器。
  - SecuritySuite 与 AuthenticationMechanism：用于安全策略与认证机制判定。
- 潜在循环依赖
  - 当前结构未见明显循环依赖；对象实例与访问器之间通过 DataDirectoryImpl 集中调度，降低了耦合度。

```mermaid
graph TB
    CI["CosemInterfaceObject"] --> SC["SampleClass"]
    CC["CosemClass"] --> DD["DataDirectoryImpl"]
    CSN["CosemSnInterfaceObject"] --> CI
    DD --> CI
    DD --> CC
    DD --> PG["ProfileGenericClass"]
    DD --> PAY["Account / Credit / Charge"]
    DD --> CD["CompactData / CosemDataProtection"]
    DD --> LM["Limiter / ParameterMonitor"]
    DD --> MB["MbusClient"]
    DD --> LW["LorawanSetup / LorawanDiagnostic"]
```

图示来源
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)
- [ProfileGenericClass.java:59-68](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ProfileGenericClass.java#L59-L68)
- [Account.java:40-54](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Account.java#L40-L54)
- [Credit.java:35-47](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Credit.java#L35-L47)
- [Charge.java:39-52](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Charge.java#L39-L52)
- [CompactData.java:46-55](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CompactData.java#L46-L55)
- [CosemDataProtection.java:37-45](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/CosemDataProtection.java#L37-L45)
- [Limiter.java:31-38](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Limiter.java#L31-L38)
- [ParameterMonitor.java:37-45](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/ParameterMonitor.java#L37-L45)
- [MbusClient.java:39-55](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/MbusClient.java#L39-L55)
- [LorawanSetup.java:36-48](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanSetup.java#L36-L48)
- [LorawanDiagnostic.java:34-46](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/LorawanDiagnostic.java#L34-L46)

## 性能与内存优化
- 对象实例缓存
  - DataDirectoryImpl 使用 Map 缓存逻辑设备与对象实例，减少反射与查找开销。
- 访问控制快速路径
  - 属性与方法访问前进行权限与认证检查，尽早失败，避免不必要的业务计算。
- 排序与枚举
  - 对属性与方法集合进行排序后返回，便于客户端与工具展示，但需注意频繁排序带来的成本；建议在静态构建阶段完成排序。
- 内存优化建议
  - 避免在属性 getter 中创建大量临时对象，尽量复用 DataObject 或缓存常用数据。
  - 对于大对象，考虑懒加载与分块传输，结合选择性访问描述减少带宽占用。
  - 合理设置对象实例的生命周期，会话结束后及时清理连接上下文，防止内存泄漏。
  - ProfileGenericClass 的 buffer 应限制 profileEntries，避免无限增长。
  - CompactData 的 compactBuffer 应避免反复重建大型字节数组；应在模板稳定时复用模板描述。
  - CosemDataProtection 的 methodActionLog 应按需限制长度，防止长期运行后日志膨胀。

[本节为通用性能指导，不直接分析具体文件]

## 故障排查指南
- 常见问题与原因
  - 对象未定义（OBJECT_UNDEFINED）
    - 可能由于逻辑设备 ID 或对象实例标识不正确，或未在数据目录中注册。
  - 读写拒绝（READ_WRITE_DENIED）
    - 属性或方法设置为 NO_ACCESS、WRITE_ONLY 或要求认证而未认证。
  - 类型不匹配（TYPE_UNMATCHED）
    - 设置的 DataObject 类型与属性声明不一致。
  - ProfileGenericClass.capture 失败
    - 未配置 sort_object，或 sort_object 引用的对象不存在。
  - CompactData 模板或缓冲区异常
    - capture_objects 未正确配置，或 capture_method 与 compactBuffer 状态不一致。
  - CosemDataProtection 方法调用失败
    - 请求结构体字段数量或类型不符合规范。
  - Limiter 与 ParameterMonitor 未产生预期行为
    - 这些类当前多为纯存储实现，实际监控、采集与动作执行需由上层应用驱动。
  - MbusClient 或 LoRaWAN 对象未建立真实通信
    - 这些类仅实现本地状态与属性管理，底层总线或无线栈通信由服务器应用集成。
- 排查步骤
  - 确认 COSEM 类已添加 @CosemClass 注解，且 class_id 有效。
  - 检查对象的实例标识是否与 OBIS 地址一致。
  - 查看属性与方法访问模式是否满足当前安全策略。
  - 核对 DataObject 类型与属性声明是否匹配。
  - 对于系统类，确认其 class_id 与版本是否符合 DLMS Blue Book 或 UA 1000-1-2 的要求。

**Section sources**   
- [DataDirectoryImpl.java:1-402](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L402)

## 结论
- CosemInterfaceObject 提供了统一的 COSEM 对象抽象，简化实例标识与拦截器的管理。
- CosemClass 注解是对象注册的起点，确保框架能发现并描述 COSEM 类。
- DataDirectoryImpl 是对象生命周期与访问控制的中心，集中处理逻辑设备、对象实例、属性与方法。
- CosemSnInterfaceObject 为短命名场景提供必要支持。
- SampleClass 展示了属性与方法的标准实现模式，便于扩展自定义业务对象。
- 新增系统类覆盖了数据采集（ProfileGeneric、CompactData）、支付域（Account、Credit、Charge）、数据保护（CosemDataProtection）、监控限制（Limiter、ParameterMonitor）、通信接口（MbusClient、LoRaWAN Setup/Diagnostic）等典型 DLMS 应用场景。
- 遵循访问控制规则与内存优化建议，可以显著提升系统的稳定性与性能。