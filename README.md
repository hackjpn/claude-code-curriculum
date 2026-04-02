# Claude Code マスター 10日間

> ゼロからWebサービスを作れるようになるカリキュラム

## セットアップ

### 1. Claude Code をインストール
```bash
npm install -g @anthropic-ai/claude-code
```

### 2. このリポジトリをclone
```bash
git clone https://github.com/hackjpn/claude-code-curriculum.git
cd claude-code-curriculum
```

### 3. カスタムスキルをコピー
```bash
cp -r .claude/commands/* ~/.claude/commands/
```

### 4. 動作確認
```bash
claude
# Claude Code が起動したら /help と入力
```

## カスタムスキル

| スキル | 説明 |
|---|---|
| `/dev` | 仕様書を渡すだけで開発→デプロイまで自動実行 |
| `/remember` | 前回の作業内容を復元 |

## 必要なアカウント（事前準備）

| サービス | URL | 用途 |
|---|---|---|
| GitHub | https://github.com | コード管理 |
| MongoDB Atlas | https://www.mongodb.com/atlas | データベース |
| Vercel | https://vercel.com | デプロイ |
| Anthropic | https://console.anthropic.com | Claude API（Day8） |

## カリキュラム概要

| Day | テーマ | アウトプット |
|---|---|---|
| 1 | Claude Codeの基本操作 | 自己紹介ページ |
| 2 | Git & GitHub | GitHubリポジトリ |
| 3 | Next.js & Vercel | 公開サイト |
| 4 | MongoDB & API | CRUD API |
| 5 | フルスタック統合 | メモアプリ |
| 6 | /dev で爆速開発 | 自動生成アプリ |
| 7 | 認証 & セキュリティ | ログイン機能 |
| 8 | AI機能 & API連携 | AI搭載アプリ |
| 9 | テスト & CI/CD | 自動テスト |
| 10 | オリジナルWebサービス | 最終成果物 |

## ライセンス
MIT
