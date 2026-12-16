# Modbus AI Studio 产品与技术设计方案

> **文档版本：v2.8.7**
> **产品基线：Modbus AI Studio v2.8.5（同步 main 依赖更新）**
> **软件仓库：`xiaolengWangWang/modbus-ai-studio`**
> **设计归档仓库：`xiaolengWangWang/design-scheme`**
> **范围：产品定位、版本基线、协议与核心功能、真实包架构与模块边界、SQLite v1.6.0 与 `.mbraw`/PCAPNG 证据体系、跨平台交付矩阵、安全更新机制与演进路线**

本文档统一定义 Modbus AI Studio 的产品边界、核心功能、真实代码分层与模块职责、SQLite v1.6.0 证据存储落地架构、跨平台交付形态差异及后续演进方向。

---

## 1. 产品定位与设计约束

### 1.1 产品定位

Modbus AI Studio 面向工业现场工程师、自动化调试与运维人员，定位为**跨平台 Modbus 通信调试、工程值读取、控制验证与故障诊断工具**。核心工作流：

1. 配置 TCP / 串口连接参数，建立与 PLC、仪表、网关或串口服务器的通信。
2. 通过协议识别、从站地址/串口扫描与底部停靠「检测寄存器」标签页，快速定位可读功能码与地址范围，并按可读范围一键新建读取表。
3. 导入点表映射工程值，在多读取窗口中独立轮询并实时查看原始寄存器与多字节序解析结果。
4. 对可写点位执行预览、人工确认、单次写入与 `0 / 200 / 1000 ms` 回读验证。
5. 通过 SQLite v1.6.0 与 EVR1 / PCAPNG 证据链路持久化报文、异常与故障窗口，支持跨卷历史检索、离线回放与只读 AI 辅助诊断。

### 1.2 核心设计约束与非目标

- **聚焦调试工具**：不扩展为 PLC 编程软件或生产级组态平台。
- **紧凑布局稳定**：保持顶部连接栏、顶部操作栏、中央多读取区、底部报文/检测停靠区、右侧解析面板与状态栏结构；高频操作直达主工作区，低频操作收纳至菜单或二级面板。
- **协议事实优先**：原始请求、响应、异常码与时间戳优先于推测性结论；解析失败或解析器升级不破坏原始证据。
- **平台共核**：协议编解码、点表解析、寄存器检测、控制回读、规则诊断与存储内核在桌面端、Linux Web 与 CLI 共用。
- **安全与只读 AI**：写入须经预览与人工确认，写超时禁止自动重放；AI 仅基于用户授权的冻结证据输出只读诊断建议，禁止触发设备写入或修改连接参数。

---

## 2. 版本基线与技术栈

### 2.1 工具链与核心依赖基线

- **Go 工具链**：Go `1.26.12`；Windows 兼容版采用 `go-legacy-win7` `1.26.12-1`。
- **核心依赖**：
  - 存储驱动：`modernc.org/sqlite v1.60.1`（纯 Go，无 CGO 依赖）
  - 桌面 GUI：`fyne.io/fyne/v2 v2.8.1`
  - 串口与底层组件（已同步至 `main`）：`go.bug.st/serial v1.8.0`、`golang.org/x/sys v0.51.0`、`github.com/go-text/typesetting v0.3.5`

### 2.2 v2.8.5 核心能力更新（含合并的原 v2.8.4 内容）

- **底部停靠「检测寄存器」标签页**：
  - 桌面版与 Linux Web 版将寄存器检测从弹窗移入底部停靠标签页，集中承载参数配置、行内错误提示、实时进度、检测结果、按可读范围新建读取表与检测报告下载，检测期间不遮挡主工作区；顶部与读取区保留状态入口与完成提示。
  - 桌面端支持窄宽度下面板控件与结果按钮整体包裹滚动，并在寄存器检测运行期间与站号搜索、串口参数扫描、诊断计数器读取做互斥提示，防止共享连接并发冲突。
  - Linux Web 版将报告备注与结果操作移出启动表单以防回车误触发重测；引入递增请求序号丢弃过期结果响应，并在发起新检测、结果变更或重进工作区时清空隐藏旧结果区。
