# OPC UA AI Studio 产品与技术设计方案

> **文档版本：v1.3.0**
> **产品基线：OPC UA AI Studio v1.2.0**
> **软件仓库：`xiaolengWangWang/opcua-ai-studio`**
> **设计归档仓库：`xiaolengWangWang/design-scheme`**
> **范围：产品定位、版本基线、协议与安全边界、诊断联动工作台（双维度质量快照对比、32 位 StatusCode 规则预判、只读 AI 证据包与 30 MB 体积守卫）、真实包架构与模块边界、SQLite v1.6.0 与 `.uacap` 多 Chunk 证据衔接、跨平台交付、安全更新与演进路线**

本文档统一定义 OPC UA AI Studio 的产品边界、核心功能、协议与安全配置、诊断联动工作台规范、真实代码分层与模块职责、SQLite v1.6.0 与 `.uacap` 证据模型、跨平台形态差异及后续演进路线。

---

## 1. 产品定位与设计约束

### 1.1 产品定位

OPC UA AI Studio 面向工业现场工程师、设备调试与数据对接人员，定位为**轻量 OPC UA 客户端调试工具**，覆盖服务器发现、Endpoint 与证书安全配置、节点浏览、单点/批量/全量读取、质量筛选、单点控制验证、通讯记录与只读 AI 辅助诊断。

### 1.2 核心设计约束与非目标

| 约束 | 设计要求 |
| :--- | :--- |
| **主程序体积** | Windows 单文件 `OPCUAAIStudio.exe` 严格控制在 `30,000,000` 字节以内（v1.2.0 实际为 `29,460,480` 字节） |
| **紧凑工作区** | 保留单工作区紧凑布局，高频操作（连接、单点/批量读取、轮询、结果表、点位控制）留在主界面，低频工具收纳至菜单与弹窗 |
| **精简范围（非目标）** | 聚焦常用客户端调试流程，不预先开发 Subscription/Publish、HistoryRead、方法调用、复杂结构编辑、NodeSet 模型图、Pub/Sub、OPC Classic DA 等重型模块 |
| **写入安全** | 默认只读；单点写入需显式授权、连接代次校验、显式类型与独立读回；结果不确定（`UNKNOWN`）禁止自动重发 |
| **数据分层** | 区分 OPC 原始 StatusCode 与客户端执行状态；区分服务级事件记录与线缆原始 Chunk / PCAPNG |
| **旧库隔离** | 新建 SQLite v1.6.0 独立事件卷，保留旧 `packets.sqlite3` 原样，不在启动时原地改表 |

---

## 2. v1.2.0 产品基线与技术栈

### 2.1 技术栈与记录目录

- **核心技术栈**：Go + `github.com/gopcua/opcua` + `fyne.io/fyne/v2` + 纯 Go `modernc.org/sqlite v1.60.1`。
- **记录目录**：Windows `%AppData%/OPCUAAIStudio/records`；Linux `$XDG_CONFIG_HOME/OPCUAAIStudio/records`（默认 `~/.config/OPCUAAIStudio/records`）。

### 2.2 v1.2.0 核心更新

- **银河麒麟与 Linux Web 工作台全面对齐桌面版**：
  - 按桌面版「文件、连接、读取、筛选、视图、工具、主题、帮助」重组菜单；适配 `1366×768` 至 `360×320` 七种视口尺寸，支持收起采集参数与弹窗内滚动。
  - 状态同步自动恢复缺失的点位计数，避免旧页面空对象报错；服务器连接状态与页面同步状态分离显示。
  - 支持「文件 › 新建窗口」并发连接不同服务器（最多 8 个独立窗口，各自维护独立连接、轮询任务与记录目录）；支持在「管理独立窗口」中重新打开或结束任务，直接关闭浏览器标签页保留后台任务。
  - 补齐单点/批量输入保留、viSCADA 属性标识验证与导入导出、节点搜索多选、基准点位、表格/树状/卡片/趋势四视图、连接记录/历史日志/通讯报文耗时/失败批次证据查看及 AI 诊断预览确认后发送 DeepSeek。
