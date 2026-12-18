# CommBox / VirtualCOM 产品与技术设计方案

> **文档版本：v1.2.0**
> **产品基线：CommBox v1.1.2 · VirtualCOM v0.2.3（含 main `v1.1.3` 候选更新安全补强）**
> **基线提交：`1198d80665a02e0f6d8743f6b4797ba7161e7272`（v1.1.2 正式版）**
> **软件仓库：`xiaolengWangWang/serial-tool`（VirtualCOM 独立仓库：`xiaolengWangWang/virtualcom`）**
> **设计归档仓库：`xiaolengWangWang/design-scheme`**
> **范围：产品定位、版本基线、多协议会话与 VirtualCOM 联动、诊断联动工作台（多会话快照/帧 Diff、粘包/CRC/桥接规则、Sidecar v2 证据联动）、真实包架构与模块边界、SQLite v1.6.0 与 `.seraw` 证据衔接、跨平台交付、安全更新与演进路线**

本文档统一定义 CommBox（含内置 VirtualCOM 虚拟串口联动模块）的产品功能边界、真实代码架构、SQLite v1.6.0 存储与 Sidecar v2 恢复机制、跨平台交付形态、安全更新机制及演进路线。

---

## 1. 产品定位与设计约束

### 1.1 产品定位

CommBox 面向工业现场工程师、嵌入式开发者与联调人员，定位为**跨平台串口、网络（TCP / UDP / HTTP）与虚拟串口一体化通信调试、抓包分析及只读 AI 诊断工具**。核心工作流：

1. 在同一工作台并发管理串口、TCP Client/Server、UDP、HTTP(S) 与 VirtualCOM/PTY 虚拟串口多会话。
2. 零篡改接收并按 HEX / ASCII / UTF-8 多视图展示通信字节，支持帧间隔断帧、多组定时发送、条件自动应答与会话桥接转发。
3. 通过 SQLite v1.6.0（Schema v2）异步落盘会话、事件与原始字节，支持 50 MiB 自动切卷、跨卷检索与脱敏诊断 ZIP 导出。
4. 借助确定性规则分析与只读 AI 诊断助手快速定位粘包、校验异常、高频重连与超时问题。

### 1.2 核心设计约束与原则

- **协议事实优先**：原始字节流、方向（TX/RX）、精确时间戳与 `session_uid` 优先于上层解析与推测结论。
- **解析与证据分离**：结构化解码或 AI 分析失败不得影响原始通信帧的落盘与展示；HEX / ASCII / UTF-8 切换仅作用于视图层。
- **共核分端架构**：通信引擎、会话状态机、HTTP/cURL 构造器、SQLite v1.6.0 存储与脱敏诊断逻辑集中在 `core/`，各端 `apps/` 仅负责界面呈现与原生能力适配。
- **会话代次隔离**：连接断开或重连后更新连接代次（`epoch`）与 `session_uid`，防止旧连接残留回调误关闭或污染新会话。
- **安全与只读 AI**：凭据加密保存，诊断导出默认脱敏，更新包严格校验与回滚；AI 仅输出只读诊断建议，不触发设备发送。

---

## 2. 版本基线与技术栈

### 2.1 当前版本基线

- **正式发布基线**：**CommBox v1.1.2**（提交 `1198d806`）· **VirtualCOM v0.2.3**（独立版本号，不随 CommBox 维护版强制捆绑升级）。
- **核心技术栈**：Go + 纯 Go `modernc.org/sqlite` + Windows 原生桌面 GUI（`apps/windows`）/ macOS 原生 Cocoa GUI（`apps/macos`）/ Linux CLI（`apps/linux`）；Windows PE `VERSIONINFO` 由固定版本 `goversioninfo v1.7.0` 生成并校验。

### 2.2 v1.1.2 及 main（v1.1.3 候选）核心增强

