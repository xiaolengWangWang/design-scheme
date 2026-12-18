# S7 AI Studio 产品与技术设计方案

> **文档版本：v1.3.0**
> **产品基线：S7 AI Studio v1.6.3（含 main 最新低分辨率适配）**
> **软件仓库：`xiaolengWangWang/s7-ai-studio`**
> **设计归档仓库：`xiaolengWangWang/design-scheme`**
> **范围：产品定位、版本基线、经典 S7 TCP 与兼容配置、诊断联动工作台（DB/M/I/Q 快照对比、S7 规则预判、只读 AI 证据包与低分辨率单视图联动）、真实包架构与模块边界、SQLite v1.6.0 与 `.s7raw` 专属证据衔接、跨平台交付、安全更新与演进路线**

本文档统一定义 S7 AI Studio 的产品边界、核心功能、PLC 系列兼容配置、诊断联动工作台规范、真实代码架构与模块职责、SQLite v1.6.0 专属证据模型、跨平台交付形态、安全更新机制及后续演进路线。

---

## 1. 产品定位与设计约束

### 1.1 产品定位

S7 AI Studio 面向工业现场工程师，定位为**西门子 PLC 通信调试、点位读取、控制验证、协议报文分析与故障诊断工具**。核心工作流：

1. 选择 PLC 系列与通信方式，自动预填或自定义 IP、端口、Rack / Slot、TSAP 与 V 区映射参数。
2. 建立连接并查看 TCP、COTP、S7 PDU 分阶段协商结果。
3. 输入绝对地址或导入点表（含 viSCADA 属性标识），执行单次读取、批量读取或周期轮询。
4. 查看值、类型、质量、时间、期望值核对结果及原始通信报文（含 `wordLen` 解析）。
5. 双击有效数据行对允许写入的点位执行预览、二次确认、单次写入与 `0 / 200 / 1000 ms` 回读验证。
6. 按连接、请求、地址、PLC 错误码和时间线索定位故障并导出脱敏诊断包。

### 1.2 核心设计约束与非目标

- **聚焦调试工具**：不替代 TIA Portal / STEP 7 / LOGO! Soft Comfort；不提供 PLC 程序下载、在线编辑、编译或固件升级，不自动修改 PLC 访问保护或 PUT/GET 权限。
- **布局与交互稳定**：保持连接区、高频读取区、结果表、报文页、日志页与状态栏结构；结果表单击选择、双击有效数据行打开独立控制弹窗，低频能力收纳至菜单或弹窗。
- **事实与配置分离**：系列配置档案仅提供默认参数建议与一键恢复能力，不作为 PLC 身份识别依据；PPI、OPC UA、S5 等非经典 S7 协议采用独立驱动路线，不与经典 S7 TCP 混淆。
- **写入强约束**：默认只读；写入须经人工授权、连接代次校验与二次确认，禁止输入区（`I / PE`）写入，结果不确定（`UNKNOWN`）时禁止自动重发。

---

## 2. 版本基线与技术栈

### 2.1 当前版本基线（v1.6.3 + main 适配）

- **技术栈**：Go + `fyne.io/fyne/v2` + 纯 Go `modernc.org/sqlite v1.60.1`。
- **正式发行包（v1.6.3）**：`S7AIStudio-1.6.3-Windows-x64.zip`、`S7AIStudio-1.6.3-Windows7-x64.zip` 及 `S7AIStudio-1.6.3-SHA256SUMS.txt`。

### 2.2 v1.6.3 及最新 main 核心增强

