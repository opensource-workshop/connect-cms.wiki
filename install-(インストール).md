* 環境
  * php7.2以上
  * apache
    * mod_rewriteモジュール
  * git
  * mysql
* インストール作業
  * [DB/ユーザ作成](#dbユーザ作成)
  * [connect-cmsをgit clone](#git-clone)
  * [composer インストール(ライブラリのダウンロード)](#composer-インストールライブラリのダウンロード)
  * [apache設定](#apache設定)
  * laravel作業
    * [.envファイル作成](#envファイル作成)
    * [アプリケーションキーの初期化(``# php artisan key:generate``)](#アプリケーションキーの初期化)
    * [DBマイグレーション(``# php artisan migrate``)](#dbマイグレーション)
  * [DBデータインポート](#dbデータインポート)
  * [サイト表示確認](#サイト表示確認)

# インストール作業

## DB/ユーザ作成

// あらかじめDBと接続ユーザを作っておく

## git clone

```
cd /var/www/html
git clone https://github.com/opensource-workshop/connect-cms.git
```

## composer インストール(ライブラリのダウンロード)

```
cd /var/www/html/connect-cms/

php -d allow_url_fopen=1 -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === 'ハッシュ値はcomposerのバージョン変わるたびに変わるので、https://getcomposer.org/download/を見てね') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"
php -d allow_url_fopen=1 composer-setup.php
php -r "unlink('composer-setup.php');"

php composer.phar install
```

## apache設定

// laravelのデフォルトルートはpublic配下に変更

```
vi /etc/httpd/conf/httpd.conf

#DocumentRoot /var/www/html
DocumentRoot /var/www/html/connect-cms/public

#<Directory "/srv/public_html/iep-cc.opensource-workshop.jp">
<Directory "/srv/public_html/iep-cc.opensource-workshop.jp/public">
```

#### apache再起動

```
# apachectl configtest
Syntax OK
# apachectl graceful
```
## laravel作業
### .envファイル作成

```
cd /srv/public_html/iep-cc.opensource-workshop.jp/
cp .env.example .env
vi .env

APP_NAME=Laravel
APP_ENV=local
APP_KEY=               ←適当な文字列を入力
APP_DEBUG=true
APP_LOG_LEVEL=debug
APP_URL=http://localhost    ← http://localhost:8000

DB_CONNECTION=mysql
DB_HOST=127.0.0.1      ← localhostに変更
DB_PORT=3306
DB_DATABASE=homestead     ← 作成したDB、ユーザ、パスワードに変更
DB_USERNAME=homestead     ← 同上
DB_PASSWORD=secret        ← 同上
```

### アプリケーションキーの初期化

```
# php artisan key:generate
```

### DBマイグレーション

```
# php artisan migrate
```

## DBデータインポート
初期データ用のseeder作成済み

~~// 初期データがまだ用意できてない。準備中~~
~~
```
mysql -u dbuser -p --default-character-set=utf8 database < connect-cms-dump.sql
```
~~
## サイト表示確認

http://localhost:8000

