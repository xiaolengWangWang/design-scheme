# OPC UA AI Studio 产品与技术设计方案

> **文档版本：v1.1.0**
> **产品基线：OPC UA AI Studio v1.2.0**
> **产品仓库：`xiaolengWangWang/opcua-ai-studio`**
> **设计仓库：`xiaolengWangWang/design-scheme`**
> **范围：产品定位、协议与安全边界、Windows 桌面与 Linux Web 工作台、SQLite v1.6.0 架构、`.uacap` 原始 Chunk 与演进路线**

本文档描述 OPC UA AI Studio 的产品边界、核心功能、协议与安全架构、桌面/Web 交互规范、SQLite v1.6.0 存储设计及后续演进路线。

---

## 1. 产品定位与设计约束

### 1.1 产品定位

OPC UA AI Studio 面向工业现场工程师、设备调试与数据对接人员，定位为**轻量 OPC UA 客户端调试工具**，覆盖服务器发现、Endpoint 与证书安全配置、节点浏览、单点/批量/全量读取、质量筛选、单点控制验证、通讯记录与 AI 辅助诊断。

### 1.2 核心设计约束

| 约束 | 设计要求 |
| :--- | :--- |
| **主程序体积** | Windows 单文件 `OPCUAAIStudio.exe` 控制在 `30,000,000` 字节以内（v1.2.0 实际为 `29,460,480` 字节） |
| **紧凑工作区** | 保留单工作区紧凑布局，高频操作（连接、单点/批量读取、轮询、结果表、点位控制）留在主界面，低频工具收纳至菜单与弹窗 |
| **精简范围** | 聚焦常用客户端调试流程，不预先开发 Subscription/Publish、HistoryRead、方法调用、复杂结构编辑、NodeSet 模型图、Pub/Sub、OPC Classic DA 等重型模块 |
| **写入安全** | 默认只读；单点写入需显式授权、连接代次校验、显式类型与独立读回；结果不确定不自动重发 |
| **数据分层** | 区分 OPC 原始 StatusCode 与客户端执行状态；区分服务级事件记录与线缆原始 Chunk / PCAPNG |
| **旧库隔离** | 新建 SQLite v1.6.0 独立事件卷，保留旧 `packets.sqlite3` 原样，不在启动时原地改表 |

---

## 2. v1.2.0 产品基线与技术栈

### 2.1 技术栈与发行形态

| 项目 | 方案 |
| :--- | :--- |
| **核心技术栈** | Go + `github.com/gopcua/opcua` + `fyne.io/fyne/v2` + `modernc.org/sqlite` |
| **Windows x64** | 桌面单文件 EXE（`29,460,480` 字节）、完整 ZIP、CLI/模拟器工具包（`opcua-tools`） |
| **Linux（amd64 / arm64 / loong64）** | 单文件本机 Web 工作台（默认监听 `127.0.0.1:8787`，支持 `-port 0`、`-no-browser` 与 SSH 端口转发）、CLI、模拟器 |
| **记录目录** | Windows `%AppData%/OPCUAAIStudio/records`；Linux `$XDG_CONFIG_HOME/OPCUAAIStudio/records`（默认 `~/.config/OPCUAAIStudio/records`） |

### 2.2 v1.2.0 核心更新

- **银河麒麟与 Linux Web 工作台全面对齐桌面版**：
  - 按桌面版「文件、连接、读取、筛选、视图、工具、主题、帮助」重组菜单；适配 1366×768 至 360×320 小屏，支持收起采集参数与弹窗内滚动。
  - 状态同步自动恢复缺失的点位计数，避免旧页面空对象报错；服务器连接状态与页面同步状态分离显示。
  - 支持「文件 › 新建窗口」并发连接不同服务器（最多 8 个独立窗口，各自维护独立连接、轮询任务与记录目录）；支持在「管理独立窗口」中重新打开或结束任务，关闭浏览器标签页保留后台任务。
  - 补齐单点/批量输入保留、viSCADA 属性标识验证与导入导出、节点搜索多选、基准点位、表格/树状/卡片/趋势四视图、连接记录/历史日志/通讯报文耗时/失败批次证据查看及 AI 诊断预览确认后发送 DeepSeek。
