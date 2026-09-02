# Docker を使った開発環境の構築（Windows 10・11）

Windows 10・11で、WSL2とDocker Desktopを使ってConnect-CMSの開発環境を構築する手順です。

- 初めて構築する場合は、[セットアップ](#セットアップ)から順に作業してください。
- 構築済みの環境を再開する場合は、[開発を再開する](#開発を再開する)を参照してください。
- 詳しい設定は、[Docker 開発環境の補足情報](Install-Docker-補足情報)を参照してください。
- エラーが発生した場合は、[Docker 開発環境のトラブルシューティング](Install-Docker-トラブルシューティング)を参照してください。
- Laravel Duskについては、[Docker で Laravel Dusk を利用する方法](Docker-で-Laravel-Dusk-を利用する方法)を参照してください。

# セットアップ

## WSL2にディストリビューションをインストールする

コマンドプロンプトまたはPowerShellを管理者権限で起動し、次のコマンドを実行します。

```bash
wsl --install -d {distribution}
```

画面の案内に従って、任意のユーザー名とパスワードを設定してください。インストールできるディストリビューションは次のコマンドで確認できます。

```bash
wsl -l -o
```

## Docker Desktopをインストールする

[Docker Desktop](https://www.docker.com/products/docker-desktop/)をダウンロードしてインストールします。

## Connect-CMSをダウンロードする

### VS CodeでWSLのターミナルを開く

1. VS Codeの拡張機能「WSL」をインストールします。
2. VS Code左下のリモート接続アイコンをクリックし、「WSL への接続」を選択します。
3. 「ターミナル」から「新しいターミナル」を選択します。

### git cloneする

WSLのターミナルで次のコマンドを実行します。

```bash
mkdir src # ディレクトリ名は任意です。
cd src
git clone https://github.com/opensource-workshop/connect-cms.git
cd connect-cms
```

> [!IMPORTANT]
> Connect-CMSはWSL側のファイルシステムに配置してください。Windows側のフォルダをシンボリックリンクで共有すると、ファイルアクセスが遅くなったり、DBコンテナが正常に起動しなかったりすることがあります。

## DockerでConnect-CMSを起動する

```bash
docker compose build
docker compose up -d
```

`The command 'docker-compose' could not be found`と表示された場合は、Docker Desktopが起動していることを確認してください。

## Connect-CMSをセットアップする

`docker/webapp/setup.sh`は、依存パッケージのインストールやLaravelの初期設定を行います。

### 初回セットアップ（既存データを削除しない）

```bash
docker compose run --rm webapp bash docker/webapp/setup.sh
```

`php artisan migrate --force`と`php artisan db:seed --force`が実行されます。

### データベースを完全に初期化する

```bash
SETUP_RESET_DB=1 docker compose run --rm webapp bash docker/webapp/setup.sh
```

互換性のため、`SETUP_MIGRATE_FRESH=1`も利用できます。

> [!WARNING]
> この操作では既存テーブルがすべて削除されます。

### シードを実行せず、マイグレーションだけを行う

```bash
SETUP_SKIP_SEED=1 docker compose run --rm webapp bash docker/webapp/setup.sh
```

### セットアップオプション

| 変数 | 役割 | デフォルト |
| --- | --- | --- |
| `SETUP_COMPOSER_FILE` | 利用するcomposerファイルを指定します。 | `PHP_INI_ENV`または`APP_ENV`が`development` / `local`のときは`composer-dev.json`、それ以外は`composer.json` |
| `SETUP_FORCE_UPDATE_ENV` | 既存の`.env`もコンテナ用の値で更新します。 | 未指定 |
| `SETUP_RESET_DB` / `SETUP_MIGRATE_FRESH` | `1` / `true` / `yes`を指定すると、DBを完全に初期化します。 | 未指定 |
| `SETUP_SKIP_SEED` | `db:seed`を実行しません。 | 未指定 |

# 動作確認

ブラウザで[http://localhost/](http://localhost/)を開き、Connect-CMSの画面が表示されれば完了です。

# 開発を再開する

1. Docker Desktopを起動します。
2. VS CodeからWSLに接続し、Connect-CMSのディレクトリを開きます。
3. WSLのターミナルでコンテナを起動します。

   ```bash
   docker compose up -d
   ```

4. 必要に応じてWebアプリケーションコンテナに入ります。

   ```bash
   docker compose exec webapp bash
   ```

5. ブラウザで[http://localhost/](http://localhost/)を開きます。

# 関連ページ

- [Docker 開発環境の補足情報](Install-Docker-補足情報)
- [Docker 開発環境のトラブルシューティング](Install-Docker-トラブルシューティング)
- [Docker で Laravel Dusk を利用する方法](Docker-で-Laravel-Dusk-を利用する方法)