- **兼容 S7-200 / 转换网关非标准 Setup 响应**：放宽 `S7 Setup Communication` 响应参数保留字节（偏移 `0x14` / `p.params[1]`）必须为 `0x00` 的校验，兼容部分 S7-200 以太网模块与转换网关返回 `0x01` 的场景。
- **支持 Telegraf 1.33.0 读取方式**：高级连接配置新增「读取方式」切换——默认 `兼容模式（BYTE，推荐）`，可切换 `Telegraf 方式（按类型 wordLen）`，按 Telegraf `v1.33.0` 映射发送 `BIT=0x01`、`BYTE=0x02`、`CHAR/STRING=0x03`、`WORD=0x04`、`INT=0x05`、`DWORD=0x06`、`DINT=0x07`、`REAL=0x08`；同步修正响应中 `0x06/0x07 (REAL)` 按字节长度解析，并在报文解析中展示 `wordLen` 名称。
- **按系列预填高级连接默认值**：按所选 PLC 系列自动预填 `Local / Remote TSAP`、`超时` 与 `V 映射 DB / 偏移`（如 `s7-200` 默认 `0x0100` / `10.02` / `DB1`，`s7-200-smart` 默认 `0x1000` / `0x0300` / `DB1`），并在弹窗内提供「恢复当前系列默认值」按钮。
- **银河麒麟低分辨率窗口与写入确认框适配（main `9156ae8`）**：Linux 启动时优先按主显示器尺寸与 Fyne 缩放限制窗口大小，无法获取时按 `800×600` 估算；主工作区支持双向滚动，长写入预览区独立滚动，完整保留确认、取消及写前校验流程。

---

## 3. 核心功能与协议设计

### 3.1 经典 S7 TCP 建连与系列兼容边界

```text
S7 AI Studio ──► TCP Connect (默认 102) ──► TPKT ──► COTP (CR/CC, TSAP) ──► S7 Setup Communication (PDU 协商) ──► S7 会话
```

| PLC 家族 | 默认参数建议与配置要点 |
| :--- | :--- |
| **S7-300** | 默认 Rack 0 / Slot 2（可覆盖） |
| **S7-1200 / S7-1200 G2 / S7-1500** | 默认 Rack 0 / Slot 1；受 PLC PUT/GET 权限与非优化 DB 配置约束 |
| **ET 200SP / ET 200pro / 软控制器** | 默认 Rack 0 / Slot 1，以运行时暴露的经典 S7 接口为准 |
| **S7-200 / S7-200 CN** | 默认 `Local TSAP 0x0100`、`Remote TSAP 10.02`、V 映射 `DB1`（支持网关非标准 Setup 响应）；PPI 列为后续独立驱动 |
| **S7-200 SMART** | 默认 `Local TSAP 0x1000`、`Remote TSAP 0x0300`、V 映射 `DB1` |
| **S7-200 SMART G2 / S7-400 / ET 200S / LOGO!** | 需按现场工程显式配置 Remote TSAP |
| **SIMATIC S5** | 规划独立 S5 / 网关驱动，不通过经典 S7 TCP 模拟 |
| **Generic S7 TCP** | 用户显式填写 TSAP 与映射参数 |

- 配置档案仅提供参数默认值与一键恢复能力，所有参数均可见、可覆盖、可导出，且不作为 PLC 身份识别依据。
- 后续扩展协议（PPI、OPC UA、专用网关、S5、S7 符号访问）各自作为独立驱动实现，不与经典 S7 TCP 混淆。

### 3.2 地址、数据类型与点表

- **绝对地址与 V/VM 映射**：支持 DB、M、I、Q 区（如 `DB1.DBX0.0`、`DB1.DBB0`、`DB1.DBW2`、`DB1.DBD4`、`MW10`、`I0.0`、`Q0.0`），校验 24 位地址范围与字节/位宽度；BOOL 按单位地址处理；V/VM 映射仅对适用系列生效，工作区与诊断同时保留原始 V 地址与解析后的 DB 地址。
- **viSCADA / Telegraf 属性标识**：支持 `X`(BOOL)、`B`(BYTE)、`C`(CHAR)、`W`(WORD)、`DW`(DWORD)、`I`(INT)、`DI`(DINT)、`LI`(LINT)、`R`(REAL)、`LR`(LREAL)、`S`(STRING[n]) 后缀自动推导类型（如 `DB1.R0`、`DB1.X52.0`、`DB1.DI100`）。
- **编码与点表核对**：64 位整数在 JSON 输出中使用十进制字符串；`REAL/LREAL` 拒绝 NaN/Inf 写入；`CHAR/STRING[n]` 按 Windows-1252 编码并校验 2 字节头部容量；支持 CSV/XLSX 导入与期望值核对（保留原始行号并明确报错，单次上限 1024 点）。

