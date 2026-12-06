# 设计方案

四个工业调试软件的 SQLite v1.6.0 数据存储、日志、原始报文与通信诊断设计规范。

> 本仓库保存的是设计方案与技术评审文档，不代表相关功能已经在四个软件中完成实现或通过压力验收。

## 适用项目

- Modbus AI Studio
- OPC UA AI Studio
- S7 AI Studio
- CommBox / VirtualCOM

## 设计文档

| 文档 | 版本 | 说明 |
|---|---|---|
| [SQLite 统一数据库设计报告](docs/database/SQLite统一数据库设计报告-v1.6.0-r2.1.md) | v1.6.0-r2.1 | 存储内核、数据表、索引、写入、原始文件一致性、分卷归档、恢复及压力验收 |
| [工业调试软件日志与原始报文设计报告](docs/logging/工业调试软件日志与原始报文设计报告-v1.0.2.md) | v1.0.2 | 四软件独立日志分类、原始报文格式、TCP 抓包、异常响应和诊断包 |
| [Modbus AI Studio 产品与技术设计方案](docs/modbus-ai-studio/product-design-v2.8.0.md) | v2.8.0 | 现有功能盘点、总体架构、SQLite v1.6.0 建设路线、平台差异和验收标准 |
| [OPC UA AI Studio 产品与技术设计方案](docs/opcua-ai-studio/product-design-v1.1.2.md) | 文档 v1.0.2 / 产品基线 v1.1.2 | 当前功能盘点、Endpoint/证书安全、节点浏览、点位读取与控制、紧凑 GUI、SQLite v1.6.0 差距、.uacap 多 Chunk、PCAPNG 和验收标准 |
| [S7 AI Studio 产品与技术设计方案](docs/s7-ai-studio/product-design-v1.6.0.md) | 文档 v1.0.0 / 产品基线 v1.6.0 | S7 当前功能盘点、经典 S7 TCP、PLC 系列兼容边界、点位控制、GUI、专属 SQLite 证据模型、EVR1、PCAPNG、诊断和发版验收 |

## OPC UA AI Studio 当前基线

- 产品正式版本：v1.1.2（2026-12-05）；当前 main 基线提交：75f3720。
- 正式 Release 提供 Windows x64 桌面包、CLI/模拟器工具包，以及 Linux amd64、arm64、loong64 包。
- Windows 主程序实际大小 29,395,456 字节，符合 30,000,000 字节上限。
- 当前已实现 Endpoint 发现、证书/安全配置、节点浏览、单点/批量/全量读取、质量筛选、CSV/viSCADA 属性表、单点写入确认和读回、轮询、记录、趋势、AI 诊断、CLI、模拟器和 Linux loopback Web。
- 当前通讯记录以服务级事件为主，不是 OPC UA 原始 TCP Chunk 或 PCAPNG；桌面/Web 使用 UnifiedRecorder，新版 CLI 的 -record 仍走旧 Recorder 格式，需单独统一。
- 完整 Volume manifest、WAL checkpoint 受阻恢复、gzip 封存、现场吞吐验收，以及 OPC UA 专属 .uacap/EVR1、多 Chunk 重组、PCAPNG 和故障自动捕获仍需实施。
- 保持主程序 30 MB 上限和“先做常用功能”的精简范围；Subscription、HistoryRead、方法调用、Pub/Sub、OPC Classic DA 等不预先开发。

## S7 AI Studio 当前基线

- 产品正式版本：v1.6.0（2026-12-05）。
- 当前正式 Release 提供 Windows 10/11 x64 和 Windows 7 SP1 x64 包。
- S7 当前已实现经典 S7 TCP 路线；PPI、OPC UA Client、S5 专用驱动等属于不同协议路线，不应与 OPC UA AI Studio 产品混淆。
- S7 专属原始报文表、EVR1/.s7raw、PCAPNG 索引和故障前后自动捕获，按 SQLite v1.6.0-r2.1 与日志报文 v1.0.2 规范继续实施。
- 系列档案不等于实机认证；PLC 型号、固件、通信模块和访问权限必须逐项验证。

## 核心原则

1. 公共 SQLite 存储内核统一，协议业务模型按软件独立设计。
2. 每个软件保留自己的原始报文格式与原始字节。
3. 原始报文与解析结果分离，解析失败不得破坏原始证据。
4. TCP 网络层抓包与协议应用层报文分别保存；串口保留原生 I/O 字节。
5. 原始段文件与 SQLite 索引必须具备批次对账、崩溃恢复和校验机制。
6. 设计完成、代码实施、压力测试和正式发布分别验收，不得混为一谈。

## 安全发布门禁（补充规范，待各产品验收）

- 数据库、WAL、归档与诊断包应默认仅授权当前用户或指定服务账户访问；共享目录需显式授权并验证权限。
- 敏感凭据不得明文持久化；原始报文默认不对外导出，导出前应确认范围、脱敏策略与接收方权限。
- 归档须定义保留期限、安全清理及必要的加密要求；不承诺普通文件删除等于介质安全擦除。
- 自动更新必须校验包完整性，发布者身份应使用独立签名信任链验证；压缩包应设置路径、类型及容量限制。
- 依赖漏洞、密钥泄漏、权限隔离和升级回归测试应有可复核的验收记录；未执行的检查不得标记为通过。

## 状态

- 设计文档：已整理并提交。
- 代码实施：各软件按各自设计方案分阶段实施，不以文档提交代表代码完成。
- 驱动兼容验证：待使用 modernc.org/sqlite v1.60.1 在目标平台实测。
- Windows / Linux 故障恢复与压力验收：按各产品验收计划执行。
- OPC UA v1.1.2、S7 v1.6.0：均已有正式 Release；各自专属原始证据体系仍需按对应设计方案实施和验收。

## 版本管理

设计文档采用独立版本号。修改设计时更新对应文档版本与修订记录；不得将设计文档版本误认为软件发布版本。
