<!-- lang-bar -->
🌐 [English](EN-Code-Audit-Findings) · [Bahasa Indonesia](ID-Temuan-Audit-Kode) · [简体中文](ZH-Code-Audit-Findings) · **日本語**

# コード監査の発見事項

2026 年 11 月にコードを読んだ際の記録です（コミット `eb89414`）。各項目にファイルの位置を記し、issue も作成済みです。悪用されうるセキュリティ上の発見はここには**書いていません**。最後のセクションを参照してください。

## クエリ実行経路（`server/handlers/query.go`、`pool.go`）

プロダクトで最も重要な経路であり、最も深刻なバグが集中している場所です。

| # | 発見 | 影響 | Issue |
|---|---|---|---|
| 1 | `GetDB` は新しい接続を開いた後、再確認せずにプールのエントリーを上書きする。未使用の接続に並行リクエストが来ると複数の `*sql.DB` が開かれ、最後の 1 つ以外は SSH トンネルごとリークする。 | 顧客 DB へのソケットリーク、`max_connections` の枯渇 | #239 |
| 2 | `poolEntry.lastUsed` は書き込まれるだけで読まれない。アイドル接続の回収がない。 | 接続とトンネルがサーバー再起動まで残り続ける | #240 |
| 3 | `GetDB` は毎回まず ping する。 | リクエストごとに 1 往復増え、SSH 経由やリージョン間では体感できる | #241 |
| 4 | `USE <database>` を `*sql.DB` プールで実行し、続くクエリもプールで実行する。両者が別の物理接続に割り当てられうる。 | MySQL/SQL Server のクエリが誤ったデータベースで実行されうる | #242 |
| 5 | SELECT の結果を行数の上限なしにすべてメモリに読み込む。 | 大きなテーブルへの `SELECT *` で全員のサーバーが OOM になりうる | #243 |
| 6 | `rows.Scan` のエラーを `continue` で読み飛ばす。 | 行が黙って消え、`row_count` が誤る | #244 |
| 7 | クエリのキャンセルもデフォルトのステートメントタイムアウトもない。 | 暴走クエリがロックを無期限に保持する | #245 |

## セキュリティと堅牢化（公開で議論して問題ないもの）

| # | 発見 | Issue |
|---|---|---|
| 8 | `http.MaxBytesReader` がどこにも使われておらず、JSON ボディをそのままデコードしている。 | #246 |
| 9 | ストリームと WebSocket で JWT を `?token=` で渡している（`docker.go`、`cloud_storage.go`、kube）。トークンがプロキシのログやブラウザ履歴に残る。 | #249 |
| 10 | すべての SSH クライアントが `ssh.InsecureIgnoreHostKey()` を使用（`pool.go`、`docker.go`、`connection_public_tunnels.go`）。 | #250 |
| 11 | JWT を `localStorage` に保存、デフォルトの有効期限は 72 時間、リフレッシュトークンなし。 | #251 |
| 12 | `NIAS_ENCRYPTION_KEY` をローテーションする手段がない。 | #272 |

## リポジトリの衛生とツール

| # | 発見 | Issue |
|---|---|---|
| 13 | ビルド済みバイナリ `server/nias`（19 MB）が git にコミットされている。 | #247 |
| 14 | `.env.example` はどこからも読まれない `DB_PATH=data.db` を設定し、`DB_DRIVER` がなかったため、ドライバーが `postgres` にフォールバックしてサーバーが起動しなかった（"DATABASE_URL is required"）。SQLite 自体は動作する。*`.env.example` で修正済み。* | #248 |
| 15 | `npm run lint` と `make lint` は ESLint を呼ぶが、ESLint と Prettier は `devDependencies` に**なく**、設定ファイルもない。lint は事実上壊れている。 | #252 |
| 16 | CI は `go test ./...` と `npm run build` しか実行しない。`go vet`、`-race`、`govulncheck`、npm audit がない。 | #252 |
| 17 | `web/` に `bun.lock` と `package-lock.json` が両方あり、ルートにも `package-lock.json` がある。すでに一度ずれている（コミット `abb2cc3`）。 | #253 |
| 18 | バージョン管理テーブルのない、約 180 個のインラインマイグレーション。 | #257 |

## フロントエンド

| # | 発見 | Issue |
|---|---|---|
| 19 | フロントエンドのテストがゼロ。`CronView.vue` の crontab パーサーのような複雑なロジックがテストされていない。 | #254 |
| 20 | 巨大なビューファイル：`KafkaView.vue` 159 KB、`DockerView.vue` 150 KB、`LaravelQueueView.vue` 145 KB、`BackupView.vue` 133 KB。 | #256 |
| 21 | コードエディタが 2 種類：CodeMirror が 5 ファイル、Monaco（非常に重い）が 1 ファイル。 | （批評を参照） |
| 22 | `main.ts` で Pinia をインストールしているが、ストアが 1 つもない。 | （批評を参照） |
| 23 | プロジェクトの規約では、コンポーネントは axios ではなく composable を呼ぶことになっているが、53 のビューファイルが axios を直接使っている。 | （批評を参照） |
| 24 | `en.ts` のキーは約 100 行しかなく、UI テキストの大半はまだ英語のハードコード。 | #258 |

## アーキテクチャ

| # | 発見 | Issue |
|---|---|---|
| 25 | 接続プール、トランザクション、WebSocket セッション、スケジューラーがすべてプロセスのメモリ上にある。スケジューラーにリーダー選出がないため、レプリカが 2 つあるとすべてのジョブが 2 回実行される。 | #270 |
| 26 | `main.go` は約 2,200 行のルート登録で、すべての PR で衝突が起きやすい。 | #255 |

## 非公開で報告したセキュリティ上の発見

SQL の認可経路と、ユーザー間のトランザクション分離に関していくつかの発見があり、悪用されうるものです。詳細はあえてこの公開 Wiki に**載せず**、`SECURITY.md` に従って GitHub Security Advisory で扱います。同様の問題を見つけた場合は、公開 issue ではなく非公開で報告してください。
