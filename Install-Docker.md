# 概要

Windows10・11で**開発環境**をDockerで構築する手順です。

- 初めて構築
  - [セットアップ](#セットアップ) から順に作業する
- 既に構築済み
  - [参考：１度作った環境で開発を再開する](#参考１度作った環境で開発を再開する) を参照する
- その他
  - [phpのバージョンを切り替える場合](#phpのバージョンを切り替える場合) 
  - [DB情報](#DB情報) 
  - [apache, php等のログ確認](#参考apachephp等のログ確認) 
  - [docker-composeの停止コマンド等](#参考docker-composeコマンド) 
  - [エラー対応：WSLでファイル修正したらpermission denied](#エラー対応wslでファイル修正したらpermission-denied)


# セットアップ
## WSL2にディストリビューションをインストールする

コマンドプロンプト、もしくはPowerShellを管理者権限で起動し、インストールしてください。

``` bash
wsl --install -d {distribution}
```

任意のユーザー、パスワードを入力すれば完了です。

参考：以下のコマンドでインストール可能なディストリビューションを確認できます。

``` bash
wsl -l -o
```

## Docker Desktopをインストールする

Docker公式サイトからダウンロード、インストールをしてください。  
[Docker Desktop for Mac and Windows | Docker](https://www.docker.com/products/docker-desktop)

## Connect-CMSをダウンロードする

WSLのターミナルにて、Connect-CMSをgit cloneして、ソースコードをダウンロードします。

### VS CodeでWSLのターミナルを開く

以下の手順でターミナルを開きます。

1. VS Codeの拡張機能で「WSL」 をインストールする
2. VS Codeの左下「><」をクリック、「WSL への接続」を選択しWSLに入る
3. ターミナル(T) -> 新しいターミナル でWSLのターミナルを開く

### git clone

Connec-CMSのソースコードをダウンロードします。

``` bash
mkdir src # お好きなディレクトリにgit clone してください。
cd src
git clone https://github.com/opensource-workshop/connect-cms.git
cd connect-cms
```

※ 「注意」connect-cmsをwindows側のフォルダに配置して、シンボリックリンクで共有はしない方がよいです。DockerはLinuxのため、windowsとのファイルのやり取りは都度変換が走って遅いです。また db のファイル永続化がうまくいかず、db コンテナが再起動を繰り返す挙動になりました。

## DockerでConnect-CMSを立ち上げる

Docker Composeを利用して、WEB、DB、メールサーバーを立ち上げます。

``` bash
docker compose build
docker compose up -d
```

※ docker-composeが無い場合（`The command 'docker-compose' could not be found`エラー）、Docker Desktopを起動すれば使えるようになります。

## Connect-CMSをセットアップする

### Docker `webapp` コンテナのセットアップオプション

`docker/webapp/setup.sh` は Web アプリケーションコンテナの初期化時に実行され、依存パッケージのインストールや Laravel の初期設定を自動化します。  
以下の環境変数を設定することで挙動をカスタマイズできます。

| 変数 | 役割 | デフォルト |
| --- | --- | --- |
| `SETUP_COMPOSER_FILE` | 利用する composer ファイルを明示的に指定します。 | 未指定の場合、`PHP_INI_ENV` または `APP_ENV` が `development` / `local` のとき `composer-dev.json`、それ以外は `composer.json` を使用 |
| `SETUP_FORCE_UPDATE_ENV` | 既存の `.env` に対してもコンテナ用の値を上書きします。 | 未指定 |
| `SETUP_RESET_DB` / `SETUP_MIGRATE_FRESH` | いずれかが `1` / `true` / `yes` の場合、`php artisan migrate:fresh --seed --force` を実行してデータベースを初期化します。 | 未指定（安全な `migrate` + `db:seed` のみ） |
| `SETUP_SKIP_SEED` | `db:seed` の実行をスキップします。 | 未指定（`db:seed --force` を実行） |

### 典型的な使い方

#### 初回セットアップ（安全な更新）
```
docker compose run --rm webapp bash docker/webapp/setup.sh
```
データベースには `php artisan migrate --force` および `php artisan db:seed --force` が実行されます。既存データは削除されません。

#### データベースを完全に初期化したい場合
```
SETUP_RESET_DB=1 docker compose run --rm webapp bash docker/webapp/setup.sh
```
または互換性のために `SETUP_MIGRATE_FRESH=1` を利用できます。  
この場合は **既存テーブルがすべて削除されます**。

#### シードを抑止してマイグレーションだけ行う場合
```
SETUP_SKIP_SEED=1 docker compose run --rm webapp bash docker/webapp/setup.sh
```

これらのオプションを組み合わせることで、環境や目的に応じた初期化フローを柔軟に構成できます。

# 動作確認

ブラウザから[localhost](http://localhost/)を確認してください。
Connect-CMSの画面が確認出来れば完了です。

ソースコードを修正したい場合は、このままVSCのリモートウィンドウで進めると便利です。  
もちろん、githubへpushできます。

# Docker で Laravel Dusk を利用する方法

`docker-compose.yml` には E2E テスト用の `dusk` サービス（Selenium Standalone Chrome）が含まれています。  
本番開発用の `webapp` サービスとは分離されており、通常の `docker compose up` では起動しないよう `profiles` で制御しています。

## Dusk サービスの起動
```
# Dusk プロファイルを有効にして起動
docker compose --profile dusk up -d dusk

# webapp と合わせて起動したい場合
docker compose --profile dusk up -d webapp dusk
```

`webapp` コンテナには既定で `DUSK_DRIVER_URL=http://dusk:4444/wd/hub` が設定されているため、Dusk テストを走らせる際は上記コマンドで Selenium を起動しておけばそのまま接続できます。

## Dusk サービスの停止
```
docker compose --profile dusk stop dusk
```
または本体ごと停止する場合は `docker compose down` を実行してください。

## ブラウザ画面の確認（VNC/noVNC）
- VNC クライアントで接続する場合: `localhost:${DUSK_VNC_PORT:-5900}` を指定します（パスワードなし）。  
- ブラウザから確認したい場合: `http://localhost:${DUSK_NOVNC_PORT:-7900}` にアクセスすると noVNC 画面でブラウザ操作をライブ観察できます。

> `docker-compose.yml` では各ポート番号を環境変数で上書き可能です。必要に応じて `.env` や `docker compose` 実行時に変更してください。

## よくある質問
- **なぜデフォルトで起動しなくなったのか？**  
  Selenium イメージの取得やヘルスチェックに失敗すると webapp の起動まで阻害してしまうためです。必要なときだけ `--profile dusk` を指定することで、通常の開発フローへの影響を避けています。

- **任意のブラウザ設定を追加したい**  
  `docker-compose.override.yml` を作成し、`dusk` サービスに追加の環境変数やボリュームを上書きしてください。

# 参考：１度作った環境で開発を再開する

1. Docker Desktopを起動
1. VS CodeでWSLのターミナルを開く
    1. VS Code起動
    1. 「Remote Explore」＞（Remote Explore上部）のセレクトボックス「WSL Tergets」選択
    1. Connect環境を選んで開くとVS Code「WSLのConnect環境」が開く
        1. その環境で `Ctrl＋@` でWSLのターミナル起動
1. WSLのターミナルで操作
    1. DockerでConnect-CMSを立ち上げる
        * `docker compose up -d`
    1. コンテナに入る
        * `docker exec -it webapp bash`
1. [localhost](http://localhost/)でConnect-CMSが見れる

# 他、やっておいたほうがよいこと

## git設定 (WSL)

``` bash
# github の ユーザー名、メールアドレスを設定
# これをやらないと、githubでcommit log がgithubのアカウントと紐づかないです
git config --global user.name {username}
git config --global user.email "{mail address}"
```

``` bash
# 改行コードの自動変換 OFF
git config --global core.autocrlf false
```

## Dockerがメモリを食いすぎてPCが重い場合

メモリが16GBあれば問題なさそうですが、8GBだと激重になることがあります。  
そういうときは、WSLが使えるメモリを制限することで解消します。

[Qiita 結論: 暫定対処でメモリサイズを固定する](https://qiita.com/yoichiwo7/items/e3e13b6fe2f32c4c6120#%E7%B5%90%E8%AB%96-%E6%9A%AB%E5%AE%9A%E5%AF%BE%E5%87%A6%E3%81%A7%E3%83%A1%E3%83%A2%E3%83%AA%E3%82%B5%E3%82%A4%E3%82%BA%E3%82%92%E5%9B%BA%E5%AE%9A%E3%81%99%E3%82%8B)

Windowsにある.wslconfigを修正します。  
メモリ8GBのPCでは、2GBでちょうどよかったです。

%USERPROFILE%\.wslconfig

``` bash
[wsl2]
memory=2GB
swap=0
```

## phpのバージョンを切り替える場合

### Connect-CMSのDockerfile修正

[Connect-CMS/docker/app/Dockerfile](https://github.com/opensource-workshop/connect-cms/blob/master/docker/app/Dockerfile)
```Dockerfile
#FROM php:7-apache
FROM php:8.1-apache
```
* Dockerfile の`FROM`で記載する文字は、[Docker Hubのphp公式イメージ](https://hub.docker.com/_/php) 参照
  * `php:<version>-apache`の場合の有効な`<version>`は、[Tagsページをapacheで絞り込み](https://hub.docker.com/_/php/tags?page=1&name=apache)で確認できます。

### コンテナ再作成

``` bash
# appコンテナからログアウト後

docker pull php:8.1-apache
docker compose build
docker compose up -d
```

### app コンテナに入ってphpのバージョン確認

``` bash
# appコンテナにログイン
docker exec -it app bash

# appコンテナ内
php -v

PHP 8.1.10 (cli) (built: Sep  1 2022 21:16:25) (NTS)
Copyright (c) The PHP Group
Zend Engine v4.1.10, Copyright (c) Zend Technologies

# 初期セットアップ
bash /var/www/html/connect-cms/docker/app/setup.sh
```

これでphpが切り替わりました。

## DuskテストをDockerで行う場合

下記作業が必要です。

1. Duskの準備
1. docker-compose.yml の修正、ビルド
1. .env と .env.dusk.local の修正
1. Dusk実行

### Duskの準備

[Duskの準備](https://github.com/opensource-workshop/connect-cms/wiki/Dusk#準備) を参照して準備を行う。<br>
マイグレーション等の実行は、コンテナ内から行う。<br>
<br>
※ 参考：(コンテナ外から) appコンテナに入る<br>

```shell
docker exec -it app bash
```

※ 参考：テストDB作成

```shell
### (コンテナ外から) dbコンテナに入る
docker exec -it db bash

### mysqlへ接続
mysql -u root -p
Enter password: 

### `test` DB作成と確認
MySQL> CREATE DATABASE test;
MySQL> SHOW databases;
```

※ 参考：(コンテナ内) マイグレーション等を実行する例

```shell
### (connect-cmsディレクトリに移動すると)
cd /var/www/html/connect-cms

### (php artisanコマンドを実行できる)
php artisan config:clear
php artisan migrate --env=dusk.local
php artisan db:seed --env=dusk.local
```

### docker-compose.yml の修正、ビルド

<details>
<summary>docker-compose.yml 修正内容</summary>

```yml
services:
    app:
        container_name: app
        build: ./docker/app
        volumes:
            - .:/var/www/html/connect-cms
        ports:
            - 80:80
        environment:
            # DB_USERNAME: JohnDoe   # ←コメントアウト。Dusk実行＞.env自動切り替わり時の値を反映させるため
            # DB_PASSWORD: foobar    # ←コメントアウト。同上
            # DB_DATABASE: connect   # ←コメントアウト。同上
            TZ: 'Asia/Tokyo'
#
# (省略)
#
# （↓最下部に追記）
    selenium:
        container_name: selenium
        image: selenium/standalone-chrome-debug
        ports:
          - 4444:4444
        depends_on:
          - app
        privileged: true
```
</details>

#### コンテナのビルド

コンテナ外で操作

```shell
### ビルド
docker-compose build

### 起動
docker-compose up -d
```

## .env と .env.dusk.local の修正

<details>
<summary>.env 修正内容</summary>

```env
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
# DB_DATABASE=$DB_DATABASE     # ←コメントアウト
# DB_USERNAME=$DB_USERNAME     # ←コメントアウト
# DB_PASSWORD=$DB_PASSWORD     # ←コメントアウト
DB_DATABASE=connect            # ←追記
DB_USERNAME=JohnDoe            # ←追記
DB_PASSWORD=foobar             # ←追記
```
</details>

<details>
<summary>.env.dusk.local 修正内容</summary>

```env
# APP_URL=http://localhost     # ←コメントアウト
APP_URL=http://app             # ←追記 (appはコンテナ内から見えるコンテナ名)
#
# (省略)
#
DB_CONNECTION=mysql
DB_HOST=db
DB_PORT=3306
# DB_DATABASE=$DB_DATABASE     # ←コメントアウト
# DB_USERNAME=$DB_USERNAME     # ←コメントアウト
# DB_PASSWORD=$DB_PASSWORD     # ←コメントアウト
DB_DATABASE=test               # ←追記（任意のテストDB名）
DB_USERNAME=root               # ←追記
DB_PASSWORD=hogehoge           # ←追記

DUSK_DRIVER_URL=http://selenium:4444/wd/hub

# dusk use uploads dir.
UPLOADS_DIRECTORY_BASE=uploads_dusk/        ← これがないと、本番用uploads フォルダにテストの画像が追加されます。
```
</details>

### Dusk実行

(コンテナ外から) appコンテナに入る

```shell
docker exec -it app bash
```

(コンテナ内) Dusk実行

```shell
cd /var/www/html/connect-cms

### Linux+Dockerの場合
APP_ENV=local php artisan dusk tests/Browser/Manage/IndexManageTest.php
```

#### 参考リンク

* [Laravel Dusk+Dockerでブラウザテスト環境を作る](https://qiita.com/ryo3110/items/9a67267871d291d0e2a7)

# DB情報

* [docker-compose.yml](https://github.com/opensource-workshop/connect-cms/blob/master/docker-compose.yml) 参照

# 参考
## 参考URL

* [WSL のインストール | Microsoft Docs](https://docs.microsoft.com/ja-jp/windows/wsl/install#change-the-default-linux-distribution-installed)
* [docker compose コマンド| Docker ドキュメント](https://matsuand.github.io/docs.docker.jp.onthefly/engine/reference/commandline/compose/)
* [Docker入門（第六回）〜Docker Compose〜 | さくらのナレッジ](https://knowledge.sakura.ad.jp/16862/)

## 参考：docker-composeコマンド

```
// 起動
docker-compose up -d

// 起動状態 確認
docker-compose ps

// コンテナID 確認
docker ps

// 停止
docker-compose stop

// コンテナ削除
docker-compose rm

// イメージも合わせて削除
docker-compose down --rmi all
```

## 参考：apache,php等のログ確認
### 方法１：docker-composeコマンドで確認

```
docker-compose logs -f app
```

### 方法２：Docker Desktopで確認

* (左側) Containers＞app （行）縦･･･押下＞View details押下

# エラー対応
## エラー対応：WSLでファイル修正したらpermission denied

git pull等でファイルの書きこみpermission が無くなった場合、書きこみができずにエラーになります。<br />
その場合はコンテナ内で下記コマンド例を参考に、パーミッション変更やファイルオーナーを修正するとエラーが解消します。<br />
```
chmod o+w -R /var/www/html/connect-cms/
```
### 画像：permission deniedエラー
![permission denied](https://github.com/opensource-workshop/connect-cms/wiki/images/docker/wsl/error/permission-denied.jpg)

## エラー対応：`docker-compose up -d` で `ERROR [app internal] load metadata for docker.io/library/php:7-apache`

### 対応

docker composeする前に、先に各イメージをpullしておく
```
docker pull php:7-apache
```

### エラーログ
```
akagane99@vaiof14:~/connect-cms-docker$ docker-compose up -d
[+] Building 10.7s (2/2) FINISHED                                                                                                                                                              docker:default
 => [app internal] load build definition from Dockerfile                                                                                                                                                 0.0s
 => => transferring dockerfile: 1.48kB                                                                                                                                                                   0.0s
 => ERROR [app internal] load metadata for docker.io/library/php:7-apache                                                                                                                               10.7s
------
 > [app internal] load metadata for docker.io/library/php:7-apache:
------
failed to solve: php:7-apache: failed to authorize: failed to fetch anonymous token: Get "https://auth.docker.io/token?scope=repository%3Alibrary%2Fphp%3Apull&service=registry.docker.io": dial tcp: lookup auth.docker.io on 172.19.64.1:53: read udp 172.19.73.60:52132->172.19.64.1:53: i/o timeout
```
### 情報源

- [徳丸本の実習環境をDocker Desktop for windowsを使用し構築してみた](https://zenn.dev/akky1115/articles/fd262303f32c30)

## エラー対応：DB dumpをインポート時に`Cannot add foreign key constraint`エラー

- 初期セットアップで、DBテーブルを作成後、他環境のDB dumpファイルをインポート時に発生

### 原因

- 初期セットアップの空テーブルの外部キー制約にひっかかり、DBインポート時に外部キー制約が発生していた

### 対応

- (方法1) 一旦DBテーブルを全削除後、再度インポートで解消
- (方法2) インポート時にforeign key制約を外すオプションがあれば、それを指定する。

## エラー対応：Dockerのdb起動時に Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:3306

- エラー内容
  - Error response from daemon: Ports are not available: exposing port TCP 0.0.0.0:3306 -> 0.0.0.0:0: listen tcp 0.0.0.0:3306: bind: Only one usage of each socket address (protocol/network address/port) is normally permitted.

### 原因

- 3306 ポートが既に別サービスで使われている。

### 対応

- ポートを使っている別サービスを止めて、Dockerのdbを再度起動する。

## エラー対応：buildのときに apt-get でエラーになる

- エラー内容
  - #6 2.696 E: Release file for http://deb.debian.org/debian-security/dists/bullseye-security/InRelease is not valid yet (invalid for another 4h 46min 16s). Updates for this repository will not be applied.
  - #6 2.696 E: Release file for http://deb.debian.org/debian/dists/bullseye-updates/InRelease is not valid yet (invalid for another 2h 22min 27s). Updates for this repository will not be applied.

### 原因

PC と WSL で時刻がずれている

### 対応

WSL でコマンドを実行して時刻を合わせる

``` bash
sudo hwclock --hctosys`
```

## エラー対応：`Allowed memory size of xxx bytes exhausted (tried to allocate xxx bytes)`エラー

### 対応

- コンテナ内でphp.iniの以下を変更
```
vi /usr/local/etc/php/php.ini

memory_limit = 512M
```

- コンテナ再起動

## エラー対応：npm run prod実行時のPermission denied対応

### 対応

#### npm コマンドの有効化

[Connect-CMS/docker/app/Dockerfile](https://github.com/opensource-workshop/connect-cms/blob/master/docker/app/Dockerfile)
```Dockerfile
RUN apt-get update \
&& apt-get install -y \
git \
zip \
unzip \
vim \    # ←末尾\追加
nodejs \ # ←追記
npm      # ←追記

# （以下追記）
# npm アップデート
RUN npm install -g n && n stable
RUN npm install -g npm@latest

# npm run prod Permission denied対策
RUN npm config set cache /tmp --global
```

#### コンテナ再作成

``` bash
# appコンテナからログアウト後

docker-compose down
docker-compose build
docker-compose up -d

# appコンテナにログイン
docker exec -it app bash
```

#### コンテナ内でコマンド実行

```shell
# （※ 既にあれば一度 node_modules をフォルダごと削除）
cd /var/www/html/connect-cms/
rm -rd ./node_modules

# 依存パッケージを再インストール 
npm install

npm run prod
```

### エラー1 [Error: EACCES: permission denied, scandir '/root/.npm/_logs']

```shell
root@2fa0658c3496:/var/www/html/connect-cms# npm run prod

> prod
> npm run production

glob error [Error: EACCES: permission denied, scandir '/root/.npm/_logs'] {
  errno: -13,
  code: 'EACCES',
  syscall: 'scandir',
  path: '/root/.npm/_logs'
}

> production
> mix --production

sh: 1: mix: Permission denied
npm ERR! code 126
npm ERR! path /var/www/html/connect-cms
npm ERR! command failed
npm ERR! command sh -c mix --production
npm ERR! code 126
npm ERR! path /var/www/html/connect-cms
npm ERR! command failed
npm ERR! command sh -c npm run production

npm ERR! A complete log of this run can be found in:
npm ERR!     /root/.npm/_logs/2025-02-19T06_37_11_680Z-debug.log
```

### エラー2 sh: 1: mix: Permission denied

```shell
root@2fa0658c3496:/var/www/html/connect-cms# npm run prod

> prod
> npm run production


> production
> mix --production

sh: 1: mix: Permission denied
npm ERR! code 126
npm ERR! path /var/www/html/connect-cms
npm ERR! command failed
npm ERR! command sh -c mix --production

npm ERR! A complete log of this run can be found in:
npm ERR!     /tmp/_logs/2025-02-19T06_43_25_281Z-debug.log
npm ERR! code 126
npm ERR! path /var/www/html/connect-cms
npm ERR! command failed
npm ERR! command sh -c npm run production

npm ERR! A complete log of this run can be found in:
npm ERR!     /tmp/_logs/2025-02-19T06_43_25_299Z-debug.log
```

#### 情報源

* [【解決】Typescript(Node.js)でビルドエラー "Permission denied ubuntu"](https://inno-tech-life.com/dev/js/ts-error-permission-denied/)
    * > 原因としては、npm install したときのユーザー と ビルドしたユーザーが異なる場合に起きます。

## エラー対応：画像アップロードで500エラー対応（Reading Exif data is not supported by this PHP installation.）

### 対応

#### phpのexif有効化

[Connect-CMS/docker/app/Dockerfile](https://github.com/opensource-workshop/connect-cms/blob/master/docker/app/Dockerfile)
```Dockerfile
RUN apt-get update \
（略）
    && docker-php-ext-install -j$(nproc) gd pcntl exif      # ←末尾exif追加
```

#### コンテナ再作成

``` bash
# appコンテナからログアウト後

docker-compose down
docker-compose build
docker-compose up -d

# appコンテナにログイン
docker exec -it app bash
```

### エラー詳細

```log
[2025-05-02 09:23:38] production.ERROR: Reading Exif data is not supported by this PHP installation. {"userId":1,"exception":"[object] (Intervention\\Image\\Exception\\NotSupportedException(code: 0): Reading Exif data is not supported by this PHP installation. at /var/www/html/connect-cms/vendor/intervention/image/src/Intervention/Image/Commands/ExifCommand.php:22)
[stacktrace]
#0 /var/www/html/connect-cms/vendor/intervention/image/src/Intervention/Image/AbstractDriver.php(94): Intervention\\Image\\Commands\\ExifCommand->execute(Object(Intervention\\Image\\Image))
#1 /var/www/html/connect-cms/vendor/intervention/image/src/Intervention/Image/Image.php(108): Intervention\\Image\\AbstractDriver->executeCommand(Object(Intervention\\Image\\Image), 'exif', Array)
#2 /var/www/html/connect-cms/vendor/intervention/image/src/Intervention/Image/Commands/OrientateCommand.php(15): Intervention\\Image\\Image->__call('exif', Array)
#3 /var/www/html/connect-cms/vendor/intervention/image/src/Intervention/Image/AbstractDriver.php(94): Intervention\\Image\\Commands\\OrientateCommand->execute(Object(Intervention\\Image\\Image))
#4 /var/www/html/connect-cms/vendor/intervention/image/src/Intervention/Image/Image.php(108): Intervention\\Image\\AbstractDriver->executeCommand(Object(Intervention\\Image\\Image), 'orientate', Array)
#5 /var/www/html/connect-cms/app/Http/Controllers/Core/UploadController.php(795): Intervention\\Image\\Image->__call('orientate', Array)
#6 /var/www/html/connect-cms/app/Http/Controllers/Core/UploadController.php(613): App\\Http\\Controllers\\Core\\UploadController->postFile(Object(Illuminate\\Http\\Request))
(略)
```

#### 情報源

* [docker上のPHPでEXIFを使えるようにする - ソフラボの技術ブログ](https://shinsuke789.hatenablog.jp/entry/2020/06/15/100000)
