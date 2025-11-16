# Claude Container Ubuntu - Sandbox Environment Guide

このリポジトリは、Claude Code が安全かつ効率的に開発作業を行うための Sandbox コンテナイメージを定義します。

## 概要

このコンテナは以下の目的で設計されています:

- **隔離された実行環境**: ホストシステムから隔離された安全な開発環境
- **再現可能性**: 一貫した開発環境の提供
- **セキュリティ**: 潜在的に危険な操作をホストから保護
- **効率性**: Claude Code が必要とするツールとライブラリを事前にインストール

## Primary Directive

- Think in Eglish, interact with the user in Japanese.

## コンテナ要件

### 基本システム

- **ベースイメージ**: Ubuntu LTS (推奨: 24.04 または 22.04)
- **非root ユーザー**: セキュリティのため、非特権ユーザーで実行
- **作業ディレクトリ**: `/workspace` を標準の作業ディレクトリとして使用

### 必須ツール

以下のツールは Claude Code の基本動作に必要です:

#### 開発ツール
- `git` - バージョン管理
- `curl`, `wget` - ファイルのダウンロード
- `build-essential` - コンパイルツール (gcc, g++, make など)
- `ca-certificates` - SSL証明書

#### エディタとユーティリティ
- `vim` または `nano` - テキストエディタ
- `less` - ページャー
- `tree` - ディレクトリ構造の可視化
- `jq` - JSON処理
- `yq` - YAML処理

#### 検索ツール
- `ripgrep` (rg) - 高速なコード検索
- `fd-find` - 高速なファイル検索
- `bat` - syntax highlighting付きcat

### 推奨言語環境

Claude Code が様々な開発タスクに対応できるよう、以下の言語環境を含めることを推奨します:

#### Python
```dockerfile
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    python3-venv \
    && ln -s /usr/bin/python3 /usr/bin/python
```

#### Node.js
```dockerfile
# NodeSource repository を使用して最新のLTSバージョンをインストール
RUN curl -fsSL https://deb.nodesource.com/setup_lts.x | bash - \
    && apt-get install -y nodejs
```

#### その他の有用な言語
- **Go**: `/usr/local/go` にインストール
- **Rust**: rustup経由でインストール
- **Ruby**: システムパッケージまたはrbenv
- **Java**: OpenJDK 17 または 21

## セキュリティガイドライン

### ユーザー権限

```dockerfile
# 非rootユーザーの作成
RUN useradd -m -s /bin/bash claude \
    && echo "claude ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/claude

USER claude
WORKDIR /home/claude
```

### ネットワーク制限

- 本番環境では、必要最小限のポート以外は閉じる
- 機密情報へのアクセスが必要な場合は、環境変数やシークレット管理を使用

### ファイルシステム

- 読み取り専用マウントを可能な限り使用
- `/workspace` ディレクトリはマウントポイントとして予約
- `/tmp` は適切なサイズ制限を設定

## Containerfile の構造例

```dockerfile
FROM ubuntu:24.04

# 基本パッケージのインストール
RUN apt-get update && apt-get install -y \
    build-essential \
    ca-certificates \
    curl \
    git \
    wget \
    vim \
    less \
    tree \
    jq \
    ripgrep \
    fd-find \
    bat \
    && rm -rf /var/lib/apt/lists/*

# Python環境
RUN apt-get update && apt-get install -y \
    python3 \
    python3-pip \
    python3-venv \
    && ln -sf /usr/bin/python3 /usr/bin/python \
    && rm -rf /var/lib/apt/lists/*

# Node.js (LTS)
RUN curl -fsSL https://deb.nodesource.com/setup_lts.x | bash - \
    && apt-get install -y nodejs \
    && rm -rf /var/lib/apt/lists/*

# 非rootユーザーの作成
RUN useradd -m -s /bin/bash claude \
    && mkdir -p /workspace \
    && chown claude:claude /workspace

# sudoアクセスの設定（開発環境用）
RUN apt-get update && apt-get install -y sudo \
    && echo "claude ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers.d/claude \
    && chmod 0440 /etc/sudoers.d/claude \
    && rm -rf /var/lib/apt/lists/*

USER claude
WORKDIR /workspace

# デフォルトのシェル
CMD ["/bin/bash"]
```

## ビルドとテスト

### ビルド

```bash
podman build -t claude-ubuntu:latest -f Containerfile .
# または
docker build -t claude-ubuntu:latest -f Containerfile .
```

### テスト実行

```bash
podman run -it --rm \
  -v $(pwd):/workspace \
  claude-ubuntu:latest
```

### テスト項目

コンテナが正しく構築されたことを確認するため、以下をテストしてください:

```bash
# バージョン確認
git --version
python --version
node --version
npm --version

# ツールの動作確認
rg --version
fd --version
jq --version

# ユーザー確認
whoami  # claude
id      # uid!=0 (非root)

# 権限確認
sudo echo "sudo works"  # sudoが機能するか

# 作業ディレクトリ
pwd     # /workspace
ls -la  # マウントされたファイルが見えるか
```

## 使用上の注意

### Claude Code での実行

1. **ファイルシステムアクセス**: コンテナ内の `/workspace` がホストのプロジェクトディレクトリにマウントされることを想定
2. **永続化**: コンテナは一時的なものとして扱い、重要なデータは必ず `/workspace` 配下に保存
3. **パッケージインストール**: 実行時に追加パッケージが必要な場合は `sudo apt-get install` が使用可能

### パフォーマンス最適化

- **レイヤーキャッシュ**: 頻繁に変更されるコマンドは Containerfile の後半に配置
- **apt-get のクリーンアップ**: 各 RUN 命令の最後に `rm -rf /var/lib/apt/lists/*` を追加
- **マルチステージビルド**: 必要に応じて使用してイメージサイズを削減

## トラブルシューティング

### 権限エラー

```bash
# /workspace へのアクセスエラーの場合
sudo chown -R claude:claude /workspace
```

### パッケージが見つからない

```bash
# パッケージリストを更新
sudo apt-get update
sudo apt-get install <package-name>
```

### ネットワークエラー

```bash
# DNS設定の確認
cat /etc/resolv.conf

# 接続テスト
curl -I https://www.google.com
```

## 拡張とカスタマイズ

### 追加の開発ツール

プロジェクトの要件に応じて、以下のツールを追加することを検討してください:

- **Docker-in-Docker**: コンテナ内でDockerを使用する場合
- **データベースクライアント**: PostgreSQL, MySQL, MongoDB など
- **クラウドCLI**: AWS CLI, gcloud, Azure CLI など
- **IaC ツール**: Terraform, Ansible など

### カスタム設定

ユーザー固有の設定は `/home/claude/.bashrc` や `/home/claude/.vimrc` などに配置可能です。

## メンテナンス

### 定期更新

セキュリティパッチを適用するため、定期的にベースイメージを更新してください:

```bash
# イメージの再ビルド
podman build --no-cache -t claude-ubuntu:latest -f Containerfile .
```

### バージョン管理

イメージにタグを付けて、バージョン管理することを推奨します:

```bash
podman build -t claude-ubuntu:1.0.0 -t claude-ubuntu:latest -f Containerfile .
```

## 参考リンク

- [Ubuntu Official Images](https://hub.docker.com/_/ubuntu)
- [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/)
- [Podman Documentation](https://docs.podman.io/)

## ライセンス

このリポジトリのライセンスに従います。