- **SQLite 同会话批写优化**：在现有事务中批量写入同一会话的连续报文，按事件 ID 关联原始载荷，保持原有表结构、事务提交与故障恢复机制。

---

## 3. 核心功能与协议设计

### 3.1 连接与安全配置

- **Endpoint 与安全策略**：校验 `opc.tcp://host:port[/path]`（禁止 URL 携带凭据/Query/Fragment）；支持 `None`、`Basic256Sha256`、`Aes128_Sha256_RsaOaep`、`Aes256_Sha256_RsaPss` 及 `None / Sign / SignAndEncrypt` 消息安全模式。
- **认证与证书校验**：支持 `Anonymous` 与 `Username`（密码不可脱离用户名单独填写）；加密模式需提供客户端 PEM 证书、未加密 RSA PEM 私钥及可信服务器证书（按完整 DER 字节精确比对）；禁止失败后自动安全降级或自动信任新证书。
- **辅助探测**：支持服务器信息与 `NamespaceArray` 查看、连接历史、连接数测试（Web 版限本机演示最多 10 个临时会话）与本机网段常用端口发现（4840、4841、4862、4890、48010、49320、53530、62541，自动跳过常见 VPN/虚拟网卡）。

### 3.2 节点浏览、读取、质量模型与 viSCADA 对接

- **节点浏览**：支持层级引用（`HierarchicalReferences`）逐层与多父节点浏览、`ContinuationPoint` 分页及取消释放、规范化 NodeID 去重防循环、按命名空间/名称/BrowseName 搜索；全量遍历设硬上限（60,000 变量 / 100,000 节点），达上限明确标记范围不完整。
- **单点 / 批量 / 全量读取**：支持同时读取 `Value`、`DataType`、`UserAccessLevel`，保留 `SourceTimestamp`、`ServerTimestamp` 与客户端接收时间；批量调度按初始 100 点动态调整至最高 5,000 点（单次底层上限 10,000 点、消息预算 512 KiB、默认间隔 20 ms）；支持轮询与原位自动刷新高亮变化值。
- **双维度状态与数据类型**：
  - **OPC 质量**：`GOOD`、`BAD`、`UNCERTAIN`、`UNKNOWN`（保留完整 32 位 StatusCode）。
  - **客户端执行状态**：`READ`、`REQUEST_FAILED`、`PARSE_FAILED`、`TYPE_MISMATCH`、`NOT_READ`。
  - 支持 `Boolean`、`SByte`、`Byte`、`Int16`、`UInt16`、`Int32`、`UInt32`、`Int64`、`UInt64`、`Float`、`Double`、`String`、`DateTime`、`ByteString`；64 位整数以十进制字符串表示防精度丢失；NodeID 支持 `i/s/g/b` 及中文/空格/逗号，仅在前缀规范化全角符号。
- **筛选、导出与 viSCADA（`internal/viscada`）**：支持按质量、不存在节点、可写点、中文 NodeID、请求/解析失败与未读取筛选；支持表格/树状/卡片/趋势四视图、冻结快照 CSV 导出（UTF-8 BOM）及 viSCADA 属性标识推导、校验与导入导出。

### 3.3 写入控制、调度重连与界面主题

- **单点写入流程**：打开独立写入弹窗（绑定完整 NodeID、Endpoint 与连接代次）→ 显式选择类型并填值 → 勾选「允许写入」→ 服务层校验授权与代次 → 发送单次 Write → 区分 `CONFIRMED` / `REJECTED` / `UNKNOWN` → 服务端确认后执行独立 Read 回读比对 → 提交后清除授权。连接变化时旧确认立即失效，`UNKNOWN` 禁止自动重发。
- **连接调度与自动重连**：单会话通过统一 gate 串行操作；心跳每 5 秒检查，连续 2 次无响应触发重连（退避 `2s → 30s`）；重连后校验 `NamespaceArray`，变化时清除旧点位要求重新浏览；仅恢复只读轮询，不恢复写入意图。
- **主题与交互**：内置 6 套主题（工业蓝、雾霭蓝、鼠尾草绿、暖砂米色、淡雅薰衣草、柔夜石墨）；状态同时使用颜色与文字标识，筛选/排序后操作严格绑定 NodeID 而非显示行号。

