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

# SCHC LPWAN 适配层与头部压缩

<cite>
**本文引用的文件**   
- [SchcCompressor.java](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java)
- [SchcDecompressor.java](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java)
- [SchcContext.java](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java)
- [SchcRule.java](file://src/main/java/org/openmuc/jdlms/schc/SchcRule.java)
- [SchcFieldDescriptor.java](file://src/main/java/org/openmuc/jdlms/schc/SchcFieldDescriptor.java)
- [SchcPacket.java](file://src/main/java/org/openmuc/jdlms/schc/SchcPacket.java)
- [Cda.java](file://src/main/java/org/openmuc/jdlms/schc/Cda.java)
- [DirectionIndicator.java](file://src/main/java/org/openmuc/jdlms/schc/DirectionIndicator.java)
- [Ipv6Header.java](file://src/main/java/org/openmuc/jdlms/schc/headers/Ipv6Header.java)
- [UdpHeader.java](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java)
- [CosemWrapperHeader.java](file://src/main/java/org/openmuc/jdlms/schc/headers/CosemWrapperHeader.java)
- [VirtualPacketBuilder.java](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java)
- [DlmsSchcRules.java](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java)
- [SchcLinkLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java)
- [SchcDeviceEndpoint.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java)
- [SchcGatewayEndpoint.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java)
- [SchcEndpoints.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java)
- [SchcEngineTest.java](file://src/test/java/org/openmuc/jdlms/schc/SchcEngineTest.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与复杂度](#性能与复杂度)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本仓库新增 `org.openmuc.jdlms.schc` 包，实现基于 RFC 8724 的静态上下文头部压缩（SCHC），并在此基础上提供 IEC 62056-8-12 DLMS/COSEM over SCHC 的传输层适配能力。其目标是在低功耗广域网（LPWAN）链路中，将 IPv6、UDP 和 COSEM Wrapper 头中的重复或可预测字段通过规则匹配后从无线帧中省略，仅发送必要残差；接收端依据共享上下文重建完整头部，从而显著降低 DLMS/COSEM APDU 在 LPWAN 上的空中开销。

该能力属于传输层的新增协议适配能力：底层仍复用 jDLMS 的 HDLC、TCP/UDP 等承载，但在设备与网关之间增加一层 SCHC 适配，把应用层 APDU 封装进 IPv6/UDP/COSEM Wrapper 虚拟报文，再交给 LPWAN L2 进行物理传输。

## 项目结构
SCHC 相关代码主要分布在三个层次：

| 层次 | 包路径 | 职责 |
|---|---|---|
| SCHC 引擎层 | `org.openmuc.jdlms.schc` | 实现 RFC 8724 的规则、匹配、残差编解码、上下文、分组格式及位级读写。 |
| 头部与 DLMS 配置层 | `org.openmuc.jdlms.schc.headers` | 定义 IPv6、UDP、COSEM Wrapper 头编解码，以及 IEC 62056-8-12 Annex A.1 示例规则和虚拟报文构建器。 |
| 传输层适配层 | `org.openmuc.jdlms.transportlayer.schc` | 提供设备端与网关端 SCHC 端点、L2 抽象、分片与重组集成入口。 |

```mermaid
graph TB
    subgraph "SCHC 引擎层"
        SC["SchcContext<br/>SchcRule<br/>SchcFieldDescriptor"]
        CMP["SchcCompressor"]
        DMP["SchcDecompressor"]
        PKT["SchcPacket"]
        CDA["Cda"]
        DIR["DirectionIndicator"]
    end

    subgraph "头部与 DLMS 配置层"
        IPV6["Ipv6Header"]
        UDP["UdpHeader"]
        WRAP["CosemWrapperHeader"]
        VPB["VirtualPacketBuilder"]
        RULES["DlmsSchcRules"]
    end

    subgraph "传输层适配层"
        LINK["SchcLinkLayer"]
        DEV["SchcDeviceEndpoint"]
        GW["SchcGatewayEndpoint"]
        ENTRY["SchcEndpoints"]
    end

    RULES --> SC
    RULES --> VPB
    RULES --> CMP
    RULES --> DMP

    IPV6 --> VPB
    UDP --> VPB
    WRAP --> VPB

    CMP --> PKT
    DMP --> PKT

    ENTRY --> DEV
    ENTRY --> GW
    DEV --> LINK
    GW --> LINK
```

**图示来源**
- [SchcContext.java:1-161](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java#L1-L161)
- [SchcRule.java:1-77](file://src/main/java/org/openmuc/jdlms/schc/SchcRule.java#L1-L77)
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [Ipv6Header.java:1-274](file://src/main/java/org/openmuc/jdlms/schc/headers/Ipv6Header.java#L1-L274)
- [UdpHeader.java:1-358](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java#L1-L358)
- [CosemWrapperHeader.java:1-199](file://src/main/java/org/openmuc/jdlms/schc/headers/CosemWrapperHeader.java#L1-L199)
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)

**章节来源**
- [SchcContext.java:1-161](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java#L1-L161)
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)

## 核心组件
SCHC 引擎层围绕“上下文—规则—匹配—残差”这一核心模型展开：

- **SchcContext**：不可变上下文，保存按顺序排列的规则列表和一个保留给未压缩报文的规则标识。规则顺序决定压缩时首个匹配规则的选取。
- **SchcRule**：不可变规则，包含规则 ID 和有序的字段描述符列表。字段顺序决定匹配、残差编码与重建顺序。
- **SchcFieldDescriptor**：规则中的一行，绑定字段标识、长度、位置、方向、目标值、匹配操作符和压缩动作。
- **SchcCompressor**：根据方向过滤规则字段，检查字段集合是否相等，计算匹配操作符，并按规则生成残差。
- **SchcDecompressor**：读取 RuleID，查找规则，解析残差，重建字段；对 `compute-*` 动作委托外部 `FieldComputer`。
- **SchcPacket**：RFC 8724 的 L2 载荷格式：一个 RuleID 字节、右补齐到字节的残差、随后是原始负载。
- **Cda**：压缩/解压动作枚举，包括 `NOT_SENT`、`VALUE_SENT`、`MAPPING_SENT`、`LSB` 和 `COMPUTE_*`。
- **DirectionIndicator**：字段方向，`UP`、`DOWN`、`BI`。

这些类型共同实现了 RFC 8724 第 5.2、7.1、7.2、7.3、7.4 节规定的规则选择、字段描述、匹配操作和残差格式。

**章节来源**
- [SchcContext.java:1-161](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java#L1-L161)
- [SchcRule.java:1-77](file://src/main/java/org/openmuc/jdlms/schc/SchcRule.java#L1-L77)
- [SchcFieldDescriptor.java:1-248](file://src/main/java/org/openmuc/jdlms/schc/SchcFieldDescriptor.java#L1-L248)
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [SchcPacket.java:1-129](file://src/main/java/org/openmuc/jdlms/schc/SchcPacket.java#L1-L129)
- [Cda.java:1-95](file://src/main/java/org/openmuc/jdlms/schc/Cda.java#L1-L95)
- [DirectionIndicator.java:1-50](file://src/main/java/org/openmuc/jdlms/schc/DirectionIndicator.java#L1-L50)

## 架构总览
SCHC 在 jDLMS 中的整体数据流如下：

```mermaid
sequenceDiagram
    participant App as "DLMS 应用层"
    participant DevEp as "设备端 SchcDeviceEndpoint"
    let gw in "网关端 SchcGatewayEndpoint"
    participant Fr as "SCHC 分片重组层"
    participant Link as "SchcLinkLayer"
    participant Net as "LPWAN 网络"
    participant GwEp as "网关端 SchcGatewayEndpoint"
    participant UpApp as "上层 DLMS 服务"

    App->>DevEp: "发送 DLMS APDU"
    DevEp->>DevEp: "构造 IPv6/UDP/COSEM Wrapper 虚拟报文"
    DevEp->>DevEp: "SCHC 压缩 UP 方向"
    DevEp->>Fr: "可选分片"
    Fr-->>Link: "SCHC 数据包"
    Link->>Net: "LPWAN 传输"
    Net->>Link: "收到 SCHC 数据包"
    Link->>GwEp: "onReceive"
    GwEp->>Fr: "可选重组"
    Fr-->>GwEp: "完整 SCHC 数据包"
    GwEp->>GwEp: "SCHC 解压 DOWN 方向"
    GwEp->>UpApp: "上报 APDU"
```

该流程说明：

1. 设备端使用 `SchcDeviceEndpoint` 将 DLMS APDU 封装为 IEC 62056-8-12 定义的 IPv6/UDP/COSEM Wrapper 虚拟报文。
2. 引擎层根据共享 `SchcContext` 中的规则进行头部压缩，输出带 RuleID 的 SCHC 数据包。
3. 若启用 M9 分片重组，超过阈值的 SCHC 数据包会被拆分为 SCHC Fragment；反向路径上由对端重组。
4. 网关端接收 SCHC 数据包后，按 DOWN 方向解压，还原 IPv6/UDP/COSEM Wrapper 头部和 APDU，再交给上层 DLMS 处理。
5. 对于 DLMS/COSEM profile 中的 `compute-length` 与 `compute-checksum`，网关端需要注入 `FieldComputer`，以便重建设备侧报文时重新计算 UDP 长度和校验和。

**图示来源**
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)

## 详细组件分析

### SCHC 压缩与解压流程
压缩流程遵循 RFC 8724 第 5.2 节规则选择逻辑：

```mermaid
flowchart TD
    Start(["压缩入口"]) --> Filter["按方向过滤规则字段"]
    Filter --> CheckSet{"规则字段集合<br/>与报文字段集合相等？"}
    CheckSet -->|否| NextRule["尝试下一条规则"]
    NextRule --> More{"还有规则？"}
    More -->|是| Filter
    More -->|否| Fallback["返回未压缩规则 ID<br/>并将完整头部放入残差"]
    CheckSet -->|是| Match["计算各字段匹配操作符"]
    Match --> MatchOk{"所有匹配成功？"}
    MatchOk -->|否| NextRule
    MatchOk -->|是| Residue["按规则字段顺序生成残差"]
    Residue --> Pack["构造 SchcPacket"]
    Pack --> End(["输出 L2 载荷"])
    Fallback --> End
```

**图示来源**
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)

解压流程则按 RuleID 查规则，并分两遍扫描残差：第一遍确定残差比特长度与负载起始位置，第二遍重建字段：

```mermaid
flowchart TD
    Start(["解压入口"]) --> ReadRuleId["读取第一个字节作为 RuleID"]
    ReadRuleId --> IsUncompressed{"是否为未压缩规则 ID？"}
    IsUncompressed -->|是| ReturnEmpty["返回空重建字段<br/>剩余字节作为负载"]
    IsUncompressed -->|否| Lookup["从上下文中查找规则"]
    Lookup --> Found{"找到规则？"}
    Found -->|否| Error["抛出未知规则 ID 异常"]
    Found -->|是| Pass1["第一遍：计算残差比特长度与负载起点"]
    Pass1 --> Pass2["第二遍：重建字段"]
    Pass2 --> Compute{"是否存在 compute-* 字段？"}
    Compute -->|是| FieldComp["调用 FieldComputer 计算字段"]
    Compute -->|否| Done["构造 DecompressedPacket"]
    FieldComp --> Done
```

**图示来源**
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)

#### 压缩器关键行为
- 输入方向不能为 `BI`；方向用于过滤规则字段。
- 规则字段集合必须与报文字段集合完全一致；否则跳过该规则。
- 支持 `IGNORE`、`EQUAL`、`MSB(x)`、`MATCH_MAPPING` 四种匹配操作符。
- 残差支持 `NOT_SENT`、`VALUE_SENT`、`MAPPING_SENT`、`LSB`、`COMPUTE_*` 五种动作。
- 可变长度字段短前缀最多 14 字节；长前缀扩展支持至 254 字节。
- 映射索引使用最小位数编码，单元素 TV 列表宽度为 0。

**章节来源**
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)

#### 解压器关键行为
- RuleID 为未压缩 ID 时直接返回空重建字段与原始载荷。
- 对 `NOT_SENT` 使用规则目标值恢复。
- 对 `VALUE_SENT` 区分固定长度与可变长度前缀。
- 对 `MAPPING_SENT` 按 TV 列表最小宽度解码索引。
- 对 `LSB` 用 TV 的高 x 位拼接低位残差。
- 对 `COMPUTE_*` 必须注入 `FieldComputer`，否则抛异常。
- 残差截断会抛出明确的解压异常，包含规则 ID、字段和剩余比特信息。

**章节来源**
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)

### SCHC 数据模型类图
```mermaid
classDiagram
    class SchcContext {
        +rules : List~SchcRule~
        +uncompressedRuleId : int
        +getRuleById(ruleId) SchcRule
        +newBuilder() Builder
    }

    class SchcRule {
        +ruleId : int
        +fields : List~SchcFieldDescriptor~
    }

    class SchcFieldDescriptor {
        +fid : FieldIdentifier
        +fieldLengthBits : int
        +fieldPosition : int
        +di : DirectionIndicator
        +targetValues : List~byte[]~
        +mo : MatchingOperator
        +moParameterBits : int
        +cda : Cda
    }

    class SchcCompressor {
        +compress(direction, headerFields, payload) SchcPacket
    }

    class SchcDecompressor {
        +decompress(direction, l2Payload) DecompressedPacket
    }

    class SchcPacket {
        +ruleId : int
        +residueBitsPadded : byte[]
        +payload : byte[]
        +toBytes() byte[]
        +fromBytes(l2Payload) SchcPacket
    }

    class Cda {
        <<enumeration>>
        NOT_SENT
        VALUE_SENT
        MAPPING_SENT
        LSB
        COMPUTE_IPV6_PLEN
        COMPUTE_UDP_LENGTH
        COMPUTE_UDP_CHECKSUM
    }

    class DirectionIndicator {
        <<enumeration>>
        UP
        DOWN
        BI
    }

    SchcContext --> SchcRule : "包含"
    SchcRule --> SchcFieldDescriptor : "包含"
    SchcCompressor --> SchcContext : "使用"
    SchcCompressor --> SchcPacket : "创建"
    SchcDecompressor --> SchcContext : "使用"
    SchcDecompressor --> SchcPacket : "消费"
    SchcFieldDescriptor --> Cda : "引用"
    SchcFieldDescriptor --> DirectionIndicator : "引用"
```

**图示来源**
- [SchcContext.java:1-161](file://src/main/java/org/openmuc/jdlms/schc/SchcContext.java#L1-L161)
- [SchcRule.java:1-77](file://src/main/java/org/openmuc/jdlms/schc/SchcRule.java#L1-L77)
- [SchcFieldDescriptor.java:1-248](file://src/main/java/org/openmuc/jdlms/schc/SchcFieldDescriptor.java#L1-L248)
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [SchcPacket.java:1-129](file://src/main/java/org/openmuc/jdlms/schc/SchcPacket.java#L1-L129)
- [Cda.java:1-95](file://src/main/java/org/openmuc/jdlms/schc/Cda.java#L1-L95)
- [DirectionIndicator.java:1-50](file://src/main/java/org/openmuc/jdlms/schc/DirectionIndicator.java#L1-L50)

### IPv6 / UDP / COSEM Wrapper 头部编解码
这三个头部构成 IEC 62056-8-12 Annex A.1 的 DLMS/COSEM SCHC 虚拟报文：

| 头部 | 长度 | 关键字段 | 作用 |
|---|---:|---|---|
| IPv6 基础头 | 40 字节 | 版本、流量类别、流标签、负载长度、下一头、跳数、源地址、目的地址 | 外层网络寻址。 |
| UDP 头 | 8 字节 | 源端口、目的端口、长度、校验和 | 承载 COSEM Wrapper 头与 APDU。 |
| COSEM Wrapper 头 | 8 字节 | 版本、客户端 SAP、服务器 SAP、长度 | 表示 DLMS/COSEM 会话语义，长度通常为 APDU 字节数。 |

`VirtualPacketBuilder` 负责将三者与 APDU 组装成 `56 + APDU.length` 字节的完整 IP 报文，并从完整报文解析出三个头与 APDU。它严格校验 IPv6 版本为 6、下一头为 UDP、Wrapper 长度等于实际 APDU 长度；但对 UDP 长度不做强校验，以兼容 IEC 62056-8-12 示例报文中的已知样本差异。

`UdpHeader` 提供 RFC 2460 伪头部校验和计算；`Ipv6Header` 提供 40 字节基础头编解码；`CosemWrapperHeader` 仅兼容版本 1，与 jDLMS 现有 session layer wrapper 编码保持一致。

**章节来源**
- [Ipv6Header.java:1-274](file://src/main/java/org/openmuc/jdlms/schc/headers/Ipv6Header.java#L1-L274)
- [UdpHeader.java:1-358](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java#L1-L358)
- [CosemWrapperHeader.java:1-199](file://src/main/java/org/openmuc/jdlms/schc/headers/CosemWrapperHeader.java#L1-L199)
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)

### IEC 62056-8-12 示例验证规则
`DlmsSchcRules` 实现了 IEC 62056-8-12 Annex A.1 示例规则：

- 规则 ID `0x02`：IPv6、UDP、COSEM Wrapper 全部 16 个字段均为静态，使用 `EQUAL` 匹配和 `NOT_SENT` 压缩动作。
- 未压缩规则 ID `0x00`：保留给无法匹配规则的报文。
- DLMS UDP 端口为 `0x0FDB`。
- `toSchcHeaderFields` 将解析后的三层头转换为 SCHC 引擎所需的有序字段集合。
- `dlmsSampleContext` 构建包含示例规则与未压缩规则 ID 的上下文。

该示例的关键点是：当所有头部字段都静态且被 `NOT_SENT` 压缩时，SCHC 残差为空，无线帧只包含 RuleID 和原始 DLMS APDU。这能直观展示 SCHC 在典型 DLMS/COSEM over LPWAN 场景下的极致压缩效果。

**章节来源**
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)

### 传输层 SCHC 端点
传输层新增两个端点角色：

| 端点 | 方向语义 | 主要职责 |
|---|---|---|
| `SchcDeviceEndpoint` | 上行 `UP` | 设备侧压缩 DLMS APDU，解压网关下发的 DOWN 报文，支持可选分片重组。 |
| `SchcGatewayEndpoint` | 下行 `DOWN` | 网关侧压缩 DLMS APDU，解压设备侧 UP 报文，通常是 `FieldComputer` 注入点。 |

两者继承同一个抽象端点，并通过 `SchcEndpoints` 工厂创建。`SchcLinkLayer` 是 LPWAN L2 的抽象接口，负责把 SCHC 字节数组发送到物理链路，并把收到的 SCHC 字节数组回调给端点。

```mermaid
classDiagram
    class SchcEndpoints {
        +deviceEndpoint(context, link) SchcDeviceEndpoint
        +gatewayEndpoint(context, link, fieldComputer) SchcGatewayEndpoint
    }

    class SchcLinkLayer {
        <<interface>>
        +send(schcPacket) void
        +setListener(listener) void
    }

    class AbstractSchcEndpoint {
        <<abstract>>
        +onReceive(schcPacket) void
        +sendApdu(apdu, wrapperHeader) void
        #sendDirection() DirectionIndicator
    }

    class SchcDeviceEndpoint {
        +onReceive(schcPacket) void
        +sendApdu(apdu, wrapperHeader) void
        -sendDirection() DirectionIndicator
    }

    class SchcGatewayEndpoint {
        +onReceive(schcPacket) void
        +sendApdu(apdu, wrapperHeader) void
        -sendDirection() DirectionIndicator
    }

    SchcEndpoints --> SchcDeviceEndpoint : "创建"
    SchcEndpoints --> SchcGatewayEndpoint : "创建"
    SchcDeviceEndpoint <|-- AbstractSchcEndpoint
    SchcGatewayEndpoint <|-- AbstractSchcEndpoint
    SchcDeviceEndpoint ..> SchcLinkLayer : "注册监听"
    SchcGatewayEndpoint ..> SchcLinkLayer : "注册监听"
```

**图示来源**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)

**章节来源**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)

## 依赖关系分析
SCHC 模块的内部依赖具有清晰的单向性：

- `headers` 包不依赖 SCHC 引擎业务逻辑，只定义头部数据和虚拟报文构建。
- `DlmsSchcRules` 同时依赖 `schc` 引擎类型和 `headers` 类型，是连接 DLMS profile 与 SCHC 引擎的桥梁。
- 传输层 `transportlayer.schc` 依赖 `schc` 引擎的类型，但不直接依赖具体头部实现细节；它更关注 RuleID、方向、APDU 和 L2 传输。
- 测试位于 `src/test/java/org/openmuc/jdlms/schc`，覆盖压缩、解压、规则选择、非字节对齐残差、无匹配回退等场景。

```mermaid
graph LR
    Headers["headers 包"] --> Engine["schc 引擎包"]
    DlmsRules["DlmsSchcRules"] --> Engine
    DlmsRules --> Headers
    Transport["transportlayer.schc 包"] --> Engine
    Tests["schc 测试"] --> Engine
    Tests --> DlmsRules
```

**图示来源**
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)
- [SchcEngineTest.java:1-566](file://src/test/java/org/openmuc/jdlms/schc/SchcEngineTest.java#L1-L566)

**章节来源**
- [DlmsSchcRules.java:1-283](file://src/main/java/org/openmuc/jdlms/schc/headers/DlmsSchcRules.java#L1-L283)
- [SchcEngineTest.java:1-566](file://src/test/java/org/openmuc/jdlms/schc/SchcEngineTest.java#L1-L566)

## 性能与复杂度
SCHC 压缩与解压的核心成本主要来自规则遍历和残差位操作：

| 操作 | 时间复杂度 | 空间复杂度 | 说明 |
|---|---:|---:|---|
| 压缩规则选择 | O(R × F) | O(F) | R 为规则数，F 为当前规则字段数；每次比较字段集合与匹配操作符。 |
| 残差构建 | O(F) | O(B) | B 为残差字节数；按规则字段顺序写入固定长度、可变长度、映射索引或 LSB。 |
| 解压规则查找 | O(R) | O(1) | 按 RuleID 线性查找规则。 |
| 残差解析 | O(F) | O(B) | 两次扫描：第一次计算残差长度，第二次重建字段。 |
| 虚拟报文构建 | O(H + P) | O(H + P) | H 为固定头长度 56 字节，P 为 APDU 长度。 |

由于 SCHC 是静态上下文压缩，规则数量通常较小，且多数字段采用 `NOT_SENT`，因此压缩和解压开销远低于逐字段序列化。真正的带宽节省体现在 LPWAN 链路上：大量头部字节不再占用射频资源。

需要注意的可变长度字段限制：当前实现最大支持 254 字节的可变长度值；超出范围会抛出压缩异常。这是实现边界，而非 RFC 8724 的全部扩展。

[本节为一般性能讨论，不直接分析具体源码片段]

## 故障排查指南
常见错误及其定位方式：

| 现象 | 可能原因 | 排查建议 |
|---|---|---|
| 压缩抛出空指针或非法参数异常 | 传入方向为 `BI`、上下文为空、RuleID 越界、字段长度为负、字段位置小于 1。 | 检查 `compress` 调用方向、上下文初始化、`SchcPacket` 构造参数。 |
| 压缩后残差为空但期望有数据 | 规则字段使用了 `NOT_SENT`，或者所有匹配字段都被省略。 | 检查规则中每个字段的 `cda` 与 `mo`。 |
| 解压抛出未知规则 ID | 设备与网关上下文不一致，RuleID 不存在。 | 确认两端使用相同 `SchcContext`。 |
| 解压抛出残差截断异常 | 链路丢帧、分片丢失、或 L2 载荷不完整。 | 检查 LPWAN 链路可靠性、分片序列号和超时。 |
| `compute-*` 字段解压失败 | 未注入 `FieldComputer`。 | 在网关端或设备端构造解压器时注入 `FieldComputer`。 |
| 示例规则无法复现标准样本校验和 | IEC 62056-8-12 示例中 UDP 长度和校验和存在已知样本差异。 | 不要假设样本校验和可通过 RFC 2460 公式复现；规则中使用 `NOT_SENT` 时原样透传。 |
| 虚拟报文解析失败 | IPv6 版本不是 6、下一头不是 UDP、Wrapper 长度不等于 APDU 长度。 | 检查 `VirtualPacketBuilder.fromBytes` 输入报文完整性。 |

**章节来源**
- [SchcCompressor.java:1-359](file://src/main/java/org/openmuc/jdlms/schc/SchcCompressor.java#L1-L359)
- [SchcDecompressor.java:1-298](file://src/main/java/org/openmuc/jdlms/schc/SchcDecompressor.java#L1-L298)
- [SchcPacket.java:1-129](file://src/main/java/org/openmuc/jdlms/schc/SchcPacket.java#L1-L129)
- [VirtualPacketBuilder.java:1-171](file://src/main/java/org/openmuc/jdlms/schc/headers/VirtualPacketBuilder.java#L1-L171)
- [UdpHeader.java:1-358](file://src/main/java/org/openmuc/jdlms/schc/headers/UdpHeader.java#L1-L358)

## 结论
`org.openmuc.jdlms.schc` 包在 jDLMS 中补齐了面向 LPWAN 的 SCHC 静态上下文头部压缩能力。它以 RFC 8724 为核心，提供不可变的上下文与规则模型、精确的方向过滤、多种匹配操作符与压缩动作，并通过 IPv6/UDP/COSEM Wrapper 头部编解码对接 IEC 62056-8-12 的 DLMS/COSEM 传输映射。

工程上，该实现适合以下场景：

- 设备侧与网关侧已共享稳定头部参数的 DLMS/COSEM 通信。
- 希望在不改变上层 DLMS API 的前提下，通过规则把重复头部从 LPWAN 帧中省略。
- 需要结合后续分片重组能力，支持大于 LPWAN 单帧长度的 SCHC 数据包。
- 网关侧能够计算 UDP 长度与校验和，以支持 DLMS profile 中的 `compute-*` 字段。

未来扩展方向包括：更多动态头部字段、扩展可变长度前缀、针对特定 LPWAN 技术的优化分片策略，以及与 DLMS UA 1000-1-2 中 SCHC-LPWAN 设置类的端到端集成。

[本节为总结性内容，不直接分析具体源码片段]