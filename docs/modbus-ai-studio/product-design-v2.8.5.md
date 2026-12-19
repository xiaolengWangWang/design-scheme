# Modbus AI Studio 产品与技术设计方案

> **文档版本：v2.8.15**
> **产品基线：Modbus AI Studio v2.8.14（正式发布，17 项全平台资产）+ `main`（已合入 PR #37，PR #38 验证中）**
> **软件仓库：`xiaolengWangWang/modbus-ai-studio`**
> **设计归档仓库：`xiaolengWangWang/design-scheme`**
> **范围：产品定位、版本基线（含 v2.8.5–v2.8.10 演进）、协议与核心功能、核心功能流程图、GUI 菜单重构与界面优化、点表与文件导入规范（P0/P1/P2 落地与预览）、实时与历史日志多关键词筛选、诊断联动工作台（已落地初版与单标签页合并目标）、真实包架构与模块边界、SQLite v1.6.0 与 `.mbraw`/PCAPNG 证据体系、跨平台交付矩阵、安全更新与 30 MiB 发布门禁、v2.9.0 统一发版演进路线**

本文档统一定义 Modbus AI Studio 的产品边界、核心功能、端到端功能流程图、GUI 精简菜单与界面优化规范、点表与文件导入分阶段设计、实时/历史日志筛选、诊断联动工作台规范、真实代码分层与模块职责、SQLite v1.6.0 证据存储落地架构、跨平台交付形态差异、发布质量门禁及 `v2.9.0` 统一发版规划。

---

## 1. 产品定位与设计约束

### 1.1 产品定位

Modbus AI Studio 面向工业现场工程师、自动化调试与运维人员，定位为**跨平台 Modbus 通信调试、工程值读取、控制验证与故障诊断工具**。核心工作流：

1. 配置 TCP / 串口连接参数，建立与 PLC、仪表、网关或串口服务器的通信。
2. 通过协议识别、从站地址/串口扫描与底部停靠「检测寄存器」标签页，快速定位可读功能码与地址范围，并支持按可读范围一键新建读取表或导出只读点表草稿。
3. 通过编码与分隔符自动兼容的预览流程导入点表映射工程值，在多读取窗口中独立轮询并实时查看原始寄存器与多字节序解析结果。
4. 对可写点位执行预览、人工确认、单次写入与 `0 / 200 / 1000 ms` 回读验证。
5. 通过 SQLite v1.6.0 与 EVR1 / PCAPNG 证据链路持久化报文、异常与故障窗口，支持实时/历史日志多关键词组合筛选、跨卷历史检索、离线回放、诊断工作台快照对比与只读 AI 辅助诊断。

### 1.2 核心设计约束与非目标

- **聚焦调试工具**：不扩展为 PLC 编程软件或生产级组态平台。
- **紧凑布局稳定**：保持顶部连接栏、顶部操作栏、中央多读取区、底部报文/检测停靠区、右侧解析面板与状态栏结构；高频操作直达主工作区，低频操作收纳至精简菜单或二级面板。
- **协议事实优先**：原始请求、响应、异常码与时间戳优先于推测性结论；解析失败或解析器升级不破坏原始证据。
- **平台共核**：协议编解码、点表解析与校验、寄存器检测、控制回读、规则诊断、变化快照与存储内核在桌面端、Linux Web 与 CLI 共用。
- **安全与只读 AI**：写入须经预览与人工确认，写超时禁止自动重放；诊断工作台与 AI 均保持只读，不主动触发设备写入或修改连接参数。
- **产物与发布体积守卫**：Windows 标准版主程序体积严格控制在 **`31,457,280` 字节（30 MiB）** 以内，发布前自动核验 x64 格式、SHA-256 与依赖清单差异。

---

## 2. 版本基线与技术栈

### 2.1 工具链与核心依赖基线

- **Go 工具链**：Go `1.26.12`；Windows 兼容版采用 `go-legacy-win7` `1.26.12-1`。
- **核心直接依赖（同步 `main` `go.mod`）**：
  - 存储驱动：`modernc.org/sqlite v1.60.1`（纯 Go，无 CGO 依赖）
  - 桌面 GUI：`fyne.io/fyne/v2 v2.8.1`
  - 串口与底层组件：`go.bug.st/serial v1.8.0`、`golang.org/x/sys v0.51.0`、`golang.org/x/text v0.43.0`、`github.com/go-text/typesetting v0.3.5`、`github.com/google/uuid v1.6.0`

### 2.2 v2.8.5 – v2.8.10 核心能力演进

- **v2.8.5（含原 v2.8.4 合并内容）**：
  - **底部停靠「检测寄存器」标签页**：桌面版与 Linux Web 版将寄存器检测从弹窗移入底部停靠标签页，集中承载参数配置、行内错误提示、实时进度、检测结果、按可读范围新建读取表与报告下载；桌面端支持窄宽包裹滚动及与站号扫描、串口扫描、诊断计数器的互斥提示；Linux Web 版引入递增请求序号丢弃过期结果响应。
  - **Linux Web 银河麒麟与小屏自适应**：适配 `1366×768` 至 `360×320` 七档视口，窄/矮窗口下连接栏可折叠并保留恢复入口。
  - **SQLite v1.6.0 证据存储体系**：分离应用配置库（`internal/appstore`）与报文记录库（`internal/recorder` + `internal/recorder/v16`），落地 EVR1 实时写入、PCAPNG 索引恢复、故障前后窗口、Capture Gap 与跨卷检索。
- **v2.8.6 / v2.8.7（依赖升级与纯 Go 核心引擎合入）**：
  - 完成串口、文本排版与系统调用核心依赖升级；合并 PR #30 / #31，落地纯 Go 点表导入引擎（`internal/points/{p0_import,p1_import,p2_import}.go`）与诊断工作台引擎（`internal/diag/{change,snapshot,rules,bundle}.go`）及完整单测。
- **v2.8.8（桌面端 CSV 编码校验、模板/草稿与诊断工作台初版上线）**：
  - 「读取 → 导入点表」CSV 预览新增「编码与校验」（`internal/ui/csvpreview.go`、`p0_import_ui.go`、`internal/points/preview.go`），支持 UTF-8 / GB18030(GBK) 与 `,`/`;`/`\t` 切换、常用中英文表头识别及校验明细导出，切换解析选项时自动清除上轮结果并优化大表预览性能。
  - 新增「读取 → 导出点表模板」与「调试 → 检测寄存器」导出只读点表草稿；导入不修改读取窗口站号。
  - 上线「调试 → 诊断工作台」（`internal/ui/diagnostic_workbench.go`）：打开时以当前读取窗口缓存建立基准，支持采样对比、点名/地址搜索、「仅变化或异常」筛选、重设基准、仅导出当前筛选结果的对比 CSV 及复制含原始值的诊断文本；严格只读，关闭后清空本次快照。
- **v2.8.9（点表草稿筛选直转预览与实时/历史日志组合筛选）**：
  - 「调试 → 检测寄存器 → 导出点表草稿」（`internal/ui/probe_draft.go`）支持按起止偏移筛选与设置点名前缀；默认仅纳入单独读取成功的地址，批量返回地址需手动勾选，CSV 标注验证方式并过滤失败/未检测地址；草稿支持导出只读 CSV 或直转导入预览（应用点表时替换原点表并保持窗口站号不变）。
  - 实时与历史日志（`internal/ui/faultlog.go`、`faultlog_export.go`）支持按级别及多关键词组合筛选（如 `站号:2 FC03 超时`），支持复制结果与导出含分析及收发 HEX 的 CSV；实时日志支持关闭自动跟随且工具栏随窗口宽度换行。
