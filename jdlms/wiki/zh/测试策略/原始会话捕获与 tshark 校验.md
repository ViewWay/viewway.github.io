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

# 原始会话捕获与 tshark 校验

<cite>
**本文引用的文件**   
- [SessionCaptureDumpTest.java](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java)
- [verify-with-tshark.sh](file://run-scripts/verify-with-tshark.sh)
- [GuruxInteropTest.java](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java)
- [TEST_VERIFICATION.md](file://TEST_VERIFICATION.md)
- [PROTOCOL_COMPLIANCE.md](file://docs/PROTOCOL_COMPLIANCE.md)
- [APduBlockingQueueTest.java](file://src/test/java/org/openmuc/jdlms/APduBlockingQueueTest.java)
- [HlsShortReplyRobustnessTest.java](file://src/test/java/org/openmuc/jdlms/HlsShortReplyRobustnessTest.java)
- [APduLengthBoundTest.java](file://src/test/java/org/openmuc/jdlms/internal/APduLengthBoundTest.java)
- [APduRobustnessTest.java](file://src/test/java/org/openmuc/jdlms/internal/APduRobustnessTest.java)
- [GcmModuleRobustnessTest.java](file://src/test/java/org/openmuc/jdlms/internal/security/GcmModuleRobustnessTest.java)
- [HdlcConnectionReaderRobustnessTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnectionReaderRobustnessTest.java)
- [HdlcFrameTruncationTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTruncationTest.java)
- [HdlcParametersDecodeRobustnessTest.java](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParametersDecodeRobustnessTest.java)
- [TcpLayerCloseTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/client/TcpLayerCloseTest.java)
- [UdpLayerReadContractTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerReadContractTest.java)
- [SchcEndpointParamGuardTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointParamGuardTest.java)
- [SchcProtocolResilienceTest.java](file://src/test/java/org/openmuc/jdlms/transportlayer/schc/SchcProtocolResilienceTest.java)
</cite>

## 更新摘要
**变更内容**   
- 新增 M12 稳健性回归用例清单，覆盖 APDU、AES-GCM、HDLC、UDP/TCP 传输层及 SCHC 协议边界；
- 在“测试策略总览”中补充端到端捕获、外部 tshark 校验与轻量级回归用例三类用例的职责划分；
- 新增“M12 稳健性回归用例矩阵”小节，按组件维度列出新增测试及其防御目标；
- 扩展“故障排查指南”，加入连接读者线程存活、空输入异常语义、SCHC 忙循环等排错条目。

## 目录
1. [引言](#引言)
2. [项目结构中的定位](#项目结构中的定位)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [测试策略总览](#测试策略总览)
7. [依赖关系分析](#依赖关系分析)
8. [性能与可维护性考虑](#性能与可维护性考虑)
9. [故障排查指南](#故障排查指南)
10. [结论](#结论)

## 引言
本方案为 jDLMS 的 M6 级协议一致性验证新增了一条“原始 HDLC 帧捕获 + Wireshark tshark 解析器交叉校验”路径。它不再只依赖 JVM 内部断言，而是把明文客户端到服务器的 HDLC 帧导出为标准文本格式，再用 tshark 对同一份报文进行协议解码，从而让外部协议栈和 Wireshark 的 DLMS/COSEM 解析器共同成为“可信参考”。

同时，仓库已新增一批 M12 稳健性回归测试，覆盖空输入、密文长度上界、短 AARE、HDLC 帧截断、UDP/TCP 流契约、SCHC 参数校验等场景。这些用例与原始会话捕获互补：前者防止实现因恶意或截断输入而崩溃，后者用独立工具链证明真实链路报文仍能被标准解析器识别。

该方案覆盖现有测试策略文档中未充分展开的两个环节：
- 在集成测试阶段以 `RawMessageListener` 捕获真实传输层原始帧；
- 将原始帧转换为 text2pcap 输入，由外部工具构造 pcap 并由 tshark 完成端到端协议解码断言。

## 项目结构中的定位
本次新增内容横跨两个位置：
- Java 集成测试用例位于 `src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java`；
- 外部 tshark 校验脚本位于 `run-scripts/verify-with-tshark.sh`。

它与同目录下已有的互操作测试、协议合规矩阵以及变更说明形成互补：既有第三方栈（如 Gurux）互操作证据，也有独立于 JVM 的外部解析器证据。

```mermaid
graph TB
    A["集成测试运行<br/>./gradlew itest"] --> B["SessionCaptureDumpTest<br/>启动内嵌服务器并建立连接"]
    B --> C["RawMessageListener<br/>捕获原始 HDLC 帧"]
    C --> D["text2pcap 文本输出<br/>build/tshark-session/c2s.txt / s2c.txt"]
    D --> E["verify-with-tshark.sh<br/>构造 pcap 并调用 tshark"]
    E --> F["Wireshark DLMS/COSEM 解析器<br/>AARQ/AARE / Get-Request-Normal / Get-Response-Normal"]
```

**图表来源**
- [SessionCaptureDumpTest.java:60-131](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L60-L131)
- [verify-with-tshark.sh:27-94](file://run-scripts/verify-with-tshark.sh#L27-L94)

**章节来源**
- [SessionCaptureDumpTest.java:1-159](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L1-L159)
- [verify-with-tshark.sh:1-94](file://run-scripts/verify-with-tshark.sh#L1-L94)

## 核心组件
| 组件 | 职责 | 关键行为 |
|---|---|---|
| `SessionCaptureDumpTest` | 集成测试入口 | 启动本地 `DlmsServer`，创建 `TcpConnectionBuilder`，使用 `RawMessageListener` 捕获客户端与服务器的原始帧，断言 ACSE 关联和 xDLMS GET 交换，并将帧写入 `build/tshark-session`。 |
| `capture` | 原始帧分发 | 根据 `RawMessageData.MessageSource` 区分客户端方向和服务端方向，分别保存为字节数组列表。 |
| `text2pcapInput` | 帧转文本格式 | 去除首尾 HDLC Flag，按每行 16 字节输出 hex 地址偏移与字节，帧之间用空行分隔，符合 text2pcap 输入规范。 |
| `verify-with-tshark.sh` | 外部协议校验脚本 | 查找 tshark/text2pcap/mergecap，缺失时自动执行 `./gradlew itest` 生成捕获，构造双方向 pcap，合并后通过 `-V` 输出断言协议关键字。 |

**章节来源**
- [SessionCaptureDumpTest.java:40-159](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L40-L159)
- [verify-with-tshark.sh:1-94](file://run-scripts/verify-with-tshark.sh#L1-L94)

## 架构总览
从端到端视角看，整个流程分为三个阶段：**捕获 → 导出 → 外部校验**。

```mermaid
sequenceDiagram
    participant Test as "SessionCaptureDumpTest"
    participant Server as "DlmsServer"
    participant Client as "TcpConnectionBuilder/DlmsConnection"
    participant Listener as "RawMessageListener"
    participant Files as "文件系统"
    participant Script as "verify-with-tshark.sh"
    participant Tshark as "tshark"

    Test->>Server: 构建并注册逻辑设备
    Test->>Client: 构建 TCP 连接并设置 RawMessageListener
    Client->>Server: 发起 ACSE 关联
    Server-->>Client: 返回关联响应
    Client->>Server: 发送 xDLMS GET 请求
    Server-->>Client: 返回 GET 响应
    Listener-->>Files: 写出 c2s.txt / s2c.txt
    Script->>Files: 读取文本捕获
    Script->>Tshark: 构造 pcap 并执行 -V 解码
    Tshark-->>Script: 返回协议解码日志
    Script-->>Test: 输出 PASS/FAIL
```

**图表来源**
- [SessionCaptureDumpTest.java:60-131](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L60-L131)
- [verify-with-tshark.sh:48-94](file://run-scripts/verify-with-tshark.sh#L48-L94)

## 详细组件分析

### SessionCaptureDumpTest：原始帧捕获与导出
该测试类是整套方案的 Java 侧入口。它并不直接解析 DLMS PDU，而是把“原始帧是什么”交给外部工具判断，从而避免 JVM 实现成为唯一校验源。

#### 主要职责
- 初始化逻辑设备和内嵌 TCP 服务器；
- 配置客户端连接，并通过 `setRawMessageListener` 注入捕获回调；
- 发起一次属性读取，确保至少产生 ACSE 关联和一次 GET 请求/响应；
- 对已捕获帧做轻量级 sanity 检查，包括方向数量、ACSE tag、xDLMS tag；
- 将帧转为 text2pcap 文本并落盘。

#### 关键常量与状态
| 名称 | 含义 |
|---|---|
| `APDU_OFFSET` | 假设 I 帧中 APDU 起始于第 8 字节，即跳过 HDLC flag、HDLC 头、目的地址、源地址、控制字段及 HCS。 |
| `OUTPUT_DIR` | 输出目录 `build/tshark-session`。 |
| `clientFrames` / `serverFrames` | 按方向保存的原始帧列表。 |

#### 数据流与处理逻辑
```mermaid
flowchart TD
    Start(["测试开始"]) --> Setup["创建逻辑设备<br/>注册测试对象<br/>构建 DlmsServer"]
    Setup --> BuildClient["构建 TcpConnectionBuilder<br/>设置逻辑设备 ID、客户端 ID<br/>注册 RawMessageListener"]
    BuildClient --> Connect["建立 DlmsConnection"]
    Connect --> CallGet["调用 get(属性地址)"]
    CallGet --> Capture["capture() 分方向保存原始帧"]
    Capture --> Sanity{"sanity 检查"}
    Sanity --> AssertCount["断言至少各 2 个帧"]
    AssertCount --> AssertTags["断言 ACSE 与 xDLMS 标签"]
    AssertTags --> WriteFiles["text2pcapInput() 输出 c2s.txt / s2c.txt"]
    WriteFiles --> End(["测试结束"])
```

**图表来源**
- [SessionCaptureDumpTest.java:60-131](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L60-L131)

#### 设计要点
- **最小化 JVM 内部解析依赖**：测试仅检查第一个字节的 HDLC I 帧类型或 APDU tag，不做完整 ASN.1/ACSE/xDLMS 解码；
- **明确的方向分离**：通过 `RawMessageData.MessageSource.CLIENT/SERVER` 分流，便于后续分别构造 pcap；
- **对外部工具解耦**：Java 部分不执行 shell 命令，避免进程管理、平台差异和权限问题进入 JVM；
- **可重复产物**：每次运行生成固定目录下的文本文件，供脚本离线重放。

**章节来源**
- [SessionCaptureDumpTest.java:40-159](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L40-L159)

### verify-with-tshark.sh：外部协议解码断言
该脚本承担“外部校验者”角色。它负责定位 Wireshark 工具链、构造 pcap、合并双向流量，并用 tshark 的 verbose 模式断言协议关键字。

#### 工具发现与失败路径
脚本按以下顺序查找工具：
1. PATH 中的 `tshark`、`text2pcap`、`mergecap`；
2. macOS Wireshark.app 内置路径；
3. `/usr/local/bin`；
4. `/opt/homebrew/bin`。

任一工具不可用时，脚本直接报错并退出。

#### 捕获缺失时的回退逻辑
如果目标目录缺少 `c2s.txt`，脚本会先执行 `./gradlew itest` 重新生成捕获，再继续 pcap 构造和校验。这一设计使脚本既可作为独立诊断入口，也可被 CI 复用。

#### pcap 构造与端口约定
- 使用 `text2pcap -l 1 -4` 将每个 HDLC 帧视为一个 IPv4 数据包；
- 源/目的 IP 设为环回地址 `127.0.0.1` 与 `127.0.0.2`；
- 源/目的 TCP 端口均为 `4059`，对应 IANA 注册的 DLMS/COSEM 端口；
- 双向 pcap 通过 `mergecap` 合并为 `session.pcap`。

#### 协议断言
脚本抓取 tshark `-V` 输出，并断言以下内容存在：
- `AARQ`：ACSE 关联请求；
- `AARE`：ACSE 关联响应；
- `Get-Request-Normal`：普通 xDLMS GET 请求；
- `Get-Response-Normal`：普通 xDLMS GET 响应；
- OBIS 码片段，用于确认 DLMS 对象标识可见。

```mermaid
flowchart TD
    S(["脚本入口"]) --> FindTools["查找 tshark / text2pcap / mergecap"]
    FindTools --> ToolsOk{"工具全部可用？"}
    ToolsOk -->|否| ExitFail["打印错误并退出"]
    ToolsOk -->|是| CheckCapture["检查 c2s.txt 是否存在"]
    CheckCapture -->|不存在| RunGradle["执行 ./gradlew itest"]
    RunGradle --> TextToPcap["text2pcap 构造 c2s.pcap / s2c.pcap"]
    CheckCapture -->|存在| TextToPcap
    TextToPcap --> Merge["mergecap 合并为 session.pcap"]
    Merge --> Dump["tshark -r session.pcap 显示解码结果"]
    Dump --> Verbose["tshark -r session.pcap -V 获取详细输出"]
    Verbose --> Assertions["检查 AARQ / AARE / Get-Request-Normal / Get-Response-Normal / OBIS"]
    Assertions --> AllPass{"全部匹配？"}
    AllPass -->|是| Pass["输出 tshark verification passed"]
    AllPass -->|否| Fail["输出 FAILED 并退出"]
```

**图表来源**
- [verify-with-tshark.sh:27-94](file://run-scripts/verify-with-tshark.sh#L27-L94)

**章节来源**
- [verify-with-tshark.sh:1-94](file://run-scripts/verify-with-tshark.sh#L1-L94)

### 与现有测试策略的关系
- 已有集成测试（如 Gurux 互操作）侧重第三方栈互操作；
- 本方案侧重“原始链路帧 + 外部解析器”的可重复证据；
- 两者可以共存：前者验证双方实现互通，后者验证链路层与协议层语义是否被标准解析器正确识别。

**章节来源**
- [GuruxInteropTest.java:1-200](file://src/itest/java/org/openmuc/jdlms/itest/GuruxInteropTest.java#L1-L200)

## 测试策略总览

jDLMS 当前测试体系可理解为三层：

| 层级 | 代表用例 | 验证目标 | 典型风险 |
|---|---|---|---|
| 第一层：轻量级回归 | `APduBlockingQueueTest`、`APduLengthBoundTest`、`APduRobustnessTest`、`GcmModuleRobustnessTest` | 空输入、越界长度、短密文、系统标题非法等边界输入必须抛出 `IOException`，而不是数组下标越界或内存分配失控。 | 攻击者控制的 wire data 导致崩溃或 OOM。 |
| 第二层：传输与会话层契约 | `HdlcFrameTruncationTest`、`HdlcParametersDecodeRobustnessTest`、`HdlcConnectionReaderRobustnessTest`、`TcpLayerCloseTest`、`UdpLayerReadContractTest` | HDLC 帧截断、参数组解析、连接读者线程存活、TCP/UDP 流关闭与读契约不被破坏。 | 单条坏帧杀死 reader 线程、资源泄漏、CPU 忙循环。 |
| 第三层：端到端协议语义 | `SessionCaptureDumpTest` + `verify-with-tshark.sh`、`GuruxInteropTest` | 真实链路报文能否被 Wireshark DLMS/COSEM 解析器正确识别。 | 内部解析成功但标准解析器无法识别，或与第三方实现互操作失败。 |

M12 稳健性回归用例集中覆盖了第一层和第二层的薄弱环节，并与第三层形成互补：即使外部解析器暂时无法识别某条报文，只要轻量级回归用例通过，就可以优先排除缓冲区溢出、reader 线程死亡和资源泄漏等严重退化。

**章节来源**
- [APduBlockingQueueTest.java:1-64](file://src/test/java/org/openmuc/jdlms/APduBlockingQueueTest.java#L1-L64)
- [APduLengthBoundTest.java:1-59](file://src/test/java/org/openmuc/jdlms/internal/APduLengthBoundTest.java#L1-L59)
- [APduRobustnessTest.java:1-79](file://src/test/java/org/openmuc/jdlms/internal/APduRobustnessTest.java#L1-L79)
- [GcmModuleRobustnessTest.java:1-122](file://src/test/java/org/openmuc/jdlms/internal/security/GcmModuleRobustnessTest.java#L1-L122)
- [HdlcFrameTruncationTest.java:1-80](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTruncationTest.java#L1-L80)
- [HdlcParametersDecodeRobustnessTest.java:1-87](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParametersDecodeRobustnessTest.java#L1-L87)
- [HdlcConnectionReaderRobustnessTest.java:1-169](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnectionReaderRobustnessTest.java#L1-L169)
- [TcpLayerCloseTest.java:1-126](file://src/test/java/org/openmuc/jdlms/transportlayer/client/TcpLayerCloseTest.java#L1-L126)
- [UdpLayerReadContractTest.java:1-81](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerReadContractTest.java#L1-L81)

### M12 稳健性回归用例矩阵

| 用例 | 组件 | 输入假设 | 期望行为 |
|---|---|---|---|
| `APduBlockingQueueTest.pollThrowsTheRecordedError` | APDU 阻塞队列 | reader 线程记录 `IOException` | `poll()` 向等待客户端线程抛出该错误。 |
| `APduBlockingQueueTest.clearDropsAStaleError` | APDU 阻塞队列 | 上一次关联的错误未被清除 | `clear()` 后下一个关联不应继续失败。 |
| `HlsShortReplyRobustnessTest.truncatedHlsReplyFailsAuthenticationInsteadOfCrashing` | HLS 认证交换 | 伪造的 AARE/HLS 回复过短 | 抛出包含 “malformed HLS reply” 的 `FatalJDlmsException`，不崩溃。 |
| `HlsShortReplyRobustnessTest.fiveOctetHlsReplyPassesTheGuardAndFailsAtTheComparison` | HLS 认证交换 | 正好 5 字节的回复能携带帧计数 | 绕过长度守卫，但在挑战比较阶段失败。 |
| `APduLengthBoundTest.claimedLengthBeyondRemainingBytesIsRejected` | APDU 解密长度前缀 | A-XDR 长度远大于剩余字节 | 拒绝并抛出 `IOException`，不提前分配大缓冲。 |
| `APduLengthBoundTest.malformedLengthPrefixIsRejectedNotAllocated` | APDU 解密长度前缀 | 多字节长度前缀越界 | 同样拒绝且不触发大分配。 |
| `APduRobustnessTest.decodeRejectsEmptyApduWithIoException` | APDU 解码器 | 空信息字段 | 抛出含 “empty” 语义的 `IOException`。 |
| `APduRobustnessTest.generalGloWrapperWithTruncatedCipheredContentIsRejected` | GLO 包装解密 | 密文不足以承载安全控制字节和帧计数 | 拒绝而非缓冲区溢出。 |
| `GcmModuleRobustnessTest.decryptRejectsApduShorterThanControlByteAndFrameCounter` | AES-GCM 模块 | 受保护 APDU 包长 0–4 字节 | 全部拒绝。 |
| `GcmModuleRobustnessTest.decryptRejectsSystemTitleThatDoesNotFitTheInitializationVector` | AES-GCM 模块 | 系统标题不是 8 字节 | IV 构造失败。 |
| `GcmModuleRobustnessTest.roundTripWithEightOctetTitleStillWorks` | AES-GCM 模块 | 正常加密/解密 | 白名单用例保证守卫不误杀合法报文。 |
| `HdlcFrameTruncationTest.decodeNeverCrashesOnTruncatedFrames` | HDLC 帧解码 | 所有小于完整帧长度的前缀 | 要么正常解码更短帧，要么抛出 `FrameInvalidException`。 |
| `HdlcFrameTruncationTest.decodeRejectsFrameEndingInsideTheInformationField` | HDLC 帧解码 | 计算出的信息字段长度为负 | 抛出 `FrameInvalidException`。 |
| `HdlcParametersDecodeRobustnessTest.decodeParsesGroupIdentifierOfEveryGroup` | HDLC 参数协商 | UA 帧包含多个 group | 每个 group 的标识符都重新读取。 |
| `HdlcParametersDecodeRobustnessTest.decodeRejectsUserInfoLengthBeyondTheInformationField` | HDLC 参数协商 | user info length 超出信息字段 | 拒绝。 |
| `HdlcParametersDecodeRobustnessTest.decodeRejectsEmptyInformationField` | HDLC 参数协商 | 空 negotiation 载荷 | 拒绝。 |
| `HdlcParametersDecodeRobustnessTest.decodeRejectsTruncatedParameterGroup` | HDLC 参数协商 | 参数组声明的长度超出可用字节 | 拒绝。 |
| `HdlcParametersDecodeRobustnessTest.decodeRejectsTruncatedParameterValue` | HDLC 参数协商 | 参数值本身被截断 | 拒绝。 |
| `HdlcConnectionReaderRobustnessTest.runtimeErrorInListenerNotifiesListenersAndClosesTransport` | HDLC 连接 reader | listener 抛出运行时异常 | 通知 `connectionInterrupted`，关闭传输层，不静默丢失线程。 |
| `TcpLayerCloseTest.closeClosesLayerAndStreams` | TCP 传输层 | 正常关闭 | 标记 closed，输入流关闭后可读失败。 |
| `TcpLayerCloseTest.failingOutputStreamCloseStillClosesInputStreamAndMarksClosed` | TCP 传输层 | 输出流 close 抛异常 | 仍关闭输入流并标记 closed。 |
| `UdpLayerReadContractTest.receiveTimeoutPropagatesAsIOException` | UDP 传输层 | 接收超时 | 抛出 `IOException`，不把超时吞成 0。 |
| `UdpLayerReadContractTest.readAfterCloseReturnsEndOfStream` | UDP 传输层 | 已关闭层 read | 返回 -1，避免 `readFully` 忙循环。 |
| `SchcEndpointParamGuardTest.zeroTimerWithUnlimitedAckRequestsIsRejected` | SCHC 端点参数 | retransmissionTimerMs=0 且 maxAckRequests=0 | 构造函数抛出 `IllegalArgumentException`。 |
| `SchcProtocolResilienceTest.engineRetransmittedAll1AfterCompleteRegeneratesSuccessAck` | SCHC 重组引擎 | 完成后的 All-1 重传 | 再次回答 success ACK。 |
| `SchcProtocolResilienceTest.ackRequestAfterLostSuccessAckCompletesSessionNotAborts` | SCHC 会话 | 最终 ACK 黑洞 | 通过 ACK request 完成会话，不 abort。 |
| `SchcProtocolResilienceTest.inactivityTimerAbortsHalfAssembledInbound` | SCHC 会话 | 半组装报文超过非活动定时器 | 发出 receiver abort，新报文仍可重建。 |
| `SchcProtocolResilienceTest.fragmentWithWrongDtagIsDropped` | SCHC 会话 | DTag 不属于当前上下文 | 丢弃，不混入当前分组。 |
| `SchcProtocolResilienceTest.nextPacketAfterCompleteIsReassembled` | SCHC 会话 | 已完成包之后出现下一包 | 保留的重组器应开启新分组并重组。 |

**章节来源**
- [APduBlockingQueueTest.java:1-64](file://src/test/java/org/openmuc/jdlms/APduBlockingQueueTest.java#L1-L64)
- [HlsShortReplyRobustnessTest.java:1-252](file://src/test/java/org/openmuc/jdlms/HlsShortReplyRobustnessTest.java#L1-L252)
- [APduLengthBoundTest.java:1-59](file://src/test/java/org/openmuc/jdlms/internal/APduLengthBoundTest.java#L1-L59)
- [APduRobustnessTest.java:1-79](file://src/test/java/org/openmuc/jdlms/internal/APduRobustnessTest.java#L1-L79)
- [GcmModuleRobustnessTest.java:1-122](file://src/test/java/org/openmuc/jdlms/internal/security/GcmModuleRobustnessTest.java#L1-L122)
- [HdlcFrameTruncationTest.java:1-80](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcFrameTruncationTest.java#L1-L80)
- [HdlcParametersDecodeRobustnessTest.java:1-87](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcParametersDecodeRobustnessTest.java#L1-L87)
- [HdlcConnectionReaderRobustnessTest.java:1-169](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnectionReaderRobustnessTest.java#L1-L169)
- [TcpLayerCloseTest.java:1-126](file://src/test/java/org/openmuc/jdlms/transportlayer/client/TcpLayerCloseTest.java#L1-L126)
- [UdpLayerReadContractTest.java:1-81](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerReadContractTest.java#L1-L81)
- [SchcEndpointParamGuardTest.java:1-85](file://src/test/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointParamGuardTest.java#L1-L85)
- [SchcProtocolResilienceTest.java:1-293](file://src/test/java/org/openmuc/jdlms/transportlayer/schc/SchcProtocolResilienceTest.java#L1-L293)

## 依赖关系分析

### 运行时依赖
| 依赖 | 作用 | 要求 |
|---|---|---|
| JUnit Jupiter | 测试框架 | 支持 `@BeforeEach`、`@AfterEach`、`@Test`、`@Timeout`、参数化测试。 |
| JDK 网络与 NIO | 建立 TCP/UDP 连接、读写文件 | 使用 `InetAddress.getLocalHost()` 或环回地址。 |
| jDLMS 库 | 提供 `DlmsServer`、`TcpConnectionBuilder`、`RawMessageListener`、`RawMessageData` 等 API。 | 由 Gradle 构建系统引入。 |
| tshark | Wireshark 命令行解码器 | 必须安装并可执行。 |
| text2pcap | 将十六进制文本转换为 pcap | 必须安装并可执行。 |
| mergecap | 合并多个 pcap | 必须安装并可执行。 |

### 组件耦合
- `SessionCaptureDumpTest` 依赖 jDLMS 服务端与客户端构建器；
- `SessionCaptureDumpTest` 与 `verify-with-tshark.sh` 的唯一耦合点是 `build/tshark-session/c2s.txt` 与 `s2c.txt` 的文件契约；
- 脚本对 Java 代码无直接调用，因此 Java 侧变更只要保持输出格式不变，就不会破坏外部校验；
- 新增的稳健性回归用例大多面向内部实现契约，通常不需要外部 Wireshark 工具链，更适合在常规单元测试或集成测试阶段快速失败。

```mermaid
graph LR
    A["SessionCaptureDumpTest"] --> B["jDLMS 客户端/服务端 API"]
    A --> C["文件系统<br/>build/tshark-session"]
    D["verify-with-tshark.sh"] --> C
    D --> E["tshark"]
    D --> F["text2pcap"]
    D --> G["mergecap"]
    H["稳健性回归用例"] --> I["内部 APDU / HDLC / SCHC 实现"]
    H --> J["JUnit / Mockito / 标准网络 API"]
```

**图表来源**
- [SessionCaptureDumpTest.java:60-131](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L60-L131)
- [verify-with-tshark.sh:48-94](file://run-scripts/verify-with-tshark.sh#L48-L94)
- [APduBlockingQueueTest.java:1-64](file://src/test/java/org/openmuc/jdlms/APduBlockingQueueTest.java#L1-L64)
- [HdlcConnectionReaderRobustnessTest.java:1-169](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnectionReaderRobustnessTest.java#L1-L169)
- [SchcProtocolResilienceTest.java:1-293](file://src/test/java/org/openmuc/jdlms/transportlayer/schc/SchcProtocolResilienceTest.java#L1-L293)

**章节来源**
- [SessionCaptureDumpTest.java:1-159](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L1-L159)
- [verify-with-tshark.sh:1-94](file://run-scripts/verify-with-tshark.sh#L1-L94)

## 性能与可维护性考虑

### 性能特征
- 测试仅发起少量 DLMS 交互，时间上限为 30 秒；
- 原始帧保存在内存列表中，最终一次性写入 ASCII 文本；
- pcap 构造和 tshark 解析发生在外部进程中，不会阻塞 JVM 测试线程；
- 由于使用环回接口和本地服务器，网络延迟极低，适合频繁回归；
- 新增稳健性回归用例多数基于内存字节数组或 mock，执行成本很低，适合作为高频健康检查。

### 可维护性建议
- 若未来修改 HDLC 帧封装方式，应同步更新 `APDU_OFFSET` 与 `text2pcapInput`；
- 若 DLMS/COSEM 默认端口变化，需同时更新 Java 测试预期和脚本参数；
- 建议在 CI 中显式安装 Wireshark 工具链，避免本地与流水线行为不一致；
- 可在脚本中增加更严格的断言，例如检查包数、时间戳范围或特定 OBIS 值；
- 对于稳健性回归用例，应优先断言“抛出带语义的 `IOException` 或 `FrameInvalidException`”，避免只断言“不抛异常”，否则容易掩盖潜在降级路径。

[本节为通用建议，不直接分析具体代码行]

## 故障排查指南

| 现象 | 可能原因 | 处理步骤 |
|---|---|---|
| 运行脚本时报找不到 tshark | 未安装 Wireshark，或未加入 PATH | 安装 Wireshark 或将工具所在目录加入 PATH。 |
| 脚本提示 `c2s.txt` 不存在并自动执行 gradlew | 尚未运行集成测试生成捕获 | 手动执行 `./gradlew itest` 后再运行脚本。 |
| tshark 校验失败但 Java 测试通过 | Wireshark 版本过旧、DLMS/COSEM 解析器未启用或端口不匹配 | 升级 Wireshark，确认 `4059` 端口未被拦截，重新生成捕获。 |
| text2pcap 生成的 pcap 无法被 tshark 识别 | 输入文本格式不符合期望 | 检查 `build/tshark-session` 下文本是否为十六进制格式，并确保帧首尾 HDLC Flag 已被去除。 |
| ACSE 或 xDLMS 关键字未出现在 tshark 输出 | 实际报文未按预期构造，或 Wireshark 未识别 DLMS/COSEM | 查看 `session.pcap` 的原始字节，确认 AARQ/AARE 与 GET 请求/响应存在。 |
| APDU 相关回归用例抛出 `ArrayIndexOutOfBoundsException` | 解密长度前缀或信息字段缺少边界检查 | 检查 `APdu.decode` 与 AES-GCM 模块的剩余字节上界。 |
| HDLC reader 线程静默退出 | listener 或帧解码抛出运行时异常 | 查看 `HdlcConnectionReaderRobustnessTest` 的行为，确认 `connectionInterrupted` 被调用且传输层被关闭。 |
| CPU 使用率飙升 | UDP/TCP 输入流返回 0 导致 `readFully` 忙循环 | 检查 `UdpLayerReadContractTest` 和 TCP 层 close 语义。 |
| SCHC 端点构造立即失败 | retransmissionTimerMs=0 且 maxAckRequests=0 | 调整异步链路的重传定时器或限制 ACK 请求次数。 |
| SCHC 会话卡在 ACK request 或反复 abort | 最终 ACK 黑洞、DTag 不匹配或非活动定时器未生效 | 检查 `SchcProtocolResilienceTest` 覆盖的场景，确认 retained reassembler 和 DTag 过滤逻辑。 |

**章节来源**
- [SessionCaptureDumpTest.java:60-131](file://src/itest/java/org/openmuc/jdlms/itest/SessionCaptureDumpTest.java#L60-L131)
- [verify-with-tshark.sh:27-94](file://run-scripts/verify-with-tshark.sh#L27-L94)
- [APduLengthBoundTest.java:1-59](file://src/test/java/org/openmuc/jdlms/internal/APduLengthBoundTest.java#L1-L59)
- [HdlcConnectionReaderRobustnessTest.java:1-169](file://src/test/java/org/openmuc/jdlms/sessionlayer/hdlc/HdlcConnectionReaderRobustnessTest.java#L1-L169)
- [UdpLayerReadContractTest.java:1-81](file://src/test/java/org/openmuc/jdlms/transportlayer/client/UdpLayerReadContractTest.java#L1-L81)
- [SchcEndpointParamGuardTest.java:1-85](file://src/test/java/org/openmuc/jdlms/transportlayer/schc/SchcEndpointParamGuardTest.java#L1-L85)
- [SchcProtocolResilienceTest.java:1-293](file://src/test/java/org/openmuc/jdlms/transportlayer/schc/SchcProtocolResilienceTest.java#L1-L293)

## 结论
`SessionCaptureDumpTest` 与 `verify-with-tshark.sh` 共同构成一条清晰的原始链路帧证据链：Java 集成测试负责“记录真实传输”，外部脚本负责“用标准解析器重新解释”。这种分离降低了 JVM 实现自我验证的盲区，也为后续扩展更多协议场景提供了稳定模板。

随着 M12 稳健性回归用例的加入，jDLMS 的测试策略更加完整：轻量级用例负责“不要让坏输入杀死实现”，原始会话捕获负责“不要让标准解析器否定我们的报文”。三者合在一起，形成从单元契约到端到端协议的闭环。

对于希望理解 jDLMS 测试策略的读者，可将该方案视为三层校验中的一环：
1. 单元测试与内部断言，包括新增的 APDU、AES-GCM、HDLC、传输层与 SCHC 稳健性用例；
2. 第三方栈互操作；
3. 原始帧 + Wireshark 解析器交叉验证。

**章节来源**
- [TEST_VERIFICATION.md:1-200](file://TEST_VERIFICATION.md#L1-L200)
- [PROTOCOL_COMPLIANCE.md:1-200](file://docs/PROTOCOL_COMPLIANCE.md#L1-L200)