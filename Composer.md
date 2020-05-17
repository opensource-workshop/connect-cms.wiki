Programing tips composer.

* composer scriptsで定義されているコマンドを表示
  * `composer run-script --list`
* composer.jsonのscripts定義は、`./vendor/bin`にパスが通っている。そのため、省略できる。
  * windowsでもLinuxでもcomposer scriptsを実行させるには、省略して書く。`./vendor/bin/phpcs`と記載するとwindowsのpower shellではエラーになる

## Ex Commonds

```
// composerコマンドでPHP_CodeSniffer実行（上記と同等）
composer phpcs
// or
php composer.phar phpcs

// composerコマンドで色付き(Only Linux)
composer phpcs -- --colors
// or
composer phpcs-color
```

## 参考

* [Scripts - Composer](https://getcomposer.org/doc/articles/scripts.md#writing-custom-commands)
* [composer.jsonのコマンド修正 phpcs/phpcbf powershell対応 - Pull Request - opensource-workshop/connect-cms](https://github.com/opensource-workshop/connect-cms/pull/325/files#diff-b5d0ee8c97c7abd7e3fa29b9a27d1780R56)
* [connect-cms/composer.json](https://github.com/opensource-workshop/connect-cms/blob/master/composer.json#L56)

