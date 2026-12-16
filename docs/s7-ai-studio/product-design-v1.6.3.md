# S7 AI Studio 产品与技术设计方案

> **文档版本：v1.1.0**
> **产品基线：S7 AI Studio v1.6.3**
> **适用仓库：`xiaolengWangWang/s7-ai-studio`**
> **设计归档仓库：`xiaolengWangWang/design-scheme`**
> **范围：产品边界、经典 S7 TCP 协议与兼容配置、点位控制、GUI、SQLite v1.6.0 专属证据模型与演进路线**

本文档描述 S7 AI Studio 的产品定位、功能设计、PLC 系列兼容边界、点位控制安全机制、GUI 规范、SQLite v1.6.0 专属证据模型及后续演进路线。

---

## 1. 产品定位与设计目标

### 1.1 产品定位

S7 AI Studio 面向工业现场工程师，定位为西门子 PLC 通信调试、点位读取、控制验证、协议报文分析与故障诊断工具。核心工作流：

1. 选择 PLC 系列与通信方式，自动预填或自定义 IP、端口、Rack / Slot、TSAP 与 V 区映射参数。
2. 建立连接并查看 TCP、COTP、S7 PDU 协商结果。
3. 输入绝对地址或导入点表，执行单次读取、批量读取或周期轮询。
4. 查看值、类型、质量、时间、核对结果与原始通信报文（含 `wordLen` 解析）。
5. 对明确允许写入的点位执行预览、二次确认、单次写入与读回验证。
6. 按连接、请求、地址、PLC 错误码和时间线索定位故障并导出诊断包。

### 1.2 设计目标与非目标

- **设计目标**：高频操作直达主工作区；原始字节、协议解析与业务结论分层保存；默认只读且写入强约束；兼容边界按实际 CPU/固件/通信模块配置声明；PPI、OPC UA、S5 等非经典 S7 协议采用独立驱动路线。
- **非目标**：不替代 TIA Portal / STEP 7 / LOGO! Soft Comfort；不提供 PLC 程序下载、在线编辑、编译或固件升级；不自动修改 PLC 访问保护或 PUT/GET 权限；不在写入结果不确定时自动重发。

---

## 2. v1.6.3 产品基线与架构

### 2.1 当前版本基线（v1.6.3）

- **正式发行包**：Windows 10/11 x64 标准绿色包、Windows 7 SP1 x64 兼容绿色包及 `SHA256SUMS.txt`。
- **v1.6.3 核心增强**：
  - **兼容 S7-200 / 转换网关非标准 Setup 响应**：放宽 `S7 Setup Communication` 响应参数保留字节（偏移 `0x14` / `p.params[1]`）必须为 `0x00` 的校验，兼容部分 S7-200 以太网模块与转换网关返回 `0x01` 的场景。
  - **支持 Telegraf 1.33.0 读取方式**：高级连接配置新增「读取方式」切换——默认 `兼容模式（BYTE，推荐）`，可切换 `Telegraf 方式（按类型 wordLen）`，按 Telegraf `v1.33.0` 映射发送 `BIT=0x01`、`BYTE=0x02`、`CHAR/STRING=0x03`、`WORD=0x04`、`INT=0x05`、`DWORD=0x06`、`DINT=0x07`、`REAL=0x08`；同步修正响应中 `0x06/0x07 (REAL)` 按字节长度解析，并在报文解析中展示 `wordLen` 名称。
  - **按系列预填高级连接默认值**：按所选 PLC 系列自动预填 `Local / Remote TSAP`、`超时` 与 `V 映射 DB / 偏移`（例如 `s7-200` 默认 `0x0100` / `10.02` / `DB1`，`s7-200-smart` 默认 `0x1000` / `0x0300` / `DB1`），并在弹窗内提供「恢复当前系列默认值」按钮。

### 2.2 核心功能清单

| 模块 | 当前能力 |
| :--- | :--- |
| **桌面主程序** | 中文 Fyne 桌面 GUI、多设备工作区窗口、十套柔色主题、连接配置导入导出 |
| **S7 TCP 引擎** | TCP、TPKT、COTP 建连、TSAP、Setup Communication（含非标准响应兼容）、PDU 协商、兼容 BYTE / Telegraf `wordLen` 双读取方式 |
| **地址与类型** | DB/M/I/Q 绝对地址与 V/VM 映射；`BOOL`、`BYTE`、`SINT`、`USINT`、`WORD`、`INT`、`UINT`、`DWORD`、`DINT`、`UDINT`、`LWORD`、`LINT`、`ULINT`、`REAL`、`LREAL`、`STRING[n]`、`RAW`、`CHAR` |
| **读取与轮询** | 单次/批量读取（上限 1024 点）、按协商 PDU 分批、超大数据分段、部分结果区分 GOOD/UNKNOWN/BAD、周期轮询、断线退避自动重连（仅恢复只读轮询） |
| **写入与控制** | 双击有效行打开独立控制弹窗、写前原值读取、预览、二次确认、原生 BOOL 位写、0/200/1000 ms 采样回读 |
| **点表与趋势** | CSV/XLSX 点表与 viSCADA 属性标识导入、期望值核对、实时趋势（每点 600 样本、最多 32 点、单图 6 曲线）与 CSV 导出 |
| **诊断与存储** | TCP/COTP/PDU 分阶段连接诊断、本地规则智能诊断、纯 Go SQLite（`modernc.org/sqlite`）单写 + 只读池、WAL、分卷、压缩归档与诊断包 |
| **CLI 与模拟器** | `s7-cli`（读取/写入/点表核对/JSON 输出）与 `s7-sim`（故障注入模拟器） |

