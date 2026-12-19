# 工业调试软件设计方案（design-scheme）

四款工业通信调试软件的 **SQLite v1.6.0 统一存储内核**、**日志与原始报文规范** 及各产品最新技术设计基线归档仓库。

---

## 目录结构

```text
design-scheme/
├── README.md                                                    # 仓库总览、基线对照与文档索引
└── docs/
    ├── database/
    │   └── SQLite统一数据库设计报告-v1.6.0-r2.1.md               # 共享规范：统一存储内核、DDL、切卷与恢复
    ├── logging/
    │   └── 工业调试软件日志与原始报文设计报告-v1.0.2.md           # 共享规范：日志分类、EVR1 原始段与 PCAPNG
    ├── modbus-ai-studio/
    │   └── product-design-v2.8.5.md                             # Modbus AI Studio 产品与技术设计（基线 v2.8.14，文档 v2.8.15）
    ├── opcua-ai-studio/
    │   └── product-design-v1.2.0.md                             # OPC UA AI Studio 产品与技术设计（v1.2.0）
    ├── s7-ai-studio/
    │   └── product-design-v1.6.3.md                             # S7 AI Studio 产品与技术设计（v1.6.3）
    └── commbox/
        └── product-design-v1.1.2.md                             # CommBox / VirtualCOM 产品与技术设计（v1.1.2）
```

---

## 共享底层技术规范

四款软件共用统一的存储内核与原始证据持久化协议，业务协议模型各自独立维护：

| 规范文档 | 当前版本 | 覆盖范围 |
| :--- | :--- | :--- |
| [SQLite 统一数据库设计报告](docs/database/SQLite统一数据库设计报告-v1.6.0-r2.1.md) | `v1.6.0-r2.1` | 纯 Go `modernc.org/sqlite` 单写 + 有界只读池、STRICT 表结构、索引、并发写入、原始文件对账、50 MiB 分卷归档与崩溃恢复 |
| [工业调试软件日志与原始报文设计报告](docs/logging/工业调试软件日志与原始报文设计报告-v1.0.2.md) | `v1.0.2` | 四软件独立日志分类与错误码、EVR1 原始段封装、PCAPNG 网络抓包、故障前后窗口（30s/10s）与脱敏诊断包 |

---

## 产品设计基线全套对照

四份产品设计文档均遵循统一 9 节骨架（定位约束 → 版本基线 → 功能协议 → 源码架构 → SQLite 与原始证据衔接 → 跨平台矩阵 → 安全隐私与更新 → 演进路线 → 参考与修订）：

