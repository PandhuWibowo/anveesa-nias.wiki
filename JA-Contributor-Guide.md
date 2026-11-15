<!-- lang-bar -->
🌐 [English](EN-Contributor-Guide) · [Bahasa Indonesia](ID-Panduan-Kontributor) · [简体中文](ZH-Contributor-Guide) · **日本語**

# コントリビューターガイド

## ローカルでの起動

```bash
cp .env.example .env
make secrets            # JWT_SECRET と NIAS_ENCRYPTION_KEY を生成
# DATABASE_URL と DB_DRIVER=postgres（または mysql）を設定
make install            # npm install + go mod tidy
make dev                # バックエンド :8080 + フロントエンド :5173
```

内部データベースをすぐに用意したい場合は、`deploy/compose/docker-compose.dev-postgres.yml` で PostgreSQL を起動できます。

## 知っておくべき落とし穴

- **内部 DB には `sqlite`、`postgres`、`mysql` を使えます。** デフォルトの `.env.example` は SQLite（`DATABASE_URL=data.db`）を使っており、最も手早く始められます。
- **`npm run lint` はまだ動きません。** ESLint が `devDependencies` にないためです（#252）。当面は `npm run type-check` を使ってください。
- **`web/` には lockfile が 2 つあります。** CI は `npm ci` を使うので、`package-lock.json` を更新してください（#253）。
- **マイグレーション**：新しいテーブル/列は、冪等な文（`IF NOT EXISTS`）として `server/db/db.go` に追加します。繰り返し実行しても安全であることを確認してください。
- **`NIAS_ENCRYPTION_KEY` はちょうど 32 文字でなければなりません。** 変更すると、保存済みの認証情報が復号できなくなります。

## 機能の追加

1. **バックエンド**：`server/handlers/<feature>.go` を作成し、ハンドラーは `http.HandlerFunc` を返します。`main.go` で `requireAny(handlers.PermX)` を付けてルートを登録します。
2. **権限**：`handlers/models.go` に定数を追加し、必要に応じて `db/db.go` のロール初期データにも加えます。
3. **フロントエンド**：`web/src/views/` にビューを、`router/index.ts` にルートを作り、`navigation.ts` にエントリーを 1 つ追加します（ちょうど 1 つのセクションに、`permissionsAny` 付きで。接続ツールなら `drivers` も）。
4. **UI**：`DESIGN.md` を読んでください。空の状態には `EmptyState.vue`、接続が必要なページには `ConnectionGate.vue` を使います。
5. **テキスト**：`t('key')` を使い、キーを `locales/en.ts` に追加します。
6. **リスクのある操作**：*計画 → プレビュー → 適用/リクエスト* のパターンに従い、承認ワークフローにつなぎます。

## テスト

```bash
cd server && go test ./...
cd server && go test -run TestName ./handlers
cd web && npm run type-check
```

バックエンドのテストの多くは `_local_test.go` で終わり、ローカルのデータベースが必要です。

## セキュリティ問題の報告

公開 issue は作らないでください。`SECURITY.md` に従い、GitHub Security Advisory を使ってください。
