# OPC UA AI Studio 产品与技术设计方案

**设计文档版本：v1.0.2**  
**产品基线：OPC UA AI Studio v1.1.2**  
**基线核对日期：2026-12-06**  
**产品仓库：xiaolengWangWang/opcua-ai-studio**  
**设计仓库：xiaolengWangWang/design-scheme**  
**文档状态：已核对当前 main、正式 Release、源码、SQLite 设计和日志/原始报文规范；作为后续研发与验收依据**

> 本文描述当前产品能力、OPC UA 专属架构、协议与安全边界、GUI 约束、SQLite v1.6.0 状态、原始报文取证目标、研发路线和正式验收标准。所有功能明确标注为“已实现”“部分实现”“待实施”或“暂缓”。设计目标不代表代码已经实现或通过现场互操作、压力和故障恢复验收。

---

## 1. 产品定位与设计原则

### 1.1 产品定位

OPC UA AI Studio 是面向工业现场工程师、设备调试人员和数据对接人员的 OPC UA 客户端调试工具，用于服务器发现、Endpoint 与安全配置、节点浏览、点位读取、质量检查、控制验证、通讯记录和故障分析。

产品定位是**轻量工业调试工具**，不是通用 OPC UA 工程建模平台，也不是 PLC 编程软件或生产控制系统。

核心工作流：

1. 输入服务器地址，发现 Endpoint，查看服务器实际提供的安全策略、消息安全模式和认证方式。
2. 明确选择安全配置并建立 Session；不自动降级为 None 或匿名。
3. 浏览地址空间，定位 NodeID，单点验证或维护读取清单。
4. 按范围全量发现变量、分批读取、显示 DataValue、StatusCode、数据类型、访问权限和时间戳。
5. 按 GOOD、BAD、UNCERTAIN、请求失败、解析失败和未读取筛选，导出可复核 CSV。
6. 对明确允许写入的点位执行单点写入确认和独立读回。
7. 查询连接记录、通讯事件、运行日志和本地趋势，必要时冻结证据并生成诊断包。

### 1.2 强制设计约束

| 约束 | 要求 |
|---|---|
| 主程序体积 | Windows OPCUAAIStudio.exe 不超过 30,000,000 字节；以最终写入图标和版本资源后的实际文件大小验收 |
| GUI | 保留 v1.1.2 紧凑单工作区布局，不因增加诊断功能重做主界面 |
| 高频操作 | 连接、单点/批量读取、轮询、点位结果和点位控制留在主工作区 |
| 低频操作 | 节点浏览、全量读取、日志、AI 诊断、连接安全配置、主题和高级工具放在菜单/弹窗 |
| 当前范围 | 先保证常用 OPC UA 客户端调试流程，不预先增加未启用功能的依赖、占位页面或插件框架 |
| 写入安全 | 默认只读；写入需要逐次明确授权、连接代次校验、类型验证、服务端结果和独立读回 |
| 数据可信 | OPC 原始 StatusCode、客户端执行状态、解析错误和业务核对结果分别记录 |
| 原始证据 | 服务级请求/结果记录不等于线缆原始报文；原始 Chunk、解析结果和 PCAPNG 必须分层保存 |
| 数据兼容 | 旧数据库保持原样；新事件库独立创建，不在启动时静默改写或删除旧数据 |
| 发布纪律 | 设计、代码、测试、现场互操作、正式 Release 分开验收，不跳过测试、不提前打 tag |

### 1.3 非目标与暂缓范围

当前精简产品不默认建设：

- 多服务器同一工作区并行管理、复杂项目管理和大型分组系统。
- 原生 Subscription / MonitoredItem 管理和 Publish 通知。
- OPC UA HistoryRead、历史事件和服务器侧历史聚合。
- 方法调用、复杂结构编辑、嵌套数组写入和 NodeSet 模型编辑。
- 完整 OPC UA Server、Pub/Sub、OPC Classic DA、RFID/AutoID。
- 数据路由、协议转换、自动控制和 AI 自动执行设备动作。

这些能力在历史完整参考设计中有研究记录，但不属于当前精简交付范围。后续只有在出现明确需求并完成独立评审后才启动。

---

## 2. v1.1.2 正式基线

### 2.1 仓库、分支和版本

已核对产品仓库：

- 仓库：xiaolengWangWang/opcua-ai-studio
- 默认分支：main
- 当前 main 基线提交：75f3720b47ef0d295d814d82475868ae2c172611
- 正式版本：v1.1.2
- Release 标签目标提交：d6d76e0e75d302257d99096e7c1efde40d4c8cf2
- v1.1.2 Release 已发布，不能再把它描述为未发布候选版本。

正式入口：