- **Linux Web 银河麒麟与小屏自适应**：适配 `1366×768`、`1024×650`、`800×600`、`800×480`、`640×400`、`480×360`、`360×320` 七种视口尺寸；窄/矮窗口下连接栏可折叠并保留恢复入口，连接栏、报文区、对话框与采集区按视口收缩，避免横向溢出。
- **工作区与 SQLite v1.6.0 证据存储体系**：分离应用配置库（`internal/appstore`）与报文记录库（`internal/recorder` + `internal/recorder/v16`），落地 EVR1 原始段写入、PCAPNG 网络抓包索引、故障前后自动窗口、Capture Gap 追踪、跨卷检索与封存归档恢复链路。

---

## 3. 核心功能与协议设计

### 3.1 通信连接与扫描

- **协议形态**：Modbus TCP、RTU over TCP、ASCII over TCP、Modbus RTU 串口、Modbus ASCII 串口。
- **辅助探测**：支持协议自动识别（`internal/detect`）、从站地址扫描与串口参数扫描（`internal/slavescan`）、TCP 断线自动重连及内置换热站模拟器（`internal/simulator`）。
- **代次隔离**：明确区分未连接、连接中、已连接、连接失败、断开和重连中；每次重连递增 `connection_generation`，隔离旧连接残留响应；连接期间锁定协议与目标参数，允许动态调整响应超时。

### 3.2 多窗读取、点表与工程值解析

- **多窗轮询**：支持 FC01~FC04，多读取窗口独立轮询周期，支持暂停、继续、层叠、平铺、调整大小与最大化。
- **地址与类型**：支持手册地址、协议零基 Offset、十六进制地址；支持 `BOOL`、`INT16`、`UINT16`、`INT32`、`UINT32`、`FLOAT32`、`INT64`、`UINT64`、`FLOAT64`、`HEX`、`BINARY`、`ASCII` 及点表字符串，支持 16/32/64 位多种字节序与单窗混合类型配置。
- **精度与异常处理**：64 位整数在展示、存储与导出链路中保留精确十进制值；超时、无响应、异常码、解析失败与无效值独立标识；读取失败保留上次有效值并标异常，不伪装为新采集值。
- **点表管理（`internal/points`）**：支持 CSV、XLSX 与平台设备属性表导入，导入前执行地址冲突与多寄存器占用校验（失败不破坏现有点表）；支持按点表补建读取窗口、换算工程值及分段读取/检测，原始值、工程值、倍率与单位全程可追溯。

### 3.3 控制写入与回读验证

- 支持 FC05、FC06、FC15、FC16 与点表工程值换算写入；只读模式在发送前直接拦截一切写操作与危险自定义请求。
- 写入前校验点表范围与类型，展示目标值与报文预览，经人工确认后发送；写超时禁止自动重放。
- 写入后按 **0 ms / 200 ms / 1000 ms** 采样回读，判定为 `PASS`、未生效、被覆盖、值不符、无法判断或协议拒绝；回读失败仅标记无法判断，条件允许时经二次确认恢复原值。
- 同一控制动作的请求、应答、回读与结论通过 `control_group` 关联；连接代次变化时自动取消或失效旧控制任务。

### 3.4 寄存器检测、规则诊断、趋势与 AI

- **寄存器检测（`internal/probe`）**：支持 FC01~FC04 的自动定位、逐个寄存器、按点表分段、逐点独立验证与快速排查，桌面、Web 与 CLI 共用核心算法；检测停止后保留已完成结果并标注未检测范围，支持结果比对与报告导出。
- **规则诊断与实时报文（`internal/diagnose`）**：识别超时、晚到响应、异常码、CRC/LRC 错误、连接断开、地址偏移、功能码不支持、设备忙与数量限制，结论回指原始证据；采集报文与控制报文独立切换，支持方向/错误筛选、字节搜索与 MBAP/PDU/CRC 解析。
- **实时趋势（`internal/trend`）**：复用当前轮询数据绘制趋势（最多 8 个同单位连续数值测点，环形缓冲 1200 行），不额外发包；支持 CSV、XLSX、JSON 导出及 JSON 离线重开。
- **AI 只读诊断（`internal/ai`）**：支持 DeepSeek API Key 与模型配置、连接测试、冻结证据快照、发送前预览、证据编号引用校验及报告复制/导出。

---

## 4. 总体技术架构与模块边界

### 4.1 分层架构

