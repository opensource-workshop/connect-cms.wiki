### 目次

* Update(アップデート)
  * [アップデート](#アップデート)
    * [※ git checkout時に表示されるメッセージ](#-git-checkout時に表示されるメッセージ)
  * [Download the latest library using composer(composerで利用ライブラリの最新をダウンロード)](#download-the-latest-library-using-composercomposerで利用ライブラリの最新をダウンロード)
  * Laravel
    * [コンフィグキャッシュのクリア](#コンフィグキャッシュのクリア)
    * [DB migration(DBマイグレーション)](#db-migrationdbマイグレーション)
    * [Data import with seeder(seederでデータインポート)](#data-import-with-seederseederでデータインポート)
    * [※ .env手修正(1度のみ)](#env手修正1度のみ)
  * [Check site display(サイト表示確認)](#check-site-displayサイト表示確認)
* [エラー対応](#エラー対応)
  * [git pull, composer install時のエラー](#git-pull-composer-install時のエラー)
    * [対応](#対応)
  * [masterブランチでgit pull時にAborting](#masterブランチでgit-pull時にaborting)
    * [対応](#対応-1)
* メンテナンスモード
  * [メンテナンスモードON](#メンテナンスモードon)
  * [解除](#解除)
  * [参考URL](#参考url)


# Update(アップデート)

## アップデート

```
=========================
１．カレントディレクトリの移動
=========================
・Linux等へのインストールした場合：root権限ある場合
cd /var/www/html/connect-cms/

・Install-XAMPP（Windows＋XAMPP）の場合
cd  C:\sites\connect_cms_php_7427\htdocs\ 

・さくらレンタルサーバー（ディレクトリインストール）の場合
cd /home/USERNAME/connect-cms/test01

・Xserverの場合
cd /home/USERNAME/USERNAME.xsrv.jp/connect-cms

・ロリポップの場合
cd /home/users/xx/アカウント/web/connect-cms

・カラフルボックスの場合
cd /home/UserName/connect-cms/test01

他のコマンド例)
cd /var/www/html/connect-cms/
git config --global --add safe.directory /var/www/html/connect-cms/

=========================
２．アップデートの実行 ※アップデート方針に応じて対応したコマンドがあります。
=========================
# masterブランチに切替からgit pullする
git checkout master

・（パターン１）安定版（最新のバージョン）をインストールする
git pull && git checkout $(git describe --tags --abbrev=0)

・さくらレンタルサーバーの場合、最新バージョンを指定してインストールする
git pull
git describe --tags --abbrev=0
　v1.0.0　　　　　　　　←最新バージョンが表示される。
git checkout v1.0.0　　←最新バージョンを指定

・（パターン２）安定版（バージョンを指定して）をインストールする
git pull && git checkout v{version}
例）指定するバージョンが1.0.0の場合
git pull && git checkout v1.0.0

・（パターン３）開発版をインストールする
git pull

・（パターン４）Connect-CMS v2 安定版（最新のバージョン）をインストールする
git checkout master
git pull
git checkout 2
git checkout $(git describe --tags --abbrev=0)

・（パターン５）Connect-CMS v2 開発版をインストールする
git checkout master
git pull
git checkout 2

=========================
補足
=========================
・安定版
バージョンを定めて公開する、安定してご利用いただけるものが安定版です。
基本的にはこちらをご利用ください。

・開発版
リリース前の機能を試したい場合は開発版をご利用ください。
従来のインストール / アップデート方法（git pull）では、こちらが適用されます。
```

### ※ git checkout時に表示されるメッセージ

注意メッセージですのでスルーで大丈夫です。<br>
ざっくりとした内容：gitのブランチ作らずに切り替わってるよ状態（detached HEAD：切り離されたHEAD）だから注意メッセージ表示したよ

#### 注意メッセージ
```
You are in 'detached HEAD' state. You can look around, make experimental

changes and commit them, and you can discard any commits you make in this

state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may

do so (now or later) by using -c with the switch command. Example:

  git switch -c

Or undo this operation with:

  git switch -

Turn off this advice by setting config variable advice.detachedHead to false

（機械翻訳）
あなたは「切り離されたHEAD」の状態にある。あなたは「切り離されたHEAD」状態です。
この状態で行ったコミットは、ブランチに影響を与えることなく破棄できます。
ブランチに戻ることで、どのブランチにも影響を与えずにコミットを破棄できます。

作成したコミットを保持するために新しいブランチを作成したい場合は、次のようにします。

switch コマンドで -c を指定します。例

  git switch -c

あるいは、この操作を元に戻すには

  git switch -

このアドバイスを無効にするには、設定変数 advice.detachedHead を false にします。
```

## Download the latest library using composer(composerで利用ライブラリの最新をダウンロード)

```
・Linux等へのインストール：root権限ある場合
cd /var/www/html/connect-cms/
php -d allow_url_fopen=1 composer.phar install --no-dev

・Install-XAMPP（Windows＋XAMPP）の場合
cd  C:\sites\connect_cms_php_7427\htdocs\ 
C:\sites\connect_cms_php_7427\php\php -d allow_url_fopen=1 composer.phar install --no-dev

・さくらの場合
cd /home/USERNAME/connect-cms/test01
php -d allow_url_fopen=1 composer.phar install --no-dev

・Xserverの場合
cd /home/USERNAME/USERNAME.xsrv.jp/connect-cms
php -d allow_url_fopen=1 composer.phar install --no-dev

・ロリポップの場合
cd /home/users/xx/アカウント/web/connect-cms
php -d allow_url_fopen=1 composer.phar install --no-dev

・カラフルボックスの場合
cd /home/UserName/connect-cms/test01
php -d allow_url_fopen=1 composer.phar install --no-dev

他のコマンド例)
php -d allow_url_fopen=1 /usr/bin/composer install --no-dev
```

## Laravel

### コンフィグキャッシュのクリア

```
# php artisan config:clear
```

### DB migration(DBマイグレーション)

```
# php artisan migrate

**************************************
*     Application In Production!     *
**************************************

 Do you really wish to run this command? (yes/no) [no]:
 > yes        ← yes を入力
```

### Data import with seeder(seederでデータインポート)

```
# php artisan db:seed

**************************************
*     Application In Production!     *
**************************************

 Do you really wish to run this command? (yes/no) [no]:
 > yes        ← yes を入力
```

### ※ .env手修正(1度のみ)

2021-02-18 以降のアップデートの際は、`.env.example` を参考に `.env` を１度修正してください。<br>
2021-02-18 以降にConnect-CMSをインストール済みの場合は作業不要です。<br>
※ 2021-02-18 以降のConnect-CMSのLaravelバージョンは 6 です。Laravel6 は当作業不要です。

* リネーム：`QUEUE_DRIVER`を`QUEUE_CONNECTION`にリネーム
* 削除：`APP_LOG_LEVEL`
* 下記追加
```env
LOG_CHANNEL=daily
```

## Check site display(サイト表示確認)

http(https)://あなたのサイトURL/  

// If an error occurs, delete all DB tables, and then re-execute "DB migration" and "Data import with seeder"<br>
// エラーが出る場合、DBテーブルを全削除後、「DBマイグレーション」「seederでデータインポート」を再実行すると動作する

# エラー対応
## git pull, composer install時のエラー

```
$ git pull
fatal: unsafe repository ('/var/www/html/connect-cms/' is owned by someone else)
To add an exception for this directory, call:

        git config --global --add safe.directory /var/www/html/connect-cms
```

### 対応

```
// 例）Connectのインストールディレクトリが/var/www/html/connect-cmsの場合
git config --global --add safe.directory /var/www/html/connect-cms
```

## masterブランチでgit pull時にAborting

```
$ git checkout master
$ git pull
Updating 3897a58b..9abdff20
error: Your local changes to the following files would be overwritten by merge:
        app/Http/Controllers/Auth/LoginController.php
        app/Traits/Migration/MigrationNc3ExportTrait.php
Please commit your changes or stash them before you merge.
Aborting
```

### 対応

```
// 修正ファイルをstashで一時退避してからgit pull。その後stash popで元に戻す
git stash
git pull

git stash pop
```

# メンテナンスモード

### メンテナンスモードON
```
# php artisan down
```

### 解除
```
# php artisan up
```

### 参考URL

* [Laravel 8.x 設定 - メンテナンスモード](https://readouble.com/laravel/8.x/ja/configuration.html#maintenance-mode)