### 3.3 调度、轮询、写入控制与诊断

- **PDU 调度与重连**：按协商 PDU 长度动态计算请求/响应预算；支持兼容 BYTE 模式与 Telegraf `wordLen` 模式；超大数据按字节分段读取（非原子快照）；部分失败时保留已完成项（`GOOD`），未完成项标 `UNKNOWN`；单会话通过统一操作门控串行调度，连接代次变化后旧请求失效，迟到响应标为 `LATE / UNEXPECTED`；断线退避重连仅恢复只读轮询。
- **写入控制链路**：结果表单击选择、双击有效数据行打开独立控制弹窗（过滤后映射回真实行）；BOOL 快捷按钮仅填充目标值不直接下发；写前执行原值读取、预览与二次确认；仅执行一次逻辑写入，区分 `CONFIRMED` / `REJECTED` / `UNKNOWN`，并按 **0 ms / 200 ms / 1000 ms** 采样回读输出 `PASS` / `MISMATCH` / `CHANGED_AFTER_MATCH` / `UNKNOWN`。
- **趋势、主题与诊断**：内置 10 套柔色主题（支持浅/深色映射与跟随系统）；实时趋势支持每点 600 样本、最多 32 点、单图 6 曲线及 CSV 导出；支持 TCP/COTP/PDU 分阶段连接诊断、本地规则智能诊断（`internal/diagnosis`）及只读 AI 诊断辅助（`internal/ai`）；报文详情与原始字节按需加载。

### 3.4 诊断联动工作台（DB/M/I/Q 快照对比、S7 规则预判与只读 AI 证据包）

对齐 `modbus-ai-studio v2.8.12` 的「纯 Go 核心 + 单视图联动 + 250 ms 节流」骨架，在不推翻单击选中、双击打开独立控制弹窗与 `internal/service` 写入安全门控的前提下，建立面向 S7 绝对地址与分阶段握手的诊断联动工作台：

#### 3.4.1 模块拆分与分层边界

| 模块路径 | 层级 | 核心职责 | 对齐现有模块 |
| :--- | :--- | :--- | :--- |
| `internal/diagnosis/s7_change.go` | 纯 Go 引擎 | 实时值变化追踪、涨跌/翻转/异常判定、3 秒线性衰减计算与 500 条环形缓冲 | 复用 `internal/device` 地址与质量模型 |
| `internal/diagnosis/s7_snapshot.go` | 纯 Go 引擎 | DB/M/I/Q（含 V/VM 映射）不可变快照抓取、基准置顶锁定、双快照 Diff 与 UTF-8 BOM CSV 导出 | 复用 `internal/pointtable` 与 `s7_packet_targets` 语义 |
| `internal/diagnosis/s7_rules.go` | 纯 Go 引擎 | 确定性 S7 规则预判（TCP/COTP/PDU 阶段失败、PLC Error Class/Code、I/PE 只读区误写、REAL 字节序/NaN、写后 0/200/1000ms 回读异常） | 扩展现有 `internal/diagnosis` |
| `internal/diagnosis/s7_bundle.go` | 纯 Go 引擎 | 打包点位元数据、原始/映射双地址、近期跳变、命中规则及 `s7_packet_details` 前后 ±5 帧上下文，供只读 AI 预览 | 复用 `internal/ai` 冻结证据契约 |
| `internal/ui/s7_workbench_panel.go` | Fyne 复合面板 | 现有报文/诊断区内的单一非模态「诊断联动」视图（`规则预判` / `快照对比` / `AI 证据包` 三段子视图 + 双向滚动适配） | 对齐低分辨率滚动与 `locked(...)` 规范 |

#### 3.4.2 核心数据结构与 S7 语义对齐

