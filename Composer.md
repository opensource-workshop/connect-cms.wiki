
* [Programing tips composer.](#programing-tips-composer)
  * [Ex Commonds](#ex-commonds)
  * [関連ページ](#関連ページ)
  * [参考URL](#参考URL)
* [composer自体のインストール](#composer自体のインストール)
  * [インストール](#インストール)
  * [Composerのメインリポジトリ](#composerのメインリポジトリ)
  * [ファイル説明](#ファイル説明)
  * [コマンド](#コマンド)
  * [参考：composerのバージョニング](#参考composerのバージョニング)
  * [参考：composerとnpmのバージョニング](#参考composerとnpmのバージョニング)
  * [参考URL](#参考url-1)

# Programing tips composer.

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
```

## 関連ページ

[[phpcs]]

## 参考URL

* [Scripts - Composer](https://getcomposer.org/doc/articles/scripts.md#writing-custom-commands)
* [composer.jsonのコマンド修正 phpcs/phpcbf powershell対応 - Pull Request - opensource-workshop/connect-cms](https://github.com/opensource-workshop/connect-cms/pull/325/files#diff-b5d0ee8c97c7abd7e3fa29b9a27d1780R56)
* [connect-cms/composer.json](https://github.com/opensource-workshop/connect-cms/blob/master/composer.json#L56)

# composer自体のインストール

composerとは、PHPの依存管理ツールです。php版のyum, apt-getみたいなものです。

利用すると、phpライブラリのバージョンアップに伴う入れ替えが楽々です。

## インストール

### Windows

Manual DownloadのLatest Snapshotで`composer.phar`をダウンロードして配置

https://getcomposer.org/download/

### Linux

コマンドでインストール。コマンドはリンク先を参照

https://getcomposer.org/download/

#### php.ini allow_url_fopen=0の時は、下記2行を-dオプションでphp_iniの値を指定する

```
php -d allow_url_fopen=1 -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"
php -r "if (hash_file('SHA384', 'composer-setup.php') === 'ハッシュ値はcomposerのバージョン変わるたびに変わるので、https://getcomposer.org/download/を見てね') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"

### カレントディレクトリにダウンロードする場合
php -d allow_url_fopen=1 composer-setup.php --1

### /usr/bin/composerとしてダウンロードする場合、composerコマンド利用可能になる (Only Linux)
php -d allow_url_fopen=1 composer-setup.php --install-dir=/usr/bin --filename=composer --1

php -r "unlink('composer-setup.php');"
```

## Composerのメインリポジトリ

ComposerのメインリポジトリはPackagistです。<br>
`composer install`や`composer update`をすると、Packagistを見て該当バージョンをダウンロードしてきます。<br>

#### 例

https://packagist.org/packages/laravel/laravel

## ファイル説明

* composer.json：composerの定義ファイル。これを基にダウンロードしてくる
  * [connect-cms/composer.json](https://github.com/opensource-workshop/connect-cms/blob/master/composer.json)
* composer.lock：composerでダウンロードしたバージョンを記録したファイル。これを共有することで、プロジェクトのメンバーと同一バージョンをそろえる事ができる
  * [connect-cms/composer.lock](https://github.com/opensource-workshop/connect-cms/blob/master/composer.lock)

## コマンド

### // composer.jsonに記載されている内容、もしくはcomposer.lockに記載されている内容に従って、パッケージをインストールします
githubから最新のリリースバージョンを取得します。
```
$ php composer.phar install
```


### // composer.jsonに記載されている内容で、本番運用で開発ライブラリ不要の時は`--no-dev`付ける
本番運用ならこっち。開発ライブラリ（phpunit等）を入れないバージョン
```
$ php -d allow_url_fopen=1 composer.phar install --no-dev
```

### // 必須ライブラリの追加

```
$ composer require setasign/fpdi

// Out of memoryエラーの場合
$ php -d memory_limit=-1 composer.phar require setasign/fpdi
```

### // composer update

```
$ composer update

// Out of memoryエラーの場合
$ php -d memory_limit=-1 composer.phar update
```

## 参考：composerのバージョニング

指定|対象のバージョン
---|---
2.0.5|2.0.5
2.0.*|2.0.0以上、2.1.0未満
2.*|2.0.0以上、3.0.0未満
^2.0|2.0.0以上、3.0.0未満
^2.0.5|2.0.5以上、3.0.0未満
^0.2|0.2.0以上、0.3.0未満
^0.0.5|0.0.5以上、0.0.6未満
~2.0|2.0.0以上、3.0.0未満
~2.0.5|2.0.5以上、3.0.0未満
2.*@dev(開発バージョンも対象にする)|2.0.0-dev(例)
dev-master|1.0.0未満(開発中のバージョン)

* [composerにおけるバージョン番号指定](https://qiita.com/ritukiii/items/7bb73fd8e383fb350a1d#composer%E3%81%AB%E3%81%8A%E3%81%91%E3%82%8B%E3%83%90%E3%83%BC%E3%82%B8%E3%83%A7%E3%83%B3%E7%95%AA%E5%8F%B7%E6%8C%87%E5%AE%9A) より引用
* https://getcomposer.org/doc/articles/versions.md#caret-version-range-

## 参考：composerとnpmのバージョニング

constraint | composer | npm | same
-- | -- | -- | --
~1 | >=1.0.0 <2.0.0 | >=1.0.0 <2.0.0 | ✅
~1.2 | >=1.2.0 <2.0.0 | >=1.2.0 <1.3.0 | ❌
~1.2.3 | >=1.2.3 <1.3.0 | >=1.2.3 <1.3.0 | ✅

https://github.com/composer/semver/issues/14 より引用

## 参考：バージョン指定してライブラリ追加
```
composer require phpoffice/phpspreadsheet:"~1.25.2"
```

## 参考URL

* https://getcomposer.org/doc/03-cli.md#install-i
* https://getcomposer.org/doc/03-cli.md#require