### 3.4 诊断联动工作台（双维度质量快照对比、StatusCode 规则与 30 MB 体积守卫）

对齐 `modbus-ai-studio v2.8.12` 的「纯 Go 核心 + 单视图联动 + 250 ms 节流」思路，在严守 `OPCUAAIStudio.exe <= 30,000,000` 字节上限、不引入额外依赖与保留紧凑单工作区的前提下，建立面向 OPC UA 双维度状态与 `NamespaceArray` 约束的诊断联动工作台：

#### 3.4.1 模块拆分与 30 MB 体积守卫

| 模块路径 | 层级 | 核心职责 | 对齐现有模块 |
| :--- | :--- | :--- | :--- |
| `internal/diagnosis/opcua_change.go` | 纯 Go 引擎 | 原位轮询值/质量变化追踪、3 秒线性衰减、500 条环形缓冲与会话/代次隔离 | 复用 `internal/device` 双维度状态 |
| `internal/diagnosis/opcua_snapshot.go` | 纯 Go 引擎 | 双维度质量快照抓取、基准置顶锁定、Diff 对比与 UTF-8 BOM CSV 导出（64 位整数保留十进制字符串） | 复用 `internal/viscada` 标识与导出规范 |
| `internal/diagnosis/opcua_rules.go` | 纯 Go 引擎 | 确定性 OPC UA 规则预判（32 位 `StatusCode`、安全策略/证书拒绝、重连后 `NamespaceArray` 漂移、写入 `CONFIRMED/REJECTED/UNKNOWN` 与读回失配） | 扩展 `internal/service` 诊断分类 |
| `internal/diagnosis/opcua_bundle.go` | 纯 Go 引擎 | 打包冻结证据（`session_uid`、代次、双维度状态、最近事件与 `.ai.json` 脱敏摘要），供预览确认后送 DeepSeek | 复用 `internal/ai` 与 `UnifiedRecorder` |
| `internal/ui/opcua_workbench.go` | Fyne / Web 适配 | 桌面端扩展现有「通讯与日志」弹窗内的单一「诊断联动」视图（`规则预判` / `快照对比` / `AI 证据包`）；Web 端复用同款纯 Go 引擎 JSON 载荷 | 保持单工作区紧凑布局，不新增常驻侧栏 |

- **30 MB 体积守卫**：严禁引入额外图表库、重型 JSON/Schema 校验包或内嵌字体/图标；每次合入后实测最终写入图标与 PE `VERSIONINFO` 的 `OPCUAAIStudio.exe` 字节数须 `<= 30,000,000` 字节，增量超 200 KB 时优先裁剪冗余字符串或合并共享格式化辅助函数。

#### 3.4.2 稳定点位键与双维度快照模型

- **点位身份（`OPCUAPointKey`）**：以 `EndpointID` + `NamespaceURI` + `IdentifierType` + `IdentifierValue` 作为跨重连/跨快照对比主键，**不以临时 `ns=2` 索引单独合并**；`DisplayName` / `BrowseName` 仅作展示。
- **双维度快照条目**：同时冻结 **OPC 质量**（`GOOD` / `BAD` / `UNCERTAIN` / `UNKNOWN` + 完整 32 位 `StatusCode`）与 **客户端执行状态**（`READ` / `REQUEST_FAILED` / `PARSE_FAILED` / `TYPE_MISMATCH` / `NOT_READ`），以及 `SourceTimestamp`、`ServerTimestamp`、`UserAccessLevel`。
- **Diff 判定规则**：输出 `DiffModified`、`DiffQualityShift`、`DiffNamespaceDrift`（重连后 `NamespaceArray` 变更导致旧映射失效时强制提示重新 Browse，不静默覆盖旧点位）；筛选、排序与控制联动严格绑定 `OPCUAPointKey` 与连接代次，禁止使用显示行号。

#### 3.4.3 确定性规则引擎与只读 AI 证据包