```text
Modbus AI Studio
│
├── 产品入口（cmd/）
│   ├── cmd/modbus-ai      Windows（标准版 / Win7 兼容版）与 macOS（Intel / Apple Silicon）桌面 GUI
│   ├── cmd/modbus-web     Linux Web 服务端（x64 / arm64 / loong64）
│   ├── cmd/modbus-cli     跨平台命令行工具
│   └── cmd/modbus-sim     独立换热站模拟从站与故障注入工具
│
├── 交互与运维层（internal/）
│   ├── internal/ui        桌面工作台、底部停靠检测标签页、多窗管理与低眩光柔色主题
│   ├── internal/web       Linux Web API、七档视口自适应前端、递增序号防过期响应
│   ├── internal/update    更新下载校验、安装互斥锁与跨平台替换回滚
│   └── internal/edition / internal/eta   版本形态定义与任务耗时预估
│
├── 统一业务与诊断层（internal/）
│   ├── internal/points    点表导入校验、工程值换算与分段映射
│   ├── internal/control   单次写入、0/200/1000ms 回读采样与控制组判定
│   ├── internal/probe     FC01~FC04 寄存器检测、快速排查、结果比对与报告生成
│   ├── internal/diagnose  确定性规则故障诊断
│   ├── internal/trend     轮询复用趋势缓存与多格式导出
│   ├── internal/ai        DeepSeek 客户端、证据冻结与引用校验
│   ├── internal/simulator 换热站模拟从站与故障注入
│   └── internal/devicecapture  设备级抓包会话协调
│
├── 协议与传输层（internal/）
│   ├── internal/modbus    MBAP / PDU / RTU & ASCII 帧编解码、CRC/LRC、类型与字节序
│   ├── internal/transport TCP / 串口连接与超时控制
│   ├── internal/detect    协议自动识别
│   └── internal/slavescan 从站地址与串口参数扫描
│
└── 双库存储与证据层（internal/）
    ├── internal/appstore  工作区与应用配置独立 SQLite 存储
    ├── internal/recorder/v16  纯 Go SQLite v1.6.0 核心（单写/只读池、异步队列、原子切卷）
    └── internal/recorder  EVR1(.mbraw) 写入、PCAPNG 索引与恢复、故障窗口、Capture Gap、跨卷检索、封存归档与诊断包
```

### 4.2 核心模块职责与约束

| 模块 | 主要职责 | 架构约束 |
| :--- | :--- | :--- |
| `internal/modbus` | 协议帧、功能码、地址与数据类型/字节序解析 | 纯 Go 实现，不依赖 GUI |
| `internal/transport` | TCP、串口传输字节与超时管理 | 不维护 UI 状态 |
| `internal/detect` / `internal/slavescan` | 协议识别、从站地址与串口参数扫描 | 结果结构化；与寄存器检测互斥调度 |
| `internal/points` | CSV/XLSX/属性表导入校验与工程值换算 | 导入失败不破坏现有点表与读取窗口 |
| `internal/control` | 写入预览、回读采样与控制组判定 | 禁止写超时自动重放，绑定连接代次 |
| `internal/probe` | 寄存器检测核心、结果比对与报告导出 | 桌面、Web 与 CLI 共用同一实现 |
| `internal/appstore` | 工作区元数据与本地应用配置持久化 | 与通信报文库物理分离 |
| `internal/recorder/v16` | SQLite v1.6.0 Schema、单写/有界只读池、异步队列与原子切卷发布 | 独立 schema，不原地改造旧 `packets.db` |
| `internal/recorder` | EVR1/PCAPNG 证据管道、故障前后窗口、Capture Gap、跨卷检索、封存归档与脱敏诊断包 | 先同步原始段再提交索引；失败批次保留不静默重放 |
| `internal/update` | 更新下载安全校验、安装锁与失败回滚 | 拒绝路径穿越与符号链接，隔离用户数据目录 |
| `internal/ui` / `internal/web` | 桌面 GUI 与 Linux Web 交互呈现 | UI 线程不做阻塞 I/O，业务逻辑下沉核心包 |

---

## 5. SQLite v1.6.0 与原始证据衔接

通用建表 DDL、EVR1 封装（72 字节文件头 / 88 字节记录头 / 12 字节尾部）、PCAPNG 独立登记与崩溃对账协议以《[SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)》及《[工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)》为权威依据。本节说明 Modbus 专属格式与代码模块映射。

