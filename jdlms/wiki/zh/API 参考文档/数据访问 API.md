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

# 数据访问 API

<cite>
**本文引用的文件**   
- [DlmsConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [SelectiveAccessDescription.java](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java)
- [SetParameter.java](file://src/main/java/org/openmuc/jdlms/SetParameter.java)
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [GetResult.java](file://src/main/java/org/openmuc/jdlms/GetResult.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)
- [AccessResultCode.java](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java)
- [MethodResultCode.java](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [ObisCode.java](file://src/main/java/org/openmuc/jdlms/ObisCode.java)
- [ConformanceSetting.java](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java)
- [WriteRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
</cite>

## 更新摘要

**变更内容**  
- 新增“短名称引用连接与分块写入行为”章节，说明 `DlmsSnConnection` 对 SN SET 写操作的透明分块传输。
- 补充 `set()` 在参数超过最大 PDU 大小时的自动分块语义、错误码和行为约束。
- 补充服务端 `WriteRequestProcessor` 的 write-data-block-access 接收流程、序号确认和重组装机制。
- 更新结果码说明，明确 `OBJECT_CLASS_INCONSISTENT` 和 `READ_WRITE_DENIED` 在分块写入中的含义。
- 扩展性能与可靠性注意事项，增加与服务端 PDU 大小限制的关系说明。

## 目录

1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件总览](#核心组件总览)
4. [架构与数据流概览](#架构与数据流概览)
5. [核心方法详解：DlmsConnection](#核心方法详解dltmsconnection)
6. [短名称引用连接与分块写入行为](#短名称引用连接与分块写入行为)
7. [属性与方法描述对象](#属性与方法描述对象)
8. [参数封装对象：SetParameter 与 MethodParameter](#参数封装对象setparameter--with-methodparameter)
9. [结果对象与错误码](#结果对象与错误码)
10. [典型使用模式与示例](#典型使用模式与示例)
11. [依赖关系分析](#依赖关系分析)
12. [性能与可靠性注意事项](#性能与可靠性注意事项)
13. [故障排查指南](#故障排查指南)
14. [结论](#结论)

## 引言

本文面向 jDLMS 的数据访问 API，重点说明如何通过 `DlmsConnection` 对 DLMS/COSEM 设备进行属性读取、属性写入和方法调用。文档围绕以下目标展开：

- 完整记录 `get()`、`set()`、`action()` 的方法签名、参数含义和返回值。
- 说明如何使用 `AttributeAddress`、`SetParameter`、`MethodParameter` 等对象表达 COSEM 属性与方法。
- 解释只读、读写、通知等属性访问语义在 API 层面的体现方式。
- 提供批量读取、批量写入、方法调用和错误处理的最佳实践。
- 说明短名称引用（SN）模式下，单次 SET 参数过大时客户端如何自动进行透明分块传输。
- 给出面向实际代码结构的类图和流程图，帮助开发者快速建立整体认知。

需要特别说明的是：jDLMS 当前公开的数据访问入口是 `DlmsConnection`，而 `CosemAttribute` 和 `CosemMethod` 在当前仓库结构中并未作为独立顶层类暴露给该数据访问 API；相关地址信息通过 `AttributeAddress`、`MethodParameter` 和 `CosemResourceDescriptor` 组合表达。

## 项目结构定位

从仓库结构看，数据访问 API 的核心位于主源代码包 `org.openmuc.jdlms` 中：

| 路径 | 职责 |
|---|---|
| `src/main/java/org/openmuc/jdlms/DlmsConnection.java` | 客户端连接抽象，定义 GET、SET、ACTION 数据访问入口 |
| `src/main/java/org/openmuc/jdlms/DlmsSnConnection.java` | 短名称引用连接实现，负责 SN 模式的 get/set/action 以及 SN SET 分块写入 |
| `src/main/java/org/openmuc/jdlms/AttributeAddress.java` | COSEM 属性地址描述 |
| `src/main/java/org/openmuc/jdlms/SetParameter.java` | SET 请求的参数封装 |
| `src/main/java/org/openmuc/jdlms/MethodParameter.java` | ACTION 方法调用的参数封装 |
| `src/main/java/org/openmuc/jdlms/GetResult.java` | GET 操作结果 |
| `src/main/java/org/openmuc/jdlms/MethodResult.java` | ACTION 方法调用结果 |
| `src/main/java/org/openmuc/jdlms/AccessResultCode.java` | 属性访问结果码 |
| `src/main/java/org/openmuc/jdlms/MethodResultCode.java` | 方法调用结果码 |
| `src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java` | 属性与方法共享的 COSEM 资源基类 |
| `src/main/java/org/openmuc/jdlms/ObisCode.java` | COSEM 实例地址 OBIS 编码 |
| `src/main/java/org/openmuc/jdlms/ConformanceSetting.java` | 协商能力标志，如 WRITE、MULTIPLE_REFERENCES、PARAMETERIZED_ACCESS |
| `src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java` | 服务端 SN 写请求处理器，支持 write-data-block-access 分块传输 |
| `src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java` | 单个属性读取示例 |

```mermaid
graph TB
    Client["客户端应用"] --> Connection["DlmsConnection"]
    Connection --> SnConnection["DlmsSnConnection"]
    Connection --> Get["GET 属性读取"]
    Connection --> Set["SET 属性写入"]
    Connection --> Action["ACTION 方法调用"]
    Get --> Address["AttributeAddress"]
    Set --> Param["SetParameter"]
    Action --> MethodParam["MethodParameter"]
    Address --> Obis["ObisCode"]
    MethodParam --> Obis
    Address --> Base["CosemResourceDescriptor"]
    MethodParam --> Base
    SnConnection --> Server["DLMS 服务器"]
    Server --> WriteProc["WriteRequestProcessor"]
```

**图表来源**
- [DlmsConnection.java:180-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L180-L520)
- [DlmsSnConnection.java:1-765](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L765)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [SetParameter.java:1-62](file://src/main/java/org/openmuc/jdlms/SetParameter.java#L1-L62)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [WriteRequestProcessor.java:1-352](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L1-L352)

**章节来源**
- [DlmsConnection.java:180-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L180-L520)
- [DlmsSnConnection.java:1-765](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L765)
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

## 核心组件总览

### DlmsConnection

`DlmsConnection` 是与 DLMS/COSEM 服务器交互的主要入口。它对外暴露三类数据访问能力：

| 能力 | 主要方法族 | 输入对象 | 返回类型 |
|---|---|---|---|
| 属性读取 | `get(...)` | `AttributeAddress` 或 `List<AttributeAddress>` | `GetResult` 或 `List<GetResult>` |
| 属性写入 | `set(...)` | `SetParameter` 或 `List<SetParameter>` | `AccessResultCode` 或 `List<AccessResultCode>` |
| 方法调用 | `action(...)` | `MethodParameter` 或 `List<MethodParameter>` | `MethodResult` 或 `List<MethodResult>` |

此外，`DlmsConnection` 还负责连接生命周期管理，包括优雅断开、关闭底层会话层、更换全局认证密钥和加密密钥等。

### DlmsSnConnection

`DlmsSnConnection` 是 `DlmsConnection` 的短名称引用实现，用于与远程智能电表通信。它在以下方面扩展了基础行为：

- 使用短名称和选择性访问描述访问 COSEM 对象。
- 将长 GET 响应按数据块读取并重新组装为完整响应。
- 对 SN SET 写操作检测是否超过最大 PDU 大小，必要时自动切换为 write-data-block-access 分块传输。
- 使用协商后的 READ、WRITE、MULTIPLE_REFERENCES、PARAMETERIZED_ACCESS 等能力标志控制行为。

### AttributeAddress

`AttributeAddress` 表示要访问的 COSEM 属性地址，包含：

- 接口类标识。
- 实例 OBIS 地址。
- 属性编号。
- 可选的选择性访问描述。

它继承自 `CosemResourceDescriptor`，因此也提供 `getClassId()`、`getInstanceId()`、`getId()` 等通用资源描述能力。

### SetParameter

`SetParameter` 表示一次属性写入请求，包含：

- 目标属性地址。
- 要写入的新数据。

构造时传入的 `DataObject` 会被复制保存，因此调用方可以安全复用原始数据容器。

### MethodParameter

`MethodParameter` 表示一次 COSEM 方法调用，包含：

- 目标对象的接口类标识。
- 目标对象实例地址。
- 方法编号。
- 方法参数。

它同样继承自 `CosemResourceDescriptor`，并实现了将自身转换为 COSEM 方法描述符的能力。

### 结果对象

| 结果对象 | 用途 | 关键字段 |
|---|---|---|
| `GetResult` | 属性读取结果 | 返回数据、访问结果码、是否成功 |
| `MethodResult` | 方法调用结果 | 返回数据、方法结果码 |
| `AccessResultCode` | 属性访问状态 | 成功、硬件故障、权限拒绝、对象未定义等 |
| `MethodResultCode` | 方法调用状态 | 成功、硬件故障、权限拒绝、长动作中断等 |

**章节来源**
- [DlmsConnection.java:180-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L180-L520)
- [DlmsSnConnection.java:1-765](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L765)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [SetParameter.java:1-62](file://src/main/java/org/openmuc/jdlms/SetParameter.java#L1-L62)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)

## 架构与数据流概览

下面的序列图展示了一次典型的属性读取流程：

```mermaid
sequenceDiagram
    participant App as "客户端应用"
    participant Conn as "DlmsConnection"
    participant Addr as "AttributeAddress"
    participant Server as "DLMS 服务器"

    App->>Conn: "调用 get(AttributeAddress)"
    Conn->>Conn: "包装为列表请求"
    Conn->>Server: "发送 GET 请求"
    Server-->>Conn: "返回 GetResult"
    Conn-->>App: "返回 GetResult"
```

**图表来源**
- [DlmsConnection.java:180-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L180-L260)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)

下面的序列图展示了一次方法调用流程：

```mermaid
sequenceDiagram
    participant App as "客户端应用"
    participant Conn as "DlmsConnection"
    participant MethodParam as "MethodParameter"
    participant Server as "DLMS 服务器"

    App->>Conn: "调用 action(MethodParameter)"
    Conn->>Conn: "包装为列表请求"
    Conn->>Server: "发送 ACTION 请求"
    Server-->>Conn: "返回 MethodResult"
    Conn-->>App: "返回 MethodResult"
```

**图表来源**
- [DlmsConnection.java:360-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L360-L520)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)

## 核心方法详解：DlmsConnection

### 属性读取：get()

#### 单属性读取

| 方法签名 | 参数 | 返回值 | 说明 |
|---|---|---|---|
| `public final List<GetResult> get(List<AttributeAddress> params)` | 属性地址列表 | 按请求顺序返回的结果列表 | 批量读取入口 |
| `public final GetResult get(AttributeAddress attributeAddress)` | 单个属性地址 | 单个结果 | 内部委托给列表版本 |
| `public final GetResult get(boolean priority, AttributeAddress attributeAddress)` | 优先级标志、属性地址 | 单个结果 | 支持高优先级请求 |
| `public abstract List<GetResult> get(boolean priority, List<AttributeAddress> params)` | 优先级标志、属性地址列表 | 结果列表 | 子类实现具体传输逻辑 |

**参数说明：**

- `priority`：如果为真且设备支持，则以高优先级发送请求。
- `params`：一个或多个 `AttributeAddress`，每个地址指定要读取的对象类、实例和属性编号。
- `attributeAddress`：单个属性地址。

**返回值说明：**

- 单属性读取返回 `GetResult`。
- 批量读取返回 `List<GetResult>`，顺序与请求顺序一致。
- 网络异常、连接中断可能抛出 `IOException`，包括致命异常或响应超时异常。

#### 属性访问模式说明

jDLMS 的 `AttributeAddress` 不直接暴露“只读”“读写”“通知”等枚举字段。属性访问模式由以下因素共同决定：

1. **COSEM 模型定义**：设备端定义的属性本身是否具有写能力。
2. **OBIS 地址与属性编号**：不同属性和对象类型具有不同访问语义。
3. **选择性访问描述**：用于限定读取范围或访问子集。
4. **服务端权限控制**：即使客户端发起写入，也可能返回权限拒绝。

因此，客户端通常通过业务判断来决定是否调用 `get()` 或 `set()`，而不是通过某个固定枚举切换访问模式。

**章节来源**
- [DlmsConnection.java:180-260](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L180-L260)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)

### 属性写入：set()

#### 方法签名总览

| 方法签名 | 参数 | 返回值 | 说明 |
|---|---|---|---|
| `public final List<AccessResultCode> set(List<SetParameter> params)` | 写入参数列表 | 结果码列表 | 批量写入入口 |
| `public abstract List<AccessResultCode> set(boolean priority, List<SetParameter> params)` | 优先级、写入参数列表 | 结果码列表 | 子类实现 |
| `public final AccessResultCode set(boolean priority, SetParameter setParameter)` | 优先级、单个写入参数 | 单个结果码 | 单属性写入 |
| `public final AccessResultCode set(SetParameter setParameter)` | 单个写入参数 | 单个结果码 | 便捷方法 |

**参数说明：**

- `priority`：高优先级写入请求。
- `params`：多个 `SetParameter`，每个参数对应一个目标属性和新值。
- `setParameter`：单个目标属性和新值。

**返回值说明：**

- 单属性写入返回 `AccessResultCode`。
- 批量写入返回 `List<AccessResultCode>`。
- 当连接创建时已设置为非确认模式，返回值可能为 `null`。
- 成功时通常对应 `AccessResultCode.SUCCESS`。

**章节来源**
- [DlmsConnection.java:260-360](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L260-L360)
- [SetParameter.java:1-62](file://src/main/java/org/openmuc/jdlms/SetParameter.java#L1-L62)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)

### 方法调用：action()

#### 方法签名总览

| 方法签名 | 参数 | 返回值 | 说明 |
|---|---|---|---|
| `public final MethodResult action(MethodParameter methodParameter)` | 单个方法参数 | 单个方法结果 | 便捷方法 |
| `public final MethodResult action(boolean priority, MethodParameter methodParameter)` | 优先级、单个方法参数 | 单个方法结果 | 支持高优先级 |
| `public final List<MethodResult> action(List<MethodParameter> params)` | 方法参数列表 | 结果列表 | 批量方法调用 |
| `public abstract List<MethodResult> action(boolean priority, List<MethodParameter> params)` | 优先级、方法参数列表 | 结果列表 | 子类实现 |

**参数说明：**

- `priority`：高优先级方法调用请求。
- `methodParameter`：包含目标对象、方法编号和可选参数的 `MethodParameter`。
- `params`：多个方法调用请求。

**返回值说明：**

- 单方法调用返回 `MethodResult`。
- 批量调用返回 `List<MethodResult>`。
- 非确认模式下可能返回 `null`。
- 成功时通常对应 `MethodResultCode.SUCCESS`。

**章节来源**
- [DlmsConnection.java:360-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L360-L520)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)

## 短名称引用连接与分块写入行为

本节专门说明 `DlmsSnConnection` 在 SN 模式下对 SET 写操作的透明分块传输行为。这是本次文档更新的重点。

### 触发条件

当通过 `DlmsSnConnection.set()` 发起 SN SET 写请求时，客户端会执行如下决策流程：

1. 检查是否为空列表。
2. 检查是否允许多引用。
3. 检查是否协商了 WRITE 能力。
4. 构建完整的 `WriteRequest`。
5. 计算 `WriteRequest` 的 PDU 大小。
6. 如果 `maxSendPduSize()` 不为 0 且请求大小超过最大 PDU 大小，则进入分块传输。

```mermaid
flowchart TD
    Start["调用 set(SetParameter 或 List<SetParameter>)"] --> CheckEmpty{"是否为空列表"}
    CheckEmpty -->|是| ReturnEmpty["返回空结果"]
    CheckEmpty -->|否| CheckMultiple{"是否允许多引用"}
    CheckMultiple -->|否| CallIndividual["逐个调用 set()"]
    CheckMultiple -->|是| CheckWrite{"是否协商 WRITE 能力"}
    CheckWrite -->|否| ReturnDenied["返回 SCOPE_OF_ACCESS_VIOLATED"]
    CheckWrite -->|是| BuildRequest["构建 WriteRequest"]
    BuildRequest --> CheckPdu{"是否超过 maxSendPduSize()"}
    CheckPdu -->|否| SendNormal["正常发送 WriteRequest"]
    CheckPdu -->|是| CheckSingle{"是否为单个参数"}
    CheckSingle -->|否| ThrowError["抛出 IOException：SN SET with multiple parameters exceeds the maximum PDU size"]
    CheckSingle -->|是| SendBlocks["调用 sendSnSetAsBlocks()"]
    SendBlocks --> BlockFlow["分块传输完整 WriteRequest"]
    SendNormal --> ParseResponse["解析 WriteResponse"]
    ParseResponse --> ReturnResults["返回 AccessResultCode 列表"]
```

**图表来源**
- [DlmsSnConnection.java:230-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L230-L430)

### 透明分块写入流程

当单个 `SetParameter` 的完整 `WriteRequest` 超过最大 PDU 大小时，客户端会自动将其编码为字节数组，并按块发送给服务端：

| 阶段 | 客户端行为 | 服务端行为 |
|---|---|---|
| 初始块 | 发送第一个 `WriteRequest`，其中 `write_data_block_access.last_block=false`，`block_number=1` | 验证块序号，追加数据，返回块序号确认 |
| 中间块 | 继续发送后续块，序号递增 | 验证块序号，追加数据，返回块序号确认 |
| 最后块 | 发送最后一个块，`last_block=true` | 重组完整 `WriteRequest`，递归走正常写入流程 |
| 最终结果 | 解析最后一次响应的成功或错误码 | 返回最终写入结果 |

```mermaid
sequenceDiagram
    participant Client as "DlmsSnConnection"
    participant Server as "WriteRequestProcessor"

    Client->>Server: "WriteRequest(块1, last=false, block_number=1)"
    Server-->>Client: "WriteResponse(block_number=1)"
    Client->>Server: "WriteRequest(块2, last=false, block_number=2)"
    Server-->>Client: "WriteResponse(block_number=2)"
    Client->>Server: "WriteRequest(块N, last=true, block_number=N)"
    Server->>Server: "重组完整 WriteRequest"
    Server->>Server: "递归调用 processRequest()"
    Server-->>Client: "WriteResponse(SUCCESS 或错误码)"
```

**图表来源**
- [DlmsSnConnection.java:300-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L300-L430)
- [WriteRequestProcessor.java:60-180](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L60-L180)

### 分块传输的关键约束

1. **仅支持单个参数**：分块传输只在单个 `SetParameter` 场景下启用。如果批量写入的多个参数合起来超过最大 PDU 大小，客户端会抛出 `IOException("SN SET with multiple parameters exceeds the maximum PDU size")`。
2. **块大小估算**：客户端预留约 48 字节的块开销，以 `maxSendPduSize() - blockOverhead` 作为数据载荷上限。
3. **最小 PDU 要求**：如果 `chunkSize <= 0`，即最大 PDU 太小无法承载任何有效载荷，客户端会抛出 `IOException("Maximum PDU size too small for block transfer")`。
4. **序号连续性**：服务端要求块序号严格递增；如果收到错误序号，服务端静默终止传输。
5. **数据有效性**：服务端要求每个块的数据必须是 OCTET_STRING；否则返回 `OBJECT_CLASS_INCONSISTENT`。
6. **重组校验**：重组后的数据必须以有效 `WriteRequest` PDU 开头（首字节为 6）；否则返回 `READ_WRITE_DENIED`。
7. **最终结果映射**：最后一个块的响应被解析为最终的 `AccessResultCode`；如果响应为空，则视为 `OBJECT_UNDEFINED`。

### 服务端分块接收流程

`WriteRequestProcessor.receiveBlockedWrite()` 负责接收 SN 模式的 write-data-block-access 请求：

1. 初始化缓冲区和期望块序号。
2. 循环读取后续 APDU。
3. 验证当前块序号是否等于期望值。
4. 提取 OCTET_STRING 数据并追加到缓冲区。
5. 如果 `last_block=true`，跳出循环。
6. 否则发送块序号确认并继续等待下一块。
7. 重组完成后解码内部 `COSEMpdu`。
8. 递归调用 `processRequest()`，让内层正常写入流程处理最终结果。

```mermaid
flowchart TD
    Start["receiveBlockedWrite(firstBlock)"] --> Init["初始化缓冲区与 expectedBlockNumber=1"]
    Init --> Loop{"循环读取块"}
    Loop --> ValidateSeq{"验证块序号"}
    ValidateSeq -->|不匹配| AbortSilent["静默中止"]
    ValidateSeq -->|匹配| ExtractData["提取 OCTET_STRING 数据"]
    ExtractData --> ValidateData{"数据是否有效"}
    ValidateData -->|无效| ErrorInconsistent["返回 OBJECT_CLASS_INCONSISTENT"]
    ValidateData -->|有效| Append["追加到缓冲区"]
    Append --> LastCheck{"是否 last_block"}
    LastCheck -->|否| AckBlock["发送块序号确认"]
    AckBlock --> ReadNext["读取下一个 APDU"]
    ReadNext --> Loop
    LastCheck -->|是| Reassemble["重组完整 WriteRequest"]
    Reassemble --> ValidatePdu{"是否有效 WriteRequest"}
    ValidatePdu -->|无效| ErrorDenied["返回 READ_WRITE_DENIED"]
    ValidatePdu -->|有效| DecodeInner["解码内部 COSEMpdu"]
    DecodeInner --> Recurse["递归调用 processRequest()"]
```

**图表来源**
- [WriteRequestProcessor.java:80-180](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L80-L180)

### 与 PDU 大小限制的关系

| 配置或条件 | 行为 |
|---|---|
| `maxSendPduSize() == 0` | 不检测 PDU 大小，直接发送完整 `WriteRequest` |
| 请求大小不超过 `maxSendPduSize()` | 正常发送，不走分块流程 |
| 单个参数超过 `maxSendPduSize()` | 自动进入分块传输 |
| 多个参数超过 `maxSendPduSize()` | 抛出 `IOException`，因为分块传输不支持批量参数 |
| `maxSendPduSize() - 48 <= 0` | 抛出 `IOException("Maximum PDU size too small for block transfer")` |
| 服务端返回非预期响应 | 客户端抛出 `IOException("Server did not acknowledge the SN data block transfer")` |

**章节来源**
- [DlmsSnConnection.java:230-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L230-L430)
- [WriteRequestProcessor.java:60-180](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L60-L180)

## 属性与方法描述对象

### CosemResourceDescriptor 体系

`CosemResourceDescriptor` 是属性地址与方法地址的共同基类，统一提供：

- 接口类标识。
- 实例 OBIS 地址。
- 资源编号，即属性编号或方法编号。
- 抽象方法 `toDescriptor()`，由子类实现具体的 COSEM 描述符转换。

```mermaid
classDiagram
    class CosemResourceDescriptor {
        -int classId
        -ObisCode instanceId
        -int id
        +getClassId() int
        +getId() int
        +getInstanceId() ObisCode
        <<abstract>> toDescriptor()
    }

    class AttributeAddress {
        -SelectiveAccessDescription accessSelection
        +getAccessSelection() SelectiveAccessDescription
        <<concrete>> toDescriptor()
    }

    class MethodParameter {
        -DataObject param
        +getParameter() DataObject
        <<concrete>> toDescriptor()
    }

    CosemResourceDescriptor <|-- AttributeAddress
    CosemResourceDescriptor <|-- MethodParameter
```

**图表来源**
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)

### AttributeAddress

`AttributeAddress` 扩展了基础资源描述，增加选择性访问描述，用于缩小读取结果范围。它支持多种构造方式：

- 直接使用类标识、OBIS 实例和属性编号。
- 使用字符串形式的 OBIS 实例地址。
- 使用 `AttributeClass` 接口常量，减少硬编码编号。
- 携带 `SelectiveAccessDescription` 进行选择性读取。

**章节来源**
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)

### MethodParameter

`MethodParameter` 扩展了基础资源描述，增加方法参数容器。它支持：

- 无参方法调用。
- 带 `DataObject` 参数的方法调用。
- 通过 `MethodClass` 获取方法编号和接口类标识。
- 通过字符串或 `ObisCode` 指定实例地址。

```mermaid
flowchart TD
    Start["创建 MethodParameter"] --> CheckParam{"是否需要参数"}
    CheckParam -->|否| NoParam["使用空 DataObject"]
    CheckParam -->|是| WithParam["传入 DataObject 作为方法参数"]
    NoParam --> Build["构建 COSEM 方法描述符"]
    WithParam --> Build
    Build --> Send["通过 action() 调用远程方法"]
```

**图表来源**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)

**章节来源**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)

## 参数封装对象：SetParameter 与 MethodParameter

### SetParameter 构造与使用

`SetParameter` 的构造函数接收两个关键参数：

| 参数 | 类型 | 含义 |
|---|---|---|
| `attributeAddress` | `AttributeAddress` | 目标属性地址 |
| `data` | `DataObject` | 要写入的新数据容器 |

常用使用场景：

- 修改单个配置属性。
- 批量设置多个属性。
- 在业务层组装 `List<SetParameter>` 后一次性提交。

**批量设置建议：**

- 将多个 `SetParameter` 放入同一个列表。
- 调用 `set(List<SetParameter>)`。
- 根据返回的 `AccessResultCode` 列表逐项检查是否成功。

**重要更新：SN 模式下的批量限制**

在 `DlmsSnConnection` 中，如果多个 `SetParameter` 合起来的完整 `WriteRequest` 超过最大 PDU 大小，客户端不会尝试对批量请求进行分块传输，而是直接抛出 `IOException`。因此，对于可能超大的 SN SET 操作，推荐先评估数据大小，必要时拆分到多次调用中。

**章节来源**
- [SetParameter.java:1-62](file://src/main/java/org/openmuc/jdlms/SetParameter.java#L1-L62)
- [DlmsSnConnection.java:230-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L230-L430)

### MethodParameter 构造与使用

`MethodParameter` 的构造方式更加灵活：

| 构造方式 | 适用场景 |
|---|---|
| 类标识、OBIS 实例、方法编号 | 已知编号时使用 |
| 类标识、字符串实例、方法编号 | 使用字符串 OBIS 地址 |
| 类标识、OBIS 实例、方法编号、参数 | 带参方法调用 |
| `MethodClass`、实例、参数 | 使用强类型方法常量 |

**章节来源**
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)

## 结果对象与错误码

### GetResult

`GetResult` 表示一次属性读取结果：

| 方法 | 返回类型 | 含义 |
|---|---|---|
| `getResultData()` | `DataObject` | 读取到的数据，失败时可能为 `null` |
| `getResultCode()` | `AccessResultCode` | 访问结果码 |
| `requestSuccessful()` | `boolean` | 是否为成功结果 |

**重要规则：**

- 如果结果码不是 `SUCCESS`，则 `resultData` 通常为 `null`。
- 业务代码应先检查 `requestSuccessful()` 或 `resultCode`，再读取数据。

### MethodResult

`MethodResult` 表示一次方法调用结果：

| 方法 | 返回类型 | 含义 |
|---|---|---|
| `getResultData()` | `DataObject` | 方法返回值，失败时可能为 `null` |
| `getResultCode()` | `MethodResultCode` | 方法调用结果码 |

### AccessResultCode

`AccessResultCode` 表示属性访问状态，常见值包括：

| 值 | 含义 |
|---|---|
| `SUCCESS` | 成功 |
| `HARDWARE_FAULT` | 硬件级别错误 |
| `TEMPORARY_FAILURE` | 临时失败，可重试 |
| `READ_WRITE_DENIED` | 没有读写权限 |
| `OBJECT_UNDEFINED` | 对象未定义 |
| `OBJECT_CLASS_INCONSISTENT` | 对象类不一致 |
| `OBJECT_UNAVAILABLE` | 对象不可用 |
| `TYPE_UNMATCHED` | 数据类型不匹配 |
| `SCOPE_OF_ACCESS_VIOLATED` | 访问范围违规 |
| `DATA_BLOCK_UNAVAILABLE` | 数据块不可用 |
| `LONG_GET_ABORTED` | 长 GET 被中止 |
| `NO_LONG_GET_IN_PROGRESS` | 没有正在进行的长 GET |
| `LONG_SET_ABORTED` | 长 SET 被中止 |
| `NO_LONG_SET_IN_PROGRESS` | 没有正在进行的长 SET |
| `DATA_BLOCK_NUMBER_INVALID` | 数据块编号无效 |
| `OTHER_REASON` | 其他原因 |

### MethodResultCode

`MethodResultCode` 表示方法调用状态，常见值包括：

| 值 | 含义 |
|---|---|
| `SUCCESS` | 成功 |
| `HARDWARE_FAULT` | 硬件级别错误 |
| `TEMPORARY_FAILURE` | 临时失败 |
| `READ_WRITE_DENIED` | 没有读写权限 |
| `OBJECT_UNDEFINED` | 对象未定义 |
| `OBJECT_CLASS_INCONSISTENT` | 对象类不一致 |
| `OBJECT_UNAVAILABLE` | 对象不可用 |
| `TYPE_UNMATCHED` | 数据类型不匹配 |
| `SCOPE_OF_ACCESS_VIOLATION` | 调用方法权限违规 |
| `DATA_BLOCK_UNAVAILABLE` | 数据块不可用 |
| `LONG_ACTION_ABORTED` | 长 ACTION 被中止 |
| `NO_LONG_ACTION_IN_PROGRESS` | 没有正在进行的长 ACTION |
| `OTHER_REASON` | 其他原因 |

**更新说明：SN 分块写入中的特殊错误码**

- `OBJECT_CLASS_INCONSISTENT`：在服务端接收分块数据时，如果某一块的数据不是有效的 OCTET_STRING，服务端会返回此错误码。
- `READ_WRITE_DENIED`：如果重组后的数据不是有效的 `WriteRequest` PDU，服务端会返回此错误码，表明分块内容不符合协议预期。

**章节来源**
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [WriteRequestProcessor.java:120-180](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L120-L180)

## 典型使用模式与示例

### 单个属性读取

推荐步骤：

1. 使用 `TcpConnectionBuilder` 或对应连接构建器创建 `DlmsConnection`。
2. 构造 `AttributeAddress`，指定对象类、实例 OBIS 地址和属性编号。
3. 调用 `get(AttributeAddress)`。
4. 检查 `GetResult.requestSuccessful()` 或 `AccessResultCode.SUCCESS`。
5. 成功后读取 `DataObject`。

参考示例位置：

- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)

### 批量属性获取

推荐步骤：

1. 构造多个 `AttributeAddress`。
2. 放入 `List<AttributeAddress>`。
3. 调用 `get(List<AttributeAddress>)`。
4. 遍历结果列表，逐项检查结果码和数据。

最佳实践：

- 保持请求顺序与结果顺序一致。
- 对部分失败的条目单独记录日志。
- 对临时失败结果考虑有限重试。

### 属性写入

推荐步骤：

1. 构造 `AttributeAddress`。
2. 构造目标 `DataObject`。
3. 构造 `SetParameter`。
4. 调用 `set(SetParameter)` 或 `set(List<SetParameter>)`。
5. 检查返回的 `AccessResultCode`。

最佳实践：

- 对只读属性不要发起写入。
- 对敏感配置写入前做业务校验。
- 对批量写入记录每个属性的结果码。
- 在 SN 模式下，如果单次写入数据可能较大，应预先评估 PDU 大小，避免触发分块传输异常。

### 方法调用

推荐步骤：

1. 选择使用 `MethodParameter` 的直接构造方式或 `MethodClass` 构造方式。
2. 如果需要参数，传入合适的 `DataObject`。
3. 调用 `action(MethodParameter)` 或 `action(List<MethodParameter>)`。
4. 检查 `MethodResult.resultCode`。
5. 成功后读取方法返回值。

最佳实践：

- 优先使用 `MethodClass` 常量避免魔法数字。
- 对方法参数进行类型校验。
- 对临时失败结果设计重试上限。

### 错误处理最佳实践

推荐策略：

| 错误类别 | 处理方式 |
|---|---|
| `IOException` | 记录网络或连接异常，必要时触发重连 |
| `AccessResultCode.TEMPORARY_FAILURE` | 有限次重试 |
| `AccessResultCode.READ_WRITE_DENIED` | 记录权限问题，不建议自动重试 |
| `AccessResultCode.OBJECT_UNDEFINED` | 检查 OBIS 地址和属性编号 |
| `AccessResultCode.TYPE_UNMATCHED` | 检查 `DataObject` 类型是否与属性定义一致 |
| `MethodResultCode.SCOPE_OF_ACCESS_VIOLATION` | 检查用户权限和方法调用权限 |
| `MethodResultCode.LONG_ACTION_ABORTED` | 检查长动作是否被远端取消 |
| `IOException("SN SET with multiple parameters exceeds the maximum PDU size")` | 拆分写入或使用单个大参数分块传输 |
| `IOException("Maximum PDU size too small for block transfer")` | 检查连接协商的最大 PDU 大小配置 |

**章节来源**
- [SampleClient.java:1-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L1-L75)
- [DlmsConnection.java:180-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L180-L520)
- [DlmsSnConnection.java:230-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L230-L430)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)

## 依赖关系分析

### 类依赖图

```mermaid
classDiagram
    class DlmsConnection {
        +get(...)
        +set(...)
        +action(...)
        +disconnect()
        +close()
    }

    class DlmsSnConnection {
        +sendSnSetAsBlocks()
        +sendPollRead()
        +requestNexBlock()
    }

    class AttributeAddress {
        +getAccessSelection()
        +toDescriptor()
    }

    class SetParameter {
        +getAttributeAddress()
        +getData()
    }

    class MethodParameter {
        +getParameter()
        +toDescriptor()
    }

    class GetResult {
        +getResultData()
        +getResultCode()
        +requestSuccessful()
    }

    class MethodResult {
        +getResultData()
        +getResultCode()
    }

    class AccessResultCode
    class MethodResultCode
    class ObisCode
    class CosemResourceDescriptor
    class SelectiveAccessDescription
    class ConformanceSetting
    class WriteRequestProcessor

    DlmsConnection --> AttributeAddress : "读取"
    DlmsConnection --> SetParameter : "写入"
    DlmsConnection --> MethodParameter : "调用"
    DlmsSnConnection --> DlmsConnection : "继承"
    AttributeAddress --> CosemResourceDescriptor : "继承"
    MethodParameter --> CosemResourceDescriptor : "继承"
    AttributeAddress --> ObisCode : "使用"
    MethodParameter --> ObisCode : "使用"
    AttributeAddress --> SelectiveAccessDescription : "可选"
    GetResult --> AccessResultCode : "包含"
    MethodResult --> MethodResultCode : "包含"
    DlmsSnConnection --> ConformanceSetting : "能力协商"
    DlmsSnConnection --> WriteRequestProcessor : "服务端配合"
```

**图表来源**
- [DlmsConnection.java:180-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L180-L520)
- [DlmsSnConnection.java:1-765](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L765)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [SetParameter.java:1-62](file://src/main/java/org/openmuc/jdlms/SetParameter.java#L1-L62)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [SelectiveAccessDescription.java:1-75](file://src/main/java/org/openmuc/jdlms/SelectiveAccessDescription.java#L1-L75)
- [ObisCode.java:1-200](file://src/main/java/org/openmuc/jdlms/ObisCode.java#L1-L200)
- [ConformanceSetting.java:1-200](file://src/main/java/org/openmuc/jdlms/ConformanceSetting.java#L1-L200)
- [WriteRequestProcessor.java:1-352](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L1-L352)

### 耦合与内聚分析

- `DlmsConnection` 是数据访问的高层入口，耦合度较高，但职责清晰。
- `DlmsSnConnection` 在继承基础上增加了 SN 特有逻辑，尤其是分块写入和长 GET 响应组装，内聚性良好。
- `AttributeAddress` 和 `MethodParameter` 分别承担属性和方法的地址描述，内聚性良好。
- `SetParameter` 仅封装地址和数据，结构简单，易于扩展。
- `GetResult` 和 `MethodResult` 将数据和状态解耦，便于业务层统一处理。
- `AccessResultCode` 和 `MethodResultCode` 提供标准化错误语义，降低条件分支复杂度。
- `WriteRequestProcessor` 作为服务端组件，与客户端 `DlmsSnConnection` 通过 write-data-block-access 协议协作，形成端到端分块写入链路。

**章节来源**
- [DlmsConnection.java:180-520](file://src/main/java/org/openmuc/jdlms/DlmsConnection.java#L180-L520)
- [DlmsSnConnection.java:1-765](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L765)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [MethodParameter.java:1-95](file://src/main/java/org/openmuc/jdlms/MethodParameter.java#L1-L95)
- [GetResult.java:1-81](file://src/main/java/org/openmuc/jdlms/GetResult.java#L1-L81)
- [MethodResult.java:1-66](file://src/main/java/org/openmuc/jdlms/MethodResult.java#L1-L66)

## 性能与可靠性注意事项

### 批量操作的权衡

- 批量 `get(List<AttributeAddress>)` 可以减少网络往返，适合读取大量小属性。
- 批量 `set(List<SetParameter>)` 能减少多次写入开销，但单个失败会影响整体结果解析。
- 对于大对象或分块数据，应关注 `DATA_BLOCK_UNAVAILABLE`、`LONG_GET_ABORTED`、`LONG_SET_ABORTED`、`LONG_ACTION_ABORTED` 等状态。

### SN 模式下的分块写入性能

- 分块写入会将完整 `WriteRequest` 拆分为多个小块，每个块都需要一次网络往返。
- 中间块只需服务器返回块序号确认，开销较小。
- 只有最后一个块会触发完整写入流程，因此最终写入成本集中在最后一个块。
- 如果最大 PDU 很小，分块数量会增加，网络往返次数也会增加。

### 超时与重试

- 连接初始化时会使用配置的响应超时。
- 对临时失败可设计有限重试策略。
- 对权限错误、对象未定义等不应无限重试。
- 对 SN 分块传输失败，不应简单重试整个批量写入，而应根据具体错误码决定是否重试单个块或整批操作。

### 连接生命周期

- 推荐使用 try-with-resources 或显式调用 `close()`。
- 优雅断开会尝试发送释放请求，但仍可能因网络问题抛出超时异常。
- 底层会话层关闭应在连接关闭过程中执行。

### 与服务端 PDU 大小限制的关系

| 场景 | 建议 |
|---|---|
| 客户端未知服务端 PDU 限制 | 不要假设所有连接都支持分块传输；捕获 `IOException` 并降级处理 |
| 单次 SET 数据接近 PDU 上限 | 提前评估数据大小，必要时主动拆分到多次调用 |
| 服务端 PDU 限制过小 | 如果 `chunkSize <= 0`，应上报配置问题，而不是继续尝试分块 |
| 批量 SET 数据总量很大 | 不要在单个 `set(List<SetParameter>)` 中传递过多参数；分批调用更安全 |
| 网络不稳定环境 | 对分块传输增加重试和日志，记录块序号、最后块标记和最终结果码 |

[本节为通用指导，结合最新 SN 分块写入行为进行了扩展]

## 故障排查指南

### 常见问题

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| 读取结果为 `null` 且结果码非成功 | 访问失败或权限不足 | 先检查 `AccessResultCode` |
| 写入返回 `READ_WRITE_DENIED` | 权限不足 | 检查用户认证和属性写权限 |
| 写入返回 `OBJECT_CLASS_INCONSISTENT` | 数据格式不匹配 | 检查 `DataObject` 类型或服务端分块数据是否有效 |
| 写入返回 `OBJECT_UNDEFINED` | OBIS 地址或属性编号错误 | 核对设备端对象定义 |
| 返回 `TYPE_UNMATCHED` | `DataObject` 类型不匹配 | 检查属性类型与数据容器类型 |
| 方法调用返回 `SCOPE_OF_ACCESS_VIOLATION` | 无权调用该方法 | 检查认证机制和用户权限 |
| 批量操作部分失败 | 列表中某一项失败 | 逐项检查返回码列表 |
| 连接断开超时 | 网络中断或服务端未响应 | 检查网络、防火墙和服务端状态 |
| 抛出 `SN SET with multiple parameters exceeds the maximum PDU size` | 批量写入参数过多且超过 PDU 限制 | 改为单次大参数分块传输或拆分为多次调用 |
| 抛出 `Maximum PDU size too small for block transfer` | 协商的最大 PDU 太小 | 检查连接配置和服务端能力 |
| 抛出 `Server did not acknowledge the SN data block transfer` | 服务端未按块序号确认 | 检查服务端日志和网络完整性 |

### 推荐诊断步骤

1. 确认连接已成功建立。
2. 确认 OBIS 地址和属性编号正确。
3. 确认客户端认证机制与服务端一致。
4. 检查返回结果码，区分网络错误和业务错误。
5. 对临时失败实施有限重试。
6. 对持久错误记录上下文，包括类标识、实例地址、属性编号或方法编号。
7. 在 SN 模式下，如果涉及大数据写入，还应记录分块数量、块序号、最后块标记和重组结果。

**章节来源**
- [AccessResultCode.java:1-104](file://src/main/java/org/openmuc/jdlms/AccessResultCode.java#L1-L104)
- [MethodResultCode.java:1-92](file://src/main/java/org/openmuc/jdlms/MethodResultCode.java#L1-L92)
- [DlmsSnConnection.java:230-430](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L230-L430)
- [WriteRequestProcessor.java:80-180](file://src/main/java-server/org/openmuc/jdlms/internal/association/sn/WriteRequestProcessor.java#L80-L180)

## 结论

jDLMS 的数据访问 API 以 `DlmsConnection` 为核心，通过 `AttributeAddress`、`SetParameter` 和 `MethodParameter` 表达 COSEM 属性与方法访问意图，并通过 `GetResult`、`MethodResult` 以及标准结果码返回操作状态。

在短名称引用（SN）模式下，`DlmsSnConnection` 进一步提供了透明分块写入能力：当单次 SET 参数超过最大 PDU 大小时，客户端会自动将完整 `WriteRequest` 编码为多个块发送，服务端按序号确认并在最后一个块到达后重组，然后递归走正常写入流程。这一过程对上层 API 基本透明，但开发者仍需注意：

- 分块传输仅支持单个 `SetParameter`，批量参数超过 PDU 限制会抛出 `IOException`。
- 服务端返回 `OBJECT_CLASS_INCONSISTENT` 和 `READ_WRITE_DENIED` 可能出现在分块数据或重组结果无效的场景。
- 客户端会根据 `maxSendPduSize()` 判断是否需要分块，并预留块开销。
- 分块传输依赖连续、正确的块序号确认，网络中断或乱序可能导致传输中止。
- 对于超大数据写入，建议预先评估 PDU 大小，合理拆分调用，并对分块失败增加详细日志和重试策略。

在实际开发中，建议遵循以下原则：

- 始终检查结果码，再读取数据。
- 使用批量接口减少网络往返。
- 对临时失败设计有限重试。
- 对权限错误和对象不存在等错误直接上报或告警。
- 使用 `AttributeClass` 和 `MethodClass` 等接口常量减少魔法数字。
- 明确区分属性读取、属性写入和方法调用三种访问模式。
- 在 SN 模式下关注 PDU 大小限制和分块传输行为。

虽然当前仓库中没有以独立类形式暴露 `CosemAttribute` 和 `CosemMethod`，但通过 `AttributeAddress`、`MethodParameter` 和 `CosemResourceDescriptor` 的组合，已经能够完整表达 COSEM 属性与方法的数据访问语义。