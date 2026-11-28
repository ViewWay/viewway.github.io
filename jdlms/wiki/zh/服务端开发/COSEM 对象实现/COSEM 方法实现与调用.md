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

# COSEM 方法实现与调用

<cite>
**本文引用的文件**   
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [MethodAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java)
- [CosemClass.java](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java)
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [AbstarctInvocationCtx.java](file://src/main/java-server/org/openmuc/jdlms/internal/AbstarctInvocationCtx.java)
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [DlmsInvocationContext.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java)
- [DlmsInterceptor.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInterceptor.java)
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)
- [IllegalMethodAccessException.java](file://src/main/java-server/org/openmuc/jdlms/IllegalMethodAccessException.java)
- [IllegalPametrizationError.java](file://src/main/java-server/org/openmuc/jdlms/IllegalPametrizationError.java)
- [SampleClass.java](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构定位](#项目结构定位)
3. [核心组件总览](#核心组件总览)
4. [架构总览](#架构总览)
5. [注解与方法注册机制](#注解与方法注册机制)
6. [参数类型声明、验证与转换](#参数类型声明验证与转换)
7. [访问控制与认证流程](#访问控制与认证流程)
8. [方法签名设计最佳实践](#方法签名设计最佳实践)
9. [方法调用内部执行流程](#方法调用内部执行流程)
10. [异步方法与回调机制](#异步方法与回调机制)
11. [复杂业务逻辑实现模式](#复杂业务逻辑实现模式)
12. [方法重载限制与替代方案](#方法重载限制与替代方案)
13. [依赖关系分析](#依赖关系分析)
14. [性能与可观测性](#性能与可观测性)
15. [故障排查指南](#故障排查指南)
16. [结论](#结论)

## 简介
本文面向在 jDLMS 服务端使用 COSEM 方法的开发者，系统性说明：
- @CosemMethod 注解的方法定义、注册方式及动态调用路径。
- consumes 属性的参数类型声明、校验和默认行为。
- accessMode 的访问控制语义以及与 DLMS 安全策略的结合。
- 方法签名设计原则、返回值封装、异常传播规范。
- 方法调用的完整执行链：从网络请求到反射调用、拦截器、结果编码与分块响应。
- 异步场景下的约束与建议。
- 事务、并发与资源管理在 COSEM 方法中的落地建议。
- 方法重载的限制及推荐替代方案。

## 项目结构定位
COSEM 方法能力集中在服务器端实现中，关键代码位于 `java-server` 源码树；客户端和服务端共享部分公共类（如 MethodParameter、MethodResult）。

```mermaid
graph TB
    subgraph "服务器端"
        A["ActionRequestProcessor<br/>处理 ACTION 请求"]
        B["DataDirectoryImpl<br/>查找对象与方法并做权限检查"]
        C["MethodAccessor<br/>反射调用与参数绑定"]
        D["AbstarctInvocationCtx<br/>拦截上下文基础实现"]
        E["CosemMethod / MethodAccessMode<br/>注解与访问模式"]
    end
    subgraph "公共 API"
        F["MethodParameter<br/>方法调用参数描述"]
        G["MethodResult<br/>远程方法结果封装"]
    end

    A --> B --> C --> D
    C --> E
    A --> F
    C --> G
```

**图示来源**
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [AbstarctInvocationCtx.java](file://src/main/java-server/org/openmuc/jdlms/internal/AbstarctInvocationCtx.java)
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [MethodAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java)
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)

**章节来源**
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)

## 核心组件总览
- CosemMethod：用于标注 COSEM 方法，声明方法 ID、consumes 参数类型、accessMode 访问模式。
- MethodAccessMode：枚举式访问模式，支持无访问、无条件访问、需认证访问。
- DataDirectoryImpl：根据逻辑设备、对象实例和方法 ID 查找目标对象与方法，进行访问控制检查，再委托 MethodAccessor 执行。
- MethodAccessor：负责参数绑定、反射调用、拦截器链、返回值规范化。
- AbstarctInvocationCtx / DlmsInvocationContext：为拦截器提供统一上下文，暴露目标对象、参数、成员、服务类型与安全策略。
- ActionRequestProcessor：解析 DLMS ACTION 请求，构造 MethodParameter，调用 DataDirectory.invokeMethod，并将结果编码为响应，必要时分块传输。
- MethodParameter：携带 classId、instanceId、methodId 与可选参数 DataObject。
- MethodResult：远程方法的结果容器，包含结果码与可选数据体。
- IllegalMethodAccessException / IllegalPametrizationError：方法访问错误与服务器配置错误的专用类型。

**章节来源**
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [MethodAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [AbstarctInvocationCtx.java](file://src/main/java-server/org/openmuc/jdlms/internal/AbstarctInvocationCtx.java)
- [DlmsInvocationContext.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java)
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)
- [IllegalMethodAccessException.java](file://src/main/java-server/org/openmuc/jdlms/IllegalMethodAccessException.java)
- [IllegalPametrizationError.java](file://src/main/java-server/org/openmuc/jdlms/IllegalPametrizationError.java)

## 架构总览
COSEM 方法的端到端调用链路如下：

```mermaid
sequenceDiagram
    participant Client as "DLMS 客户端"
    participant APDU as "Association Layer"
    participant ARP as "ActionRequestProcessor"
    participant DIR as "DataDirectoryImpl"
    participant ACC as "MethodAccessor"
    participant OBJ as "CosemInterfaceObject 子类"
    participant INT as "DlmsInterceptor"

    Client->>APDU: "发送 ACTION 请求"
    APDU->>ARP: "解析并分发 ACTION"
    ARP->>DIR: "invokeMethod(classId, instanceId, methodId, param)"
    DIR->>DIR: "查找对象与方法<br/>校验 MethodAccessMode"
    DIR->>ACC: "委托 MethodAccessor.invoke(...)"
    ACC->>INT: "如有拦截器则进入拦截链"
    INT-->>ACC: "返回 proceed() 结果或抛出异常"
    ACC->>OBJ: "反射调用目标方法"
    OBJ-->>ACC: "返回 DataObject 或抛异常"
    ACC-->>DIR: "返回规范化后的 DataObject"
    DIR-->>ARP: "返回 DataObject"
    ARP->>ARP: "封装 MethodResultCode 与数据体"
    ARP-->>Client: "ACTION 响应(可能分块)"
```

**图示来源**
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [DlmsInterceptor.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInterceptor.java)

## 注解与方法注册机制
### CosemMethod 注解
- id：方法编号，必须大于 0。同一类内不允许重复方法 ID。
- consumes：声明方法参数类型，类型为 DataObject.Type。默认值表示“不关心”。
- accessMode：方法访问模式，默认允许访问。

注解文档明确：被注解方法必须是 public，最多一个 DataObject 参数，可返回 DataObject，并可抛出 IllegalMethodAccessException。

### CosemClass 注解
- 将 Java 类标记为 COSEM 类，指定 classId 与 version。
- 该类继承自 CosemInterfaceObject，方可参与 DLMS 对象模型。

### 注册时机
- 方法元信息在运行时通过反射收集：MethodAccessor 保存 Method、CosemMethod、参数类型、返回类型等信息。
- DataDirectoryImpl 按 classId + instanceId + methodId 查找 MethodAccessor。
- 如果找不到对象或方法，会抛出 IllegalMethodAccessException，对应 OBJECT_UNDEFINED。

**章节来源**
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [CosemClass.java](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java)
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)

## 参数类型声明、验证与转换
### consumes 的作用
- 声明入参期望的 DataObject.Type。
- 若未传入参数或参数为空，且 consumes 为 DONT_CARE，则向方法传递 DataObject.newNullData()。
- 若未传入参数且方法只接收连接标识 Long，则仅注入连接标识。
- 如果传入参数类型与 consumes 不一致且非 DONT_CARE，则抛出非法方法访问异常，结果为 TYPE_UNMATCHED。

注意：jDLMS 不会自动把任意 Java 类型转换为 DataObject；方法签名约定为 DataObject 或 Long（连接标识）。

### 参数绑定规则
MethodAccessor.buildMethodArguments 的核心规则：
- 没有参数或空参数：
  - 如果方法只有一个参数且类型为 Long，则注入 connectionId。
  - 否则，如果 consumes 为 DONT_CARE，则注入 DataObject.newNullData()，并在有两个参数时追加 connectionId。
- 有参数且类型匹配或 consumes 为 DONT_CARE：
  - 注入 DataObject 参数，并在有两个参数时追加 connectionId。
- 其他情况：抛出 TYPE_UNMATCHED。

### 参数校验与拦截器修正
- 拦截器可通过 DlmsInvocationContext.setParameters 修改参数，但受严格校验：
  - 原方法不接受参数时禁止设置。
  - 参数个数必须一致。
  - 每个位置的类型必须可赋值给原参数类型。
  - 当原参数类型为 DataObject 且指定了 consumes 类型时，新 DataObject 类型必须匹配。

### 默认值处理
- 框架不提供显式“参数默认值”语法。
- 若希望“可选参数”，应使用 consumes = Type.DONT_CARE，并在方法体内自行判断 DataObject 是否为空或是否包含有效值。

```mermaid
flowchart TD
    Start(["开始"]) --> CheckParam["是否存在入参?"]
    CheckParam -->|否| NoParam{"consumes 是否为 DONT_CARE?"}
    NoParam -->|是| InjectNull["注入空 DataObject"]
    NoParam -->|否| OneLong{"是否仅含 Long 参数?"}
    OneLong -->|是| InjectConn["注入 connectionId"]
    OneLong -->|否| ErrorType["抛出 TYPE_UNMATCHED"]
    CheckParam -->|是| MatchType{"类型匹配或 DONT_CARE?"}
    MatchType -->|否| ErrorType
    MatchType -->|是| UseData["使用 DataObject 参数"]
    InjectNull --> End(["结束"])
    InjectConn --> End
    UseData --> End
    ErrorType --> End
```

**图示来源**
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [AbstarctInvocationCtx.java](file://src/main/java-server/org/openmuc/jdlms/internal/AbstarctInvocationCtx.java)

**章节来源**
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [AbstarctInvocationCtx.java](file://src/main/java-server/org/openmuc/jdlms/internal/AbstarctInvocationCtx.java)

## 访问控制与认证流程
MethodAccessMode 提供三种访问模式：
- NO_ACCESS：拒绝所有访问。
- ACCESS：无条件允许访问。
- AUTHENTICATED_ACCESS：仅允许已认证的客户端访问。

DataDirectoryImpl.invokeMethod 的流程：
1. 根据 logicalDeviceId、classId、instanceId、methodId 找到 CosemClassInstance 与 MethodAccessor。
2. 获取当前连接的 SecurityPolicy。
3. 读取方法的 accessMode。
   - 若为 NO_ACCESS，直接拒绝。
   - 若为 AUTHENTICATED_ACCESS，且当前 SecurityPolicy 未认证，则拒绝。
4. 通过 MethodAccessor.invoke 完成实际调用。

此外，ActionRequestProcessor 对 Association LN 对象的特殊处理：
- 未认证连接只能调用 Association LN 的特定方法（例如关联建立相关方法），否则会报 SERVICE_NOT_ALLOWED。

```mermaid
flowchart TD
    S["收到 ACTION 请求"] --> Lookup["查找对象与方法"]
    Lookup --> Mode{"读取 accessMode"}
    Mode -->|NO_ACCESS| DenyNo["拒绝: READ_WRITE_DENIED"]
    Mode -->|ACCESS| Proceed["继续调用"]
    Mode -->|AUTHENTICATED_ACCESS| AuthCheck{"SecurityPolicy 是否已认证?"}
    AuthCheck -->|否| DenyAuth["拒绝: READ_WRITE_DENIED"]
    AuthCheck -->|是| Proceed
    Proceed --> Result["返回调用结果"]
```

**图示来源**
- [MethodAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)

**章节来源**
- [MethodAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)

## 方法签名设计最佳实践
### 参数设计
- 优先使用 DataObject 作为唯一业务参数，并通过 consumes 精确声明类型。
- 如需连接标识，使用 Long 作为第二个参数；仅在确实需要时使用。
- 避免引入过多参数；COSEM 协议层以单个 DataObject 承载参数内容。
- 对可选参数，使用 consumes = Type.DONT_CARE，并在方法内部判断 null 或空值。

### 返回值处理
- 方法可以返回 void 或 DataObject。
- 若返回 void，MethodAccessor 会将其包装为空的 DataObject，再由上层转为 MethodResult。
- 业务返回值建议封装在 DataObject 中，便于序列化和类型一致性。

### 异常抛出规范
- 业务访问失败应抛出 IllegalMethodAccessException，并附带 MethodResultCode，以便客户端获得结构化错误码。
- 不要随意抛出未捕获异常，否则会被框架包装成 OTHER_REASON，丢失具体原因。
- 参数错误由框架内部抛出 TYPE_UNMATCHED；不要在业务层重复实现类型校验。

### 示例参考
SampleClass 展示了两种典型用法：
- 仅接收连接标识的方法。
- 接收 DataObject 并抛出非法访问异常的方法。

**章节来源**
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)
- [IllegalMethodAccessException.java](file://src/main/java-server/org/openmuc/jdlms/IllegalMethodAccessException.java)
- [SampleClass.java](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java)

## 方法调用内部执行流程
### 反射调用与拦截器
MethodAccessor.invoke：
1. 构建参数数组 buildMethodArguments。
2. 取得目标对象实例与拦截器。
3. 若有拦截器，创建 MethodInvocationCtx 并调用 interceptor.intercept。
4. 若无拦截器，直接 saveInvoke 反射调用。
5. 如果方法返回值为空且 returnType 不为空，包装为空的 DataObject。

拦截器链：
- 通过 DlmsInvocationContext 暴露目标对象、参数、成员、服务类型和安全策略。
- 拦截器可调用 proceed 执行后续调用，也可提前返回或抛出异常。

### 结果封装
- 反射调用返回 DataObject 后，上层将其转换为 ASN.1 Data。
- ActionRequestProcessor 将 DataObject 放入 Action_Response_With_Optional_Data，并附带 MethodResultCode。
- 如果响应过大，采用分块响应：先发送首块，再循环等待客户端继续请求。

```mermaid
sequenceDiagram
    participant ACC as "MethodAccessor"
    participant INT as "DlmsInterceptor"
    participant CTX as "MethodInvocationCtx"
    participant OBJ as "目标方法"

    ACC->>ACC: "buildMethodArguments()"
    ACC->>INT: "intercept(ctx)"
    INT->>CTX: "proceed()"
    CTX->>OBJ: "反射调用"
    OBJ-->>ACC: "DataObject 或异常"
    ACC-->>INT: "返回 DataObject"
    INT-->>ACC: "返回 DataObject"
```

**图示来源**
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [DlmsInvocationContext.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java)
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)

**章节来源**
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [DlmsInvocationContext.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java)
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)

## 异步方法与回调机制
- 框架未提供基于注解的异步方法支持。
- COSEM 方法是同步反射调用，MethodAccessor.saveInvoke 直接阻塞直到方法返回。
- 若需要在方法内部执行耗时任务，应在业务层自行使用线程池、Future 或回调，并保证：
  - 不在 DLMS 工作线程上长时间阻塞。
  - 正确传播异常，使上层能封装为 MethodResultCode。
  - 合理设置超时与重试策略，避免连接积压。

因此，“异步方法”的实现应由业务侧承担，而不是依赖框架回调。

**章节来源**
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)

## 复杂业务逻辑实现模式
### 事务处理
- COSEM 层不内置事务语义。建议在业务方法中封装事务边界，例如数据库事务、消息事务。
- 发生异常时，应确保回滚并抛出 IllegalMethodAccessException，携带合适的 MethodResultCode。

### 并发控制
- DataDirectoryImpl.invokeMethod 是同步调用，不同请求可由不同线程并发执行。
- 若方法访问共享状态，需自行加锁或使用并发安全数据结构。
- 避免在方法内持有长时间锁，以免降低整体吞吐。

### 资源管理
- 在方法中打开的文件、网络连接、外部服务句柄等，应使用 try-with-resources 或 finally 释放。
- 对可中断操作，关注线程中断状态，及时退出以避免资源泄露。

### 可观测性
- 通过 DlmsInterceptor 记录入参、出参、耗时、异常。
- 结合日志系统输出 classId、instanceId、methodId、MethodResultCode，便于问题追踪。

[本节为通用实践指导，不直接分析具体源码]

## 方法重载限制与替代方案
- jDLMS 通过 methodId 定位方法，而非 Java 方法签名。
- 同一 COSEM 类中不允许歧义的方法 ID；注解文档明确指出“类内方法 ID 不得重复”。
- 不建议依赖 Java 方法重载来区分不同语义，因为底层路由基于 methodId。
- 推荐替代方案：
  - 使用单一方法，通过 DataObject 内的结构体字段区分不同操作。
  - 使用不同的 methodId 表达不同业务动作。
  - 在拦截器中统一校验参数结构，减少业务方法分支复杂度。

**章节来源**
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)

## 依赖关系分析
```mermaid
classDiagram
    class CosemMethod {
        +id()
        +consumes()
        +accessMode()
    }
    class MethodAccessMode {
        +NO_ACCESS
        +ACCESS
        +AUTHENTICATED_ACCESS
    }
    class DataDirectoryImpl {
        +invokeMethod(logicalDeviceId, params, connectionId)
    }
    class MethodAccessor {
        +invoke(dlmsClassInstance, argument, connectionId, securityPolicy)
        -buildMethodArguments(argument, connectionId)
        -saveInvoke(instance, methodArguments)
    }
    class ActionRequestProcessor {
        +processRequest(request)
        -invokeMethod(methodDescriptor, param)
    }
    class DlmsInvocationContext {
        +getTarget()
        +getParameters()
        +setParameters(params)
        +getCosemResourceDescriptor()
        +getMember()
        +getXDlmsServiceType()
        +getSecurityPolicy()
        +proceed()
    }
    class MethodParameter {
        +getParameter()
    }
    class MethodResult {
        +getResultData()
        +getResultCode()
    }

    DataDirectoryImpl --> MethodAccessor : "调用"
    ActionRequestProcessor --> DataDirectoryImpl : "委托"
    MethodAccessor --> DlmsInvocationContext : "使用"
    MethodAccessor --> CosemMethod : "读取注解"
    DataDirectoryImpl --> MethodAccessMode : "检查"
    ActionRequestProcessor --> MethodParameter : "构造"
    ActionRequestProcessor --> MethodResult : "封装结果"
```

**图示来源**
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [MethodAccessMode.java](file://src/main/java-server/org/openmuc/jdlms/MethodAccessMode.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)
- [DlmsInvocationContext.java](file://src/main/java-server/org/openmuc/jdlms/DlmsInvocationContext.java)
- [MethodParameter.java](file://src/main/java/org/openmuc/jdlms/MethodParameter.java)
- [MethodResult.java](file://src/main/java/org/openmuc/jdlms/MethodResult.java)

## 性能与可观测性
- 反射调用存在一定开销，但通常可接受；热点方法可通过缓存 Method 对象减少反射成本。MethodAccessor 已在构造时保存 Method 引用。
- 大响应分块传输会增加往返次数，应尽量压缩 DataObject 内容或拆分业务接口。
- 拦截器适合集中统计指标，但应避免在拦截器中进行重 IO。
- 在高并发下，注意业务方法的锁粒度，避免全局锁。

[本节为通用性能建议，不直接分析具体源码]

## 故障排查指南
### 常见错误与定位
- 对象或方法不存在：
  - 表现为 OBJECT_UNDEFINED。
  - 检查 classId、instanceId、methodId 是否与 COSEM 类定义一致。
- 参数类型不匹配：
  - 表现为 TYPE_UNMATCHED。
  - 检查 consumes 与客户端传入的 DataObject 类型是否一致。
- 访问被拒绝：
  - 表现为 READ_WRITE_DENIED。
  - 检查 accessMode 与当前 SecurityPolicy 是否满足要求。
- 业务异常被包装为 OTHER_REASON：
  - 检查是否在业务方法中抛出未预期的异常。
  - 建议使用 IllegalMethodAccessException 携带明确的 MethodResultCode。
- 服务器配置错误：
  - 使用 IllegalPametrizationError 表示服务器初始化或参数配置错误。

### 调试建议
- 在 DlmsInterceptor 中打印 getCosemResourceDescriptor() 与 getParameters()，确认请求是否到达预期对象与方法。
- 检查 ActionRequestProcessor 的分块响应路径，确认客户端是否正确处理 Pblock。
- 对 METHOD 反射调用失败的堆栈，重点关注 InvocationTargetException 的真实原因。

**章节来源**
- [IllegalMethodAccessException.java](file://src/main/java-server/org/openmuc/jdlms/IllegalMethodAccessException.java)
- [IllegalPametrizationError.java](file://src/main/java-server/org/openmuc/jdlms/IllegalPametrizationError.java)
- [ActionRequestProcessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/association/ln/ActionRequestProcessor.java)
- [MethodAccessor.java](file://src/main/java-server/org/openmuc/jdlms/internal/MethodAccessor.java)

## 结论
COSEM 方法在 jDLMS 中通过注解驱动、反射调用和拦截器扩展形成清晰的职责分层：
- CosemMethod 声明契约：ID、参数类型、访问模式。
- DataDirectoryImpl 负责路由与访问控制。
- MethodAccessor 负责参数绑定、拦截器链与反射调用。
- ActionRequestProcessor 负责协议层编解码与大响应分块。

实践中应遵循：
- 使用 DataObject 作为统一参数载体，并通过 consumes 精确声明类型。
- 使用 accessMode 控制方法访问权限，并结合 DLMS 认证机制。
- 使用 IllegalMethodAccessException 表达业务访问错误，保留 MethodResultCode。
- 避免依赖方法重载，改用 methodId 或参数结构区分业务。
- 对异步、事务、并发和资源管理，在业务层自行设计，并在拦截器中增强可观测性。