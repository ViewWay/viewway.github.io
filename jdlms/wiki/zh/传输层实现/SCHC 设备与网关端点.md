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

# SCHC 设备与网关端点

<cite>
**本文引用的文件**   
- [AbstractSchcEndpoint.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java)
- [SchcDeviceEndpoint.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java)
- [SchcGatewayEndpoint.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java)
- [SchcEndpoints.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java)
- [SchcLinkLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java)
- [ApduListener.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java)
- [SchcEndpointConfig.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java)
- [SchcFragmentationConfig.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java)
- [SchcEndpointStats.java](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java)
</cite>

## 目录
1. [引言](#引言)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能与可靠性特征](#性能与可靠性特征)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 引言
`org.openmuc.jdlms.transportlayer.schc` 包在现有 UDP/串口传输层之外，新增一类面向低功耗广域网（LPWAN）的 SCHC 传输端点。它封装了 DLMS/COSEM APDU 到 SCHC 虚拟包的压缩、SCHC 包的分片与重组、可靠性 ACK/ACK request/abort 控制、统计计数与冲突校验，并以 IEC 62056-8-12 和 RFC 8724 为协议依据。该实现属于生产级集成层：不自行创建线程，采用同步驱动模型，通过 `SchcLinkLayer` 对接具体 LPWAN 链路，并通过 `ApduListener` 将解出的 DLMS APDU 交给上层应用。

## 项目结构
该包围绕"端点抽象 + 两种角色实现 + 工厂入口 + 链路接口 + 配置/统计"组织：

```mermaid
graph TB
    SchcEndpoints["SchcEndpoints<br/>端点工厂"] --> SchcDeviceEndpoint["SchcDeviceEndpoint<br/>电表侧端点"]
    SchcEndpoints --> SchcGatewayEndpoint["SchcGatewayEndpoint<br/>网关侧端点"]
    SchcDeviceEndpoint --> AbstractSchcEndpoint["AbstractSchcEndpoint<br/>压缩/分片/统计/冲突校验"]
    SchcGatewayEndpoint --> AbstractSchcEndpoint
    AbstractSchcEndpoint --> SchcLinkLayer["SchcLinkLayer<br/>LPWAN L2 抽象"]
    AbstractSchcEndpoint --> ApduListener["ApduListener<br/>DLMS APDU 回调"]
    SchcDeviceEndpoint --> SchcEndpointConfig["SchcEndpointConfig<br/>IPv6/UDP 头参数"]
    SchcGatewayEndpoint --> SchcEndpointConfig
    SchcDeviceEndpoint --> SchcFragmentationConfig["SchcFragmentationConfig<br/>F/R 规则与阈值"]
    SchcGatewayEndpoint --> SchcFragmentationConfig
    AbstractSchcEndpoint --> SchcEndpointStats["SchcEndpointStats<br/>发送/接收/丢弃/中止统计"]
```

**图表来源**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [AbstractSchcEndpoint.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L200)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

**章节来源**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [AbstractSchcEndpoint.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L200)

## 核心组件
- `SchcEndpoints`：端点构造入口，提供 `deviceEndpoint(...)` 与 `gatewayEndpoint(...)` 多重重载，支持是否启用 F/R、是否传入自定义 IPv6/UDP 头与 `FieldComputer`。
- `AbstractSchcEndpoint`：共享实现，负责虚拟包构建、SCHC 压缩/解压、F/R 分片/重组、ACK/ACK request/abort 流程、重传计时器、统计计数与规则 id 冲突校验。
- `SchcDeviceEndpoint`：设备侧端点，本地发送方向为 UP；从网关收到的包按 DOWN 解压。
- `SchcGatewayEndpoint`：网关侧端点，本地发送方向为 DOWN；从设备收到的包按 UP 解压，是放置 `FieldComputer` 的典型位置。
- `SchcLinkLayer`：LPWAN L2 抽象，定义 `send(schcPacket)` 与 `setListener(listener)`。
- `ApduListener`：端点把成功解压并重组后的 DLMS APDU 回调给应用。
- `SchcEndpointConfig`：封装 IPv6/UDP 头参数，默认值复现 IEC 62056-8-12 Annex A.1 示例。
- `SchcFragmentationConfig`：封装 SCHC F/R 规则 profile、显式阈值与"总是分片"开关，并计算有效阈值。
- `SchcEndpointStats`：线程安全的单调递增计数器，覆盖 TX/RX 包、片段、ACK、ACK request、abort、无监听者丢弃、畸形帧丢弃与错误 DTag 丢弃。

**章节来源**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

## 架构总览
SCHC 端点位于 DLMS 应用层与 LPWAN L2 之间，承担端到端能力：

```mermaid
graph TB
    App["上层应用<br/>DLMS APDU 生产者/消费者"] -->|注册| ApduListener
    App -->|调用| SchcDeviceEndpoint
    App -->|调用| SchcGatewayEndpoint
    SchcDeviceEndpoint --> Virtual["虚拟包构建<br/>IPv6/UDP/CosemWrapper/APDU"]
    SchcGatewayEndpoint --> Virtual
    Virtual --> Compress["SCHC 压缩"]
    Virtual --> Decompress["SCHC 解压"]
    Compress --> Frag["F/R 分片"]
    Frag --> Link["SchcLinkLayer.send()"]
    Decompress --> Reassemb["F/R 重组"]
    Reassemb --> Deliver["ApduListener.onApdu()"]
    Link -->|"收到 SCHC 帧"| OnReceive["onReceive()"]
    OnReceive --> Dispatch{"F/R 规则帧？"}
    Dispatch -->|是| FRPath["ACK/ACK request/Abort/数据片段处理"]
    Dispatch -->|否| Delivery["解压后交付 APDU"]
```

**图表来源**
- [AbstractSchcEndpoint.java:200-594](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L200-L594)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

## 详细组件分析

### 端点类层次与职责
`SchcDeviceEndpoint` 与 `SchcGatewayEndpoint` 均继承 `AbstractSchcEndpoint`，差异集中在方向语义与公开 API 名称上：

```mermaid
classDiagram
    class AbstractSchcEndpoint {
        -context
        -config
        -link
        -frConfig
        -stats
        -compressor
        -decompressor
        -reassembler
        -session
        -driving
        +sendApdu(apdu, wrapperHeader)
        +driveFragmentation()
        +setApduListener(listener)
        +getStats()
        #sendDirection()
    }

    class SchcDeviceEndpoint {
        +onReceive(schcPacket)
        +onSchcPacket(schcPacket)
        +sendApdu(apdu, wrapperHeader)
        #sendDirection()
    }

    class SchcGatewayEndpoint {
        +onReceive(schcPacket)
        +onSchcPacket(schcPacket)
        +sendApdu(apdu, wrapperHeader)
        #sendDirection()
    }

    class SchcEndpoints {
        +deviceEndpoint(...)
        +gatewayEndpoint(...)
    }

    class SchcLinkLayer {
        <<interface>>
        +send(schcPacket)
        +setListener(listener)
    }

    class ApduListener {
        <<interface>>
        +onApdu(wrapperHeader, apdu)
    }

    class SchcEndpointConfig {
        +defaultConfig()
        +of(ipv6Header, srcPort, dstPort, udpLength, checksum)
        +getIpv6Header()
        +getUdpHeader()
    }

    class SchcFragmentationConfig {
        +of(profile)
        +of(profile, thresholdBytes, alwaysFragment)
        +effectiveThresholdBytes()
    }

    class SchcEndpointStats {
        +getTxPackets()
        +getRxPackets()
        +getTxFragments()
        +getRxFragments()
        +getTxAcks()
        +getRAcks()
        +getTxAckRequests()
        +getRAckRequests()
        +getTxAborts()
        +getRxAborts()
        +getDroppedNoListener()
        +getDroppedMalformed()
        +getDroppedWrongDTag()
    }

    SchcDeviceEndpoint --|> AbstractSchcEndpoint
    SchcGatewayEndpoint --|> AbstractSchcEndpoint
    SchcEndpoints --> SchcDeviceEndpoint
    SchcEndpoints --> SchcGatewayEndpoint
    AbstractSchcEndpoint --> SchcLinkLayer
    AbstractSchcEndpoint --> ApduListener
    SchcDeviceEndpoint --> SchcEndpointConfig
    SchcGatewayEndpoint --> SchcEndpointConfig
    SchcDeviceEndpoint --> SchcFragmentationConfig
    SchcGatewayEndpoint --> SchcFragmentationConfig
    AbstractSchcEndpoint --> SchcEndpointStats
```

**图表来源**
- [AbstractSchcEndpoint.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L200)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)
- [SchcEndpointConfig.java:1-135](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointConfig.java#L1-L135)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

**章节来源**
- [AbstractSchcEndpoint.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L200)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)