- **连接与会话可靠性**：修复 `contextMutex` 非阻塞 `TryLock`；手动断开与 TCP/串口被动断开均按原 `session_uid` 准确收敛 `DISCONNECTED` / `SESSION_ENDED` 事件，断开回调携带连接 `epoch` 防止串扰。
- **存储与诊断加固**：`EngineStore` 关闭超时/失败后可安全重试，未提交批次先持久化 Sidecar v2 并校验 SHA-256，确认安全前不释放存储 Lease；诊断 ZIP 在不支持硬链接的文件系统上自动回退 `O_EXCL` 独占复制并在失败时清理半成品。
- **更新安全补强（含 `main` v1.1.3 候选）**：完善更新包下载与安装回归校验、路径穿越/符号链接/重复路径拦截、失败回滚与用户数据目录隔离。

---

## 3. 核心功能与协议设计

### 3.1 多协议连接与会话管理

- **串口（`core/serial_port*.go`）**：自动枚举系统串口，支持波特率、数据位（5/6/7/8）、校验位（None/Odd/Even/Mark/Space）、停止位（1/1.5/2）及 DTR/RTS 流控状态控制。
- **TCP Client / Server 与 UDP**：支持 IP/域名解析、多客户端接入、断线自动重连（`core/reconnect.go`）、UDP 单播/广播及动态目标切换。
- **HTTP / HTTPS 与 cURL（`core/http_request.go` / `core/curl.go`）**：内置请求构造器（GET/POST/PUT/DELETE/PATCH）、Header/Query/Body 编辑、cURL 双向导入导出及响应头/体脱敏展示（`core/http_redact.go`）。
- **VirtualCOM / PTY 虚拟串口联动（`core/vserial*.go`）**：
  - **Windows**：通过 `core/vserial_windows.go` 联动 VirtualCOM 用户态驱动，支持创建/删除虚拟串口对（`COMx ↔ COMy`）、查看驱动与端口占用状态，并在会话列表一键连接。
  - **macOS / Linux**：通过 `core/vserial_unix.go` 分配 POSIX PTY 主从设备对（`/dev/ttys*` / `/dev/pts/*`），无需内核驱动即可完成本地双串口闭环测试。

### 3.2 数据收发、定时任务与桥接

- **接收展示**：支持 HEX、ASCII、UTF-8 实时切换、按帧间隔断帧（Frame Gap）、时间戳、TX/RX 方向标记与字节搜索过滤；高吞吐下采用有界环形缓冲与按帧刷新节流。
- **发送与自动化**：支持 HEX 偶字节校验与文本模式，可选自动追加 `\r\n`、`CRC16 (Modbus)` 或自定义校验尾；支持多组定时发送、条件自动应答（包含/前缀/正则/HEX）、定向发送与跨会话透明桥接（`core/targeted_send.go`）及分组报文收藏夹（`core/favorites.go`，JSON 限制 1 MiB + 原子写入）。

### 3.3 统计、规则分析与 AI 诊断

- **实时统计与规则分析（`core/stats.go`、`core/analysis.go`、`core/database_analysis.go`）**：统计累计收发字节、帧数、实时速率（B/s）与错误计数；本地规则识别粘包/断帧、常见 Modbus RTU/TCP 帧结构、校验异常、高频重连与超时，并支持对历史 SQLite 卷进行离线异常分布分析。
- **只读 AI 诊断助手（`core/aiattachment/`、`core/secret*.go`）**：兼容 DeepSeek / OpenAI Chat Completions 协议，支持流式（SSE）输出、中断取消、PDF/文档附件上下文与 Markdown 渲染；基于用户显式授权的冻结快照分析，不具备设备发送权限。

### 3.4 诊断联动工作台（多会话快照/帧 Diff、规则预判与 Sidecar v2 联动）

对齐 `modbus-ai-studio v2.8.12` 的「纯 Go 核心 + 单视图联动 + 250 ms 节流」设计理念，在保留串口/TCP/UDP/HTTP 原始字节零篡改的前提下，为 CommBox 建立面向多会话与 `epoch` 隔离的诊断联动工作台：

#### 3.4.1 模块拆分与分层边界