| 规则 ID | 触发条件 | 诊断结论与安全边界 |
| :--- | :--- | :--- |
| `OPCUA_STATUS_BAD_CODE` | 收到非 Good 32 位 `StatusCode`（如 `BadNodeIdUnknown`、`BadSecurityChecksFailed`） | 保留完整 32 位十六进制/名称，**不降级为通用“读取失败”** |
| `OPCUA_CERT_POLICY_REJECT` | 证书 DER 不匹配、策略/模式与 Endpoint 冲突 | 核对可信证书与安全配置；明确禁止自动信任新证书或降级 `None`/匿名 |
| `OPCUA_NS_ARRAY_DRIFT` | 重连后 `NamespaceArray` 变更导致旧 `NodeID` 失效 | 提示重新 Browse 确认节点，禁止跨服务器同名合并 |
| `OPCUA_WRITE_UNKNOWN_HOLD` | 单点写入返回 `UNKNOWN` 或独立读回不一致 | 关联同一连接代次与操作记录，**强制禁止自动重发写入** |
| `OPCUA_BATCH_PARTIAL_GAP` | 大批次读取出现部分 `NOT_READ` / 超时 / 队列拒收 | 标注批次非原子快照与采样时间跨度，禁止把部分成功外推为全量 `GOOD` |

- **只读 AI 证据包**：对齐 `UnifiedRecorder` 本地 `.ai.json` 边界，默认剔除 Endpoint 地址、密码、私钥、Token 与原始 payload BLOB，64 位整数序列化为十进制字符串；桌面端发送 DeepSeek 前须经完整预览与证据编号引用校验；Linux Web 端仅复用同套只读快照/规则 JSON 输出，不暴露桌面 AI 接口。

#### 3.4.4 交互布局、性能节流与 P0/P1/P2 路线

- **单视图与节流**：桌面端在现有「通讯与日志」弹窗内挂单一「诊断联动」视图（`规则预判` / `快照对比` / `AI 证据包`）；轮询仅写内存并记脏，由单一 **250 ms** 节拍器批量刷新（≤ 4 FPS），高亮 3 秒衰减归零（`BAD` / `UNKNOWN` 常驻直至恢复）；快照上限 20 份（基准置顶锁定），弹窗关闭或切出 `快照对比` 时暂停 Diff 重算；UI 单测延续 `locked(...)` 与闭包外断言。
- **分期路线**：
  - **P0**：`opcua_change.go`、`opcua_snapshot.go`、单测与 `快照对比` 子视图（含 `DiffQualityShift` 与 UTF-8 BOM CSV）。
  - **P1**：`opcua_rules.go`、`opcua_bundle.go`、单测与 `规则预判 / AI 证据包` 子视图（对接 `NamespaceArray` 漂移与预览确认）。
  - **P2**：对齐 `opcua-cli` JSON 诊断输出；在完成 `.uacap` 多 Chunk 与 Volume manifest 验收后，将诊断锚点扩展至 `chunk_uid` / `packet_uid`（持续守住 30 MB EXE 上限）。

---

## 4. 总体技术架构与模块边界

### 4.1 分层架构

```text
OPC UA AI Studio
│
├── 产品入口（cmd/）
│   ├── cmd/opcua-ai       Windows x64 桌面单文件 EXE / 完整包
│   ├── cmd/opcua-web      Linux 本机 Web 工作台（amd64 / arm64 / loong64）
│   ├── cmd/opcua-cli      命令行工具（发现 / 浏览 / 读写 / JSON 输出）
│   └── cmd/opcua-sim      本机演示与 50,000 变量大规模模拟器
│
├── 交互与运维层（internal/）
│   ├── internal/ui        Windows 桌面紧凑工作台、六套主题、单视图诊断联动与弹窗管理
│   ├── internal/web       嵌入式 Web UI、七档小屏自适应、最多 8 独立窗口管理
│   ├── internal/cli       CLI 命令执行、-allow-write 授权与退出码控制
│   └── internal/update    更新下载校验、安装互斥锁（.opcua-update-lock）与 .old 回滚保护
│
├── 业务与协议层（internal/）
│   ├── internal/service   统一 Controller、单会话 gate 串行调度、重连与写入验证
│   ├── internal/opcua     gopcua 适配层（Endpoint / 安全策略 / 证书 / Browse / Read / Write）
│   ├── internal/device    通用点位、质量、数据类型与执行状态模型
│   ├── internal/diagnosis OPC UA 变化追踪、双维度快照 Diff、StatusCode 规则预判与只读 AI 证据包
│   ├── internal/viscada   viSCADA 属性标识推导、校验与属性表导入导出
│   ├── internal/ai        DeepSeek 只读诊断客户端、证据冻结与预览确认
│   └── internal/simulator 合成 OPC UA 演示与大规模压测服务器
│
└── 数据层（internal/）
    └── internal/recorder  UnifiedRecorder（SQLite v1.6.0）、异步写队列、只读池、跨进程租约、失败批次证据、归档缓存与 .ai.json 诊断包
```