### 上行发送与下行接收序列
以设备端点为例，展示一次完整 DLMS APDU 的端到端路径：

```mermaid
sequenceDiagram
    participant App as "上层应用"
    participant Dev as "SchcDeviceEndpoint"
    participant Vb as "虚拟包构建"
    participant Comp as "SCHC 压缩"
    participant Fr as "F/R 分片"
    participant Link as "SchcLinkLayer"
    participant Gw as "SchcGatewayEndpoint"
    participant DeComp as "SCHC 解压"
    participant Reas as "F/R 重组"
    participant Listener as "ApduListener"

    App->>Dev: sendApdu(APDU, CosemWrapperHeader)
    Dev->>Vb: 构建 IPv6/UDP/CosemWrapper/APDU 虚拟包
    Vb-->>Dev: 解析头部字段
    Dev->>Comp: 使用 UP 方向压缩
    Comp-->>Dev: SCHC 包字节
    alt 未超过 F/R 阈值
        Dev->>Link: send(SCHC 包)
    else 超过阈值或总是分片
        Dev->>Fr: 生成初始片段队列
        loop 驱动片段发送
            Fr->>Link: send(片段)
            Link-->>Gw: onReceive(片段)
            Gw->>DeComp: 解压/重组
            DeComp-->>Gw: 重组结果
            Gw->>Listener: onApdu(wrapper, APDU)
        end
    end
```

