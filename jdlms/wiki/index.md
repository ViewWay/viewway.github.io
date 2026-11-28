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
<div class="wiki-nav"><a href="index.html">jDLMS Wiki</a> · <a href="zh/">中文</a> · <a href="en/">English</a> · <a href="../index.html">← 返回文档站首页 / Back to jDLMS docs</a></div>

# jDLMS 架构与开发文档库 · Architecture & Development Wiki

**语言 / Language**：[简体中文](zh/) · [English](en/) · 主入口：[README.md](../index.html) / [README_EN.md](../index.html)

> **来源与维护**：本目录由本地 `.qoder/repowiki`（Qoder 生成的仓库知识库，已被 gitignore）同步固化而来。
> 刷新命令（在仓库根目录执行）：
>
> ```bash
> rsync -a --delete --exclude README.md --exclude README_EN.md \
>     ".qoder/repowiki/zh/content/" docs/wiki/zh/
> rsync -a --delete --exclude README.md --exclude README_EN.md \
>     ".qoder/repowiki/en/content/" docs/wiki/en/
> ```
>
> 重新生成源 wiki 后重跑即可；**请勿手改**本目录下除本文件以外的页面（重同步会覆盖）。
>
> 本目录同时由 `doc/site/publish.sh` 以只读方式发布到公开文档站 https://viewway.github.io/jdlms/wiki/（脚本按本文件的两个 `## 📚` 标题拆分中英文首页，并把相对链接 `.md` 改写为 `.html`），源仓库保持私有。

---

## 📚 中文文档

### 核心概念（协议分层与 COSEM 模型）
- [DLMS/COSEM 协议基础（分层架构 · PDU · 协商）](zh/核心概念/DLMS_COSEM%20协议基础.html)
- [COSEM 对象模型](zh/核心概念/COSEM%20对象模型.html)
- [OBIS 编码系统](zh/核心概念/OBIS%20编码系统.html)
- [LN vs SN 寻址模式](zh/核心概念/LN%20vs%20SN%20寻址模式.html)
- [AXDR 数据编码](zh/核心概念/AXDR%20数据编码.html)

### 传输层实现（HDLC / Wrapper / TCP / UDP / 串口 / SCHC / GBT）
- [传输层实现总览](zh/传输层实现/传输层实现.html)
- [HDLC](zh/传输层实现/HDLC%20传输层.html) · [TCP](zh/传输层实现/TCP%20传输层.html) · [UDP](zh/传输层实现/UDP%20传输层.html) · [串口](zh/传输层实现/串口传输层.html)
- [通用块传输（GBT）与超大 PDU 分片](zh/传输层实现/通用块传输（GBT）与超大%20PDU%20分片/通用块传输（GBT）与超大%20PDU%20分片.html)
- [SCHC 分片与重组引擎](zh/传输层实现/通用块传输（GBT）与超大%20PDU%20分片/SCHC%20分片与重组引擎.html)
- [SCHC LPWAN 适配层与头部压缩](zh/传输层实现/SCHC%20LPWAN%20适配层与头部压缩.html)
- [SCHC 设备与网关端点](zh/传输层实现/SCHC%20设备与网关端点.html)

### 安全机制（认证 / 加密 / 密钥 / 防重放）
- [安全机制总览](zh/安全机制/安全机制.html)
- [认证机制详解（LLS / HLS 3–7）](zh/安全机制/认证机制详解.html)
- [加密算法配置（GLO/GED/DED · ECDSA）](zh/安全机制/加密算法配置/加密算法配置.html)
- [帧计数器防重放保护](zh/安全机制/帧计数器防重放保护.html)
- [密钥管理](zh/安全机制/密钥管理.html)

