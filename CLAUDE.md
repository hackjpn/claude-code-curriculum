# Claude Code マスター 10日間カリキュラム

## 概要
このリポジトリは「Claude Code マスター 10日間」研修プログラムの教材です。
非エンジニアがClaude Codeを使い、MongoDB + GitHub + Vercel でWebサービスを作れるようになることを目標とします。

## 技術スタック
- **フロントエンド**: Next.js (App Router), React, TypeScript, Tailwind CSS
- **バックエンド**: Next.js API Routes
- **データベース**: MongoDB (Mongoose)
- **デプロイ**: Vercel + GitHub
- **AI**: Claude API（Anthropic SDK）

## カスタムスキル（.claude/commands/）
- `/dev` — 仕様書から開発→デプロイまで一気通貫で実行
- `/remember` — 過去の開発コンテキストを復元

## セットアップ手順
1. このリポジトリをclone
2. `.claude/commands/` の中身を自分の `~/.claude/commands/` にコピー
3. Claude Code を起動して `/dev` や `/remember` が使えることを確認

## ルール
- 日本語でコードコメント・コミットメッセージを書く
- `.env.local` は絶対にGitにpushしない
- モバイルファーストで開発する