### 4.2 核心模块职责与约束

| 模块 | 主要职责 | 架构约束 |
| :--- | :--- | :--- |
| `internal/opcua` | Endpoint 发现、安全策略与证书校验、Browse/Read/Write | 禁止失败后自动降级或自动信任新证书 |
| `internal/device` / `internal/viscada` | NodeID/类型/双维度状态模型与 viSCADA 属性表对接 | 纯 Go，不依赖 GUI |
| `internal/diagnosis` | 变化追踪、双维度快照 Diff、32 位 StatusCode 规则预判与 AI 证据包 | 纯 Go，零新依赖，守住 30 MB EXE 上限 |
| `internal/service` | 单会话操作门控、心跳重连、NamespaceArray 校验与写入验证 | 桌面与 Web 共用，不各自直建并发 Client |
| `internal/recorder` | `UnifiedRecorder`、单写/有界只读池、失败批次证据、租约与 `.ai.json` | 纯 Go `modernc.org/sqlite`，与旧 `packets.sqlite3` 隔离 |
| `internal/ai` | 证据冻结、发送前预览与 DeepSeek 只读诊断 | 仅输出只读建议，不具备设备写入权限 |
| `internal/update` | 更新校验、安装互斥锁、独立暂存解压与 `.old` 备份保护 | 严格校验 ZIP 条目，不破坏用户记录目录 |
| `internal/ui` / `internal/web` / `internal/cli` | 桌面 GUI、Linux 回环 Web 与命令行入口 | Windows 最终 EXE 严控 ≤ `30,000,000` 字节 |

---

## 5. SQLite v1.6.0 与原始证据衔接

通用建表 DDL、EVR1 字节封装（72 字节文件头 / 88 字节记录头 / 12 字节尾部）、PCAPNG 独立登记与崩溃对账协议以《[SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)》及《[工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)》为权威依据。

### 5.1 OPC UA 专属原始证据模型

- **专属日志类别**：`ENDPOINT`、`TCP`、`CHANNEL`、`SESSION`、`NODE`、`SUBSCRIPTION`、`PUBLISH`、`SERVICE`、`STATUS`、`SECURITY`、`RECONNECT`、`CAPTURE`；高频采集不逐点写 INFO 日志。
- **专属错误码**：覆盖 `OPCUA_ENDPOINT_UNAVAILABLE`、`OPCUA_TCP_CONNECT_FAILED`、`OPCUA_CHANNEL_OPEN_FAILED`、`OPCUA_SESSION_CREATE_FAILED`、`OPCUA_SESSION_ACTIVATE_FAILED`、`OPCUA_BAD_NODE_ID`、`OPCUA_SUBSCRIPTION_FAILED`、`OPCUA_PUBLISH_TIMEOUT`、`OPCUA_BAD_STATUS`、`OPCUA_SERVICE_FAULT`、`OPCUA_CERTIFICATE_INVALID`、`OPCUA_DECODE_FAILED`（保留原始 32 位 StatusCode）。
- **`.uacap` 原始段与多 Chunk 重组**：
  - 扩展名 `.uacap`，产品 magic `UACAP\0\0\0`（`product_id = 2`），保留原始 OPC UA TCP Chunk（`HEL` / `ACK` / `ERR` / `OPN` / `MSG` / `CLO`），加密消息原样保留密文。
  - 多 Chunk 重组区分 `C`（Continue）、`F`（Final）、`A`（Abort），按 `Connection UID + Direction + SecureChannelId + TokenId + SequenceNumber + RequestId` 关联，重组结果为派生数据不覆盖原始 Chunk。