### 服务端开发（DlmsServer / 系统类 / 访问控制）
- [服务器搭建指南](zh/服务端开发/服务器搭建指南.html)
- [服务器系统类实现](zh/服务端开发/服务器系统类实现.html)
- [按客户端访问控制（Per-Client ACL）](zh/服务端开发/COSEM%20对象实现/按客户端访问控制（Per-Client%20ACL）/按客户端访问控制（Per-Client%20ACL）.html)
- [DLMS 服务器推送与未请求数据通知](zh/服务端开发/DLMS%20服务器推送与未请求数据通知.html)

### 其他主题
- [数据转换和序列化（A-XDR）](zh/数据转换和序列化/数据转换和序列化.html)
- [扩展开发（拦截器 / 自定义会话层）](zh/扩展开发/扩展开发.html)
- [测试策略（tshark / Gurux 互操作）](zh/测试策略/测试策略.html)
- [API 参考文档](zh/API%20参考文档/API%20参考文档.html)
- [错误处理和调试](zh/错误处理和调试.html) · [迁移指南](zh/迁移指南.html) · [快速开始](zh/快速开始.html)
- [部署和运维（含 GitHub Actions CI 流水线）](zh/部署和运维/部署和运维.html) · [CI 流水线详解](zh/部署和运维/GitHub%20Actions%20CI%20流水线.html)
- [协议合规矩阵与里程碑追踪](zh/协议合规矩阵与里程碑追踪.html)

## 📚 English Docs

### Core Concepts & Architecture
- [Protocol Architecture and Layered Stack](en/Core%20Concepts%20and%20Architecture/Protocol%20Architecture%20and%20Layered%20Stack.html)
- [COSEM Object Model](en/Core%20Concepts%20and%20Architecture/COSEM%20Object%20Model.html)
- [OBIS Addressing System](en/Core%20Concepts%20and%20Architecture/OBIS%20Addressing%20System.html)
- [Security Suites and Authentication](en/Core%20Concepts%20and%20Architecture/Security%20Suites%20and%20Authentication.html)

### Transport Layers & Advanced Features
- [Transport Layers](en/Transport%20Layers/Transport%20Layers.html) · [HDLC Framing](en/Transport%20Layers/HDLC%20Framing%20Protocol.html) · [TCP](en/Transport%20Layers/TCP%20Transport.html) · [UDP](en/Transport%20Layers/UDP%20Transport.html) · [Serial](en/Transport%20Layers/Serial%20Port%20Communication.html)
- [General Block Transfer (GBT)](en/Client%20API%20Reference/Data%20Block%20Transfer/General%20Block%20Transfer.html)
- [SCHC LPWAN Adaptation Layer](en/Advanced%20Features/SCHC%20LPWAN%20Adaptation%20Layer.html)
- [SCHC Fragmentation and Reassembly Engine](en/Advanced%20Features/SCHC%20Fragmentation%20and%20Reassembly%20Engine.html)

### Security / Server / Other
- [Security Implementation](en/Security%20Implementation/Security%20Implementation.html) · [Authentication Mechanisms](en/Security%20Implementation/Authentication%20Mechanisms.html) · [Encryption and Signing](en/Security%20Implementation/Encryption%20and%20Signing.html)
- [Server API Reference](en/Server%20API%20Reference/Server%20API%20Reference.html) · [Built-in System Classes](en/Server%20API%20Reference/Built-in%20System%20Classes/Built-in%20System%20Classes.html) · [Per-Client Access Control](en/Server%20API%20Reference/COSEM%20Object%20Development/Per-Client%20Access%20Control.html)
- [Client API Reference](en/Client%20API%20Reference/Client%20API%20Reference.html) · [Connection Management](en/Client%20API%20Reference/Connection%20Management/Connection%20Management.html)
- [Testing and Debugging](en/Testing%20and%20Debugging/Testing%20and%20Debugging.html) · [Protocol Compliance Matrix](en/Contributing%20and%20Development/Protocol%20Compliance%20Matrix.html)
- [Getting Started](en/Getting%20Started.html) · [Migration and Compatibility](en/Migration%20and%20Compatibility.html) · [ASN.1 Code Generation](en/ASN.1%20Code%20Generation.html)