### 2.3 代码模块边界

| 模块 | 职责 |
| :--- | :--- |
| `internal/device` | 通用地址、带类型值、通信事件、读写结果与驱动接口 |
| `internal/profile` | PLC 系列档案、TSAP/超时/V 映射默认值及恢复默认逻辑 |
| `internal/s7` | TPKT/COTP/S7 协议建连、PDU 协商、BYTE/wordLen 读写与分批 |
| `internal/service` | 会话生命周期、请求串行化、轮询、取消、重连与写入验证 |
| `internal/pointtable` | CSV/XLSX 与 viSCADA 属性标识解析、期望值核对 |
| `internal/diagnosis` | 基于连接与报文证据的离线规则诊断 |
| `internal/simulator` | 合成 S7 TCP 服务端与故障注入 |
| `internal/recorder` | SQLite 存储、历史查询、分卷压缩与诊断包 |
| `internal/ui` / `internal/cli` | 桌面 GUI 与命令行入口，共用底层协议与业务服务 |

---

## 3. PLC 系列与通信兼容边界

### 3.1 经典 S7 TCP 档案矩阵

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

---

## 4. 地址、数据类型与点表设计

- **绝对地址**：支持 DB、M、I、Q 区（如 `DB1.DBX0.0`、`DB1.DBB0`、`DB1.DBW2`、`DB1.DBD4`、`MW10`、`I0.0`、`Q0.0`），校验 24 位地址范围与字节/位宽度；BOOL 按单位地址处理。
- **viSCADA / Telegraf 属性标识**：支持 `X`(BOOL)、`B`(BYTE)、`C`(CHAR)、`W`(WORD)、`DW`(DWORD)、`I`(INT)、`DI`(DINT)、`LI`(LINT)、`R`(REAL)、`LR`(LREAL)、`S`(STRING[n]) 后缀自动推导类型（如 `DB1.R0`、`DB1.X52.0`、`DB1.DI100`）。
- **V / VM 映射**：仅对适用系列按显式配置的 DB 号与偏移转换，工作区与诊断同时保留原始 V 地址与解析后的 DB 地址。
- **编码与精度**：64 位整数在 JSON 中使用十进制字符串；REAL/LREAL 拒绝 NaN/Inf 写入；CHAR/STRING[n] 按 Windows-1252 编码并校验 2 字节头部容量；点表导入保留原始行号并对非法行明确报错，单次点表上限 1024 点。

---

## 5. 通信协议、调度与写入安全

### 5.1 建连与 PDU 调度

```text
S7 AI Studio ──► TCP Connect (默认 102) ──► TPKT ──► COTP (CR/CC, TSAP) ──► S7 Setup Communication (PDU 协商) ──► S7 会话
```

- 按协商 PDU 长度动态计算请求/响应预算；支持兼容 BYTE 模式与 Telegraf `wordLen` 模式；超大数据按字节分段读取（非原子快照）；部分失败时保留已完成项（GOOD），未完成项标 UNKNOWN。
- 单会话采用统一操作门控串行调度，支持取消并打断阻塞 I/O；连接代次变化后旧请求失效，迟到响应标为 `LATE / UNEXPECTED`；断线重连仅恢复只读轮询，不恢复写入意图。

### 5.2 写入控制安全链路

- **交互约定**：结果表单击选择、双击有效数据行打开独立控制弹窗（过滤后映射回真实行）；BOOL 快捷按钮仅填充目标值不直接下发。
- **前置检查**：已连接、非重连态、连接代次一致、会话空闲、点位信息未变、当前质量 GOOD、非只读区（拒绝 I/PE）、人工勾选允许写入、类型与范围合法、写前原值读取、预览并经二次确认。
- **执行与回读**：仅执行一次逻辑写入，区分 `CONFIRMED` / `REJECTED` / `UNKNOWN`；按 **0 ms / 200 ms / 1000 ms** 采样回读，输出 `PASS` / `MISMATCH` / `CHANGED_AFTER_MATCH` / `UNKNOWN`；`UNKNOWN` 不自动重发、不自动恢复原值。

---

## 6. GUI 设计规范

- **布局稳定**：保持连接区、高频读取区、结果表、点位操作、报文页（含 `wordLen` 与原始报文）、日志页与状态栏结构；低频功能（配置管理、高级连接配置、连接诊断、历史报文、主题、趋势、智能诊断、更新与手册）收纳至菜单或独立弹窗。
- **主题系统**：内置 10 套柔色主题（云雾灰、海盐蓝、冰川青、薄荷绿、鼠尾草绿、奶油米、杏仁暖、樱花粉、薰衣草紫、深海夜色），支持浅/深色映射与跟随系统。
- **大载荷按需加载**：报文详情与原始字节按偏移延迟加载，避免大 BLOB 阻塞主线程。

