<!-- lang-bar -->
🌐 [English](EN-Roadmap) · [Bahasa Indonesia](ID-Roadmap) · **简体中文** · [日本語](JA-Roadmap)

# 路线图

下面每一项都有对应的 issue（#239–#288）。顺序是一个提议：**先加固，再扩展。**

## 第 1 阶段：稳固的黄金路径（最高优先级）

目标：不再有拖垮服务、跑错数据库或静默丢行的查询。

| Issue | 标题 |
|---|---|
| #239 | 并发首次使用时连接池重复并泄漏 |
| #240 | 回收空闲连接与 SSH 隧道 |
| #241 | 避免每次请求都 ping |
| #242 | `USE database` 与查询使用同一连接 |
| #243 | SELECT 结果行数上限 |
| #244 | 不要吞掉 scan 错误 |
| #245 | 取消查询 + 语句超时 |
| #246 | 请求体大小限制 |

## 第 2 阶段：工程基础

目标：贡献者可以快速推进，而不用担心弄坏东西。

| Issue | 标题 |
|---|---|
| #247 | 从仓库移除 19 MB 的二进制文件 |
| #248 | 修正 SQLite 相关文档 |
| #252 | CI：vet、lint、race、govulncheck |
| #253 | 统一一个 JS 包管理器 |
| #254 | 前端测试（Vitest） |
| #255 | 将路由注册拆出 `main.go` |
| #256 | 拆分超大视图 |
| #257 | 带版本的迁移 |

## 第 3 阶段：企业就绪

目标：Nias 适合部署在拥有安全团队的组织中。

| Issue | 标题 |
|---|---|
| #249 | 不再在查询字符串中传 JWT |
| #250 | 校验 SSH 主机密钥 |
| #251 | token 移出 localStorage + refresh token |
| #260 | OIDC SSO |
| #261 | LDAP / Active Directory |
| #262 | API token 与服务账号 |
| #263 | Passkey / WebAuthn |
| #264 | 即时（JIT）数据库访问 |
| #265 | 列脱敏 |
| #268 | 审计保留期 + SIEM 导出 |
| #269 | 终端会话录制与回放 |
| #272 | 加密密钥轮换 |

## 第 4 阶段：运维与规模

| Issue | 标题 |
|---|---|
| #266 | Prometheus 指标 + `/livez` `/readyz` |
| #267 | OpenAPI 规范 |
| #270 | 多副本（调度器 leader 选举） |
| #271 | 官方 Helm chart |
| #273 | 配置即代码 |
| #288 | 一条命令启动的演示模式 |

## 第 5 阶段：用户体验

| Issue | 标题 |
|---|---|
| #258 | 将硬编码文字移入语言文件 |
| #259 | 印尼语 |
| #276 | 带持久化草稿的编辑器标签页 |
| #277 | EXPLAIN 可视化 |
| #278 | 带参数的已保存查询 |
| #279 | 保存表格编辑前预览 SQL |
| #280 | SQL + Markdown 笔记本 |
| #281 | ER 图导出（SVG/PNG/DBML/Mermaid） |
| #282 | ⌘K 中的全局 schema 搜索 |

## 第 6 阶段：生态扩展

| Issue | 标题 |
|---|---|
| #274 | ClickHouse |
| #275 | BigQuery 与 Snowflake |
| #283 | Kubernetes 写操作 |
| #284 | exec 插件 kubeconfig（EKS、GKE、AKS） |
| #285 | crontab 修订历史 |
| #286 | 通过测试恢复验证备份 |
| #287 | 基于 Uptime 的公开状态页 |

## 早先的未关闭 issue

- #238 类似 RedisInsight 的功能
- #227 AI 集成
- #61 OpenBao 集成

## 适合新贡献者

查找 `good first issue` 标签：#244、#247、#248、#252、#253、#258、#259、#281。
