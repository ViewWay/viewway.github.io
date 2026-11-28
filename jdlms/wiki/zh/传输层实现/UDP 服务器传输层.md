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

# UDP 服务器传输层

<cite>
**本文引用的文件**   
- [ServerUdpLayer.java](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java)
- [UdpServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java)
- [ServerSettings.java](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java)
- [DlmsServer.java](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java)
- [UdpServerTest.java](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java)
</cite>

## 目录
1. [简介](#简介)
2. [项目结构](#项目结构)
3. [核心组件](#核心组件)
4. [架构总览](#架构总览)
5. [详细组件分析](#详细组件分析)
6. [依赖关系分析](#依赖关系分析)
7. [性能考虑](#性能考虑)
8. [故障排查指南](#故障排查指南)
9. [结论](#结论)

## 简介
本文件面向 jDLMS 服务端新增的 UDP 传输层实现，目标是为 DLMS/COSEM Green Book Ed.10 第 7.3.3 节“无连接 UDP 传输”提供完整、可维护的实现与文档。该实现的核心要点包括：
- 使用单个 `DatagramSocket` 监听指定 UDP 端口。
- 按远端套接字地址复用连接上下文，每个客户端对应一个关联上下文。
- 空闲超时后回收客户端上下文；后续报文自动触发新关联。
- 限制单条 UDP 数据报载荷不超过 `MAX_UDP_PAYLOAD_SIZE=65507`。
- 暴露 `UdpServerSettings` 接口及 `DlmsServer.udpServerBuilder()` 构建器 API。

## 项目结构
UDP 服务器传输层主要位于服务器端源码树中，围绕四个关键文件组织：

```mermaid
graph TB
    A["DlmsServer.java<br/>公开 udpServerBuilder()"] --> B["UdpServerBuilder<br/>构建 UdpServerSettingsImpl"]
    B --> C["ServerUdpLayer.java<br/>UDP 传输层"]
    D["UdpServerSettings.java<br/>UDP 设置接口"] --> C
    E["ServerSettings.java<br/>通用服务器设置"] --> C
    F["UdpServerTest.java<br/>端到端集成测试"] --> A
```

**图表来源**
- [DlmsServer.java:266-420](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L420)
- [ServerUdpLayer.java:1-120](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L1-L120)
- [UdpServerSettings.java:1-35](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java#L1-L35)
- [ServerSettings.java:1-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L1-L46)
- [UdpServerTest.java:1-131](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java#L1-L131)

**章节来源**
- [DlmsServer.java:266-420](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L420)
- [ServerUdpLayer.java:1-120](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L1-L120)
- [UdpServerSettings.java:1-35](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java#L1-L35)
- [ServerSettings.java:1-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L1-L46)
- [UdpServerTest.java:1-131](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java#L1-L131)

## 核心组件
- **ServerUdpLayer**：实现 `ServerTransportLayer`，负责 UDP 接收循环、按远端地址分发、每客户端上下文管理、空闲超时回收、最大载荷限制以及对外暴露 `StreamAccessor`。
- **UdpClientContext**：内部类，表示某个远端地址的 UDP 连接上下文，封装入站队列、出站流、超时控制、关闭流程，并创建 `Association`。
- **UdpServerSettings / UdpServerSettingsImpl**：定义 UDP 服务器配置接口和默认实现，承载端口号；继承通用 `ServerSettings`，支持最大客户端数、非活动超时等。
- **DlmsServer.UdpServerBuilder**：用户构建入口，将逻辑设备注册、属性注入到 `UdpServerSettingsImpl`，最终构造 `ServerUdpLayer` 和 `DlmsServer`。
- **UdpServerTest**：端到端测试，验证 UDP 场景下 GET 读取、多客户端独立上下文、顺序连接重建等行为。

**章节来源**
- [ServerUdpLayer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L1-L200)
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)
- [UdpServerSettings.java:1-35](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java#L1-L35)
- [DlmsServer.java:266-420](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L420)
- [UdpServerTest.java:1-131](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java#L1-L131)

## 架构总览
UDP 服务器传输层在协议栈中的位置如下：上层是会话层与关联层，下层是 UDP 网络层；应用侧通过 `DlmsServer.udpServerBuilder()` 构建服务，底层由 `ServerUdpLayer` 调度。

```mermaid
graph TB
    subgraph "应用层"
        App["业务逻辑<br/>LogicalDevice / DataDirectory"]
    end

    subgraph "DLMS 服务器"
        Builder["DlmsServer.UdpServerBuilder"]
        Settings["UdpServerSettingsImpl"]
        Server["DlmsServer"]
    end

    subgraph "传输层"
        Layer["ServerUdpLayer"]
        Ctx["UdpClientContext"]
        Assoc["Association"]
    end

    subgraph "网络层"
        Socket["DatagramSocket"]
        Client["UDP 客户端"]
    end

    App --> Builder
    Builder --> Settings
    Builder --> Layer
    Layer --> Ctx
    Ctx --> Assoc
    Layer --> Socket
    Socket <--> Client
    Server --> Layer
```

**图表来源**
- [DlmsServer.java:266-420](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L420)
- [ServerUdpLayer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L1-L200)
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)

## 详细组件分析

### ServerUdpLayer：UDP 传输层主类
ServerUdpLayer 是无连接 UDP 服务器的核心。它维护以下状态和行为：
- 常量：
  - `MAX_UDP_PAYLOAD_SIZE = 65507`：单条 UDP 数据报的最大载荷。
  - `DEFAULT_IDLE_TIMEOUT_MS = 60_000`：未配置空闲超时时默认回收时间。
- 资源：
  - 单个 `DatagramSocket`。
  - 接收线程池（单线程）和关联线程池（缓存线程）。
  - `ConcurrentMap<SocketAddress, UdpClientContext>`：按远端地址映射客户端上下文。
  - `AtomicLong connectionIds`：为每个 Association 生成递增 ID。
- 生命周期：
  - `start()`：绑定 UDP 端口、启动接收循环。
  - `close()`：停止运行、关闭 socket、关闭线程池、清理所有客户端上下文。
- 接收循环：
  - 每次从 socket 读取一个 `DatagramPacket`。
  - 空报文直接丢弃。
  - 根据远端地址查找或创建 `UdpClientContext`。
  - 若达到最大客户端数则丢弃报文。
  - 将报文数据投递给对应上下文。

```mermaid
flowchart TD
    Start(["进入 receiveLoop"]) --> Recv["socket.receive()"]
    Recv --> Empty{"报文长度是否为 0？"}
    Empty -->|是| Skip["丢弃空报文"] --> Recv
    Empty -->|否| Lookup["contextFor(远端地址)"]
    Lookup --> Found{"找到可用上下文？"}
    Found -->|否| Drop["达到最大客户端数或上下文已关闭<br/>丢弃报文"] --> Recv
    Found -->|是| Deliver["client.deliver(报文数据)"] --> Recv
```

**图表来源**
- [ServerUdpLayer.java:100-160](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L100-L160)

**章节来源**
- [ServerUdpLayer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L1-L200)

### UdpClientContext：每客户端上下文
UdpClientContext 封装了一个远端地址的完整收发语义：
- 入站：
  - `deliver(byte[], int, int)`：复制报文片段放入 `LinkedBlockingQueue<byte[]>`。
  - `nextDatagram()`：阻塞等待下一条报文；关闭时返回 null；空闲超时抛出 `SocketTimeoutException`。
  - `In extends InputStream`：将队列中的字节数组转换为流式输入，逐包读取。
- 出站：
  - `Out extends OutputStream`：累积写入数据，并在 flush 或容量接近上限时发送 `DatagramPacket`。
  - 每条 WPDU 对应一次 `socket.send()`。
- 关联生命周期：
  - `startAssociation()`：创建 Wrapper 会话层、Association，并提交到 associationExec。
  - `close()`：标记 closed、从全局 map 移除、投递 EOF 标记唤醒阻塞读取。

```mermaid
classDiagram
    class ServerUdpLayer {
        +int MAX_UDP_PAYLOAD_SIZE
        +void start()
        +void close()
        -receiveLoop()
        -contextFor(remote)
    }

    class UdpClientContext {
        -SocketAddress remote
        -LinkedBlockingQueue~byte[]~ inbound
        -volatile int timeoutMs
        -volatile boolean closed
        +void deliver(data, offset, length)
        +void setTimeout(timeout)
        +DataInputStream getInputStream()
        +DataOutputStream getOutputStream()
        +void close()
        +boolean isClosed()
        -byte[] nextDatagram()
        +void startAssociation()
    }

    class In {
        +int read()
        +int read(b, off, len)
        +int available()
        -boolean ensureData()
    }

    class Out {
        +void write(int)
        +void write(b, off, len)
        +void flush()
        -void flushAtCapacity()
        -void ensureOpen()
    }

    ServerUdpLayer --> UdpClientContext : "按远端地址管理"
    UdpClientContext --> In : "入站流"
    UdpClientContext --> Out : "出站流"
```

**图表来源**
- [ServerUdpLayer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L1-L200)
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)

**章节来源**
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)

### UdpServerSettings：UDP 服务器设置接口
UdpServerSettings 扩展通用服务器设置，增加 UDP 专用字段：
- `getUdpPort()`：返回监听端口。
- 继承自 `ServerSettings`：
  - `getMaxClients()`：限制同时存在的 UDP 客户端上下文数量。
  - `getInactivityTimeout()` / `getResponseTimeout()`：影响关联层行为。
  - `getConnectionListener()` / `getReferencingMethod()` / `getServerMaxReceivePduSize()`：通用服务器能力。

```mermaid
classDiagram
    class ServerSettings {
        +int getInactivityTimeout()
        +int getResponseTimeout()
        +int getMaxClients()
        +ServerConnectionListener getConnectionListener()
        +ReferencingMethod getReferencingMethod()
        +int getServerMaxReceivePduSize()
    }

    class UdpServerSettings {
        +int getUdpPort()
    }

    UdpServerSettings --|> ServerSettings
```

**图表来源**
- [ServerSettings.java:1-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L1-L46)
- [UdpServerSettings.java:1-35](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java#L1-L35)

**章节来源**
- [UdpServerSettings.java:1-35](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java#L1-L35)
- [ServerSettings.java:1-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L1-L46)

### DlmsServer.udpServerBuilder()：构建器 API
DlmsServer 提供两个静态工厂方法：
- `udpServerBuilder(int port)`：使用指定 UDP 端口。
- `udpServerBuilder()`：使用默认 DLMS 端口。

两者均返回 `UdpServerBuilder`，其职责：
- 保存端口号。
- `setUdpPort(port)`：覆盖端口。
- `build()`：
  - 解析逻辑设备列表。
  - 创建 `UdpServerSettingsImpl`。
  - 将 builder 属性注入 settings。
  - 构造 `ServerUdpLayer(settings, dataDirectory)`。
  - 返回 `DlmsServer`。

```mermaid
sequenceDiagram
    participant App as "应用代码"
    participant Builder as "DlmsServer.UdpServerBuilder"
    participant Settings as "UdpServerSettingsImpl"
    participant Layer as "ServerUdpLayer"
    participant Server as "DlmsServer"

    App->>Builder: udpServerBuilder(port)
    App->>Builder: registerLogicalDevice(...)
    App->>Builder: build()
    Builder->>Settings: new UdpServerSettingsImpl(port)
    Builder->>Settings: setPropertiesTo(settings)
    Builder->>Layer: new ServerUdpLayer(settings, dataDirectory)
    Builder-->>App: new DlmsServer(layer, dataDirectory)
```

**图表来源**
- [DlmsServer.java:266-420](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L420)

**章节来源**
- [DlmsServer.java:266-420](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L420)

### 空闲超时与上下文回收流程
当客户端长时间不发送报文时，关联线程会因等待入站队列而超时；同时 ServerUdpLayer 也会主动清理已关闭或过期的上下文。

```mermaid
flowchart TD
    A["客户端首次报文到达"] --> B["contextFor(远端地址)"]
    B --> C{"是否已有可用上下文？"}
    C -->|是| D["deliver(报文)"]
    C -->|否| E{"是否超过最大客户端数？"}
    E -->|是| F["丢弃报文"]
    E -->|否| G["创建 UdpClientContext"]
    G --> H["clients.put(remote, context)"]
    H --> I["startAssociation()"]
    I --> J["association 线程开始处理"]
    J --> K{"是否在 timeoutMs 内收到报文？"}
    K -->|是| L["继续处理"] --> J
    K -->|否| M["抛出 SocketTimeoutException"]
    M --> N["上下文关闭"]
    N --> O["clients.remove(remote)"]
```

**图表来源**
- [ServerUdpLayer.java:100-160](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L100-L160)
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)

**章节来源**
- [ServerUdpLayer.java:100-160](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L100-L160)
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)

### UDP 最大载荷限制
ServerUdpLayer 通过两种方式保证单条 UDP 数据报不超过 65507 字节：
- 入站：接收缓冲区大小固定为 `MAX_UDP_PAYLOAD_SIZE`。
- 出站：`Out.flushAtCapacity()` 在写入累积达到上限时立即 flush，避免超出 UDP 数据报限制。

```mermaid
flowchart TD
    Start(["写入出站流"]) --> Write["Out.write(...)"]
    Write --> Check["检查 os.size() >= MAX_UDP_PAYLOAD_SIZE"]
    Check -->|是| Flush["flush()"]
    Check -->|否| Continue["继续写入"]
    Flush --> Send["socket.send(DatagramPacket)"]
    Send --> Continue
    Continue --> End(["结束"])
```

**图表来源**
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)

**章节来源**
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)

## 依赖关系分析
UDP 传输层的依赖关系如下：

```mermaid
graph LR
    A["DlmsServer.UdpServerBuilder"] --> B["UdpServerSettingsImpl"]
    B --> C["ServerSettings"]
    A --> D["ServerUdpLayer"]
    D --> E["UdpServerSettings"]
    D --> F["DataDirectory"]
    D --> G["ServerSessionLayerFactories"]
    D --> H["Association"]
    D --> I["DatagramSocket"]
    J["UdpServerTest"] --> A
```

**图表来源**
- [DlmsServer.java:266-420](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L420)
- [ServerUdpLayer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L1-L200)
- [UdpServerSettings.java:1-35](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java#L1-L35)
- [ServerSettings.java:1-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L1-L46)
- [UdpServerTest.java:1-131](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java#L1-L131)

**章节来源**
- [DlmsServer.java:266-420](file://src/main/java-server/org/openmuc/jdlms/DlmsServer.java#L266-L420)
- [ServerUdpLayer.java:1-200](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L1-L200)
- [UdpServerSettings.java:1-35](file://src/main/java-server/org/openmuc/jdlms/settings/server/UdpServerSettings.java#L1-L35)
- [ServerSettings.java:1-46](file://src/main/java-server/org/openmuc/jdlms/settings/server/ServerSettings.java#L1-L46)
- [UdpServerTest.java:1-131](file://src/itest/java/org/openmuc/jdlms/itest/UdpServerTest.java#L1-L131)

## 性能考虑
- **单接收线程**：`receiveExec` 是单线程 executor，适合简单 UDP 接收循环；在高吞吐场景下需评估 CPU 与网络 I/O 压力。
- **每客户端关联线程**：`associationExec` 使用缓存线程池，每个客户端上下文启动一个关联线程；大量短连接可能带来线程创建开销。
- **队列缓冲**：`LinkedBlockingQueue<byte[]>` 用于解耦接收线程与关联线程；应关注队列增长和内存占用。
- **空闲回收**：默认 60 秒空闲超时有助于回收僵尸上下文；应根据业务延迟调整 `getInactivityTimeout()`。
- **最大客户端限制**：`getMaxClients()` 可防止恶意或异常客户端耗尽资源；建议结合监控与日志。
- **UDP 载荷限制**：65507 字节限制避免 IP/UDP 分片问题；对大数据建议使用块传输机制。

[本节为一般性指导，不直接分析具体文件]

## 故障排查指南
常见问题与定位思路：

| 现象 | 可能原因 | 排查建议 |
| --- | --- | --- |
| UDP 端口无法绑定 | 端口被占用或权限不足 | 检查 `getUdpPort()` 配置；更换端口或提升权限 |
| 客户端频繁重关联 | 空闲超时太短或网络丢包严重 | 调整 `getInactivityTimeout()`；检查网络质量 |
| 某些客户端报文被丢弃 | 达到 `getMaxClients()` 上限 | 增大最大客户端数或优化客户端活跃度 |
| 出站数据过大导致异常 | 超过 `MAX_UDP_PAYLOAD_SIZE` | 确认应用层分块或使用块传输 |
| 客户端关闭后仍占资源 | 上下文未正确关闭 | 检查 `UdpClientContext.close()` 调用路径 |
| 多线程竞争导致数据错乱 | 并发访问共享状态 | 确认只由 receiveLoop 更新 clients map |

**章节来源**
- [ServerUdpLayer.java:80-120](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L80-L120)
- [ServerUdpLayer.java:100-160](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L100-L160)
- [ServerUdpLayer.java:201-397](file://src/main/java-server/org/openmuc/jdlms/internal/transportlayer/server/ServerUdpLayer.java#L201-L397)

## 结论
ServerUdpLayer 实现了 Green Book Ed.10 第 7.3.3 节要求的无连接 UDP 传输：单 socket、按远端地址复用、每客户端关联上下文、空闲超时回收以及 65507 字节载荷上限。配合 `UdpServerSettings` 与 `DlmsServer.udpServerBuilder()`，开发者可以以简洁方式启用 UDP 服务器模式。集成测试覆盖了基本 GET 请求、多客户端上下文隔离和顺序连接重建，进一步验证了核心行为的正确性。部署时应重点关注空闲超时、最大客户端数和 UDP 载荷限制，以确保稳定性和可扩展性。

[本节为总结性内容，不直接分析具体文件]