- **点位键与快照（`S7PointKey`）**：包含 `Area`（`DB` / `M` / `I` / `Q`）、`DBNumber`、`ByteOffset`、`BitOffset`、`DataType`、`MappedFromV`（保留用户原始 V/VM 地址以便与解析后的 DB 地址对照）；快照来源支持 `manual` / `auto_before_write` / `auto_on_readback_mismatch` / `auto_on_disconnect`（上限 20 份，基准置顶锁定）。
- **Diff 状态与强约束**：输出 `unchanged` / `modified` / `added` / `removed` / `faulted`；筛选、排序后点击差异行仅按 `S7PointKey` 与当前连接代次定位，禁止用显示行号反查控制目标；`I / PE` 区点位在快照与诊断区明确标注「只读禁写」。

#### 3.4.3 确定性规则引擎与只读 AI 证据包

| 规则 ID | 触发条件 | 诊断结论与排查方向 |
| :--- | :--- | :--- |
| `S7_HANDSHAKE_STAGE` | TCP 成功但 COTP 或 Setup Communication 失败 | 核对 `Rack / Slot`、`Local/Remote TSAP` 与网关非标准 Setup 响应兼容；**禁止直接推断为 DB 地址错误** |
| `S7_PLC_ERROR_CODE` | `s7_packet_details` 含非零 Error Class / Code | 保留原始 Error Class/Code 与 PDU Reference，区分区域拒绝、地址越界与 CPU 保护 |
| `S7_WORDLEN_MISMATCH` | `Telegraf wordLen` 模式与响应长度/类型冲突 | 对比 `BYTE` 兼容模式与 `wordLen`（`BIT=0x01` ~ `REAL=0x08`）映射差异 |
| `S7_REAL_NAN_ENDIAN` | `REAL / LREAL` 出现 `NaN` / `Inf` 或突变 | 核对字节序与写入前 `NaN/Inf` 拦截记录 |
| `S7_READBACK_VERDICT` | 0 / 200 / 1000 ms 回读出现 `MISMATCH` / `CHANGED_AFTER_MATCH` / `UNKNOWN` | 关联同一 `control_group`，明确提醒 **`UNKNOWN` 禁止自动重发、不自动恢复原值** |
| `S7_SUDDEN_ZERO_DROP` | 非零值突降至 `0` 且伴随 `connection_generation` 变更 | 区分断线重连清零与设备复位，回指最近 `RECONNECT` 事件 |

- **只读 AI 证据包**：默认脱敏目标 IP/端口、密码、Token、私钥与全量原始载荷；附带 `session_uid`、`connection_generation`、`control_group`、`pdu_reference` 与前后 ±5 帧报文摘要，经用户预览确认后送入只读 AI，严禁触发控制或修改 TSAP/PDU。

#### 3.4.4 交互布局、节流与 P0/P1/P2 实施计划

- **单视图三段切换与低分辨率适配**：在现有报文/诊断区域内提供单一「诊断联动」视图（顶部固定显示目标地址、V→DB 映射、质量徽章与 `拍快照 / 设为基准`；内部切换 `规则预判` / `快照对比` / `AI 证据包`），复用双向滚动与确认框独立滚动，避免新增多 Tab 挤占银河麒麟 `800×600` 空间。
- **性能与线程安全**：轮询热路径仅写内存状态，由单一 **250 ms** 节拍器批量刷新（≤ 4 FPS），高亮 3 秒衰减回收（`ChangeError` 常驻直至恢复）；面板折叠或切出 `快照对比` 时暂停 Diff 重算；`s7_packet_details` 按需后台懒查，UI 单测延续 `locked(...)` 与闭包外断言。
- **分期计划**：
  - **P0**：`s7_change.go`、`s7_snapshot.go`、单测 + `s7_workbench_panel.go`（`快照对比` 子视图、UTF-8 BOM CSV）。
  - **P1**：`s7_rules.go`、`s7_bundle.go`、单测 + `规则预判 / AI 证据包` 子视图（0/200/1000ms 回读联动与脱敏预览）。
  - **P2**：写入确认前自动快照（受 20 份上限管控）、与 `s7_query.go` 跨卷关联及 `s7-cli` JSON 诊断输出对齐。

---

## 4. 总体技术架构与模块边界

### 4.1 分层架构

