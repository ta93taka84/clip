# MEMORY

## 2026-12-02 技術スタック・ホスティング・DB の決定

### 決めたこと
- 技術スタック: TypeScript（フロント Next.js / 収集バッチ Node）
- ホスティング: Cloudflare（Pages + Workers Cron Triggers）
- DB: Cloudflare D1（SQLite）

### 理由（提案時の比較ポイント）
- TypeScript: フロントとバッチで言語を統一できる
- Cloudflare: Pages + Workers Cron で低コストにまとめやすい
- D1: Cloudflare ホスティングとの相性

### 採用しなかった代替案
- 技術スタック: Python 収集 + Next.js/静的サイト（言語が2つになる）
- ホスティング: Vercel / VPS・他クラウド
- DB: マネージド PostgreSQL（Supabase / Neon 等）

## 2026-12-02 クラウド環境「clip」の作成

### 決めたこと
- clip 専用の個人クラウド環境「clip」を作成（Horseracing は対象外）
- 許可ホスト: api.twitch.tv / id.twitch.tv / api.kick.com / id.kick.com / www.googleapis.com
- シークレットは環境のネットワークシークレットとして保存（ヘッダー注入）
  - api.twitch.tv: Twitch アプリアクセストークン（Bearer）
  - api.kick.com: Kick アプリアクセストークン（Bearer）
  - www.googleapis.com: YouTube API キー（X-Goog-Api-Key）
- 変数: TWITCH_CLIENT_ID（非秘密）
- セットアップスクリプトは PoC が動いてから作成

### 理由
- Default 環境は全リポジトリ共通のため、clip 固有の設定は分離する
- プロキシ注入はヘッダーのみ対応のため、client_secret ではなく発行済みトークンを保存する（トークン期限切れ時は再登録が必要）

### 採用しなかった代替案
- Default 環境への追加（他リポジトリにも影響するため）
- 何も保存せず後回し

### 未完了
- TWITCH_CLIENT_ID の値設定
- シークレット3件の登録
- Kick / YouTube でクリップ一覧が公式 API で取得できるかの PoC 検証
- デプロイ時は api.cloudflare.com の許可と API トークンが別途必要
