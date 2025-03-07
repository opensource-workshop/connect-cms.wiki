# npmコマンド


## npmインストール（Windowsの場合）

https://nodejs.org/en

node.jsをインストールすると、npmもインストールされる。

## 開発のJSライブラリインストール

```
npm ci
```

npm install では `package-lock.json`を再現してくれるとは限らないため。

| コマンド | 説明
| --- | ---
| `npm ci` | 開発のJSライブラリのクリーンインストールコマンド<br> 1.`node_modules` ディレクトリの削除 2.`package-lock.json` と `package.json` の整合性のチェック 3.`package-lock.json` から `node_modules` を再現 をしてくれる。<br> npm 5.7.0以降で導入されたコマンド.
| `npm install` | 開発のJSライブラリのクリーンインストールコマンドだが、`package-lock.json`を再現してくれるとは限らない。<br> npmのバージョン違いや`package.json` `package-lock.json`の整合性がずれた場合、`package-lock.json`書き換わる事がある。<br>書き換えない場合は`npm install --no-save`だけど`package-lock.json`のバージョンを再現してるとは限らない。
| `npm update` | `package.json`を書き換え後、`package-lock.json` をアップデートしたい時に使用する。<br> `package.json` `package-lock.json`の整合性が取れてる時に実行すると、`package-lock.json`が更新されライブラリのバージョンがあがる。`package.json`もライブラリの並び順なども更新される事がある。

## 脆弱性のあるライブラリチェック

| コマンド | 説明
| --- | ---
| `npm audit` | 脆弱性のあるライブラリチェック
| `npm audit fix` | 自動修正

### 脆弱性ライブラリ更新手順

下記参照
* https://github.com/opensource-workshop/connect-cms/pull/1863

## 開発のJSライブラリ追加

--save-devオプションを付けると、package.jsonのdevDependenciesに自動登録される。

コマンド例
```
npm install popper.js@1.15.0 --save-dev
```

## 関連ページ

* [[package.json]]
  * [[package.json#参考composerとnpmのバージョニング]]
* [[package‐lock.json]]

## 情報源

* [あなたがnpm installをしてはいけない時 - Minimal Blog](https://blog.minimalcorp.com/users/jigen/posts/6f325dc9b8a00370b6aedf47a34cb3ce)
* [「npm install」がpackage-lock.jsonを書き換えるのはなぜですか？](https://qastack.jp/programming/45022048/why-does-npm-install-rewrite-package-lock-json)
* https://docs.npmjs.com/cli/install