- **v2.8.10（`main` `95d6801` 发布维护与质量门禁）**：
  - 补充诊断工作台与只读模式竞态测试；新增发布前自动化检查脚本（`scripts/check_release.py`、`scripts/check_docs.py`），校验 Windows 标准版主程序 x64 格式、SHA-256 与 **`31,457,280` 字节（30 MiB）上限**，单独记录兼容版主程序大小，并核对版本号、发布说明一致性与 Go 依赖清单差异。

---

## 3. 核心功能与协议设计

### 3.1 总体功能与连接调度流程图

```mermaid
flowchart TD
    A[启动工作区<br/>Desktop / Linux Web / CLI] --> B[加载应用配置<br/>internal/appstore]
    B --> C{选择连接方式}
    C -->|TCP / RTU-over-TCP / ASCII-over-TCP| D1[配置 IP/域名、端口与超时]
    C -->|RTU / ASCII 串口| D2[配置串口号、波特率与帧参数]
    C -->|无硬件测试| D3[启动内置换热站模拟器<br/>internal/simulator]

    D1 & D2 & D3 --> E[建立传输连接<br/>connection_generation++]
    E -->|连接失败| E1[记录 CONNECT_FAILED<br/>触发规则诊断提示]
    E1 -->|TCP 自动重连开启| E

    E -->|已连接| F{核心调试业务}
    F --> G1[协议识别 / 站号与串口扫描<br/>internal/detect & slavescan]
    F --> G2[底部停靠「检测寄存器」<br/>internal/probe & probe_draft]
    F --> G3[多读取窗口轮询与点表解析<br/>internal/points & modbus]
    F --> G4[安全写入与回读验证<br/>internal/control]

    G1 -.互斥锁提示.-> G2
    G2 -->|按可读范围建表 / 导出点表草稿| G3
    G3 --> H1[实时趋势与多格式导出<br/>internal/trend]
    G3 & G4 --> H2[诊断工作台 / 规则与只读 AI / 日志筛选<br/>internal/diag & diagnose & ai & faultlog]
    G1 & G2 & G3 & G4 --> H3[SQLite v1.6.0 + EVR1/PCAPNG<br/>异步落盘与历史回放]
```

### 3.2 通信连接与扫描

- **协议形态**：Modbus TCP、RTU over TCP、ASCII over TCP、Modbus RTU 串口、Modbus ASCII 串口。
- **辅助探测**：支持协议自动识别（`internal/detect`）、从站地址扫描与串口参数扫描（`internal/slavescan`）、TCP 断线自动重连及内置换热站模拟器（`internal/simulator`）。
- **代次隔离**：明确区分未连接、连接中、已连接、连接失败、断开和重连中；每次重连递增 `connection_generation`，隔离旧连接残留响应；连接期间锁定协议与目标参数，允许动态调整响应超时。

### 3.3 多窗读取、点表与底部寄存器检测流程

```mermaid
flowchart LR
    subgraph P1[底部停靠「检测寄存器」流程]
        S1[配置 FC01~FC04 / 起始地址 / 模式] --> S2{检查并发互斥}
        S2 -->|存在站号扫描/串口扫描/诊断计数器| S3[行内提示互斥并阻断]
        S2 -->|空闲| S4[递增 Web 请求序号<br/>清空旧结果区]
        S4 --> S5[执行检测<br/>自动定位/逐个/按点表/快速排查]
        S5 --> S6[实时进度与部分结果保留]
        S6 --> S7[按可读范围新建读取表 / 筛选偏移导出点表草稿]
    end

    subgraph P2[多窗轮询与工程值解析流程]
        R1[导入 CSV/XLSX/属性表<br/>编码识别与占用重叠预检] --> R2[生成/更新多读取窗口<br/>独立轮询周期]
        R2 --> R3[发送 FC01~FC04 请求<br/>绑定 connection_generation]
        R3 --> R4{响应校验}
        R4 -->|正常| R5[按 16/32/64 位字节序解码<br/>换算倍率/单位/枚举]
        R4 -->|超时/晚到/异常码/CRC错| R6[保留上次有效值<br/>独立标记异常状态]
        R5 --> R7[更新读取表 + 复用写入趋势环形缓冲]
    end

    S7 --> R1
```

- **多窗轮询与地址解析**：支持 FC01–FC04，多读取窗口独立轮询周期（可暂停、继续、层叠、平铺、最大化）；支持手册地址、协议零基 Offset、十六进制地址及 `BOOL`、`INT16/32/64`、`UINT16/32/64`、`FLOAT32/64`、`HEX`、`BINARY`、`ASCII` 与点表字符串；64 位整数全链路保留精确十进制值。
- **点表管理（`internal/points`）**：导入前执行编码/分隔符识别、表头别名匹配与多寄存器占用重叠预检（取消或失败不破坏现有点表，应用点表时保持读取窗口站号不变）；原始值、工程值、倍率与单位全程可追溯。

### 3.4 控制写入与 0 / 200 / 1000 ms 回读验证流程

```mermaid
flowchart TD
    W1[选中可写点位 / 输入目标工程值] --> W2{只读模式检查}
    W2 -->|只读模式开启| W_BLK[发送前直接拦截写操作]
    W2 -->|允许写入| W3[校验数据类型、点表范围与连接代次]
    W3 -->|校验失败| W_ERR[行内提示参数或范围非法]
    W3 -->|通过| W4[生成报文预览<br/>目标值 + 原始编码帧]
    W4 --> W5{人工二次确认}
    W5 -->|取消| W_CAN[终止操作，无报文发出]
    W5 -->|确认| W6[创建 control_group<br/>单次发送 FC05/06/15/16]

    W6 --> W7{写响应判定}
    W7 -->|异常码拒绝| W_REJ[判定：协议拒绝]
    W7 -->|超时 / 断线| W_UNK1[判定：无法判断<br/>禁止自动重放写请求]
    W7 -->|收到正常写应答| W8[按 0ms → 200ms → 1000ms 采样回读]

    W8 --> W9{连接代次是否变化}
    W9 -->|已变化| W_INV[取消旧控制任务并标记失效]
    W9 -->|一致| W10{比对回读结果}
    W10 -->|回读失败| W_UNK2[判定：无法判断]
    W10 -->|全程一致| W_PASS[判定：PASS]
    W10 -->|始终为旧值| W_NOEFF[判定：未生效]
    W10 -->|先匹配后被改写| W_OVW[判定：被覆盖]
    W10 -->|返回其他值| W_MIS[判定：值不符]

    W_NOEFF & W_OVW & W_MIS -.条件允许且二次确认.-> W_RST[执行原值恢复]
```

### 3.5 规则诊断、日志筛选、趋势与只读 AI