### 5.1 Modbus 专属证据与双库隔离

- **应用库与报文库分离**：`internal/appstore` 管理工作区与界面配置；`internal/recorder/v16` 与 `internal/recorder` 管理通信事件与原始证据，避免 UI 配置读写干扰高频报文写盘。
- **新旧报文库隔离**：SQLite v1.6.0 统一卷（`unified_schema.go` / `v16/schema.go`）与旧版 `packets.db` 物理分离，不在启动时原地改表；旧库保持只读兼容，历史导入通过独立迁移路径执行且不修改源库。
- **`.mbraw` 与 PCAPNG 分层**：
  - 应用层原始段（`.mbraw`，由 `evidence_evr.go` / `evr_live_store.go` 实现）逐字节保存 Modbus TCP（MBAP + PDU）与串口 RTU/ASCII（含 CRC/LRC）帧，解析失败或解析器升级不改动原始字节。
  - 网络层抓包（PCAPNG，由 `evidence_pcapng.go` / `network_live.go` / `pcapng_recovery.go` 实现）保持标准 block 格式独立登记，不套用 EVR1 封装。
- **日志与异常码边界**：高频轮询样本写入数据表而不逐点输出 INFO 日志；Modbus Exception Code（如 `0x01`~`0x0B`）与原始响应帧独立关联，不被通用错误码替代。

### 5.2 核心存储能力与源码映射

| 能力域 | 对应源码模块 | 落地机制说明 |
| :--- | :--- | :--- |
| **驱动与连接池** | `v16/driver.go`、`v16/store.go`、`v16/async.go` | 纯 Go `modernc.org/sqlite v1.60.1`，单写连接 + 有界只读池、4096 有界队列、失败批次保留与 `outcome_unknown` 禁重放 |
| **卷目录与跨卷检索** | `v16/volume.go`、`volume_catalog.go`、`multi_volume_search.go`、`joint_history.go` | 原子切卷发布、活跃卷/历史只读卷统一目录与跨卷联合历史检索 |
| **EVR1 与 PCAPNG 管道** | `evidence_pipeline.go`、`evr_live_store.go`、`network_live.go`、`pcapng_recovery.go` | 先追加并同步原始段再提交 SQLite 索引；支持崩溃扫描对账与 PCAPNG 恢复 |
| **故障窗口与 Capture Gap** | `auto_fault_window.go`、`fault_window.go`、`capture_gap.go`、`evidence_space.go` | 异常触发故障前后冻结窗口、窗口引用保护（`evidence_archive_holds.go`）、队列/磁盘/丢包 Gap 显式计数 |
| **封存归档与诊断包** | `evidence_seal.go`、`evidence_bundle.go`、`snapshot_archive.go`、`diagnostic_package.go` | 封存卷登记、完整证据打包与恢复、默认脱敏诊断包导出与 SHA-256 清单 |

---

## 6. 跨平台交付形态与差异矩阵

| 平台 | 正式发行资产（v2.8.5） | 核心能力与适配要点 | 差异与限制说明 |
| :--- | :--- | :--- | :--- |
| **Windows 标准版** | `ModbusAIStudio-2.8.5-Windows-x64.zip` | 全量桌面工作台、底部停靠检测标签页、串口、系统托盘、DPAPI 密钥加密、应用内安全更新、低眩光柔色主题 | 功能全集基线 |
| **Windows 兼容版** | `ModbusAIStudio-2.8.5-Windows-x64-Compat.zip` | `go-legacy-win7` 工具链构建、软件渲染与便携数据模式 | 面向 Win7 等旧工业主机环境 |
| **macOS** | `ModbusAIStudio-2.8.5-macOS-Intel.dmg`<br>`ModbusAIStudio-2.8.5-macOS-AppleSilicon.dmg`<br>（各附 `-differences.md`） | 原生桌面 GUI、串口权限适配、`.app` 更新 | 凭据采用会话密钥或 `DEEPSEEK_API_KEY` 环境变量；差异详见随包 `-differences.md` |
| **Linux Web** | `ModbusAIStudio-Web-2.8.5-Linux-{x64,arm64,loong64}.tar.gz`<br>（各附 `-differences.md`） | TCP/串口多窗读取、点表读写与回读、底部标签页寄存器检测、七档小屏自适应、口令与可配置 HTTPS、多浏览器状态共享 | 不含系统托盘、桌面 AI 助手、DPAPI 与桌面实时趋势同构界面；差异详见随包 `-differences.md` |
| **CLI（`modbus-cli`）** | `modbus-cli-2.8.5-{windows-x64,macos-x64,macos-arm64,linux-x64,linux-arm64}` | `read` / `write` / `detect` / `scan` / `raw` / `points` / `get` / `set` / `probe`、JSON 输出、收发跟踪、报告导出与退出码 | 无 GUI，面向脚本与无头排查 |

