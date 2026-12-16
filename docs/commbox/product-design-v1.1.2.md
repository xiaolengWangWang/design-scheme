# CommBox / VirtualCOM 产品与技术设计方案

> **文档版本：v1.0.0**
> **产品基线：CommBox v1.1.2 · VirtualCOM v0.2.3**
> **基线提交：`1198d80665a02e0f6d8743f6b4797ba7161e7272`**
> **软件仓库：`xiaolengWangWang/serial-tool`（VirtualCOM 独立仓库：`xiaolengWangWang/virtualcom`）**
> **设计归档仓库：`xiaolengWangWang/design-scheme`**
> **范围：产品定位、核心功能设计、总体架构、SQLite v1.6.0 存储内核、AI 诊断、跨平台实现与演进路线**

本文档作为 CommBox（含内置 VirtualCOM 虚拟串口联动模块）的产品与技术设计方案，统一阐述产品功能边界、模块架构、SQLite v1.6.0 存储与诊断包规范、安装升级安全机制及跨平台实现方案。

---

## 1. 产品定位与设计目标

CommBox 面向工业现场工程师、嵌入式开发者与联调人员，定位为**跨平台串口、网络（TCP / UDP / HTTP）与虚拟串口一体化通信调试、抓包分析及 AI 诊断工具**。

### 1.1 核心目标

1. **多协议统一会话**：在同一工作台内管理串口、TCP Client/Server、UDP、HTTP 客户端及 VirtualCOM 虚拟串口，支持多会话并发运行与独立收发。
2. **原生字节零篡改**：完整保留串口原生 I/O 字节与 TCP/UDP 传输字节，HEX / ASCII / UTF-8 显示切换仅作用于视图层，不修改原始数据。
3. **高效调试辅助**：支持多组定时发送、周期轮询、条件自动应答、定向转发（会话桥接）及常用报文收藏，减少重复联调动作。
4. **可追溯的存储与证据链**：统一接入 SQLite v1.6.0 存储内核，实现会话、事件与原始字节载荷的异步批量落盘、50 MiB 自动切卷、跨卷查询与故障恢复。
5. **可控的 AI 辅助分析**：支持 DeepSeek / OpenAI 兼容接口（含流式输出与 PDF/文档上下文），分析前默认脱敏并经过用户确认，AI 仅提供只读诊断建议，不触发设备发送。
6. **安全的绿色升级与双模式部署**：支持 portable 绿色目录模式与系统用户目录模式，更新包具备完整度与安全校验及失败回滚能力。

### 1.2 设计原则

- **协议事实优先**：原始字节流、方向（TX/RX）、精确时间戳与会话 UID 优先于上层解析与推测结论。
- **解析与证据分离**：结构化解码或 AI 分析失败不得影响原始通信帧的落盘与展示。
- **共核分端架构**：通信引擎、会话状态机、HTTP/cURL 构造器、SQLite v1.6.0 存储与脱敏诊断逻辑集中在 `core/`，各端 UI 仅负责交互呈现与系统原生能力适配。
- **会话代次隔离**：连接断开或重连后更新连接代次（epoch）与会话 UID，避免旧连接残留回调误关闭或污染新会话。
- **安全默认开启**：敏感凭据采用系统级加密存储，诊断导出默认执行路径与敏感字段脱敏，更新包严格拦截路径穿越与符号链接。

---

## 2. 产品功能设计

### 2.1 通信连接与多会话管理

- **支持传输类型**：
  - **串口（Serial）**：自动枚举系统串口，支持波特率、数据位（5/6/7/8）、校验位（None/Odd/Even/Mark/Space）、停止位（1/1.5/2）及 DTR/RTS 流控状态控制。
  - **TCP Client / TCP Server**：支持 IP 与域名解析、多客户端接入管理、断开自动重连（可配置重连间隔与策略）。
  - **UDP**：支持单播、广播及指定远端目标地址/端口的动态切换。
  - **HTTP / HTTPS 调试**：内置请求构造器（GET/POST/PUT/DELETE/PATCH 等）、Header/Query/Body 编辑、cURL 命令双向导入导出及响应头/体脱敏展示。
  - **VirtualCOM 虚拟串口**：Windows 下联动 `virtualcom` 用户态虚拟串口驱动/服务管理虚拟串口对（COMx ↔ COMy）；macOS/Linux 下支持基于 PTY（伪终端）创建本地虚拟串口对用于无硬件闭环测试。