### 5.2 已落地源码映射与待实施差距

| 能力域 | 已落地现状与源码模块（v1.2.0） | 待实施规范目标（对齐 r2.1） |
| :--- | :--- | :--- |
| **统一记录器与并发池** | `unified_recorder.go`、`schema_v16.go`、`write_queue.go`、`read_pool.go`、`driver_purego.go`：桌面/Web 已落地 `UnifiedRecorder`（`schema_migrations` / `volume_meta` / `sessions` / `events` / `event_payloads` / `series` / `samples`）、单写 + 有界只读池（桌面 `min(4, CPU)` / Web `min(8, CPU)`）、4096 队列与同会话批写优化 | 将 `opcua-cli -record` 从旧 `Recorder`（`packets.sqlite3`）切换至 `UnifiedRecorder`，旧库保持只读隔离 |
| **租约、失败批次与诊断包** | `lease*.go`、`failed_batch_evidence.go`、`failed_evidence_catalog.go`、`ai_diagnostic.go`、`archive.go`、`archive_cache.go`：已落地跨进程租约、失败批次证据目录与查看、COMMIT 不确定禁重放、本地 `.ai.json` 脱敏诊断包（默认 100,000 字节上限） | 补齐 `sessions.total_events / error_events` 对齐、活跃 Volume manifest、WAL 受阻恢复与完整 Volume gzip 封存（存在已登记原始段时拒绝仅压缩 SQLite 的 fail-closed 保护） |
| **`.uacap` 与 PCAPNG** | 当前 `events` 记录服务级操作（`GET_ENDPOINTS` / `CONNECT` / `DISCONNECT` / `READ` / `WRITE` / `BROWSE`），尚非线缆原始 Chunk 或 PCAPNG | 落地 `opcua_capture_files` / `opcua_write_batches` / `opcua_raw_chunks` / `opcua_reassembled_messages` / `opcua_decoded_messages`、`.uacap` EVR1 写入器、`opcua_pcap_files` / TCP 索引及故障窗口（30s/10s） |

---

## 6. 跨平台交付形态与差异矩阵

| 平台 | 正式发行资产（v1.2.0） | 核心能力与适配要点 | 差异与限制说明 |
| :--- | :--- | :--- | :--- |
| **Windows x64 桌面版** | `OPCUAAIStudio-1.2.0-Windows-x64.exe`（`29,460,480` 字节）<br>`OPCUAAIStudio-1.2.0-Windows-x64.zip` | 单工作区紧凑 GUI、6 套主题、多独立桌面窗口、viSCADA 对接、UnifiedRecorder、DeepSeek AI 助手、应用内安全更新 | 单文件 EXE 严控 ≤ 30 MB；功能全集基线 |
| **Linux 本机 Web** | `OPCUAAIStudio-1.2.0-linux-{amd64,arm64,loong64}.tar.gz` | 单文件本机服务（默认 `127.0.0.1:8787`，支持 `-port 0` / `-no-browser` / SSH 转发）、桌面同构菜单、七档小屏自适应、最多 8 独立后台窗口、四视图、失败批次查看与 AI 诊断 | 默认仅监听 loopback；连接数测试限本机演示最多 10 个临时会话；文件操作走浏览器上传下载；`loong64` 需 Linux 内核 ≥ 5.19 |
| **CLI / 模拟器** | `opcua-tools-1.2.0-Windows-x64.zip`（Linux 包内置） | `opcua-cli`（Endpoint 发现 / Browse / Read / `-allow-write` 写入 / JSON / 退出码 0/1/2）与 `opcua-sim`（本机演示与 50,000 变量压测） | 当前 CLI `-record` 仍走旧 `Recorder`（`packets.sqlite3`），待统一至 `UnifiedRecorder` |

---

## 7. 安全、隐私与软件内更新机制

