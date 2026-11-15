<!-- lang-bar -->
🌐 [[English|EN-Home]] · [[Bahasa Indonesia|ID-Beranda]] · **简体中文** · [[日本語|JA-Home]]

# Anveesa Nias Wiki

**Anveesa Nias** 是一个开源、MIT 许可的*内部开发者平台*（IDP）：一个 Web 应用，供工程团队管理数据库、安全地执行 SQL、构建仪表盘、监控基础设施，并审计谁做了什么。

本 Wiki 如实记录这个项目：已经构建了什么，今天的架构如何运作，痛点在哪里，哪些地方值得批评，哪些部分最有意思，以及接下来要往哪里走。

## Nias 数据一览（2026 年 11 月）

| | |
|---|---|
| 项目时长 | 首次提交于 2026 年 4 月 15 日，约 7 个月 |
| 提交数 | 319 |
| 稳定版本 | 1.0.0 发布于 2026 年 7 月 28 日，最新为 1.2.0 |
| 后端 | Go 1.25，约 67,000 行，标准库 `net/http`，无框架 |
| 前端 | Vue 3 + Vite + TypeScript，约 95,000 行 |
| 页面（视图） | `web/src/views/` 下 60+ 个 `.vue` 文件 |
| API 路由注册 | `server/main.go` 中约 124 处 |
| 应用权限 | `handlers/models.go` 中 84 个常量 |
| 可连接的系统 | PostgreSQL、MySQL/MariaDB、SQL Server、SQLite、MongoDB、Cassandra、Redis、Memcache、Kafka、Elasticsearch/OpenSearch、阿里云 SLS、对象存储、Docker、Nginx、Kubernetes、SSH 服务器 |
| 界面语言 | English、简体中文 |

## 页面目录

1. **[[已构建的功能|ZH-Whats-Built]]**：按侧边栏*板块*（place）分组的全部功能导览。
2. **[[架构|ZH-Architecture]]**：后端、前端、权限、连接池与各项集成如今如何运作。
3. **[[代码审计发现|ZH-Code-Audit-Findings]]**：阅读代码时发现的所有问题，附文件位置。
4. **[[痛点|ZH-Pain-Points]]**：用户、运维人员和贡献者分别遇到的困难。
5. **[[批评与建议|ZH-Critique-and-Recommendations]]**：值得批评之处以及改进建议。
6. **[[亮点|ZH-Highlights]]**：值得骄傲的设计，以及最有趣、最适合扩展的部分。
7. **[[路线图|ZH-Roadmap]]**：接下来要构建的内容，对应 issue #239–#288。
8. **[[贡献者指南|ZH-Contributor-Guide]]**：本地运行项目以及需要注意的陷阱。

## 一段话总结

Nias 已经非常**广**：通常分散在 DBeaver、RedisInsight、Kafka UI、Portainer、Lens、Metabase 和 cron 面板中的功能，几乎都集中在一处，共用一套权限模型和一份审计日志。它最大的优势是*治理*：审批流程、按 SQL 操作划分的权限，以及覆盖所有工具的审计。它的弱点是快速开发的另一面：超大文件、内联迁移、进程内状态、前端零测试，以及查询执行路径中的若干 bug。未来六个月更应投入到**深化与加固**，而不是继续添加新工具。