```text
S7 AI Studio
│
├── 产品入口（cmd/）
│   ├── cmd/s7-ai          桌面 GUI 与多设备工作区窗口
│   ├── cmd/s7-cli         无 GUI 命令行入口与 JSON 输出
│   └── cmd/s7-sim         独立合成 S7 TCP 故障注入模拟器
│
├── 交互与运维层（internal/）
│   ├── internal/ui        桌面工作台（含低分辨率双向滚动、确认框滚动与单视图诊断联动）、十套柔色主题、S7 历史筛选
│   ├── internal/cli       命令行参数解析、读写执行与点表核对实现
│   └── internal/update    512 MiB 下载限额、SHA-256 校验、安装互斥锁与 .old 备份回滚保护
│
├── 业务与诊断层（internal/）
│   ├── internal/service   会话生命周期、串行门控、轮询、取消、重连与写入安全验证
│   ├── internal/pointtable CSV/XLSX 与 viSCADA 属性标识解析、期望值核对
│   ├── internal/diagnosis 连接/报文离线规则诊断、S7 变化快照、规则预判与只读 AI 证据包
│   ├── internal/ai        只读 AI 诊断证据构建与调用
│   └── internal/simulator 合成 S7 TCP 服务端与故障注入
│
├── 协议与传输层（internal/）
│   ├── internal/device    通用地址、带类型值、通信事件与驱动接口
│   ├── internal/profile   PLC 系列档案、TSAP/超时/V 映射默认值及一键恢复
│   ├── internal/s7        TPKT / COTP / S7 建连、PDU 协商、BYTE & wordLen 读写
│   └── internal/transport 底层 TCP 连接、超时与阻塞 I/O 打断
│
└── 数据层（internal/）
    └── internal/recorder  纯 Go SQLite、s7-v1600 隔离卷、只读预检、S7 专属表查询、分卷压缩与诊断包
```

### 4.2 核心模块职责与约束

| 模块 | 职责说明 | 架构约束 |
| :--- | :--- | :--- |
| `internal/device` / `internal/transport` | 通用地址、带类型值、通信事件、底层 TCP 传输与超时控制 | 纯 Go，不依赖 GUI |
| `internal/profile` | PLC 系列档案、TSAP/超时/V 映射默认值及一键恢复 | 仅提供参数建议，不替代设备身份 |
| `internal/s7` | TPKT/COTP/S7 协议建连、PDU 协商、BYTE/`wordLen` 读写与分批 | 桌面与 CLI 共用，不复制实现 |
| `internal/service` | 会话生命周期、请求串行化、轮询、取消、重连与写入验证 | 统一执行写入授权、输入区拦截与代次校验 |
| `internal/pointtable` | CSV/XLSX 与 viSCADA 属性标识解析、期望值核对 | 保留原始行号，拒绝静默丢弃 |
| `internal/diagnosis` / `internal/ai` | 离线规则诊断、S7 快照 Diff、规则预判与只读 AI 证据包 | 严格只读，不触发控制或主动扫描 |
| `internal/recorder` | SQLite 存储、只读预检、S7 专属表查询、分卷压缩与诊断包 | 新旧卷物理隔离，不自动改写旧库 |
| `internal/update` | 安全更新下载校验、安装互斥锁与备份回滚 | 拒绝路径穿越与并发覆盖，保留用户数据 |
| `internal/ui` / `internal/cli` | 桌面工作台与命令行入口 | UI 线程不做阻塞 I/O，复用 `service` 层 |

---

## 5. SQLite v1.6.0 与原始证据衔接

通用建表 DDL、EVR1 字节封装（72 字节文件头 / 88 字节记录头 / 12 字节尾部）、PCAPNG 独立登记与崩溃对账协议以《[SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)》及《[工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)》为准。

### 5.1 S7 专属日志分类与错误码

- **日志类别**：`TCP`、`COTP`、`PDU`、`READ`、`WRITE`、`ADDRESS`、`DECODE`、`PLC_ERROR`、`POLLING`、`RECONNECT`、`CAPTURE`、`STORAGE`、`SYSTEM`；高频采集不逐点写 INFO 日志。
- **专属错误码**：覆盖 `S7_TCP_CONNECT_TIMEOUT`、`S7_CONNECTION_REFUSED`、`S7_COTP_CONNECT_FAILED`、`S7_PDU_NEGOTIATION_FAILED`、`S7_INVALID_RACK_SLOT`、`S7_ADDRESS_INVALID`、`S7_READ_FAILED`、`S7_WRITE_FAILED`、`S7_PLC_ERROR_RESPONSE`、`S7_DATA_DECODE_FAILED`、`S7_RESPONSE_MISMATCH` 及捕获/证据完整性错误码；PLC 原始 `Error Class / Error Code` 独立保存。