- **规则诊断与实时/历史日志（`internal/diagnose`、`internal/ui/faultlog.go`、`faultlog_export.go`）**：识别超时、晚到响应、异常码、CRC/LRC 错误、连接断开、地址偏移、功能码不支持、设备忙与数量限制，结论回指原始证据；采集报文与控制报文独立切换，实时与历史日志均支持**级别 + 多关键词组合筛选**（如 `站号:2 FC03 超时`）、关闭自动跟随、工具栏自动换行，以及复制筛选结果或导出包含分析与收发 HEX 的 CSV。
- **实时趋势（`internal/trend`）**：复用当前轮询数据绘制趋势（最多 8 个同单位连续数值测点，环形缓冲 1200 行），不额外发包；支持 CSV、XLSX、JSON 导出及 JSON 离线重开。
- **AI 只读诊断（`internal/ai`）**：支持 DeepSeek API Key 与模型配置、连接测试、冻结证据快照、发送前预览、证据编号引用校验及报告复制/导出。

### 3.6 GUI 精简菜单分类与工作区优化设计（`v2.9.0` 目标规范）

按「高频留工作区、低频归菜单、同质合弹窗」原则，在 `v2.9.0` 中将桌面端与 Linux Web 端顶栏统一收敛为 **5 个一级菜单**（每项 4–5 条），消除窄屏换行与重复入口：

| 一级菜单 | 精简后菜单项（4–5 项） | 合并与收敛说明 | 对应源码模块 |
| :--- | :--- | :--- | :--- |
| **文件** | 1. 工作区（最近工作区 / 切换 / 打开数据目录）<br>2. 导入点表（CSV / XLSX / 平台属性表）<br>3. 导出数据（CSV / XLSX / JSON / 点表模板 / 采集配置）<br>4. 退出 | 合并原分散的最近记录、路径跳转与多格式导入导出入口 | `workspace.go`<br>`pointtable.go`<br>`csvpreview.go`<br>`importpreview.go` |
| **调试** | 1. 设备发现与扫描（协议识别 / 站号与多从站拓扑扫描 / 串口扫描）<br>2. 寄存器检测（定位至底部停靠面板）<br>3. 诊断工作台（快照对比 / 规则预判 / 证据包 / 链路体检）<br>4. 自定义原始报文（Raw PDU）与故障注入模拟器<br>5. AI 辅助诊断与只读点检清单 | 收拢所有主动探测、模拟、点检与诊断工具；AI 配置内嵌于诊断弹窗右上角，不单独占菜单项 | `scan.go`<br>`registerprobe_panel.go`<br>`diagnostic_workbench.go`<br>`reqtool.go` / `ai.go` |
| **记录** | 1. 历史会话与跨卷检索（含控制组回放与离线 Diff）<br>2. 历史报文离线回放与日志筛选<br>3. 实时趋势（含历史 JSON 重开）<br>4. 存储与抓包管理（SQLite 卷状态 / 双轨时间线 / 归档）<br>5. 导出脱敏诊断包（四软件统一索引格式） | 集中收口 SQLite v1.6.0 与 EVR1/PCAPNG 运维能力，与右下角「存储健康灯」联动 | `history.go`<br>`history_search.go`<br>`history_replay.go`<br>`faultlog.go` / `trend.go` / `capture.go` |
| **视图** | 1. 窗口排布与布局预设（巡检 / 排障 / 对比 / 平铺 / 层叠）<br>2. 面板显隐（底部停靠区 / 右侧解析区）<br>3. 字号设置（界面字号 / 报文字号）<br>4. 主题切换（低眩光柔色主题） | 取消独立的「窗口」「主题」一级菜单，统一归入「视图」以节省顶栏宽度 | `mdi.go` / `tiles.go`<br>`inspector.go`<br>`packet_text_size.go` |
| **帮助** | 1. 使用手册与快捷键<br>2. 运行环境与平台信息<br>3. 检查更新<br>4. 关于 | 保留必要支持入口，合并系统信息与版本校验 | `update.go`<br>`window.go` |

**主工作区五大增量优化要点：**

1. **连接状态与通信质量（`connection_bar.go`、`communication_quality.go`）**：采用「颜色徽章 + 文字」区分已连接/重连/失败/未连接，右侧直接呈现成功率与最近 RTT；窄屏（`<1280px`）自动将高级串口参数折叠进下拉菜单；只读模式开启时增加顶部细条提醒防误触。
2. **基线快照与变化高亮（`readwin.go`、`mdi.go`）**：读取窗口工具条增加「冻结基线 / 仅看变化」开关，变化行浅底高亮并展示 `旧值 → 新值` 及 16 位二进制逐位翻转对比；读取失败保留的旧值用斜体淡色与状态角标明确区分；打开超过 3 个读取窗口时提供紧凑切换标签条。
3. **一屏多译字节序解析（`inspector.go`、`byteorder.go`）**：选中寄存器时右侧面板同步展示原始 HEX、16 位二进制图及 16/32/64 位常见字节序（`ABCD` / `CDAB` / `BADC` / `DCBA`）候选值，支持一键回填当前点位；写入确认弹窗将目标点位与工程值变化置顶，原始报文预览折叠并内联展示三阶段回读进度。
4. **底部停靠区增强（`traffic.go`、`faultlog.go`、`registerprobe_panel.go`、`probe_compare.go`）**：采集报文/控制报文/检测寄存器/故障日志标签增加实时异常或进度角标；实时与历史日志已落地多关键词筛选、关闭自动跟随与 HEX CSV 导出；检测寄存器面板持续集成「对比上次检测（Diff）」与右键多字节序预览。
5. **SQLite v1.6.0 存储健康灯（`window.go`、`history.go`）**：右下角状态栏实时透出活动卷与写队列健康状态（正常 / 背压 / Capture Gap），点击直达存储与抓包管理弹窗。

### 3.7 点表与文件导入优化规范（P0 / P1 / P2）

针对现场导入 CSV、XLSX 与平台设备属性表时的编码乱码、跨寄存器重叠、异构表头及建表效率问题，核心引擎与桌面端预览已于 **`v2.8.7`–`v2.8.9`** 落地，剩余交互与多端对齐纳入 **`v2.9.0`** 统一交付：

