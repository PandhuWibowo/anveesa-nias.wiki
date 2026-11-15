<!-- lang-bar -->
🌐 [[English|EN-Critique-and-Recommendations]] · [[Bahasa Indonesia|ID-Kritik-dan-Saran]] · **简体中文** · [[日本語|JA-Critique-and-Recommendations]]

# 批评与建议

这里的批评针对决策，而非个人。大部分是快速开发的合理代价，现在是偿还一部分技术债的时候了。

## 1. 先求广，再求深

**批评。** 七个月里 Nias 增长到 60+ 个页面、15+ 类系统。这很了不起，但最核心的路径（SQL 执行）仍然存在连接池 bug、没有行数上限、无法取消，SQL 分类也只看第一个关键字。用户可以原谅功能缺失，却不会原谅一条在错误数据库中执行的查询。

**建议。** 定义一条在添加新工具之前必须完美的"黄金路径"：登录 → 选择连接 → 执行 SQL → 查看结果 → 审计。冻结一个发布周期的新功能，先完成 #239–#246。SQL 分类应使用真正的解析器（例如 PostgreSQL 用 `pg_query_go`，MySQL 用 `vitess/sqlparser`），除非明确允许，否则拒绝多语句输入。

## 2. 所有状态都在进程内存中

**批评。** 连接池、事务、WebSocket 会话和调度器都在同一个进程里。对单实例来说简单又快速，但也关上了高可用的大门。最需要治理能力的组织，恰恰也是最需要高可用的组织。

**建议。**
- 调度器：在内部数据库中用 advisory lock 做 leader 选举（`pg_try_advisory_lock` / `GET_LOCK`）。改动小，收益大。
- 交互式事务：绑定到所有者（用户 + 会话）并设置空闲超时；在文档中说明需要粘性会话。
- 连接池：加入空闲回收，并用 `singleflight` 打开连接。

## 3. 超大文件与包揽所有路由的 `main.go`

**批评。** 100–160 KB 的视图和 2,200 行的 `main.go` 让每次改动的评审成本都很高，且容易冲突。它们也阻碍了测试，因为没有可单独测试的小单元。

**建议。** 统一的按功能组织方式：
```
server/handlers/kafka/        handlers + routes.go（RegisterRoutes）
web/src/features/kafka/       KafkaView.vue（精简）+ components/ + useKafka.ts + kafka.spec.ts
```
从最常修改的功能开始。给新 PR 一条简单规则：超过 40 KB 的 `.vue` 文件不得再增长。

## 4. 写下了却没有强制执行的约定

**批评。** CLAUDE.md 规定组件通过 composable 调用接口，但 53 个视图直接调用 axios。`make lint` 存在，但没有安装 ESLint。`DESIGN.md` 规定只有一种强调色，但没有任何检查。不由机器强制执行的约定会慢慢消失。

**建议。** 安装 ESLint + Prettier 并使用最小配置，先在 CI 中以 *warn* 模式运行，等某个目录清理干净后再改为 *error*。为 `views/` 中的 axios 添加 `no-restricted-imports` 规则。

## 5. 半途而废的依赖

**批评。**
- **两个编辑器**：CodeMirror 用于五处，Monaco 只用于一处。Monaco 为了一个页面就给打包体积增加了数 MB。
- **Pinia** 已安装，却没有 store。
- **naive-ui** 只在四个文件中使用，其余都使用 `main.css` 中的自有设计系统。
- **两个 JS lockfile。**

**建议。** 选择 CodeMirror（已占主导、轻量、SQL 支持好）。要么移除 Pinia，要么统一把全局状态从 composable 迁到 store，二选一。把四处 naive-ui 替换为自有组件，保持一套设计系统。在 npm 和 bun 之间选一个。

## 6. 没有版本的数据库迁移

**批评。** 每次启动执行约 180 条语句，并依赖"先试 ALTER，出错就忽略"，在 schema 开始演进（重命名列、修改类型、回填数据）时会变得危险。

**建议。** 用 `embed.FS` 嵌入编号的 SQL 文件，加一张 `schema_migrations` 表，以及 `nias migrate status|up` 命令。基线迁移 = 当前 schema。

## 7. 文档分散且语言混杂

**批评。** 有 README（英文）、`docs/`（英文与印尼文混杂，还有几个更像工作笔记的 `*_FIX.md`）、`docs/on-going/` 和 `plan/to-do/`（印尼文的类树）、`AGENT.md`、`CLAUDE.md`，以及根目录下的 `RDS_FILES_CHECKLIST.txt`。新人很难判断哪些是最新的。

**建议。** README 负责"是什么、怎么运行"，本 Wiki 负责背景与决策，`docs/` 只保留持续维护的用户指南。把工作笔记移到 issue 中或删除。公开文档以英文为主，并附上翻译。

## 8. 把安全当作产品功能

**批评。** Nias 掌握着生产数据库、服务器和集群的钥匙，这使它成为高价值目标。一些默认做法（不校验主机密钥、token 放在 URL 和 `localStorage`、没有请求体大小限制）对原型来说可以接受，但对一个以治理为卖点的工具来说不行。

**建议。** 把安全当作*核心功能*：在 Settings 中提供一个 "Security posture" 页面显示状态（是否强制 MFA？是否启用 SSO？密钥上次轮换是什么时候？主机密钥是否已校验？）。在推荐 Nias 用于生产之前，先完成 #246 和 #249–#251。

## 9. 遥测与社区信任

对于一个持有凭据的开源项目，信任就是一切。任何向外发送数据的功能都应在 README 中说明，可用一个环境变量关闭，最好默认不开启（opt-in）。在功能发布前，先把相关政策写进本 Wiki。
