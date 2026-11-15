<!-- lang-bar -->
🌐 [English](EN-Code-Audit-Findings) · [Bahasa Indonesia](ID-Temuan-Audit-Kode) · **简体中文** · [日本語](JA-Code-Audit-Findings)

# 代码审计发现

2026 年 11 月阅读代码时的记录（提交 `eb89414`）。每项发现都标注了文件位置，并已创建 issue。可能被滥用的安全敏感发现**不**写在这里，见最后一节。

## 查询执行路径（`server/handlers/query.go`、`pool.go`）

这是产品中最重要的路径，最严重的 bug 也集中在这里。

| # | 发现 | 影响 | Issue |
|---|---|---|---|
| 1 | `GetDB` 打开新连接后直接覆盖连接池条目，未再次检查。对未预热连接的并发请求会打开多个 `*sql.DB`，除最后一个外全部泄漏，包括 SSH 隧道。 | 对客户数据库的 socket 泄漏，`max_connections` 可能耗尽 | #239 |
| 2 | `poolEntry.lastUsed` 只写不读，没有空闲回收。 | 连接和隧道一直存活到服务重启 | #240 |
| 3 | 每次 `GetDB` 都会先 ping。 | 每个请求多一次往返，经 SSH 或跨地域时明显 | #241 |
| 4 | `USE <database>` 在 `*sql.DB` 池上执行，随后查询也在池上执行，二者可能落在不同的物理连接上。 | MySQL/SQL Server 查询可能在错误的数据库中执行 | #242 |
| 5 | SELECT 结果全部载入内存，没有行数上限。 | 对大表 `SELECT *` 可能导致服务 OOM，影响所有人 | #243 |
| 6 | `rows.Scan` 出错时直接 `continue`。 | 行被静默丢弃，`row_count` 错误 | #244 |
| 7 | 无法取消查询，也没有默认语句超时。 | 失控查询无限期持有锁 | #245 |

## 安全与加固（可公开讨论）

| # | 发现 | Issue |
|---|---|---|
| 8 | 任何地方都没有使用 `http.MaxBytesReader`，JSON 请求体被直接解码。 | #246 |
| 9 | 流式接口和 WebSocket 通过 `?token=` 传递 JWT（`docker.go`、`cloud_storage.go`、kube）。token 会进入代理日志和浏览器历史。 | #249 |
| 10 | 所有 SSH 客户端都使用 `ssh.InsecureIgnoreHostKey()`（`pool.go`、`docker.go`、`connection_public_tunnels.go`）。 | #250 |
| 11 | JWT 存放在 `localStorage`，默认有效期 72 小时，没有 refresh token。 | #251 |
| 12 | 无法轮换 `NIAS_ENCRYPTION_KEY`。 | #272 |

## 仓库卫生与工具链

| # | 发现 | Issue |
|---|---|---|
| 13 | 编译产物 `server/nias`（19 MB）被提交到了 git。 | #247 |
| 14 | `.env.example` 设置了没有任何代码读取的 `DB_PATH=data.db`，且缺少 `DB_DRIVER`，于是驱动默认为 `postgres`，服务拒绝启动（"DATABASE_URL is required"）。SQLite 本身可以正常使用。*已在 `.env.example` 中修复。* | #248 |
| 15 | `npm run lint` 和 `make lint` 调用 ESLint，但 ESLint 与 Prettier **不在** `devDependencies` 中，也没有配置文件。lint 实际上不可用。 | #252 |
| 16 | CI 只运行 `go test ./...` 和 `npm run build`，没有 `go vet`、`-race`、`govulncheck` 或 npm audit。 | #252 |
| 17 | `web/` 同时有 `bun.lock` 和 `package-lock.json`，根目录还有一个 `package-lock.json`。它们已经出现过一次不同步（提交 `abb2cc3`）。 | #253 |
| 18 | 约 180 条内联迁移语句，没有版本表。 | #257 |

## 前端

| # | 发现 | Issue |
|---|---|---|
| 19 | 前端测试为零。像 `CronView.vue` 中的 crontab 解析器这样复杂的逻辑没有测试。 | #254 |
| 20 | 超大视图文件：`KafkaView.vue` 159 KB、`DockerView.vue` 150 KB、`LaravelQueueView.vue` 145 KB、`BackupView.vue` 133 KB。 | #256 |
| 21 | 两个代码编辑器：CodeMirror 用于 5 个文件，Monaco（非常重）用于 1 个文件。 | （见批评） |
| 22 | `main.ts` 中安装了 Pinia，但没有任何 store。 | （见批评） |
| 23 | 项目约定组件通过 composable 调用接口而不是直接用 axios，但有 53 个视图文件直接使用 axios。 | （见批评） |
| 24 | `en.ts` 只有约 100 行键，大部分界面文字仍是硬编码的英文。 | #258 |

## 架构

| # | 发现 | Issue |
|---|---|---|
| 25 | 连接池、事务、WebSocket 会话和调度器都在进程内存中。调度器没有 leader 选举，两个副本会把每个任务执行两次。 | #270 |
| 26 | `main.go` 约 2,200 行路由注册，是每个 PR 的冲突热点。 | #255 |

## 私下报告的安全发现

SQL 授权路径以及用户之间事务隔离方面的若干发现可能被滥用。其细节刻意**不**写入公开 Wiki，按 `SECURITY.md` 通过 GitHub Security Advisory 处理。如果你发现类似问题，请私下报告，不要提交公开 issue。