| 阶段 | 重点能力与落地状态 | 实现与交互规范 | 核心源码模块 |
| :--- | :--- | :--- | :--- |
| **P0：编码兼容、重叠预警与行号级错误报告** | **已落地（`v2.8.7`/`v2.8.8` 桌面版）**<br>• CSV 编码与分隔符自动兼容<br>• 多寄存器占用重叠预警<br>• 行号级错误明细与安全回滚 | • 检测 UTF-8 BOM / UTF-8 / `GB18030`（兼容 GBK）及 `,` / `;` / `\t` 分隔符，支持预览页显式切换并清除上轮校验结果<br>• 按数据类型折算 16 位寄存器占用区间 `[start, start+span)`，重叠时输出 `WarningOverlap`（不阻断导入并标明冲突行号）<br>• 保留源行号 `SourceLine` 输出 `Error` / `Warning` / `Valid` 三类诊断，支持导出校验明细 CSV；优化大表预览性能（`preview.go`），取消或异常不破坏现有点表与窗口站号 | `internal/points/p0_import.go`<br>`internal/points/preview.go`<br>`internal/points/text.go`<br>`internal/ui/csvpreview.go`<br>`internal/ui/p0_import_ui.go` |
| **P1：表头别名映射与导入策略选择** | **引擎已落地（`v2.8.7`），表头识别已接入桌面（`v2.8.8`），三策略 UI 纳入 `v2.9.0`**<br>• 中英文/厂商表头多别名映射<br>• 追加 / 覆盖 / 新建窗口三策略 | • 内置 `name`、`address`、`type`、`endian`、`scale`、`unit`、`access`、`min/max`、`enum` 多别名词典（自动剥离括号备注）；缺列或歧义时支持手动列绑定并标注「默认推断」<br>• 引擎支持 `append` / `replace` / `new_window` 三策略，桌面端当前确认应用时原子替换原点表并保留站号，`v2.9.0` 开放完整策略选择器 | `internal/points/p1_import.go`<br>`internal/points/points.go`<br>`internal/ui/importpreview.go`<br>`internal/ui/pointtable.go` |
| **P2：检测结果一键转点表与模板导出** | **桌面版已落地（`v2.8.8`/`v2.8.9`），Linux Web 对齐纳入 `v2.9.0`**<br>• 探测结果筛选转点表草稿并直通预览<br>• 标准 CSV 模板导出 | • 「检测寄存器 → 导出点表草稿」支持起止偏移筛选与点名前缀；默认仅纳入单地址验证成功点位，批量读取结果需手动勾选并在 CSV 中标注验证方式，过滤失败与未检测地址<br>• 支持保存只读 CSV 或直转导入预览（单地址一点，多寄存器需核对类型与字节序）；「读取 → 导出点表模板」保存标准示例 CSV | `internal/points/p2_import.go`<br>`internal/ui/probe_draft.go`<br>`internal/ui/registerprobe_result.go` |

### 3.8 诊断联动工作台设计（已落地初版与 `v2.9.0` 单标签页合并目标）

> **落地与演进边界说明**：
> - **当前已落地（`v2.8.7`–`v2.8.10`）**：纯 Go 核心引擎 `internal/diag/{change,snapshot,rules,bundle}.go` 及基准测试已全量合入；桌面端已通过「调试 → 诊断工作台」（`internal/ui/diagnostic_workbench.go`）上线只读快照基准对比、采样对比、点名/地址搜索、「仅变化或异常」筛选、重设基准、筛选后 CSV 导出与诊断文本复制，并补充只读竞态测试。
> - **进行中与 `v2.9.0` 统一交付（对应 `modbus-ai-studio` Draft PR #32）**：为避免底部停靠栏（`detailsSplit`）在窄窗与银河麒麟小屏下标签页拥挤、多 Tab 抢焦点以及反复切换丢失上下文，合并为底部**单一非模态「诊断台」标签页**（内部通过 `规则预判 / 快照对比 / AI 证据包` 分段器切换），接入 3 秒单元格变化高亮、三套布局预设与 SQLite ±5 帧钻取。

#### 3.8.1 模块拆分与分层边界

延续「纯 Go 核心引擎 + 薄 Fyne UI 适配层」架构，所有状态追踪、快照对比、规则引擎与上下文打包均不依赖 Fyne：

| 模块路径 | 层级与状态 | 核心职责 | 依赖约束 |
| :--- | :--- | :--- | :--- |
| `internal/diag/change.go` | 纯 Go 引擎（已落地） | 实时值变化追踪、涨跌/翻转/异常判定、高亮衰减状态计算、近期变更环形缓冲 | 仅依赖标准库 + `internal/modbus` |
| `internal/diag/snapshot.go` | 纯 Go 引擎（已落地） | 点位快照抓取、基准快照管理、双快照/实时差异对比（仅看变化、点名/地址搜索）与 UTF-8 BOM CSV 导出 | 依赖 `internal/points` |
| `internal/diag/rules.go` | 纯 Go 引擎（已落地） | 确定性故障预判规则（异常码 01–04、超时/CRC、FLOAT32 四字节序试算对比、倍率/量程越界、突降归零） | 依赖 `internal/modbus` + `internal/points` |
| `internal/diag/bundle.go` | 纯 Go 引擎（已落地） | 打包目标点位元数据、近期跳变、命中规则及 SQLite 前后 ±5 帧原始报文，供只读 AI 分析复用 | 依赖 `internal/diag/rules` + 报文查询接口 |
| `internal/ui/diagnostic_workbench.go` | Fyne 适配层（初版已落地，PR #32 整合中） | 现承载「调试 → 诊断工作台」只读基准快照对比、筛选导出与诊断文本复制；PR #32 整合为底部单一「诊断台」标签页（复用 `wrappingScrollLayout` + `规则预判 / 快照对比 / AI 证据包` 三段子视图） | 依赖 `internal/diag` + 现有 `openAIFrom` |
| `internal/ui/change_highlight.go`（`v2.9.0`） | Fyne 适配层 | `readWindow` 单元格高亮着色、共享 250 ms 节流定时器驱动褪色、右键「定位报文并诊断」菜单 | 依赖 `internal/diag` |
| `internal/ui/layout_presets.go`（`v2.9.0`） | Fyne 布局 | 顶部三套布局预设切换（巡检 / 排障 / 对比）、分栏比例记忆与高频快捷键注册 | 依赖 `Workspace` |

#### 3.8.2 核心数据模型

- **变化追踪（`CellHighlightState`）**：按 `PointKey{SlaveID, Area, Offset, Name}` 索引，记录变化方向（`ChangeUp` / `ChangeDown` / `ChangeToggle` / `ChangeError`）、`ChangedAt`、线性衰减强度 `Intensity (1.0 → 0.0)`、变化前后原始寄存器与工程值，以及关联 SQLite 报文主键 `PacketID`。
- **快照与差异（`PointSnapshot` / `SnapshotDiffRow`）**：抓取某一时刻不可变点位快照（区分 `manual` / `auto_before_write` / `auto_on_fault` 来源），输出 `unchanged` / `modified` / `added` / `removed` / `faulted` 差异行及变化量描述（如 `+2.5 ℃`、`0 -> 1`）。
- **规则预判与上下文包（`RuleFinding` / `DiagnosticBundle`）**：本地规则先输出确定性结论（`RuleID`、`Severity`、`Title`、`Evidence`、`Suggestion`），并将点位元数据、最近 3–5 次跳变与 `PacketID` 前后 ±5 帧精简报文帧打包，免去人工复制粘贴。

#### 3.8.3 GUI 交互布局、单标签页操作流与快捷键（`v2.9.0` 规范）

1. **三套工作区预设布局（顶部工具栏一键切换）**

| 预设模式 | 快捷键 | 上方 MDI 读取窗口 | 下方停靠栏（`detailsSplit`） | 「诊断台」内部子视图 | 典型场景 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **巡检模式（`inspect`）** | `Ctrl/Cmd+1` | 占 100%，开启单元格 3 秒变化高亮 | 折叠隐藏（异常/快照角标保留） | 暂停重算，仅保留角标 | 日常盯盘、大点表全屏看数 |
| **排障模式（`troubleshoot`）** | `Ctrl/Cmd+2` | 占 55%，保留当前读取窗口与高亮 | 占 45%，展开并选中「诊断台」 | 默认切至 **`规则预判`** 子视图 | 数值突变、频繁超时、异常码排查 |
| **对比模式（`compare`）** | `Ctrl/Cmd+3` | 占 45%，可继续轮询或执行写入 | 占 55%，展开并选中「诊断台」 | 默认切至 **`快照对比`** 子视图 | 改参数前后、启停泵阀前后核对变化 |

