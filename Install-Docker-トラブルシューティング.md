# Docker 開発環境のトラブルシューティング

[Docker を使った開発環境の構築](Install-Docker)で発生することがあるエラーと対処方法です。

# WSLでファイルを修正した後に`Permission denied`になる

ホストとコンテナでファイルの所有者が異なっていないか確認してください。対象のファイルや生成ディレクトリを特定し、必要な範囲に限って所有者またはパーミッションを修正します。

> [!CAUTION]
> リポジトリ全体に再帰的な書き込み権限を与えると、意図しないユーザーからも変更できる状態になります。

![permission denied](https://github.com/opensource-workshop/connect-cms/wiki/images/docker/wsl/error/permission-denied.jpg)

# イメージのメタデータ取得時にタイムアウトする

```text
failed to solve: php:7-apache: failed to authorize: failed to fetch anonymous token:
dial tcp: lookup auth.docker.io: i/o timeout
```

Docker Hubへの名前解決や通信状況を確認し、必要に応じて先にイメージを取得します。

```bash
docker pull php:7-apache
docker compose up -d
```

# DB dumpのインポート時に`Cannot add foreign key constraint`になる

初期セットアップで作成した空テーブルの外部キー制約と、インポートするdumpが競合している可能性があります。既存データをバックアップしてから不要なテーブルを削除するか、DBツールの外部キー制約チェックを一時的に無効化するオプションを検討してください。

# DB起動時に`Ports are not available`になる

ホスト側の3306番ポートを別のサービスが使用しています。そのサービスを停止するか、`.env`の`DB_FORWARD_PORT`を未使用のポートへ変更してください。アプリからDBコンテナへ接続する`DB_HOST=db`と`DB_PORT=3306`は変更しません。

# `apt-get`で`Release file ... is not valid yet`になる

PCとWSLの時刻がずれている可能性があります。

```bash
sudo hwclock --hctosys
```

# `Allowed memory size ... exhausted`になる

コンテナ内の`php.ini`で、開発環境に適した上限を設定してコンテナを再起動します。

```ini
memory_limit = 512M
```

# `npm run prod`で`Permission denied`になる

`npm install`とビルドを異なるユーザーで実行すると、`node_modules`やnpmキャッシュの権限が原因で失敗することがあります。所有者と権限を確認し、同じユーザーで依存パッケージのインストールとビルドを実行してください。

```bash
npm install
npm run prod
```

# 画像アップロード時にEXIF関連の500エラーになる

```text
Reading Exif data is not supported by this PHP installation.
```

[`docker/webapp/Dockerfile`](https://github.com/opensource-workshop/connect-cms/blob/master/docker/webapp/Dockerfile)の`docker-php-ext-install`に`exif`が含まれていることを確認し、コンテナを再作成します。

```Dockerfile
RUN docker-php-ext-install -j$(nproc) gd pcntl exif
```

```bash
docker compose down
docker compose build
docker compose up -d
```
