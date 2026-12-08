# totora

旅行の予定を、日付と場所のタイムラインで一目で見られるようにするアプリです。

Web・iOS・Android で同じ体験を提供しています。

- サービス: https://totora.app
- 対応言語: 日本語・韓国語・英語
- 開発体制: 個人開発(設計・実装・運用まで一人で担当)

> このリポジトリは技術紹介用です。
>
> プロダクトのソースコードは非公開のため、ここでは構成・設計判断・開発プロセスを紹介します。

## 何を解決するか

旅行の予定は、航空券・ホテル・列車の予約メールやメモ、地図アプリに散らばりがちです。

totora は予約情報を取り込み、一本のタイムラインにまとめます。

タイムラインは「日付 > 場所 > 移動・イベント・宿泊」の階層で整理されます。

- 予約メール・PDF・スクリーンショットから予定を読み取って登録
- 移動の出発地・到着地から、どの都市・地域にいるかを自動で判断
- 同行者と旅程を共有し、同時に編集しても衝突しないように統合
- 旅行中は「今どこにいるか」をタイムライン上に表示
- 写真・支出・チェックリストを旅行ごとに記録

## 技術スタック

| 領域 | 採用技術 |
| --- | --- |
| フロントエンド | React, TypeScript, Vite, TanStack Query, React Router, Zod |
| モバイル | Capacitor(iOS・Android)、ネイティブプラグインは Swift・Java で自作 |
| バックエンド | Cloudflare Workers(TypeScript)、一部を Rust(workers-rs・axum)へ移行中 |
| データ | Cloudflare D1(SQLite)、KV、R2、Durable Objects |
| API 契約 | Protocol Buffers で型を定義し、TypeScript と Rust の両方に生成 |
| AI | Workers AI(予約書類・レシートの読み取り) |
| 外部 API | Google Places、航空便情報 API |
| 通知 | FCM(ネイティブ)、Web Push(VAPID) |
| テスト | Vitest(Workers ランタイム上で実行) |
| CI/CD | GitHub Actions、QA 環境 → 承認 → 本番・TestFlight・Firebase App Distribution |
| パッケージ管理 | pnpm ワークスペース(モノレポ) |

## アーキテクチャ

```mermaid
flowchart LR
  subgraph クライアント
    Web[Web SPA<br>React]
    iOS[iOS<br>Capacitor]
    Android[Android<br>Capacitor]
  end

  subgraph Cloudflare
    Worker[Worker<br>TypeScript]
    Rust[Worker<br>Rust]
    DO[Durable Objects<br>旅行ごとの状態・チャット]
    D1[(D1<br>旅程データ)]
    KV[(KV<br>アカウント・セッション)]
    R2[(R2<br>写真・添付)]
    AI[Workers AI]
  end

  Web --> Worker
  iOS --> Worker
  Android --> Worker
  Worker --> Rust
  Worker --> DO
  Worker --> D1
  Worker --> KV
  Worker --> R2
  Worker --> AI
  Worker --> Google[Google Places]
```

Web とアプリは同じ React のコードで動いています。

アプリは Capacitor で包み、カメラ・写真ライブラリ・生体認証・プッシュ通知などはネイティブで実装しています。

詳しくは [docs/architecture.md](docs/architecture.md) を参照してください。

## 設計で大事にしたこと

### 予約が地域を決める

ユーザーに「どの都市にいるか」を入力させません。

飛行機・列車・車などの移動の到着地から、その時点の都市・地域を決めます。

タイムラインの区切りはデータから導かれるので、手で整える必要がありません。

### タイムラインは「規則」として持つ

タイムラインの形(日付 > 場所 > 予定)を仕様書として明文化しています。

データが守るべき規則は、スキーマと検証スクリプトで機械的に確認します。

表示の不具合を、データの段階で防ぐためです。

### 同時編集の統合

同行者が同じ旅程を同時に編集しても、変更が消えないように項目単位で統合します。

保存時に「変えた項目だけ」を送り、サーバーはリビジョンを見て衝突を解きます。

### 層を分けたモノレポ

```
domain/       データの形(スキーマ・型)だけ。どこにも依存しない
libraries/    domain の上に載る汎用ロジック(統合・金額計算・時刻判定など)
services/     Web・サーバー・管理画面・ネイティブ
contracts/    API 契約(Protocol Buffers)
```

依存の向きは pnpm の厳格な依存解決で強制しています。

宣言していない境界を import すると、ビルドが失敗します。

### 段階的な移行

サーバーの一部を TypeScript から Rust へ移しています。

新しい実装を並行して用意し、同じリクエストに対する両者の応答が一致することをツールで確認してから切り替えます。

## 開発プロセス

一人で開発・運用するため、AI エージェントを役割ごとに分けて「チーム」として動かしています。

- **計画**: Issue を要件・設計・実装の単位に分解
- **実装**: Issue ごとに専用の作業ツリーでエージェントが実装し、PR を作成
- **レビュー**: 別のエージェントがレビューし、指摘の修正まで自動で回す(回数に上限を設定)
- **CI**: 静的検査・型検査・データ規則・Web・Android のビルドを分けて検証
- **リリース**: main へのマージでタグ付け → QA 環境へ自動デプロイ → 私が確認・承認 → 本番 Web とアプリを配信

私は「何を作るか」と「リリースしてよいか」の判断に集中し、それ以外の流れは自動化しています。

## 数字で見る

- コミット数: 1,300 以上(2026 年 7 月開始)
- TypeScript ファイル: 約 1,200
- テストファイル: 約 250
- データベースマイグレーション: 約 60
- GitHub Actions ワークフロー: 20 以上

## スクリーンショット

<!-- TODO: タイムライン・旅行一覧・写真アルバムの画面を追加 -->

## 連絡先

<!-- TODO: 連絡先を追加 -->
