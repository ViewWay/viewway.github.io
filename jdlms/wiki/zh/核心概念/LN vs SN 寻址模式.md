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

# LN 与 SN 寻址模式

<cite>
**本文引用的文件 **
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [SnObjectInfo.java](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java)
- [ClientServerLnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java)
- [ClientServerSnTest.java](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
- [LnActionProcessor.java](file://src/main/java/org/openmuc/jdlms/app/client/LnActionProcessor.java)
- [SnActionProcessor.java](file://src/main/java/org/openmuc/jdlms/app/client/SnActionProcessor.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构中的 LN 与 SN 相关位置](#项目结构中的-ln-与-sn-相关位置)
3. [核心概念对比](#核心概念对比)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [性能、内存与网络开销对比](#性能内存与网络开销对比)
7. [适用场景与选型指南](#适用场景与选型指南)
8. [Java 使用示例与调用流程](#java-使用示例与调用流程)
9. [迁移指南](#迁移指南)
10. [最佳实践建议](#最佳实践建议)
11. [故障排查](#故障排查)
12. [结论](#结论)

## 引言
本文件围绕 jDLMS 实现中的两种 DLMS/COSEM 寻址方式展开：LN（Logical Name，逻辑名称）与 SN（Short Name，短名称）。LN 通过 OBIS 编码的字符串地址定位 COSEM 对象属性，可读性强、适合复杂对象层次；SN 通过数值型短名称访问对象，传输更高效、内存占用更少，更适合资源受限设备。文档从代码实现出发，解释两种模式的内部差异、PDU 构造方式、分块传输行为、错误处理机制，并给出迁移路径和选型建议。

## 项目结构中的 LN 与 SN 相关位置
- LN 客户端连接实现位于 `DlmsLnConnection`，负责基于 `GET`/`SET`/`ACTION` 的标准 LN 语义。
- SN 客户端连接实现位于 `DlmsSnConnection`，负责基于短名称变量名的 Read/Write/Parameterized Access。
- 统一属性地址抽象为 `AttributeAddress`，支持 LN 的 OBIS 实例 ID。
- OBIS 编码由 `ObisCode` 管理，支持多种字符串格式和字节数组。
- SN 对象的短名映射信息封装在 `SnObjectInfo`，并提供从当前 SN 连接拉取 LN→SN 映射的工具方法。
- 集成测试分别验证 LN 与 SN 的数据读写、大对象分块、事件通知和安全机制。
- 命令行工具中分别提供 LN 与 SN 的对象扫描处理器。

```mermaid
graph TB
    Client["客户端应用<br/>业务代码"] --> Builder["连接构建器<br/>TcpConnectionBuilder"]
    Builder --> LnConn["DlmsLnConnection<br/>LN 寻址"]
    Builder --> SnConn["DlmsSnConnection<br/>SN 寻址"]
    LnConn --> PduGet["GET / SET / ACTION PDU"]
    SnConn --> PduRead["Read / Write / Parameterized Access PDU"]
    PduGet --> Transport["会话层与传输层"]
    PduRead --> Transport
    Transport --> Server["DLMS 服务器"]
```

**图示来源**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

**章节来源**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

## 核心概念对比
- LN（逻辑名称）
  - 地址形式：OBIS 编码的字符串地址，例如标准 OBIS 格式或点分十进制格式。
  - 典型特征：可读性强，适合描述复杂的对象层次和通道信息。
  - 协议语义：主要使用 GET、SET、ACTION 服务，支持选择性访问、数据块传输、批量操作。
- SN（短名称）
  - 地址形式：数值型短名称，通常以基础名称加上属性或方法的偏移计算得到变量名。
  - 典型特征：传输效率高，内存占用少，适合资源受限设备。
  - 协议语义：主要使用 Read、Write、Parameterized Access，并通过关联对象的对象列表获取 LN→SN 映射。

| 维度 | LN | SN |
|---|---|---|
| 地址表示 | OBIS 字符串 | 数值型短名称 |
| 可读性 | 高 | 低 |
| 传输效率 | 一般 | 更高 |
| 内存占用 | 相对更高 | 更低 |
| 复杂对象层次支持 | 强 | 依赖映射表 |
| 批量能力 | GET 列表、SET 列表、ACTION 列表 | 支持多引用时需协商 |
| 大对象传输 | GET_DATA_BLOCK、SET_DATA_BLOCK、ACTION_PBLOCK | Read DATA_BLOCK_RESULT |
| 典型场景 | 通用 DLMS 设备、复杂对象模型 | 资源受限设备、高效传输优先 |

**章节来源**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

## 架构总览
LN 与 SN 共享上层接口 `DlmsConnection`，但底层 PDU 构造与数据处理不同：
- LN 使用 `GET_Request_Normal`、`GET_Request_With_List`、`Set_Request_*`、`Action_Request_*` 等 PDU。
- SN 使用 `ReadRequest`、`WriteRequest` 以及 `Parameterized_Access` 进行变量访问。
- SN 维护 `ObisCode → SnObjectInfo` 映射，用于将 LN 地址解析到短名称。

```mermaid
classDiagram
    class DlmsLnConnection {
        +get(priority, params) List~GetResult~
        +set(priority, params) List~AccessResultCode~
        +action(priority, params) List~MethodResult~
        -createGetPdu(id, params) COSEMpdu
        -sendSetAsBlocks(id, param) void
        -processActionWithPblock(id, response) List~MethodResult~
    }

    class DlmsSnConnection {
        +get(highPriority, params) List~GetResult~
        +set(highPriority, params) List~AccessResultCode~
        +action(priority, params) List~MethodResult~
        -buildAddressSpec(attributeAddress) Variable_Access_Specification
        -accessSnObjectInfo(cosemResourceDescriptor) SnObjectInfo
        -initializeLnMap() void
        -getVariableInfo(param) SnObjectInfo
    }

    class AttributeAddress {
        +toDescriptor() Cosem_Attribute_Descriptor
        +getAccessSelection() SelectiveAccessDescription
    }

    class ObisCode {
        +asShortObisCodeString() String
        +asHexCodeString() String
        +bytes() byte[]
    }

    class SnObjectInfo {
        +getBaseName() int
        +getClassId() int
        +getVersion() int
        +retrieveLnSnSnMappingFrom(connection) Map~ObisCode, SnObjectInfo~
    }

    DlmsLnConnection --> AttributeAddress : "使用"
    DlmsSnConnection --> AttributeAddress : "转换地址"
    DlmsSnConnection --> SnObjectInfo : "维护映射"
    AttributeAddress --> ObisCode : "包含实例ID"
```

**图示来源**
- [DlmsLnConnection.java:1-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L552)
- [DlmsSnConnection.java:1-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L614)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

## 详细组件分析

### LN 寻址模式分析
LN 的核心是 `DlmsLnConnection`，它直接构建标准 DLMS PDU，支持：
- 单属性 GET 与批量 GET 列表。
- 选择性访问（Selective Access），当连接未协商该能力时抛出非法参数异常。
- 大数据块 GET 响应（`GET_RESPONSE_WITH_DATABLOCK`），循环请求下一个数据块。
- SET 列表与数据块写（`SET_REQUEST_WITH_FIRST_DATABLOCK`/`SET_REQUEST_WITH_DATABLOCK`）。
- ACTION 列表与分块 Action PBlock。

```mermaid
flowchart TD
    Start(["LN get 入口"]) --> CheckEmpty{"参数列表是否为空？"}
    CheckEmpty -->|是| ReturnEmpty["返回空结果"]
    CheckEmpty -->|否| BuildPdu["构建 GET PDU<br/>Normal 或 With_List"]
    BuildPdu --> SizeCheck{"PDU 是否超过最大发送大小？"}
    SizeCheck -->|是且多条| Fallback["逐项单独 GET"]
    SizeCheck -->|是且单条| ThrowError["抛出 GET_REQUEST_TOO_LARGE"]
    SizeCheck -->|否| Send["发送 PDU"]
    Send --> ResponseType{"响应类型？"}
    ResponseType -->|NORMAL| ConvertNormal["转换为 GetResult"]
    ResponseType -->|WITH_DATABLOCK| ReadBlocks["读取数据块序列"]
    ResponseType -->|WITH_LIST| ConvertList["转换列表结果"]
    ReadBlocks --> End(["返回结果"])
    ConvertNormal --> End
    ConvertList --> End
```

**图示来源**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)

**章节来源**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)

### SN 寻址模式分析
SN 的核心是 `DlmsSnConnection`，它通过短名称变量名访问对象：
- 首次访问未知对象时，尝试通过关联对象的对象列表查询其短名称、类 ID 与版本。
- 如果未协商 Parameterized Access，则无法执行需要参数化的动作。
- 对于读操作，支持 `DATA_BLOCK_RESULT` 分块重组。
- 对写操作，若不支持 WRITE 协商特性，则逐项返回访问拒绝。
- 对方法调用，SN 使用 Read 模拟 Method Call，并通过 `Parameterized_Access` 传递参数。

```mermaid
sequenceDiagram
    participant App as "应用"
    participant SnConn as "DlmsSnConnection"
    participant Assoc as "Association 对象"
    participant Device as "DLMS 设备"

    App->>SnConn: "get(AttributeAddress)"
    SnConn->>SnConn: "buildAddressSpec(AttributeAddress)"
    alt 短名映射缺失
        SnConn->>Assoc: "读取对象列表 Filter"
        Assoc-->>SnConn: "返回 BaseName/ClassId/Version"
        SnConn->>SnConn: "缓存 ObisCode -> SnObjectInfo"
    end
    SnConn->>Device: "发送 ReadRequest(Variable_Access_Specification)"
    alt 数据块响应
        Device-->>SnConn: "DATA_BLOCK_RESULT"
        SnConn->>Device: "请求下一数据块"
        loop 直到 last_block
            Device-->>SnConn: "DATA_BLOCK_RESULT"
        end
    else 正常数据
        Device-->>SnConn: "DATA"
    end
    SnConn-->>App: "GetResult"
```

**图示来源**
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

**章节来源**
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

### 地址与映射数据结构
- `AttributeAddress` 统一描述要访问的属性，包含类 ID、OBIS 实例 ID、属性 ID 与选择性访问描述。
- `ObisCode` 支持多种 OBIS 字符串格式，并暴露字节数组、十六进制字符串、短 OBIS 字符串等方法。
- `SnObjectInfo` 保存短名映射信息（基础名称、类 ID、版本），并提供从 SN 连接拉取映射表的静态方法。

```mermaid
erDiagram
  ATTRIBUTE_ADDRESS {
    int class_id
    string instance_id
    int attribute_id
    SelectiveAccessDescription access_selection
  }

  OBIS_CODE {
    byte[] bytes
    string short_obis_string
    string hex_code_string
  }

  SN_OBJECT_INFO {
    int base_name
    int class_id
    int version
  }

  ATTRIBUTE_ADDRESS ||--|| OBIS_CODE : "instance_id"
  SN_OBJECT_INFO ||--o{ ATTRIBUTE_ADDRESS : "通过 ObisCode 查找"
```

**图示来源**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

**章节来源**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)

## 性能、内存与网络开销对比
- 地址长度
  - LN 地址通常为 OBIS 字符串，编码后仍携带更多上下文信息，增加报文体积。
  - SN 地址为数值型短名称，报文更紧凑。
- PDU 构造复杂度
  - LN 需构建 `Cosem_Attribute_Descriptor` 与 `Cosem_Object_Instance_Id`，并可能附加选择性访问描述。
  - SN 需计算变量名（基础名称+偏移），并使用 `Parameterized_Access` 传递选择器与参数。
- 分块传输
  - LN 支持 GET_DATA_BLOCK、SET_DATA_BLOCK、ACTION_PBLOCK。
  - SN 通过 `DATA_BLOCK_RESULT` 与 `Block_Number_Access` 进行数据块读取。
- 内存占用
  - SN 连接维护 `ObisCode → SnObjectInfo` 映射，首次扫描会占用额外内存，但后续访问更快。
  - LN 无需短名映射，内存压力更小，但每次请求都携带完整 OBIS 地址。

[本节为通用性能讨论，不直接分析具体源码行]

## 适用场景与选型指南
- 选择 LN 的场景
  - 设备对象模型复杂，需要表达多层级、通道与介质信息。
  - 需要广泛兼容标准 DLMS 工具链。
  - 对可读性与可诊断性要求较高。
- 选择 SN 的场景
  - 设备资源受限，希望减少报文体积与内存占用。
  - 高频小数据包访问，追求更高吞吐。
  - 已建立稳定对象清单，便于维护短名映射。

选型决策建议：
- 若设备同时支持 LN 与 SN，可根据业务优先级选择：
  - 面向调试与兼容性优先 → LN。
  - 面向性能与资源优化 → SN。
- 若设备仅支持 SN，必须维护好 LN→SN 映射，并在连接建立后初始化映射表。

[本节为通用指导，不直接分析具体源码行]

## Java 使用示例与调用流程

### LN 示例
- 创建 TCP 连接并访问对象：
  - 参考 `SampleClient` 中的连接构建与属性读取流程。
  - 使用 `AttributeAddress(AssociationLnAttribute.OBJECT_LIST, "0.0.40.0.0.255")` 获取对象列表。
- 集成测试展示了 LN 的大对象写入、Action 分块与安全套件配置。

**章节来源**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [ClientServerLnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L1-L200)
- [ClientServerLnTest.java:201-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L201-L475)

### SN 示例
- 创建 SN 连接：
  - 在 `TcpConnectionBuilder` 上设置 `ReferencingMethod.SHORT`。
  - 服务器端也需设置 `setRefernceingMethod(ReferencingMethod.SHORT)`。
- 读取对象：
  - 使用 `AttributeAddress(SnTestCosemClass.CLASS_ID, SnTestCosemClass.ID, 2)`。
  - 响应按条目顺序返回，即使混合了有效与无效地址。
- 大对象读取：
  - 自动分块重组，最终返回完整字节数组。
- 事件与信息报告：
  - SN 关联的信息报告通过回调接收，变量名基于短名计算。

**章节来源**
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [ClientServerSnTest.java:201-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L201-L259)

### 调用流程时序图

#### LN GET 调用流程
```mermaid
sequenceDiagram
    participant App as "应用"
    participant LnConn as "DlmsLnConnection"
    participant Session as "会话层"
    participant Device as "DLMS 设备"

    App->>LnConn: "get(AttributeAddress)"
    LnConn->>LnConn: "createGetPdu()"
    LnConn->>Session: "发送 GET PDU"
    Session->>Device: "转发请求"
    Device-->>Session: "GET_Response"
    Session-->>LnConn: "返回响应"
    LnConn->>LnConn: "转换 Normal/DataBlock/List"
    LnConn-->>App: "GetResult"
```

**图示来源**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)

#### SN READ 调用流程
```mermaid
sequenceDiagram
    participant App as "应用"
    participant SnConn as "DlmsSnConnection"
    participant Assoc as "Association"
    participant Device as "DLMS 设备"

    App->>SnConn: "get(AttributeAddress)"
    SnConn->>SnConn: "buildAddressSpec"
    alt 映射缺失
        SnConn->>Assoc: "读取对象列表 Filter"
        Assoc-->>SnConn: "BaseName/ClassId/Version"
    end
    SnConn->>Device: "ReadRequest(Variable_Access_Specification)"
    alt DATA_BLOCK_RESULT
        Device-->>SnConn: "DATA_BLOCK_RESULT"
        SnConn->>Device: "请求下一数据块"
        loop 直到 last_block
            Device-->>SnConn: "DATA_BLOCK_RESULT"
        end
    else DATA
        Device-->>SnConn: "DATA"
    end
    SnConn-->>App: "GetResult"
```

**图示来源**
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

## 迁移指南

### 从 LN 迁移到 SN
- 步骤一：确认设备支持 SN 并启用短名引用。
  - 服务器端设置 `setRefernceingMethod(ReferencingMethod.SHORT)`。
- 步骤二：构建 SN 连接。
  - 客户端 `TcpConnectionBuilder.setReferencingMethod(ReferencingMethod.SHORT)`。
- 步骤三：初始化 LN→SN 映射。
  - 首次访问对象时，`DlmsSnConnection` 会自动通过关联对象列表查询映射。
  - 也可通过 `SnObjectInfo.retrieveLnSnMappingFrom(connection)` 主动拉取映射表。
- 步骤四：替换业务代码中的属性访问逻辑。
  - 保持 `AttributeAddress` 不变，但确保设备端正确注册短名对象。
- 步骤五：验证读、写、方法与事件。
  - 使用 SN 集成测试作为参考，关注分块传输与错误处理。

**章节来源**
- [ClientServerSnTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L1-L200)
- [SnObjectInfo.java:1-140](file://src/main/java/org/openmuc/jdlms/SnObjectInfo.java#L1-L140)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)

### 从 SN 迁移回 LN
- 步骤一：恢复服务器默认引用方法为 LN。
- 步骤二：客户端不再设置 `ReferencingMethod.SHORT`。
- 步骤三：继续使用 OBIS 字符串地址访问对象。
- 步骤四：清理或停用 SN 映射缓存。

[本节为通用迁移指导，不直接分析具体源码行]

## 最佳实践建议
- 明确设备能力
  - 先检测设备支持的引用方法与协商特性（如 MULTIPLE_REFERENCES、PARAMETERIZED_ACCESS、WRITE）。
- 合理选择寻址模式
  - 面向兼容与可读性选 LN。
  - 面向性能与资源优化选 SN。
- 管理 SN 映射
  - 首次连接后拉取映射表，避免频繁查询对象列表。
  - 定期校验映射一致性，尤其是对象变更后。
- 控制 PDU 大小
  - LN 场景下注意 `maxSendPduSize()`，避免 GET 请求过大。
  - SN 场景下利用分块读取，避免一次性加载大数据。
- 错误处理
  - LN：区分 NORMAL、DATABLOCK、LIST 响应类型。
  - SN：区分 DATA、DATA_ACCESS_ERROR、DATA_BLOCK_RESULT。

[本节为通用指导，不直接分析具体源码行]

## 故障排查
- LN 常见问题
  - GET 请求过大：当单个 GET PDU 超过最大发送尺寸且非列表场景，抛出 `GET_REQUEST_TOO_LARGE`。
  - 选择性访问不支持：连接未协商 SELECTIVE_ACCESS 却传入访问选择描述，抛出非法参数异常。
  - 数据块传输中断：设备未正确应答数据块编号，导致异常。
- SN 常见问题
  - 短名映射缺失：首次访问未知对象时，若无法读取对象列表，抛出 IO 异常。
  - 方法调用失败：未协商 READ 或 PARAMETERIZED_ACCESS，所有方法调用返回失败。
  - 写操作不被允许：未协商 WRITE，逐条返回访问拒绝。
- 事件与信息报告
  - LN 通过事件通知回调接收。
  - SN 通过信息报告回调接收，变量名基于短名计算。

**章节来源**
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsLnConnection.java:201-552](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L201-L552)
- [DlmsSnConnection.java:201-614](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L201-L614)
- [ClientServerLnTest.java:201-475](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerLnTest.java#L201-L475)
- [ClientServerSnTest.java:201-259](file://src/itest/java/org/openmuc/jdlms/itest/ClientServerSnTest.java#L201-L259)

## 结论
LN 与 SN 寻址模式各有优势：LN 强调可读性与复杂对象层次表达能力，SN 强调传输效率与资源节省。在实际项目中，应根据设备能力、业务需求与运维目标进行选择与组合使用。通过 jDLMS 提供的 `DlmsLnConnection` 与 `DlmsSnConnection`，开发者可以灵活构建连接、处理分块传输、管理对象映射，并以统一的 `AttributeAddress` 抽象简化跨模式的访问逻辑。迁移时，建议先评估设备能力，再制定映射管理与错误处理策略，以确保系统稳定与性能达标。