- **多会话生命周期**：
  - 每个连接实例分配全局唯一的 `session_uid` 与单调递增的连接 `epoch`。
  - 支持多会话标签页/列表切换，各会话拥有独立的收发缓冲区、统计计数器与定时任务。
  - 被动断开（远端关闭、拔线、驱动异常）与主动断开均准确触发 `DISCONNECTED` / `SESSION_ENDED` 事件并归属至原 `session_uid`。

### 2.2 数据收发与视图展示

- **接收区**：
  - 支持 HEX、ASCII、UTF-8 多编码实时切换与自动换行控制。
  - 支持按帧间隔分包显示（Frame Gap / 超时断帧）、时间戳显示、TX/RX 方向标记与字节搜索过滤。
  - 高吞吐下采用有界环形缓冲与按帧刷新节流，避免海量串口/TCP 数据阻塞 UI 主线程。
- **发送区**：
  - 支持 HEX（自动校验偶数长度与合法十六进制字符）与文本模式，可选自动追加 `\r\n`、`CRC16 (Modbus)` 或自定义校验尾。
  - **多组定时发送**：支持配置多条独立发送项、自定义周期（ms）、发送次数限制及启停开关。
  - **自动应答与桥接转发**：支持按匹配规则（包含/前缀/正则/HEX 匹配）触发自动回复；支持将某会话接收的字节流透明转发至另一指定会话（如 TCP ↔ 串口透传调试）。
  - **报文收藏夹**：支持将常用指令按分组持久化保存（JSON 格式，限制文件大小与安全原子写入）。

### 2.3 统计、日志与协议分析

- **实时链路统计**：独立统计累计发送/接收字节数、帧数、实时速率（B/s）及错误计数，支持一键清零。
- **确定性规则分析（`core/analysis.go` & `core/database_analysis.go`）**：
  - 对粘包/断帧、常见 Modbus RTU/TCP 帧结构、校验异常、高频重连与超时模式进行本地规则识别。
  - 支持直接对历史 SQLite 卷中的会话流量进行离线统计与异常分布分析。

### 2.4 AI 通信诊断助手

- **接入能力**：支持配置 DeepSeek 及兼容 OpenAI Chat Completions 协议的 Endpoint 与模型，支持流式（SSE）输出、中断取消与 Markdown 渲染。
- **凭据安全存储**：
  - Windows 平台使用当前用户 `DPAPI` 加密保存 API Key；
  - 其他平台支持环境变量注入或受限权限本地配置文件，配置读取限制 1 MiB 且拒绝符号链接。
- **证据冻结与隐私边界**：
  - AI 诊断基于显式选取的会话摘要、统计指标、错误事件与用户授权的报文片段构建快照；
  - 诊断结论仅输出问题定位、可能原因与排查建议，无任何调用发送或修改连接配置的权限。

---

## 3. 总体技术架构

### 3.1 分层架构

```text
CommBox / VirtualCOM
|
+-- 平台应用入口 (apps/)
|   +-- apps/windows   Windows 原生桌面 GUI（FNE / Win32 控件与自绘布局 + 内嵌使用手册）
|   +-- apps/macos     macOS 原生桌面 GUI（Go + Cocoa / Objective-C 桥接）
|   +-- apps/linux     Linux CLI 与轻量交互入口
|   +-- apps/android   移动端预留适配层
|   +-- apps/harmony   鸿蒙端预留适配层
|
+-- 核心业务与引擎层 (core/)
|   +-- engine.go            多会话调度、收发管线、定时器、自动应答与桥接转发
|   +-- connections.go       串口 / TCP / UDP / 虚拟串口连接生命周期与 epoch 隔离
|   +-- disconnect.go        主被动断开幂等收敛与状态同步
|   +-- http_request.go      HTTP/HTTPS 请求执行、cURL 解析与响应脱敏 (http_redact.go)
|   +-- vserial.go           VirtualCOM / PTY 虚拟串口创建、配对与状态查询
|   +-- analysis.go          本地通信帧与异常规则分析
|   +-- update.go / install  更新清单校验、ZIP 安全解压、原子替换与失败回滚
|   +-- secret.go            跨平台 API Key 加密与安全存取
|
+-- SQLite v1.6.0 存储内核 (core/*_v16.go)
    +-- storage_v16.go       Schema v2 初始化、单写连接池与有界只读连接池
    +-- recorder_v16.go      4096 有界写队列、批量事务提交与统计计数
    +-- engine_store_v16.go  引擎事件桥接、Sidecar v2 失败批次持久化与 Lease 协调
    +-- volume_manager_v16   50 MiB 自动切卷、活跃卷切换与只读历史卷挂载
    +-- query_v16.go         跨卷连续检索、会话与事件时间线查询
    +-- archive_v16.go       封存卷 gzip 压缩归档与 SHA-256 清单生成
    +-- recovery_v16.go      崩溃恢复、Sidecar v2 校验与幂等重放
    +-- diagnostics_v16.go   脱敏诊断 ZIP 生成（硬链接 + O_EXCL 回退复制）
```

