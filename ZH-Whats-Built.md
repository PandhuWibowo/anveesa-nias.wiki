<!-- lang-bar -->
🌐 [[English|EN-Whats-Built]] · [[Bahasa Indonesia|ID-Apa-yang-Sudah-Dibangun]] · **简体中文** · [[日本語|JA-Whats-Built]]

# 已构建的功能

Nias 的导航在侧边栏中分为若干*板块*（place）。每个板块中的页面以标签页形式显示在内容区顶部。全部定义在 `web/src/navigation.ts`（`NAV_SECTIONS`）中。⌘K 打开命令面板，可跳转到任意页面。

## 简要时间线

| 日期 | 里程碑 |
|---|---|
| 2026 年 4 月 15 日 | 首次提交：数据库客户端、会话、连接 |
| 2026 年 4–6 月 | Redis、MongoDB、Kafka、Laravel Queue、强制 MFA、ABAC、向外部系统发送告警（issue #32–#58） |
| 2026 年 7 月 28 日 | **1.0.0**：仓库为开源做好准备（治理文件、issue 模板、SECURITY.md、CI） |
| 2026 年 7 月 | 1.0.x–1.2.0：支持 sudo 提权的 SFTP、可暂停的上传、压缩包预览与解压 |
| 2026 年 8–11 月 | 多语言（#208）、增强的审批流程（#215）、阿里云 SLS（#220）、数据库用户与授权（#229） |

## 1. 连接（以当前连接的驱动命名的板块）

该板块会随所选连接类型变化，工具按 `drivers` 过滤。

**关系型数据库（PostgreSQL、MySQL/MariaDB、SQL Server、SQLite）**
- **SQL Studio**：表浏览器、SQL 编辑器（CodeMirror + sql-formatter）、基于 schema 的自动补全、历史、代码片段、多语句执行、事务、导入、行级编辑。
- **Objects**：索引、视图、函数、触发器。
- **ER 图**（Vue Flow）以及跨连接/环境的 **Schema diff**。
- **Row history**：按行的变更记录。
- **Sessions**：活动会话与外部连接。
- **Logs**：慢日志、错误日志、SQL 审计，包括云端来源（RDS 等）。
- **DB Users & Grants**（PostgreSQL/MySQL）：权限矩阵、"Grant access" 向导、默认权限。每次变更都会先规划为 SQL，可*预览*、*执行*或提交为*审批请求*。
- **Replication**（PostgreSQL 发布/订阅）与 **Parameters**（`pg_settings` + `ALTER SYSTEM`）。

**NoSQL 与消息**
- **Redis**：扫描和查看键，按类型操作。
- **Memcache**：读、写、清空。
- **MongoDB**：集合、文档、导入/导出。
- **Cassandra**：keyspace 与 CQL。
- **Kafka**：topic、分区、消费者组、生产/消费消息。
- **Laravel queue**：pending、delayed、reserved、failed 任务，重试，以及失败任务告警。

**搜索、日志与存储**
- Elasticsearch/OpenSearch 的 **Indices** 与 **Policies**（ILM、模板、分片分配），以及 watcher。
- 阿里云 SLS 的 **Logs**：logstore、带直方图的查询、可展开的行。客户端为自行实现，未使用 SDK。
- **Files**：浏览对象存储 bucket，在 bucket 之间移动和传输。

## 2. Analytics（分析）

- **Overview** 与 **Dashboards**：表格、KPI、柱状图、横向柱状图、折线图、面积图、散点图、饼图、环形图。可导出为 PDF/PNG/Excel/CSV/SQL/JSON，支持公开链接和 iframe 嵌入。
- **Saved queries**：带文件夹与共享功能。
- **Ask your data**：AI 辅助分析。通过 `AI_API_KEY`、`AI_BASE_URL`、`AI_MODEL` 配置提供方。

## 3. Changes（变更管理）

- **Approvals** 与 **Approval rules**：多步骤工作流。非管理员发起且命中规则的写查询会自动需要审批。
- **Change sets**：将 DDL/DML 变更分组，执行前先评审。
- **Data scripts** 与 **Script requests**：先提交、审批通过后再执行的数据脚本。

## 4. Automation（自动化）

- **Schedules**：cron 风格的定时查询。
- **Pipelines**：数据源之间的数据管道。
- **Backups**：备份并恢复到 bucket，恢复时可处理新增列、索引、savepoint 以及数据库重命名。
- **Watchers**：数据条件监控。

## 5. Monitoring（监控）

- **Health**、**Query performance**、**Logs (Discover)**、**Uptime**、**Infra metrics**（含注释与告警）以及 **Audit log**。

## 6. Infrastructure（基础设施）

- **Servers**（SSH 主机）：Docker、Nginx、Cron 和 SFTP 共用的主机。
- **Docker**：容器、镜像、卷、网络、compose、exec 终端。
- **Nginx**：配置管理、站点开关、日志流、证书检查、集群健康。
- **Cron**：*原生* crontab 管理器，通过 SSH 实时读取并编辑服务器上的 crontab，Nias 数据库中不建任何表。
- **Files**（SFTP）：可暂停/恢复的上传、sudo 提权、压缩/解压。
- **Kubernetes** 与 **Clusters**：类似 Lens 的（只读）视图，涵盖节点、工作负载、服务、配置、事件、实时日志、YAML describe 以及 exec 终端。

## 7. Settings（设置）

- **Connections**（含连接模板）、**Users**、**Roles**、**Access groups**、**Alert channels**、**Alert history**、**AI provider**、**Security**（强制 MFA、会话策略）。

## 贯穿所有功能的主线

1. **一套权限模型**：应用权限（84 个字符串）+ 按连接、按 SQL 操作的数据库权限。
2. **一份审计日志**：连页面导航也会被记录（`/api/audit/access`）。
3. **处处可审批**：查询、数据脚本、数据库授权以及其他高风险变更都可以走同一套工作流。
4. **加密的凭据**：数据库密码、SSH 密钥、kubeconfig 和云访问密钥均使用 `NIAS_ENCRYPTION_KEY` 以 AES 加密存储。
