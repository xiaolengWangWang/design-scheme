# 工业调试工具系列 SQLite 统一数据库设计报告

**v1.6.0-r2.1 · 技术评审修订稿（P0-01 一致性补强与文件模型校正）· 2026-12-06**

合并 v1.4 的实现接口、外部工具和迁移清单，以及 v1.5 的数据一致性、故障处理和验收口径。r2 已关闭设计层面的 P0-01（原始文件与 SQLite 一致性）和 P0-02（完整分卷归档）。r2.1 在此基础上进一步明确原始捕获边界、UID/时间/偏移编码、索引失败后的段文件冻结规则，并将 PCAPNG 文件清单与 EVR1 协议段文件清单分离。所有实现与性能仍须在四个仓库及目标平台实测验收。本文为设计稿，未代表四个仓库已实施或通过验收。

适用于 `modbus-ai-studio`、`s7-ai-studio`、`opcua-ai-studio` 和 `serial-tool`（CommBox）的桌面应用与 Web 服务端。

## 修订记录

- **v1.6.0-r2**：关闭设计层 P0-01/P0-02；增加 EVR1 自描述段文件、批次对账、完整 Volume 归档/恢复、TCP 抓包索引、OPC UA 多 Chunk 重组、捕获窗口和 Capture Gap 模型；补齐四软件索引与迁移验收。
- **v1.6.0-r2.1**：补强 P0-01 的捕获边界、UUID/时间/偏移编码、索引失败冻结段文件规则；协议原始文件与 PCAPNG 文件清单分离；增加文件水位约束和 SHA-256 字段长度约束。

## 一、设计决策与适用边界

