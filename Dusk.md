# How to test

## 目次

* [準備](#準備)
    * [開発ライブラリ インストール](#開発ライブラリ-インストール)
    * [クロームドライバーをインストール](#クロームドライバーをインストール)
    * [テストDB作成](#テストdb作成)
    * [.env.dusk.local作成](#envdusklocal作成)
    * [テストDB初期化](#テストdb初期化)
* [テスト実行](#テスト実行)
    * [クラス指定して１つだけテスト実行](#クラス指定して１つだけテスト実行)
    * [グループ指定でまとめてテスト実行](#グループ指定でまとめてテスト実行)
    * [tests\Browser 配下のファイル末尾Test.phpを全てテスト実行](#testsbrowser-配下のファイル末尾testphpを全てテスト実行)
    * [失敗したテストを再実行](#失敗したテストを再実行)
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

### .env.dusk.local作成

既にConnect-CMSがインストール済みで、`.env` がある事を前提に説明します。<br>
`.env` をコピーして `.env.dusk.local` 作成します。

```
cd /var/www/html/connect-cms/
cp .env .env.dusk.local
vi .env.dusk.local

APP_DEBUG=false          ← APP_DEBUGはfalseにします。一部テストで画面下部のボタンとdebbugerが被って、ボタンが押せない判定になりテストがエラーになるためです。

APP_URL=http://localhost     ← この値は、ブラウザからアクセスするアプリケーションで使用するURLと一致させます。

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
php artisan migrate:fresh --env=dusk.local
php artisan db:seed --env=dusk.local

// 全テーブルを空にしたいだけであれば、php artisan migrate:fresh の代わりに下記コマンドを利用
php artisan db:seed --class=TruncateAllTables --env=dusk.local
```

## テスト実行

### クラス指定して１つだけテスト実行

```
php artisan dusk tests\Browser\User\HeaderArea.php
```
※ スクリーンショットの保存先<br>
tests\Browser\screenshots

※ duskの場合、`--env=dusk.local` を指定しなくても、`.env.dusk.local` があれば自動的に `.env` にその設定が反映されます。

### グループ指定でまとめてテスト実行

```
### 一般プラグインのテスト
php artisan dusk --group=user

### 管理プラグインのテスト
php artisan dusk --group=manage

### コアのテスト
php artisan dusk --group=core
```

### tests\Browser 配下のファイル末尾Test.phpを全てテスト実行

```
php artisan dusk
```

### 失敗したテストを再実行

```
php artisan dusk:fails
```

### batでまとめてテスト実行

```
> tests\bin\connect-cms-test.bat

// ※ 初回はこっち
> tests\bin\connect-cms-test.bat db_clear   
```

## 参考URL

* [Laravel 6.x Laravel Dusk](https://readouble.com/laravel/6.x/ja/dusk.html)
* [データベースのテスト 6.x Laravel](https://readouble.com/laravel/6.x/ja/database-testing.html)

