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

# TCP 传输层

<cite>
**本文引用的文件**
- [TcpLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java)
- [TransportLayer.java](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java)
- [StreamAccessor.java](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java)
- [TcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java)
- [HdlcTcpSettings.java](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java)
- [Settings.java](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java)
- [TcpConnectionBuilder.java](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java)
- [Constants.java](file://src/main/java/org/openmuc/jdlms/internal/Constants.java)
- [SampleClient.java](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构中的位置](#项目结构中的位置)
3. [核心组件总览](#核心组件总览)
4. [架构与交互流程](#架构与交互流程)
5. [TcpLayer 详细分析](#tcplayer-详细分析)
6. [TcpSettings 配置模型](#tcpscripts-配置模型)
7. [TCP 连接建立、维护与关闭](#tcp-连接建立维护与关闭)
8. [错误处理与重连策略](#错误处理与重连策略)
9. [客户端配置示例](#客户端配置示例)
10. [网络故障诊断](#网络故障诊断)
11. [性能调优建议](#性能调优建议)
12. [结论](#结论)

## 简介
本文件聚焦 jDLMS 项目的 TCP 传输层，围绕 TcpLayer 类及其相关接口、配置类和构建器展开。目标是帮助读者理解：
- TCP 连接的建立、读取和写入路径
- 超时控制机制
- 资源释放与关闭流程
- 基于 TcpConnectionBuilder 的客户端装配方式
- 错误处理边界与可扩展的重连策略
- 面向生产环境的网络诊断与性能优化建议

## 项目结构中的位置
TCP 传输层位于 transportlayer.client 包中，由 TransportLayer 抽象出通用能力，TcpLayer 提供基于 Java Socket 的具体实现。上层通过 TcpConnectionBuilder 将 TcpLayer 装配进 DLMS 会话层。

```mermaid
graph TB
    A["应用代码<br/>使用 DlmsConnection"] --> B["会话层<br/>WrapperLayer / HdlcLayer"]
    B --> C["传输层接口<br/>TransportLayer"]
    C --> D["TCP 实现<br/>TcpLayer"]
    D --> E["Java Socket"]
    D --> F["输入输出流<br/>DataInputStream / DataOutputStream"]
```

图示来源
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)

章节来源
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)

## 核心组件总览
- TransportLayer：定义物理通信层的统一接口，包括 open、isClosed、setTimeout、getInputStream、getOutpuStream、close。
- StreamAccessor：更底层的流访问抽象，强调超时可配置的 InputStream/OutputStream 访问语义。
- TcpLayer：基于 Java Socket 的 TCP 传输实现，负责创建 Socket、包装 Buffered 数据流、设置读取超时、打开/关闭连接。
- TcpSettings：TCP 传输配置接口，包含远端地址、端口和传输协议类型。
- TcpConnectionBuilder：TCP 客户端装配器，构造 Settings、选择会话层（Wrapper 或 HDLC），并实例化 TcpLayer。
- Constants：默认 DLMS 端口常量。

章节来源
- [StreamAccessor.java:1-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L1-L73)
- [TransportLayer.java:1-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L1-L48)
- [TcpLayer.java:1-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L1-L116)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [TcpConnectionBuilder.java:1-187](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L1-L187)
- [Constants.java:1-28](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L1-L28)

## 架构与交互流程
下图展示从上层调用到 TCP 流的完整链路，以及关键生命周期方法。

```mermaid
sequenceDiagram
    participant App as "应用"
    participant Builder as "TcpConnectionBuilder"
    participant Session as "会话层"
    participant TL as "TransportLayer"
    participant T as "TcpLayer"
    participant S as "Socket"

    App->>Builder: "构建连接参数"
    Builder->>Session: "构建会话层"
    Session->>TL: "获取传输层"
    TL->>T: "new TcpLayer(settings)"
    App->>TL: "open()"
    TL->>T: "open()"
    T->>S: "创建 Socket(地址, 端口)"
    T->>T: "包装 BufferedInputStream/BufferedOutputStream"
    App->>TL: "setTimeout(timeout)"
    TL->>T: "socket.setSoTimeout(timeout)"
    App->>TL: "getInputStream()/getOutpuStream()"
    TL->>T: "返回封装后的 DataInputStream/DataOutputStream"
    App->>TL: "close()"
    TL->>T: "close()"
    T->>T: "关闭输出流/输入流"
```

图示来源
- [TcpConnectionBuilder.java:109-162](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L109-L162)
- [TransportLayer.java:24-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L24-L48)
- [TcpLayer.java:31-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L31-L116)

## TcpLayer 详细分析
### 职责与边界
- 管理单个 TCP 连接的输入输出流
- 暴露统一的 open、close、setTimeout、isClosed 接口
- 对上层屏蔽底层 Socket 细节，仅向上提供 DataInputStream 与 DataOutputStream

### 关键成员
- socket：底层 TCP Socket
- os：带缓冲的输出流
- is：带缓冲的输入流
- closed：连接状态标志
- settings：TCP 配置对象

### 主要行为
- open：创建 Socket；分别包装输出流和输入流；成功后标记为已打开
- setTimeout：将超时设置应用到 Socket 读取操作
- getInputStream/getOutpuStream：返回内部封装的数据流
- close：顺序关闭输出流与输入流，并将状态置为已关闭
- unsaveClose：辅助方法，安全关闭流时忽略异常

### 复杂度与性能
- 时间复杂度：open/close/setTimeout 均为 O(1)
- 空间复杂度：仅持有少量对象引用，O(1)
- 缓冲：通过 BufferedInputStream/BufferedOutputStream 减少系统调用次数

章节来源
- [TcpLayer.java:19-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L19-L116)

## TcpSettings 配置模型
### 接口层次
- Settings：基础设置，包括系统标题、挑战长度、响应超时、客户端 ID、逻辑设备 ID、物理设备 ID、安全套件、引用方法、原始消息监听器、HDLC 最大信息长度、选择性访问校验开关等。
- TcpSettings：在 Settings 基础上增加 inetAddress、port、tranportProtocol。
- HdlcTcpSettings：同时继承 TcpSettings 与 HdlcSettings，用于 HDLC over TCP 场景。

### 字段说明
- inetAddress：远端 DLMS 设备的 IP 地址
- port：远端 DLMS 端口号
- tranportProtocol：TCP 或 UDP（在 TcpConnectionBuilder 中使用）

注意：当前 TcpSettings 未直接暴露“连接超时”“读取超时”“写入超时”“缓冲区大小”等选项。这些能力通常由上层（如 Socket 级别）或扩展实现提供。

章节来源
- [Settings.java:1-53](file://src/main/java/org/openmuc/jdlms/settings/client/Settings.java#L1-L53)
- [TcpSettings.java:1-35](file://src/main/java/org/openmuc/jdlms/settings/client/TcpSettings.java#L1-L35)
- [HdlcTcpSettings.java:1-25](file://src/main/java/org/openmuc/jdlms/settings/client/HdlcTcpSettings.java#L1-L25)

## TCP 连接建立、维护与关闭
### 建立连接
- 通过 TcpConnectionBuilder.build() 构造 SettingsImpl，再根据会话层类型选择 WrapperLayer 或 HdlcLayer
- 当使用 TCP 传输时，buildSessionLayer 会 new TcpLayer(settings)，并将其交给 WrapperLayer
- 调用 TransportLayer.open() 最终进入 TcpLayer.open()，创建 Socket 并包装流

### 维护连接
- 通过 TransportLayer.setTimeout() 设置 Socket 读取超时
- 通过 getInputStream()/getOutpuStream() 进行读写
- isClosed() 可判断当前连接是否已经关闭

### 关闭连接
- 调用 TransportLayer.close() 最终进入 TcpLayer.close()
- 先关闭输出流，再关闭输入流，最后将 closed 设为 true
- 关闭过程使用 unsaveClose 保证异常不会中断后续清理

```mermaid
flowchart TD
    Start(["开始"]) --> Build["构建连接<br/>TcpConnectionBuilder.build()"]
    Build --> CreateTL["创建传输层<br/>new TcpLayer(settings)"]
    CreateTL --> Open["打开连接<br/>open()"]
    Open --> WrapIO["包装输入输出流"]
    WrapIO --> Ready["连接就绪"]
    Ready --> Use["读写数据"]
    Use --> Close["关闭连接<br/>close()"]
    Close --> End(["结束"])
```

图示来源
- [TcpConnectionBuilder.java:109-162](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L109-L162)
- [TcpLayer.java:51-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L51-L116)

章节来源
- [TcpConnectionBuilder.java:109-162](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L109-L162)
- [TransportLayer.java:24-48](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TransportLayer.java#L24-L48)
- [TcpLayer.java:51-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L51-L116)

## 错误处理与重连策略
### 现有错误处理
- open 过程中若创建输出流失败，会尝试关闭已创建的 Socket
- 若创建输入流失败，会通过 unsaveClose 关闭输出流，然后抛出异常
- close 过程中关闭流时的异常被忽略，确保清理流程继续执行

### 连接状态
- closed 标志反映连接是否已关闭
- isClosed() 供上层查询连接状态

### 重连策略
- TcpLayer 本身不实现自动重连
- 可在应用层封装重试逻辑，结合 isClosed() 和异常类型进行指数退避或固定间隔重试
- 建议捕获 SocketTimeoutException、IOException 等，按业务需要区分网络不可达、连接拒绝、超时等情形

章节来源
- [TcpLayer.java:51-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L51-L116)

## 客户端配置示例
以下示例描述如何基于 TcpConnectionBuilder 构建 TCP 客户端。为避免直接粘贴代码，这里以步骤形式给出配置要点，实际参考 SampleClient 的实现模式。

### 基本连接
- 指定目标主机地址与端口（默认端口为 4059）
- 使用默认 Wrapper 会话层
- 构建后自动获得 DlmsConnection

### 带超时的连接
- 在建立 DlmsConnection 后，通过其传输层设置读取超时
- 建议在每次阻塞读之前确保已设置超时

### 自定义缓冲区的连接
- 当前 TcpLayer 内部使用标准缓冲流，未暴露缓冲区大小配置
- 如需定制缓冲策略，可在应用层扩展传输层实现，或在更高层拦截 I/O

### 使用示例参考
- 参考 SampleClient 中通过 TcpConnectionBuilder 设置端口与安全套件，并构建 DlmsConnection 的流程

章节来源
- [TcpConnectionBuilder.java:27-108](file://src/main/java/org/openmuc/jdlms/TcpConnectionBuilder.java#L27-L108)
- [Constants.java:12-28](file://src/main/java/org/openmuc/jdlms/internal/Constants.java#L12-L28)
- [SampleClient.java:25-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L25-L75)

## 网络故障诊断
### 常见问题定位
- 无法解析主机名：检查 InetAddress 构造与域名解析
- 连接被拒绝：确认远端服务监听端口与防火墙规则
- 连接超时：检查网络可达性与中间网络设备
- 读取超时：可能因对端无响应或网络拥塞
- 流关闭异常：检查 close 顺序与资源泄漏

### 建议的诊断手段
- 在应用层记录 RawMessageListener 事件，观察报文收发
- 打印 Socket 本地/远端地址与端口，确认绑定与连接目标
- 区分异常类型：SocketTimeoutException、ConnectException、IOException 等
- 在测试环境逐步禁用安全套件，排除握手阶段问题

章节来源
- [StreamAccessor.java:20-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L20-L73)
- [SampleClient.java:25-75](file://src/sample/java/org/openmuc/jdlms/sample/client/SampleClient.java#L25-L75)

## 性能调优建议
### 当前实现特性
- 使用 BufferedInputStream/BufferedOutputStream 包裹底层流
- 通过 setSoTimeout 控制读取超时
- 未暴露连接超时、Keep-Alive、Nagle 算法等 Socket 选项的直接配置点

### 推荐实践
- 合理设置读取超时，避免线程长期阻塞
- 在高吞吐场景，评估是否需要更大的应用层批处理
- 如需精细控制 Socket 行为（如禁用 Nagle、启用 Keep-Alive），应扩展 TcpLayer 或替换为自定义 TransportLayer 实现
- 监控网络延迟与丢包率，结合业务 SLA 调整超时与重试策略

章节来源
- [TcpLayer.java:31-116](file://src/main/java/org/openmuc/jdlms/transportlayer/client/TcpLayer.java#L31-L116)
- [StreamAccessor.java:20-73](file://src/main/java/org/openmuc/jdlms/transportlayer/StreamAccessor.java#L20-L73)

## 结论
jDLMS 的 TCP 传输层以简洁清晰的 TcpLayer 实现为核心，配合 TransportLayer 接口与 TcpConnectionBuilder 完成客户端装配。该实现聚焦于连接的生命周期管理与基本超时控制，未内置复杂的重连与 Socket 细粒度调优。对于生产环境，建议在应用层实现可靠的重连与监控机制，并在必要时扩展传输层以实现更灵活的 Socket 配置与性能优化。