| 产品 / 代码仓库 | 产品基线 / 文档版本 | 协议与核心能力 | 跨平台交付形态 | 原始报文与 SQLite v1.6.0 现状 | 核心设计约束与特色 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Modbus AI Studio**<br>[`modbus-ai-studio`](https://github.com/xiaolengWangWang/modbus-ai-studio)<br>[设计文档](docs/modbus-ai-studio/product-design-v2.8.5.md) | `v2.8.14` + `main`<br>文档 `v2.8.15` | Modbus TCP / RTU over TCP / ASCII over TCP / RTU & ASCII 串口；多窗轮询、点表工程值与 CSV 编码校验、探测转点表草稿、0/200/1000ms 控制回读、实时/历史日志多关键词筛选、只读诊断工作台与 AI 诊断 | Windows GUI（标准版 / Win7 兼容版）、macOS GUI（Intel / Apple Silicon）、Linux Web（x64 / arm64 / loong64）、`modbus-cli` | `.mbraw`<br>应用库（`appstore`）与报文库（`recorder` + `v16`）分离；已落地 EVR1 实时写入、PCAPNG 索引恢复、故障窗口、Capture Gap 与跨卷检索 | 底部停靠寄存器检测标签页（与扫描任务互斥）；单标签页诊断台、P1 导入三策略、SQLite ±5 帧钻取、`.mbraw`+PCAPNG 双轨时间线与链路体检（PR #37）已合入，PR #38 只读现场点检验证中，`v2.9.0` 持续推进生态配置导出（PR #39）、空洞感知分片优化（PR #40）、多从站发现与离线/CLI 协同；Windows 30 MiB 发布门禁；Go `1.26.12` |
| **OPC UA AI Studio**<br>[`opcua-ai-studio`](https://github.com/xiaolengWangWang/opcua-ai-studio)<br>[设计文档](docs/opcua-ai-studio/product-design-v1.2.0.md) | `v1.2.0`<br>文档 `v1.3.0` | OPC UA TCP（None / Basic256Sha256 / Aes128 / Aes256，Sign / SignAndEncrypt）；Endpoint 发现、证书固定校验、节点浏览、单点写入回读、viSCADA 属性对接 | Windows x64 单文件 EXE & ZIP、Linux 本机 Web（amd64 / arm64 / loong64，最多 8 独立窗口）、`opcua-cli`、`opcua-sim` | `.uacap`<br>桌面/Web 已落地 `UnifiedRecorder`（同会话批写、失败批次证据与 `.ai.json`）；CLI `-record` 统一及 `.uacap` 多 Chunk 重组待实施 | Windows 单文件 EXE 严格控制在 30 MB 内（v1.2.0 为 `29,460,480` 字节）；双维度质量快照对比、StatusCode 规则与只读 AI 证据包；禁止失败后自动安全降级；Web 默认仅监听 loopback |
| **S7 AI Studio**<br>[`s7-ai-studio`](https://github.com/xiaolengWangWang/s7-ai-studio)<br>[设计文档](docs/s7-ai-studio/product-design-v1.6.3.md) | `v1.6.3` + `main`<br>文档 `v1.3.0` | 经典 S7 TCP（TPKT / COTP / PDU 协商）；DB/M/I/Q 绝对地址与 V/VM 映射、点表核对、双击点位控制、0/200/1000ms 回读、10 套柔色主题 | Windows 10/11 x64 标准绿色包、Windows 7 SP1 x64 兼容包、`s7-cli`、`s7-sim`（故障注入模拟器） | `.s7raw`<br>已落地 `s7-v1600-*` 隔离卷、只读预检、`s7_packet_details`/`s7_packet_targets` 表与 GZIP 归档；`.s7raw` EVR1 与 PCAPNG 按 r2.1 演进 | 兼容 S7-200 非标准 Setup 响应；支持兼容 BYTE 与 Telegraf 1.33.0 `wordLen` 双读取模式；DB/M/I/Q 快照对比、S7 规则预判与只读 AI 证据包；已合入银河麒麟低分辨率滚动适配 |
| **CommBox / VirtualCOM**<br>[`serial-tool`](https://github.com/xiaolengWangWang/serial-tool) / [`virtualcom`](https://github.com/xiaolengWangWang/virtualcom)<br>[设计文档](docs/commbox/product-design-v1.1.2.md) | `v1.1.2` / `v0.2.3`<br>文档 `v1.2.0` | 串口、TCP Client/Server、UDP、HTTP(S)/cURL 与 VirtualCOM / PTY 虚拟串口多会话引擎；定时发送、自动应答、会话桥接、流式 AI 诊断 | Windows 原生桌面 GUI、macOS 原生 Cocoa GUI（Intel / Apple Silicon）、Linux CLI（AMD64 / ARM64） | `.seraw`<br>已落地 SQLite v1.6.0（Schema v2）、50 MiB 自动切卷、Sidecar v2（256 MiB + SHA-256）失败批次保护与脱敏诊断 ZIP | 支持 Portable 绿色目录与用户目录双模式；连接代次（epoch）隔离；多会话快照/帧 Diff、粘包/CRC/桥接规则与 Sidecar v2 联动；ZIP 安全解压与失败回滚 |

---

## 核心架构原则

1. **存储共核、协议独立**：统一使用纯 Go `modernc.org/sqlite`（单写连接 + 有界只读连接池），各软件独立设计协议业务表与错误码字典。
2. **原生字节零篡改**：各软件保留原生原始报文格式与原始字节（`.mbraw` / `.uacap` / `.s7raw` / `.seraw`），HEX/ASCII 展示与解析结果均为派生视图。
3. **解析与证据分离**：解析失败、解析器升级或脱敏导出均不得修改原始证据文件；脱敏副本作为独立派生文件生成。
4. **应用层与网络层分存**：TCP 网络层抓包保持标准 PCAPNG 格式独立登记，不套用 EVR1 封装；串口保留驱动边界原生 I/O 字节。
5. **可恢复持久化顺序**：严格遵循「先追加原始段并 `Sync()`，再提交 SQLite 索引事务」顺序；提交结果不确定时标记 `outcome_unknown`，禁止静默重放，通过 `batch_uid` / `capture_uid` 崩溃对账。
6. **默认只读与人工授权**：所有写控制路径须经人工显式授权、连接代次校验与独立回读；AI 诊断严格保持只读，不触发设备写入。

---

## 文档维护约定

- **版本独立标注**：各设计文档维护独立文档版本号，并在文件头部明确标注对应的软件基线版本与代码仓库。
- **基线演进方式**：软件大/中版本演进时，新增对应版本的设计文档并同步更新本 `README.md` 的目录树与基线对照表。
- **规范引用边界**：产品设计文档聚焦功能边界、交互工作流、协议适配与源码落地现状；通用建表 DDL、EVR1 字节格式与恢复协议以 `docs/database/` 与 `docs/logging/` 为唯一权威。