### 5.2 已落地源码映射与待实施规范目标

| 能力域 | 已落地现状与源码模块（v1.6.3 / main） | 待实施规范目标（对齐 r2.1） |
| :--- | :--- | :--- |
| **生产卷隔离与预检** | `s7_preflight.go`、`rotation.go`：新生产记录采用独立文件族 `s7-v1600-*.sqlite3`，打开前执行只读格式预检；旧 `packets-*.sqlite3` 不被枚举或原地迁移；异常卷原样保留并顺延新建后续卷 | 补齐完整 Volume manifest 与跨卷生命周期状态机 |
| **S7 专属表与查询** | `s7_details.go`、`s7_query.go`：已落地 `s7_packet_details`（PDU Reference / ROSCTR / Error Class / Code）与 `s7_packet_targets`（DB/区域/偏移/类型）STRICT 表及 GUI 历史「S7 筛选…」参数化查询入口 | 扩展 `s7_capture_files`、`s7_write_batches`、`s7_raw_packets`、`s7_decoded_packets`（按 `parser_version` 版本化）、`s7_logs`、`s7_errors` |
| **原始段与 PCAPNG** | `driver.go`、`storage.go`、`archive.go`、`compression.go`：已实现纯 Go SQLite 单写 + 只读池、WAL、4096 队列、50 MB 分卷、GZIP 归档与 `.ai.json` 基础诊断包 | 落地 `.s7raw`（magic `S7RAW\0\0\0`）EVR1 写入器、先 Sync 后索引事务、崩溃对账、`s7_pcap_files` / TCP 索引及 `RING / ERROR_AUTO`（30s/10s）故障窗口 |

---

## 6. 跨平台交付形态与差异矩阵

| 平台 | 正式发行资产 / 形态 | 核心能力与适配要点 | 差异与规划边界 |
| :--- | :--- | :--- | :--- |
| **Windows 10/11 x64** | `S7AIStudio-1.6.3-Windows-x64.zip`<br>（附 `S7AIStudio-1.6.3-SHA256SUMS.txt`） | 中文 Fyne 桌面工作台、多设备窗口、10 套柔色主题、S7 历史筛选、应用内安全更新 | 当前正式发布主基线 |
| **Windows 7 SP1 x64** | `S7AIStudio-1.6.3-Windows7-x64.zip` | 面向旧工业主机环境构建，核心通信、点表与控制能力与标准版一致 | 需按发行说明补齐目标系统运行库 |
| **Linux（含银河麒麟）** | 源码构建 / 回归覆盖（规划正式包） | 已合入低分辨率窗口约束（回退 `800×600` 估算）、工作区双向滚动与写入确认框独立滚动 | 尚未发布正式安装包；Web 服务列为后续独立规划 |
| **macOS** | 源码构建 / CI 覆盖 | 核心协议、存储与 GUI 测试覆盖 | 尚未发布正式安装包 |
| **CLI / 模拟器** | `s7-cli`、`s7-sim` | 经典 S7 TCP 读写、点表核对、JSON 输出、显式写入开关与故障注入模拟 | 阶段 A 仅含 `s7-tcp`；PPI / OPC UA / S5 独立演进 |

---

## 7. 安全、隐私与软件内更新机制

- **写入与控制安全**：
  - 前置校验必须同时满足：已连接、非重连态、连接代次一致、会话空闲、点位信息未变、当前质量 `GOOD`、人工授权与二次确认。
  - 服务层直接拦截输入区 `I / PE` 写入、已取消上下文（`ctx.Err()`）与值编码失败；写入超时或状态 `UNKNOWN` 禁止自动重发与自动恢复原值。
