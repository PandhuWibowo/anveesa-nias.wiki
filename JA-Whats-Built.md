<!-- lang-bar -->
🌐 [[English|EN-Whats-Built]] · [[Bahasa Indonesia|ID-Apa-yang-Sudah-Dibangun]] · [[简体中文|ZH-Whats-Built]] · **日本語**

# これまでに作ったもの

Nias のナビゲーションは、サイドバー上のいくつかの*プレイス*（place）に分かれています。各プレイスのページは、コンテンツ領域上部のタブとして表示されます。すべて `web/src/navigation.ts`（`NAV_SECTIONS`）で定義されています。⌘K でコマンドパレットを開くと、どのページにもジャンプできます。

## 簡単な年表

| 日付 | マイルストーン |
|---|---|
| 2026 年 4 月 15 日 | 初回コミット：DB クライアント、セッション、接続 |
| 2026 年 4–6 月 | Redis、MongoDB、Kafka、Laravel Queue、MFA の強制、ABAC、外部システムへのアラート（issue #32–#58） |
| 2026 年 7 月 28 日 | **1.0.0**：オープンソース化の準備（ガバナンス文書、issue テンプレート、SECURITY.md、CI） |
| 2026 年 7 月 | 1.0.x–1.2.0：sudo 昇格付き SFTP、一時停止できるアップロード、アーカイブのプレビューと展開 |
| 2026 年 8–11 月 | 多言語対応（#208）、承認ワークフローの強化（#215）、Alibaba SLS（#220）、DB Users & Grants（#229） |

## 1. 接続（アクティブな接続のドライバー名が付くプレイス）

このプレイスは選択中の接続の種類に応じて変わります。ツールは `drivers` で絞り込まれます。

**リレーショナルデータベース（PostgreSQL、MySQL/MariaDB、SQL Server、SQLite）**
- **SQL Studio**：テーブルブラウザ、SQL エディタ（CodeMirror + sql-formatter）、スキーマを考慮した補完、履歴、スニペット、複数文実行、トランザクション、インポート、行単位の編集。
- **Objects**：インデックス、ビュー、関数、トリガー。
- **ER 図**（Vue Flow）と、接続・環境をまたいだ **Schema diff**。
- **Row history**：行ごとの変更履歴。
- **Sessions**：アクティブなセッションと外部接続。
- **Logs**：スローログ、エラーログ、SQL 監査（RDS などクラウド上のソースを含む）。
- **DB Users & Grants**（PostgreSQL/MySQL）：権限マトリクス、「Grant access」ウィザード、デフォルト権限。すべての変更はまず SQL として計画され、*プレビュー*、*適用*、または*承認リクエスト*として提出できます。
- **Replication**（PostgreSQL のパブリケーション/サブスクリプション）と **Parameters**（`pg_settings` + `ALTER SYSTEM`）。

**NoSQL とメッセージング**
- **Redis**：キーのスキャンと参照、型ごとの操作。
- **Memcache**：読み取り、書き込み、フラッシュ。
- **MongoDB**：コレクション、ドキュメント、インポート/エクスポート。
- **Cassandra**：キースペースと CQL。
- **Kafka**：トピック、パーティション、コンシューマーグループ、メッセージの送受信。
- **Laravel queue**：pending、delayed、reserved、failed ジョブ、リトライ、失敗ジョブのアラート。

**検索、ログ、ストレージ**
- Elasticsearch/OpenSearch の **Indices** と **Policies**（ILM、テンプレート、シャード割り当て）、および watcher。
- Alibaba Cloud SLS の **Logs**：logstore、ヒストグラム付きクエリ、展開できる行。クライアントは SDK を使わず自前で実装。
- **Files**：オブジェクトストレージのバケットを閲覧し、バケット間で移動・転送。

## 2. Analytics（分析）

- **Overview** と **Dashboards**：テーブル、KPI、棒グラフ、横棒グラフ、折れ線、面グラフ、散布図、円グラフ、ドーナツ。PDF/PNG/Excel/CSV/SQL/JSON へのエクスポート、公開リンク、iframe 埋め込み。
- **Saved queries**：フォルダと共有機能付き。
- **Ask your data**：AI によるデータ分析。プロバイダーは `AI_API_KEY`、`AI_BASE_URL`、`AI_MODEL` で設定。

## 3. Changes（変更管理）

- **Approvals** と **Approval rules**：多段階のワークフロー。ルールに該当する非管理者の書き込みクエリは自動的に承認が必要になります。
- **Change sets**：DDL/DML の変更をまとめ、実行前にレビュー。
- **Data scripts** と **Script requests**：提出され、承認後に実行されるデータスクリプト。

## 4. Automation（自動化）

- **Schedules**：cron 形式の定期クエリ。
- **Pipelines**：データソース間のデータパイプライン。
- **Backups**：バケットへのバックアップとリストア。リストア時の列追加、インデックス、savepoint、データベース名の書き換えに対応。
- **Watchers**：データ条件の監視。

## 5. Monitoring（監視）

- **Health**、**Query performance**、**Logs (Discover)**、**Uptime**、**Infra metrics**（アノテーションとアラート付き）、**Audit log**。

## 6. Infrastructure（インフラ）

- **Servers**（SSH ホスト）：Docker、Nginx、Cron、SFTP で共有するホスト。
- **Docker**：コンテナ、イメージ、ボリューム、ネットワーク、compose、exec ターミナル。
- **Nginx**：設定管理、サイトの有効/無効、ログのストリーミング、証明書の確認、フリート全体のヘルス。
- **Cron**：SSH 経由でサーバーの crontab を直接読み書きする*ネイティブ*な crontab マネージャー。Nias のデータベースにはテーブルを持ちません。
- **Files**（SFTP）：一時停止/再開できるアップロード、sudo 昇格、アーカイブの圧縮/展開。
- **Kubernetes** と **Clusters**：Lens 風の（読み取り専用）ビューで、ノード、ワークロード、サービス、設定、イベント、ライブログ、YAML describe、exec ターミナルを提供。

## 7. Settings（設定）

- **Connections**（接続テンプレート付き）、**Users**、**Roles**、**Access groups**、**Alert channels**、**Alert history**、**AI provider**、**Security**（MFA の強制、セッションポリシー）。

## すべての機能に共通する軸

1. **ひとつの権限モデル**：アプリ権限（84 個の文字列）+ 接続ごと・SQL 操作ごとの DB 権限。
2. **ひとつの監査ログ**：ページ遷移まで記録されます（`/api/audit/access`）。
3. **どこでも承認**：クエリ、データスクリプト、DB 権限付与など、リスクのある変更は同じワークフローを通せます。
4. **暗号化された認証情報**：DB パスワード、SSH 鍵、kubeconfig、クラウドのアクセスキーは `NIAS_ENCRYPTION_KEY` で AES 暗号化して保存されます。
