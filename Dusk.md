# How to test

## 目次

* [準備](#準備)
    * [開発ライブラリ インストール](#開発ライブラリ-インストール)
    * [クロームドライバーをインストール](#クロームドライバーをインストール)
    * [テストDB作成](#テストdb作成)
    * [.env.testing作成](#envtesting作成)
    * [テストDB初期化](#テストdb初期化)
* [テスト実行](#テスト実行)
    * [batでまとめてテスト実行](#batでまとめてテスト実行)
* [参考URL](#参考url)

## 準備
### 開発ライブラリ インストール

```
composer install
```

### クロームドライバーをインストール

```
php artisan dusk:chrome-driver
```

### テストDB作成

テストDB `test` を作成します。

### .env.testing作成

既にConnect-CMSがインストール済みで、`.env` がある事を前提に説明します。<br>
.envをコピーして.env.testing作成します。

```
cd /var/www/html/connect-cms/
cp .env .env.testing
vi .env.testing

DB_CONNECTION=mysql
DB_HOST=localhost
DB_PORT=3306
DB_DATABASE=test          ← 作成したテストDB(test)、ユーザ、パスワードに変更
DB_USERNAME=homestead     ← 同上
DB_PASSWORD=secret        ← 同上
```

### テストDB初期化

キャッシュクリア, データベース作り直し, データ・初期追加

```
php artisan cache:clear
php artisan config:clear
php artisan migrate:fresh --env=testing
php artisan db:seed --env=testing

// 全テーブルを空にしたいだけであれば、php artisan migrate:fresh の代わりに下記コマンドを利用
php artisan db:seed --class=TruncateAllTables --env=testing
```

## テスト実行

```
php artisan dusk tests\Browser\User\HeaderAreaTest.php --env=testing
```

※ スクリーンショットの保存先<br>
tests\Browser\screenshots


### batでまとめてテスト実行

```
tests\bin\connect-cms-test.bat

// ※ 初回はこっち
tests\bin\connect-cms-test.bat db_clear   
```

## 参考URL

* [Laravel 6.x Laravel Dusk](https://readouble.com/laravel/6.x/ja/dusk.html)
