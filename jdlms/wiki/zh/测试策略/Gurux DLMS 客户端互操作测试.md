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

# Gurux DLMS 客户端互操作测试

<cite>
**本文引用的文件**   
- [GuruxInteropTest.java](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java)
- [TestCosemClass.java](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java)
- [build.gradle](file://build.gradle)
- [PROTOCOL_COMPLIANCE.md](file://docs/PROTOCOL_COMPLIANCE.md)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖与外部集成](#依赖与外部集成)
7. [性能与可靠性特征](#性能与可靠性特征)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本文件面向新增的端到端互操作测试主题，围绕 `src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java` 展开。该测试通过引入独立第三方 DLMS 协议栈 Gurux DLMS 客户端，连接 jDLMS 服务器，验证 AARQ/AARE 协商与 COSEM 属性读取是否能在真实网络字节流层面互通。其意义在于：除了单元测试和同仓库内部端到端测试外，jDLMS 服务器的 DLMS/COSEM 行为还通过了另一套实现的对端解码与交互验证，是协议符合性的额外证据。

## 项目结构定位
Gurux 互操作测试属于集成测试（integration test）子模块，位于 `src/itest/java/org/openmuc/jdlms/itest/`。它不是普通单元测试，也不属于主程序代码；其职责是在同一进程内启动一个最小化的 jDLMS 服务器，再使用 Gurux 客户端直接访问本地 TCP 端口，完成一次完整的 DLMS 会话与数据读取。

```mermaid
graph TB
    subgraph "集成测试环境"
        JUnit["JUnit 5 测试引擎"]
        GuruxClient["Gurux DLMS 客户端<br/>org.gurux:gurux.dlms"]
        SocketLayer["Java Socket / TCP 层"]
        JdlmsServer["jDLMS 服务器<br/>DlmsServer.tcpServerBuilder()"]
        LogicalDevice["逻辑设备<br/>LogicalDevice(1)"]
        TestClass["测试 COSEM 类<br/>TestCosemClass"]
    end

    JUnit --> GuruxClient
    GuruxClient --> SocketLayer
    SocketLayer --> JdlmsServer
    JdlmsServer --> LogicalDevice
    LogicalDevice --> TestClass
```

**图表来源**
- [GuruxInteropTest.java:40-79](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L40-L79)
- [GuruxInteropTest.java:81-131](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L81-L131)
- [TestCosemClass.java:24-33](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L24-L33)

**章节来源**
- [GuruxInteropTest.java:1-158](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L1-L158)
- [TestCosemClass.java:1-98](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L98)

## 核心组件
- **GuruxInteropTest**：Jupiter 测试类，负责生命周期管理、服务器启动、Gurux 客户端配置、AARQ/AARE 协商、GET 请求、分块响应处理与结果断言。
- **DlmsServer**：jDLMS 服务端入口，测试中使用 TCP 服务器构建器创建监听实例。
- **LogicalDevice**：逻辑设备容器，测试中注册 ID 为 1 的逻辑设备并挂载测试 COSEM 对象。
- **TestCosemClass**：测试用 COSEM 类，提供用于常规属性与方法测试的数据模型；本互操作测试主要依赖逻辑设备内置属性进行校验。
- **GXDLMSClient**：第三方 Gurux DLMS 客户端，发起 AARQ、GET、接收 AARE 与 GET_RESPONSE，并自动解析 COSEM PDU。

这些组件共同构成“第三方客户端 → jDLMS 服务器 → 逻辑设备 → COSEM 对象”的最小可验证链路。

**章节来源**
- [GuruxInteropTest.java:40-79](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L40-L79)
- [GuruxInteropTest.java:81-131](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L81-L131)
- [TestCosemClass.java:24-33](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L24-L33)

## 架构总览
从协议层看，本次测试覆盖两个关键阶段：

1. **关联协商阶段**：Gurux 客户端发送 AARQ，jDLMS 服务器返回 AARE。该阶段证明 jDLMS 服务器能正确构造 ACSE/Association 相关报文，并被第三方栈接受。
2. **数据访问阶段**：Gurux 客户端对逻辑设备名称对象发起 GET 请求，jDLMS 服务器返回 GET_RESPONSE；如果响应过大，则走通用块传输流程，直到累积完整。

```mermaid
sequenceDiagram
    participant Test as "JUnit 测试"
    participant Client as "Gurux 客户端"
    participant Server as "jDLMS 服务器"
    participant LD as "逻辑设备"
    participant COSEM as "COSEM 对象"

    Test->>Server: "启动 TCP 服务器并注册逻辑设备"
    Test->>Client: "配置客户端地址、接口类型等"
    Client->>Server: "AARQ"
    Server-->>Client: "AARE"
    Note over Client,Server: "关联协商成功"

    Client->>Server: "GET 逻辑设备名称"
    Server->>LD: "查找逻辑设备"
    LD->>COSEM: "读取属性值"
    COSEM-->>Server: "返回属性数据"
    Server-->>Client: "GET_RESPONSE"
    alt "需要分块响应"
        loop "逐块接收"
            Client->>Server: "receiverReady"
            Server-->>Client: "下一块或完成标志"
        end
    end
    Test->>Test: "断言响应命令与属性值"
```

**图表来源**
- [GuruxInteropTest.java:81-131](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L81-L131)
- [GuruxInteropTest.java:133-158](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L133-L158)

## 详细组件分析

### GuruxInteropTest 测试类
该类是一个端到端互操作测试，重点职责包括：

- **服务器初始化**：在 `@BeforeEach` 中创建逻辑设备并注册测试 COSEM 对象，然后启动 TCP 服务器。
- **客户端初始化**：设置逻辑名称引用、客户端地址、服务器地址以及 DLMS 接口类型为 WRAPPER。
- **AARQ/AARE 验证**：通过 Gurux 客户端生成 AARQ 帧，手动写入 Socket，再读取服务器响应并断言命令为 AARE。
- **属性读取**：对逻辑设备名称对象发起 GET 请求，并使用 Gurux 客户端将收到的 DLMS TCP wrapper 帧解析成响应。
- **分块响应循环**：如果响应未完成，则调用 `receiverReady` 继续请求下一块，直到 `isComplete()` 为真。
- **值断言**：最终断言响应命令为 GET_RESPONSE，并将属性值转换为字符串后与期望值比较。

```mermaid
flowchart TD
    Start(["测试方法入口"]) --> Setup["建立 Gurux 客户端"]
    Setup --> Connect["连接到本地 DLMS TCP 端口"]
    Connect --> SendAarq["发送 AARQ 帧"]
    SendAarq --> ReadAare["读取并解析 AARE"]
    ReadAare --> CheckAare{"AARE 命令是否正确？"}
    CheckAare -->|否| FailAare["断言失败：服务器未返回 AARE"]
    CheckAare -->|是| SendGet["发送 GET 逻辑设备名称"]
    SendGet --> ReadGet["读取 GET_RESPONSE"]
    ReadGet --> IsComplete{"响应是否完整？"}
    IsComplete -->|否| SendNext["发送 receiverReady 并继续读取"]
    SendNext --> ReadGet
    IsComplete -->|是| ValidateValue["断言命令与属性值"]
    ValidateValue --> End(["测试结束"])
    FailAare --> End
```

**图表来源**
- [GuruxInteropTest.java:81-131](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L81-L131)

**章节来源**
- [GuruxInteropTest.java:40-79](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L40-L79)
- [GuruxInteropTest.java:81-131](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L81-L131)
- [GuruxInteropTest.java:133-158](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L133-L158)

### 网络帧读取与 DLMS TCP wrapper 处理
`readReply` 方法承担底层字节流读取职责：

- 每次读取 8 字节 TCP wrapper 头。
- 根据长度字段决定是否需要继续读取载荷。
- 将头部与载荷组合成完整 DLMS TCP wrapper 帧。
- 交给 Gurux 客户端的 `getData` 方法解析。
- 返回 `reply.isComplete()` 表示当前帧是否足以构成一条完整 DLMS 响应。

这使测试不依赖 jDLMS 内部的客户端实现，而是把网络字节流交给第三方栈解释，从而形成真正的跨实现互操作验证。

```mermaid
flowchart TD
    Entry(["readReply 入口"]) --> ReadHeader["读取 8 字节头部"]
    ReadHeader --> ParseLength["解析长度字段"]
    ParseLength --> HasPayload{"是否有载荷？"}
    HasPayload -->|是| ReadPayload["读取 length 字节载荷"]
    HasPayload -->|否| BuildFrame["构造空载荷帧"]
    ReadPayload --> BuildFrame
    BuildFrame --> FeedClient["调用 client.getData(frame, reply)"]
    FeedClient --> ReturnComplete["返回 reply.isComplete()"]
```

**图表来源**
- [GuruxInteropTest.java:133-158](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L133-L158)

**章节来源**
- [GuruxInteropTest.java:133-158](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L133-L158)

### 测试 COSEM 类与逻辑设备
`TestCosemClass` 是一个通用测试 COSEM 类，定义了一些属性、方法和大响应场景。虽然 Gurux 互操作测试没有直接读取该类的自定义属性，但它仍被注册到逻辑设备中，作为 jDLMS 服务器能力的一部分存在。

```mermaid
classDiagram
    class TestCosemClass {
        +CLASS_ID : int
        +ID : String
        +BIG_REPLY_SIZE : int
        +getD1() DataObject
        +setD1(DataObject) void
        +getD2() DataObject
        +getD3() DataObject
        +hello() void
        +hello2(DataObject) DataObject
        +bigReply() DataObject
    }
```

**图表来源**
- [TestCosemClass.java:24-98](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L24-L98)

**章节来源**
- [TestCosemClass.java:1-98](file://src/itest/java/org/openmuc/jdlms/itest/TestCosemClass.java#L1-L98)

## 依赖与外部集成
该测试引入了第三方 Gurux DLMS 客户端，但仅作为集成测试依赖，不作为生产依赖：

- `org.gurux:gurux.dlms:4.0.97`：Gurux DLMS 客户端实现。
- `org.gurux:gurux.net:1.0.32`：Gurux 网络层支持。
- 两者通过 `itestImplementation` 引入，只在集成测试任务中生效。

```mermaid
graph LR
    JdlmsProject["jDLMS 项目"]
    Gradle["Gradle 构建脚本"]
    GuruxDlms["gurux.dlms 4.0.97"]
    GuruxNet["gurux.net 1.0.32"]
    Junit["JUnit Jupiter 5.10.2"]

    Gradle --> GuruxDlms
    Gradle --> GuruxNet
    Gradle --> Junit
    JdlmsProject --> Gradle
```

**图表来源**
- [build.gradle:92-103](file://build.gradle#L92-L103)
- [build.gradle:126](file://build.gradle#L126)

**章节来源**
- [build.gradle:92-103](file://build.gradle#L92-L103)
- [build.gradle:126](file://build.gradle#L126)

## 性能与可靠性特征
- **超时控制**：测试方法设置了 30 秒超时，防止挂起。Socket 读操作也设置了 10 秒超时，避免阻塞时间过长。
- **分块响应处理**：对于可能超过协商 PDU 大小的响应，测试通过循环调用 `receiverReady` 获取后续块，直到 Gurux 客户端认为响应完整。
- **资源清理**：`@AfterEach` 确保服务器关闭，即使测试中途失败也能释放监听端口。
- **最小化服务器状态**：只注册一个逻辑设备和一个测试 COSEM 类，降低测试环境复杂性，提高稳定性。

这些设计让测试既具备端到端真实性，又保持执行时间可控和资源安全。

**章节来源**
- [GuruxInteropTest.java:81-131](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L81-L131)
- [GuruxInteropTest.java:61-79](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L61-L79)

## 故障排查指南
当 Gurux 互操作测试失败时，可按以下路径定位问题：

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| AARQ 发出后无响应或连接断开 | jDLMS 服务器未启动、端口被占用、防火墙阻止本地回环 | 确认 `setup()` 已执行；检查端口 `4059`；查看服务器构建日志 |
| Gurux 报告 AARE 非预期 | jDLMS 服务器协商参数不符合 Gurux 预期 | 检查 Gurux 客户端接口类型、逻辑名称引用、地址配置 |
| GET 请求超时或 socket 提前关闭 | 服务器未返回 GET_RESPONSE 或响应不完整 | 检查逻辑设备是否存在、属性寻址是否正确、服务器是否崩溃 |
| 分块响应无法完成 | 服务器未按块响应或 Gurux 未收到 `receiverReady` | 确认循环中持续调用 `receiverReady` 并刷新输出 |
| 属性值不等于期望值 | COSEM 属性返回值异常或字符编码不一致 | 检查逻辑设备名称是否为 `"LDI"`；确认字节数组转字符串使用 ASCII |
| 端口冲突 | 其他进程占用 `4059` | 更换端口或在测试前释放端口；确认 `tearDown()` 执行 |

该测试本身包含两处关键断言：

1. AARQ 对应响应必须是 AARE。
2. GET 对应响应必须是 GET_RESPONSE，且属性值等于逻辑设备名称 `"LDI"`。

因此，大多数失败可以归约为“协商失败”或“数据访问失败”两类。

**章节来源**
- [GuruxInteropTest.java:81-131](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L81-L131)

## 结论
`GuruxInteropTest` 引入了独立的 Gurux DLMS 客户端，以真实网络字节流方式验证 jDLMS 服务器的 DLMS/COSEM 行为。它不仅覆盖了 AARQ/AARE 协商，还覆盖了属性读取与潜在的分块传输路径，是对单元测试和同仓库内部测试的重要补充。结合现有协议符合性矩阵文档，该测试可作为 jDLMS 服务器与第三方实现互操作的端到端证据，尤其适用于验证应用层协商和数据访问是否符合 DLMS/COSEM 规范。

**章节来源**
- [GuruxInteropTest.java:1-158](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L1-L158)
- [PROTOCOL_COMPLIANCE.md:1-100](file://docs/PROTOCOL_COMPLIANCE.md#L1-L100)