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
<div class="wiki-nav"><a href="../../../../index.html">jDLMS Wiki</a> · <a href="../../../../zh/">中文</a> · <a href="../../../../en/">English</a> · <a href="../../../../../index.html">← 返回文档站首页 / Back to jDLMS docs</a></div>

# 按客户端访问控制（Per-Client ACL）

<cite>
**本文引用的文件**   
- [LogicalDevice.java](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构定位](#项目结构定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与复杂度](#性能与复杂度)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
本文档说明 jDLMS 服务端新增的“按客户端访问控制”能力：  
- `LogicalDevice` 新增 `accessRights` 映射与内部类型 `ClientAccessRights`，用于存储每个客户端对属性与方法的最小权限。  
- `DataDirectoryImpl` 在属性与方法的 GET/SET/调用分发路径中，依据当前连接的客户机 ID 查询并应用这些权限。  
- 默认策略由 `applyDefaultAccessPolicy()` 提供：公共客户端只读、管理客户端全权访问；未配置额外权限时保持向后兼容（无额外限制）。  

该特性对应 DLMS/COSEM Blue Book Ed.16 关联对象的 `access_rights` 模型，是全新的服务端安全能力，不改变既有注解声明的语义，而是在其基础上进一步收紧。

## 项目结构定位
本次变更主要位于服务端实现模块：
- 逻辑设备与安全策略定义：`src/main/java-server/org/openmuc/jdlms/LogicalDevice.java`
- 数据目录与服务端请求分发：`src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java`

```mermaid
graph TB
    LD["LogicalDevice<br/>逻辑设备与每客户端权限"] --> DR["DataDirectoryImpl<br/>属性/方法分发与ACL检查"]
    DR --> CL["CosemClassInstance<br/>COSEM类实例"]
    DR --> SD["ServerConnectionData<br/>连接上下文"]
    DR --> AC["Attribute/MethodAccessor<br/>具体访问器"]
```

**图示来源**
- [LogicalDevice.java:1-620](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L620)
- [DataDirectoryImpl.java:1-478](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L478)

**章节来源**
- [LogicalDevice.java:1-620](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L1-L620)
- [DataDirectoryImpl.java:1-478](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L478)

## 核心组件
- `LogicalDevice`
  - 新增字段 `accessRights`：`Map<Integer, ClientAccessRights>`，按客户端 ID 保存最小权限。
  - 新增静态内部类 `ClientAccessRights`：按“类粒度”和“属性/方法粒度”维护访问模式，并提供全局默认值。
  - 新增 API：
    - 属性权限：`addAccessRight(clientId, classId, attributeId, mode)` / `addAccessRight(clientId, classId, mode)` / `addAccessRight(clientId, mode)`
    - 方法权限：`addMethodAccessRight(...)` 的三组重载。
    - 默认策略：`applyDefaultAccessPolicy()`
    - 解析接口：`resolveAttributeAccessMode(...)`、`resolveMethodAccessMode(...)`
  - 常量：`PUBLIC_CLIENT_ID = 16`、`MANAGEMENT_CLIENT_ID = 1`。

- `DataDirectoryImpl`
  - 在 `invokeMethod(...)` 中，先检查注解层面的方法访问模式，再调用 `checkPerClientMethodAccess(...)` 应用 per-client 权限。
  - 在 `set(...)` 与 `get(...)` 中，先检查注解层面的属性访问模式，再通过 `resolvePerClientAttributeMode(...)` 获取 per-client 模式并校验。
  - 若未配置 per-client 权限，则返回 `null` 或回退到注解模式，保持向后兼容。

**章节来源**
- [LogicalDevice.java:190-599](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L190-L599)
- [DataDirectoryImpl.java:60-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L60-L240)

## 架构总览
下图展示一次属性写入请求如何从分发层进入 ACL 检查，再到具体访问器的执行流程。

```mermaid
sequenceDiagram
    participant Client as "DLMS客户端"
    participant Dir as "DataDirectoryImpl"
    participant LD as "LogicalDevice"
    participant ACC as "属性访问器"

    Client->>Dir: "SET(attributeAddress, data)"
    Dir->>Dir: "查找对象实例与属性"
    Dir->>Dir: "检查注解层面访问模式"
    Dir->>LD: "resolveAttributeAccessMode(clientId, classId, attrId, null)"
    LD-->>Dir: "per-client模式 或 null"
    alt "存在 per-client 模式"
        Dir->>Dir: "按 per-client 模式再次校验"
    end
    Dir->>ACC: "调用 set(data, selection, connectionId, securityPolicy)"
    ACC-->>Dir: "成功或抛出异常"
    Dir-->>Client: "返回结果码"
```

**图示来源**
- [DataDirectoryImpl.java:140-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L140-L240)
- [LogicalDevice.java:430-520](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L430-L520)

## 详细组件分析

### LogicalDevice 与 ClientAccessRights
`LogicalDevice` 将 per-client 权限抽象为两个层次：
1. 类级权限：对某 COSEM 类的所有属性或所有方法生效。
2. 成员级权限：对某个属性或方法生效，覆盖类级权限。
3. 默认权限：对当前客户端下所有未显式配置的成员生效。

`ClientAccessRights` 内部使用多张映射表分别缓存：
- 属性成员级与类级访问模式
- 方法成员级与类级访问模式
- 全局默认属性/方法访问模式

权限解析顺序为：成员级 → 类级 → 默认 → 回退参数。因此 per-client 权限只能进一步限制，不能放宽注解已授予的权限。

```mermaid
classDiagram
    class LogicalDevice {
        +int logicalDeviceId
        +Map~Integer,SecuritySuite~ restrictions
        +Map~Integer,ClientAccessRights~ accessRights
        +addAccessRight(...)
        +addMethodAccessRight(...)
        +applyDefaultAccessPolicy()
        +resolveAttributeAccessMode(...)
        +resolveMethodAccessMode(...)
    }

    class ClientAccessRights {
        -AttributeAccessMode defaultAttributeMode
        -MethodAccessMode defaultMethodMode
        -Map~Integer,AttributeAccessMode~ classAttributeModes
        -Map~Integer,MethodAccessMode~ classMethodModes
        -Map~Long,AttributeAccessMode~ attributeModes
        -Map~Long,MethodAccessMode~ methodModes
        -putAttributeAccessMode(...)
        -putClassAttributeAccessMode(...)
        -setDefaultAttributeAccessMode(...)
        -putMethodAccessMode(...)
        -putClassMethodAccessMode(...)
        -setDefaultMethodAccessMode(...)
        -resolveAttributeAccessMode(...)
        -resolveMethodAccessMode(...)
        -key(classId,id) long
    }

    LogicalDevice --> ClientAccessRights : "按clientId持有"
```

**图示来源**
- [LogicalDevice.java:190-599](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L190-L599)

**章节来源**
- [LogicalDevice.java:190-599](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L190-L599)

### DataDirectoryImpl 的分发与 ACL 检查
`DataDirectoryImpl` 在三个关键路径接入 ACL：

1. 方法调用 `invokeMethod(...)`
   - 先根据注解确定 `MethodAccessMode`。
   - 如果注解拒绝或未认证，直接拒绝。
   - 再调用 `checkPerClientMethodAccess(...)`，通过 `LogicalDevice.resolveMethodAccessMode(...)` 获取 per-client 模式，并再次校验。

2. 属性写入 `set(...)`
   - 先按注解检查类型与写入模式。
   - 调用 `resolvePerClientAttributeMode(...)` 获取 per-client 模式；若存在，再用 `checkSetAccessMode(...)` 校验。

3. 属性读取 `get(...)`
   - 先按注解检查读取模式。
   - 调用 `resolvePerClientAttributeMode(...)` 获取 per-client 模式；若存在，再用 `checkGetAccessMode(...)` 校验。

```mermaid
flowchart TD
    Start(["进入分发"]) --> Resolve["解析COSEM对象与属性/方法"]
    Resolve --> AnnotationCheck{"注解层面允许？"}
    AnnotationCheck -- "否" --> Deny["拒绝：OBJECT_UNDEFINED/READ_WRITE_DENIED"]
    AnnotationCheck -- "是" --> PerClient["查询per-client权限"]
    PerClient --> HasPerClient{"是否存在per-client模式？"}
    HasPerClient -- "否" --> Dispatch["调用实际访问器"]
    HasPerClient -- "是" --> ModeCheck["按per-client模式再次校验"]
    ModeCheck --> Dispatch
    Dispatch --> End(["返回结果"])
```

**图示来源**
- [DataDirectoryImpl.java:60-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L60-L240)

**章节来源**
- [DataDirectoryImpl.java:60-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L60-L240)

### 默认访问策略
`applyDefaultAccessPolicy()` 建立符合 DLMS 客户端管理过程的默认行为：
- 公共客户端（ID 16）：
  - 所有属性：`READ_ONLY`
  - 所有方法：`NO_ACCESS`
- 管理客户端（ID 1）：
  - 所有属性：`READ_AND_WRITE`
  - 所有方法：`ACCESS`

后续调用任意 `addAccessRight` / `addMethodAccessRight` 都会覆盖对应类的默认策略，实现更细粒度的收紧。

**章节来源**
- [LogicalDevice.java:430-470](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L430-L470)

### 权限解析算法
`ClientAccessRights` 的解析算法遵循“成员优先、类次之、默认兜底”的顺序：

```mermaid
flowchart TD
    A["开始解析"] --> B["查找成员级映射"]
    B --> C{"找到成员级模式？"}
    C -- "是" --> R["返回成员级模式"]
    C -- "否" --> D["查找类级映射"]
    D --> E{"找到类级模式？"}
    E -- "是" --> F["返回类级模式"]
    E -- "否" --> G["查找默认模式"]
    G --> H{"默认模式非空？"}
    H -- "是" --> I["返回默认模式"]
    H -- "否" --> J["返回fallback"]
```

**图示来源**
- [LogicalDevice.java:520-599](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L520-L599)

**章节来源**
- [LogicalDevice.java:520-599](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L520-L599)

## 依赖关系分析
- `DataDirectoryImpl` 依赖：
  - `LogicalDevice`：解析 per-client 权限。
  - `ServerConnectionData`：获取当前连接的 `clientId` 与 `securitySuite`。
  - `CosemClassInstance`：获取当前对象所属 COSEM 类 ID。
  - 注解元数据：`CosemAttribute.accessMode()`、`CosemMethod.accessMode()`。
- `LogicalDevice` 依赖：
  - `AttributeAccessMode`、`MethodAccessMode`
  - `SecuritySuite`（用于其他客户端限制，与 per-client ACL 正交）
  - `ClientAccessRights`（内部类）

```mermaid
graph LR
    DataDirectoryImpl["DataDirectoryImpl"] --> LogicalDevice["LogicalDevice"]
    DataDirectoryImpl --> ServerConnectionData["ServerConnectionData"]
    DataDirectoryImpl --> CosemClassInstance["CosemClassInstance"]
    LogicalDevice --> ClientAccessRights["ClientAccessRights"]
    LogicalDevice --> AttributeAccessMode["AttributeAccessMode"]
    LogicalDevice --> MethodAccessMode["MethodAccessMode"]
```

**图示来源**
- [DataDirectoryImpl.java:1-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L240)
- [LogicalDevice.java:190-599](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L190-L599)

**章节来源**
- [DataDirectoryImpl.java:1-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L240)
- [LogicalDevice.java:190-599](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L190-L599)

## 性能与复杂度
- 空间复杂度
  - `LogicalDevice.accessRights`：按客户端数量线性增长。
  - `ClientAccessRights`：四个映射表分别按“类数”和“成员数”增长，典型场景下远小于全部对象总数。
- 时间复杂度
  - per-client 权限解析为 O(1) 哈希查找三次（成员 → 类 → 默认）。
  - 每次属性/方法访问增加少量哈希表查找开销，不影响主路径的数据读写本身。
- 安全性与兼容性
  - 未配置 per-client 权限时返回 fallback，保证向后兼容。
  - per-client 权限只能收紧，不能放宽注解声明的权限，避免意外扩大暴露面。

[本节为通用性能讨论，不直接分析具体代码行]

## 故障排查指南
常见问题与建议：

1. 客户端无法读取原本可读取的属性
   - 检查是否调用了 `applyDefaultAccessPolicy()` 后，又为公共客户端设置了更严格的默认或类级权限。
   - 确认是否误用 `NO_ACCESS` 或 `WRITE_ONLY` 等不允许读取的模式。

2. 管理客户端被拒绝写入
   - 检查是否在管理客户端上覆盖了默认策略，导致其属性权限不再是 `READ_AND_WRITE`。
   - 检查方法调用是否被设置为 `NO_ACCESS`。

3. 仅部分属性受限
   - 确认是按“类粒度”还是“成员粒度”设置权限。
   - 注意成员级优先级高于类级，类级优先级高于默认。

4. 日志与错误码
   - 注解层面拒绝通常表现为 `READ_WRITE_DENIED`。
   - per-client 拒绝同样会转换为 `READ_WRITE_DENIED`。
   - 对象不存在时仍可能返回 `OBJECT_UNDEFINED`，需区分是 ACL 拒绝还是对象未注册。

**章节来源**
- [DataDirectoryImpl.java:140-240](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L140-L240)
- [LogicalDevice.java:430-520](file://src/main/java-server/org/openmuc/jdlms/LogicalDevice.java#L430-L520)

## 结论
本次变更在 jDLMS 服务端引入了基于 DLMS 关联对象 `access_rights` 模型的 per-client ACL：
- `LogicalDevice` 负责定义与解析 per-client 权限。
- `DataDirectoryImpl` 在属性与方法分发路径中统一应用这些权限。
- 默认策略使公共客户端只读、管理客户端全权，同时保留向后兼容。
- 设计强调“只收紧、不放宽”，确保现有注解语义不被意外破坏。

生产部署建议：
- 明确启用默认策略 `applyDefaultAccessPolicy()`。
- 仅对需要限制的客户端添加更严格的 per-client 权限。
- 谨慎使用类级默认，优先使用成员级精确限定。
- 结合 `SecuritySuite` 的认证机制，实现双重安全边界。

[本节为总结性内容，不直接分析具体代码行]