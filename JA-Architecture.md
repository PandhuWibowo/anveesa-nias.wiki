<!-- lang-bar -->
🌐 [English](EN-Architecture) · [Bahasa Indonesia](ID-Arsitektur) · [简体中文](ZH-Architecture) · **日本語**

# アーキテクチャ

## 全体像

```mermaid
flowchart LR
  B[ブラウザ<br/>Vue 3 SPA] -->|HTTPS + JWT| S[Nias サーバー<br/>Go net/http]
  B -->|WebSocket ?token=| S
  S --> IDB[(内部 DB<br/>SQLite / Postgres / MySQL)]
  S --> C[(キャッシュ<br/>メモリ / Redis)]
  S -->|接続プール| UDB[(ユーザーの DB<br/>PG, MySQL, MSSQL, ...)]
  S -->|SSH トンネル| UDB
  S -->|SSH| H[サーバー：Docker、Nginx、<br/>Cron、SFTP]
  S -->|REST + kubeconfig| K[Kubernetes API]
  S -->|HTTP| X[Kafka、Redis、Mongo、<br/>ES、SLS、バケット、AI]
```

ひとつの Go バイナリが API **と** SPA の静的ファイル（`web/dist`）の両方を配信します。別サービスもメッセージキューもワーカーもありません。そのためデプロイは非常にシンプル（コンテナ 1 つ + データベース 1 つ）ですが、その代償については [批評と提案](JA-Critique-and-Recommendations) で扱います。

## バックエンド（`server/`）

| 部分 | 内容 |
|---|---|
| `main.go` | `main()`、`registerRoutes()`、ヘルパー。約 2,200 行で、ほぼすべてがルート登録。標準ライブラリの `http.ServeMux` を使用。 |
| `config/config.go` | すべての設定を環境変数から読み込む。`DB_DRIVER` は `sqlite`、`postgres`、`mysql` を受け付ける。 |
| `db/db.go` | 内部 DB への接続。起動のたびに約 180 個の `CREATE TABLE IF NOT EXISTS` / `ALTER TABLE` を実行し、ロールと管理者を初期投入。グローバル変数 `db.DB`。 |
| `handlers/` | 機能ごとに 1 ファイル。各ハンドラーは `http.HandlerFunc` を返す関数。大きいもの：`docker.go`（112 KB）、`backup.go`（100 KB）、`mongodb.go`（58 KB）、`workflow_approval.go`（57 KB）。 |
| `middleware/` | `InjectUserContext`（JWT → context）、`RequireAppPermission` / `RequireAnyAppPermission`、`RequireDbPermission`、CORS、セキュリティヘッダー、recovery、レートリミッター、MFA の強制。 |
| `cache/` | `Store` インターフェース：`MemoryStore`（デフォルト）または `RedisStore`。Redis に接続できない場合はメモリにフォールバック。 |

### リクエストの流れ

```mermaid
sequenceDiagram
  participant UI as ブラウザ
  participant MW as ミドルウェア
  participant H as ハンドラー
  participant P as プール
  participant DB as ユーザーの DB
  UI->>MW: POST /api/connections/12/query
  MW->>MW: Recovery、SecurityHeaders、CORS、RateLimit
  MW->>MW: InjectUserContext（JWT、セッション、MFA を検証）
  MW->>MW: RequireAnyAppPermission("query.execute")
  MW->>H: ExecuteQuery
  H->>H: SQL を分類（読み取り/書き込み、必要な DbPerm）
  H->>H: 非管理者の書き込みに承認ワークフローを確認（必要なら 409）
  H->>P: GetDBForUser(user, conn)
  P->>DB: *sql.DB を開く / 再利用（必要に応じて SSH トンネル経由）
  H->>DB: QueryContext / ExecContext
  H-->>UI: JSON {columns, rows, row_count, duration}
```

### 権限モデル（2 層）

1. **アプリ権限**：`connections.view`、`query.execute`、`dashboards.manage`、`kube.exec`、`cron.manage` などの文字列。ユーザー/ロールごとに保存され、ハンドラーの前にミドルウェアがチェックします。
2. **DB 権限**：`DbPerm` 型（`select`、`insert`、`update`、`delete`、`create`、`alter`、`drop`）を接続ごと・ユーザーごとに付与。SQL の場合、ハンドラーは文の最初のキーワードを読んで必要な権限を判断します。

管理者はほとんどのチェックをスキップします。WebSocket エンドポイント（ログストリーム、exec）は `?token=` で自前の認証を行い、HTTP ミドルウェアと同じ管理者バイパスを持ちます。

### 接続プール（`handlers/pool.go`）

- 接続の共有ログイン用に `entries[connID]`、ユーザー個別の認証情報を使う接続用に `userEntries["connID:userID"]` のマップ。
- 初回利用時に開き、取得のたびに ping し、接続が編集・削除されたときに閉じます。
- `MaxOpenConns` は 10（共有）/ 3（ユーザー個別）、接続の最大寿命は 30 分。
- プールのエントリーごとに SSH トンネルが 1 本。

### トランザクション（`handlers/transaction.go`）

UI からの対話的トランザクション（BEGIN/COMMIT/ROLLBACK）はプロセス内のマップに保持されるため、トランザクションは 1 つのサーバーインスタンスに紐づきます。

### 重い SDK を使わない連携

一部の連携では、バイナリを小さく保ち挙動を完全に把握するため、あえて公式 SDK を使っていません：
- **Kubernetes** は `client-go` なし：kubeconfig を自前で解析する軽量 REST クライアント（クライアント証明書またはトークン）。
- **Alibaba SLS**：HMAC-SHA1 v1 署名と lz4 解凍を手書きで実装し、`aliyun-log-go-sdk` に準拠。
- **Cron**：テーブルなし。SSH 経由で `crontab -l` で読み取り、`crontab -` で書き込み。

## フロントエンド（`web/src/`）

| 部分 | 内容 |
|---|---|
| `router/index.ts` | `requiresAuth` と `requiredPermissionsAny` のメタ情報。ページ遷移は監査ログに送られます。 |
| `layouts/AppLayout.vue` | プレイスのサイドバー、ページごとのタブ（`SectionTabs.vue`）、コマンドパレット（⌘K）。 |
| `navigation.ts` | ナビゲーションの唯一の定義元。各ページはちょうど 1 つのセクションに属します。 |
| `views/` | ページごとに大きな 1 ファイル。多くが 30–160 KB。 |
| `composables/` | `useAuth`、`useConnections`、`usePermissions`、`useSchema`、`useRedis` など。 |
| `i18n/` | 依存ライブラリなしの i18n。English + 简体中文、未翻訳は英語にフォールバック。 |
| `styles/main.css` | デザイントークン（ライト/ダーク）と共通クラス。デザインの方針は `DESIGN.md`。 |

主なライブラリ：Vue 3.5、Vue Router 5、Vite 8、CodeMirror 6、Monaco（1 か所のみ）、Vue Flow、xterm.js、naive-ui（4 ファイルのみ）、sql-formatter、axios。

## デプロイ

- マルチステージの `Dockerfile` と、`deploy/compose/` にある多数の compose バリエーション（dev、prod、postgres、RDS MySQL/Postgres、Kafka、Cassandra）。
- 最低限の設定：`DB_DRIVER` + `DATABASE_URL`（お試しなら SQLite で可）、`JWT_SECRET`（32 文字以上）、`NIAS_ENCRYPTION_KEY`（ちょうど 32 文字）。`make secrets` で生成できます。
- Helm chart はまだなく、Nias 自身の `/metrics`、`/livez`、`/readyz` エンドポイントもありません。