| 模块路径 | 层级 | 核心职责 | 对齐现有模块 |
| :--- | :--- | :--- | :--- |
| `core/diag_snapshot.go` | 纯 Go 核心 | 多会话快照与帧窗口对比（`session_uid` + `epoch` 维度、字节级对齐 Diff、HEX/ASCII/UTF-8 视图切换与 CSV/JSON 导出） | 复用 `core/engine.go`、`core/stats.go` |
| `core/diag_rules.go` | 纯 Go 核心 | 确定性链路与帧规则预判（粘包/断帧、Modbus RTU/TCP 校验、高频重连震荡、桥接回环、HTTP 响应异常） | 扩展 `core/analysis.go`、`core/database_analysis.go` |
| `core/diag_sidecar_link.go` | 纯 Go 核心 | 关联 `events` / `event_payloads` 与 Sidecar v2 失败批次证据（核验 `SHA-256`、标注 `outcome_unknown` 与 Lease 状态） | 衔接 `core/engine_store_v16.go`、`core/recovery_v16.go` |
| `core/diag_bundle.go` | 纯 Go 核心 | 组装脱敏 AI 诊断包（默认剔除原始载荷、目标 IP/端口、串口路径、本机路径与凭据，支持显式勾选与预览确认） | 复用 `core/http_redact.go`、`core/aiattachment/` |
| `apps/*/diag_workbench*` | 端侧适配 | 各端共享同一诊断面板状态机（顶部固定会话/epoch 徽章 + `规则预判` / `帧与快照对比` / `证据与 AI 包` 三段子视图） | 遵循 `apps/windows`、`apps/macos`、`apps/linux` 线程边界 |

#### 3.4.2 多会话快照与帧差异模型

- **会话作用域键（`SessionScopeKey`）**：由 `SessionUID`、`Epoch`、`Transport`（`serial` / `tcp_client` / `tcp_server` / `udp` / `http` / `virtualcom`）组成；跨重连或跨桥接对端对比时显式标注 `epoch` 跃迁，防止旧连接残留帧混入新会话。
- **双粒度对比**：
  - **状态快照**：冻结收发计数、速率、错误数、流控状态与最近断帧窗口，支持「拍快照」「设为基准」（置顶锁定，上限 20 份）。
  - **帧窗口 Diff**：对选中 TX/RX 帧序列做字节级对齐，输出 `unchanged` / `modified` / `added` / `removed` / `framing_split`；视图切换仅改渲染，不改写原始字节。

#### 3.4.3 确定性规则引擎与 Sidecar v2 联动

| 规则 ID | 触发条件 | 诊断结论与安全约束 |
| :--- | :--- | :--- |
| `COMM_FRAME_GAP_SPLIT` | 字节到达间隔抖动或单帧长度异常触发断帧 | 核对 Frame Gap 阈值、波特率/流控与对端节拍，区分真断帧与粘包 |
| `COMM_CRC_MISMATCH` | 识别为 Modbus RTU/TCP 帧但校验失败 | 排查 RS-485 终端电阻/接地、VirtualCOM/PTY 透传截断或波特率偏差 |
| `COMM_BRIDGE_LOOP` | 会话桥接（如 TCP ↔ 串口）出现短窗口同载荷回流 | 提示检查自动应答匹配规则与双向转发环路，防止总线风暴 |
| `COMM_RECONNECT_STORM` | 短时间内高频 `DISCONNECTED` / `RECONNECTED` | 回指原 `session_uid` 与 `epoch` 递增序列，排查线缆或远端踢线 |
| `COMM_SIDECAR_UNCOMMITTED` | 存在未确认或 `outcome_unknown` 的 Sidecar v2 批次 | **禁止静默重放**，先核对 `SHA-256` 与存储 Lease 再走幂等恢复 |

- **Sidecar v2 只读挂载与脱敏导出**：读取 Sidecar v2 失败批次清单（单文件上限 256 MiB）时仅做元数据与 `SHA-256` 核验，确认安全前不释放存储 Lease；诊断包导出沿用 `diagnostics_v16.go`（硬链接优先、回退 `O_EXCL` 独占复制、失败清理半成品），默认脱敏原始载荷、数据库实体、IP/端口/主机名、串口路径与凭据。

#### 3.4.4 交互布局、节流与 P0/P1/P2 路线