四个项目拟统一采用纯 Go 驱动 `modernc.org/sqlite v1.60.1`（驱动名 `sqlite`），使用本机文件系统上的 WAL 数据库、单写连接和有界读池。驱动统一的主要收益是简化跨平台构建。目标平台逐项编译并运行记录器测试；Web 模式指服务器持有本地数据库。参见[驱动版本文档](https://pkg.go.dev/modernc.org/sqlite@v1.60.1)和 [SQLite WAL 文档](https://sqlite.org/wal.html)。

采集优先。队满允许拒收，新入队记录由进程内缓冲暂存，事务提交后才计为已写入。进程崩溃可能损失尚在内存的记录。`synchronous=NORMAL` 在 WAL 模式下还可能在掉电时损失最近提交的事务；有掉电耐久要求的部署采用 FULL 并单独压测。参见[同步级别说明](https://sqlite.org/pragma.html#pragma_synchronous)。

| 项目 | 初始设计值 | 验证口径 |
| --- | --- | --- |
| 突发输入 | 10,000 条/秒 | 记录突发时长、帧长分布、实际提交速率、拒收量及提交延迟 |
| 滚动阈值 | 50 MB（50,000,000 字节） | 按批提交后检查逻辑页数 × 页大小，允许跨过阈值；另监测主库、WAL 和临时文件的实际占用 |
| 压缩与打开时间 | 默认 gzip，可选 zstd | 用各协议真实样本分别报告压缩比、冷解压和热缓存打开耗时 |
| AI 诊断包 | 默认最多 100,000 字节 | 按最终 UTF-8 序列化字节计数；截断时保留统计和截断标记 |

### 版本差异与统一口径

| 事项 | v1.6 采用的规则 |
| --- | --- |
| 吞吐、锁等待和打开速度 | 保留每秒 10,000 条的突发测试目标；旧稿中的驱动速度倍数、压缩后 5–10 MB、毫秒级打开和“零锁冲突”均不作保证。 |
| 队列、提交和关闭 | 队满只拒收新记录并可见计数；已接收不等于已提交，不忽略写入或关闭错误。 |
| 切库与封存 | 先准备并验证新卷，再切换；旧卷检查点受阻时保留原库和 WAL，不先关旧库再尝试新建。 |
| 保留上限 | 归档默认 10 份，解压缓存默认 3 份；测试时可将归档上限设为 3，二者不是同一个配置。 |
| AI 和数据保护 | 保留 `.ai.json` 与只读追查能力；默认不发送设备地址或原始载荷，用受限查询接口替代任意 SQL。 |
| RTT | UTC 事件时间继续用毫秒；时长独立用微秒整数 `rtt_us`，保留现场亚毫秒读数。 |

## 二、连接池与在线查询

| 配置 | 写池 | 桌面读池 | Web 服务端读池 |
| --- | --- | --- | --- |
| 最大连接数 | 1 | min(4, CPU 数) | min(8, CPU 数) |
| 最大空闲数 | 1 | min(2, 最大连接数) | min(4, 最大连接数) |
| 空闲回收 | 关闭 | 5 分钟 | 3 分钟 |

三个池均不设连接寿命上限。先用文件 URI 编码绝对路径，再由驱动 DSN 为每条连接设置 `busy_timeout=5000` 等连接级选项。写池开启外键，初始化时验证实际 journal_mode 为 wal 并完成迁移；随后以 `mode=ro` 和 `query_only=ON` 打开读池。两个池均须用有超时的 PingContext 验证后再对外服务。Windows 初始配置显式关闭 mmap，Linux 服务端的 64 MiB mmap 作为压测选项。

**连接初始化与边界。** 在打开任何连接前启用 `sqlite.StrictPragmas(true)`，DSN 的连接级选项仅由代码中的固定选项和校验后的配置生成。建议初始写/读缓存分别为 `cache_size(-16000)` / `cache_size(-8000)`，`temp_store=MEMORY` 为可测默认值，Web 压测需计入多连接累计内存。配置生效和连接验证失败时关闭已打开的池并停止启动。参见[固定驱动版本的 StrictPragmas API](https://pkg.go.dev/modernc.org/sqlite@v1.60.1#StrictPragmas)。

读回调持有当前分卷的读锁直至消费并关闭 Rows，检查迭代错误，默认限时 3 秒。所有写事务也必须持有对应分卷的使用权直至提交或回滚。记录池等待次数和等待时长的区间增量、长读事务、WAL 大小及检查点结果。单写池可以串行化本进程写入，外部进程和长读事务仍可能引起锁等待。

DBeaver、Navicat、DB Browser for SQLite、DataGrip 等外部工具按目标版本测试，以只读方式连接；活跃库遇到权限或 WAL 文件组访问问题时，优先打开经过校验的快照或已封存的只读副本，不直接复制活跃库主文件。在线导出使用独立维护连接在同一分卷使用期内执行参数化的 `VACUUM INTO ?`，写入新建的临时目标；校验成功后发布，失败则清理临时文件。导出期间监测 WAL 增长与入队拒收量。参见[一致性快照说明](https://sqlite.org/lang_vacuum.html#vacuuminto)。

## 三、批量写入与关闭

1. 默认队列容量 4,096 条，累计 100 条或距上次刷新 150 毫秒时提交。事件、原始载荷和触发器维护的计数共用一个事务。Enqueue 返回已接收、队满或已关闭，让调用方能够区分拒收原因。对原始证据，已接收仅表示 QUEUED；文件 Sync 成功后为 FILE_SYNCED；SQLite 批次和索引事务提交后才为 INDEXED；完成交叉校验后为 VERIFIED。
2. 仅在确认提交后释放批次。已确认回滚的瞬时错误可有限退避重试；重试用尽或遇到磁盘满时保留失败批次、停止接受新数据并上报原因和条数。提交结果不确定时停止自动重放，按稳定采集标识核对后恢复，避免重复写入。
3. 关闭时先在同一同步机制内停止接收，再排空已接收记录、提交末批、等待写协程退出，最后关闭连接。超时或写入失败时向调用方返回错误及未提交条数。正常关闭后应满足“已接收 = 已提交”，故障退出时分别展示已提交、确认未提交和结果待核对数量。

建议记录 `accepted`、`rejected_full`、`rejected_closed`、`committed`、`uncommitted`、`outcome_unknown` 及队列水位和提交延迟。若选用稳定采集标识做自动对账，必须在试点中确认持久化标识、重启后定位方式和唯一性规则；在该能力验收前，将提交结果不确定的批次留待人工核对，不自动重放。

## 四、数据模型、检索与视图

`session_uid` 标识跨卷业务会话，整数 `session_id` 和 `event_id` 只在卷内有效。持久化游标和按需加载载荷须携带分卷 ID。时间存 UTC Unix 毫秒；界面可按本地时区显示。RTT 用 `rtt_us INTEGER`（微秒）；未测量存 NULL，实测 0 µs 参与统计。界面可按量级显示 µs 或 ms。迁移旧库：已确认是整数毫秒的旧 RTT 乘以 1,000；原 NULL 保持 NULL，不虚构旧库已丢掉的亚毫秒精度。原始字节单独存放，列表只查热表，详情页才读取 BLOB。

下列 DDL 针对新库。记录器对 events 采用追加写入，计数表示本卷事件条数（含 SYS），异常表示 status 不等于 SUCCESS。历史修复如需逐条删除或修改事件，须在同一事务重算受影响会话的计数。跨卷汇总按 session_uid 合并，平均 RTT 按有效 RX 样本数加权。

```sql
CREATE TABLE IF NOT EXISTS schema_migrations (
    version    INTEGER PRIMARY KEY,
    applied_at INTEGER NOT NULL
) STRICT;

CREATE TABLE IF NOT EXISTS sessions (
    id           INTEGER PRIMARY KEY,
    session_uid  TEXT    NOT NULL UNIQUE,
    protocol     TEXT    NOT NULL CHECK (protocol IN ('modbus','s7','opcua','serial','tcp','udp','http')),
    target       TEXT    NOT NULL,
    config_json  TEXT    NOT NULL DEFAULT '{}',
    started_at   INTEGER NOT NULL,
    ended_at     INTEGER,
    total_events INTEGER NOT NULL DEFAULT 0,
    error_events INTEGER NOT NULL DEFAULT 0
) STRICT;

CREATE TABLE IF NOT EXISTS events (
    id          INTEGER PRIMARY KEY,
    session_id  INTEGER NOT NULL REFERENCES sessions(id) ON DELETE CASCADE,
    request_id  TEXT    NOT NULL DEFAULT '',
    direction   TEXT    NOT NULL CHECK (direction IN ('TX','RX','SYS')),
    status      TEXT    NOT NULL DEFAULT 'SUCCESS',
    created_at  INTEGER NOT NULL,
    rtt_us      INTEGER CHECK (rtt_us >= 0),
    payload_len INTEGER NOT NULL DEFAULT 0,
    summary     TEXT    NOT NULL DEFAULT '',
    meta_json   TEXT    NOT NULL DEFAULT '{}'
) STRICT;

CREATE TABLE IF NOT EXISTS event_payloads (
    event_id  INTEGER PRIMARY KEY REFERENCES events(id) ON DELETE CASCADE,
    raw_bytes BLOB    NOT NULL
) STRICT;
```

### 索引

```sql
CREATE INDEX IF NOT EXISTS idx_sessions_proto_start ON sessions(protocol, started_at DESC);
CREATE INDEX IF NOT EXISTS idx_events_sess_id       ON events(session_id, id DESC);
CREATE INDEX IF NOT EXISTS idx_events_created_id    ON events(created_at, id);
CREATE INDEX IF NOT EXISTS idx_events_sess_req      ON events(session_id, request_id) WHERE request_id != '';
CREATE INDEX IF NOT EXISTS idx_events_sess_err      ON events(session_id, id DESC) WHERE status != 'SUCCESS';
CREATE INDEX IF NOT EXISTS idx_events_sess_dir      ON events(session_id, direction, id DESC);
```

### 全文检索与分卷计数

```sql
CREATE VIRTUAL TABLE IF NOT EXISTS events_fts USING fts5(
    summary,
    content='events',
    content_rowid='id',
    tokenize='unicode61'
);

CREATE TRIGGER IF NOT EXISTS trg_events_fts_ai AFTER INSERT ON events BEGIN
    INSERT INTO events_fts(rowid, summary) VALUES (new.id, new.summary);
END;

CREATE TRIGGER IF NOT EXISTS trg_events_fts_ad AFTER DELETE ON events BEGIN
    INSERT INTO events_fts(events_fts, rowid, summary) VALUES ('delete', old.id, old.summary);
END;

CREATE TRIGGER IF NOT EXISTS trg_events_fts_au AFTER UPDATE OF summary ON events BEGIN
    INSERT INTO events_fts(events_fts, rowid, summary) VALUES ('delete', old.id, old.summary);
    INSERT INTO events_fts(rowid, summary) VALUES (new.id, new.summary);
END;

CREATE TRIGGER IF NOT EXISTS trg_events_session_cnt AFTER INSERT ON events BEGIN
    UPDATE sessions
    SET total_events = total_events + 1,
        error_events = error_events + CASE WHEN new.status != 'SUCCESS' THEN 1 ELSE 0 END
    WHERE id = new.session_id;
END;
```

### 数据访问契约

| 接口 | 统一行为 |
| --- | --- |
| `InsertEventsBatch(ctx, batch)` | 一批使用同一事务，提交前不确认写入；每卷按 `session_uid` 解析卷内 ID。 |
| `QueryEventsCursor(ctx, filter)` | 游标包含卷 ID 和事件 ID；支持会话、方向、异常及时间筛选，热表查询不读 BLOB。 |
| `GetEventPayload(ctx, volumeID, eventID)` | 只有详情或经授权的导出读取冷表；按卷定位，不把相同整数 ID 跨卷混用。 |
| `SearchEventsFTS(ctx, filter)` | 将查询作为绑定值传入并限制结果与执行时间；导入旧卷后先执行 FTS rebuild。 |
| `OpenUnifiedDB` / `WithRead` | 初始化、迁移、读写池验证顺序固定；在回调内消费游标、关闭 Rows，引用不得逃出回调。 |
| `ExportSnapshot` / `OpenArchiveReadOnly` | 导出和归档打开统一经快照/解压校验，临时路径与活跃数据库隔离。 |

### 管理工具视图

```sql
CREATE VIEW IF NOT EXISTS v_events_readable AS
SELECT
    e.id, s.session_uid, s.protocol, s.target,
    datetime(e.created_at / 1000, 'unixepoch', 'localtime') || '.' || printf('%03d', e.created_at % 1000) AS local_time,
    e.request_id, e.direction, e.status, e.rtt_us, e.payload_len, e.summary, e.meta_json,
    COALESCE(hex(p.raw_bytes), '') AS payload_hex
FROM events e
JOIN sessions s ON s.id = e.session_id
LEFT JOIN event_payloads p ON p.event_id = e.id;

CREATE VIEW IF NOT EXISTS v_session_stats AS
SELECT
    s.id AS session_id, s.session_uid, s.protocol, s.target,
    datetime(s.started_at / 1000, 'unixepoch', 'localtime') AS started_time,
    s.total_events, s.error_events,
    CASE WHEN s.total_events > 0 THEN round(s.error_events * 100.0 / s.total_events, 2) ELSE 0.0 END AS error_rate_pct,
    round(AVG(e.rtt_us), 2) AS avg_rtt_us,
    MAX(e.rtt_us) AS max_rtt_us
FROM sessions s
LEFT JOIN events e ON e.session_id = s.id AND e.direction = 'RX'
GROUP BY s.id;

CREATE VIEW IF NOT EXISTS v_recent_errors AS
SELECT
    e.id, s.session_uid, s.protocol, s.target,
    datetime(e.created_at / 1000, 'unixepoch', 'localtime') AS local_time,
    e.status, e.rtt_us, e.summary
FROM events e
JOIN sessions s ON s.id = e.session_id
WHERE e.status != 'SUCCESS'
ORDER BY e.id DESC
LIMIT 500;
```


列表按 session_id 和 id 倒序游标翻页；异常筛选使用与部分索引相同的谓词。FTS5 查询绑定参数。旧库创建外部内容索引后执行 rebuild 并验证历史数据可检索。外部工具对普通视图、STRICT 表和 FTS5 的支持按具体版本验收。

## 五、分卷切换、封存与恢复

1. 单一写协程在批次提交后决定是否切库。在切换锁内复查当前卷与阈值，用唯一卷 ID 和独占创建生成候选文件，避免同秒重名。建立连接、迁移、为所有活跃 session_uid 创建本卷记录，并取得新整数 ID。初始化失败时继续使用旧卷，报告失败。
2. 读写回调均完成后，在独占锁内原子发布新的活跃卷清单并切换内存引用。排队记录携带业务会话标识，写入时解析当前卷 ID。旧卷进入待封存队列；重启按持久化清单选择活跃卷，未发布的候选卷单独核对。
3. 旧卷停止写入后，关闭应用读池，用有超时的 QueryRowContext 读取 `PRAGMA wal_checkpoint(TRUNCATE)` 的 busy、log、checkpointed 三列。遇到错误或 busy 非零时，保留旧库及 WAL 文件组并重试。仅在检查点成功、连接正常关闭并确认旧卷无其他写入者时，才可将主文件作为独立归档源。[检查点结果语义](https://sqlite.org/pragma.html#pragma_wal_checkpoint)
4. 有界后台任务将归档写入同目录临时文件，关闭压缩流、同步落盘并验证解压校验和与源文件一致，再原子发布。只有在归档持久化并登记后才淘汰旧源库。重启时按卷 ID 恢复待封存任务。默认保留最近 10 个成功归档，清理同步处理配套摘要，跳过正在使用的卷。
5. 打开归档时流式解压，设置大小上限并验证校验和。相同归档的并发请求共用一次解压；缓存默认保留最近 3 个，读句柄释放后才可淘汰。磁盘预算包含活跃卷、待封存卷、压缩临时文件及解压缓存。

如启动时发现已有旧版超大单库，先识别 schema 和 WAL 状态。将其按旧版历史卷只读保留；若需整理为独立文件，使用一致性快照或经验证的检查点。不得复制或删除仍在使用的 WAL 文件组。到达归档占用上限时先清理可安全淘汰的归档，不能淘汰时报告磁盘压力，不删除仍有读者或待校验的数据。

## 六、AI 诊断包与查询边界

封存成功或由用户手动发起时，可在本地生成 `.ai.json`；生成不等于外发。适用时在归档清单记录摘要文件与卷 ID 的对应关系。每个包包含格式版本、分卷 ID、UTC 时间范围、会话统计、按频次排序的前 20 个异常组，以及最多 10 个故障窗口。按本卷全量 events 统计异常组及首次、末次时间；v_recent_errors 仅供界面浏览最近 500 条。窗口限制在同一会话，取异常前后各 5 条事件，优先使用 request_id 关联请求与响应。

默认隐藏设备地址和原始载荷，显式选择后按字段和字节限额加入。诊断接口提供参数化的会话统计、异常分组、游标翻页和故障窗口查询；每次限制分卷、会话、查询时长、200 行及响应字节数。证据不足时返回缺少的记录，诊断结论应能定位到卷 ID 和事件 ID。

## 七、四仓库迁移

以下依赖现状沿用原稿，实施时以各仓库当前 go.mod、构建标签和 CI 配置为准。

| 仓库 | 依赖与代码改造 | CI / 构建同步改动 |
| :--- | :--- | :--- |
| `modbus-ai-studio` | `mattn/go-sqlite3` 替换为 `modernc.org/sqlite v1.60.1`；接入桌面/Web 分档连接池、整型 `session_id`、冷热分离表、`RotatingStore` 与 `.ai.json` | `test.yml` 的 `nocgo-only`（Linux ARM64）加入 `internal/recorder` 测试 |
| `s7-ai-studio` | 移除 `mattn/go-sqlite3` 与双驱动条件编译分叉；接入统一连接池、视图、分卷与压缩与 `.ai.json` | 桌面端与 `CGO_ENABLED=0` 共用同一套 `recorder` 测试 |
| `opcua-ai-studio` | 移除 `mattn/go-sqlite3`，统一用 `modernc.org/sqlite` 内置 FTS5；接入外部内容表、`ProfileWebServer` 读池与 `.ai.json` | 移除 `test.yml` / `publish-release.yml` 中 Windows 专用的 `-tags "fts5"` 分叉 |
| `serial-tool` | `modernc.org/sqlite` 升至 `v1.60.1`；接入 `ProfileDesktop` 连接池、冷热分离表、50 MB 切库压缩与 `.ai.json`（对接 `commbox-ai-analyze`） | 配合新增 `ci.yml` 在 Linux `-race` 与 Windows 上跑通记录器单测 |

先用各仓库旧版样库制作一致性备份，记录会话数、事件数、异常数和载荷校验和。新卷使用新结构；历史卷按版本只读打开。需要转换历史数据时，在副本内按旧会话键建立整数 ID 映射，完成复制、FTS 重建、计数核对及 foreign_key_check 后才发布。保留旧版可读副本作为回退入口；回退前封存新版本产生的卷并单独登记，避免覆盖新增记录。

### 推荐落地顺序

优先用已采用纯 Go 驱动的 CommBox 验证记录器，在真实项目路径及测试数据上跑通关闭对账、切库恢复和外部工具只读。若 S7 已有进行中的改造分支，先按本规范核对差异，避免重复做驱动迁移。随后在每个仓库的独立分支实施并验收；Modbus 和 OPC UA 单独追加 Web 并发和跨平台安装包验收。

## 八、验收与发布条件

| 场景 | 操作 | 通过条件 |
| --- | --- | --- |
| 亚毫秒精度 | 写入 82 µs、104 µs、0 µs 和未测量样本 | 分别保留原值和 NULL；统计按有效 RX 样本，未测量不计入。 |
| 构建与兼容 | 各仓库运行 go vet、CGO_ENABLED=0 记录器测试，并在支持的平台单独运行 race 测试 | 每个发布目标通过构建；目标机器可建库、写入、全文检索并读取旧样库 |
| 数据一致性 | 并发采集和关闭，注入队满、事务失败、磁盘满 | 正常排空后逐条对账；故障可见且待核对批次可定位，无静默丢弃 |
| 切库与重启 | 将阈值降至 1 MB，多会话跨卷持续读写；在候选卷初始化、清单发布、压缩各阶段中断 | 恢复后仅一个活跃卷，跨卷会话可追踪，已提交事件无遗漏和重复 |
| 检查点受阻 | 外部只读连接保持旧快照，切库后再释放 | 受阻期间保留源文件组；释放后归档可独立打开，末批记录和载荷一致 |
| 查询与性能 | 各协议样本以 10,000 条/秒输入，记录持续时长、设备、磁盘、PRAGMA、帧长和并发数 | 报告提交吞吐、拒收数、p95/p99 延迟、WAL 峰值和空间占用；用 EXPLAIN QUERY PLAN 验证分页和异常索引 |
| 外部工具与 AI | 以目标版本管理工具读取活跃库及解压归档；构造超过 500 条异常和超长载荷 | 三个视图可读，全卷统计与基础表一致，包大小符合上限，默认导出无原始载荷，结论可回到具体事件 |

## 九、来源与评审待确认

- [v1.4 原始设计报告](https://docs.google.com/document/d/1bp9M4k4OPLctpuOQQO-R4e3a5kk6aEv3/edit)：沿用连接池分档、核心 API、外部工具视图、滚动压缩和四仓迁移要求。原稿中的并发示例不直接复用，以本文事务和分卷交接契约为准。
- [v1.5 技术评审稿](https://chatgpt.com/library?file_id=libfile_ac5a75e37134819190c41f527fcd68e1&account_id=personal)：沿用提交语义、WAL 检查点、只读旧库迁移、全卷异常统计和默认脱敏。
- 实施前定案：各仓实际发布平台与旧库样本；各协议实际帧长和突发时长；磁盘峰值与拒收预算；是否有部署必须使用 `synchronous=FULL`。分别记录通过基准，不替未实测平台承诺兼容。


## 十、四软件专属日志与原始报文数据模型（v1.6.0 补充）

本节是 v1.6.0 数据表设计的强制补充。四个软件分别维护自己的日志表、错误表、原始报文索引表和解析结果表；公共内核只统一写入、文件生命周期、校验、查询游标和诊断包接口，不统一协议原始报文格式。

### 10.1 不可变原始证据原则

1. 原始字节必须在协议传输适配层捕获、且在协议字段解码前保存：发送侧记录实际交给传输层的完整协议消息/帧字节；接收侧在 TCP 流重组和通用消息边界识别后、协议字段解析前保存完整协议消息/帧字节。TCP 实际分段、重传和握手由独立 PCAPNG 保留；CommBox 另保留驱动 TX/RX I/O 块。若无法识别协议边界，必须保存原始未分帧字节块并标记 UNKNOWN，不得丢弃或伪造完整帧。不能把格式化后的 HEX 字符串当作原始证据。
2. 原始字节按原顺序、原长度、原内容保存；禁止解析器改写、补齐、裁剪、重新编码或覆盖原始数据。
3. 解析结果与原始数据分开保存。重新解析时新增带 `parser_version` 的解析记录，不修改原始记录。
4. 原始记录至少保存长度、方向、时间、设备/会话关联、文件偏移和 SHA-256；段文件记录 CRC32C，读取时可做分段校验。
5. 原始载荷默认写入各软件专属的追加式二进制段文件，SQLite 保存索引和解析结果。`event_payloads` 仍可用于通用事件的小型附件，不作为四种协议原始报文的统一格式。
6. 网络层 PCAPNG 与应用层协议原始报文是两种证据：PCAPNG 保留实际捕获的网络包；协议原始表保留各软件在应用层捕获的原生协议帧/消息块。两者通过连接、时间和请求关联 ID 关联，不互相替代。
7. 串口捕获保留驱动读写边界的原始字节块；协议帧边界是解析结果，不得反过来改变原始读写块。

### 10.2 四套独立数据表

| 软件 | 原始报文索引表 | 解析结果表 | 专属日志表 | 专属错误表 | 原始数据段格式 |
| --- | --- | --- | --- | --- | --- |
| Modbus AI | `modbus_raw_frames` | `modbus_decoded_frames` | `modbus_logs` | `modbus_errors` | `.mbraw`；TCP 网络层另存 PCAPNG |
| OPC UA AI Studio | `opcua_raw_chunks` | `opcua_decoded_messages` | `opcua_logs` | `opcua_errors` | `.uacap`；TCP 网络层另存 PCAPNG |
| S7 AI Studio | `s7_raw_packets` | `s7_decoded_packets` | `s7_logs` | `s7_errors` | `.s7raw`；TCP 网络层另存 PCAPNG |
| CommBox / VirtualCOM | `serial_raw_chunks` | `serial_decoded_frames` | `serial_logs` | `serial_errors` | `.seraw`；串口数据不伪装成 TCP/PCAP 报文 |

每个软件拥有独立的表、解析器、错误码字典、段文件 magic/version 和诊断包清单。公共元数据字段名称可以一致，但不要求原始报文结构、协议字段或二进制段格式一致。

### 10.3 原始文件索引表

各软件分别建立自己的协议原始段文件索引表，不能把不同协议的原始字节写入同一个通用帧表；`*_capture_files` 只登记对应软件的 EVR1 协议原始段，不登记 PCAPNG。PCAPNG 由各软件独立的 `*_pcap_files` 登记。`status` 固定为 0=ACTIVE、1=SEALING、2=SEALED、3=VERIFIED、4=QUARANTINED；`durable_size_bytes` 是已 Sync 的物理末端，`indexed_size_bytes` 是 SQLite 已索引的连续末端，必须满足 indexed ≤ durable。`volume_uid` 标识文件所属分卷。

```sql
CREATE TABLE modbus_capture_files (
    id INTEGER PRIMARY KEY,
    file_uid TEXT NOT NULL UNIQUE,
    volume_uid TEXT NOT NULL,
    format TEXT NOT NULL CHECK (format = 'MBRAW_V1'),
    relative_path TEXT NOT NULL UNIQUE,
    file_seq INTEGER NOT NULL,
    first_ts_ns INTEGER,
    last_ts_ns INTEGER,
    record_count INTEGER NOT NULL DEFAULT 0,
    size_bytes INTEGER NOT NULL DEFAULT 0,
    sha256 TEXT,
    status INTEGER NOT NULL DEFAULT 0 CHECK(status BETWEEN 0 AND 4),
    format_version INTEGER NOT NULL DEFAULT 1 CHECK(format_version > 0),
    durable_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(durable_size_bytes >= 0),
    indexed_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(indexed_size_bytes >= 0),
    next_record_seq INTEGER NOT NULL DEFAULT 1 CHECK(next_record_seq > 0),
    last_synced_at_ms INTEGER,
    sealed_at_ms INTEGER,
    CHECK(indexed_size_bytes <= durable_size_bytes),
    CHECK(durable_size_bytes <= size_bytes),
    UNIQUE(format, file_seq)
) STRICT;

CREATE TABLE opcua_capture_files (
    id INTEGER PRIMARY KEY,
    file_uid TEXT NOT NULL UNIQUE,
    volume_uid TEXT NOT NULL,
    format TEXT NOT NULL CHECK (format = 'UACAP_V1'),
    relative_path TEXT NOT NULL UNIQUE,
    file_seq INTEGER NOT NULL,
    first_ts_ns INTEGER,
    last_ts_ns INTEGER,
    record_count INTEGER NOT NULL DEFAULT 0,
    size_bytes INTEGER NOT NULL DEFAULT 0,
    sha256 TEXT,
    status INTEGER NOT NULL DEFAULT 0 CHECK(status BETWEEN 0 AND 4),
    format_version INTEGER NOT NULL DEFAULT 1 CHECK(format_version > 0),
    durable_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(durable_size_bytes >= 0),
    indexed_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(indexed_size_bytes >= 0),
    next_record_seq INTEGER NOT NULL DEFAULT 1 CHECK(next_record_seq > 0),
    last_synced_at_ms INTEGER,
    sealed_at_ms INTEGER,
    CHECK(indexed_size_bytes <= durable_size_bytes),
    CHECK(durable_size_bytes <= size_bytes),
    UNIQUE(format, file_seq)
) STRICT;

CREATE TABLE s7_capture_files (
    id INTEGER PRIMARY KEY,
    file_uid TEXT NOT NULL UNIQUE,
    volume_uid TEXT NOT NULL,
    format TEXT NOT NULL CHECK (format = 'S7RAW_V1'),
    relative_path TEXT NOT NULL UNIQUE,
    file_seq INTEGER NOT NULL,
    first_ts_ns INTEGER,
    last_ts_ns INTEGER,
    record_count INTEGER NOT NULL DEFAULT 0,
    size_bytes INTEGER NOT NULL DEFAULT 0,
    sha256 TEXT,
    status INTEGER NOT NULL DEFAULT 0 CHECK(status BETWEEN 0 AND 4),
    format_version INTEGER NOT NULL DEFAULT 1 CHECK(format_version > 0),
    durable_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(durable_size_bytes >= 0),
    indexed_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(indexed_size_bytes >= 0),
    next_record_seq INTEGER NOT NULL DEFAULT 1 CHECK(next_record_seq > 0),
    last_synced_at_ms INTEGER,
    sealed_at_ms INTEGER,
    CHECK(indexed_size_bytes <= durable_size_bytes),
    CHECK(durable_size_bytes <= size_bytes),
    UNIQUE(format, file_seq)
) STRICT;

CREATE TABLE serial_capture_files (
    id INTEGER PRIMARY KEY,
    file_uid TEXT NOT NULL UNIQUE,
    volume_uid TEXT NOT NULL,
    format TEXT NOT NULL CHECK (format IN ('SERAW_V1')),
    relative_path TEXT NOT NULL UNIQUE,
    file_seq INTEGER NOT NULL,
    first_ts_ns INTEGER,
    last_ts_ns INTEGER,
    record_count INTEGER NOT NULL DEFAULT 0,
    size_bytes INTEGER NOT NULL DEFAULT 0,
    sha256 TEXT,
    status INTEGER NOT NULL DEFAULT 0 CHECK(status BETWEEN 0 AND 4),
    format_version INTEGER NOT NULL DEFAULT 1 CHECK(format_version > 0),
    durable_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(durable_size_bytes >= 0),
    indexed_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(indexed_size_bytes >= 0),
    next_record_seq INTEGER NOT NULL DEFAULT 1 CHECK(next_record_seq > 0),
    last_synced_at_ms INTEGER,
    sealed_at_ms INTEGER,
    CHECK(indexed_size_bytes <= durable_size_bytes),
    CHECK(durable_size_bytes <= size_bytes),
    UNIQUE(file_seq)
) STRICT;
```

### 10.4 Modbus 专属表

Modbus TCP 的原始应用层帧保存完整 MBAP + PDU；Modbus RTU 保存实际捕获的地址、功能码、数据和 CRC 字节。TCP 分段包另由 PCAPNG 保存，不能把 TCP segment 直接当作 Modbus ADU。

```sql
CREATE TABLE modbus_raw_frames (
    frame_uid TEXT PRIMARY KEY,
    session_uid TEXT NOT NULL,
    device_uid TEXT NOT NULL,
    connection_uid TEXT NOT NULL DEFAULT '',
    captured_at_ns INTEGER NOT NULL,
    direction TEXT NOT NULL CHECK(direction IN ('TX','RX')),
    transport TEXT NOT NULL CHECK(transport IN ('TCP','RTU')),
    frame_kind TEXT NOT NULL CHECK(frame_kind IN ('REQUEST','RESPONSE','EXCEPTION','UNKNOWN')),
    request_uid TEXT NOT NULL DEFAULT '',
    transaction_id INTEGER,
    unit_id INTEGER,
    function_code INTEGER,
    raw_len INTEGER NOT NULL CHECK(raw_len >= 0),
    file_id INTEGER NOT NULL REFERENCES modbus_capture_files(id) ON DELETE RESTRICT,
    file_offset INTEGER NOT NULL CHECK(file_offset >= 0), -- 原始 payload 起始偏移
    record_offset INTEGER NOT NULL CHECK(record_offset >= 0), -- EVR1 封装记录起始偏移
    record_len INTEGER NOT NULL CHECK(record_len = raw_len + 100),
    record_seq INTEGER NOT NULL CHECK(record_seq > 0),
    batch_uid TEXT NOT NULL,
    payload_crc32c INTEGER NOT NULL CHECK(payload_crc32c BETWEEN 0 AND 4294967295),
    sha256 TEXT NOT NULL CHECK(length(sha256) = 64),
    crc_status INTEGER,
    parse_status INTEGER NOT NULL DEFAULT 0,
    FOREIGN KEY(batch_uid, file_id) REFERENCES modbus_write_batches(batch_uid, file_id) ON DELETE RESTRICT,
    CHECK(file_offset = record_offset + 88),
    CHECK(payload_crc32c BETWEEN 0 AND 4294967295),
    UNIQUE(file_id, record_seq)
) STRICT;

CREATE TABLE modbus_decoded_frames (
    id INTEGER PRIMARY KEY,
    frame_uid TEXT NOT NULL REFERENCES modbus_raw_frames(frame_uid),
    parser_version TEXT NOT NULL,
    function_code INTEGER,
    exception_code INTEGER,
    start_address INTEGER,
    register_count INTEGER,
    decoded_json TEXT NOT NULL DEFAULT '{}',
    decode_status INTEGER NOT NULL,
    created_at_ms INTEGER NOT NULL,
    UNIQUE(frame_uid, parser_version)
) STRICT;

CREATE TABLE modbus_logs (
    id INTEGER PRIMARY KEY,
    ts_ms INTEGER NOT NULL,
    level INTEGER NOT NULL CHECK(level IN (5,10,20,30,40,50)),
    category TEXT NOT NULL,
    code TEXT NOT NULL DEFAULT '',
    message TEXT NOT NULL,
    device_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    request_uid TEXT NOT NULL DEFAULT '',
    transaction_id INTEGER,
    unit_id INTEGER,
    function_code INTEGER,
    duration_us INTEGER,
    details_json TEXT NOT NULL DEFAULT '{}'
) STRICT;

CREATE TABLE modbus_errors (
    error_uid TEXT PRIMARY KEY,
    occurred_at_ms INTEGER NOT NULL,
    severity INTEGER NOT NULL CHECK(severity IN (30,40,50)),
    error_code TEXT NOT NULL,
    catalog_version TEXT NOT NULL DEFAULT '1',
    device_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    request_uid TEXT NOT NULL DEFAULT '',
    raw_frame_uid TEXT NOT NULL DEFAULT '',
    exception_code INTEGER,
    retryable INTEGER NOT NULL DEFAULT 0 CHECK(retryable IN (0,1)),
    fingerprint TEXT NOT NULL,
    message TEXT NOT NULL,
    details_json TEXT NOT NULL DEFAULT '{}',
    resolved_at_ms INTEGER
) STRICT;

CREATE INDEX idx_modbus_raw_device_time ON modbus_raw_frames(device_uid, captured_at_ns DESC, frame_uid);
CREATE INDEX idx_modbus_raw_request ON modbus_raw_frames(request_uid) WHERE request_uid != '';
CREATE INDEX idx_modbus_raw_batch ON modbus_raw_frames(batch_uid, record_seq);
CREATE INDEX idx_modbus_logs_time ON modbus_logs(ts_ms DESC, id DESC);
CREATE INDEX idx_modbus_logs_device ON modbus_logs(device_uid, ts_ms DESC, id DESC) WHERE device_uid != '';
CREATE INDEX idx_modbus_errors_code_time ON modbus_errors(error_code, occurred_at_ms DESC);
```

### 10.5 OPC UA 专属表

OPC UA 原始记录以 TCP 消息块为单位，保留 HEL、ACK、ERR、OPN、MSG、CLO 及 chunk 标志、头部和安全载荷。若消息加密，原始段保留捕获到的密文；应用层解析只记录协议栈实际可见的元数据，不虚构明文。

```sql
CREATE TABLE opcua_reassembled_messages (
    message_uid TEXT PRIMARY KEY,
    session_uid TEXT NOT NULL,
    endpoint_uid TEXT NOT NULL,
    connection_uid TEXT NOT NULL DEFAULT '',
    direction TEXT NOT NULL CHECK(direction IN ('TX','RX')),
    message_type TEXT NOT NULL,
    secure_channel_id INTEGER,
    token_id INTEGER,
    sequence_number INTEGER,
    request_id INTEGER,
    first_chunk_at_ns INTEGER NOT NULL,
    last_chunk_at_ns INTEGER NOT NULL,
    chunk_count INTEGER NOT NULL CHECK(chunk_count > 0),
    total_raw_len INTEGER NOT NULL CHECK(total_raw_len >= 0),
    assembly_status INTEGER NOT NULL CHECK(assembly_status IN (0,1,2,3)), -- 0=COLLECTING, 1=COMPLETE, 2=ABORTED, 3=GAP/LEGACY_UNKNOWN
    abort_reason TEXT NOT NULL DEFAULT ''
) STRICT;

CREATE TABLE opcua_raw_chunks (
    chunk_uid TEXT PRIMARY KEY,
    message_uid TEXT REFERENCES opcua_reassembled_messages(message_uid),
    chunk_index INTEGER NOT NULL DEFAULT 0 CHECK(chunk_index >= 0),
    session_uid TEXT NOT NULL,
    endpoint_uid TEXT NOT NULL,
    connection_uid TEXT NOT NULL DEFAULT '',
    captured_at_ns INTEGER NOT NULL,
    direction TEXT NOT NULL CHECK(direction IN ('TX','RX')),
    message_type TEXT NOT NULL,
    chunk_type TEXT NOT NULL DEFAULT '',
    secure_channel_id INTEGER,
    token_id INTEGER,
    sequence_number INTEGER,
    request_id INTEGER,
    raw_len INTEGER NOT NULL CHECK(raw_len >= 0),
    file_id INTEGER NOT NULL REFERENCES opcua_capture_files(id) ON DELETE RESTRICT,
    file_offset INTEGER NOT NULL CHECK(file_offset >= 0),
    record_offset INTEGER NOT NULL CHECK(record_offset >= 0),
    record_len INTEGER NOT NULL CHECK(record_len = raw_len + 100),
    record_seq INTEGER NOT NULL CHECK(record_seq > 0),
    batch_uid TEXT NOT NULL,
    payload_crc32c INTEGER NOT NULL CHECK(payload_crc32c BETWEEN 0 AND 4294967295),
    sha256 TEXT NOT NULL CHECK(length(sha256) = 64),
    security_state TEXT NOT NULL DEFAULT 'UNKNOWN',
    parse_status INTEGER NOT NULL DEFAULT 0,
    FOREIGN KEY(batch_uid, file_id) REFERENCES opcua_write_batches(batch_uid, file_id) ON DELETE RESTRICT,
    CHECK(file_offset = record_offset + 88),
    UNIQUE(file_id, record_seq)
) STRICT;

CREATE UNIQUE INDEX idx_opcua_chunk_message_order
ON opcua_raw_chunks(message_uid, chunk_index)
WHERE message_uid IS NOT NULL;

CREATE TABLE opcua_decoded_messages (
    id INTEGER PRIMARY KEY,
    message_uid TEXT NOT NULL REFERENCES opcua_reassembled_messages(message_uid),
    parser_version TEXT NOT NULL,
    service_name TEXT NOT NULL DEFAULT '',
    request_handle INTEGER,
    node_key TEXT NOT NULL DEFAULT '',
    status_code INTEGER,
    decoded_json TEXT NOT NULL DEFAULT '{}',
    decode_status INTEGER NOT NULL,
    created_at_ms INTEGER NOT NULL,
    UNIQUE(message_uid, parser_version)
) STRICT;

CREATE TABLE opcua_logs (
    id INTEGER PRIMARY KEY,
    ts_ms INTEGER NOT NULL,
    level INTEGER NOT NULL CHECK(level IN (5,10,20,30,40,50)),
    category TEXT NOT NULL,
    code TEXT NOT NULL DEFAULT '',
    message TEXT NOT NULL,
    endpoint_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    node_key TEXT NOT NULL DEFAULT '',
    service_name TEXT NOT NULL DEFAULT '',
    secure_channel_id INTEGER,
    request_id INTEGER,
    status_code INTEGER,
    duration_us INTEGER,
    details_json TEXT NOT NULL DEFAULT '{}'
) STRICT;

CREATE TABLE opcua_errors (
    error_uid TEXT PRIMARY KEY,
    occurred_at_ms INTEGER NOT NULL,
    severity INTEGER NOT NULL CHECK(severity IN (30,40,50)),
    error_code TEXT NOT NULL,
    catalog_version TEXT NOT NULL DEFAULT '1',
    endpoint_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    chunk_uid TEXT NOT NULL DEFAULT '',
    message_uid TEXT NOT NULL DEFAULT '',
    service_name TEXT NOT NULL DEFAULT '',
    node_key TEXT NOT NULL DEFAULT '',
    status_code INTEGER,
    retryable INTEGER NOT NULL DEFAULT 0 CHECK(retryable IN (0,1)),
    fingerprint TEXT NOT NULL,
    message TEXT NOT NULL,
    details_json TEXT NOT NULL DEFAULT '{}',
    resolved_at_ms INTEGER
) STRICT;

CREATE INDEX idx_opcua_raw_endpoint_time ON opcua_raw_chunks(endpoint_uid, captured_at_ns DESC, chunk_uid);
CREATE INDEX idx_opcua_raw_request ON opcua_raw_chunks(request_id) WHERE request_id IS NOT NULL;
CREATE INDEX idx_opcua_raw_batch ON opcua_raw_chunks(batch_uid, record_seq);
CREATE INDEX idx_opcua_logs_time ON opcua_logs(ts_ms DESC, id DESC);
CREATE INDEX idx_opcua_errors_code_time ON opcua_errors(error_code, occurred_at_ms DESC);
```

### 10.6 S7 专属表

S7 原始应用层记录保留完整 TPKT + COTP + S7 PDU 字节；PDU 协商、Job、Ack、Ack_Data 和 PLC 错误响应均保留原始内容。TCP 分段及握手、重传、RST 由独立 PCAPNG 保存。

```sql
CREATE TABLE s7_raw_packets (
    packet_uid TEXT PRIMARY KEY,
    session_uid TEXT NOT NULL,
    plc_uid TEXT NOT NULL,
    connection_uid TEXT NOT NULL DEFAULT '',
    captured_at_ns INTEGER NOT NULL,
    direction TEXT NOT NULL CHECK(direction IN ('TX','RX')),
    packet_kind TEXT NOT NULL DEFAULT 'UNKNOWN',
    tpkt_version INTEGER,
    cotp_pdu_type INTEGER,
    rosctr INTEGER,
    pdu_reference INTEGER,
    function_code INTEGER,
    request_uid TEXT NOT NULL DEFAULT '',
    raw_len INTEGER NOT NULL CHECK(raw_len >= 0),
    file_id INTEGER NOT NULL REFERENCES s7_capture_files(id) ON DELETE RESTRICT,
    file_offset INTEGER NOT NULL CHECK(file_offset >= 0), -- 原始 payload 起始偏移
    record_offset INTEGER NOT NULL CHECK(record_offset >= 0),
    record_len INTEGER NOT NULL CHECK(record_len = raw_len + 100),
    record_seq INTEGER NOT NULL CHECK(record_seq > 0),
    batch_uid TEXT NOT NULL,
    payload_crc32c INTEGER NOT NULL CHECK(payload_crc32c BETWEEN 0 AND 4294967295),
    sha256 TEXT NOT NULL CHECK(length(sha256) = 64),
    parse_status INTEGER NOT NULL DEFAULT 0,
    FOREIGN KEY(batch_uid, file_id) REFERENCES s7_write_batches(batch_uid, file_id) ON DELETE RESTRICT,
    CHECK(file_offset = record_offset + 88),
    CHECK(payload_crc32c BETWEEN 0 AND 4294967295),
    UNIQUE(file_id, record_seq)
) STRICT;

CREATE TABLE s7_decoded_packets (
    id INTEGER PRIMARY KEY,
    packet_uid TEXT NOT NULL REFERENCES s7_raw_packets(packet_uid),
    parser_version TEXT NOT NULL,
    error_class INTEGER,
    error_code INTEGER,
    address_key TEXT NOT NULL DEFAULT '',
    data_type TEXT NOT NULL DEFAULT '',
    decoded_json TEXT NOT NULL DEFAULT '{}',
    decode_status INTEGER NOT NULL,
    created_at_ms INTEGER NOT NULL,
    UNIQUE(packet_uid, parser_version)
) STRICT;

CREATE TABLE s7_logs (
    id INTEGER PRIMARY KEY,
    ts_ms INTEGER NOT NULL,
    level INTEGER NOT NULL CHECK(level IN (5,10,20,30,40,50)),
    category TEXT NOT NULL,
    code TEXT NOT NULL DEFAULT '',
    message TEXT NOT NULL,
    plc_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    request_uid TEXT NOT NULL DEFAULT '',
    pdu_reference INTEGER,
    rosctr INTEGER,
    address_key TEXT NOT NULL DEFAULT '',
    duration_us INTEGER,
    details_json TEXT NOT NULL DEFAULT '{}'
) STRICT;

CREATE TABLE s7_errors (
    error_uid TEXT PRIMARY KEY,
    occurred_at_ms INTEGER NOT NULL,
    severity INTEGER NOT NULL CHECK(severity IN (30,40,50)),
    error_code TEXT NOT NULL,
    catalog_version TEXT NOT NULL DEFAULT '1',
    plc_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    packet_uid TEXT NOT NULL DEFAULT '',
    error_class INTEGER,
    plc_error_code INTEGER,
    address_key TEXT NOT NULL DEFAULT '',
    retryable INTEGER NOT NULL DEFAULT 0 CHECK(retryable IN (0,1)),
    fingerprint TEXT NOT NULL,
    message TEXT NOT NULL,
    details_json TEXT NOT NULL DEFAULT '{}',
    resolved_at_ms INTEGER
) STRICT;

CREATE INDEX idx_s7_raw_plc_time ON s7_raw_packets(plc_uid, captured_at_ns DESC, packet_uid);
CREATE INDEX idx_s7_raw_request ON s7_raw_packets(request_uid) WHERE request_uid != '';
CREATE INDEX idx_s7_raw_batch ON s7_raw_packets(batch_uid, record_seq);
CREATE INDEX idx_s7_logs_time ON s7_logs(ts_ms DESC, id DESC);
CREATE INDEX idx_s7_errors_code_time ON s7_errors(error_code, occurred_at_ms DESC);
```

### 10.7 CommBox / VirtualCOM 专属表

串口原始证据以驱动 I/O 边界的 TX/RX 字节块保存，并同时保存端口参数快照。一次系统读取不一定等于一个协议帧；协议帧由解析器在原始字节块内标注偏移和长度，不得修改原始块或把粘包拆分结果冒充原始接收记录。

```sql
CREATE TABLE serial_raw_chunks (
    chunk_uid TEXT PRIMARY KEY,
    session_uid TEXT NOT NULL,
    port_uid TEXT NOT NULL,
    captured_at_ns INTEGER NOT NULL,
    direction TEXT NOT NULL CHECK(direction IN ('TX','RX')),
    io_sequence INTEGER NOT NULL,
    source_io_sequence INTEGER,
    baud_rate INTEGER NOT NULL,
    data_bits INTEGER NOT NULL,
    parity TEXT NOT NULL,
    stop_bits REAL NOT NULL,
    flow_control TEXT NOT NULL,
    raw_len INTEGER NOT NULL CHECK(raw_len >= 0),
    file_id INTEGER NOT NULL REFERENCES serial_capture_files(id) ON DELETE RESTRICT,
    file_offset INTEGER NOT NULL CHECK(file_offset >= 0), -- 原始 payload 起始偏移
    record_offset INTEGER NOT NULL CHECK(record_offset >= 0),
    record_len INTEGER NOT NULL CHECK(record_len = raw_len + 100),
    record_seq INTEGER NOT NULL CHECK(record_seq > 0),
    batch_uid TEXT NOT NULL,
    payload_crc32c INTEGER NOT NULL CHECK(payload_crc32c BETWEEN 0 AND 4294967295),
    sha256 TEXT NOT NULL CHECK(length(sha256) = 64),
    io_status INTEGER NOT NULL DEFAULT 0,
    config_valid INTEGER NOT NULL DEFAULT 1 CHECK(config_valid IN (0,1)),
    UNIQUE(session_uid, port_uid, direction, io_sequence),
    FOREIGN KEY(batch_uid, file_id) REFERENCES serial_write_batches(batch_uid, file_id) ON DELETE RESTRICT,
    CHECK(file_offset = record_offset + 88),
    CHECK(payload_crc32c BETWEEN 0 AND 4294967295),
    UNIQUE(file_id, record_seq)
) STRICT;
```

### 10.7.1 写入批次与完整性问题表

每个软件数据库创建自己的批次表和完整性问题账本；批次行与该批原始索引行在同一事务提交。

```sql
-- 每个软件数据库各自创建一张写入批次表；不跨软件共用原始报文表。
-- batch_uid 是一次段文件追加批次的稳定 UUID；批次行与该批次所有原始索引行在同一个 SQLite 事务中提交。
CREATE TABLE modbus_write_batches (
    batch_uid TEXT PRIMARY KEY,
    file_id INTEGER NOT NULL REFERENCES modbus_capture_files(id) ON DELETE RESTRICT,
    first_record_seq INTEGER NOT NULL CHECK(first_record_seq > 0),
    last_record_seq INTEGER NOT NULL CHECK(last_record_seq >= first_record_seq),
    expected_record_count INTEGER NOT NULL CHECK(expected_record_count > 0),
    indexed_record_count INTEGER NOT NULL CHECK(indexed_record_count >= 0 AND indexed_record_count <= expected_record_count),
    start_offset INTEGER NOT NULL CHECK(start_offset >= 0),
    end_offset INTEGER NOT NULL CHECK(end_offset > start_offset),
    payload_bytes INTEGER NOT NULL CHECK(payload_bytes >= 0),
    batch_sha256 TEXT NOT NULL CHECK(length(batch_sha256) = 64),
    file_synced_at_ms INTEGER NOT NULL,
    indexed_at_ms INTEGER NOT NULL,
    status TEXT NOT NULL CHECK(status IN ('COMMITTED','RECOVERED_COMPLETE','RECOVERED_PARTIAL','QUARANTINED')),
    UNIQUE(batch_uid, file_id),
    UNIQUE(file_id, first_record_seq, last_record_seq),
    CHECK(status NOT IN ('COMMITTED','RECOVERED_COMPLETE') OR indexed_record_count = expected_record_count),
    CHECK(last_record_seq - first_record_seq + 1 = expected_record_count)
) STRICT;

CREATE TRIGGER trg_modbus_batch_file_format BEFORE INSERT ON modbus_write_batches
WHEN (SELECT format FROM modbus_capture_files WHERE id = NEW.file_id) != 'MBRAW_V1'
BEGIN SELECT RAISE(ABORT, 'modbus batch requires MBRAW_V1 file'); END;

CREATE TABLE opcua_write_batches (
    batch_uid TEXT PRIMARY KEY,
    file_id INTEGER NOT NULL REFERENCES opcua_capture_files(id) ON DELETE RESTRICT,
    first_record_seq INTEGER NOT NULL CHECK(first_record_seq > 0),
    last_record_seq INTEGER NOT NULL CHECK(last_record_seq >= first_record_seq),
    expected_record_count INTEGER NOT NULL CHECK(expected_record_count > 0),
    indexed_record_count INTEGER NOT NULL CHECK(indexed_record_count >= 0 AND indexed_record_count <= expected_record_count),
    start_offset INTEGER NOT NULL CHECK(start_offset >= 0),
    end_offset INTEGER NOT NULL CHECK(end_offset > start_offset),
    payload_bytes INTEGER NOT NULL CHECK(payload_bytes >= 0),
    batch_sha256 TEXT NOT NULL CHECK(length(batch_sha256) = 64),
    file_synced_at_ms INTEGER NOT NULL,
    indexed_at_ms INTEGER NOT NULL,
    status TEXT NOT NULL CHECK(status IN ('COMMITTED','RECOVERED_COMPLETE','RECOVERED_PARTIAL','QUARANTINED')),
    UNIQUE(batch_uid, file_id),
    UNIQUE(file_id, first_record_seq, last_record_seq),
    CHECK(status NOT IN ('COMMITTED','RECOVERED_COMPLETE') OR indexed_record_count = expected_record_count),
    CHECK(last_record_seq - first_record_seq + 1 = expected_record_count)
) STRICT;

CREATE TRIGGER trg_opcua_batch_file_format BEFORE INSERT ON opcua_write_batches
WHEN (SELECT format FROM opcua_capture_files WHERE id = NEW.file_id) != 'UACAP_V1'
BEGIN SELECT RAISE(ABORT, 'opcua batch requires UACAP_V1 file'); END;

CREATE TABLE s7_write_batches (
    batch_uid TEXT PRIMARY KEY,
    file_id INTEGER NOT NULL REFERENCES s7_capture_files(id) ON DELETE RESTRICT,
    first_record_seq INTEGER NOT NULL CHECK(first_record_seq > 0),
    last_record_seq INTEGER NOT NULL CHECK(last_record_seq >= first_record_seq),
    expected_record_count INTEGER NOT NULL CHECK(expected_record_count > 0),
    indexed_record_count INTEGER NOT NULL CHECK(indexed_record_count >= 0 AND indexed_record_count <= expected_record_count),
    start_offset INTEGER NOT NULL CHECK(start_offset >= 0),
    end_offset INTEGER NOT NULL CHECK(end_offset > start_offset),
    payload_bytes INTEGER NOT NULL CHECK(payload_bytes >= 0),
    batch_sha256 TEXT NOT NULL CHECK(length(batch_sha256) = 64),
    file_synced_at_ms INTEGER NOT NULL,
    indexed_at_ms INTEGER NOT NULL,
    status TEXT NOT NULL CHECK(status IN ('COMMITTED','RECOVERED_COMPLETE','RECOVERED_PARTIAL','QUARANTINED')),
    UNIQUE(batch_uid, file_id),
    UNIQUE(file_id, first_record_seq, last_record_seq),
    CHECK(status NOT IN ('COMMITTED','RECOVERED_COMPLETE') OR indexed_record_count = expected_record_count),
    CHECK(last_record_seq - first_record_seq + 1 = expected_record_count)
) STRICT;

CREATE TRIGGER trg_s7_batch_file_format BEFORE INSERT ON s7_write_batches
WHEN (SELECT format FROM s7_capture_files WHERE id = NEW.file_id) != 'S7RAW_V1'
BEGIN SELECT RAISE(ABORT, 's7 batch requires S7RAW_V1 file'); END;

CREATE TABLE serial_write_batches (
    batch_uid TEXT PRIMARY KEY,
    file_id INTEGER NOT NULL REFERENCES serial_capture_files(id) ON DELETE RESTRICT,
    first_record_seq INTEGER NOT NULL CHECK(first_record_seq > 0),
    last_record_seq INTEGER NOT NULL CHECK(last_record_seq >= first_record_seq),
    expected_record_count INTEGER NOT NULL CHECK(expected_record_count > 0),
    indexed_record_count INTEGER NOT NULL CHECK(indexed_record_count >= 0 AND indexed_record_count <= expected_record_count),
    start_offset INTEGER NOT NULL CHECK(start_offset >= 0),
    end_offset INTEGER NOT NULL CHECK(end_offset > start_offset),
    payload_bytes INTEGER NOT NULL CHECK(payload_bytes >= 0),
    batch_sha256 TEXT NOT NULL CHECK(length(batch_sha256) = 64),
    file_synced_at_ms INTEGER NOT NULL,
    indexed_at_ms INTEGER NOT NULL,
    status TEXT NOT NULL CHECK(status IN ('COMMITTED','RECOVERED_COMPLETE','RECOVERED_PARTIAL','QUARANTINED')),
    UNIQUE(batch_uid, file_id),
    UNIQUE(file_id, first_record_seq, last_record_seq),
    CHECK(status NOT IN ('COMMITTED','RECOVERED_COMPLETE') OR indexed_record_count = expected_record_count),
    CHECK(last_record_seq - first_record_seq + 1 = expected_record_count)
) STRICT;

CREATE TRIGGER trg_serial_batch_file_format BEFORE INSERT ON serial_write_batches
WHEN (SELECT format FROM serial_capture_files WHERE id = NEW.file_id) != 'SERAW_V1'
BEGIN SELECT RAISE(ABORT, 'serial batch requires SERAW_V1 file'); END;

CREATE TABLE evidence_integrity_issues (
    issue_uid TEXT PRIMARY KEY,
    file_uid TEXT NOT NULL,
    batch_uid TEXT NOT NULL DEFAULT '',
    detected_at_ms INTEGER NOT NULL,
    issue_code TEXT NOT NULL CHECK(issue_code IN (
        'TRUNCATED_TAIL','HEADER_CRC_MISMATCH','PAYLOAD_CRC_MISMATCH',
        'FOOTER_MISMATCH','INDEX_MISSING','FILE_MISSING','INDEX_HASH_MISMATCH',
        'DUPLICATE_UID_CONFLICT','PARTIAL_BATCH','FILE_SYNC_FAILED','COMMIT_OUTCOME_UNKNOWN'
    )),
    first_bad_offset INTEGER,
    expected_record_count INTEGER,
    recovered_record_count INTEGER,
    preserved_path TEXT NOT NULL DEFAULT '',
    status TEXT NOT NULL DEFAULT 'OPEN' CHECK(status IN ('OPEN','RECONCILED','QUARANTINED')),
    details_json TEXT NOT NULL DEFAULT '{}'
) STRICT;

CREATE INDEX idx_evidence_issues_file_time
ON evidence_integrity_issues(file_uid, detected_at_ms DESC);
```

```sql
CREATE TRIGGER trg_serial_stop_bits_insert BEFORE INSERT ON serial_raw_chunks
WHEN NEW.stop_bits NOT IN (1.0, 1.5, 2.0) AND NEW.config_valid = 1
BEGIN SELECT RAISE(ABORT, 'invalid stop_bits'); END;

CREATE TRIGGER trg_serial_stop_bits_update BEFORE UPDATE OF stop_bits, config_valid ON serial_raw_chunks
WHEN NEW.stop_bits NOT IN (1.0, 1.5, 2.0) AND NEW.config_valid = 1
BEGIN SELECT RAISE(ABORT, 'invalid stop_bits'); END;

CREATE TABLE serial_decoded_frames (
    id INTEGER PRIMARY KEY,
    frame_uid TEXT NOT NULL,
    chunk_uid TEXT NOT NULL REFERENCES serial_raw_chunks(chunk_uid),
    parser_version TEXT NOT NULL,
    byte_offset INTEGER NOT NULL CHECK(byte_offset >= 0),
    frame_len INTEGER NOT NULL CHECK(frame_len > 0),
    protocol_name TEXT NOT NULL DEFAULT '',
    crc_status INTEGER,
    decoded_json TEXT NOT NULL DEFAULT '{}',
    decode_status INTEGER NOT NULL,
    created_at_ms INTEGER NOT NULL,
    UNIQUE(frame_uid, parser_version)
) STRICT;

CREATE TABLE serial_logs (
    id INTEGER PRIMARY KEY,
    ts_ms INTEGER NOT NULL,
    level INTEGER NOT NULL CHECK(level IN (5,10,20,30,40,50)),
    category TEXT NOT NULL,
    code TEXT NOT NULL DEFAULT '',
    message TEXT NOT NULL,
    port_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    transaction_uid TEXT NOT NULL DEFAULT '',
    direction TEXT NOT NULL DEFAULT '',
    byte_count INTEGER,
    baud_rate INTEGER,
    duration_us INTEGER,
    details_json TEXT NOT NULL DEFAULT '{}'
) STRICT;

CREATE TABLE serial_errors (
    error_uid TEXT PRIMARY KEY,
    occurred_at_ms INTEGER NOT NULL,
    severity INTEGER NOT NULL CHECK(severity IN (30,40,50)),
    error_code TEXT NOT NULL,
    catalog_version TEXT NOT NULL DEFAULT '1',
    port_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    chunk_uid TEXT NOT NULL DEFAULT '',
    frame_uid TEXT NOT NULL DEFAULT '',
    parity_error INTEGER NOT NULL DEFAULT 0,
    framing_error INTEGER NOT NULL DEFAULT 0,
    overrun_error INTEGER NOT NULL DEFAULT 0,
    crc_error INTEGER NOT NULL DEFAULT 0,
    retryable INTEGER NOT NULL DEFAULT 0 CHECK(retryable IN (0,1)),
    fingerprint TEXT NOT NULL,
    message TEXT NOT NULL,
    details_json TEXT NOT NULL DEFAULT '{}',
    resolved_at_ms INTEGER
) STRICT;

CREATE INDEX idx_serial_raw_port_time ON serial_raw_chunks(port_uid, captured_at_ns DESC, io_sequence DESC);
CREATE INDEX idx_serial_raw_batch ON serial_raw_chunks(batch_uid, record_seq);
CREATE INDEX idx_serial_decoded_chunk ON serial_decoded_frames(chunk_uid, byte_offset);
CREATE INDEX idx_serial_logs_time ON serial_logs(ts_ms DESC, id DESC);
CREATE INDEX idx_serial_errors_code_time ON serial_errors(error_code, occurred_at_ms DESC);
CREATE INDEX idx_modbus_logs_level_time ON modbus_logs(level, ts_ms DESC, id DESC);
CREATE INDEX idx_modbus_logs_category_time ON modbus_logs(category, ts_ms DESC, id DESC);
CREATE INDEX idx_modbus_logs_session_time ON modbus_logs(session_uid, ts_ms DESC, id DESC) WHERE session_uid != '';
CREATE INDEX idx_modbus_logs_request_time ON modbus_logs(request_uid, ts_ms DESC, id DESC) WHERE request_uid != '';
CREATE INDEX idx_modbus_errors_fingerprint_time ON modbus_errors(fingerprint, occurred_at_ms DESC);
CREATE INDEX idx_opcua_logs_level_time ON opcua_logs(level, ts_ms DESC, id DESC);
CREATE INDEX idx_opcua_logs_category_time ON opcua_logs(category, ts_ms DESC, id DESC);
CREATE INDEX idx_opcua_logs_session_time ON opcua_logs(session_uid, ts_ms DESC, id DESC) WHERE session_uid != '';
CREATE INDEX idx_opcua_logs_request_time ON opcua_logs(request_id, ts_ms DESC, id DESC) WHERE request_id IS NOT NULL;
CREATE INDEX idx_opcua_errors_fingerprint_time ON opcua_errors(fingerprint, occurred_at_ms DESC);
CREATE INDEX idx_s7_logs_level_time ON s7_logs(level, ts_ms DESC, id DESC);
CREATE INDEX idx_s7_logs_category_time ON s7_logs(category, ts_ms DESC, id DESC);
CREATE INDEX idx_s7_logs_session_time ON s7_logs(session_uid, ts_ms DESC, id DESC) WHERE session_uid != '';
CREATE INDEX idx_s7_logs_request_time ON s7_logs(request_uid, ts_ms DESC, id DESC) WHERE request_uid != '';
CREATE INDEX idx_s7_errors_fingerprint_time ON s7_errors(fingerprint, occurred_at_ms DESC);
CREATE INDEX idx_serial_logs_level_time ON serial_logs(level, ts_ms DESC, id DESC);
CREATE INDEX idx_serial_logs_category_time ON serial_logs(category, ts_ms DESC, id DESC);
CREATE INDEX idx_serial_logs_session_time ON serial_logs(session_uid, ts_ms DESC, id DESC) WHERE session_uid != '';
CREATE INDEX idx_serial_logs_transaction_time ON serial_logs(transaction_uid, ts_ms DESC, id DESC) WHERE transaction_uid != '';
CREATE INDEX idx_serial_errors_fingerprint_time ON serial_errors(fingerprint, occurred_at_ms DESC);
```

### 10.8 TCP 网络层抓包索引

Modbus TCP、OPC UA、S7 软件可按用户授权和平台能力启用系统网络抓包。每个软件使用独立的 PCAPNG 文件清单和 TCP packet 索引表，原始 PCAPNG 文件不得被协议解析器重写。PCAPNG 不属于 `.mbraw/.uacap/.s7raw/.seraw` 的 EVR1 协议原始段文件，也不得进入 `*_write_batches`；第 10.3 节 `*_capture_files` 仅登记协议原始段文件，TCP packet 表必须引用各自的 `*_pcap_files`。PCAPNG 文件清单独立于 EVR1 批次表；其标准 block 扫描、哈希核验和 Volume 归档/恢复按第十四节执行。至少记录时间戳、接口、源/目标地址和端口、TCP Flags、Seq/Ack、Window、捕获长度、线上原始长度、文件偏移和抓包丢失统计。CommBox 的串口数据不使用此表；若 VirtualCOM 的某个明确网络桥接模式需要抓包，应作为独立网络桥接捕获类型，不替代串口原始字节记录。

TCP 网络包和应用层帧不能一一假定对应。TCP 可能分段、合并、重传；应用层帧必须在流重组后按协议边界识别。SYN、SYN-ACK、ACK、FIN、RST、重传、Duplicate ACK、Zero Window、Keepalive 等网络事件需要保留实际抓包证据；若只有 socket API 级别信息而没有系统抓包权限，应标记为 socket telemetry，不得伪称捕获到了原始 TCP 包。

### 10.9 日志表、错误码与公共内核边界

四个软件分别使用 `modbus_logs/modbus_errors`、`opcua_logs/opcua_errors`、`s7_logs/s7_errors`、`serial_logs/serial_errors`。各表采用相同的时间、级别、设备、会话、请求关联等基础元数据，但额外字段按协议定制。公共 `events` 继续用于软件生命周期、卷切换、恢复和跨模块系统事件，不再作为四种协议原始帧的替代表。

日志级别统一为 TRACE=5、DEBUG=10、INFO=20、WARN=30、ERROR=40、FATAL=50。协议错误码必须稳定且有版本化字典；每条错误可关联 `request_uid`、原始帧 UID、网络抓包 UID 和故障窗口。相同错误可以聚合展示，但明细记录不得因聚合而删除。

日志/错误分类至少包括：

- Modbus：CONNECTION、TCP、REQUEST、RESPONSE、TIMEOUT、EXCEPTION、CRC、DECODE、CONTROL、CAPTURE。
- OPC UA：ENDPOINT、TCP、CHANNEL、SESSION、NODE、SUBSCRIPTION、PUBLISH、SERVICE、STATUS、SECURITY、RECONNECT、CAPTURE。
- S7：TCP、COTP、PDU、READ、WRITE、ADDRESS、DECODE、TIMEOUT、PLC_ERROR、RECONNECT、CAPTURE。
- CommBox：PORT、CONFIG、TX、RX、FRAME、CRC、PARSE、TIMEOUT、VIRTUALCOM、CAPTURE；网络桥接另记 NETWORK_BRIDGE。

公共存储错误码至少包括 `STORAGE_WRITE_FAILED`、`STORAGE_COMMIT_UNKNOWN`、`STORAGE_DISK_FULL`、`STORAGE_QUEUE_FULL`、`STORAGE_SPOOL_FAILED`、`STORAGE_ROTATE_FAILED`、`STORAGE_RECOVERY_FAILED` 和 `STORAGE_INTEGRITY_FAILED`。

### 10.10 捕获模式与数据保留

- OFF：关闭原始报文捕获，仅保留必要运行日志和统计。
- METADATA：只记录协议元数据，不保存原始字节。
- RING：有限环形缓冲，按容量覆盖最旧的未冻结数据，并记录覆盖区间。
- ERROR_AUTO：错误触发冻结故障前后窗口；建议默认前 30 秒、后 10 秒，可配置。
- MANUAL_FULL：用户手动启动全量捕获，必须有时长、文件大小和磁盘预算上限。

原始证据一旦进入已冻结的故障窗口或已发布的诊断包，不允许环形缓冲覆盖。文件发布前先写临时文件、同步、校验，再原子改名并登记。磁盘不足时停止低优先级捕获、明确记录 Capture Gap 和原因；不得静默声称完整捕获。

### 10.11 数据安全与诊断包

默认对密码、Token、私钥、认证头和敏感应用数据脱敏。原始网络包和协议报文可能包含敏感数据，导出必须由用户明确选择范围，并在清单中标注是否包含原始载荷。对 OPC UA 加密消息保留原始密文和可获得的安全元数据，不收集私钥。诊断包应包含软件名称/版本、协议配置摘要、时间范围、日志、错误、原始报文文件、可选 PCAPNG、解析器版本、文件大小和 SHA-256 清单。

## 十一、专属日志与原始报文验收

以下测试适用于四个软件的单独测试和四软件联合测试；目标负载沿用 Large：每软件 100 台设备、100ms 周期。点位数按真实设备配置测量，测试报告必须同时给出设备周期数和实际报文/点位记录数，不能混为一个吞吐指标。

| 编号 | 测试 | 通过条件 |
| --- | --- | --- |
| EVD-01 | 原始字节往返校验 | 保存前后字节逐字节一致，长度和 SHA-256 一致 |
| EVD-02 | 解析器故障 | 解析失败、版本升级或重新解析不修改原始证据 |
| EVD-03 | TX/RX | 方向、时间戳、设备、会话及请求关联正确 |
| EVD-04 | 设备异常响应 | 原始异常帧完整保留，异常码解析可追溯到原始帧 |
| EVD-05 | TCP 握手/关闭 | 在启用系统抓包时保留实际 SYN/SYN-ACK/ACK/FIN/RST 包；未启用时只报告 socket 状态 |
| EVD-06 | TCP 分段/重传 | PCAPNG 保留原始包；流重组结果正确，重传不被误当成新的应用请求 |
| EVD-07 | 串口粘包/拆包 | 原始 I/O 块不变，派生帧偏移和长度正确 |
| EVD-08 | 自动抓包窗口 | 触发前后窗口完整，冻结数据不被环形缓冲覆盖 |
| EVD-09 | 文件损坏 | SHA-256/CRC 校验发现损坏并隔离，不静默导入 |
| EVD-10 | 高负载并行 | 原始捕获不等待 SQLite；捕获队列满时有明确 Gap/拒收计数，不影响采集线程 |
| EVD-11 | 导出与恢复 | 诊断包清单、文件哈希、原始字节和 SQLite 索引可互相核对 |
| EVD-12 | 脱敏 | 默认导出不包含密码、Token、私钥及未授权原始载荷 |

发布门槛：四个软件各自的原始报文格式说明、日志分类和错误码字典齐全；对应原始数据保存/读取测试通过；PCAPNG 或串口原始文件能够独立校验；故障窗口和诊断包测试通过。未实现或未测试的能力必须标记为待实现/待验证，不得在发布说明中声称已经支持。

## 十二、配套日志与报文设计报告

本节配套文件为《工业调试软件日志与原始报文设计报告-v1.0.2.md》。两份报告的职责如下：

- 本报告负责 SQLite v1.6.0 存储内核、数据表、索引、文件偏移、切卷、恢复和数据库级验收。
- 配套报告负责四个软件的日志分类、协议原始格式、错误码、TCP/串口捕获、GUI 分析和故障诊断流程。
- 两份报告均为设计规范，不代表仓库代码已经实施，也不代表压力测试已经通过。

## 十三、P0-01 修订：原始段文件与 SQLite 索引一致性协议（r2 强制）

本节优先级高于本报告中较早版本对原始文件写入顺序的简略描述。原始文件与 SQLite 不存在跨资源原子事务，因此不声称二者可由一个 COMMIT 同时提交；采用“原始段文件先持久化、SQLite 后建立索引、启动扫描可恢复”的顺序协议。

### 13.1 数据状态与确认语义

| 状态 | 含义 | 是否可宣称持久化 || --- | --- | --- |
| `QUEUED` | 已进入进程内有界队列 | 否；进程崩溃可能丢失 |
| `FILE_SYNCED` | 原始记录已追加且文件 `Sync()` 成功 | 原始字节已请求持久化；索引可能尚未提交 |
| `INDEXED` | 原始文件已同步，SQLite 批次和原始索引事务已提交 | 是；可按索引定位 |
| `VERIFIED` | 文件记录、索引、长度和校验值完成交叉验证 | 是；完整性已核验 |
| `GAP/QUARANTINED` | 捕获缺口、尾部不完整或证据不一致 | 否；必须显示原因，不得静默忽略 |

`Enqueue` 成功只代表 `QUEUED`，不能向 GUI 或调用方报告“已保存”。只有达到 `INDEXED` 才能报告“已持久化并可查询”；达到 `VERIFIED` 才能报告“完整性已验证”。如果采集线程不能等待落盘，则通过状态回调/队列统计异步告知持久化结果，不阻塞协议采集线程。队列满时记录 `CAPTURE_GAP` 和拒收数量。

### 13.2 段文件必须可自描述扫描

旧版段文件说明只把记录边界交给 SQLite 的 `file_offset + raw_len`，当 SQLite 索引丢失时无法从文件独立重建索引。r2.1 明确采用：产品专属文件头 + 自描述记录封装 + 原始 payload。封装是存储容器元数据，不改变 payload 的任何一个字节；四个软件仍使用各自 magic、扩展名和协议原始格式。

产品文件头固定 72 字节，采用 little-endian。所有整数按 little-endian 编码；文件头和 EVR1 中的 UUID 字段均使用 RFC 4122 canonical 16-byte 顺序（不使用 Go/Windows GUID 混合端序），SQLite 中以小写标准 UUID 文本形式保存。`product_id` 为规范固定分配的无符号 64 位整数：Modbus=1、OPC UA=2、S7=3、Serial=4：

| 字段 | 长度 | 说明 |
| --- | ---: | --- |
| product_magic | 8 | `MBRAW\\0\\0\\0`、`UACAP\\0\\0\\0`、`S7RAW\\0\\0\\0`、`SERAW\\0\\0\\0` 之一 |
| format_version | 2 | 文件格式版本 |
| header_length | 2 | 固定 72 |
| product_id | 8 | 产品标识 |
| volume_uid | 16 | 分卷 UUID |
| file_uid | 16 | 段文件 UUID |
| created_at_ms | 8 | UTC Unix 毫秒 |
| flags | 4 | 文件能力标志 |
| reserved | 4 | 必须写 0 |
| header_crc32c | 4 | 对前 68 字节计算 CRC32C |

每条记录使用固定 88 字节 `EVR1` 存储封装头、原始 payload 和 12 字节尾标记。封装头字段依次为：magic(4)、version(2)、header_len(2)、batch_uid(16)、capture_uid(16)、record_seq(8)、batch_record_index(4)、batch_record_count(4)、captured_at_ns(8)、direction(1)、flags(1)、reserved(6)、payload_len(8)、payload_crc32c(4)、header_crc32c(4)。头部 CRC32C 覆盖前 84 字节。随后原样写入 `payload_len` 字节，最后写入 `record_total_len`（8 字节 little-endian）和 `ENDR`（4 字节）。

- `capture_uid` 在捕获边界生成，重试时保持不变；不能在重试时生成新 UID。它在 SQLite 中分别映射为 `modbus_raw_frames.frame_uid`、`opcua_raw_chunks.chunk_uid`、`s7_raw_packets.packet_uid`、`serial_raw_chunks.chunk_uid`；同一逻辑捕获记录不得在不同表中重新生成 UID。
- `batch_uid` 在段文件写入器组批时生成；同批记录共享 UID。
- `record_seq` 在单个段文件内严格递增，从 1 开始，不复用。
- `file_offset` 指向原始 payload 第一个字节；`record_offset` 指向 `EVR1` 封装头；`record_len` 是封装头、payload 和尾标记总长度，固定为 raw_len + 100；file_offset = record_offset + 88。文件头占用前 72 字节，因此首条记录 `record_offset=72`、`file_offset=160`；后续记录按 record_len 连续递增，禁止空洞、覆盖和偏移复用。原始索引主键（frame_uid/chunk_uid/packet_uid）就是该记录的稳定 capture_uid。
- `raw_len` 等于 `payload_len`；SQLite `sha256` 统一表示原始 payload 的 SHA-256（64 位小写十六进制）；`batch_sha256` 表示该批完整 EVR1 序列化记录按 record_seq 顺序拼接后的 SHA-256。HEX/ASCII 展示、解析结果和脱敏副本均不得写回原始 payload。
- `batch_record_index` 从 0 开始；`batch_record_count` 表示组批时预期记录数，用于恢复时识别不完整批次。`direction` 字节固定为 1=TX、2=RX、3=SYS；未定义的 flags/reserved 位必须为 0，未来扩展只能通过格式版本升级。
- `captured_at_ns` 是有符号 64 位 UTC Unix 纳秒，也是四套原始索引表的权威时间字段；需要毫秒显示时由查询层计算 `floor(captured_at_ns/1,000,000)`，不在原始索引表重复存储一个可能失配的毫秒列，也不得用毫秒值反推纳秒。尾部 `record_total_len` 是完整记录长度（88 + payload_len + 12），即 raw_len + 100。

PCAPNG 保持标准 PCAPNG block 格式，不套用 `EVR1`，不改写原始 packet bytes。恢复器按 Section Header Block、Interface Description Block、Enhanced Packet Block 等标准 block 边界扫描并校验；索引通过 file_uid、block offset、block length、timestamp 和 packet hash 重建。若实现使用自定义 option，必须符合 PCAPNG 规范并记录 option 版本；不能依赖 Wireshark 不认识的私有字段才能读取原始包。PCAPNG 中无法恢复的应用层关联元数据必须登记为恢复缺口。

### 13.3 唯一允许的写入顺序

1. **捕获入队**：在 socket/串口/协议栈捕获边界生成稳定 `capture_uid`，复制原始字节到有界队列；此时状态仅为 `QUEUED`。
2. **追加原始段**：单个文件写入器分配 `record_seq` 和 `batch_uid`，顺序写入记录封装头、原始 payload、尾标记。禁止覆盖已有偏移。
3. **文件同步**：一批写完后调用文件 `Sync()`；成功后更新内存中的 `durable_end_offset`。失败则停止该段继续写入、保留文件并报告 `FILE_SYNC_FAILED`，不能先写 SQLite 索引。
4. **SQLite 索引事务**：在一个事务中插入对应产品的 `*_write_batches` 行、该批所有专属原始索引行，并更新 `*_capture_files.size_bytes/durable_size_bytes/indexed_size_bytes/record_count/next_record_seq/last_synced_at_ms`。事务使用 `synchronous=FULL`；所有行成功后一次 COMMIT。
5. **确认持久化**：只有文件同步和 SQLite COMMIT 都成功后，才将批次状态报告为 `INDEXED`。文件同步成功但 SQLite 失败或 COMMIT 结果不确定时，原始文件仍是待索引证据，不得删除或覆盖；立即冻结该段，禁止继续向该段追加后续批次，直到对账完成。不得让后续批次越过未索引批次推进 `indexed_size_bytes`。采集线程仍只做有界非阻塞入队；队列达到上限时必须生成明确 GAP/拒收计数，不得无限增长或阻塞协议采集。
6. **文件封存**：停止追加后再次 `Sync()`，关闭文件，计算整文件 SHA-256，原子重命名为封存名称并同步父目录；随后在 SQLite 事务中更新状态为 SEALED/VERIFIED。若重命名后、数据库更新前崩溃，启动恢复根据文件头和哈希核对后补记状态。

SQLite 证据索引连接必须启用并验证 `PRAGMA synchronous=FULL`。其他非证据数据是否使用 NORMAL 由独立性能配置决定；不得把 NORMAL 的掉电耐久语义套用到原始证据索引。文件系统必须是经测试的本地文件系统；网络盘、同步盘、FUSE 和不保证 flush/rename 语义的存储不纳入“掉电持久化”保证范围。

### 13.4 批次索引 DDL 与约束

四个软件各自的数据库分别创建对应批次表：`modbus_write_batches`、`opcua_write_batches`、`s7_write_batches`、`serial_write_batches`。表结构相同，`file_id` 外键分别指向各自的 `*_capture_files`。批次行和原始索引行必须在同一 SQLite 事务中提交。

本报告第 10.4–10.7 节的原始索引表必须包含：`batch_uid`、`record_seq`、`record_offset`、`record_len`、`payload_crc32c`。`batch_uid + file_id` 组合外键指向对应 `*_write_batches`；`UNIQUE(file_id, record_seq)` 防止同一段文件序号重复。第 10.3 节每个 `*_capture_files` 增加 `format_version`、`durable_size_bytes`、`indexed_size_bytes`、`next_record_seq`、`last_synced_at_ms` 和 `sealed_at_ms`。`status` 统一编码：0 ACTIVE、1 SEALING、2 SEALED、3 VERIFIED、4 QUARANTINED。`size_bytes` 是最近一次观测并在索引事务中登记的文件实际长度；`durable_size_bytes` 是已成功 Sync 的连续文件前缀末端；`indexed_size_bytes` 是已在 SQLite 建立完整索引的连续文件前缀末端，必须满足 `indexed_size_bytes <= durable_size_bytes <= size_bytes`。`record_count` 只统计已建立索引的记录；`next_record_seq` 是该段下一个未分配序号。`file_offset = record_offset + 88`，`record_len = raw_len + 100`。批次 `start_offset` 是首条记录的 `record_offset`，`end_offset` 是最后一条记录结束位置（exclusive）；`payload_bytes` 是本批所有 raw_len 之和。应用层必须验证 `end_offset-start_offset` 等于本批 record_len 总和，并验证序号、偏移连续。

四张批次表的完整 DDL 已随第 10.7 节的 Evidence 批次与完整性表一并给出（`modbus_write_batches`、`opcua_write_batches`、`s7_write_batches`、`serial_write_batches`）。每个软件数据库只创建本产品对应的一张批次表，不得重复执行。

`batch_sha256` 是批次内按 record_seq 升序拼接的完整序列化记录字节（88 字节 EVR1 头 + 原始 payload + 12 字节尾标记）的 SHA-256。`indexed_at_ms` 是事务提交前写入的提交尝试时间，不得解释为 SQLite 返回 COMMIT 成功的精确时刻。

### 13.5 崩溃恢复和对账规则

启动时先取得独占恢复锁，禁止同一分卷同时被写入器修改；逐个扫描段文件：

1. 验证产品文件头 magic、版本、header_length 和 header CRC32C。
2. 从上一个有效 `record_offset` 顺序扫描 `EVR1` 记录；验证头 CRC、payload 长度、payload CRC32C、尾部 `record_total_len` 和 `ENDR`。
3. 对扫描到的有效记录重新执行文件 `Sync()`，确认恢复后文件内容持久化，再建立或修复 SQLite 索引。
4. 文件中有完整记录而 SQLite 无对应索引：按原 `capture_uid/batch_uid/record_seq` 重建索引；不得生成新的 capture_uid。
5. SQLite 有索引但文件不存在、偏移越界、长度不符或 SHA-256 不一致：登记 `evidence_integrity_issues`，将文件/索引标记为 QUARANTINED，不删除、不伪造原始数据。
6. 文件尾部记录不完整或 CRC 错误：保留原文件和坏尾部字节，登记 `TRUNCATED_TAIL` 或校验错误；可将尾部复制到独立 quarantine 文件，但不得先截断原始文件。该段禁止继续追加，创建新段继续采集。
7. 同一 capture_uid 出现相同 hash 的重复索引：按唯一 UID 对账，只保留一个逻辑索引并记录重复情况；同一 UID 对应不同 hash：判为证据冲突，隔离，不自动选择一份覆盖另一份。
8. 一个批次记录数少于 `batch_record_count`：将已校验的完整记录标为 `RECOVERED_PARTIAL`，记录预期数、恢复数和缺失序号，产生 Capture Gap；不得把部分批次报告为完整提交。
9. SQLite COMMIT 结果不确定：重新打开数据库，按 `batch_uid` 和所有 `capture_uid` 查询。全部存在且字段/hash 一致则认定已提交；全部不存在则可幂等重建；部分存在或内容不一致则隔离并上报完整性错误。禁止盲目重放。
10. 恢复结束后运行 `PRAGMA quick_check`、`PRAGMA foreign_key_check`，并核对文件有效记录数、SQLite 索引数、批次记录数和字节总数；不一致时不得标记 VERIFIED。
11. 若运行期间文件 Sync 成功但索引事务失败/结果不确定，该段立即进入内存态 `INDEX_PENDING` 并停止追加。恢复器完成该段对账后才允许重新激活；若无法对账则保持 QUARANTINED。只有新段登记成功后才允许切换到新段；数据库不可用时不得假设新段已登记，有界队列耗尽后报告 GAP。

### 13.6 文件创建、同步和平台边界

新段文件使用同目录临时名并独占创建；写入文件头后 `Sync()`，再原子改名为活动文件名并同步父目录，最后登记 SQLite 文件索引。崩溃后发现有效文件头但数据库无登记时，先扫描和核验，再登记为 RECOVERED；不符合格式的文件移入隔离区但保留原件。文件重命名必须发生在同一文件系统。POSIX 平台同步父目录；Windows 采用平台对应的 FlushFileBuffers/原子重命名实现并单独执行掉电恢复测试，不以跨平台 API 调用成功代替实际验收。

### 13.7 必须新增的故障注入验收

| 编号 | 故障点 | 验收条件 |
| --- | --- | --- |
| CONS-01 | 写入记录头后强制退出 | 不生成虚假索引；坏尾部可定位并保留 |
| CONS-02 | 写入 payload 中途强制退出 | CRC/长度检查发现截断；原文件不被静默截断 |
| CONS-03 | 完整记录写完、File.Sync 前退出 | 重启扫描；只把实际校验通过并重新 Sync 的记录纳入恢复索引，同时标记恢复来源 |
| CONS-04 | File.Sync 成功、SQLite 事务前退出 | 从自描述段文件重建全部原始索引 |
| CONS-05 | SQLite 事务提交过程中退出 | 按 batch_uid/capture_uid 对账；不重复、不静默丢失 |
| CONS-06 | SQLite 提交成功后进程退出 | 文件和索引完全一致，重启不重复插入 |
| CONS-07 | 原始文件被截断/单字节篡改 | CRC/SHA 检测并隔离，原件保留 |
| CONS-08 | SQLite 索引删除或文件缺失 | 分别检测孤儿文件和悬空索引，生成完整性问题记录 |
| CONS-09 | 段文件创建/重命名期间退出 | 只允许恢复成 ACTIVE、RECOVERED 或 QUARANTINED 明确状态 |
| CONS-10 | Windows/Linux 强制断电模拟 | 按目标文件系统验证 Sync、目录项和重命名耐久性，不以普通进程退出替代掉电测试 |

本节完成仅代表 P0-01 设计修订与文档级 DDL 校验；尚未代表代码实现、真实掉电耐久或跨平台文件系统验收通过。`evidence_integrity_issues` 是恢复/校验问题账本，必须追加写入，不得因问题被人工确认而删除；确认后更新状态和处理说明。完整 Volume 归档及恢复要求见第十四节 P0-02；本节的 P0-01 修订不得改变该归档契约。



## 十四、P0-02 修订：完整 Volume 归档与恢复（r2 强制）

**归档单位是一个完整 Volume，不是单独的 `index.sqlite`。** 每个软件独立数据库对应独立 Volume；归档必须包含该 Volume 的 SQLite 一致性快照、该软件全部 `.mbraw/.uacap/.s7raw/.seraw` 段文件、该软件启用的 PCAPNG 文件、manifest 和 checksums。不能把四个软件混成一个业务数据库，也不能只压缩 SQLite 而遗漏原始证据段。

### 14.1 Volume 归档目录

```text
volume_<volume_uid>/
├── index.sqlite
├── raw/
│   ├── protocol/       # 当前软件自己的原始段文件
│   └── pcapng/         # 仅 TCP 软件且已启用系统抓包时存在
├── manifest.json
└── checksums.sha256
```

`manifest.json` 至少包含：manifest_version、product_id、volume_uid、schema_version、app_version、created_at、sealed_at、数据库文件名/大小/SHA-256、数据库 `integrity_check` 和 `foreign_key_check` 结果、所有原始段文件的 file_uid/格式版本/相对路径/大小/record_count/durable_size_bytes/indexed_size_bytes/SHA-256/首末时间、PCAPNG 文件清单、批次数与批次状态、捕获窗口 UID、Capture Gap 统计、解析器版本及脱敏标记。所有路径必须是相对路径，恢复时拒绝 `..`、绝对路径、符号链接逃逸和重复路径。

`checksums.sha256` 对 manifest 和归档内每个文件逐一校验；归档本身另计算 archive_sha256。清单中的哈希与归档外部登记哈希必须一致。

### 14.2 归档生成顺序

1. 将 Volume 标记为 SEALING，停止向该卷接收新批次；新采集切换到已初始化并验证的新活动卷。
2. 等待旧卷写事务结束、捕获写入器完成当前批次、所有段文件 Sync 并关闭；对每个段文件验证 EVR1/PCAPNG 结构、记录数、批次范围、CRC32C 和 SHA-256。
3. 释放旧卷读池和读事务；执行 `wal_checkpoint(TRUNCATE)` 并检查 busy/log/checkpointed。若 busy 非零或检查点失败，保留数据库与 WAL 文件组，归档状态为 PENDING_CHECKPOINT，不得复制主库单文件。
4. 通过 SQLite Backup API 或在写入已停止的条件下 `VACUUM INTO` 创建独立 `index.sqlite` 快照；不得直接复制正在使用的主库文件。快照执行 `PRAGMA integrity_check`、`PRAGMA foreign_key_check`，并对 sessions/events/专属原始索引/批次表逐项计数核对。
5. 将数据库快照、所有关联原始段和 PCAPNG 放入同一 staging 目录；生成 manifest 与 checksums；流式压缩（gzip 为兼容默认，zstd 为可选），限制总大小、单文件大小和解压后总大小。
6. 关闭压缩流并 Sync 临时归档；从临时归档完整解压到验证目录，逐文件验证哈希、EVR1/PCAPNG 扫描、SQLite 完整性、外部文件索引偏移和批次计数。
7. 全部验证通过后，在同一文件系统原子发布归档文件及归档目录清单，并同步父目录；在活动数据库的归档目录表登记 VERIFIED。只有归档登记和恢复抽检成功后，源卷才进入可淘汰候选。
8. 源卷淘汰必须检查读者、诊断包、capture window 引用、归档保留策略和回滚策略；任何引用未释放或归档未 VERIFIED 均禁止删除。

### 14.3 归档索引表

```sql
CREATE TABLE volume_archives (
    archive_uid TEXT PRIMARY KEY,
    volume_uid TEXT NOT NULL,
    product_id TEXT NOT NULL CHECK(product_id IN ('modbus','opcua','s7','serial')),
    relative_path TEXT NOT NULL UNIQUE,
    compression TEXT NOT NULL CHECK(compression IN ('GZIP','ZSTD','NONE')),
    archive_size_bytes INTEGER NOT NULL CHECK(archive_size_bytes >= 0),
    archive_sha256 TEXT NOT NULL,
    manifest_sha256 TEXT NOT NULL,
    status TEXT NOT NULL CHECK(status IN ('BUILDING','PENDING_CHECKPOINT','VERIFIED','FAILED','QUARANTINED')),
    created_at_ms INTEGER NOT NULL,
    verified_at_ms INTEGER,
    retention_until_ms INTEGER
) STRICT;

CREATE TABLE volume_archive_items (
    archive_uid TEXT NOT NULL REFERENCES volume_archives(archive_uid) ON DELETE RESTRICT,
    relative_path TEXT NOT NULL,
    item_kind TEXT NOT NULL CHECK(item_kind IN ('SQLITE','RAW_SEGMENT','PCAPNG','MANIFEST','CHECKSUMS')),
    file_uid TEXT NOT NULL DEFAULT '',
    size_bytes INTEGER NOT NULL CHECK(size_bytes >= 0),
    sha256 TEXT NOT NULL CHECK(length(sha256) = 64),
    record_count INTEGER,
    PRIMARY KEY(archive_uid, relative_path)
) STRICT;

CREATE INDEX idx_volume_archives_volume_status
ON volume_archives(volume_uid, status, created_at_ms DESC);
```

### 14.4 恢复顺序

1. 先校验归档文件 SHA-256 和 manifest SHA-256，再安全解压到新建临时目录。
2. 拒绝路径穿越、符号链接、重复文件名、超出声明/配置上限的解压大小和异常压缩比。
3. 校验所有文件大小及 SHA-256；扫描每个 EVR1 段的文件头、记录头、CRC、尾标记、record_seq 连续性和 batch_uid 范围；PCAPNG 按标准 block 边界验证。
4. 只读打开 `index.sqlite`，执行 `integrity_check`、`foreign_key_check`，并对比文件索引、批次表、原始记录数、record_offset/file_offset 范围和 manifest。
5. 所有检查通过后原子发布恢复目录；失败则保留隔离目录和报告，不把部分恢复标记为成功。

### 14.5 保留与空间预算

归档数量默认最近 10 个 VERIFIED Volume，解压缓存默认最近 3 个；两者独立配置。空间预算必须同时计入活动 SQLite、WAL/SHM、待封存 SQLite、原始段、PCAPNG、归档 staging、压缩临时文件、解压缓存和冻结故障窗口。只有 VERIFIED 归档且无读者/窗口/诊断包引用的源卷才可删除。磁盘不足时停止低优先级 MANUAL_FULL/RING 捕获并产生 Capture Gap；不得先删未验证源卷腾空间。

## 十五、P1 修订：捕获窗口、TCP 索引和协议关联模型

### 15.1 捕获任务、故障窗口与 Capture Gap

```sql
CREATE TABLE capture_runs (
    capture_run_uid TEXT PRIMARY KEY,
    product_id TEXT NOT NULL CHECK(product_id IN ('modbus','opcua','s7','serial')),
    source_type TEXT NOT NULL CHECK(source_type IN ('APP_PROTOCOL','OS_PACKET','SERIAL_IO','VIRTUALCOM_BRIDGE')),
    capture_mode TEXT NOT NULL CHECK(capture_mode IN ('OFF','METADATA','RING','ERROR_AUTO','MANUAL_FULL')),
    target_kind TEXT NOT NULL DEFAULT '',
    target_uid TEXT NOT NULL DEFAULT '',
    session_uid TEXT NOT NULL DEFAULT '',
    started_at_ms INTEGER NOT NULL,
    ended_at_ms INTEGER,
    status TEXT NOT NULL CHECK(status IN ('CREATED','RUNNING','STOPPED','FAILED','PARTIAL')),
    captured_records INTEGER NOT NULL DEFAULT 0,
    captured_bytes INTEGER NOT NULL DEFAULT 0,
    dropped_records INTEGER NOT NULL DEFAULT 0,
    dropped_bytes INTEGER NOT NULL DEFAULT 0,
    config_json TEXT NOT NULL DEFAULT '{}'
) STRICT;

CREATE TABLE capture_windows (
    window_uid TEXT PRIMARY KEY,
    capture_run_uid TEXT NOT NULL REFERENCES capture_runs(capture_run_uid),
    trigger_error_uid TEXT NOT NULL DEFAULT '',
    trigger_code TEXT NOT NULL DEFAULT '',
    trigger_at_ms INTEGER NOT NULL,
    window_start_ms INTEGER NOT NULL,
    window_end_ms INTEGER,
    pre_window_ms INTEGER NOT NULL CHECK(pre_window_ms >= 0),
    post_window_ms INTEGER NOT NULL CHECK(post_window_ms >= 0),
    status TEXT NOT NULL CHECK(status IN ('COLLECTING_POST_WINDOW','FROZEN','EXPORTED','INCOMPLETE')),
    created_at_ms INTEGER NOT NULL,
    completed_at_ms INTEGER
) STRICT;

CREATE TABLE capture_window_files (
    window_uid TEXT NOT NULL REFERENCES capture_windows(window_uid) ON DELETE RESTRICT,
    file_uid TEXT NOT NULL,
    first_record_offset INTEGER NOT NULL CHECK(first_record_offset >= 0),
    end_record_offset INTEGER NOT NULL CHECK(end_record_offset >= first_record_offset),
    PRIMARY KEY(window_uid, file_uid, first_record_offset)
) STRICT;

CREATE TABLE capture_gaps (
    gap_uid TEXT PRIMARY KEY,
    capture_run_uid TEXT NOT NULL REFERENCES capture_runs(capture_run_uid),
    started_at_ms INTEGER NOT NULL,
    ended_at_ms INTEGER,
    reason TEXT NOT NULL CHECK(reason IN ('QUEUE_FULL','BYTE_LIMIT','RING_OVERWRITE','OS_CAPTURE_DROP','DISK_FULL','FILE_IO_ERROR','PROCESS_CRASH','PACKET_TRUNCATED','UNKNOWN')),
    dropped_records INTEGER NOT NULL DEFAULT 0,
    dropped_bytes INTEGER NOT NULL DEFAULT 0,
    details_json TEXT NOT NULL DEFAULT '{}'
) STRICT;

CREATE INDEX idx_capture_runs_target_time ON capture_runs(target_kind, target_uid, started_at_ms DESC) WHERE target_uid != '';
CREATE INDEX idx_capture_windows_run_time ON capture_windows(capture_run_uid, trigger_at_ms DESC);
CREATE INDEX idx_capture_gaps_run_time ON capture_gaps(capture_run_uid, started_at_ms DESC);
```

RING/ERROR_AUTO 前置缓存必须是有界磁盘段环形缓冲，不只依赖内存。默认前 30 秒、后 10 秒；窗口引用的文件段由 `capture_window_files` 固定。多个窗口重叠时，任一活动窗口或保留期内诊断包引用的段都不可覆盖。队列满时捕获线程只增加原子 Gap 计数，恢复后补录 capture_gaps；SQLite 不可用时先写独立 emergency JSONL 聚合缺口。无法保存完整窗口必须标记 INCOMPLETE。

### 15.2 TCP 连接与网络包索引（每个 TCP 软件独立建表）

系统抓包数据与 socket telemetry 必须分开。只有 OS packet capture 实际捕获到的包才进入 `*_tcp_packets`；connect timeout、connection refused 等仅由 socket API 观察到的状态写入专属日志，不伪称抓到了 SYN/RST。TCP 四元组重用或重连必须生成新 connection_uid。PCAPNG 原文件保持标准 block，不被解析器改写；`file_offset` 指向 PCAPNG packet block。

```sql
-- PCAPNG 独立文件清单：不使用 EVR1，也不关联 *_write_batches。
CREATE TABLE modbus_pcap_files (
    id INTEGER PRIMARY KEY,
    file_uid TEXT NOT NULL UNIQUE,
    volume_uid TEXT NOT NULL,
    format TEXT NOT NULL DEFAULT 'PCAPNG' CHECK(format = 'PCAPNG'),
    relative_path TEXT NOT NULL UNIQUE,
    file_seq INTEGER NOT NULL UNIQUE,
    first_ts_ns INTEGER,
    last_ts_ns INTEGER,
    packet_count INTEGER NOT NULL DEFAULT 0 CHECK(packet_count >= 0),
    size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(size_bytes >= 0),
    sha256 TEXT CHECK(sha256 IS NULL OR length(sha256) = 64),
    status INTEGER NOT NULL DEFAULT 0 CHECK(status BETWEEN 0 AND 4),
    durable_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(durable_size_bytes >= 0),
    indexed_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(indexed_size_bytes >= 0),
    last_synced_at_ns INTEGER,
    sealed_at_ns INTEGER,
    CHECK(indexed_size_bytes <= durable_size_bytes),
    CHECK(durable_size_bytes <= size_bytes)
) STRICT;
CREATE TABLE opcua_pcap_files (
    id INTEGER PRIMARY KEY,
    file_uid TEXT NOT NULL UNIQUE,
    volume_uid TEXT NOT NULL,
    format TEXT NOT NULL DEFAULT 'PCAPNG' CHECK(format = 'PCAPNG'),
    relative_path TEXT NOT NULL UNIQUE,
    file_seq INTEGER NOT NULL UNIQUE,
    first_ts_ns INTEGER,
    last_ts_ns INTEGER,
    packet_count INTEGER NOT NULL DEFAULT 0 CHECK(packet_count >= 0),
    size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(size_bytes >= 0),
    sha256 TEXT CHECK(sha256 IS NULL OR length(sha256) = 64),
    status INTEGER NOT NULL DEFAULT 0 CHECK(status BETWEEN 0 AND 4),
    durable_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(durable_size_bytes >= 0),
    indexed_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(indexed_size_bytes >= 0),
    last_synced_at_ns INTEGER,
    sealed_at_ns INTEGER,
    CHECK(indexed_size_bytes <= durable_size_bytes),
    CHECK(durable_size_bytes <= size_bytes)
) STRICT;
CREATE TABLE s7_pcap_files (
    id INTEGER PRIMARY KEY,
    file_uid TEXT NOT NULL UNIQUE,
    volume_uid TEXT NOT NULL,
    format TEXT NOT NULL DEFAULT 'PCAPNG' CHECK(format = 'PCAPNG'),
    relative_path TEXT NOT NULL UNIQUE,
    file_seq INTEGER NOT NULL UNIQUE,
    first_ts_ns INTEGER,
    last_ts_ns INTEGER,
    packet_count INTEGER NOT NULL DEFAULT 0 CHECK(packet_count >= 0),
    size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(size_bytes >= 0),
    sha256 TEXT CHECK(sha256 IS NULL OR length(sha256) = 64),
    status INTEGER NOT NULL DEFAULT 0 CHECK(status BETWEEN 0 AND 4),
    durable_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(durable_size_bytes >= 0),
    indexed_size_bytes INTEGER NOT NULL DEFAULT 0 CHECK(indexed_size_bytes >= 0),
    last_synced_at_ns INTEGER,
    sealed_at_ns INTEGER,
    CHECK(indexed_size_bytes <= durable_size_bytes),
    CHECK(durable_size_bytes <= size_bytes)
) STRICT;

CREATE TABLE modbus_tcp_connections (
    connection_uid TEXT PRIMARY KEY, session_uid TEXT NOT NULL, device_uid TEXT NOT NULL,
    local_ip TEXT NOT NULL, remote_ip TEXT NOT NULL,
    local_port INTEGER NOT NULL CHECK(local_port BETWEEN 0 AND 65535),
    remote_port INTEGER NOT NULL CHECK(remote_port BETWEEN 0 AND 65535),
    started_at_ns INTEGER NOT NULL, ended_at_ns INTEGER,
    connect_result TEXT NOT NULL DEFAULT 'UNKNOWN', close_reason TEXT NOT NULL DEFAULT ''
) STRICT;
CREATE TABLE modbus_tcp_packets (
    packet_uid TEXT PRIMARY KEY,
    connection_uid TEXT NOT NULL REFERENCES modbus_tcp_connections(connection_uid),
    capture_run_uid TEXT NOT NULL REFERENCES capture_runs(capture_run_uid),
    packet_index INTEGER NOT NULL CHECK(packet_index >= 0), captured_at_ns INTEGER NOT NULL,
    interface_name TEXT NOT NULL DEFAULT '', src_ip TEXT NOT NULL, dst_ip TEXT NOT NULL,
    src_port INTEGER NOT NULL CHECK(src_port BETWEEN 0 AND 65535),
    dst_port INTEGER NOT NULL CHECK(dst_port BETWEEN 0 AND 65535),
    tcp_flags INTEGER NOT NULL CHECK(tcp_flags BETWEEN 0 AND 511),
    tcp_seq INTEGER CHECK(tcp_seq BETWEEN 0 AND 4294967295),
    tcp_ack INTEGER CHECK(tcp_ack BETWEEN 0 AND 4294967295),
    tcp_window INTEGER CHECK(tcp_window BETWEEN 0 AND 65535),
    captured_len INTEGER NOT NULL CHECK(captured_len >= 0),
    original_len INTEGER NOT NULL CHECK(original_len >= captured_len),
    file_id INTEGER NOT NULL REFERENCES modbus_pcap_files(id),
    file_offset INTEGER NOT NULL CHECK(file_offset >= 0),
    truncated INTEGER NOT NULL DEFAULT 0 CHECK(truncated IN (0,1)),
    retransmission INTEGER NOT NULL DEFAULT 0 CHECK(retransmission IN (0,1)),
    duplicate_ack INTEGER NOT NULL DEFAULT 0 CHECK(duplicate_ack IN (0,1)),
    zero_window INTEGER NOT NULL DEFAULT 0 CHECK(zero_window IN (0,1)),
    UNIQUE(file_id, packet_index)
) STRICT;

CREATE TABLE opcua_tcp_connections (
    connection_uid TEXT PRIMARY KEY, session_uid TEXT NOT NULL, endpoint_uid TEXT NOT NULL,
    local_ip TEXT NOT NULL, remote_ip TEXT NOT NULL,
    local_port INTEGER NOT NULL CHECK(local_port BETWEEN 0 AND 65535),
    remote_port INTEGER NOT NULL CHECK(remote_port BETWEEN 0 AND 65535),
    started_at_ns INTEGER NOT NULL, ended_at_ns INTEGER,
    connect_result TEXT NOT NULL DEFAULT 'UNKNOWN', close_reason TEXT NOT NULL DEFAULT ''
) STRICT;
CREATE TABLE opcua_tcp_packets (
    packet_uid TEXT PRIMARY KEY,
    connection_uid TEXT NOT NULL REFERENCES opcua_tcp_connections(connection_uid),
    capture_run_uid TEXT NOT NULL REFERENCES capture_runs(capture_run_uid),
    packet_index INTEGER NOT NULL CHECK(packet_index >= 0), captured_at_ns INTEGER NOT NULL,
    interface_name TEXT NOT NULL DEFAULT '', src_ip TEXT NOT NULL, dst_ip TEXT NOT NULL,
    src_port INTEGER NOT NULL CHECK(src_port BETWEEN 0 AND 65535),
    dst_port INTEGER NOT NULL CHECK(dst_port BETWEEN 0 AND 65535),
    tcp_flags INTEGER NOT NULL CHECK(tcp_flags BETWEEN 0 AND 511),
    tcp_seq INTEGER CHECK(tcp_seq BETWEEN 0 AND 4294967295),
    tcp_ack INTEGER CHECK(tcp_ack BETWEEN 0 AND 4294967295),
    tcp_window INTEGER CHECK(tcp_window BETWEEN 0 AND 65535),
    captured_len INTEGER NOT NULL CHECK(captured_len >= 0),
    original_len INTEGER NOT NULL CHECK(original_len >= captured_len),
    file_id INTEGER NOT NULL REFERENCES opcua_pcap_files(id),
    file_offset INTEGER NOT NULL CHECK(file_offset >= 0),
    truncated INTEGER NOT NULL DEFAULT 0 CHECK(truncated IN (0,1)),
    retransmission INTEGER NOT NULL DEFAULT 0 CHECK(retransmission IN (0,1)),
    duplicate_ack INTEGER NOT NULL DEFAULT 0 CHECK(duplicate_ack IN (0,1)),
    zero_window INTEGER NOT NULL DEFAULT 0 CHECK(zero_window IN (0,1)),
    UNIQUE(file_id, packet_index)
) STRICT;

CREATE TABLE s7_tcp_connections (
    connection_uid TEXT PRIMARY KEY, session_uid TEXT NOT NULL, plc_uid TEXT NOT NULL,
    local_ip TEXT NOT NULL, remote_ip TEXT NOT NULL,
    local_port INTEGER NOT NULL CHECK(local_port BETWEEN 0 AND 65535),
    remote_port INTEGER NOT NULL CHECK(remote_port BETWEEN 0 AND 65535),
    started_at_ns INTEGER NOT NULL, ended_at_ns INTEGER,
    connect_result TEXT NOT NULL DEFAULT 'UNKNOWN', close_reason TEXT NOT NULL DEFAULT ''
) STRICT;
CREATE TABLE s7_tcp_packets (
    packet_uid TEXT PRIMARY KEY,
    connection_uid TEXT NOT NULL REFERENCES s7_tcp_connections(connection_uid),
    capture_run_uid TEXT NOT NULL REFERENCES capture_runs(capture_run_uid),
    packet_index INTEGER NOT NULL CHECK(packet_index >= 0), captured_at_ns INTEGER NOT NULL,
    interface_name TEXT NOT NULL DEFAULT '', src_ip TEXT NOT NULL, dst_ip TEXT NOT NULL,
    src_port INTEGER NOT NULL CHECK(src_port BETWEEN 0 AND 65535),
    dst_port INTEGER NOT NULL CHECK(dst_port BETWEEN 0 AND 65535),
    tcp_flags INTEGER NOT NULL CHECK(tcp_flags BETWEEN 0 AND 511),
    tcp_seq INTEGER CHECK(tcp_seq BETWEEN 0 AND 4294967295),
    tcp_ack INTEGER CHECK(tcp_ack BETWEEN 0 AND 4294967295),
    tcp_window INTEGER CHECK(tcp_window BETWEEN 0 AND 65535),
    captured_len INTEGER NOT NULL CHECK(captured_len >= 0),
    original_len INTEGER NOT NULL CHECK(original_len >= captured_len),
    file_id INTEGER NOT NULL REFERENCES s7_pcap_files(id),
    file_offset INTEGER NOT NULL CHECK(file_offset >= 0),
    truncated INTEGER NOT NULL DEFAULT 0 CHECK(truncated IN (0,1)),
    retransmission INTEGER NOT NULL DEFAULT 0 CHECK(retransmission IN (0,1)),
    duplicate_ack INTEGER NOT NULL DEFAULT 0 CHECK(duplicate_ack IN (0,1)),
    zero_window INTEGER NOT NULL DEFAULT 0 CHECK(zero_window IN (0,1)),
    UNIQUE(file_id, packet_index)
) STRICT;

CREATE INDEX idx_modbus_tcp_conn_time ON modbus_tcp_packets(connection_uid, captured_at_ns, packet_index);
CREATE INDEX idx_opcua_tcp_conn_time ON opcua_tcp_packets(connection_uid, captured_at_ns, packet_index);
CREATE INDEX idx_s7_tcp_conn_time ON s7_tcp_packets(connection_uid, captured_at_ns, packet_index);
```

PCAPNG 中的原始时间分辨率和接口信息必须保留；SQLite `captured_at_ns` 用于统一检索。`captured_len < original_len` 必须同时设置 `truncated=1` 并产生 Capture Gap/Truncation 统计。TCP Seq/Ack 按无符号 32 位数存入 SQLite INTEGER。TCP 流重组必须保留原始 packet_uid 关联；乱序无法恢复、捕获起点不完整或缺字节时标记 stream_gap，不伪造完整应用帧。

### 15.3 请求/响应关联

- Modbus Transaction ID 只在单个 connection_uid 内有效；每次实际尝试使用独立 attempt_uid，重试通过 parent_request_uid/attempt_no 关联。
- S7 PDU Reference 只在连接范围内有效，匹配时同时核对 connection_uid、方向、ROSCTR 和时间窗口。
- OPC UA RequestId/SequenceNumber 必须结合 connection_uid、SecureChannelId、TokenId 和方向解释；多 Chunk 消息先重组为 message_uid，再生成一条 Service 解析结果。
- Serial 的 io_sequence 在 session_uid + port_uid + direction 范围内单调递增；协议帧使用 chunk_uid + byte_offset + frame_len 关联原始 I/O 块。

### 15.4 四软件事务表

```sql
CREATE TABLE modbus_transactions (
    attempt_uid TEXT PRIMARY KEY, parent_request_uid TEXT NOT NULL,
    connection_uid TEXT NOT NULL DEFAULT '', transaction_id INTEGER,
    unit_id INTEGER, function_code INTEGER, attempt_no INTEGER NOT NULL CHECK(attempt_no >= 0),
    request_frame_uid TEXT NOT NULL REFERENCES modbus_raw_frames(frame_uid),
    response_frame_uid TEXT REFERENCES modbus_raw_frames(frame_uid),
    started_at_ns INTEGER NOT NULL, completed_at_ns INTEGER,
    rtt_us INTEGER CHECK(rtt_us >= 0),
    status TEXT NOT NULL CHECK(status IN ('PENDING','SUCCESS','EXCEPTION','TIMEOUT','MISMATCH','CANCELLED')),
    UNIQUE(parent_request_uid, attempt_no)
) STRICT;

CREATE TABLE opcua_service_calls (
    call_uid TEXT PRIMARY KEY, connection_uid TEXT NOT NULL DEFAULT '',
    secure_channel_id INTEGER, token_id INTEGER, request_id INTEGER,
    request_message_uid TEXT NOT NULL REFERENCES opcua_reassembled_messages(message_uid),
    response_message_uid TEXT REFERENCES opcua_reassembled_messages(message_uid),
    service_name TEXT NOT NULL DEFAULT '', started_at_ns INTEGER NOT NULL,
    completed_at_ns INTEGER, rtt_us INTEGER CHECK(rtt_us >= 0),
    status TEXT NOT NULL CHECK(status IN ('PENDING','SUCCESS','SERVICE_FAULT','TIMEOUT','MISMATCH','CANCELLED'))
) STRICT;
CREATE UNIQUE INDEX idx_opcua_service_call_request
ON opcua_service_calls(connection_uid, secure_channel_id, token_id, request_id)
WHERE request_id IS NOT NULL;

CREATE TABLE s7_transactions (
    attempt_uid TEXT PRIMARY KEY, parent_request_uid TEXT NOT NULL,
    connection_uid TEXT NOT NULL, pdu_reference INTEGER NOT NULL,
    rosctr_request INTEGER,
    request_packet_uid TEXT NOT NULL REFERENCES s7_raw_packets(packet_uid),
    response_packet_uid TEXT REFERENCES s7_raw_packets(packet_uid),
    attempt_no INTEGER NOT NULL CHECK(attempt_no >= 0),
    started_at_ns INTEGER NOT NULL, completed_at_ns INTEGER,
    rtt_us INTEGER CHECK(rtt_us >= 0),
    status TEXT NOT NULL CHECK(status IN ('PENDING','SUCCESS','PLC_ERROR','TIMEOUT','MISMATCH','CANCELLED')),
    UNIQUE(parent_request_uid, attempt_no)
) STRICT;

CREATE TABLE serial_transactions (
    transaction_uid TEXT PRIMARY KEY, session_uid TEXT NOT NULL, port_uid TEXT NOT NULL,
    request_chunk_uid TEXT NOT NULL REFERENCES serial_raw_chunks(chunk_uid),
    response_chunk_uid TEXT REFERENCES serial_raw_chunks(chunk_uid),
    started_at_ns INTEGER NOT NULL, completed_at_ns INTEGER,
    rtt_us INTEGER CHECK(rtt_us >= 0),
    status TEXT NOT NULL CHECK(status IN ('PENDING','SUCCESS','TIMEOUT','MISMATCH','CANCELLED'))
) STRICT;
```

### 15.5 日志与错误索引、分类字典

错误表 severity 必须限制为 WARN=30、ERROR=40、FATAL=50，并增加 `catalog_version`；错误码描述可演进但错误码含义必须稳定。专属日志表至少建立 level+time、category+time、session/target+time、request/transaction+time 索引；错误表至少建立 error_code+time、target+time、fingerprint+time 索引。OPC UA 目标字段为 endpoint_uid，S7 为 plc_uid，CommBox 为 port_uid。按真实查询执行 EXPLAIN QUERY PLAN，避免无收益索引拖慢高频写入。

日志分类以配套日志报告唯一字典为准：Modbus CONNECTION/TCP/REQUEST/RESPONSE/TIMEOUT/EXCEPTION/CRC/DECODE/CONTROL/CAPTURE；OPC UA ENDPOINT/TCP/CHANNEL/SESSION/NODE/SUBSCRIPTION/PUBLISH/SERVICE/STATUS/SECURITY/RECONNECT/CAPTURE；S7 TCP/COTP/PDU/READ/WRITE/ADDRESS/DECODE/TIMEOUT/PLC_ERROR/RECONNECT/CAPTURE；CommBox PORT/CONFIG/TX/RX/FRAME/CRC/PARSE/TIMEOUT/VIRTUALCOM/CAPTURE，网络桥接另记 NETWORK_BRIDGE。

### 15.6 r1 到 r2 的迁移要求

- `sessions.total_frames/error_frames` 改为 `total_events/error_events`，重建视图和计数触发器；迁移前后逐会话对账，不能把 events 数量当成协议帧数。
- Modbus/S7/Serial 原始记录从毫秒时间迁移到 `captured_at_ns` 时，旧值乘以 1,000,000；明确其只有毫秒精度。保留旧列或旧表直到核对通过。
- OPC UA 原始 Chunk 表增加 connection_uid、message_uid、chunk_index；`opcua_decoded_messages` 从 chunk_uid 关联迁移到 message_uid。旧表先重命名为 `opcua_decoded_chunks_legacy`；旧 Chunk 每条映射为 `LEGACY_UNKNOWN` 单 Chunk 消息，保留旧解析记录，不宣称它代表完整 Service 消息。
- Serial `serial_decoded_frames` 将唯一约束从 frame_uid 改为 (frame_uid, parser_version)，支持解析器多版本；旧 io_sequence 原值保存在 source_io_sequence，存储序号重新生成时不得修改原始 payload。
- capture_files 的历史状态/偏移必须扫描文件确认；无法确认的旧文件标记 QUARANTINED，不把旧 size_bytes 直接当 durable/indexed offset。
- 所有迁移先在副本执行，运行 integrity_check、foreign_key_check、文件 CRC/SHA-256 和记录数核对后才允许切换。

### 15.6.1 r1 结构迁移 SQL 要点

r1 迁移必须在副本执行并由 schema_migrations 只执行一次。以下 SQL 是迁移操作片段，不是新库初始化 DDL，也不得对已创建的 r2.1 新库重复执行。迁移程序必须先通过 `PRAGMA table_info(table_name)` 检查每张表的实际列，再按缺失列/旧列名条件执行；若目标列已存在则跳过，若旧列不存在且目标列也不存在则停止并报告 schema mismatch，不能盲目 ALTER。会话计数列可使用 SQLite `ALTER TABLE ... RENAME COLUMN`；原始表新增纳秒时间时先增加列再回填，历史数据只有毫秒精度：

```sql
ALTER TABLE sessions RENAME COLUMN total_frames TO total_events;
ALTER TABLE sessions RENAME COLUMN error_frames TO error_events;

ALTER TABLE modbus_raw_frames ADD COLUMN connection_uid TEXT NOT NULL DEFAULT '';
ALTER TABLE modbus_raw_frames ADD COLUMN captured_at_ns INTEGER;
UPDATE modbus_raw_frames SET captured_at_ns = captured_at_ms * 1000000 WHERE captured_at_ns IS NULL;

ALTER TABLE s7_raw_packets ADD COLUMN connection_uid TEXT NOT NULL DEFAULT '';
ALTER TABLE s7_raw_packets ADD COLUMN captured_at_ns INTEGER;
UPDATE s7_raw_packets SET captured_at_ns = captured_at_ms * 1000000 WHERE captured_at_ns IS NULL;

ALTER TABLE modbus_errors ADD COLUMN catalog_version TEXT NOT NULL DEFAULT '1';
ALTER TABLE opcua_errors ADD COLUMN catalog_version TEXT NOT NULL DEFAULT '1';
ALTER TABLE s7_errors ADD COLUMN catalog_version TEXT NOT NULL DEFAULT '1';
ALTER TABLE serial_errors ADD COLUMN catalog_version TEXT NOT NULL DEFAULT '1';
```

OPC UA 必须重建 `opcua_raw_chunks` 和 `opcua_decoded_messages`：先重命名保留 r1 表，再按 r2 DDL 创建新表。每个旧 Chunk 映射成一条 `assembly_status=3 (LEGACY_UNKNOWN)` 的单 Chunk 逻辑消息，旧解析结果迁移到新 message_uid，但旧表保留到核对完成。不能假设 r1 的每行 Chunk 都是一条完整 Service 消息。

Serial 必须重建 `serial_raw_chunks` 和 `serial_decoded_frames`：旧 io_sequence 保存在 source_io_sequence；按 session_uid/port_uid/direction 和 captured_at_ms,rowid 生成新的单调 io_sequence；captured_at_ns=旧 captured_at_ms×1,000,000；历史 stop_bits 不合法时保留原值并设 config_valid=0。新数据由 UNIQUE(session_uid,port_uid,direction,io_sequence) 和 stop_bits 触发器约束。`serial_decoded_frames` 唯一键改为 (frame_uid,parser_version)，允许同一帧用多个解析器版本重算。

四张 capture_files 增加 `volume_uid`；历史文件必须扫描 EVR1/PCAPNG、核对哈希和偏移后才能恢复 ACTIVE/SEALED/VERIFIED 状态。无法确认的文件保持 QUARANTINED；不以旧 size_bytes 推断 indexed_size_bytes。

### 15.7 中文全文检索

FTS5 `unicode61` 不等于中文分词。中文关键词/短语检索必须加入验收；若不能满足产品预期，采用中文分词或 N-gram 派生索引。派生索引可以重建，不能作为原始日志证据，也不得影响原始日志写入路径。

## 十六、Large 负载口径与最终验收

单软件 100 台设备、100ms 周期，对应每秒 1,000 个设备采集周期；四个软件都达到该规模时合计每秒 4,000 个设备采集周期。点位记录吞吐取决于每周期点位数：10 点位约为单软件 10,000 条/秒，20 点位约为单软件 20,000 条/秒。设备周期数、点位样本数、协议帧数、TCP 包数必须分开统计。

| 编号 | 测试 | 通过条件 |
|---|---|---|
| R2-01 | 文件 Sync 后、SQLite 提交前强杀 | 从 EVR1 自描述记录恢复索引，或隔离保留，不丢原始段 |
| R2-02 | SQLite 提交结果不确定 | 按 batch_uid/capture_uid 对账，不重复写入 |
| R2-03 | 数据库索引存在但原始文件损坏 | 标记完整性问题，不静默删除/伪造 |
| R2-04 | Volume 归档 | SQLite、全部原始段、PCAPNG、manifest、checksums 一起归档并可独立恢复 |
| R2-05 | 归档恢复 | 路径安全、SHA-256、SQLite 完整性、批次和原始偏移全部一致 |
| R2-06 | OPC UA 多 Chunk/Abort/缺失 Chunk | 每个原始 Chunk 可定位，逻辑消息状态准确 |
| R2-07 | TCP 四元组复用 | 每次连接 UID 独立，事务不串线 |
| R2-08 | Capture Gap | 队列、OS 丢包、截断、磁盘满均有原因和数量 |
| R2-09 | 冻结窗口重叠 | 任一活动窗口引用段不可被环形覆盖 |
| R2-10 | 会话统计 | events、协议帧、TCP 包三种计数不混淆 |
| R2-11 | 中文日志搜索 | 关键词/短语检索符合验收样例 |
| R2-12 | 四软件联合压力 | 100设备/100ms；分别执行10点位持续、20点位突发，并同时运行日志/抓包/历史查询 |

压力报告必须记录 CPU、RSS、磁盘读写、段文件 Sync 延迟、SQLite 提交延迟、队列水位、捕获丢失、Capture Gap、原始字节 SHA-256、OS/文件系统/磁盘/抓包驱动和权限。正常目标负载捕获丢失为 0；超过硬件或配置容量时必须明确 Gap，不得宣称无限负载下绝对零丢失。r2 是设计基线，未完成四仓代码实施和目标平台测试前不得称为实现完成或正式发布。