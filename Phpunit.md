phpunitは、テストツールです。<br>

### 前作業
[Connect-CMSの最新版にアップデートする](https://github.com/opensource-workshop/connect-cms/wiki/Update-%28アップデート%29)

> Download the latest library using composer(composerで利用ライブラリの最新をダウンロード)
```
php -d allow_url_fopen=1 composer.phar install
// or 
composer install
```

### phpunit実行
```
// プロジェクトルートへ移動
cd /path/to/laravel

// phpunit実行
./vendor/bin/phpunit

// composerコマンドでphpunit実行（上記と同等）
composer phpunit
// or
php composer.phar phpunit

// composerコマンドで任意のファイルでphpunit実行（下記パス指定は例です。任意に変更してください）
composer phpunit -- -v tests\Unit\Migration\MigrationTraitTest.php
```

### テストケースディレクトリ

* [tests/Unit](https://github.com/opensource-workshop/connect-cms/tree/master/tests/Unit) ユニット(Unit)テスト
* [tests/Feature](https://github.com/opensource-workshop/connect-cms/tree/master/tests/Feature) 機能(Feature)テスト

## 参考リンク

* [テスト: テストの準備 6.x Laravel](https://readouble.com/laravel/6.x/ja/testing.html)
* [1. アサーション — PHPUnit latest Manual](https://phpunit.readthedocs.io/ja/latest/assertions.html)
* [3. コマンドラインのテストランナー — PHPUnit latest Manual](https://phpunit.readthedocs.io/ja/latest/textui.html)
* [PHP: ReflectionClass - Manual](https://www.php.net/manual/ja/class.reflectionclass.php)