- **单视图三段切换**：会话详情区保留单一「诊断联动」视图（`规则预判` / `帧与快照对比` / `证据与 AI 包`），顶部固定展示 `session_uid`、`epoch` 与 `50 MiB` 卷健康状态；高吞吐下沿用有界环形缓冲与 `250 ms` 合并批刷，不阻塞 `4096` 写队列；Portable 模式下导出隔离于 `data/` 之外的显式目录。
- **分期计划**：
  - **P0（快照与帧 Diff 底座）**：`core/diag_snapshot.go` + 单测，支持基准置顶、UTF-8 BOM CSV 导出与 `epoch` 隔离。
  - **P1（规则预判 + Sidecar v2 联动 + AI 包）**：`core/diag_rules.go`、`core/diag_sidecar_link.go`、`core/diag_bundle.go` + 单测，打通失败批次 `SHA-256` 核验与脱敏预览。
  - **P2（三端面板接入与桥接前快照）**：接入 Windows / macOS 诊断视图与 Linux CLI JSON 输出，补充桥接启停前自动快照。

---

## 4. 总体技术架构与模块边界

### 4.1 分层架构

```text
CommBox / VirtualCOM
│
├── 平台应用入口（apps/）
│   ├── apps/windows       Windows 原生桌面 GUI（内嵌使用手册、DPI 缩放、VirtualCOM 管理与诊断联动视图）
│   ├── apps/macos         macOS 原生 Cocoa GUI（Go + AppKit 桥接、流式 AI 面板、PTY 虚拟串口与诊断联动视图）
│   ├── apps/linux         Linux CLI 与轻量交互入口（AMD64 / ARM64，支持 JSON 诊断输出）
│   ├── apps/android       移动端预留适配层
│   └── apps/harmony       鸿蒙端预留适配层
│
├── 核心业务与通信层（core/）
│   ├── engine.go / modes.go             多会话调度、定时发送、自动应答与核心版本定义
│   ├── connections.go / disconnect.go / reconnect.go   连接生命周期、epoch 隔离与主被动断开收敛
│   ├── serial_port*.go / vserial*.go    串口 I/O 与 VirtualCOM / PTY 虚拟串口联动
│   ├── http_request.go / http_redact.go / curl.go      HTTP(S) 请求执行、cURL 转换与脱敏
│   ├── targeted_send.go / favorites.go / toolbox.go    定向发送/桥接、收藏夹与辅助工具
│   ├── stats.go / analysis.go / database_analysis.go / aiattachment/   统计、规则分析与 AI 附件
│   ├── diag_snapshot.go / diag_rules.go / diag_sidecar_link.go / diag_bundle.go   多会话快照/帧 Diff、规则预判、Sidecar v2 联动与脱敏包
│   └── update*.go / secret*.go / safe_file.go          安全更新回滚、凭据加密与安全原子文件操作
│
└── SQLite v1.6.0 存储内核（core/*_v16.go & core/recorder/）
    ├── storage_v16.go / recorder_v16.go / engine_store_v16.go   Schema v2、单写/只读池、4096 写队列与 Sidecar v2
    ├── volume_manager_v16.go / query_v16.go / archive_v16.go    50 MiB 自动切卷、跨卷查询与 gzip 归档
    ├── recovery_v16.go / diagnostics_v16.go                     崩溃恢复、幂等重放与脱敏诊断 ZIP
    └── store_lock*.go / store_coordination.go                   跨进程文件锁与存储租约协调
```

### 4.2 核心模块职责与约束

| 模块 | 职责说明 | 架构约束 |
| :--- | :--- | :--- |
| `core/engine.go` / `connections.go` | 多会话调度、连接代次隔离与主被动断开收敛 | 纯 Go 实现，不依赖任何平台 GUI 库 |
| `core/diag_*.go` | 多会话快照/帧 Diff、粘包/CRC/桥接规则、Sidecar v2 联动与脱敏 AI 包 | 纯 Go 实现，不改写原始字节；未确认安全前不释放 Lease |
| `core/serial_port*.go` / `vserial*.go` | 跨平台串口与 VirtualCOM / PTY 虚拟串口管理 | 按平台条件编译，统一上层接口 |
| `core/*_v16.go` / `store_lock*.go` | SQLite v1.6.0 存储、切卷、归档、恢复、诊断包与多实例锁 | 纯 Go `modernc.org/sqlite`，无 CGO 依赖 |
| `core/update*.go` / `safe_file.go` | 更新清单校验、ZIP 安全解压、原子替换回滚与有界安全读写 | 拒绝路径穿越、符号链接与固定临时文件竞态 |
| `core/secret*.go` | Windows DPAPI 与跨平台凭据安全存取 | 凭据不写入普通日志或默认诊断包 |
| `apps/windows/` / `apps/macos/` / `apps/linux/` | 各端界面呈现与原生系统集成 | UI 线程不做阻塞网络或磁盘 I/O |

