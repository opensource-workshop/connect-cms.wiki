# How to test

## 目次

* [準備](#準備)
    * [開発ライブラリ インストール](#開発ライブラリ-インストール)
    * [クロームドライバーをインストール](#クロームドライバーをインストール)
    * [テストdb作成＆env変更](#テストdb作成env変更)
    * [DB初期化](#db初期化)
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

### テストDB作成＆.env変更

テスト実行すると、データ追加したり、DBクリアしたりするため

* 念のため現DBのバックアップを取ります。
* テストDBを作成します。
* .envを変更します。

.env 変更例
```
#DB_DATABASE=cms
DB_DATABASE=cms_test
```

### DB初期化

キャッシュクリア, データベース作り直し, データ・初期追加

```
php artisan cache:clear
php artisan config:clear
php artisan migrate:fresh
php artisan db:seed

// 全テーブルを空にしたいだけであれば、php artisan migrate:fresh の代わりに下記コマンドを利用
php artisan db:seed --class=TruncateAllTables
```

## テスト実行

```
php artisan dusk tests\Browser\User\HeaderArea.php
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