- **SQLite 批量事务写入优化**：在现有事务中批量写入同一会话的连续报文，按事件 ID 关联原始载荷，保持原有表结构、事务提交与故障恢复机制。

---

## 3. 核心功能设计

### 3.1 连接与安全配置

- **Endpoint 与策略**：校验 `opc.tcp://host:port[/path]`（禁止 URL 携带凭据/Query/Fragment）；支持 `None`、`Basic256Sha256`、`Aes128_Sha256_RsaOaep`、`Aes256_Sha256_RsaPss` 及 `None / Sign / SignAndEncrypt` 消息安全模式。
- **认证与证书**：支持 `Anonymous` 与 `Username`（密码不可脱离用户名单独填写）；加密模式需提供客户端 PEM 证书、未加密 RSA PEM 私钥及可信服务器证书（按完整 DER 字节精确比对）；禁止失败后自动安全降级或自动信任新证书。
- **辅助能力**：服务器信息与 NamespaceArray 查看、连接历史、连接数测试（Web 版限本机演示最多 10 个临时会话）与本机网段常用端口发现（4840、4841、4862、4890、48010、49320、53530、62541，自动跳过常见 VPN/虚拟网卡）。

### 3.2 节点浏览、读取与质量模型

- **节点浏览**：支持层级引用（`HierarchicalReferences`）逐层与多父节点浏览、`ContinuationPoint` 分页及取消释放、规范化 NodeID 去重防循环、按命名空间/名称/BrowseName 搜索；全量遍历设硬上限（60,000 变量 / 100,000 节点），达上限明确标记范围不完整。
- **单点 / 批量 / 全量读取**：支持同时读取 `Value`、`DataType`、`UserAccessLevel`，保留 `SourceTimestamp`、`ServerTimestamp` 与客户端接收时间；批量调度按初始 100 点动态调整至最高 5,000 点（单次底层上限 10,000 点、消息预算 512 KiB、默认间隔 20 ms）；支持轮询与原位自动刷新高亮变化值。
- **双维度状态**：
  - **OPC 质量**：`GOOD`、`BAD`、`UNCERTAIN`、`UNKNOWN`（保留完整 32 位 StatusCode）。
  - **客户端执行状态**：`READ`、`REQUEST_FAILED`、`PARSE_FAILED`、`TYPE_MISMATCH`、`NOT_READ`。
- **数据类型**：支持 `Boolean`、`SByte`、`Byte`、`Int16`、`UInt16`、`Int32`、`UInt32`、`Int64`、`UInt64`、`Float`、`Double`、`String`、`DateTime`、`ByteString`；64 位整数以十进制字符串表示防精度丢失；NodeID 支持 `i/s/g/b` 及中文/空格/逗号，仅在前缀规范化全角符号。
- **筛选、导出与 viSCADA 对接**：支持按质量、不存在节点、可写点、中文 NodeID、请求/解析失败与未读取筛选；支持表格/树状/卡片/趋势四视图、冻结快照 CSV 导出（UTF-8 BOM）及 viSCADA 属性标识校验与导入导出。

### 3.3 写入控制与连接调度

- **单点写入流程**：打开独立写入弹窗（绑定完整 NodeID、Endpoint 与连接代次）→ 显式选择类型并填值 → 勾选「允许写入」→ 服务层校验授权与代次 → 发送单次 Write → 区分 `CONFIRMED` / `REJECTED` / `UNKNOWN` → 服务端确认后执行独立 Read 回读比对 → 提交后清除授权。连接变化时旧确认立即失效，`UNKNOWN` 禁止自动重发。
- **连接调度与重连**：单会话通过统一 gate 串行操作；心跳每 5 秒检查，连续 2 次无响应触发重连（退避 2s→30s）；重连后校验 `NamespaceArray`，变化时清除旧点位要求重新浏览；仅恢复只读轮询，不恢复写入意图。

### 3.4 桌面 GUI、Linux Web 与 CLI