- **凭据与导出脱敏**：
  - 密码、Token 与证书私钥不写入普通工作区配置或普通日志；`.ai.json` 诊断包默认脱敏目标地址与原始载荷，上限 `100,000` 字节，原始报文与 PCAPNG 须用户显式勾选导出。
- **软件内安全更新（`internal/update`）**：
  - **下载安全**：下载前校验 64 位合法 `SHA-256`，限制单包最大 `512 MiB`（校验元数据、`Content-Length`、断点文件与实际读取字节），校验断点 `Content-Range` 一致性，缓存目录权限收紧为 `0o700` 且保留目录内其他用户文件。
  - **安装互斥与回滚保护**：通过 `.update-install-lock` 互斥锁防止并发安装，使用独立随机暂存目录解压并校验文件白名单与普通文件类型；若目录存在未恢复的 `.old` 备份则拒绝覆盖安装；回滚失败时保留恢复锁与暂存目录，防止后续启动清理破坏现场。

---

## 8. 后续演进路线

| 阶段 | 重点建设内容 |
| :--- | :--- |
| **P0：S7 专属证据存储与诊断底座** | 落地 `s7_capture_files` / `s7_write_batches` / `s7_raw_packets` / `s7_decoded_packets`、`.s7raw` EVR1 写入器、先 Sync 后索引事务、崩溃对账及完整 Volume 归档恢复；落地 `s7_change.go` / `s7_snapshot.go` DB/M/I/Q 快照与变化高亮底座 |
| **P1：抓包窗口、规则预判与 AI 包** | 建立 `s7_pcap_files` / `s7_tcp_connections` / `s7_tcp_packets`、TCP 流重组关联、`RING / ERROR_AUTO`（30s/10s）故障窗口与 Capture Gap 统计；落地 `s7_rules.go` / `s7_bundle.go` 与单视图「诊断联动」面板 |
| **P1：GUI 证据分析** | 在现有报文页与历史窗口扩展 S7 字段树解析、请求/响应时间线、PCAPNG 导出入口、PLC Error Class/Code 检索与诊断包预览 |
| **P2：协议与平台扩展** | 独立实现 PPI、OPC UA、S5/网关驱动；扩展多设备组工作区、长期历史趋势、写前自动快照、CLI JSON 诊断输出及 Linux/macOS/Web 正式交付形态 |

---

## 9. 参考文档与修订记录

### 9.1 参考文档

1. [SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)
2. [工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)
3. [S7 AI Studio 仓库 README](https://github.com/xiaolengWangWang/s7-ai-studio/blob/main/README.md)
4. [S7 AI Studio v1.6.3 Release](https://github.com/xiaolengWangWang/s7-ai-studio/releases/tag/v1.6.3)

### 9.2 修订记录

| 文档版本 | 产品基线 | 日期 | 修订内容 |
| :--- | :--- | :--- | :--- |
| v1.3.0 | v1.6.3 + main | 2026-12-18 | 新增 3.4 节「诊断联动工作台（DB/M/I/Q 快照对比、S7 规则预判与只读 AI 证据包）」，同步第 4 节架构、第 8 节路线与 `README.md` |
| v1.2.1 | v1.6.3 + main | 2026-12-16 | 对照 `s7-ai-studio` 真实源码补全 `internal/ai`、`internal/transport`、`internal/cli`、`internal/update` 及 `recorder` 源码映射（`s7_preflight.go`、`s7_details.go`、`s7_query.go`），并同步 v1.6.3 发行资产名称 |
| v1.2.0 | v1.6.3 + main | 2026-12-16 | 按四软件统一 9 节骨架重构；同步银河麒麟低分辨率窗口与写入确认框滚动适配；区分已落地 `s7-v1600` 隔离卷与待实施 `.s7raw` 目标；补齐跨平台矩阵与安全更新机制 |
| v1.1.0 | v1.6.3 | 2026-12-16 | 同步 v1.6.3 基线（S7-200 非标准 Setup 响应兼容、Telegraf 1.33.0 `wordLen` 读取模式、按系列预填高级连接默认值） |
| v1.0.0 | v1.6.0 | 2026-12-06 | 首次建立 S7 AI Studio 产品与技术设计方案 |
