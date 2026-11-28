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
<div class="wiki-nav"><a href="../index.html">jDLMS Wiki</a> · <a href="../zh/">中文</a> · <a href="../en/">English</a> · <a href="../../index.html">← 返回文档站首页 / Back to jDLMS docs</a></div>

# jDLMS 中文 Wiki


### 核心概念（协议分层与 COSEM 模型）
- [DLMS/COSEM 协议基础（分层架构 · PDU · 协商）](核心概念/DLMS_COSEM%20协议基础.html)
- [COSEM 对象模型](核心概念/COSEM%20对象模型.html)
- [OBIS 编码系统](核心概念/OBIS%20编码系统.html)
- [LN vs SN 寻址模式](核心概念/LN%20vs%20SN%20寻址模式.html)
- [AXDR 数据编码](核心概念/AXDR%20数据编码.html)

### 传输层实现（HDLC / Wrapper / TCP / UDP / 串口 / SCHC / GBT）
- [传输层实现总览](传输层实现/传输层实现.html)
- [HDLC](传输层实现/HDLC%20传输层.html) · [TCP](传输层实现/TCP%20传输层.html) · [UDP](传输层实现/UDP%20传输层.html) · [串口](传输层实现/串口传输层.html)
- [通用块传输（GBT）与超大 PDU 分片](传输层实现/通用块传输（GBT）与超大%20PDU%20分片/通用块传输（GBT）与超大%20PDU%20分片.html)
- [SCHC 分片与重组引擎](传输层实现/通用块传输（GBT）与超大%20PDU%20分片/SCHC%20分片与重组引擎.html)
- [SCHC LPWAN 适配层与头部压缩](传输层实现/SCHC%20LPWAN%20适配层与头部压缩.html)
- [SCHC 设备与网关端点](传输层实现/SCHC%20设备与网关端点.html)

### 安全机制（认证 / 加密 / 密钥 / 防重放）
- [安全机制总览](安全机制/安全机制.html)
- [认证机制详解（LLS / HLS 3–7）](安全机制/认证机制详解.html)
- [加密算法配置（GLO/GED/DED · ECDSA）](安全机制/加密算法配置/加密算法配置.html)
- [帧计数器防重放保护](安全机制/帧计数器防重放保护.html)
- [密钥管理](安全机制/密钥管理.html)

### 服务端开发（DlmsServer / 系统类 / 访问控制）
- [服务器搭建指南](服务端开发/服务器搭建指南.html)
- [服务器系统类实现](服务端开发/服务器系统类实现.html)
- [按客户端访问控制（Per-Client ACL）](服务端开发/COSEM%20对象实现/按客户端访问控制（Per-Client%20ACL）/按客户端访问控制（Per-Client%20ACL）.html)
- [DLMS 服务器推送与未请求数据通知](服务端开发/DLMS%20服务器推送与未请求数据通知.html)

### 其他主题
- [数据转换和序列化（A-XDR）](数据转换和序列化/数据转换和序列化.html)
- [扩展开发（拦截器 / 自定义会话层）](扩展开发/扩展开发.html)
- [测试策略（tshark / Gurux 互操作）](测试策略/测试策略.html)
- [API 参考文档](API%20参考文档/API%20参考文档.html)
- [错误处理和调试](错误处理和调试.html) · [迁移指南](迁移指南.html) · [快速开始](快速开始.html)
- [部署和运维（含 GitHub Actions CI 流水线）](部署和运维/部署和运维.html) · [CI 流水线详解](部署和运维/GitHub%20Actions%20CI%20流水线.html)
- [协议合规矩阵与里程碑追踪](协议合规矩阵与里程碑追踪.html)

