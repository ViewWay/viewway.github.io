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

# COSEM 对象模型

<cite>
**本文引用的文件**   
- [CosemClass.java](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java)
- [CosemInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java)
- [CosemAttribute.java](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java)
- [CosemMethod.java](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java)
- [CosemSnInterfaceObject.java](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java)
- [DataDirectory.java](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java)
- [DataDirectoryImpl.java](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java)
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [SampleClass.java](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java)
- [AssociationLnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java)
- [Clock.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java)
- [AssociationSnClass.java](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java)
- [CosemResourceDescriptor.java](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java)
- [AttributeAddress.java](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java)
- [DlmsLnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java)
- [DlmsSnConnection.java](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java)
- [InterfaceClass.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java)
- [ArbitratorAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/ArbitratorAttribute.java)
- [ArbitratorMethod.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/method/ArbitratorMethod.java)
- [AssociationLnAttribute.java](file://src/main/java/org/openmuc/jdlms/interfaceclass/attribute/AssociationLnAttribute.java)
- [MetadataBatch1Test.java](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch1Test.java)
- [VersionedAttributesTest.java](file://src/test/java/org/openmuc/jdlms/interfaceclass/VersionedAttributesTest.java)
</cite>

## 更新摘要
**变更内容**   
- 新增 Blue Book Ed.16 标准中的 65 个接口类支持（有线 M-Bus、PRIME/G3-PLC/HS-PLC PLC、Wi-SUN/LoRaWAN/SCHC-LPWAN LPWAN、蜂窝/GSM、IPv6、S-FSK、ISO/IEC 14908、CoAP、ZigBee，以及 Arbitrator/Limiter/Function Control/Array Manager/Sensor Manager/Measurement Data Monitoring/Parameter Monitor/Compact Data 等控制类）
- 版本升级：AssociationLn v1→v3、AssociationSn v2→v4、MbusClient v1→v2、DisconnectControl v0→v1、AutoAnswer v0→v2、AutoConnect v1→v2、IecTwistedPair v0→v1
- Ipv4Setup/EthernetSetup 属性集重排（保持版本为 0）
- 新增 389+ 属性常量和 41 个方法常量
- 通过 MetadataBatch1Test/MetadataBatch2Test/VersionedAttributesTest 验证完整性

## 目录
1. [引言](#引言)
2. [项目结构中的 COSEM 对象模型](#项目结构中的-cosem-对象模型)
3. [核心概念：类、接口、属性与方法](#核心概念类接口属性与方法)
4. [Blue Book Ed.16 新增接口类](#blue-book-ed16-新增接口类)
5. [架构总览](#架构总览)
6. [关键组件详解](#关键组件详解)
7. [依赖关系分析](#依赖关系分析)
8. [性能与可扩展性](#性能与可扩展性)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 引言
本技术文档围绕 jDLMS 项目中的 COSEM 对象模型展开，重点解释 DLMS/COSEM 面向对象编程理念在代码中的体现：COSEM 类（Class）、预定义接口类（Interface Class）、属性（Attribute）与方法（Method）之间的关系。文档进一步说明抽象基类与具体类的区别、预定义接口类的作用和扩展机制、对象的实例化方式、访问控制与权限管理，并通过仓库中的实际示例展示如何定义自定义 COSEM 类、实现属性和方法、处理参数与返回值。最后给出继承、多态与接口实现的指导原则。

**更新** 本版本新增了 Blue Book Ed.16 标准的完整支持，包括 65 个新接口类和多个现有接口类的版本升级。

## 项目结构中的 COSEM 对象模型
jDLMS 将 COSEM 服务器端模型放在 `src/main/java-server/org/openmuc/jdlms` 下，客户端协议连接逻辑放在 `src/main/java/org/openmuc/jdlms` 下。COSEM 对象模型的根由注解与抽象基类组成；服务器运行时通过数据目录解析这些元数据并路由到具体对象实例。

```mermaid
graph TB
    subgraph "COSEM 模型"
        CosemClass["注解 CosemClass"]
        CosemInterfaceObject["抽象基类 CosemInterfaceObject"]
        CosemSnInterfaceObject["短命名基类 CosemSnInterfaceObject"]
        CosemAttribute["注解 CosemAttribute"]
        CosemMethod["注解 CosemMethod"]
    end

    subgraph "服务器运行时"
        DataDirectory["接口 DataDirectory"]
        DataDirectoryImpl["实现 DataDirectoryImpl"]
        DlmsServer["服务器入口 DlmsServer"]
    end

    subgraph "客户端协议"
        AttributeAddress["属性地址 AttributeAddress"]
        DlmsLnConnection["长名连接 DlmsLnConnection"]
        DlmsSnConnection["短名连接 DlmsSnConnection"]
    end

    subgraph "接口类定义"
        InterfaceClass["枚举 InterfaceClass"]
        AttributeEnums["属性枚举集合"]
        MethodEnums["方法枚举集合"]
    end

    CosemClass --> CosemInterfaceObject
    CosemSnInterfaceObject --> CosemInterfaceObject
    CosemAttribute --> CosemInterfaceObject
    CosemMethod --> CosemInterfaceObject
    DataDirectoryImpl --> CosemInterfaceObject
    DataDirectoryImpl --> CosemAttribute
    DataDirectoryImpl --> CosemMethod
    DlmsServer --> DataDirectoryImpl
    DlmsLnConnection --> AttributeAddress
    DlmsSnConnection --> AttributeAddress
    InterfaceClass --> AttributeEnums
    InterfaceClass --> MethodEnums
```

图示来源
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [DlmsServer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

章节来源
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [DlmsServer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)

## 核心概念：类、接口、属性与方法
- COSEM 类（Class）
  - 使用 `@CosemClass(id, version)` 标注 Java 类，表示该类型是一个 COSEM 对象类。id 为 COSEM 类标识符，version 为版本。
  - 参考路径：[CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- COSEM 接口类（Interface Class）
  - 预定义的 DLMS 标准接口，如数据 Data、寄存器 Register、时钟 Clock、关联 Association 等，用枚举 `InterfaceClass` 描述 id 与版本。
  - 参考路径：[InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- 属性（Attribute）
  - 使用 `@CosemAttribute(id, type, accessMode, selector)` 标注字段或 getter/setter，定义可远程访问的数据项及其访问模式和数据类型。
  - 参考路径：[CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- 方法（Method）
  - 使用 `@CosemMethod(id, consumes, accessMode)` 标注方法，定义可远程调用的操作，支持入参类型约束与访问模式。
  - 参考路径：[CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)

抽象类与具体类的区别
- `CosemInterfaceObject` 是所有 COSEM 对象的抽象基类，封装实例 ID（OBIS 码）与拦截器。
- `CosemSnInterfaceObject` 是短命名场景下的抽象基类，增加 base name 与首个方法偏移量，用于短名称寻址。
- 具体类继承上述基类并用 `@CosemClass` 标注，例如 `SampleClass`、`Clock`、`AssociationLnClass`、`AssociationSnClass`。

预定义接口类的作用与扩展机制
- 预定义接口类由 `InterfaceClass` 枚举声明，配合服务器内部系统类（如 `Clock`、`AssociationLnClass`、`AssociationSnClass`）实现标准行为。
- 扩展机制：用户自定义类通过 `@CosemClass` 注册到服务器的数据目录中，从而被 DLMS 服务发现与调用。

对象的实例化、访问控制与权限管理
- 实例化：COSEM 对象通过构造函数传入 OBIS 实例 ID 与可选拦截器；短命名对象还需提供 base name 和方法偏移。
- 访问控制：
  - 属性：`AttributeAccessMode` 控制读/写/认证读写等。
  - 方法：`MethodAccessMode` 控制是否允许访问、是否需要认证。
- 服务器端校验：`DataDirectoryImpl` 在执行 GET/SET/ACTION 前检查对象是否存在、属性/方法是否存在、访问模式是否满足、数据类型是否匹配。

章节来源
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)

## Blue Book Ed.16 新增接口类

### 新增接口类概览
Blue Book Ed.16 新增了 65 个接口类，涵盖了多种通信技术和控制功能：

**有线 M-Bus 相关**
- MBUS_SLAVE_PORT_SETUP (25)
- MBUS_MASTER_PORT_SETUP (74)
- DLMS_SERVER_MBUS_PORT_SETUP (76)
- MBUS_DIAGNOSTIC (77)

**PLC 通信技术**
- PRIME_PHY_LAYER_COUNTERS (81)
- PRIME_MAC_SETUP (82)
- PRIME_MAC_FUNCTIONAL_PARAMETERS (83)
- PRIME_MAC_COUNTERS (84)
- PRIME_MAC_NETWORK_ADMINISTRATION_DATA (85)
- PRIME_APPLICATION_IDENTIFICATION (86)
- G_3_PLC_* 系列 (90-92, 160-162)
- HS_PLC_* 系列 (140-143)

**LPWAN 通信技术**
- WI_SUN_SETUP (95), WI_SUN_DIAGNOSTIC (96)
- RPL_DIAGNOSTIC (97), MPL_DIAGNOSTIC (98)
- SCHC_LPWAN_SETUP (126), SCHC_LPWAN_DIAGNOSTIC (127)
- LORAWAN_SETUP (128), LORAWAN_DIAGNOSTIC (129)

**其他通信技术与控制类**
- IPV_6_SETUP (48)
- SFSK_* 系列 (50-53, 56)
- ISO_IEC_1_4_9_0_8_* 系列 (130-133)
- COAP_SETUP (152), COAP_DIAGNOSTIC (153)
- LTE_MONITORING (151)
- ZIG_BEE_* 系列 (101-105)

**控制与管理类**
- ARBITRATOR (68)
- LIMITER (71)
- FUNCTION_CONTROL (122)
- ARRAY_MANAGER (123)
- SENSOR_MANAGER (67)
- MEASUREMENT_DATA_MONITORING (66)
- PARAMETER_MONITOR (65)
- COMPACT_DATA (62)

### 版本升级详情
以下接口类进行了版本升级：

| 接口类 | 旧版本 | 新版本 | 主要变更 |
|--------|--------|--------|----------|
| ASSOCIATION_LN | 1 | 3 | 新增 USER_LIST、CURRENT_USER 属性 |
| ASSOCIATION_SN | 2 | 4 | 新增 USER_LIST、CURRENT_USER 属性 |
| MBUS_CLIENT | 1 | 2 | 属性集重新组织 |
| DISCONNECT_CONTROL | 0 | 1 | 新增 OUTPUT_STATE 属性 |
| AUTO_ANSWER | 0 | 2 | 新增 LIST_OF_ALLOWED_CALLERS 属性 |
| AUTO_CONNECT | 1 | 2 | 属性集调整 |
| IEC_TWISTED_PAIR | 0 | 1 | 新增 MODE、COMM_SPEED 属性 |

### 属性与方法常量统计
- **新增属性常量**: 389+ 个
- **新增方法常量**: 41 个
- **覆盖范围**: 所有新增接口类的必需和可选属性/方法

**Section sources**
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- [VersionedAttributesTest.java:1-317](file://src/test/java/org/openmuc/jdlms/interfaceclass/VersionedAttributesTest.java#L1-L317)
- [MetadataBatch1Test.java:1-147](file://src/test/java/org/openmuc/jdlms/interfaceclass/MetadataBatch1Test.java#L1-L147)

## 架构总览
下图展示从客户端发起属性访问到服务器端分派到具体 COSEM 对象的流程。

```mermaid
sequenceDiagram
    participant Client as "客户端"
    participant LnConn as "DlmsLnConnection"
    participant SnConn as "DlmsSnConnection"
    participant Server as "DlmsServer"
    participant Dir as "DataDirectoryImpl"
    participant Obj as "具体 COSEM 对象"
    participant IC as "InterfaceClass"

    Client->>LnConn: "GET/SET 属性 (AttributeAddress)"
    LnConn->>Server: "发送 COSEMPDU"
    Server->>Dir: "查找逻辑设备与对象实例"
    Dir->>IC: "查询接口类版本信息"
    IC-->>Dir: "返回 classId 和 version"
    Dir->>Dir: "校验属性存在性与访问模式"
    Dir->>Obj: "调用 getter/setter 或反射字段"
    Obj-->>Dir: "返回数据或异常"
    Dir-->>Server: "结果或错误码"
    Server-->>Client: "响应 PDU"

    Note over Client,Obj: "短名访问走 DlmsSnConnection，但同样经由 DataDirectoryImpl 分发"
```

图示来源
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsServer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L1-L200)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

## 关键组件详解

### CosemClass、CosemInterfaceObject、CosemSnInterfaceObject
- `CosemClass`
  - 作用：标记一个 Java 类为 COSEM 类，提供 class id 与 version。
  - 设计意图：让服务器反射扫描并注册 COSEM 类。
  - 参考路径：[CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- `CosemInterfaceObject`
  - 作用：所有 COSEM 对象的抽象基类，持有实例 ID 与拦截器。
  - 设计意图：统一实例标识与拦截点，便于审计与扩展。
  - 参考路径：[CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- `CosemSnInterfaceObject`
  - 作用：短命名对象基类，提供 base name 与首个方法偏移，用于 SN 寻址。
  - 设计意图：适配 IEC 62056 短命名规范，减少报文长度。
  - 参考路径：[CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)

```mermaid
classDiagram
    class CosemInterfaceObject {
        +getInstanceId() ObisCode
        +getInterceptor() DlmsInterceptor
    }

    class CosemSnInterfaceObject {
        +getObjectName() int
        +getFirstMethodOffset() int
    }

    class SampleClass
    class Clock
    class AssociationLnClass
    class AssociationSnClass

    CosemSnInterfaceObject --|> CosemInterfaceObject
    SampleClass --|> CosemInterfaceObject
    Clock --|> CosemSnInterfaceObject
    AssociationLnClass --|> CosemInterfaceObject
    AssociationSnClass --|> CosemSnInterfaceObject
```

图示来源
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)
- [SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)
- [Clock.java:1-59](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java#L1-L59)
- [AssociationLnClass.java:1-160](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java#L1-L160)
- [AssociationSnClass.java:1-140](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java#L1-L140)

章节来源
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemInterfaceObject.java#L1-L97)
- [CosemSnInterfaceObject.java:1-97](file://src/main/java-server/org/openmuc/jdlms/CosemSnInterfaceObject.java#L1-L97)

### CosemAttribute 与 CosemMethod
- `CosemAttribute`
  - 字段级注解，定义属性 id、数据类型、访问模式、选择器范围。
  - 支持通过 getter/setter 进行选择性访问与权限校验。
  - 参考路径：[CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- `CosemMethod`
  - 方法级注解，定义方法 id、入参类型、访问模式。
  - 支持抛出 `IllegalMethodAccessException` 以返回 DLMS 方法结果码。
  - 参考路径：[CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)

```mermaid
flowchart TD
    Start(["属性/方法访问请求"]) --> Resolve["根据 @CosemClass/@CosemAttribute/@CosemMethod 解析元数据"]
    Resolve --> Validate["校验访问模式与数据类型"]
    Validate --> Allowed{"允许访问?"}
    Allowed -->|否| Deny["返回拒绝或类型不匹配错误"]
    Allowed -->|是| Dispatch["调度到 getter/setter 或方法实现"]
    Dispatch --> Result["封装 GetResult/MethodResult"]
    Result --> End(["返回客户端"])
    Deny --> End
```

图示来源
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)

章节来源
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)

### 数据目录与服务器运行时
- `DataDirectory`
  - 服务器数据目录接口，用于类型化组织 COSEM 对象实例。
  - 参考路径：[DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- `DataDirectoryImpl`
  - 实现类，负责按逻辑设备与实例 ID 查找对象，校验属性/方法访问模式与类型，执行 GET/SET/ACTION。
  - 参考路径：[DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- `DlmsServer`
  - 服务器入口，管理传输层、会话层、事件通知等，并与 `DataDirectoryImpl` 协作。
  - 参考路径：[DlmsServer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L1-L200)

章节来源
- [DataDirectory.java:1-27](file://src/main/java-server/org/openmuc/jdlms/DataDirectory.java#L1-L27)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [DlmsServer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L1-L200)

### 客户端寻址与连接
- `CosemResourceDescriptor`
  - COSEM 资源描述基类，包含 classId、instanceId、id（属性或方法索引）。
  - 参考路径：[CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- `AttributeAddress`
  - 属性地址，继承自资源描述，支持选择性访问描述。
  - 参考路径：[AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- `DlmsLnConnection` 与 `DlmsSnConnection`
  - 分别实现长名与短名连接，封装 GET/SET/ACTION 的 PDU 构建、块传输、错误处理等。
  - 参考路径：[DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)、[DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)

章节来源
- [CosemResourceDescriptor.java:1-67](file://src/main/java/org/openmuc/jdlms/CosemResourceDescriptor.java#L1-L67)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)

### 预定义接口类与系统类
- 预定义接口类
  - `InterfaceClass` 枚举列举了标准接口类（如 DATA、REGISTER、CLOCK、ASSOCIATION_LN 等），每个条目包含 id 与 version。
  - **更新** 现已包含 159 个接口类定义，涵盖 Blue Book Ed.16 的所有新增接口。
  - 参考路径：[InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- 系统类示例
  - `Clock`：实现 COSEM 时钟接口（id=8），包含时间、时区、夏令时等属性。
  - `AssociationLnClass`：实现长名关联接口（id=15, v=3），管理关联状态、对象列表、安全设置等。
  - `AssociationSnClass`：实现短名关联接口（id=12, v=4），管理短名对象列表与访问权限。
  - 参考路径：[Clock.java:1-59](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java#L1-L59)、[AssociationLnClass.java:1-160](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java#L1-L160)、[AssociationSnClass.java:1-140](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java#L1-L140)

**Section sources**
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)
- [Clock.java:1-59](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/Clock.java#L1-L59)
- [AssociationLnClass.java:1-160](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationLnClass.java#L1-L160)
- [AssociationSnClass.java:1-140](file://src/main/java-server/org/openmuc/jdlms/internal/systemclasses/AssociationSnClass.java#L1-L140)

### 自定义 COSEM 类示例与最佳实践
- 示例类 `SampleClass`
  - 通过 `@CosemClass(id=99)` 定义自定义 COSEM 类。
  - 使用 `@CosemAttribute` 定义只读属性 d1，并提供 get/set 方法。
  - 使用 `@CosemMethod` 定义 hello/hello2 方法，演示无参、有参及返回 DataObject 的方法签名。
  - 参考路径：[SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)

自定义 COSEM 类步骤
- 使用 `@CosemClass(id, version)` 标注自定义类。
- 继承 `CosemInterfaceObject` 或 `CosemSnInterfaceObject`（短名场景）。
- 使用 `@CosemAttribute` 标注字段，或通过 getter/setter 暴露属性。
- 使用 `@CosemMethod` 标注方法，定义入参类型与访问模式。
- 在服务器端将实例添加到逻辑设备与数据目录中，以便客户端访问。

参数与返回值处理
- 方法入参与返回值统一使用 `DataObject`，类型由 `@CosemMethod(consumes)` 与 `DataObject.Type` 约束。
- 属性值也使用 `DataObject`，类型由 `@CosemAttribute(type)` 约束。
- 选择性访问通过 `SelectiveAccessDescription` 传递给 getter/setter，实现复杂过滤。

继承、多态与接口实现指导原则
- 继承
  - 优先继承 `CosemInterfaceObject`；需要短名寻址时继承 `CosemSnInterfaceObject`。
- 多态
  - 通过不同 COSEM 类实现相同语义（如不同数据源），由服务器端数据目录决定实例绑定。
- 接口实现
  - 遵循 `InterfaceClass` 枚举中的标准接口 id/version，确保与 DLMS 标准一致。
  - 对预定义接口类（如 Clock、Association）保持属性/方法编号与语义一致性。
  - **更新** 对于 Blue Book Ed.16 新增的接口类，应使用最新的版本号和属性集。

**Section sources**
- [SampleClass.java:1-66](file://src/main/java-server/org/openmuc/jdlms/app/server/SampleClass.java#L1-L66)
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

## 依赖关系分析
- 注解驱动
  - `@CosemClass`、`@CosemAttribute`、`@CosemMethod` 是 COSEM 对象的元数据来源。
- 运行时分发
  - `DataDirectoryImpl` 依赖注解元数据与对象实例，完成属性与方法分发。
- 客户端协议
  - `AttributeAddress` 与 `CosemResourceDescriptor` 定义客户端侧的资源定位。
  - `DlmsLnConnection`/`DlmsSnConnection` 负责与服务器交换 COSEMPDU。
- 接口类管理
  - `InterfaceClass` 枚举统一管理所有接口类的标识符和版本号。
  - 各属性/方法枚举类通过 `AttributeClass`/`MethodClass` 接口实现标准化访问。

```mermaid
graph LR
    Annotation["@CosemClass/@CosemAttribute/@CosemMethod"] --> Metadata["元数据"]
    Metadata --> Dir["DataDirectoryImpl"]
    Addr["AttributeAddress"] --> Conn["DlmsLnConnection / DlmsSnConnection"]
    Conn --> Server["DlmsServer"]
    Server --> Dir
    Dir --> Object["具体 COSEM 对象"]
    IC["InterfaceClass"] --> AttrEnums["属性枚举"]
    IC --> MethodEnums["方法枚举"]
    AttrEnums --> Dir
    MethodEnums --> Dir
```

图示来源
- [CosemClass.java:1-71](file://src/main/java-server/org/openmuc/jdlms/CosemClass.java#L1-L71)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [DlmsServer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L1-L200)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

章节来源
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [AttributeAddress.java:1-162](file://src/main/java/org/openmuc/jdlms/AttributeAddress.java#L1-L162)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

## 性能与可扩展性
- 批量访问
  - `DlmsLnConnection.get()` 支持批量属性读取，必要时回退为逐个 GET。
  - 当 PDU 过大时抛出非致命异常，提示应用层调整策略。
- 块传输
  - 对于大对象，GET/READ 支持分块传输，避免单次 APDU 超限。
- 短名优化
  - `DlmsSnConnection` 使用短名表降低报文体积，适合受限网络环境。
- 可扩展性
  - 通过新增 `@CosemClass` 类与属性/方法即可扩展业务功能。
  - 利用 `SelectiveAccessDescription` 实现细粒度数据过滤。
- **Blue Book Ed.16 支持**
  - 新增的 65 个接口类提供了丰富的通信控制和监控能力。
  - 版本化的接口类支持向后兼容，确保现有应用的稳定性。

章节来源
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [DlmsSnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsSnConnection.java#L1-L200)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

## 故障排查指南
常见错误与定位要点
- 对象未定义
  - 服务器找不到对应逻辑设备或实例 ID，或类 id 不匹配。
  - 检查 `DataDirectoryImpl.retrieveDlmsClassInstance` 相关逻辑。
  - 参考路径：[DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- 属性未定义或访问拒绝
  - 属性不存在或访问模式不允许（READ_ONLY/NO_ACCESS/AUTHENTICATED_*）。
  - 检查 `@CosemAttribute(accessMode)` 与 `checkSetAccess` 逻辑。
  - 参考路径：[DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- 方法未定义或访问拒绝
  - 方法不存在或访问模式不允许（ACCESS/NO_ACCESS/AUTHENTICATED_ACCESS）。
  - 检查 `@CosemMethod(accessMode)` 与安全策略。
  - 参考路径：[DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- 类型不匹配
  - 属性或方法参数类型与注解不一致。
  - 检查 `@CosemAttribute(type)` 与 `@CosemMethod(consumes)`。
  - 参考路径：[CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)、[CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- PDU 过大
  - 长名批量 GET 超出最大发送 PDU 大小。
  - 检查 `DlmsLnConnection.get()` 的 PDU 大小判断与异常。
  - 参考路径：[DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- **接口类版本不匹配**
  - 客户端和服务端使用的接口类版本不一致。
  - 检查 `InterfaceClass` 枚举中的版本定义是否与 Blue Book Ed.16 保持一致。
  - 参考路径：[InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

**Section sources**
- [DataDirectoryImpl.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/DataDirectoryImpl.java#L1-L200)
- [CosemAttribute.java:1-120](file://src/main/java-server/org/openmuc/jdlms/CosemAttribute.java#L1-L120)
- [CosemMethod.java:1-98](file://src/main/java-server/org/openmuc/jdlms/CosemMethod.java#L1-L98)
- [DlmsLnConnection.java:1-200](file://src/main/java/org/openmuc/jdlms/DlmsLnConnection.java#L1-L200)
- [InterfaceClass.java:1-159](file://src/main/java/org/openmuc/jdlms/interfaceclass/InterfaceClass.java#L1-L159)

## 结论
jDLMS 的 COSEM 对象模型以注解驱动的元数据为核心，通过抽象基类统一实例标识与访问拦截，结合服务器端数据目录完成对象实例的查找、校验与分派。预定义接口类由 `InterfaceClass` 枚举标准化，系统类实现了常见的 DLMS 标准对象。开发者可通过 `@CosemClass`、`@CosemAttribute`、`@CosemMethod` 快速扩展业务对象，并使用 `SelectiveAccessDescription` 与访问模式实现细粒度的权限控制。客户端侧通过 `AttributeAddress` 与 `DlmsLnConnection`/`DlmsSnConnection` 与服务器交互，支持批量访问与块传输，适应不同网络环境。

**更新总结** 本次更新完全实现了 Blue Book Ed.16 标准，新增了 65 个接口类支持，包括先进的通信技术（PLC、LPWAN、蜂窝网络等）和控制功能。通过严格的版本管理和测试验证，确保了向后兼容性和标准合规性。新增的 389+ 属性常量和 41 个方法常量为 DLMS 设备的互操作性提供了坚实的基础。