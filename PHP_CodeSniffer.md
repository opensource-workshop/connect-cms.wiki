// phpcsのルール<br>
[/phpcs.xml](https://github.com/opensource-workshop/connect-cms/blob/master/phpcs.xml)

### PHP_CodeSniffer実行
```
// プロジェクトルートへ移動
cd /path/to/laravel

// PHP_CodeSniffer実行
./vendor/bin/phpcs --standard=phpcs.xml ./

// composerコマンドでPHP_CodeSniffer実行（上記と同等）
composer phpcs
```

## コーディング標準の違反を自動的に修正する

PHP_CodeSnifferで`PHPCBF CAN FIX THE x MARKED SNIFF VIOLATIONS AUTOMATICALLY` と表示された部分は、自動修正可能です。

```
// プロジェクトルートへ移動
cd /path/to/laravel

// phpcbf で自動修正
./vendor/bin/phpcbf --standard=phpcs.xml ./

// composerコマンドでphpcbf 実行（上記と同等）
composer phpcbf
```

## 参考

[LaravelにPHP_CodeSnifferを導入しコーディング規約（PSR）に沿った記述を行う](https://www.ritolab.com/entry/188)