**图表来源**
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [AbstractSchcEndpoint.java:200-594](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L200-L594)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

**章节来源**
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [AbstractSchcEndpoint.java:200-594](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L200-L594)

### 分片与重组流程
当启用 `SchcFragmentationConfig` 时，端点会按照 RFC 8724 第 8–11 节与 IEC 62056-8-12 的规则处理 F/R 帧：

```mermaid
flowchart TD
    Start(["收到帧"]) --> CheckFR{"是否携带 F/R 规则 id？"}
    CheckFR -->|否| NormalPath["走普通 SCHC 解压路径"]
    CheckFR -->|是| AbortFirst["检查是否为 Abort"]
    AbortFirst --> IsAbort{"是否 Abort？"}
    IsAbort -->|是| HandleAbort["更新统计并重置状态"]
    IsAbort -->|否| AckCheck{"是否匹配本地出站会话的 ACK 形状？"}
    AckCheck -->|是| HandleAck["解析 ACK 并驱动重传"]
    AckCheck -->|否| AckReqCheck{"是否 All-0 形状且本端无会话？"}
    AckReqCheck -->|是| HandleAckReq["作为对端 ACK request，回复窗口 ACK"]
    AckReqCheck -->|否| DataFrag["作为数据片段交给重组引擎"]
    DataFrag --> ReassembState{"重组状态"}
    ReassembState --> Complete["COMPLETE：交付解压包"]
    ReassembState --> InProgress["IN_PROGRESS：静默吸收"]
    ReassembState --> WindowLost["WINDOW_LOST_TILES：回复待处理 ACK"]
    ReassembState --> Duplicate["DUPLICATE_IGNORED：忽略重复片段"]
    ReassembState --> Aborted["ABORTED：发送 Receiver Abort 并丢弃"]
```

**图表来源**
- [AbstractSchcEndpoint.java:200-594](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L200-L594)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)

