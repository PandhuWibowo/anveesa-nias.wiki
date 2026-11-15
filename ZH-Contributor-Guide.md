<!-- lang-bar -->
🌐 [English](EN-Contributor-Guide) · [Bahasa Indonesia](ID-Panduan-Kontributor) · **简体中文** · [日本語](JA-Contributor-Guide)

# 贡献者指南

## 本地运行

```bash
cp .env.example .env
make secrets            # 生成 JWT_SECRET 和 NIAS_ENCRYPTION_KEY
# 设置 DATABASE_URL 和 DB_DRIVER=postgres（或 mysql）
make install            # npm install + go mod tidy
make dev                # 后端 :8080 + 前端 :5173
```

需要快速准备一个内部数据库？`deploy/compose/docker-compose.dev-postgres.yml` 提供 PostgreSQL。

## 需要注意的陷阱

- **内部数据库可以是 `sqlite`、`postgres` 或 `mysql`。** 默认的 `.env.example` 使用 SQLite（`DATABASE_URL=data.db`），这是最快的上手方式。
- **`npm run lint` 目前不可用**，因为 ESLint 不在 `devDependencies` 中（#252）。暂时请用 `npm run type-check`。
- **`web/` 中有两个 lockfile。** CI 使用 `npm ci`，所以请更新 `package-lock.json`（#253）。
- **迁移**：新表/新列以幂等语句（`IF NOT EXISTS`）的形式加在 `server/db/db.go` 中。确保重复执行是安全的。
- **`NIAS_ENCRYPTION_KEY` 必须恰好 32 个字符。** 修改它会导致已存储的凭据无法解密。

## 添加功能

1. **后端**：创建 `server/handlers/<feature>.go`，handler 返回 `http.HandlerFunc`。在 `main.go` 中用 `requireAny(handlers.PermX)` 注册路由。
2. **权限**：在 `handlers/models.go` 中添加常量，必要时加入 `db/db.go` 的角色初始化数据。
3. **前端**：在 `web/src/views/` 中创建视图，在 `router/index.ts` 中添加路由，并在 `navigation.ts` 中添加一个条目（只属于一个分区，带 `permissionsAny`；连接工具还需 `drivers`）。
4. **界面**：先阅读 `DESIGN.md`。空状态使用 `EmptyState.vue`，需要连接的页面使用 `ConnectionGate.vue`。
5. **文字**：使用 `t('key')`，并把键添加到 `locales/en.ts`。
6. **高风险操作**：遵循*规划 → 预览 → 执行/请求*模式，并接入审批流程。

## 测试

```bash
cd server && go test ./...
cd server && go test -run TestName ./handlers
cd web && npm run type-check
```

许多后端测试以 `_local_test.go` 结尾，需要本地数据库。

## 报告安全问题

不要提交公开 issue。请按照 `SECURITY.md` 使用 GitHub Security Advisory。