- [GitHub 源码仓库](https://github.com/xiaolengWangWang/opcua-ai-studio)
- [GitHub Release v1.1.2](https://github.com/xiaolengWangWang/opcua-ai-studio/releases/tag/v1.1.2)
- [v1.1.2 发行说明](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/docs/releases/v1.1.2.md)
- [README 使用说明](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/README.md)

### 2.2 当前技术栈

| 项目 | 当前版本 / 方案 |
|---|---|
| Go | 1.26.0 |
| OPC UA SDK | github.com/gopcua/opcua v0.9.1 |
| 桌面 GUI | fyne.io/fyne/v2 v2.8.1 |
| SQLite | modernc.org/sqlite v1.60.1 |
| 数据库访问 | database/sql |
| Windows | Fyne 桌面程序、CLI、模拟器 |
| Linux | 本机 Web 服务、CLI、模拟器 |
| Web 前端 | 嵌入式 HTML / CSS / JavaScript |
| 记录目录 | Windows %AppData%/OPCUAAIStudio/records；Linux 默认 $XDG_CONFIG_HOME/OPCUAAIStudio/records，未设置时为 ~/.config/OPCUAAIStudio/records |

### 2.3 正式发行资产

v1.1.2 Release 已提供：

| 平台/用途 | 发行资产 |
|---|---|
| Windows 桌面单文件 | OPCUAAIStudio-1.1.2-Windows-x64.exe |
| Windows 全量包 | OPCUAAIStudio-1.1.2-Windows-x64.zip |
| Windows CLI / 模拟器工具包 | opcua-tools-1.1.2-Windows-x64.zip |
| Linux x86_64 | OPCUAAIStudio-1.1.2-linux-amd64.tar.gz |
| Linux ARM64 | OPCUAAIStudio-1.1.2-linux-arm64.tar.gz |
| Linux LoongArch64 | OPCUAAIStudio-1.1.2-linux-loong64.tar.gz |
| 校验文件 | SHA256SUMS.txt |

Windows 主程序 Release 资产实际大小为 **29,395,456 字节**，低于 30,000,000 字节硬上限，当前余量为 604,544 字节。后续每次增加依赖、字体、图标或嵌入资源，都必须重新测量最终 EXE；不得用 ZIP 大小或未写入版本资源前的临时 EXE 代替验收。

### 2.4 发布验证边界

v1.1.2 发行说明记录的验证范围包括：

- Windows / Linux go vet 和全量 Go 测试。
- Linux Race 检测。
- CGO_ENABLED=0 纯 Go SQLite 与 Web 集成测试。
- Windows / Linux CLI、模拟器及 Linux Web 包构建和启动检查。
- Windows / Linux 正式发行资产及 SHA-256 校验。

这些验证说明 v1.1.2 的发布范围，不代表 OPC UA 原始 Chunk 捕获、PCAPNG、完整 Volume 归档和现场 10,000 events/s 压力验收已经完成。

---

## 3. 当前功能清单与实现边界

### 3.1 连接和安全

| 功能 | v1.1.2 能力 | 状态 |
|---|---|---|
| Endpoint | opc.tcp://host:port[/path] 校验、端点发现 | 已实现 |
| 安全策略 | None、Basic256Sha256、Aes128_Sha256_RsaOaep、Aes256_Sha256_RsaPss | 已实现上述明确枚举 |
| 消息安全模式 | None、Sign、SignAndEncrypt | 已实现 |
| 用户认证 | Anonymous、Username | 已实现 |
| 客户端证书 | PEM / 文件路径 | 已实现 |
| 客户端私钥 | 未加密 RSA PEM，PKCS#1 / PKCS#8 | 已实现 |
| 可信服务器证书 | PEM / 文件路径；按完整 DER 字节比对所选 Endpoint 返回的服务器证书 | 已实现固定信任校验 |
| 自动安全降级 | 不自动把失败连接降为 None 或匿名 | 已实现禁止自动降级 |
| 服务器信息 | 产品、版本、Endpoint Host、NamespaceArray、会话信息 | 已实现 |
| 连接历史 | 地址、安全策略、模式、账号、结果、服务器和时长 | 已实现 |
| 连接数测试 | 逐个建立会话、测量服务器接受数量、结束测试会话 | 已实现 |
| 多服务器工作区 | 同一窗口多个独立连接树/会话 | 暂缓；可通过新建独立窗口连接不同服务器 |

连接参数验证规则：

- Endpoint 必须使用明确的 opc.tcp Scheme、Host 和 1..65535 端口。
- Endpoint URL 不得携带用户名、密码、Query 或 Fragment。
- None 策略必须配合 None 模式；非 None 策略必须配合 Sign 或 SignAndEncrypt。
- 加密连接必须提供客户端证书、RSA 私钥和可信服务器证书。
- 密码不能脱离用户名单独填写；Username 认证时的密码由服务器验证，空密码不保证被接受。
- 只有服务器实际公布且匹配用户选择的策略、模式和认证方式，才允许连接。
- 证书不匹配时直接失败，不自动信任服务器新证书。

### 3.2 节点浏览和发现

| 功能 | 当前能力 | 状态 |
|---|---|---|
| 逐层浏览 | Browse、层级引用、ContinuationPoint 分页 | 已实现 |
| 多父节点浏览 | 一次请求浏览多个父节点，逐项返回子节点 | 已实现 |
| 节点搜索 | 名称、BrowseName、NodeID 搜索 | 已实现 |
| 全量遍历 | 从指定父节点递归遍历 Object / Variable | 已实现 |
| 命名空间范围 | 可使用 ns=2 等命名空间作为读取/搜索范围 | 已实现 |
| 读取范围控制 | 最大 60,000 个变量、100,000 个节点 | 已实现硬限制 |
| 去重与循环 | 规范化 NodeID 去重，防止重复引用和循环 | 已实现 |
| 停止任务 | 取消读取/遍历并保留已取得结果 | 已实现 |
| 网络服务器发现 | 本机网段扫描和常用 OPC UA 端口探测 | 已实现 |
| NodeSet / 模型图 | 模型导入、依赖分析和关系图 | 暂缓 |

网络发现当前默认端口包括：

4840、4841、4862、4890、48010、49320、53530、62541。

扫描逻辑会识别并跳过常见 VPN、代理隧道、虚拟机和容器网卡；默认将本机网段限制在合理范围并控制连接速率。网络发现是现场定位辅助，不是未经授权的全网扫描器。

### 3.3 单点、批量和全量读取

| 功能 | 当前行为 | 状态 |
|---|---|---|
| 单点验证 | 手动输入或选择一个 NodeID，读取后更新该点结果 | 已实现 |
| 读取清单 | 每行一个 NodeID，批量读取 | 已实现 |
| 读取属性 | 可同时读取 Value、DataType、UserAccessLevel | 已实现 |
| 全量读取 | 从父节点遍历层级引用，生成变量列表并读取 | 已实现 |
| 进度 | 显示已读取数量、当前批次和任务状态 | 已实现 |
| 部分结果 | GOOD、BAD、UNCERTAIN、UNKNOWN 和未读取分开保留 | 已实现 |
| 取消 | 停止后保留已完成结果并标记范围不完整 | 已实现 |
| 轮询 | 按指定间隔重复读取 | 已实现 |
| 自动刷新 | 对当前显示点位原位更新，突出显示近期变化值 | 已实现 |

当前批次调度参数：

- 单次底层 Read 请求最多 10,000 个节点。
- 全量读取初始批次 100 个点。
- 根据响应速度逐步增加，最高 5,000 个点。
- 单条消息预算约 512 KiB。
- 批次之间默认间隔 20ms。
- 对可识别的批量限制/超时按策略减小批次。
- 全量遍历最多 60,000 个变量、100,000 个节点；达到上限必须明确报告范围未完成。

大批次读取不是服务器侧原子快照。多个批次的采样时刻可能不同，报告必须保留任务范围、开始/结束时间、已完成数量和完整性。

### 3.4 质量、执行状态和数据类型

OPC UA 原始质量与客户端执行状态是两个维度，不能混为一个“成功/失败”字段。

| 维度 | 值 | 含义 |
|---|---|---|
| OPC 质量 | GOOD | 服务器 DataValue 的 StatusCode 为 Good |
| OPC 质量 | BAD | 服务器返回 Bad 状态 |
| OPC 质量 | UNCERTAIN | 服务器返回 Uncertain 状态 |
| OPC 质量 | UNKNOWN | 未取得可判断质量的 DataValue，或质量位无效 |
| 执行状态 | READ | 已取得并处理该点结果 |
| 执行状态 | REQUEST_FAILED | 请求未能完成或没有有效 DataValue |
| 执行状态 | PARSE_FAILED | 返回值无法按支持的数据模型解析 |
| 执行状态 | TYPE_MISMATCH | 用户指定类型与服务器返回类型不一致 |
| 执行状态 | NOT_READ | 任务未执行到该点或被停止 |

每条读取结果保留：

- 完整 NodeID。
- 读取值及实际 DataType。
- 原始 32 位 StatusCode。
- SourceTimestamp。
- ServerTimestamp。
- 客户端接收时间。
- UserAccessLevel。
- 执行状态和错误原因。
- 读取任务 ID、父节点范围和范围完整性。

当前支持的数据类型：

Boolean、SByte、Byte、Int16、UInt16、Int32、UInt32、Int64、UInt64、Float、Double、String、DateTime、ByteString。

读取可使用 Auto 自动识别类型；写入必须显式选择类型。64 位整数以十进制字符串表示，避免 JSON / JavaScript 精度损失。数组输入使用 JSON，ByteString 使用十六进制，DateTime 使用 RFC3339。

### 3.5 点位筛选、导出和 viSCADA 属性

当前结果页支持：

- 全部、GOOD、BAD、UNCERTAIN、UNKNOWN。
- 不存在节点。
- 可写（控制点位）。
- 含中文 NodeID。
- 请求失败。
- 解析/类型错误。
- 未读取。

同时支持模糊搜索、精确搜索、多关键字搜索、表格排序、表格/树状/卡片/趋势视图、复制结果和 CSV 导出。

CSV 导出冻结当前结果快照，不在导出时重新读取设备。当前字段包括 Endpoint、NodeID、类型、值、质量、StatusCode、读取/源/服务器时间、错误、显示名称、任务状态、执行状态、任务 ID、父节点范围、范围完整性和读写权限。中文使用 UTF-8 BOM，64 位整数按十进制文本保留。

viSCADA 相关能力：

- 解析和校验属性标识。
- 从属性标识推导数据类型并给出建议标识。
- 导出 viSCADA 属性表。
- 按全部、GOOD、控制点位等范围导出。
- 导入属性表验证，按属性标识读取并区分 GOOD、BAD、不存在和可写点。
- 支持中文 NodeID 筛选和导出。

这些功能属于 OPC UA 点位调试和属性对接辅助，不代表支持所有厂商私有信息模型。

### 3.6 写入和控制

当前写入为单点操作，不是事务性批量写入。

现有安全流程：

1. 用户选择结果点位或手动指定 NodeID。
2. 打开独立“写入点位”弹窗，显示 Endpoint、NodeID、名称、类型和当前值。
3. 用户明确选择写入类型并填写目标值。
4. 用户勾选“允许写入”。
5. 表单检查连接代次、Endpoint、类型和值。
6. 服务层要求 approved=true 且写请求绑定非零连接代次。
7. 发送一次 OPC UA Write。
8. 根据服务器 StatusCode 区分 CONFIRMED、REJECTED 和 UNKNOWN。
9. 服务端确认后独立 Read 回读，并比较值。
10. 每次提交后清除“允许写入”，下一次写入必须重新授权。

状态规则：

- CONFIRMED：服务端返回 Good 写入结果。
- REJECTED：服务端明确拒绝。
- UNKNOWN：超时、连接关闭、响应数量不一致或无法确认最终状态。
- 读回一致：独立读取值与目标值一致。
- 读回不一致：服务端确认但读回不同。
- 无法确认：读回失败或结果不足以判定。

**禁止自动重发 UNKNOWN 写入。** 服务端确认不等于工艺过程已经稳定；读回一致也不代表设备已经完成动作。

后续安全补强必须在 service 层重新检查当前会话、点位质量和 UserAccessLevel，不能只依赖 GUI 按钮是否显示或用户传入的 approved 布尔值。

### 3.7 本机演示、CLI 和模拟器

本机演示服务器使用回环地址，提供 Counter、Temperature、Enabled、Message、Samples、ReadOnly 等变量；可以验证读取、写入确认、读回、BAD 节点和导出流程。

模拟器支持大规模测试模式，例如 50,000 个变量、分组节点、部分只读点和 BadNoCommunication 场景。模拟器用于协议行为、UI、分页、负载和故障处理回归，不等同于现场 PLC 或第三方 OPC UA Server 认证。

CLI 支持：

- Endpoint 发现。
- Browse。
- 单点和多点 Read。
- 显式类型 Write。
- JSON 输出。
- -allow-write 写入授权。
- 记录输出和退出码。

退出码规则：

- 0：所选任务成功。
- 1：通讯、点位、记录或读回失败。
- 2：参数错误或未获写入允许。

**CLI 记录器差异（v1.1.2 当前 main）：**桌面版和 Linux Web 通过 service.Controller 使用 SQLite v1.6.0 的 UnifiedRecorder，新卷写入统一 events / event_payloads 模型；CLI 的 -record 仍调用 recorder.OpenDaily，写入旧 Recorder 的 packets.sqlite3 分卷及旧表结构。因此 CLI 记录尚未统一到 v1.6.0，CLI 与桌面/Web 的新记录不能按同一事件模型直接查询。后续应将 CLI 新记录适配到 UnifiedRecorder，并保留旧 packets.sqlite3 的只读兼容；不得在 CLI 启动时自动改写旧库。

### 3.8 Windows GUI 与 Linux Web

**Windows 桌面版**

- 单一“调试”工作区。
- 顶部连接栏。
- 单点/批量读取快速切换。
- 批量参数条可折叠。
- 全宽点位数据表。
- 全量读取使用独立小弹窗。
- 节点浏览、通讯日志和 AI 诊断通过菜单弹窗打开。
- 支持新建独立窗口连接另一台服务器。
- 表格、树状、卡片和趋势视图。
- 菜单管理低频操作和主题。

**Linux Web 版**

- 嵌入式 Web UI、OPC UA 服务和 SQLite 记录器。
- 默认监听 127.0.0.1:8787，可使用 -port 修改。
- 默认只监听回环地址；远程使用建议通过 SSH 本地端口转发。
- 提供 Endpoint 发现、连接、安全认证、证书输入、节点浏览、批量/全量读取、自动刷新、写入确认与读回、运行日志和主题。
- API 使用 JSON 对象，拒绝未知字段和跨来源请求，限制请求体大小。
- 不得把当前仅回环监听的服务直接暴露到公网或生产网段；如需远程服务，必须先单独设计身份认证、TLS、访问控制、审计和部署边界。

### 3.9 主题与 GUI 视觉规范

当前六种主题：

1. 工业蓝（跟随系统）
2. 雾霭蓝
3. 鼠尾草绿
4. 暖砂米色
5. 淡雅薰衣草
6. 柔夜石墨

GUI 规范：

- 保持紧凑字号和高信息密度。
- 连接、读取、点位结果是主视觉中心。
- GOOD / BAD / UNCERTAIN 既用颜色，也用文字标识。
- 可写点位单独突出，不以颜色代替权限提示。
- 低频内容放在菜单和弹窗，不增加主页面标签数量。
- 大点表按需渲染，避免每次刷新全量格式化 50,000 行。
- 结果筛选、排序后，控制操作必须按 NodeID 和当前连接绑定，不依赖显示行号。
- 新增报文诊断入口优先作为现有“通讯与日志”弹窗的详情页，不重做主工作区。

---

## 4. OPC UA 协议与通信架构

### 4.1 当前协议实现边界

当前实现基于 gopcua/opcua v0.9.1，通过 internal/opcua 适配层实现：

- Endpoint discovery。
- OPC UA TCP 连接。
- SecureChannel 与 Session 建立/关闭。
- Anonymous / Username 认证。
- Read、Write、Browse。
- Browse ContinuationPoint。
- ServerInfo、NamespaceArray 和节点属性读取。

协议 SDK 负责底层 UACP / SecureChannel 编解码。当前应用层事件记录在 SDK 服务操作边界，不是原始线缆 Chunk 捕获。

当前尚未实现或不应宣称已实现：

- 原始 UACP Chunk 的独立捕获和 .uacap 证据段。
- 多 Chunk 逻辑消息重组数据库。
- 完整 OPC UA Service 请求/响应原始二进制解析器。
- 操作系统 TCP PCAPNG 自动捕获与 OPC UA 消息关联。
- 原生 Subscription / Publish 通知管理。

### 4.2 连接阶段

**连接顺序：**

1. Endpoint Discovery / GetEndpoints。
2. 用户选择 Endpoint、SecurityPolicy、MessageSecurityMode 和身份认证。
3. TCP Connect。
4. OPC UA TCP HEL / ACK / ERR。
5. SecureChannel Open / OPN。
6. 按用户选择的策略执行 Sign 或 SignAndEncrypt。
7. CreateSession / ActivateSession。
8. Session 建立后执行 Browse、Read、Write 和 Close。

每一阶段需要独立的状态、时间、错误和证据。TCP 成功不等于 SecureChannel 成功；SecureChannel 成功不等于 Session 激活成功；Session 成功不等于节点可读或可写。

### 4.3 OPC UA 安全策略和证书

当前允许的安全策略与模式以代码明确枚举为准：

| SecurityPolicy | MessageSecurityMode |
|---|---|
| None | None |
| Basic256Sha256 | Sign / SignAndEncrypt |
| Aes128_Sha256_RsaOaep | Sign / SignAndEncrypt |
| Aes256_Sha256_RsaPss | Sign / SignAndEncrypt |

安全连接检查：

- Endpoint 实际提供所选策略、模式和身份令牌类型。
- 客户端证书可读取并解析。
- 私钥为当前实现支持的未加密 RSA PEM 格式。
- 可信服务器证书必须与服务器 Endpoint 返回的证书 DER 完全一致。
- 连接变化、证书变化或认证失败不得自动降级。
- 密码、私钥、API Key 不写入普通连接历史、运行日志或诊断包。

后续证书体系扩展如证书链、CRL、应用 URI、主机名、GDS、ECC 和自动证书轮换，应独立评审和互操作验证，不得由当前固定证书比对推导为已经支持。

### 4.4 NodeID 和 Namespace

当前地址输入支持明确的 NodeID 标识：

- Numeric：i=85
- String：ns=2;s=Counter
- GUID：ns=2;g=...
- ByteString：ns=2;b=...

String 标识支持中文、空格和逗号。中文输入法输入的全角 ＝、；只在 NodeID 前缀字段中规范化为半角；标识符本身保持原样。省略 Namespace 的字符串 NodeID 当前按 Namespace 0 处理。

关键规则：

- Namespace Index 是当前服务器 NamespaceArray 中的索引，不是跨服务器永久身份。
- 重连后比较 NamespaceArray；发生变化或无法验证时，当前实现清除旧点位和浏览结果，要求重新浏览。
- 后续持久化点位身份应采用 NamespaceURI + IdentifierType + IdentifierValue；当前 NodeID 只用于当次会话的协议访问。
- DisplayName、BrowseName 和别名只用于显示，不能代替稳定点位身份。
- 跨服务器同名 NodeID 不得合并。

### 4.5 Read、DataValue 和质量

Read 请求使用 TimestampsToReturnBoth，保留 SourceTimestamp 和 ServerTimestamp。应用另记录客户端接收时间。

读取结果按原始 StatusCode 高位质量位区分 Good、Uncertain、Bad；保留完整 32 位 StatusCode。客户端解析失败、类型不匹配、请求失败和未读取是执行状态，不能覆盖服务器 StatusCode。

批量读取使用有界请求、消息预算和分批策略。服务器拒绝批量请求时，应按可识别错误调整批次；连接中断时保留已完成项，不将未执行点伪装为 BAD。

### 4.6 Browse 和 ContinuationPoint

- Browse 使用 HierarchicalReferences 和 IncludeSubtypes。
- 对象和变量按层级引用遍历；不沿非层级引用无限扩展。
- 每个 Browse 结果集按 ContinuationPoint 继续读取，直到完成。
- 任务取消或错误时释放仍有效的 ContinuationPoint。
- 规范化 NodeID 去重，防止重复引用和循环。
- 节点数和变量数达到硬限制时，明确标记范围未完成。
- 跨服务器引用只显示来源，不自动连接其他服务器。

---

## 5. 连接生命周期、重连和操作调度

### 5.1 单连接操作门控

当前单个 Controller / Session 的操作通过统一 gate 串行化。GUI 和 Web 共享 service 层，不应各自直接创建并发 OPC UA Client。

约束：

- 同一 Session 避免多个重叠读写操作造成状态错配。
- 读取、浏览、写入、轮询和心跳共用连接状态。
- 手动单点/清单/全量检查开始时停止当前轮询。
- 取消任务必须能结束调度并释放资源。
- 连接代次变化后，旧窗口、旧写入确认和旧请求结果不得更新新会话。
- 不同窗口使用独立 Controller 和 Session；共享记录目录但不共享连接状态。

### 5.2 自动重连

当前行为：

- 每 5 秒执行一次心跳检查。
- 连续 2 次无响应或检测到 SDK 连接关闭后判定连接丢失。
- 重连等待从 2 秒开始递增，最大 30 秒。
- 重新连接后恢复之前的只读轮询。
- 重连前后校验 NamespaceArray；不一致或无法确认时清除旧点位，要求用户重新浏览。
- 旧写入确认因连接代次变化失效；不能恢复待执行写入。

自动重连只表示恢复会话和显式允许恢复的只读任务，不代表数据连续、订阅无丢失或设备状态没有变化。

### 5.3 请求超时与迟到结果

- 连接超时、请求超时和用户取消分别记录。
- 请求结果绑定 ConnectionID、RequestID 和连接代次。
- 超时后迟到的 SDK 事件不能更新新连接结果。
- UNKNOWN 写入不能自动重发。
- 自动重连不自动恢复写入或方法调用意图。
- 请求失败、服务器返回 Bad StatusCode 和本地解析失败分别分类。

---

## 6. GUI 页面和操作设计

### 6.1 主工作区

| 区域 | 内容 |
|---|---|
| 顶部连接栏 | 地址、端口、连接/断开、连接状态 |
| 高频读取栏 | 单点/批量模式、NodeID 清单、类型、数量、间隔、读取/轮询 |
| 点位数据区 | NodeID、名称、类型、读写权限、值、质量/StatusCode、时间、执行状态/错误 |
| 结果汇总 | 总数、GOOD、BAD、UNCERTAIN、UNKNOWN、请求失败、未读取 |
| 点位操作 | 单点验证、选中点位写入、复制 NodeID、属性标识和诊断信息 |
| 状态栏 | 连接、读取进度、轮询、记录健康、最近错误 |

### 6.2 菜单组织

| 菜单 | 低频功能 |
|---|---|
| 文件 | 新建窗口、导入 viSCADA 属性表、导出 CSV/属性表、复制结果、打开记录目录、历史日志 |
| 连接 | 连接/断开、搜索服务器、发现 Endpoint、安全设置、连接配置、连接历史、基准点位、自动重连、服务器信息、连接数测试、本机演示 |
| 读取 | 单点/批量模式、单点读取、写入选中点位、批量读取、开始/停止轮询、全量读取、自动刷新 |
| 筛选 | 点位搜索方式、节点搜索方式、质量和高级条件 |
| 视图 | 表格/树状/卡片/趋势、展开/折叠、趋势时间范围、采集参数显示 |
| 工具 | 节点浏览、通讯与日志、AI 辅助诊断、通讯 JSON/CSV、运行日志 |
| 主题 | 六种主题即时切换 |
| 帮助 | 操作手册、质量与统计说明、检查更新、关于 |

新增原始报文分析和 TCP 抓包功能时，应扩展现有“通讯与日志”弹窗，不改变主工作区信息结构。

### 6.3 点位结果与操作绑定

- 结果行选择只用于选中点位。
- 写入弹窗必须绑定完整 NodeID、Endpoint 和连接代次。
- 筛选、搜索和排序后，写入目标必须从真实结果记录解析，不能使用显示行号推断。
- 点位质量和 UserAccessLevel 分开显示。
- BAD 点位仍然保留服务器值和原始状态码；不能因 BAD 自动删除。
- 不存在、无权限、请求失败和未读取必须有不同说明。
- 大点表使用按需渲染，详情页再读取大型历史或原始证据。

---

## 7. SQLite v1.6.0 当前实现与差距

### 7.1 已经实现的统一存储能力

v1.1.2 正式版已经完成 SQLite v1.6.0 的重要基础部分：

| 模块 | 当前实现 | 状态 |
|---|---|---|
| SQLite 驱动 | Windows / Linux 统一 modernc.org/sqlite v1.60.1 | 已实现 |
| Schema 迁移 | schema_migrations，有序事务化迁移 | 已实现 |
| 桌面/Web 新事件模型 | sessions、events、event_payloads | 已实现 |
| 卷身份 | volume_meta.volume_uid | 已实现 |
| 严格表 | STRICT 表、外键 | 已实现 |
| 全文搜索 | FTS5、维护触发器 | 已实现 |
| 管理视图 | v_events_readable、v_session_stats、v_recent_errors | 已实现 |
| 单写连接 | 单写连接池 | 已实现 |
| 只读连接池 | 桌面/Web 分档、mode=ro、query_only=ON | 已实现 |
| 异步队列 | 4096 条队列 | 已实现 |
| 批量写入 | 默认 100 条或 150ms 刷新 | 已实现 |
| 写入失败 | 失败批次保留，健康状态和未提交数可见 | 已实现 |
| BUSY / LOCKED | 明确可重试错误有限退避，最多 3 次尝试 | 已实现 |
| COMMIT 不确定 | 不自动重放，标记 outcome unknown | 已实现 |
| 跨进程租约 | 活动库/只读库共享租约，清理要求独占租约 | 已实现基础保护 |
| 旧数据库 | 新事件卷独立创建，旧库文件保留原样 | 已实现 |
| 本地 AI 诊断包 | .ai.json、默认不带目标地址、不读取原始载荷、大小上限 | 已实现基础能力 |
| 本地趋势 | series / samples，采样块压缩存储 | 已实现 |

### 7.2 当前记录器的实际数据模型

当前 UnifiedRecorder 使用统一核心模型：

- schema_migrations
- volume_meta
- sessions
- events
- event_payloads
- series
- samples

events 记录服务级 TX/RX/SYS 事件，字段包括 RequestID、方向、状态、UTC 毫秒时间、RTT 微秒、摘要和元数据。event_payloads 是事件附属载荷表。series/samples 保存本地趋势采样。

当前新事件卷使用日分卷和约 50,000,000 字节 SQLite 主库页数上限。记录器采用单写、有界只读池、WAL、队列、批量事务和会话 UID。桌面读池默认最大 min(4, CPU) 个连接，Web 读池默认最大 min(8, CPU) 个连接。

当前历史 packets.sqlite3 结构与 v1.6 统一事件结构不同。Windows 桌面和 Linux Web 的新采集记录使用 UnifiedRecorder 写入独立 events.sqlite3 日分卷；旧 packets.sqlite3 保持原样，不在启动时原地改表。另需注意，当前 CLI 的 -record 路径仍调用旧 Recorder.OpenDaily，记录格式与桌面/Web 的 UnifiedRecorder 不同；后续必须统一 CLI 记录格式或明确文档化，不能宣称 CLI 已写入统一 v1.6 事件卷。

### 7.3 v1.1.2 尚未完成的 SQLite 工作

**v1.1.2 发行说明明确指出：活跃卷清单、WAL 检查点受阻后的恢复、gzip 封存及现场样本吞吐验收仍待完成。**

| 项目 | 当前情况 | 后续要求 |
|---|---|---|
| 活跃 Volume manifest | 每卷有 volume_meta，但完整跨卷 manifest 生命周期尚未闭合 | 建立活动卷清单、状态和启动恢复对账 |
| 切卷 | 已有按日/容量切卷、建立新卷并复制活动 Session 元数据 | 增加每个切换阶段的持久化状态和崩溃恢复 |
| WAL checkpoint | 当前具备 WAL 模式和连接关闭，但完整受阻检查点恢复流程未完成 | 显式执行有超时 checkpoint；busy/error 时保留主库、WAL、SHM |
| gzip 归档 | 当前字段/趋势 zlib 压缩不是完整 Volume gzip 归档 | 完整 Volume gzip 封存、校验、原子发布和恢复 |
| Volume manifest | 当前无完整 manifest + checksums 归档清单 | 记录数据库、原始段、PCAPNG、批次和窗口 |
| 归档保留 | 需要区分归档保留和解压缓存 | 默认 10 份已验证归档、3 份解压缓存，按引用保护清理 |
| 现场吞吐 | Release 测试不等于真实现场样本压测 | 用可追溯 OPC UA 样本做 10,000 events/s 突发验收 |
| 完整性检查 | 当前核心事件库有 schema、外键和查询测试 | 增加完整 Volume / 外部原始证据逐文件校验 |

### 7.5 SQLite v1.6.0-r2.1 对照核查（2026-12-06）

以《SQLite统一数据库设计报告 v1.6.0-r2.1》为准，当前产品 main 与开发分支必须分开统计，不能把开发分支能力写成正式版能力。

**已核实的 main 基线：**
- 统一事件库仍有 `sessions.total_frames / error_frames`，r2.1 要求迁移为 `total_events / error_events`，并重建计数触发器和统计视图。
- 当前 main 尚无 `volume_archives` / `volume_archive_items`。
- 当前 main 尚无 OPC UA `opcua_capture_files`、`opcua_pcap_files`、`opcua_write_batches`、`opcua_raw_chunks`、`opcua_reassembled_messages`、`opcua_decoded_messages`、TCP packet 索引、专属 logs/errors、capture runs/windows/gaps 和 service-call 关联表。
- 当前通讯事件记录仍是服务级事件；没有 UACAP/EVR1 原始段写入器，也没有 PCAPNG OS 抓包实现。

**开发分支 `feat/opcua-sqlite-v1.6.0-archive-v1.0.0` 的增量：**
- 已增加 schema migration v4：`volume_archives`、`volume_archive_items`、`opcua_capture_files`、`opcua_pcap_files`、`opcua_write_batches`。
- 现有 gzip 代码仍只是 SQLite 数据库文件归档，不符合 r2.1 完整 Volume 归档。
- 已增加 fail-closed 防护：只要卷中存在已登记 UACAP 或 PCAPNG 文件，SQLite-only 归档就拒绝执行，防止遗漏原始证据。
- PR #3 保持 Draft，不能合并或发版为完整 Volume 归档。

**r2.1 必须遵守的文件模型：**
- 每个软件独立 `*_capture_files`，只登记协议 EVR1 原始段；PCAPNG 使用独立 `*_pcap_files`。
- 文件状态固定为 0=ACTIVE、1=SEALING、2=SEALED、3=VERIFIED、4=QUARANTINED；`indexed_size_bytes <= durable_size_bytes <= size_bytes`。
- 产品文件头 72 字节；OPC UA magic 为 `UACAP\\0\\0\\0`，product_id=2；UUID 使用 RFC 4122 canonical 16-byte 顺序。
- EVR1 记录头 88 字节，之后是原始 payload 和 12 字节尾部；`record_len = raw_len + 100`，`file_offset = record_offset + 88`。
- `capture_uid` 在捕获边界生成并在重试中保持不变；`batch_uid` 用于组批；`record_seq` 在单文件内从 1 严格递增。
- `captured_at_ns` 是原始索引的权威 UTC 纳秒时间；原始 payload SHA-256 与完整 EVR1 批次 SHA-256 分开计算。
- PCAPNG 保持标准 block，不套用 EVR1，不被解析器改写。

**完整 Volume 归档验收：**
归档必须在同一 Volume 内包含 `index.sqlite`、全部 UACAP 段、全部 PCAPNG 文件、`manifest.json` 和 `checksums.sha256`。先封存并切换活动卷，再等待所有文件 Sync/关闭、释放读池、完成 WAL TRUNCATE checkpoint；通过 SQLite Backup API 或 `VACUUM INTO` 创建快照。归档发布前必须完整解压复核 SHA-256、EVR1、PCAPNG、SQLite integrity/foreign-key、批次和偏移关系。归档表登记 VERIFIED 后才可进入淘汰候选；源卷删除仍需检查读者、诊断包、冻结窗口引用和回滚策略。

**禁止的验收口径：** 单独压缩 `index.sqlite`、只验证 gzip 解压、只验证 SQLite integrity_check，均不能称为 r2.1 Volume 归档通过。

### 7.4 新旧数据库兼容规则

- 不在应用启动时自动迁移旧 packets.sqlite3。
- 不静默删除、覆盖或重建用户原有数据库。
- 新建 v1.6 事件卷，与旧库并行保留。
- 历史转换必须由独立迁移程序执行，先对副本操作。
- 迁移前后核对 Session 数、Event 数、时间范围、趋势样本和载荷校验值。
- 未知或无法恢复的历史字段保持未知，不伪造 OPC UA 原始 Chunk。
- 新旧数据的查询入口、历史可见范围和回滚策略必须明确说明。
- 未完成跨格式历史查询验收前，不得声称新界面已自动整合全部旧历史记录。

---

## 8. OPC UA 专属日志和原始报文设计

### 8.1 当前记录边界

当前 internal/opcua.Client 在 SDK 服务操作边界记录：

- GET_ENDPOINTS
- CONNECT
- DISCONNECT
- READ
- WRITE
- BROWSE

这些事件包含逻辑操作、请求编号、目标 NodeID、结果、StatusCode、错误和耗时。当前 README 明确说明记录的是**服务级请求和结果，不是加密连接的原始线缆字节**。

因此：

- 当前 events / event_payloads 不能被描述为已完成 OPC UA TCP 原始报文抓包。
- 当前日志中的 READ/WRITE/BROWSE 不等同于完整 UACP Message Chunk。
- 当前没有可直接导入 Wireshark 的 OPC UA 应用层原始 Chunk 记录链路。
- 当前没有 OPC UA 多 Chunk 重组和按 parser_version 保存的独立解码结果表。

### 8.2 OPC UA 专属日志类别

依据日志与原始报文设计规范，专属类别固定为：

| 类别 | 记录内容 |
|---|---|
| ENDPOINT | Endpoint 发现、连接和不可用 |
| TCP | TCP 连接、断开、重传和超时 |
| CHANNEL | SecureChannel 打开、续期和关闭 |
| SESSION | CreateSession、ActivateSession、CloseSession |
| NODE | Namespace、NodeId、Browse 和节点解析 |
| SUBSCRIPTION | Subscription 和 MonitoredItem 状态 |
| PUBLISH | Publish、KeepAlive、通知和队列溢出 |
| SERVICE | Read、Write、Browse、Call 等服务请求响应 |
| STATUS | Good / Uncertain / Bad StatusCode |
| SECURITY | 安全策略、证书、签名和加密状态 |
| RECONNECT | 会话恢复、重连和订阅恢复 |
| CAPTURE | 消息块捕获、解码、丢失和文件校验 |

日志级别统一 TRACE=5、DEBUG=10、INFO=20、WARN=30、ERROR=40、FATAL=50。高频采样不逐点生成 INFO 日志。

### 8.3 OPC UA 专属错误码

| 错误码 | 含义 |
|---|---|
| OPCUA_ENDPOINT_UNAVAILABLE | Endpoint 不可用 |
| OPCUA_TCP_CONNECT_FAILED | TCP 连接失败 |
| OPCUA_CHANNEL_OPEN_FAILED | SecureChannel 打开失败 |
| OPCUA_SESSION_CREATE_FAILED | Session 创建失败 |
| OPCUA_SESSION_ACTIVATE_FAILED | Session 激活失败 |
| OPCUA_BAD_NODE_ID | NodeId 无效或节点不存在 |
| OPCUA_SUBSCRIPTION_FAILED | 订阅创建或恢复失败 |
| OPCUA_PUBLISH_TIMEOUT | Publish 超时 |
| OPCUA_BAD_STATUS | 收到 Bad StatusCode |
| OPCUA_SERVICE_FAULT | 收到 ServiceFault |
| OPCUA_CERTIFICATE_INVALID | 证书无效或不受信任 |
| OPCUA_DECODE_FAILED | 消息块或服务解析失败 |

每条 Bad 状态至少保存完整 32 位 StatusCode、Endpoint、Session、服务名、NodeID（适用时）和关联消息 UID。错误码分类不能替代 OPC UA 原始 StatusCode。

### 8.4 原始 OPC UA TCP Chunk

应用层原始 Chunk 必须在 TCP 消息边界识别后、协议字段解码前捕获，完整保留：

- HEL：Hello
- ACK：Acknowledge
- ERR：Error
- OPN：OpenSecureChannel
- MSG：Message
- CLO：CloseSecureChannel

每个 Chunk 保存：

- Chunk UID、Session UID、Endpoint UID、Connection UID。
- 捕获时间（UTC 纳秒）、方向 TX/RX。
- Message Type、Chunk Type。
- SecureChannelId、TokenId、SequenceNumber、RequestId。
- 原始字节长度、文件偏移、记录序号。
- CRC32C、SHA-256、解析状态和安全状态。

安全消息必须保存实际捕获到的完整密文和可见头部。不得为了展示而删除头部、改写密文或声称从密文还原了明文。

### 8.5 OPC UA 多 Chunk 重组

OPC UA 一个逻辑消息可能由多个 TCP Message Chunk 组成。每个 Chunk 作为独立原始记录保存；重组结果是派生数据，不能覆盖原始 Chunk。

Chunk Type 至少区分：

- C：Continue
- F：Final
- A：Abort

重组键和关联至少包含：

- Connection UID。
- Direction。
- SecureChannelId。
- TokenId。
- SequenceNumber。
- RequestId。
- Message Type 和 Chunk 顺序。

重组状态：

| 状态 | 含义 |
|---|---|
| COLLECTING | 正在接收 Chunk |
| COMPLETE | 已收到完整 Final Chunk 并完成边界校验 |
| ABORTED | 收到 Abort Chunk 或协议明确终止 |
| GAP / LEGACY_UNKNOWN | 缺失、乱序无法恢复、连接中断或旧记录无法确定 |

缺 Chunk、重复 Chunk、Abort、连接中断和捕获起点不完整都必须记录原因。不能拼接出“看似完整”的消息后隐藏缺口。

### 8.6 OPC UA 专属表

依据 SQLite v1.6.0-r2.1，OPC UA 后续应独立建立：

| 表 | 用途 | 当前状态 |
|---|---|---|
| opcua_capture_files | .uacap 原始段文件清单 | 待实施 |
| opcua_write_batches | 文件追加批次和 SQLite 索引对账 | 待实施 |
| opcua_raw_chunks | 每个原始 TCP Message Chunk | 待实施 |
| opcua_reassembled_messages | 多 Chunk 逻辑消息 | 待实施 |
| opcua_decoded_messages | 按 parser_version 保存解析结果 | 待实施 |
| opcua_logs | OPC UA 专属日志 | 待实施 |
| opcua_errors | OPC UA 专属错误码与状态 | 待实施 |
| opcua_pcap_files | 标准 PCAPNG 文件清单 | 待实施 |
| opcua_tcp_connections | TCP 连接四元组和生命周期 | 待实施 |
| opcua_tcp_packets | PCAPNG 原始网络包索引 | 待实施 |
| capture_runs | 捕获任务配置和状态 | 待实施 |
| capture_windows | 故障前后冻结窗口 | 待实施 |
| capture_gaps | 队列拒收、OS 丢包、截断和磁盘不足 | 待实施 |
| evidence_integrity_issues | 文件/索引完整性问题 | 待实施 |

opcua_raw_chunks 与 opcua_reassembled_messages 分开；opcua_decoded_messages 必须包含 parser_version。重新解析只新增派生记录，不能修改原始 Chunk。

### 8.7 .uacap 原始段文件

OPC UA 专属原始段文件：

- 扩展名：.uacap
- 产品 magic：UACAP\0\0\0
- 产品 ID：2
- 产品文件头：72 字节。
- EVR1 记录头：88 字节。
- 原始 Chunk payload：按捕获顺序完整保存，不做 HEX 转换、JSON 重编码、脱敏或协议改写。
- 记录尾部：8 字节长度 + 4 字节 ENDR。
- record_len = raw_len + 100。
- file_offset = record_offset + 88。
- payload 保存 SHA-256；段文件批次保存 CRC32C 和 batch SHA-256。

EVR1 是存储层封装，不是 OPC UA 协议报文的一部分。uacap 的原始 payload 必须逐字节等于捕获到的 OPC UA TCP Chunk。

### 8.8 原始文件与 SQLite 一致性

原始文件与 SQLite 不存在跨资源原子事务，唯一允许的顺序：

1. 协议捕获边界生成稳定 capture_uid，进入有界队列，状态为 QUEUED。
2. 独立段文件写入器追加 .uacap EVR1 记录。
3. 批次写完调用文件 Sync，状态为 FILE_SYNCED。
4. SQLite 同一事务写入 opcua_write_batches 和 opcua_raw_chunks 索引。
5. COMMIT 成功后状态为 INDEXED。
6. 文件、索引、长度和校验交叉核验后状态为 VERIFIED。

强制规则：

- 原始段文件先追加并 Sync，SQLite 后建立索引。
- Enqueue 成功只表示 QUEUED，不能显示为已持久化。
- 只有文件 Sync 和 SQLite 索引事务提交成功，才显示 INDEXED。
- 只有文件、索引、长度和 SHA-256 交叉验证成功，才显示 VERIFIED。
- 文件 Sync 成功但 SQLite 索引失败或 COMMIT 结果不确定时，冻结该段，不能继续追加越过未索引批次的数据。
- 启动时扫描 .uacap 文件头、EVR1、payload CRC、尾标记和 SHA-256，按 batch_uid / capture_uid 对账。
- 不完整尾部必须保留并隔离，登记 Capture Gap / Integrity Issue，不得静默截断。
- 相同 UID、相同 hash 可幂等识别；相同 UID、不同 hash 必须隔离。
- 原始数据不可因解析失败、脱敏、导出或重新解析而改变。

---

## 9. TCP 抓包、故障窗口和诊断

### 9.1 PCAPNG 网络层抓包

OPC UA TCP 网络层抓包与 .uacap 应用层 Chunk 是两种证据：

- PCAPNG：实际 OS 捕获的 TCP 包、Seq/Ack、Flags、重传和网络时间线。
- .uacap：应用层 OPC UA TCP Message Chunk 和可见协议头部。
- opcua_tcp_packets 通过 Connection UID、时间和请求关联 UID 与 Chunk 关联。
- PCAPNG 原文件保持标准 block 格式，不套用 EVR1。

只有操作系统抓包实际捕获的包才能写入 TCP 原始包表。仅有 socket timeout、connection refused 或 SDK 错误时，写入 TCP/连接日志，不得伪称抓到了 SYN、RST 或重传。

TCP 四元组重用或重新连接必须生成新的 Connection UID。TCP 分段、乱序、重传和合并由流重组层处理；重组结果必须保留原始 packet UID 关联。缺字节或捕获起点不完整时标记 stream_gap。

### 9.2 捕获模式

| 模式 | 行为 |
|---|---|
| OFF | 不保存原始报文，仅保留必要状态日志 |
| METADATA | 只保存通信元数据，不保存原始字节 |
| RING | 有界磁盘段环形缓冲 |
| ERROR_AUTO | 异常触发后冻结故障前后窗口 |
| MANUAL_FULL | 用户手动全量抓包，设置时长和容量上限 |

默认故障窗口建议为异常前 30 秒、异常后 10 秒。触发条件包括：

- TCP 连接失败、RST、超时。
- SecureChannel 打开/续期失败。
- Session 创建/激活失败。
- ServiceFault。
- Bad StatusCode。
- Chunk 缺失、Abort、重组失败。
- Publish 超时/通知队列溢出（未来订阅功能）。
- 捕获队列溢出、文件写入失败和完整性校验失败。

RING/ERROR_AUTO 必须使用有界磁盘段环形缓冲，不能只依赖内存。冻结窗口引用的文件段在窗口/诊断包释放前不可覆盖。

### 9.3 Capture Gap

必须区分：

- QUEUE_FULL。
- BYTE_LIMIT。
- RING_OVERWRITE。
- OS_CAPTURE_DROP。
- DISK_FULL。
- FILE_IO_ERROR。
- PROCESS_CRASH。
- PACKET_TRUNCATED。
- UNKNOWN。

捕获不完整时显示 PARTIAL / INCOMPLETE，明确丢弃数量、字节数和原因，不能显示“完整抓包”。协议采集优先，捕获线程只复制必要字节并投递有界队列，不等待 SQLite、压缩和 GUI。

### 9.4 GUI 报文诊断视图

后续在现有“通讯与日志”弹窗增加：

1. **操作时间线**：Endpoint、TCP、SecureChannel、Session、Service。
2. **请求/响应关联**：Connection UID、Request ID、RequestHandle、StatusCode 和 RTT。
3. **Chunk 列表**：HEL/ACK/ERR/OPN/MSG/CLO、方向、Chunk Type、SequenceNumber、RequestId。
4. **消息重组**：Chunk 顺序、重组状态、缺口和 Abort 原因。
5. **安全信息**：SecurityPolicy、MessageSecurityMode、SecureChannelId、TokenId、证书指纹；加密 payload 标注密文。
6. **原始字节**：HEX/ASCII 按需加载，支持复制和导出原始二进制。
7. **解析结果**：Service、RequestHandle、NodeId、StatusCode 和 parser_version。
8. **网络包**：PCAPNG 包索引、TCP Seq/Ack、Flags、重传、Zero Window 和截断状态。
9. **完整性**：QUEUED、FILE_SYNCED、INDEXED、VERIFIED、GAP、QUARANTINED。

列表使用游标分页，不加载大 BLOB；打开详情时再按文件偏移读取原始 Chunk 或 PCAPNG block。

---

## 10. AI 诊断、诊断包和隐私

### 10.1 当前 AI 辅助诊断

当前桌面 AI 诊断沿用 DeepSeek 客户端：

- API Key 可在当前会话输入，也可通过 DEEPSEEK_API_KEY 环境变量提供。
- 先冻结并预览证据。
- 用户再次点击“分析（发送预览内容）”后才发送。
- 诊断输入包括当前连接状态、部分读取结果、写入结果和最近服务级事件。
- AI 输出摘要、事实观察、假设和下一步人工检查。
- AI 不执行设备读写，不自动调用方法。

当前 UI 预览可能包含 Endpoint、NodeID 和点位值；发送前用户必须核对预览内容。不得将 UI DeepSeek 发送流程与本地脱敏 .ai.json 诊断包混为一谈。

### 10.2 本地 .ai.json

当前 UnifiedRecorder 已实现本地诊断包基础能力：

- 以只读参数化查询收集事件统计。
- 默认不包含 Endpoint/设备目标地址。
- 不读取或导出原始 payload BLOB。
- 按时间范围统计全部异常。
- 最多 20 个异常分组。
- 最多 10 条故障样本。
- UTF-8 JSON 默认不超过 100,000 字节。
- 超限时保留截断标记和原因。

### 10.3 后续诊断证据

完成 OPC UA 专属原始证据表后，诊断包应增加：

- Endpoint / Session / Connection UID。
- SecureChannel 和 Token 元数据。
- Service / RequestHandle / RequestId。
- StatusCode 和 NodeKey。
- Chunk UID、Message UID 和 parser_version。
- Capture Window、Capture Gap 和 Integrity Issue。
- PCAPNG 文件 UID 和证据引用。
- 原始报文是否包含在包内的明确标记。

默认不包含设备地址和原始载荷；用户逐项选择后才允许加入。原始密文也可能包含敏感业务数据，必须提示。

---

## 11. 安全、权限和数据保护

1. 默认只读；所有写入都必须显式授权。
2. 写入确认绑定当前 Endpoint、NodeID、类型、值和连接代次。
3. 连接变化后旧确认立即失效。
4. 服务端返回 UNKNOWN 时不自动重发。
5. 密码、Token、API Key、私钥不写入普通日志、连接配置导出和诊断包。
6. 证书只保存必要的公钥证书和指纹；私钥按安全存储要求处理。
7. 原始 Chunk 和 PCAPNG 可能含敏感业务数据，导出需要明确选择。
8. 脱敏副本必须是独立派生文件，不得修改原始证据。
9. Web 默认只监听 loopback；远程访问必须先完成认证、TLS、权限、审计和部署安全评审。
10. AI 只解释证据，不执行设备操作，不把 AI 建议自动转成写入。
11. 新旧数据库分离，旧数据保留，迁移和清理必须有可回滚证据。
12. 诊断结论必须说明事实、假设、证据 UID 和不确定性。

---

## 12. 研发路线

以下以工程阶段管理，不提前指定未经评审的应用发布版本号。产品版本号与本设计文档版本号独立。

### P0：完成 SQLite v1.6.0 Volume 可靠性

1. 活跃 Volume manifest 和启动恢复。
2. 切卷状态机及跨卷 Session UID 对账。
3. 显式 WAL checkpoint；busy/error 时保留数据库、WAL 和 SHM。
4. 完整 Volume staging、gzip、SHA-256、原子发布和恢复。
5. 归档保留 10 份、解压缓存 3 份，按活动读者和证据引用保护。
6. Windows / Linux 进程中断、磁盘满、锁冲突、检查点受阻和归档损坏故障注入。
7. 旧数据库只读兼容和显式迁移/回滚设计。
8. 真实 OPC UA 服务事件样本 10,000 events/s 突发测试。

### P1：统一 CLI / Desktop / Web 记录器

1. CLI -record 从旧 Recorder 切换到 UnifiedRecorder，使用与桌面/Web 相同的 v1.6 events / event_payloads 数据模型。
2. 统一会话 UID、RequestID、连接事件、运行日志、请求/响应元数据和错误状态。
3. 旧 packets.sqlite3 保持只读兼容；不自动迁移、不覆盖、不删除历史库。
4. 增加 CLI 记录目录、会话起止、异常退出、写入失败和关闭排空测试。
5. Windows / Linux 验收 CLI 与桌面/Web 新建卷 schema 一致，批量事件和原始载荷可追溯。

### P1：OPC UA 专属原始 Chunk 证据

1. 在 OPC UA TCP/UACP 消息边界捕获 TX/RX 原始 Chunk。
2. 新建 .uacap 文件头和 EVR1 段文件写入器。
3. 新建 opcua_capture_files、opcua_write_batches、opcua_raw_chunks。
4. 实现文件 Sync → SQLite 索引 → 批次对账。
5. 实现 HEL/ACK/ERR/OPN/MSG/CLO 头部元数据解析。
6. 实现 C/F/A Chunk 识别和多 Chunk 消息重组。
7. 实现 opcua_reassembled_messages、opcua_decoded_messages。
8. 加入 SecureChannelId、TokenId、SequenceNumber、RequestId 和方向关联。
9. 加入原始字节往返、CRC32C、SHA-256、强制退出恢复和解析器升级测试。

### P1：TCP PCAPNG 和故障自动捕获

1. 建立 opcua_pcap_files、opcua_tcp_connections、opcua_tcp_packets。
2. OS 实际抓包与 socket telemetry 分开记录。
3. PCAPNG block 索引、截断和丢包统计。
4. TCP 流重组保留 packet_uid 关联。
5. RING / ERROR_AUTO / MANUAL_FULL 捕获模式。
6. 默认 30s 前、10s 后故障窗口。
7. Capture Gap 和冻结窗口引用保护。
8. Wireshark 打开、PCAPNG 与 .uacap 时间线关联验收。

### P1：专属日志和 GUI 诊断

1. 增加 opcua_logs、opcua_errors。
2. 建立统一 OPC UA 错误码字典和版本。
3. 现有“通讯与日志”增加 Service、Chunk、重组和 TCP 视图。
4. 原始报文和解析结果并排显示。
5. 加入完整性状态和 Capture Gap 页面。
6. 诊断包增加证据 UID、窗口和文件校验清单。
7. 保持主工作区布局和 30 MB EXE 上限。

### P2：按需评审的协议扩展

以下能力不在当前精简版本中预先开发：

- 原生 Subscription / MonitoredItem / Publish。
- OPC UA HistoryRead 和历史事件。
- 方法调用。
- 复杂结构和嵌套数组编辑。
- 信息模型图、NodeSet。
- 可配置 OPC UA Server。
- OPC UA Pub/Sub。
- OPC Classic DA。
- RFID / AutoID 和数据转发。

每项能力需要独立设计、依赖评估、互操作测试和发布说明；不在主界面预留无功能入口。

---

## 13. 测试与验收标准

### 13.1 OPC UA 协议测试

| 测试范围 | 验收要求 |
|---|---|
| Endpoint | URL 校验、端点发现、无匹配 Endpoint 时明确失败 |
| 安全 | None / Sign / SignAndEncrypt 与策略匹配；不自动降级 |
| 认证 | Anonymous / Username；错误认证不泄露密码 |
| 证书 | 正确证书通过；不匹配证书失败；不自动信任新证书 |
| NodeID | i/s/g/b、Namespace、中文、空格、逗号、全角输入法字符 |
| Browse | 多父节点、ContinuationPoint、重复引用、循环和取消 |
| Read | 单点、批量、Auto、DataType、UserAccessLevel、三种时间戳 |
| StatusCode | Good、Uncertain、Bad、BadNodeIdUnknown、ServiceFault |
| 类型 | 64 位整数、浮点、DateTime、String、ByteString 和数组 |
| 写入 | 默认只读、授权、代次变化、服务端拒绝、UNKNOWN 和读回 |
| 重连 | 断线、心跳超时、退避、NamespaceArray 变化和旧确认失效 |

### 13.2 数据库测试

| 编号 | 场景 | 通过条件 |
|---|---|---|
| DB-01 | 旧数据库打开 | 旧文件 schema/hash 不被自动改写 |
| DB-02 | 新库初始化 | schema_migrations、STRICT、FTS5、视图和外键正确 |
| DB-03 | 队列满 | 拒收数可见，采集调用不等待数据库写入 |
| DB-04 | 永久写入失败 | 已接收批次保留，停止继续接收，关闭报告未提交数 |
| DB-05 | COMMIT 结果不确定 | 不自动重放；按稳定批次 UID 对账 |
| DB-06 | 跨进程读写 | 活动卷共享租约有效，清理必须取得独占租约 |
| DB-07 | 切卷中断 | 恢复后只有一个活跃卷，Session UID 连续 |
| DB-08 | WAL checkpoint busy | 保留主库、WAL、SHM，不能误删 |
| DB-09 | gzip 归档 | manifest、数据库、原始段、PCAPNG、SHA-256 一致 |
| DB-10 | 归档恢复 | SQLite integrity_check、foreign_key_check 和文件校验全部通过 |
| DB-11 | 10,000 events/s | 报告吞吐、持续时间、p95/p99、拒收、WAL 和磁盘占用 |

### 13.3 原始 Chunk 和 PCAPNG 测试

- HEL / ACK / ERR / OPN / MSG / CLO 原始字节逐字节一致。
- C / F / A Chunk 组合重组正确。
- 缺 Chunk、重复 Chunk、乱序、Abort 和连接中断均产生正确状态。
- 不同 Connection UID / SecureChannelId 的相同 RequestId 不得错误合并。
- 加密消息保留密文，不伪造明文。
- .uacap 可独立扫描，SQLite 索引可重建。
- SQLite 已有索引但文件损坏时隔离，不静默删除。
- PCAPNG 可由 Wireshark 打开。
- TCP 分段、重传、乱序和流缺口正确标记。
- socket timeout 不得伪装为已抓到 SYN / RST。
- 故障前 30 秒、后 10 秒窗口准确，冻结窗口不会被覆盖。
- 队列满、OS 丢包、磁盘满和文件损坏均可见 Capture Gap。

### 13.4 现场互操作测试

至少选择不同厂商/实现的 OPC UA Server，登记：

| 字段 | 内容 |
|---|---|
| Server | 厂商、产品、版本 |
| Endpoint | 实际 URL |
| SecurityPolicy | 服务器提供的策略 |
| SecurityMode | None / Sign / SignAndEncrypt |
| Authentication | Anonymous / Username |
| Certificate | 应用 URI、有效期、指纹和信任结果 |
| NamespaceArray | Namespace URI 与 Index |
| Browse | 节点类别、分页和引用 |
| Read | 数据类型、StatusCode、Source/Server 时间戳 |
| Write | 仅测试变量、权限、服务端结果和独立读回 |
| Failure | 断线、超时、证书不匹配、Bad StatusCode |
| Evidence | 日志、原始 Chunk、PCAPNG、诊断包 |
| Result | PASS / FAIL / PARTIAL / NOT_TESTED |

模拟器通过不能替代真实服务器互操作。未测试的策略、厂商和固件保持 NOT_TESTED。

### 13.5 GUI、Web 和发行验收

- Windows / Linux go vet 和全量 Go 测试通过。
- Linux Race 检测通过。
- CGO_ENABLED=0 纯 Go SQLite 测试通过。
- Windows / Linux CLI、模拟器和 Web 构建、启动检查通过。
- Web 默认仅监听 loopback；跨来源请求和非法 JSON 被拒绝。
- 主题切换、点位筛选、排序、导出和写入回归通过。
- 连接变化后旧写入确认失效。
- Windows 主程序最终大小 ≤ 30,000,000 字节。
- 发布包内容、版本号、commit 和 SHA-256 一致。
- 不跳过测试、不提前创建正式 tag、不以本地构建成功替代 Release 验收。

---

## 14. 规范和配套文档

本方案与以下文档配套，数据库字段、文件封装、日志分类和故障恢复以对应规范为准：

1. [SQLite 统一数据库设计报告 v1.6.0-r2.1](../database/SQLite统一数据库设计报告-v1.6.0-r2.1.md)
2. [工业调试软件日志与原始报文设计报告 v1.0.2](../logging/工业调试软件日志与原始报文设计报告-v1.0.2.md)
3. [OPC UA AI Studio v1.1.2 Release](https://github.com/xiaolengWangWang/opcua-ai-studio/releases/tag/v1.1.2)
4. [OPC UA AI Studio README](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/README.md)
5. [OPC UA AI Studio 开发说明](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/docs/development.md)
6. [SQLite v1.6.0 实施审核](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/docs/validation/sqlite-v1.6-implementation-audit.md)
7. [SQLite v1.6.0 实施计划](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/docs/superpowers/plans/2026-12-05-opcua-sqlite-v1.6.0-implementation-plan.md)
8. [OPC UA 精简设计与 30 MB 约束](https://github.com/xiaolengWangWang/opcua-ai-studio/blob/main/docs/superpowers/specs/2026-10-14-opcua-client-lean-design.md)

### 口径说明

- 产品版本以 cmd/opcua-ai/main.go、当前 main 和 GitHub Release 为准。
- v1.1.2 是正式发行版；SQLite v1.6.0 的核心事件模型和可靠性修复已进入当前 main。
- 完整 Volume manifest、WAL checkpoint 受阻恢复、gzip 封存和真实现场吞吐仍是待完成项；PR #3 只增加归档索引/文件注册表基础和 SQLite-only 归档的 fail-closed 保护，未完成完整 Volume bundle。
- 桌面和 Linux Web 新记录使用 SQLite v1.6 UnifiedRecorder；CLI 的 -record 仍写入旧 Recorder / packets.sqlite3，统一记录器适配尚未完成。
- 当前通讯记录是服务级事件，不是完整 OPC UA 原始 Chunk 或 PCAPNG。
- .uacap、EVR1、opcua_* 专属原始报文表和故障自动抓包是设计目标，不得写成当前已实现。
- 旧完整功能清单仅作为研究参考，当前精简范围仍受主程序 30 MB 和“只做常用功能”约束。
- 设计文档版本与应用 Release 版本独立管理。

---

## 15. 修订记录

| 版本 | 日期 | 修订内容 |
|---|---|---|
| v1.0.2 | 2026-12-06 | 对照 SQLite v1.6.0-r2.1 补充文件/归档一致性要求；明确 main 与 PR #3 开发分支差距，并记录 SQLite-only 归档 fail-closed 保护和禁止提前合并口径 |
| v1.0.1 | 2026-12-06 | 补充 CLI -record 仍使用旧 Recorder / packets.sqlite3 的实现差距，并增加 Desktop / Web / CLI 统一记录器的实施与验收要求 |
| v1.0.0 | 2026-12-06 | 首次建立 OPC UA AI Studio 完整产品与技术设计方案；核对 v1.1.2 正式 Release、main、现有功能、GUI、SQLite v1.6.0 实现差距和 OPC UA 专属 .uacap / 多 Chunk / PCAPNG / 故障捕获规范 |