---

## 5. SQLite v1.6.0 与原始证据衔接

通用建表 DDL、EVR1 字节封装、PCAPNG 独立登记与崩溃对账协议以《[SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)》及《[工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)》为权威依据。

### 5.1 运行目录模式与 Schema v2

- **双目录模式**：程序同级存在 `portable.mode` 时启用 **Portable 绿色模式**（数据存于同级 `data/`，升级时完整保留）；默认采用操作系统标准**用户目录模式**，通过 `store_lock*.go` 实现多实例文件锁协调。
- **新旧库隔离**：已完整落地 SQLite v1.6.0（Schema v2：`schema_migrations`、`sessions`、`events`、`event_payloads`、`archive_meta`），与旧版不兼容库物理分离，不自动迁移、覆盖或删除旧库。
- **`.seraw` 原始证据衔接**：CommBox 串口/TCP/UDP/HTTP 原生字节对应共享规范中的 `.seraw` 原始证据体系；当前 `event_payloads` 保存原始 TX/RX 字节流（显式记录 `codec` 与 `SHA-256`），与 `events` 通过 `payload_uid` 关联，保持原始字节零篡改。

### 5.2 核心存储能力与源码映射

| 能力域 | 对应源码模块 | 落地机制说明 |
| :--- | :--- | :--- |
| **连接池与异步写入** | `storage_v16.go`、`recorder_v16.go` | 单写连接（`MaxOpenConns = 1`）+ 有界只读池；4096 有界写队列、批量提交及 7 项状态计数（`accepted` / `rejected_*` / `committed` / `uncommitted` / `outcome_unknown`） |
| **Sidecar v2 失败批次保护** | `engine_store_v16.go`、`recovery_v16.go` | 写盘失败持久化为 Sidecar v2（单文件上限 `256 MiB`，JSON 内嵌 `SHA-256`），未确认安全前不释放存储 Lease；启动时不自动静默重放，提供显式核对与幂等恢复 |
| **50 MiB 切卷与跨卷查询** | `volume_manager_v16.go`、`query_v16.go`、`archive_v16.go` | 活跃卷达 `50 MiB` 自动切卷并更新 `archive_meta`；封存卷支持后台 `gzip` 归档与 `SHA256SUMS` 清单；支持跨活跃卷与历史只读卷连续分页检索 |
| **脱敏诊断 ZIP** | `diagnostics_v16.go`、`safe_file.go` | 优先硬链接快照，不支持时回退 `O_EXCL` 独占复制并清理失败半成品；默认剔除原始载荷、数据库与归档实体、IP/端口/主机名、串口路径、本机路径前缀及凭据 |

---

## 6. 跨平台交付形态与差异矩阵

| 平台 | 正式发行资产（v1.1.2） | 核心能力与适配要点 | 差异与限制说明 |
| :--- | :--- | :--- | :--- |
| **Windows x64** | `CommBox-1.1.2-Windows-x64.zip`<br>`CommBox-1.1.2-Windows-x64-GUI.zip` | 原生桌面工作台、内嵌使用手册、VirtualCOM 驱动管理、DPAPI 密钥加密、软件内安全更新 | 功能全集基线；PE `VERSIONINFO` 由 `goversioninfo v1.7.0` 嵌入校验 |
| **macOS** | `CommBox-1.1.2-macOS-Intel.dmg`<br>`CommBox-1.1.2-macOS-AppleSilicon.dmg` | 原生 Cocoa 桌面窗口、PTY 虚拟串口、流式 AI 面板、SQLite v1.6.0 | 采用 ad-hoc 签名与 DMG 手动覆盖升级；不提供 Windows 驱动级 VirtualCOM |
| **Linux** | `CommBox-1.1.2-Linux-{amd64,arm64}.tar.gz`<br>`commbox-linux-{amd64,arm64}` | 命令行调试与自动化采集、串口/TCP/UDP 收发、SQLite v1.6.0 落盘 | 无桌面 GUI；面向工控机、边缘网关与无头环境 |
| **配套文档与校验** | `CommBox-Manual.md`、`SHA256SUMS.txt` | 全平台使用说明与完整发布附件校验清单 | 随每次正式 Release 同步交付 |