2. **单标签页复合「诊断台」结构（防窄窗裁切与抢焦点）**
   - **固定目标条（顶部）**：始终显示当前锁定点位（`Slave` / 区域 / 偏移 / 名称）、质量状态、`基准快照` 徽章与「拍快照 / 设为基准」快捷按钮；窄窗下随 `wrappingScrollLayout` 折行滚动，不裁切操作按钮。
   - **子视图分段器（三选一，不新增底部 Tab）**：
     - **`规则预判`**：即时列出确定性规则卡片（异常码、CRC、FLOAT32 四字节序试算、量程越界、突降归零）与前后 ±5 帧关联报文摘要；点击「生成 AI 证据包」自动跳至 `AI 证据包` 子视图。
     - **`快照对比`**：左/右快照下拉、点名/地址搜索、`仅看变化或异常`、`原始 Hex` 与 `导出 Diff (CSV)`；点击任一差异行可直接联动顶部目标条并跳至 `规则预判` 核查根因。
     - **`AI 证据包`**：展示可预览/脱敏核对的 `DiagnosticBundle` 文本、「复制诊断包」与「发送给 AI 深度分析（只读）」；发送前仍走现有 `openAIFrom` 预览确认边界。
   - **与「检测寄存器」共存边界**：底部仍只保留既有「检测寄存器」与新增「诊断台」两个标签页；后台检测完成时仅更新角标，不抢走当前选中的「诊断台」子视图。

3. **单元格高亮视觉规范**：上升浅绿、下降浅橙、布尔翻转浅蓝、读取异常/解码失败浅红常驻（直至恢复正常）；默认 **3 秒**线性褪回透明（可设 `1.5s / 3s / 5s / 手动清除`）；浅色主题最大 28% Alpha、深色主题最大 35% Alpha，保障高对比可读性。

4. **三步排障联动闭环**：读取窗口发现单元格高亮或异常 → 右键「定位报文并诊断」（自动切入 `排障` 预设并定位「诊断台 → 规则预判」） → 一键切至 `快照对比` 核对联动点位或切至 `AI 证据包` 送入只读 AI 分析。

5. **高频快捷键**：`Space`（非输入焦点时暂停/恢复全部轮询）、`Ctrl/Cmd+Shift+S`（快速拍快照）、`Ctrl/Cmd+K`（快速定位点位/窗口）、`Ctrl/Cmd+1/2/3`（切换布局预设）、`Ctrl/Cmd+Shift+C`（清除当前所有高亮）。

#### 3.8.4 高频轮询性能与节流约束

- **250 ms 合并批刷**：轮询线程仅更新受锁保护的纯 Go `ChangeTracker` 并标记脏位，不直接触发单格 `uiDo` 重绘；由单一共享 `250 ms` 节拍器批量刷新可见区域，将 Fyne 重绘硬限制在 **≤ 4 FPS**。
- **零额外 goroutine 衰减**：禁止按单元格创建定时器；同一 `250 ms` 节拍器遍历活跃高亮集合计算 `Intensity`，归零即删，集合为空时自动休眠（空闲 CPU 占用为 0）。
- **有界内存上限与按需重算**：近期变更环形缓冲上限 **500 条**；快照上限 **20 份**（基准快照支持置顶锁定不被淘汰）；「诊断台」未选中 `快照对比` 子视图或底部栏折叠时，暂停实时 Diff 重算。
- **SQLite 按需懒查与线程安全**：轮询热路径仅传递 `PacketID`；仅在用户触发诊断时于后台 goroutine 查前后 ±5 帧再经 `uiDo` 回写；所有 Fyne UI 单元测试严格遵守 `locked(...)` 线程边界与只读竞态约束。

---

## 4. 总体技术架构与模块边界

### 4.1 分层架构图

```mermaid
flowchart TB
    subgraph L1[产品入口与发布门禁 cmd/ & scripts/]
        C1[cmd/modbus-ai<br/>Win 标准/兼容 & macOS GUI]
        C2[cmd/modbus-web<br/>Linux Web x64/arm64/loong64]
        C3[cmd/modbus-cli<br/>跨平台 CLI]
        C4[cmd/modbus-sim<br/>换热站模拟器]
        C5[scripts/check_release.py & check_docs.py<br/>30 MiB 上限/SHA-256/文档与依赖检查]
    end

    subgraph L2[交互与运维层 internal/]
        U1[internal/ui<br/>桌面工作台/csvpreview/probe_draft/diagnostic_workbench/faultlog]
        U2[internal/web<br/>七档小屏前端/防过期序号]
        U3[internal/update<br/>校验/安装锁/回滚]
        U4[internal/edition & eta<br/>版本形态/耗时预估]
    end

    subgraph L3[统一业务与诊断层 internal/]
        B1[internal/points<br/>p0/p1/p2 导入/大表预览/占用校验]
        B2[internal/control<br/>写入与 0/200/1000ms 回读]
        B3[internal/probe<br/>寄存器检测/Diff/转点表草稿]
        B4[internal/diag & diagnose & trend<br/>变化快照/规则预判/AI 打包与趋势]
        B5[internal/ai & simulator<br/>只读 AI 证据与模拟器]
        B6[internal/devicecapture<br/>设备抓包会话协调]
    end

    subgraph L4[协议与传输层 internal/]
        P1[internal/modbus<br/>MBAP/PDU/RTU/ASCII/CRC]
        P2[internal/transport<br/>TCP & Serial 传输]
        P3[internal/detect & slavescan<br/>协议识别与站号/串口扫描]
    end

    subgraph L5[双库存储与证据层 internal/]
        D1[internal/appstore<br/>工作区与应用配置独立库]
        D2[internal/recorder/v16<br/>纯 Go SQLite 单写/只读池与原子切卷]
        D3[internal/recorder<br/>EVR1 .mbraw / PCAPNG / 故障窗口 / 跨卷检索 / 诊断包]
    end

    L1 --> L2 --> L3 --> L4
    L2 --> D1
    L3 --> D2
    L3 --> D3
    L4 --> D3
```

### 4.2 核心模块职责与约束

| 模块 | 主要职责 | 架构约束 |
| :--- | :--- | :--- |
| `internal/modbus` | 协议帧、功能码、地址与数据类型/字节序解析 | 纯 Go 实现，不依赖 GUI |
| `internal/transport` | TCP、串口传输字节与超时管理 | 不维护 UI 状态 |
| `internal/detect` / `internal/slavescan` | 协议识别、从站地址与串口参数扫描 | 结果结构化；与寄存器检测互斥调度 |
| `internal/points` | CSV/XLSX/属性表导入（`p0_import.go` / `p1_import.go` / `p2_import.go` / `preview.go`）、编码/分隔符识别、别名映射、重叠校验与探测转草稿 | 导入失败或取消不破坏现有点表与读取窗口站号 |
| `internal/control` | 写入预览、回读采样与控制组判定 | 禁止写超时自动重放，绑定连接代次 |
| `internal/probe` | 寄存器检测核心、结果比对与报告导出 | 桌面、Web 与 CLI 共用同一实现 |
| `internal/diag` | 实时变化追踪（`change.go`）、快照与 Diff（`snapshot.go`）、确定性规则预判（`rules.go`）与 AI 上下文打包（`bundle.go`） | 纯 Go 实现，不依赖 GUI；有界缓冲，不阻塞轮询热路径 |
| `internal/appstore` | 工作区元数据与本地应用配置持久化 | 与通信报文库物理分离 |
| `internal/recorder/v16` | SQLite v1.6.0 Schema、单写/有界只读池、异步队列与原子切卷发布 | 独立 schema，不原地改造旧 `packets.db` |
| `internal/recorder` | EVR1/PCAPNG 证据管道、故障前后窗口、Capture Gap、跨卷检索、封存归档与脱敏诊断包 | 先同步原始段再提交索引；失败批次保留不静默重放 |
| `internal/update` | 更新下载安全校验、安装锁与失败回滚 | 拒绝路径穿越与符号链接，隔离用户数据目录 |
| `internal/ui` / `internal/web` | 桌面 GUI（含 `csvpreview.go`、`p0_import_ui.go`、`probe_draft.go`、`diagnostic_workbench.go`、`faultlog_export.go`）与 Linux Web 交互呈现 | UI 线程不做阻塞 I/O，业务逻辑下沉核心包 |
| `scripts/check_release.py` / `check_docs.py` | 发布前产物格式、SHA-256、Windows 标准版 30 MiB 上限、兼容版体积记录、文档一致性与 Go 依赖 diff 校验 | 作为云端发布前置门禁运行 |

