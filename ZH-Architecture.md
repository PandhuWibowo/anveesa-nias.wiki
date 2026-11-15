<!-- lang-bar -->
🌐 [English](EN-Architecture) · [Bahasa Indonesia](ID-Arsitektur) · **简体中文** · [日本語](JA-Architecture)

# 架构

## 全景

```mermaid
flowchart LR
  B[浏览器<br/>Vue 3 SPA] -->|HTTPS + JWT| S[Nias 服务<br/>Go net/http]
  B -->|WebSocket ?token=| S
  S --> IDB[(内部数据库<br/>SQLite / Postgres / MySQL)]
  S --> C[(缓存<br/>内存 / Redis)]
  S -->|连接池| UDB[(用户数据库<br/>PG, MySQL, MSSQL, ...)]
  S -->|SSH 隧道| UDB
  S -->|SSH| H[服务器：Docker、Nginx、<br/>Cron、SFTP]
  S -->|REST + kubeconfig| K[Kubernetes API]
  S -->|HTTP| X[Kafka、Redis、Mongo、<br/>ES、SLS、bucket、AI]
```

一个 Go 二进制文件同时提供 API **和** SPA 静态文件（`web/dist`）。没有独立服务、没有消息队列、没有 worker。这让部署极其简单（一个容器 + 一个数据库），其代价在 [批评与建议](ZH-Critique-and-Recommendations) 中讨论。

## 后端（`server/`）

| 部分 | 内容 |
|---|---|
| `main.go` | `main()`、`registerRoutes()` 及辅助函数。约 2,200 行，几乎全是路由注册。使用标准库 `http.ServeMux`。 |
| `config/config.go` | 所有配置均来自环境变量。`DB_DRIVER` 接受 `sqlite`、`postgres` 或 `mysql`。 |
| `db/db.go` | 内部数据库连接；每次启动执行约 180 条 `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE`；初始化角色与管理员。全局变量 `db.DB`。 |
| `handlers/` | 每个功能一个文件，每个 handler 是返回 `http.HandlerFunc` 的函数。最大的文件：`docker.go`（112 KB）、`backup.go`（100 KB）、`mongodb.go`（58 KB）、`workflow_approval.go`（57 KB）。 |
| `middleware/` | `InjectUserContext`（JWT → context）、`RequireAppPermission` / `RequireAnyAppPermission`、`RequireDbPermission`、CORS、安全响应头、recovery、限流、MFA 强制。 |
| `cache/` | `Store` 接口：`MemoryStore`（默认）或 `RedisStore`；Redis 不可达时回退到内存。 |

### 一个请求的生命周期

```mermaid
sequenceDiagram
  participant UI as 浏览器
  participant MW as 中间件
  participant H as Handler
  participant P as 连接池
  participant DB as 用户数据库
  UI->>MW: POST /api/connections/12/query
  MW->>MW: Recovery、SecurityHeaders、CORS、RateLimit
  MW->>MW: InjectUserContext（校验 JWT、会话、MFA）
  MW->>MW: RequireAnyAppPermission("query.execute")
  MW->>H: ExecuteQuery
  H->>H: SQL 分类（读/写，所需 DbPerm）
  H->>H: 检查非管理员写操作的审批流程（必要时返回 409）
  H->>P: GetDBForUser(user, conn)
  P->>DB: 打开 / 复用 *sql.DB（可经 SSH 隧道）
  H->>DB: QueryContext / ExecContext
  H-->>UI: JSON {columns, rows, row_count, duration}
```

### 权限模型（两层）

1. **应用权限**：如 `connections.view`、`query.execute`、`dashboards.manage`、`kube.exec`、`cron.manage` 等字符串。按用户/角色存储，由中间件在 handler 之前检查。
2. **数据库权限**：`DbPerm` 类型（`select`、`insert`、`update`、`delete`、`create`、`alter`、`drop`），按连接、按用户授予。对于 SQL，handler 读取语句的第一个关键字来判断所需权限。

管理员会跳过大部分检查。WebSocket 端点（日志流、exec）通过 `?token=` 自行认证，并带有与 HTTP 中间件一致的管理员放行逻辑。

### 连接池（`handlers/pool.go`）

- `entries[connID]` 用于连接的共享登录，`userEntries["connID:userID"]` 用于使用个人凭据的连接。
- 首次使用时打开，每次取用时 ping，连接被编辑或删除时关闭。
- `MaxOpenConns` 为 10（共享）/ 3（个人），连接最长存活 30 分钟。
- 每个连接池条目一个 SSH 隧道。

### 事务（`handlers/transaction.go`）

交互式事务（界面上的 BEGIN/COMMIT/ROLLBACK）保存在进程内的 map 中，因此事务绑定在单个服务实例上。

### 不依赖重型 SDK 的集成

部分集成刻意不使用官方 SDK，以保持二进制体积小、行为完全可控：
- **Kubernetes** 不使用 `client-go`：自行解析 kubeconfig 的轻量 REST 客户端（客户端证书或 token）。
- **阿里云 SLS**：手写 HMAC-SHA1 v1 签名和 lz4 解压，参照 `aliyun-log-go-sdk`。
- **Cron**：不建表；通过 SSH 用 `crontab -l` 读取、用 `crontab -` 写入。

## 前端（`web/src/`）

| 部分 | 内容 |
|---|---|
| `router/index.ts` | `requiresAuth` 与 `requiredPermissionsAny` 元信息；导航会发送到审计日志。 |
| `layouts/AppLayout.vue` | 板块侧边栏、按页面的标签（`SectionTabs.vue`）、命令面板（⌘K）。 |
| `navigation.ts` | 导航的唯一来源；每个页面只属于一个分区。 |
| `views/` | 每个页面一个大文件，很多在 30–160 KB。 |
| `composables/` | `useAuth`、`useConnections`、`usePermissions`、`useSchema`、`useRedis` 等。 |
| `i18n/` | 无依赖的 i18n，English + 简体中文，缺失时回退到英文。 |
| `styles/main.css` | 设计 token（亮/暗）与共享样式类。设计方向见 `DESIGN.md`。 |

主要依赖：Vue 3.5、Vue Router 5、Vite 8、CodeMirror 6、Monaco（仅一处使用）、Vue Flow、xterm.js、naive-ui（四个文件使用）、sql-formatter、axios。

## 部署

- 多阶段 `Dockerfile`，以及 `deploy/compose/` 下多种 compose 变体（dev、prod、postgres、RDS MySQL/Postgres、Kafka、Cassandra）。
- 最小配置：`DB_DRIVER` + `DATABASE_URL`（快速试用可用 SQLite）、`JWT_SECRET`（≥32 字符）、`NIAS_ENCRYPTION_KEY`（恰好 32 字符）。`make secrets` 可生成这些值。
- 目前还没有 Helm chart，Nias 自身也没有 `/metrics`、`/livez`、`/readyz` 端点。