---

## 7. 日志、报文与 SQLite v1.6.0 专属证据设计

### 7.1 S7 专属日志分类与错误码

- **日志类别**：`TCP`、`COTP`、`PDU`、`READ`、`WRITE`、`ADDRESS`、`DECODE`、`PLC_ERROR`、`POLLING`、`RECONNECT`、`CAPTURE`、`STORAGE`、`SYSTEM`。高频采集不逐点写 INFO 日志。
- **专属错误码**：覆盖 `S7_TCP_CONNECT_TIMEOUT`、`S7_CONNECTION_REFUSED`、`S7_COTP_CONNECT_FAILED`、`S7_PDU_NEGOTIATION_FAILED`、`S7_INVALID_RACK_SLOT`、`S7_ADDRESS_INVALID`、`S7_READ_FAILED`、`S7_WRITE_FAILED`、`S7_PLC_ERROR_RESPONSE`、`S7_DATA_DECODE_FAILED`、`S7_RESPONSE_MISMATCH` 及捕获/证据完整性错误码；PLC 原始 Error Class / Error Code 独立保存。

### 7.2 统一存储内核与 S7 专属表

当前已实现纯 Go SQLite 单写 + 有界只读池、WAL、4096 异步队列、100 条/150 ms 批量提交、50 MB 分卷、GZIP 归档、FTS5 与基础 `.ai.json` 诊断包；按 `SQLite v1.6.0-r2.1` 规范向 S7 专属证据模型演进：

| 模块 | 目标设计 |
| :--- | :--- |
| **S7 专属表** | `s7_capture_files`、`s7_write_batches`、`s7_raw_packets`、`s7_decoded_packets`、`s7_logs`、`s7_errors`、`s7_pcap_files`、`s7_tcp_connections`、`s7_tcp_packets`、`capture_runs`、`capture_windows`、`capture_gaps`、`evidence_integrity_issues` |
| **原始段文件** | 扩展名 `.s7raw`，magic `S7RAW\0\0\0`，72 字节文件头 + 88 字节 EVR1 头 + 原始 TPKT/COTP/S7 payload + 12 字节尾；PCAPNG 保持标准格式独立登记 |
| **持久化顺序** | `QUEUED` → 追加 `.s7raw` 并 `Sync()`（`FILE_SYNCED`）→ SQLite 单事务写批次与索引（`INDEXED`）→ 交叉核验（`VERIFIED`）；索引失败时冻结当前段并按 `batch_uid/capture_uid` 崩溃对账 |
| **捕获模式** | `OFF`、`METADATA`、`RING`、`ERROR_AUTO`（默认故障前 30s / 后 10s 冻结窗口）、`MANUAL_FULL` |
| **旧库隔离** | 新专属证据库独立初始化，旧热表只读保留，不在启动时原地改表 |
| **诊断包** | `.ai.json` 默认脱敏目标地址与原始载荷，大小上限 100,000 字节；原始报文/PCAPNG 需显式勾选导出 |

---

## 8. 演进路线

| 阶段 | 重点建设内容 |
| :--- | :--- |
| **P0：S7 专属证据存储** | 落地 `s7_capture_files` / `s7_write_batches` / `s7_raw_packets`、`.s7raw` EVR1 写入器、先 Sync 后索引事务、崩溃对账及完整 Volume 归档恢复 |
| **P1：抓包与故障窗口** | 建立 `s7_pcap_files` / `s7_tcp_connections` / `s7_tcp_packets`、TCP 流重组关联、RING/ERROR_AUTO 故障前后窗口与 Capture Gap 统计 |
| **P1：GUI 证据分析** | 报文页扩展 S7 字段树解析、请求/响应时间线、PCAPNG 导出入口、PLC Error Class/Code 检索与诊断包预览 |
| **P2：协议与平台扩展** | 独立实现 PPI、OPC UA、S5/网关驱动；扩展多设备组工作区、长期历史趋势与跨平台（Linux/macOS/Web）形态 |

---

## 9. 参考文档

1. [SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)
2. [工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)
3. [S7 AI Studio README](https://github.com/xiaolengWangWang/s7-ai-studio/blob/main/README.md)
4. [S7 AI Studio v1.6.3 Release](https://github.com/xiaolengWangWang/s7-ai-studio/releases/tag/v1.6.3)

---

## 10. 修订记录

| 版本 | 日期 | 修订内容 |
| :--- | :--- | :--- |
| v1.1.0 | 2026-12-16 | 同步产品基线至 v1.6.3（S7-200 非标准 Setup 响应兼容、Telegraf 1.33.0 `wordLen` 读取模式、按系列预填高级连接默认值）；精简结构并移除审核与验收章节 |
| v1.0.0 | 2026-12-06 | 首次建立 S7 AI Studio 产品与技术设计方案（基线 v1.6.0） |