**章节来源**
- [AbstractSchcEndpoint.java:200-594](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L200-L594)
- [SchcFragmentationConfig.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcFragmentationConfig.java#L1-L155)

### 压缩/解压与虚拟包
端点在发送路径中先构建包含 IPv6、UDP、COSEM Wrapper 与 APDU 的虚拟包，再转换为 SCHC 头部字段并压缩；在接收路径中根据对端压缩方向进行解压，并对非压缩规则 id 的情况按固定 DLMS 字段宽度拆分 residue，最终统一重组出虚拟包并提取 Wrapper 与 APDU。

关键要点：
- 设备端点使用 UP 方向压缩，网关端点使用 DOWN 方向压缩。
- 网关端点是设置 `FieldComputer` 的自然位置，用于处理 DLMS SCHC profile 中的 `compute-length` / `compute-checksum` 等动作。
- 非压缩规则 id 的回退路径由固定字段宽度和长度常量支撑，确保与 DLMS 字段边界一致。

**章节来源**
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [AbstractSchcEndpoint.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L200)

### 统计与监控
`SchcEndpointStats` 提供每个端点的运行时观测指标，包括：
- 完整包收发数量。
- 片段收发数量及重传片段数。
- ACK、ACK request、abort 收发数量。
- 因无监听者而丢弃的包数量。
- 因无法解析或重组失败而丢弃的 F/R 帧数量。
- 因 DTag 不匹配而丢弃的数据片段数量。

这些计数器均为线程安全、单调递增，不会自动复位，适合运行期采样、告警与诊断。

**章节来源**
- [SchcEndpointStats.java:1-240](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L1-L240)

## 依赖关系分析
SCHC 端点对外只暴露有限的集成点，内部依赖集中在 SCHC 压缩/分片/重组子系统和网络头构建：

```mermaid
graph LR
    SchcEndpoints["SchcEndpoints"] --> SchcDeviceEndpoint
    SchcEndpoints --> SchcGatewayEndpoint
    SchcDeviceEndpoint --> AbstractSchcEndpoint
    SchcGatewayEndpoint --> AbstractSchcEndpoint
    AbstractSchcEndpoint --> SchcCompressor["SCHC 压缩器"]
    AbstractSchcEndpoint --> SchcDecompressor["SCHC 解压器"]
    AbstractSchcEndpoint --> SchcReassembler["F/R 重组器"]
    AbstractSchcEndpoint --> SchcFragmenter["F/R 分片器"]
    AbstractSchcEndpoint --> VirtualPacketBuilder["虚拟包构建器"]
    AbstractSchcEndpoint --> DlmsSchcRules["DLMS SCHC 规则"]
    AbstractSchcEndpoint --> SchcLinkLayer
    AbstractSchcEndpoint --> ApduListener
```

**图表来源**
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)
- [AbstractSchcEndpoint.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L200)
- [SchcDeviceEndpoint.java:1-148](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcDeviceEndpoint.java#L1-L148)
- [SchcGatewayEndpoint.java:1-155](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcGatewayEndpoint.java#L1-L155)
- [SchcLinkLayer.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcLinkLayer.java#L1-L73)
- [ApduListener.java:1-43](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/ApduListener.java#L1-L43)

耦合与内聚特点：
- 高内聚：压缩、解压、F/R、统计、冲突校验集中在 `AbstractSchcEndpoint`。
- 低耦合：通过 `SchcLinkLayer` 与 `ApduListener` 与外部解耦，便于替换 LPWAN 驱动与上层 APDU 处理。
- 风险点：同一规则 id 上的双向并发 F/R 传输存在线路上歧义，因此不支持；同时端点不支持多线程并发驱动。

**章节来源**
- [AbstractSchcEndpoint.java:1-200](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L1-L200)
- [SchcEndpoints.java:1-218](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpoints.java#L1-L218)

## 性能与可靠性特征
- 零线程设计：端点不启动后台线程，所有 F/R 驱动发生在同步调用链中。若 `retransmissionTimerMs == 0`，则 `sendApdu` 完成整个分片突发与可能的重传；否则需要宿主周期调用 `driveFragmentation()`。
- 同步链路可重入保护：`driving` 标志防止通过 `link.send` 回调引发的递归驱动。
- 可靠模式：支持 NO_ACK、ACK_ON_ERROR、ACK_ALWAYS 等可靠性策略；当 ACK 请求达到上限时发送 Sender Abort 并结束会话。
- 冲突校验：构造时校验 F/R 规则 id 不得与上下文中的压缩规则 id 或未压缩规则 id 冲突。
- 统计可见性：所有静默丢弃、畸形帧、abort 行为均记录到 `SchcEndpointStats` 并记录 WARNING 日志。
- **RFC 8724 S10 空闲超时**：接收端实现了惰性检测的空闲超时机制，对于半组装的入站状态，如果对端长时间沉默，端点会发送 Receiver Abort 并释放重组缓冲区，防止内存泄漏。已完成的重组包会保留 reassembler 以继续响应 All-1 成功 ACK 重传。
- **RFC 8724 S11 reassembler 保留**：重组完成后，reassembler 保持在位以处理同包的成功 ACK 重传，避免对端因 ACK 丢失而误判为接收端 abort。
- **RFC 8724 S7.1 DTag 过滤**：端点将自身 DTag 固定为 0，对携带其他 DTag 的数据片段直接丢弃并记录统计，确保不同数据包上下文的片段不会混淆。
- **busy-loop 防护**：构造函数拒绝 ACK 模式下 `retransmissionTimerMs <= 0` 且 `maxAckRequests <= 0` 的组合，防止异步链路无应答时导致 `sendApdu` 变成行速率的 ACK 请求洪水。

**Updated** 新增了 RFC 8724 S10、S11、S7.1 协议合规性增强以及 busy-loop 防护机制。

**章节来源**
- [AbstractSchcEndpoint.java:628-682](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L628-L682)
- [AbstractSchcEndpoint.java:555-561](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L555-L561)
- [AbstractSchcEndpoint.java:601-623](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L601-L623)

## 故障排查指南
常见异常与处置建议：

| 现象 | 可能原因 | 定位方法 | 建议操作 |
|---|---|---|---|
| `sendApdu` 抛出空指针异常 | 传入的 APDU 或 Wrapper 为空 | 检查调用方参数 | 确保 APDU 与 `CosemWrapperHeader` 非空 |
| `IllegalStateException`：已有分片会话 | 上一个 F/R 会话尚未结束就再次发送 | 查看 `SchcEndpointStats.getTxPackets()` 与 `getTxAcks()` | 等待当前会话结束，或在宿主侧串行化发送 |
| F/R 规则 id 冲突 | 配置与 `SchcContext` 的压缩规则或未压缩规则 id 冲突 | 检查 `SchcFragmentationConfig` 与上下文 | 调整 profile 的 ruleId，使其不与压缩规则冲突 |
| 大量 `droppedMalformed` | 收到无法解析的 F/R 帧 | 结合 `rxAborts`、`rxAcks`、`rxFragments` 观察 | 检查对端 profile、窗口位宽、DTag 与 tile 大小 |
| 大量 `droppedWrongDTag` | 对端使用了不同的 DTag 值 | 检查 `getDroppedWrongDTag()` 统计 | 确认两端 SCHC profile 的 DTag 配置一致 |
| 无 `ApduListener` 导致 `droppedNoListener` | 已解压并重组出 APDU，但未注册监听者 | 查看 `getDroppedNoListener()` | 在端点上注册 `ApduListener` |
| 长时间未完成的重传 | 对端 ACK 丢失或超时 | 比较 `txAcks` 与 `rxAcks`、`txAckRequests` 与 `rxAckRequests` | 检查链路质量、定时器配置与 `maxAckRequests` |
| 对端发送 Receiver Abort | 重组包 RCS 校验失败 | 观察 `txAborts` 与 `rxAborts` | 检查两端规则一致性、IP/UDP 头与校验字段 |
| `IllegalArgumentException`：busy-loop 防护触发 | ACK 模式下 timer=0 且 maxAckRequests=0 | 检查 `SchcFrProfile` 配置 | 设置正的重试定时器或限制最大 ACK 请求数 |
| 空闲超时导致的 Receiver Abort | 对端长时间沉默，半组装状态过期 | 观察 `txAborts` 与 `inactivity timer` 日志 | 调整 `inactivityTimerMs` 或检查对端连接状态 |

**Updated** 新增了 DTag 不匹配、busy-loop 防护触发和空闲超时的故障排查项。

**章节来源**
- [AbstractSchcEndpoint.java:628-682](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/AbstractSchcEndpoint.java#L628-L682)
- [SchcEndpointStats.java:237-243](file://src/main/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointStats.java#L237-L243)

## 结论
`transportlayer.schc` 包提供了面向 LPWAN 的生产级 SCHC 传输端点：以 `SchcDeviceEndpoint` 和 `SchcGatewayEndpoint` 分别表达设备与网关角色，以 `AbstractSchcEndpoint` 封装压缩、解压、分片、重组、可靠性、统计与冲突校验，以 `SchcEndpoints` 提供统一构造入口，并通过 `SchcLinkLayer` 与 `ApduListener` 与底层链路和上层应用解耦。

最新的协议合规性改进包括：RFC 8724 S10 空闲超时防止内存泄漏，S11 保持 reassembler 以正确处理成功 ACK 重传，S7.1 DTag 过滤确保数据包上下文隔离，以及构造函数级别的 busy-loop 防护。这些增强使端点在不可靠 LPWAN 环境中具备更好的鲁棒性和资源管理能力。

对于需要在 UDP/串口服务器之外承载 DLMS over SCHC 的系统，该包可作为新的传输端点类型，配合现有 DLMS/COSEM 客户端与服务端能力，完成低功耗广域网上可靠的端到端通信。

**Updated** 增强了协议合规性和鲁棒性描述，强调了最新的安全改进。

[本节为总结性内容，不直接分析特定文件]