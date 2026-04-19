# AGENTS.md

このファイルはOpenAI Codex CLIがこのリポジトリで作業する際のガイドです。

## プロジェクト概要

PHP 8.3 + nginx + MySQL を使用したLaravelプロジェクト用のDocker環境。

## 技術スタック

- **PHP**: 8.3-fpm (Composer 2.7, Node.js 24 含む)
- **Web Server**: nginx 1.25-alpine
- **Database**: MySQL 8.0
- **Framework**: Laravel (src/ に配置)
- **Port**: 80 (HTTP), 5173 (Vite/HMR), 3306 (MySQL)

## ディレクトリ構成

```
.
├── infra/
│   ├── mysql/          # MySQL設定 (my.cnf, Dockerfile)
│   ├── nginx/          # nginx設定 (default.conf, Dockerfile)
│   └── php/            # PHP設定 (Dockerfile, php.ini)
├── src/                # Laravelプロジェクト（ここにコードを配置）
├── docker-compose.yml          # 開発環境
├── docker-compose.prod.yml     # 本番環境オーバーライド
└── .env                        # 環境変数
```

## よく使うコマンド

```bash
# 開発環境の起動
docker-compose up -d

# コンテナの状況確認
docker-compose ps

# PHPコンテナに入る
docker-compose exec app bash

# Artisanコマンド
docker-compose exec app php artisan <command>

# Composerコマンド
docker-compose exec app composer <command>

# npmコマンド
docker-compose exec app npm <command>

# ログの確認
docker-compose logs -f

# 環境の停止
docker-compose down

# 本番環境の起動
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

## 環境変数

`.env.example` を `.env` にコピーして設定する:

- `DB_DATABASE` - データベース名
- `DB_USERNAME` - DBユーザー名
- `DB_PASSWORD` - DBパスワード
- `DB_ROOT_PASSWORD` - MySQLルートパスワード
- `DB_HOST` (本番) - Aurora MySQLのホスト
- `DB_PORT` (本番) - DBポート

## 注意事項

- `src/` ディレクトリにLaravelプロジェクトを配置する
- アプリケーションユーザーはUID/GID 1000 (`appuser`)
- 本番環境ではローカルMySQLを使用せずAurora MySQLを想定
- Tailwind CSS v4を使う場合は `vite.config.js` でViteのhost設定が必要
