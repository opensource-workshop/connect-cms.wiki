// phpcsのルール<br>
[/phpcs.xml](https://github.com/opensource-workshop/connect-cms/blob/master/phpcs.xml)

### 前作業
[Connect-CMSの最新版にアップデートする](https://github.com/opensource-workshop/connect-cms/wiki/Update-%28アップデート%29)

### PHP_CodeSniffer実行
```
// プロジェクトルートへ移動
cd /path/to/laravel

// PHP_CodeSniffer実行
./vendor/bin/phpcs --standard=phpcs.xml ./

// composerコマンドでPHP_CodeSniffer実行（上記と同等）
composer phpcs
// or
php composer.phar phpcs
```

## PHP_CodeSnifferの指摘内容を自動的に修正する

PHP_CodeSnifferで`PHPCBF CAN FIX THE x MARKED SNIFF VIOLATIONS AUTOMATICALLY` と表示された部分は、自動修正可能です。

```
// プロジェクトルートへ移動
cd /path/to/laravel

// phpcbf で自動修正
./vendor/bin/phpcbf --standard=phpcs.xml ./

// composerコマンドでphpcbf 実行（上記と同等）
composer phpcbf
// or
php composer.phar phpcbf
```

## 参考

[LaravelにPHP_CodeSnifferを導入しコーディング規約（PSR）に沿った記述を行う](https://www.ritolab.com/entry/188)