- **主题系统**：内置 6 套主题（工业蓝、雾霭蓝、鼠尾草绿、暖砂米色、淡雅薰衣草、柔夜石墨）；状态同时使用颜色与文字标识，筛选/排序后操作严格绑定 NodeID 而非显示行号。
- **Linux Web 安全边界**：默认仅监听回环地址，API 严格校验 JSON 结构（拒绝未知字段与跨来源请求并限制请求体大小）；对外远程暴露需另行配置认证与 TLS。
- **CLI（`opcua-cli`）与模拟器**：支持 Endpoint 发现、Browse、Read、显式 `-allow-write` 写入与 JSON 输出（退出码 0 成功 / 1 运行失败 / 2 参数或未授权）；内置本机演示与 50,000 变量大规模模拟器。当前 CLI `-record` 仍走旧 `Recorder` 格式（`packets.sqlite3`），后续统一接入 `UnifiedRecorder`。

---

## 4. SQLite v1.6.0 存储与 OPC UA 专属证据设计

### 4.1 当前统一存储实现（`UnifiedRecorder`）

Windows 桌面与 Linux Web 已落地 `UnifiedRecorder`，基于纯 Go `modernc.org/sqlite`：

- **核心表与视图**：`schema_migrations`、`volume_meta`、`sessions`、`events`、`event_payloads`、`series`、`samples`（STRICT 表、外键、FTS5 全文检索、管理视图 `v_events_readable` / `v_session_stats` / `v_recent_errors`）。
- **并发与可靠性**：单写连接池 + 有界只读池（桌面 `min(4, CPU)`，Web `min(8, CPU)`，`mode=ro`、`query_only=ON`）；4096 异步队列、100 条/150 ms 批量事务提交（v1.2.0 支持同会话连续报文批写并按事件 ID 关联载荷）；`BUSY/LOCKED` 有限退避重试；失败批次保留；COMMIT 不确定标记 `outcome_unknown` 不自动重放；跨进程租约保护；本地 `.ai.json` 脱敏诊断包（默认 100,000 字节上限）。
- **当前边界**：`events` 记录服务级操作（`GET_ENDPOINTS`、`CONNECT`、`DISCONNECT`、`READ`、`WRITE`、`BROWSE`），尚非线缆原始 Chunk 或 PCAPNG；完整 Volume manifest、WAL checkpoint 受阻恢复、完整 Volume gzip 封存及 CLI 记录器统一仍待补齐。

### 4.2 OPC UA 专属原始证据目标模型（对齐 SQLite v1.6.0-r2.1）

- **专属日志类别**：`ENDPOINT`、`TCP`、`CHANNEL`、`SESSION`、`NODE`、`SUBSCRIPTION`、`PUBLISH`、`SERVICE`、`STATUS`、`SECURITY`、`RECONNECT`、`CAPTURE`；高频采集不逐点写 INFO 日志。
- **专属错误码**：`OPCUA_ENDPOINT_UNAVAILABLE`、`OPCUA_TCP_CONNECT_FAILED`、`OPCUA_CHANNEL_OPEN_FAILED`、`OPCUA_SESSION_CREATE_FAILED`、`OPCUA_SESSION_ACTIVATE_FAILED`、`OPCUA_BAD_NODE_ID`、`OPCUA_SUBSCRIPTION_FAILED`、`OPCUA_PUBLISH_TIMEOUT`、`OPCUA_BAD_STATUS`、`OPCUA_SERVICE_FAULT`、`OPCUA_CERTIFICATE_INVALID`、`OPCUA_DECODE_FAILED`（保留原始 32 位 StatusCode）。
- **专属表**：`opcua_capture_files`、`opcua_write_batches`、`opcua_raw_chunks`、`opcua_reassembled_messages`、`opcua_decoded_messages`（按 `parser_version` 版本化）、`opcua_logs`、`opcua_errors`、`opcua_pcap_files`、`opcua_tcp_connections`、`opcua_tcp_packets`、`capture_runs`、`capture_windows`、`capture_gaps`、`evidence_integrity_issues`。
- **`.uacap` 原始段文件与多 Chunk 重组**：
  - 扩展名 `.uacap`，产品 magic `UACAP\0\0\0`（`product_id = 2`），72 字节文件头 + 88 字节 EVR1 头 + 原始 OPC UA TCP Chunk（HEL/ACK/ERR/OPN/MSG/CLO，加密消息原样保留密文）+ 12 字节尾；`record_len = raw_len + 100`、`file_offset = record_offset + 88`；文件状态 `0=ACTIVE`、`1=SEALING`、`2=SEALED`、`3=VERIFIED`、`4=QUARANTINED`。
  - 多 Chunk 重组区分 `C`(Continue)、`F`(Final)、`A`(Abort)，按 `Connection UID + Direction + SecureChannelId + TokenId + SequenceNumber + RequestId` 关联，重组结果为派生数据不覆盖原始 Chunk。