- **协议与写入安全**：禁止连接失败后自动降级至 `None` 或匿名认证；固定比对服务器证书 DER 字节；单点写入须显式授权、绑定连接代次并独立读回，提交后清空授权，`UNKNOWN` 禁止自动重发。
- **Web 与凭据边界**：Linux Web 默认仅监听回环地址，API 严格校验 JSON 对象（拒绝未知字段、跨来源请求并限制请求体大小），对外暴露需另行配置认证与 TLS；密码、私钥、Token 与 API Key 不写入普通日志、连接配置导出或默认 `.ai.json` 诊断包；AI 助手发送前须经用户完整预览确认。
- **软件内安全更新（`internal/update`）**：下载前校验 `SHA-256` 与包大小边界；解压严格拦截路径穿越、符号链接、重复条目与不安全文件类型；安装采用 `.opcua-update-lock` 互斥锁与独立暂存目录，存在未恢复 `.old` 备份时拒绝覆盖，回滚失败保留现场状态，始终隔离用户记录目录。

---

## 8. 后续演进路线

| 阶段 | 重点建设内容 |
| :--- | :--- |
| **P0：Volume 完整生命周期与诊断底座** | 补齐 `sessions.total_events / error_events` 对齐、活跃 Volume manifest、切卷状态机、WAL 受阻恢复与完整 Volume gzip 封存恢复（保留 10 份归档 / 3 份解压缓存）；落地 `opcua_change.go` / `opcua_snapshot.go` 双维度快照与高亮底座 |
| **P1：统一三端记录器与规则联动** | 将 `opcua-cli -record` 切换至 `UnifiedRecorder`，与桌面/Web 共享统一事件模型，旧 `packets.sqlite3` 保持只读隔离；落地 `opcua_rules.go` / `opcua_bundle.go` 与单视图「诊断联动」 |
| **P1：OPC UA 专属 `.uacap` 证据** | 在 UACP 边界捕获原始 Chunk，落地 `.uacap` EVR1 写入器与 `opcua_raw_chunks` / 多 Chunk 重组 / 版本化解码表 |
| **P1：PCAPNG 与诊断视图** | 建立 `opcua_pcap_files` / TCP 索引、`RING / ERROR_AUTO` 故障前后窗口（30s/10s）与 Capture Gap 统计，在现有「通讯与日志」弹窗扩展详情视图（保持 30 MB 上限） |
| **P2：按需扩展** | 视明确需求独立扩展 Subscription/Publish、HistoryRead、方法调用、复杂结构编辑、NodeSet 模型与证书链/CRL/ECC；对齐 `opcua-cli` JSON 诊断输出 |

---

## 9. 参考文档与修订记录

### 9.1 参考文档

1. [SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)
2. [工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)
3. [OPC UA AI Studio 仓库 README](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/README.md)
4. [OPC UA AI Studio v1.2.0 Release](https://github.com/xiaolengWangWang/opcua-ai-studio/releases/tag/v1.2.0)

### 9.2 修订记录

| 文档版本 | 产品基线 | 日期 | 修订内容 |
| :--- | :--- | :--- | :--- |
| v1.3.0 | v1.2.0 | 2026-12-18 | 新增 3.4 节「诊断联动工作台（双维度质量快照对比、StatusCode 规则与 30 MB 体积守卫）」，同步第 4 节架构、第 8 节路线与 `README.md` |
| v1.2.0 | v1.2.0 | 2026-12-16 | 按四软件统一 9 节骨架重构；对照 `opcua-ai-studio` 真实源码补全第 4 节全量包架构、第 5 节 `UnifiedRecorder` 源码映射、第 6 节 v1.2.0 发行资产矩阵及第 7 节安全更新机制 |
| v1.1.0 | v1.2.0 | 2026-12-16 | 同步产品基线至 v1.2.0（银河麒麟与 Linux Web 工作台菜单对齐、最多 8 个独立窗口、SQLite 同会话批写优化） |
| v1.0.2 | v1.1.2 | 2026-12-06 | 对齐 SQLite v1.6.0-r2.1 文件与归档模型 |
| v1.0.1 | v1.1.2 | 2026-12-06 | 补充 CLI `-record` 记录器差异与统一计划 |
| v1.0.0 | v1.1.2 | 2026-12-06 | 首次建立 OPC UA AI Studio 产品与技术设计方案 |