### 3.2 模块职责与边界约束

| 目录/模块 | 职责说明 | 架构约束 |
| :--- | :--- | :--- |
| `core/engine*.go` | 会话收发调度、定时发送、转发、事件派发 | 纯 Go 实现，不依赖任何平台 GUI 库 |
| `core/*_v16.go` | SQLite v1.6.0 存储、切卷、归档、恢复与诊断包 | 统一使用纯 Go 驱动 `modernc.org/sqlite`，无 CGO 依赖 |
| `core/update*.go` | 版本检查、SHA-256 校验、ZIP 安全提取与回滚 | 拒绝路径穿越、符号链接及非法文件类型；不触碰用户数据目录 |
| `core/safe_file.go` | 有界普通文件读取与原子临时文件写入 | 防止固定临时文件竞态与符号链接替换 |
| `apps/windows/` | Windows 桌面工作台、DPI 缩放适配、内嵌手册与 VirtualCOM 管理界面 | UI 线程禁止同步阻塞网络或磁盘 I/O |
| `apps/macos/` | macOS Cocoa 原生窗口、流式 AI 面板与 PTY 虚拟串口界面 | 通过 CGO 仅桥接 AppKit 视图，业务逻辑下沉至 `core/` |
| `apps/linux/` | Linux 命令行工具（AMD64 / ARM64） | 支持无头环境串口/网络调试与 SQLite v1.6.0 记录 |

---

## 4. SQLite v1.6.0 存储与诊断设计

CommBox v1.1.2 已完整落地 SQLite v1.6.0（Schema v2）统一存储内核，并保持与旧版数据库文件物理隔离（不自动覆盖或原地迁移旧库）。

### 4.1 运行目录模式

- **Portable 绿色模式**：当程序所在目录存在 `portable.mode` 标记文件（或处于绿色解压运行目录）时，数据、日志与配置保存在程序同级 `data/` 目录下；升级替换程序文件时完整保留 `data/`。
- **用户目录模式**：默认将数据库卷、归档与配置存放于操作系统标准应用数据目录，支持多实例文件锁（`store_lock`）协调。

### 4.2 核心数据表（Schema v2）

| 表名 | 职责 | 关键字段与设计约束 |
| :--- | :--- | :--- |
| `schema_migrations` | 版本与迁移元信息 | 记录 `schema_version = 2`、创建时间及校验摘要 |
| `sessions` | 通信会话主表 | `session_uid` 全局唯一，记录传输类型、目标端点、串口参数、起止时间与统计摘要 |
| `events` | 统一通信事件表 | 记录 `SESSION_STARTED/ENDED`、`CONNECTED/DISCONNECTED`、`TX/RX`、`ERROR`、`ARCHIVE_ROTATED` 等事件；区分设备发生时间 `occurred_at` 与落盘时间 `recorded_at` |
| `event_payloads` | 原始字节大载荷表 | 存储原始 TX/RX 字节流，支持按阈值压缩（显式记录 `codec`）及 SHA-256 校验，通过 `payload_uid` 与 `events` 关联 |
| `archive_meta` | 卷与归档元数据 | 记录 `volume_uid`、卷序号、起止时间、文件大小、活跃/封存状态及前驱后继卷链 |

### 4.3 写入并发与可靠性机制

- **连接池隔离**：单写连接（`MaxOpenConns = 1`）配合有界只读连接池；切卷时先完成新卷建表与健康检查，再通过读写锁切换句柄并等待存量只读查询结束。
- **异步有界队列**：写队列容量 `4096`，按批次与时间窗口刷盘；独立维护 `accepted`、`rejected_full`、`rejected_closed`、`rejected_write_failed`、`committed`、`uncommitted`、`outcome_unknown` 指标。
- **Sidecar v2 失败批次保护**：
  - 批次写入失败时持久化为 Sidecar v2 文件（单文件上限 `256 MiB`），JSON 内嵌完整 `SHA-256` 校验值；
  - 启动时不自动静默重放失败批次，提供显式核对与幂等恢复接口，防止重复写入或数据污染。