---

## 5. SQLite v1.6.0 与原始证据衔接

通用建表 DDL、EVR1 封装（72 字节文件头 / 88 字节记录头 / 12 字节尾部）、PCAPNG 独立登记与崩溃对账协议以《[SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)》及《[工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)》为权威依据。本节说明 Modbus 专属格式与代码模块映射。

### 5.1 证据落盘与恢复流程图

```mermaid
flowchart LR
    E1[协议捕获边界<br/>生成稳定 capture_uid] --> E2{4096 有界写队列}
    E2 -->|队列满| E_GAP[递增 rejected_full<br/>记录 Capture Gap]
    E2 -->|入队 QUEUED| E3[追加 .mbraw EVR1 原始段<br/>evr_live_store.go]
    E3 --> E4[文件 Sync 落盘<br/>FILE_SYNCED]
    E4 --> E5[单写连接池事务提交索引<br/>v16/store.go]
    E5 -->|COMMIT 成功| E6[状态 INDEXED → 交叉校验 VERIFIED]
    E5 -->|COMMIT 失败/不确定| E7[保留失败批次<br/>标记 outcome_unknown<br/>冻结当前段待崩溃对账]

    E6 -->|触发异常条件| W1[auto_fault_window.go<br/>冻结故障前后窗口并加引用保护]
    E6 -->|达到卷阈值| V1[v16/volume.go<br/>新卷建表健康检查 → 读写锁切换]
    V1 --> V2[evidence_seal.go & bundle<br/>封存归档 + SHA-256 清单]
```

### 5.2 Modbus 专属证据与双库隔离

- **应用库与报文库分离**：`internal/appstore` 管理工作区与界面配置；`internal/recorder/v16` 与 `internal/recorder` 管理通信事件与原始证据，避免 UI 配置读写干扰高频报文写盘。
- **新旧报文库隔离**：SQLite v1.6.0 统一卷（`unified_schema.go` / `v16/schema.go`）与旧版 `packets.db` 物理分离，不在启动时原地改表；旧库保持只读兼容，历史导入通过独立迁移路径执行且不修改源库。
- **`.mbraw` 与 PCAPNG 分层**：
  - 应用层原始段（`.mbraw`，由 `evidence_evr.go` / `evr_live_store.go` 实现）逐字节保存 Modbus TCP（MBAP + PDU）与串口 RTU/ASCII（含 CRC/LRC）帧，解析失败或解析器升级不改动原始字节。
  - 网络层抓包（PCAPNG，由 `evidence_pcapng.go` / `network_live.go` / `pcapng_recovery.go` 实现）保持标准 block 格式独立登记，不套用 EVR1 封装。
- **日志与异常码边界**：高频轮询样本写入数据表而不逐点输出 INFO 日志；Modbus Exception Code（如 `0x01`–`0x0B`）与原始响应帧独立关联，不被通用错误码替代。

### 5.3 核心存储能力与源码映射

| 能力域 | 对应源码模块 | 落地机制说明 |
| :--- | :--- | :--- |
| **驱动与连接池** | `v16/driver.go`、`v16/store.go`、`v16/async.go` | 纯 Go `modernc.org/sqlite v1.60.1`，单写连接 + 有界只读池、4096 有界队列、失败批次保留与 `outcome_unknown` 禁重放 |
| **卷目录与跨卷检索** | `v16/volume.go`、`volume_catalog.go`、`multi_volume_search.go`、`joint_history.go` | 原子切卷发布、活跃卷/历史只读卷统一目录与跨卷联合历史检索 |
| **EVR1 与 PCAPNG 管道** | `evidence_pipeline.go`、`evr_live_store.go`、`network_live.go`、`pcapng_recovery.go` | 先追加并同步原始段再提交 SQLite 索引；支持崩溃扫描对账与 PCAPNG 恢复 |
| **故障窗口与 Capture Gap** | `auto_fault_window.go`、`fault_window.go`、`capture_gap.go`、`evidence_space.go` | 异常触发故障前后冻结窗口、窗口引用保护（`evidence_archive_holds.go`）、队列/磁盘/丢包 Gap 显式计数 |
| **封存归档与诊断包** | `evidence_seal.go`、`evidence_bundle.go`、`snapshot_archive.go`、`diagnostic_package.go` | 封存卷登记、完整证据打包与恢复、默认脱敏诊断包导出与 SHA-256 清单 |

---

## 6. 跨平台交付形态与差异矩阵

| 平台 | 正式发行资产（v2.8.9 基线） | 核心能力与适配要点 | 差异与限制说明 |
| :--- | :--- | :--- | :--- |
| **Windows 标准版** | `ModbusAIStudio-2.8.9-Windows-x64.zip` | 全量桌面工作台（含 CSV 编码校验、探测转点表草稿直通预览、诊断工作台、实时/历史日志多关键词筛选）、DPAPI 密钥加密、应用内安全更新；主程序体积受 `31,457,280` 字节（30 MiB）门禁约束 | 功能全集基线 |
| **Windows 兼容版** | `ModbusAIStudio-2.8.9-Windows-x64-Compat.zip` | `go-legacy-win7` 工具链构建、软件渲染与便携数据模式；发布流程单独记录主程序体积 | 面向 Win7 等旧工业主机环境 |
| **macOS** | `ModbusAIStudio-2.8.9-macOS-Intel.dmg`<br>`ModbusAIStudio-2.8.9-macOS-AppleSilicon.dmg`<br>（各附 `-differences.md`） | 原生桌面 GUI、串口权限适配、`.app` 更新 | 凭据采用会话密钥或 `DEEPSEEK_API_KEY` 环境变量；差异详见随包 `-differences.md` |
| **Linux Web** | `ModbusAIStudio-Web-2.8.9-Linux-{x64,arm64,loong64}.tar.gz`<br>（各附 `-differences.md`） | TCP/串口多窗读取、点表读写与回读、底部标签页寄存器检测、七档小屏自适应、口令与可配置 HTTPS、多浏览器状态共享 | 不含系统托盘、桌面 AI 助手、DPAPI、桌面趋势及 `v2.8.8`/`v2.8.9` 桌面专属诊断工作台/点表草稿菜单；差异详见随包 `-differences.md` |
| **CLI（`modbus-cli`）** | `modbus-cli-2.8.9-{windows-x64.zip,macos-x64.tar.gz,macos-arm64.tar.gz,linux-x64.tar.gz,linux-arm64.tar.gz}` | `read` / `write` / `detect` / `scan` / `raw` / `points` / `get` / `set` / `probe`、JSON 输出、收发跟踪、报告导出与退出码 | 无 GUI，面向脚本与无头排查 |