---

## 7. 安全、隐私与软件内更新机制

- **凭据与本地文件安全**：Windows 使用当前用户 `DPAPI` 加密保存 API Key；其他平台支持环境变量或受限权限配置文件；设置 JSON 与收藏夹限制 `1 MiB`，诊断与归档清单采用有界普通文件读取，拒绝符号链接并使用唯一临时文件原子写入。
- **隐私脱敏边界**：HTTP 调试响应头/体默认脱敏；诊断包错误信息自动脱敏本机数据目录路径，默认不导出原始载荷、数据库实体、目标地址与凭据；AI 诊断发送前须经用户确认。
- **软件内安全更新（`core/update*.go`）**：更新前校验发布清单与更新包 `SHA-256`；解压前检查 ZIP 条目数与解压总量，严格拒绝路径穿越（`../`）、符号链接、重复路径与不安全文件类型；原子替换仅作用于程序与静态资源，**绝对隔离用户数据目录与 `data/`**，替换失败自动回滚恢复原版本。

---

## 8. 后续演进路线

| 阶段 | 重点建设内容 |
| :--- | :--- |
| **P0：发布与诊断底座** | 推进 `v1.1.3` 更新安全与回归收口；落地 `core/diag_snapshot.go` 多会话快照与帧 Diff 底座及 `.seraw` EVR1 规范对齐 |
| **P1：规则预判与 Sidecar 联动** | 落地 `core/diag_rules.go`（粘包/CRC/桥接环路/重连风暴）、`core/diag_sidecar_link.go` 与脱敏 AI 证据包预览确认；扩展常用工业帧轻量字段高亮 |
| **P2：跨端面板与模板协作** | 接入 Windows / macOS 单视图诊断联动与 Linux CLI JSON 输出；评估复用 `core/engine` 与 `core/*_v16` 的本地 Web 控制台及脱敏会话模板同步 |

---

## 9. 参考文档与修订记录

### 9.1 参考文档

1. [SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)
2. [工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)
3. [CommBox（serial-tool）仓库 README](https://github.com/xiaolengWangWang/serial-tool/blob/main/README.md)
4. [VirtualCOM 仓库](https://github.com/xiaolengWangWang/virtualcom)
5. [CommBox v1.1.2 Release](https://github.com/xiaolengWangWang/serial-tool/releases/tag/v1.1.2)

### 9.2 修订记录

| 文档版本 | 产品基线 | 日期 | 修订内容 |
| :--- | :--- | :--- | :--- |
| v1.2.0 | CommBox v1.1.2 · VirtualCOM v0.2.3 | 2026-12-18 | 新增 3.4 节「诊断联动工作台（多会话快照/帧 Diff、粘包/CRC/桥接规则、Sidecar v2 证据联动）」，同步第 4 节架构、第 8 节路线与 `README.md` |
| v1.1.0 | CommBox v1.1.2 · VirtualCOM v0.2.3 | 2026-12-16 | 按四软件统一 9 节骨架重构；将 VirtualCOM 联动并入第 3 节；对照 `serial-tool` 真实源码补全 `core/` 与 `apps/` 模块映射、`.seraw` 衔接、v1.1.2 发行资产清单及参考文档节 |
| v1.0.0 | CommBox v1.1.2 · VirtualCOM v0.2.3 | 2026-12-16 | 建立 CommBox 与 VirtualCOM 初始产品架构、SQLite v1.6.0、脱敏诊断包与安全更新设计基线 |
