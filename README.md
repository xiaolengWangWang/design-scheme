# 设计方案

四个工业调试软件的 SQLite v1.6.0 统一存储内核、日志与原始报文规范及各产品技术设计方案。

## 适用项目

- **Modbus AI Studio**（`xiaolengWangWang/modbus-ai-studio`）
- **OPC UA AI Studio**（`xiaolengWangWang/opcua-ai-studio`）
- **S7 AI Studio**（`xiaolengWangWang/s7-ai-studio`）
- **CommBox / VirtualCOM**（`xiaolengWangWang/serial-tool` / `xiaolengWangWang/virtualcom`）

## 设计文档

| 文档 | 版本 / 产品基线 | 说明 |
|---|---|---|
| [SQLite 统一数据库设计报告](docs/database/SQLite统一数据库设计报告-v1.6.0-r2.1.md) | v1.6.0-r2.1 | 统一存储内核、数据表、索引、写入并发、原始文件一致性、分卷归档与崩溃恢复 |
| [工业调试软件日志与原始报文设计报告](docs/logging/工业调试软件日志与原始报文设计报告-v1.0.2.md) | v1.0.2 | 四软件独立日志分类、错误码、原始段文件（EVR1）、TCP 抓包、故障窗口与诊断包 |
| [Modbus AI Studio 产品与技术设计方案](docs/modbus-ai-studio/product-design-v2.8.5.md) | 文档 v2.8.5 / 产品基线 v2.8.5 | 通信连接、点表与控制验证、底部停靠寄存器检测、Linux Web 小屏适配与 SQLite v1.6.0 架构 |
| [OPC UA AI Studio 产品与技术设计方案](docs/opcua-ai-studio/product-design-v1.2.0.md) | 文档 v1.1.0 / 产品基线 v1.2.0 | Endpoint/证书安全、节点浏览、单点写入回读、桌面与 Linux Web 多窗口工作台、SQLite v1.6.0 与 `.uacap` 多 Chunk 架构 |
| [S7 AI Studio 产品与技术设计方案](docs/s7-ai-studio/product-design-v1.6.3.md) | 文档 v1.1.0 / 产品基线 v1.6.3 | 经典 S7 TCP、PLC 系列兼容边界与默认参数、Telegraf `wordLen` 读取模式、点位控制与 S7 专属证据模型 |
| [CommBox / VirtualCOM 产品与技术设计方案](docs/commbox/product-design-v1.1.2.md) | 文档 v1.0.0 / 产品基线 v1.1.2 | 串口/TCP/UDP/HTTP 多会话引擎、VirtualCOM/PTY 虚拟串口、SQLite v1.6.0、Sidecar v2 恢复与安全更新 |

## 核心架构原则

1. 公共 SQLite 存储内核统一（纯 Go `modernc.org/sqlite`，单写 + 有界只读连接池），协议业务模型按软件独立设计。
2. 每个软件保留原生原始报文格式与原始字节（`.mbraw` / `.uacap` / `.s7raw` / `.seraw`）。
3. 原始报文与解析结果分离，解析失败或解析器升级不得修改原始证据。
4. TCP 网络层抓包（PCAPNG）与协议应用层报文分别保存；串口保留驱动边界原生 I/O 字节。
5. 原始段文件与 SQLite 索引采用先同步原始段、再提交索引事务的持久化顺序，具备批次对账与崩溃恢复机制。

## 版本管理

各设计文档采用独立版本号，并在文档头部标注对应的产品基线版本，随软件演进同步维护。