---

## 7. 安全、隐私、更新与发布质量门禁

- **写入与只读保护**：全局只读模式在发送前拦截全部写操作与危险自定义帧，并由自动化竞态测试持续验证；写入需预览目标值与报文并经人工确认，严格绑定 `connection_generation`，写超时禁止自动重放。
- **凭据与隐私脱敏**：
  - Windows 使用当前用户 `DPAPI` 加密保存 DeepSeek API Key；macOS 使用会话密钥或环境变量注入。
  - AI 诊断与诊断包导出默认隐去寄存器值、原始报文、主机名/IP、串口路径、本地目录、点表名与 API Key，敏感项须由用户显式勾选并在发送/导出前预览。
- **软件内安全更新（`internal/update`）**：
  - 下载前校验发布清单与更新包 `SHA-256`，严格限制下载边界并校验压缩包条目合法性，拒绝路径穿越（`../`）、符号链接与非白名单文件。
  - 通过安装互斥锁防止并发更新冲突；更新替换仅作用于程序文件，隔离用户工作区与 SQLite 数据目录；替换中途失败自动回滚恢复原版本。
- **发布前自动校验门禁（`v2.8.10` 新增）**：
  - `scripts/check_release.py` 从 Windows 标准版 ZIP 提取主程序，校验 x64 PE 格式、SHA-256 与实际字节数（上限 **`31,457,280` 字节**），并单独记录兼容版主程序大小。
  - `scripts/check_docs.py` 与工作流检查核对版本号、发布说明一致性，并在构建日志中输出相对上一版本的 Go 依赖清单差异。

---

## 8. 后续演进路线（`v2.9.0` 统一实现与合并发版规划）