### 4.4 50 MiB 自动切卷与归档

- 当前活跃数据库卷达到 **50 MiB** 阈值时自动触发切卷，创建新卷并更新 `archive_meta` 索引。
- 历史封存卷支持后台 `gzip` 压缩归档并生成 `SHA256SUMS` 清单；`query_v16` 支持跨活跃卷与历史只读卷的连续分页查询。

### 4.5 脱敏诊断包（`diagnostics_v16.go`）

- 导出为独立 ZIP 诊断包，优先使用硬链接创建快照，在跨分区或不支持硬链接的文件系统上自动回退至 `O_EXCL` 独占复制，失败时自动清理半成品文件。
- **默认脱敏规则**：自动剔除原始通信载荷、数据库实体文件、归档包、目标 IP/端口/主机名、串口设备路径、本机用户目录前缀及密码/API Key，仅保留脱敏元数据、存储队列统计、完整性检查结果与文件 SHA-256 清单。

---

## 5. VirtualCOM 虚拟串口联动设计

- **独立版本管理**：VirtualCOM 保持独立版本号（当前基线 `v0.2.3`），不随 CommBox 维护版本强制捆绑升级。
- **双平台实现路径**：
  - **Windows**：通过 `core/vserial_windows.go` 与 `apps/windows/virtualcom_ui.go` 调用 VirtualCOM 用户态驱动接口，支持创建/删除虚拟串口对、查看驱动安装状态与端口占用状态，并在 CommBox 会话下拉列表中直接一键连接虚拟端口。
  - **macOS / Linux**：通过 `core/vserial_unix.go` 分配 POSIX PTY 主从设备对（`/dev/ttys*` / `/dev/pts/*`），无需内核驱动即可在本地模拟双串口互连通信。

---

## 6. 跨平台交付形态与差异

| 平台 | 构建产物 | 核心界面与能力 | 平台差异说明 |
| :--- | :--- | :--- | :--- |
| **Windows x64** | 完整版 ZIP / 独立 GUI ZIP | 原生桌面工作台、内嵌使用手册、VirtualCOM 管理、DPAPI 密钥加密、软件内安全更新 | 功能全集基线；版本资源由 `goversioninfo` 嵌入 PE `VERSIONINFO` |
| **macOS** | Intel DMG / Apple Silicon DMG | 原生 Cocoa 桌面窗口、PTY 虚拟串口、流式 AI 面板、SQLite v1.6.0 | 使用 ad-hoc 签名；采用 DMG 手动覆盖升级，不提供 Windows 驱动级 VirtualCOM |
| **Linux** | AMD64 / ARM64 单文件二进制 | CLI 调试与自动化采集、SQLite v1.6.0 落盘、串口与 TCP/UDP 收发 | 无桌面 GUI；适合工控机、边缘网关与无头环境长期采集 |

---

## 7. 安装与软件内安全更新设计

- **完整性与信任校验**：更新前校验发布清单与更新包 `SHA-256`，仅接受受信任发布源。
- **压缩包安全边界**：解压前逐项检查 ZIP 条目数量、总解压大小，严格拒绝路径穿越（`../`）、符号链接、重复条目与非白名单可执行/资源文件类型。
- **原子替换与回滚**：仅替换程序二进制与静态资源文件，**绝对隔离用户数据目录与 `data/` 目录**；替换中途发生 I/O 或权限错误时自动回滚已覆盖文件并恢复原版本。

---

## 8. 后续演进方向

1. **协议解析插件化**：在保持原生字节零篡改的前提下，扩展常用工业帧（Modbus RTU/ASCII、DL/T645、自定义定长/分隔符帧）的轻量字段高亮与实时数值解码视图。
2. **Linux Web 轻量控制台**：评估为 Linux 边缘设备提供与桌面端核心一致的本地 Web 调试界面，复用 `core/engine` 与 `core/*_v16` 存储内核。
3. **跨设备会话模板同步**：支持导出/导入脱敏后的连接配置、定时发送组与自动应答规则包，便于现场团队快速复用联调模板。

---

## 9. 变更记录

| 版本 | 基线软件版本 | 说明 |
| :--- | :--- | :--- |
| v1.0.0 | CommBox v1.1.2 · VirtualCOM v0.2.3 | 建立 CommBox 与 VirtualCOM 产品架构、SQLite v1.6.0 存储内核、脱敏诊断包、安全更新及跨平台实现设计基线 |
