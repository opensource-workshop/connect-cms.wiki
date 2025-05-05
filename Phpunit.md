phpunitは、テストツールです。<br>

### 前作業
1. [Connect-CMSの最新版にアップデートする](https://github.com/opensource-workshop/connect-cms/wiki/Update-%28アップデート%29)
1. [開発ライブラリ（phpunit等）を入れる](https://github.com/opensource-workshop/connect-cms/wiki/Install#1-%E9%96%8B%E7%99%BA%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AAphpunit%E7%AD%89%E3%82%92%E5%85%A5%E3%82%8C%E3%82%8B%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3)

### phpunit実行
```php
// プロジェクトルートへ移動
cd /path/to/connect-cms

// phpunit実行
./vendor/bin/phpunit
```

### composerコマンドでphpunit実行（上記と同等）
```php
// プロジェクトルートへ移動
cd /path/to/connect-cms

// composerコマンドでphpunit実行
composer phpunit
// or
php composer.phar phpunit

// composerコマンドで任意のファイルでphpunit実行（下記パス指定は例です。任意に変更してください）
// (windowsの場合)
composer phpunit -- tests\Unit\Migration\MigrationTraitTest.php
// (linuxの場合)
composer phpunit -- tests/Unit/Migration/MigrationTraitTest.php
```

### artisanコマンドでphpunit実行
```php
// プロジェクトルートへ移動
cd /path/to/connect-cms

// artisanコマンドでphpunit実行
php artisan test

// artisanコマンドで任意のファイルのphpunit実行（下記パス指定は例です。任意に変更してください）
// (windowsの場合)
php artisan test tests\Unit\Migration\MigrationTraitTest.php
// (linuxの場合)
php artisan test tests/Unit/Migration/MigrationTraitTest.php

// artisanコマンドで任意のディレクトリをまとめてphpunit実行（下記パス指定は例です。任意に変更してください）
// (windowsの場合)
php artisan test tests\Unit\Migration\
// (linuxの場合)
php artisan test tests/Unit/Migration/
```

### テストケースディレクトリ

* [tests/Unit](https://github.com/opensource-workshop/connect-cms/tree/master/tests/Unit) ユニット(Unit)テスト
* [tests/Feature](https://github.com/opensource-workshop/connect-cms/tree/master/tests/Feature) 機能(Feature)テスト

## 参考リンク

* [テスト: テストの準備 8.x Laravel](https://readouble.com/laravel/8.x/ja/testing.html)
* [1. Assertions — PHPUnit 9.6 Manual](https://docs.phpunit.de/en/9.6/assertions.html)
* [3. The Command-Line Test Runner — PHPUnit 9.6 Manual](https://docs.phpunit.de/en/9.6/textui.html)
* [PHP: ReflectionClass - Manual](https://www.php.net/manual/ja/class.reflectionclass.php)