---

## 7. 安全、隐私与软件内更新机制

- **写入与只读保护**：全局只读模式在发送前拦截全部写操作与危险自定义帧；写入需预览目标值与报文并经人工确认，严格绑定 `connection_generation`，写超时禁止自动重放。
- **凭据与隐私脱敏**：
  - Windows 使用当前用户 `DPAPI` 加密保存 DeepSeek API Key；macOS 使用会话密钥或环境变量注入。
  - AI 诊断与诊断包导出默认隐去寄存器值、原始报文、主机名/IP、串口路径、本地目录、点表名与 API Key，敏感项须由用户显式勾选并在发送/导出前预览。
- **软件内安全更新（`internal/update`）**：
  - 下载前校验发布清单与更新包 `SHA-256`，严格限制下载边界并校验压缩包条目合法性，拒绝路径穿越（`../`）、符号链接与非白名单文件。
  - 通过安装互斥锁防止并发更新冲突；更新替换仅作用于程序文件，隔离用户工作区与 SQLite 数据目录；替换中途失败自动回滚恢复原版本。

---

## 8. 后续演进路线

| 阶段 | 重点建设内容 |
| :--- | :--- |
| **P0：历史与证据体验深化** | 在桌面端与 Web 端完善跨卷联合历史检索、控制组完整回放与数据库运行状态面板（活动卷、队列水位、写入错误与磁盘空间）；深化旧库独立迁移工具的差异预览与断点续迁 |
| **P1：趋势与协议诊断增强** | 扩展多窗口历史趋势对比、断线/无效值可视化与时间范围检索；深化 `.mbraw` 应用帧与 PCAPNG 网络层抓包在 UI 中的联动排查视图 |
| **P2：AI 与跨平台一致性** | 支持协议诊断模板、证据差异对比与报告版本化；补齐 macOS 持久化安全凭据存储并按需评估 Web 端只读 AI 诊断；持续同步三端错误码结构与随包平台差异文档 |

---

## 9. 参考文档与修订记录

### 9.1 参考文档

1. [SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)
2. [工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)
3. [Modbus AI Studio 仓库 README](https://github.com/xiaolengWangWang/modbus-ai-studio/blob/main/README.md)
4. [Modbus AI Studio 平台差异文档目录](https://github.com/xiaolengWangWang/modbus-ai-studio/tree/main/docs/platform-parity)
5. [Modbus AI Studio v2.8.5 Release](https://github.com/xiaolengWangWang/modbus-ai-studio/releases/tag/v2.8.5)

### 9.2 修订记录

| 文档版本 | 产品基线 | 日期 | 修订内容 |
| :--- | :--- | :--- | :--- |
| v2.8.7 | v2.8.5 + main | 2026-12-16 | 对照 `modbus-ai-studio` 真实源码补全 `internal/` 与 `cmd/` 全量包边界（含 `appstore`、`probe`、`slavescan`、`devicecapture`、`update` 及 `recorder` 完整 EVR1/PCAPNG/故障窗口/跨卷检索/封存模块映射），并同步 v2.8.5 发行资产与七档视口适配细节 |
| v2.8.6 | v2.8.5 | 2026-12-16 | 按四软件统一 9 节骨架重构；补齐第 7 节安全/隐私/更新机制与 `.mbraw` 原始证据衔接；同步 `main` 核心依赖基线 |
| v2.8.5 | v2.8.5 | 2026-12-16 | 同步 v2.8.5 基线（底部停靠寄存器检测、Linux Web 小屏适配、Go 1.26.12、SQLite v1.6.0 / EVR1 状态） |
| v2.8.0 | v2.8.0 | 2026-12-06 | 建立初始产品功能基线、总体架构与 SQLite v1.6.0 演进路线 |