> **已完成里程碑（`v2.8.6`–`v2.8.14` + `main`）**：
> - `v2.8.11`（PR #32）：单标签页「诊断台」、3 秒变更高亮与三套工作区布局预设。
> - `v2.8.12`（PR #33）：SQLite ±5 帧报文上下文钻取与 AI 证据包闭环。
> - `v2.8.13`（PR #34/#35）：`.mbraw` + PCAPNG 双轨时间线对齐引擎并接入诊断台 AI 证据包。
> - `v2.8.14`（PR #36）：点表导入 P1 三策略选择器（替换 / 追加合并 / 新建窗口）。
> - `main`（[PR #37](https://github.com/xiaolengWangWang/modbus-ai-studio/pull/37) 已合入）：链路质量画像与只读通信体检（按站号/功能码统计 RTT P50/P95/P99、抖动与 6 条只读健康规则）。
>
> **当前进行中**：[`modbus-ai-studio` PR #38](https://github.com/xiaolengWangWang/modbus-ai-studio/pull/38)（`feat/readonly-checklist`）正在 CI 验证只读现场点检与点表批量联调核对引擎（支持位点、缓存新鲜度、死值对比、SHA-256 指纹与 HTML/Markdown/CSV 防公式注入导出）。
>
> **统一发版策略**：以下四大能力模块全部纳入 **`v2.9.0`** 统一实现与合并发版，发版前均须通过 `scripts/check_release.py`（含 Windows 标准版 `31,457,280` 字节体积上限）、`scripts/check_docs.py` 及只读/诊断竞态测试门禁。

### 8.1 模块 A：桌面工作台整合与交互提效（`v2.9.0`）

- **单标签页「诊断台」合入（PR #32）**：合并快照对比与诊断面板为底部单一非模态标签页（`规则预判 / 快照对比 / AI 证据包` 三段子视图），接入 3 秒单元格变化高亮（250 ms 合并批刷 ≤ 4 FPS、零额外 goroutine 衰减）。
- **5 菜单重构与主工作区五大优化**：顶栏收敛为「文件 / 调试 / 记录 / 视图 / 帮助」，补齐连接质量徽章、一屏多译字节序、失败旧值斜体区分与右下角 SQLite 存储健康灯。
- **工作区布局预设与快捷定位**：落地「巡检 / 排障 / 对比」三套布局预设（`Ctrl/Cmd+1/2/3`）、写前自动快照与 `Ctrl/Cmd+K` 点位/窗口快速定位。
- **点表导入 P1 完整交互**：开放「追加 / 按标识覆盖 / 新建窗口」三策略 UI 选择器与缺列手动绑定。
- **跨平台体验对齐**：补齐 macOS Keychain 凭据持久化；按需将 CSV 编码校验、探测转点表草稿与只读诊断快照同步至 Linux Web 端。

### 8.2 模块 B：协议深度诊断、链路体检与双轨证据（`v2.9.0`）

- **SQLite 报文钻取闭环**：诊断台按需后台懒查前后 ±5 帧原始报文，一键生成 `DiagnosticBundle` 送入 `openAIFrom` 只读 AI 分析。
- **`.mbraw` + PCAPNG 双轨时间线**：将应用层 Modbus 帧与网络层 TCP 抓包对齐，一键区分「网络重传/RST 断连」与「从站超时/协议异常」。
- **链路质量画像与通信体检**：按站号与功能码统计超时率、CRC/LRC 错误率、RTT P50/P95/P99 分布及轮询抖动，快速定位 RS-485 终端电阻、波特率漂移或从站响应慢问题。
- **点表批量联调核对（Commissioning Check）**：按点表预期量程与枚举批量核对实测值，一键筛出越界/死值/通信异常点位并导出联调核对表。

### 8.3 模块 C：标准化点检、拓扑探测与工业生态互通（`v2.9.0`）

- **标准化只读现场点检（Checklist 模式）**：基于点表与规则模板一键执行只读巡检，输出带原始报文引用与 SHA-256 校验的交付报告（HTML / Markdown / CSV）。
- **多从站网关拓扑探测**：针对 Modbus TCP 网关下挂多台 RS-485 从站场景，批量探测活跃 Unit ID 并按站号自动生成多读取窗口。
- **采集生态配置互通（PR #39 详细设计）**：新增零第三方依赖纯 Go 导出引擎 `internal/export/ecosystem.go` 与桌面端「生态配置导出中心」`internal/ui/export_center_ui.go`（`读取 → 导出到下游平台…`），直接消费工作区已验证的 `points.Point` 与连接参数，执行只读预检（拦截空点表、自动消歧空点名/重名、合并同一寄存器位点 `40001#3` 并在注释标注位映射、校验 `STRING` 长度），一键预览、复制并保存三类配置：
  1. **Telegraf `[[inputs.modbus]]` TOML（`.conf`）**：自动生成 TCP/RTU `controller`、`slave_id`、`configuration_type = "register"`，按 `Area` 分组展开 `address` 数组并映射 `data_type`/`byte_order`/`scale`。
  2. **viSCADA 物模型与点表 CSV（UTF-8 BOM `.csv`）**：输出标准 14 列（点位名称、规范化标识符、数据区、0-based 偏移、Modicon 地址、类型、字节序、位号、缩放、单位、读写权限、上下限与升序枚举字典）。
  3. **Node-RED Flow JSON（`.json`）**：生成确定性节点 ID 的可导入流（`modbus-client` 配置节点 + 按 `Area` 与 ≤120 寄存器连续块合并分片的 `inject → modbus-flex-getter → function 解码 → debug`）。
- **高频体验与稳定性优化（PR #40 规划）**：
  - **智能空洞感知轮询分片合并**：按最大块长（默认 120）与最大空洞（默认 4）自动合并离散寄存器读取；遇 `0x02` 自动二分拆块并记录会话级空洞黑名单。
  - **AI 证据包隐私脱敏与 Token 预算裁剪**：支持内网 IP/串口路径一键掩码，按上下文预算优先保留异常点位、链路告警与前后 ±5 帧原始报文。
  - **跨平台体验对齐**：macOS API Key 迁移至 Keychain；Linux/麒麟 1366×768 窄屏弹窗自适应滚动。
- **故障注入模拟器增强（`modbus-sim`）**：支持按站号/功能码注入可控延迟、丢包、CRC 错误、半包/粘包与异常码 `0x01–0x0B`，用于现场预演与自动化回归。

### 8.4 模块 D：离线取证、CLI 自动化与四软件协同（`v2.9.0`）

- **离线取证与跨会话对比**：支持打开外部导入的 `.mbraw` / SQLite 卷或脱敏诊断包，执行两轮不同时间现场抓包的寄存器 Diff 与异常趋势对比。
- **CLI 无头巡检（`modbus-cli`）**：新增 `audit` / `diff` 子命令，支持在工控机或边缘网关定时执行只读点表核对，输出结构化 JSON 与退出码。
- **四软件统一诊断包协同**：与 S7 AI Studio、OPC UA AI Studio、CommBox 对齐 `.ai.json` 与 SHA-256 证据包索引格式，支持多协议联调（PLC + 网关 + 串口仪表）跨软件时间线对照排查。

---

## 9. 参考文档与修订记录

### 9.1 参考文档

1. [SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)
2. [工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)
3. [Modbus AI Studio 仓库 README](https://github.com/xiaolengWangWang/modbus-ai-studio/blob/main/README.md)
4. [Modbus AI Studio 平台差异文档目录](https://github.com/xiaolengWangWang/modbus-ai-studio/tree/main/docs/platform-parity)
5. [Modbus AI Studio v2.8.9 Release](https://github.com/xiaolengWangWang/modbus-ai-studio/releases/tag/v2.8.9)

### 9.2 修订记录

| 文档版本 | 产品基线 | 日期 | 修订内容 |
| :--- | :--- | :--- | :--- |
| v2.8.15 | v2.8.14 + `main` (PR #37) | 2026-12-19 | 同步 `v2.8.11`–`v2.8.14` 正式发版与 PR #37（链路质量画像）合入、PR #38（只读现场点检）进展；补充 PR #39 工业生态一键配置导出中心（Telegraf / viSCADA / Node-RED 预检与映射规范）及 PR #40 智能空洞感知分片、AI 证据包脱敏与跨平台优化设计，同步更新 `README.md` |
| v2.8.14 | v2.8.9 + v2.8.10 (`main`) | 2026-12-18 | 将原 `v2.9.0`、`v2.10.0` 与 `v3.0.0` 全部演进能力合并收敛至 **`v2.9.0` 统一实现与合并发版目标**（按模块 A/B/C/D 组织：桌面工作台整合与布局预设、深度诊断与双轨时间线、标准化点检与生态互通、离线取证与 CLI/四软件协同），同步 3.6/3.8.1 目标归属与 `README.md` |
| v2.8.13 | v2.8.9 + v2.8.10 (`main`) | 2026-12-18 | 对齐 `modbus-ai-studio` 真实代码与 `v2.8.6`–`v2.8.10` 发布进展：升级产品基线与发行资产表至 `v2.8.9`，补充 `v2.8.8`/`v2.8.9` 点表 CSV 编码校验、探测转草稿直通预览、桌面只读诊断工作台初版及实时/历史日志多关键词筛选与 HEX 导出；补充 `v2.8.10` 诊断/只读竞态测试与 Windows 30 MiB 发布门禁（`scripts/check_release.py` / `check_docs.py`）；校准 3.7/3.8 节源码文件映射并扩展第 8 节演进路线 |
| v2.8.12 | v2.8.5 + main | 2026-12-18 | 重设计 3.8 节诊断联动工作台 Fyne 面板与布局交互：将「快照对比」与「诊断台」合并为单一非模态「诊断台」标签页（`规则预判 / 快照对比 / AI 证据包` 三段子视图），明确布局预设联动子视图、窄窗 `wrappingScrollLayout` 滚动与防抢焦点边界，并同步第 4 节、第 8 节与 `README.md` |
| v2.8.11 | v2.8.5 + main | 2026-12-17 | 新增 3.8 节「诊断联动工作台设计（变化高亮、快照对比、规则预判与布局预设）」（纯 Go `internal/diag` 模块拆分、核心数据模型、三套工作区预设布局、250ms 批刷节流约束及 P0/P1/P2 实施规范），并同步第 4 节架构与第 8 节演进路线 |
| v2.8.10 | v2.8.5 + main | 2026-12-17 | 新增 3.7 节「点表与文件导入优化规范（P0/P1/P2）」（编码/分隔符自动兼容、多寄存器占用重叠预警、行号级错误报告、表头别名映射、追加/覆盖/新建窗口策略及检测结果一键转点表），并同步第 4 节与第 8 节路线 |
| v2.8.9 | v2.8.5 + main | 2026-12-16 | 新增 3.6 节 GUI 精简 5 菜单分类方案（文件/调试/记录/视图/帮助）与主工作区五大优化要点（连接质量徽章、基线快照高亮、一屏多译字节序、底部锁屏与检测 Diff、SQLite 健康灯），并细化 v2.8.6 / v2.9.0 演进路线 |
| v2.8.8 | v2.8.5 + main | 2026-12-16 | 新增 5 张 Mermaid 核心功能与架构流程图（总体连接调度、寄存器检测与多窗轮询、安全写入与 0/200/1000ms 回读验证、五层包架构、SQLite v1.6.0 & EVR1 证据落盘恢复），替换原纯文本架构树 |
| v2.8.7 | v2.8.5 + main | 2026-12-16 | 对照 `modbus-ai-studio` 真实源码补全 `internal/` 与 `cmd/` 全量包边界及 `recorder` 完整证据模块映射，同步 v2.8.5 发行资产与七档视口适配细节 |
| v2.8.6 | v2.8.5 | 2026-12-16 | 按四软件统一 9 节骨架重构；补齐第 7 节安全/隐私/更新机制与 `.mbraw` 原始证据衔接；同步 `main` 核心依赖基线 |
| v2.8.5 | v2.8.5 | 2026-12-16 | 同步 v2.8.5 基线（底部停靠寄存器检测、Linux Web 小屏适配、Go 1.26.12、SQLite v1.6.0 / EVR1 状态） |
| v2.8.0 | v2.8.0 | 2026-12-06 | 建立初始产品功能基线、总体架构与 SQLite v1.6.0 演进路线 |