- **一致性与归档**：遵循 `QUEUED` → 文件 `Sync()`（`FILE_SYNCED`）→ SQLite 单事务索引（`INDEXED`）→ 交叉校验（`VERIFIED`）；索引失败立即冻结当前段待恢复对账；PCAPNG 保持标准 block 格式独立登记；完整 Volume 归档须打包 `index.sqlite` + 全部 `.uacap` + 全部 PCAPNG + `manifest.json` + `checksums.sha256`（存在已登记原始段时拒绝仅压缩 SQLite 的 fail-closed 保护）。

---

## 5. AI 诊断与安全隐私边界

- **桌面/Web AI 助手**：支持会话输入或 `DEEPSEEK_API_KEY` 环境变量；冻结证据并在发送前展示完整预览，经用户确认后发送 DeepSeek；仅输出只读摘要、观察与检查建议，不执行读写或方法调用。
- **本地 `.ai.json` 诊断包**：只读参数化汇总统计，默认剔除 Endpoint 地址与原始载荷，限制 UTF-8 字节上限并在超限时标注截断原因。
- **凭据与数据保护**：密码、私钥、Token 与 API Key 不写入普通日志、连接配置导出或默认诊断包；原始 Chunk/PCAPNG 导出需用户显式勾选，脱敏副本作为独立派生文件生成，不改写原始证据。

---

## 6. 演进路线

| 阶段 | 重点建设内容 |
| :--- | :--- |
| **P0：Volume 完整生命周期** | 补齐 `sessions.total_events / error_events` 字段对齐、活跃 Volume manifest、切卷状态机、WAL 受阻恢复、完整 Volume gzip 封存与恢复（保留 10 份归档 / 3 份解压缓存） |
| **P1：统一三端记录器** | 将 `opcua-cli -record` 切换至 `UnifiedRecorder`，与桌面/Web 共享统一事件模型，旧 `packets.sqlite3` 保持只读隔离 |
| **P1：OPC UA 专属 `.uacap` 证据** | 捕获 UACP 原始 Chunk、落地 `.uacap` EVR1 写入器与 `opcua_raw_chunks` / 多 Chunk 重组 / 版本化解码表 |
| **P1：PCAPNG 与诊断视图** | 建立 `opcua_pcap_files` / TCP 索引、RING/ERROR_AUTO 故障前后窗口（30s/10s）、Capture Gap 统计，在现有「通讯与日志」弹窗内扩展 Chunk/重组/TCP 详情视图（保持 30 MB 上限） |
| **P2：按需扩展** | 视明确需求独立扩展 Subscription/Publish、HistoryRead、方法调用、复杂结构编辑、NodeSet 模型与证书链/CRL/ECC |

---

## 7. 参考文档

1. [SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)
2. [工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)
3. [OPC UA AI Studio v1.2.0 Release](https://github.com/xiaolengWangWang/opcua-ai-studio/releases/tag/v1.2.0)
4. [OPC UA AI Studio README](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/README.md)

---

## 8. 修订记录

| 版本 | 日期 | 修订内容 |
| :--- | :--- | :--- |
| v1.1.0 | 2026-12-16 | 同步产品基线至 v1.2.0（银河麒麟与 Linux Web 工作台菜单对齐、最多 8 个独立窗口、SQLite 同会话批写优化）；精简结构并移除审核与验收章节 |
| v1.0.2 | 2026-12-06 | 对齐 SQLite v1.6.0-r2.1 文件与归档模型 |
| v1.0.1 | 2026-12-06 | 补充 CLI `-record` 记录器差异与统一计划 |
| v1.0.0 | 2026-12-06 | 首次建立 OPC UA AI Studio 产品与技术设计方案（基线 v1.1.2） |
