# npmコマンド

## 開発のJSライブラリインストール

```
npm ci
```

npm install では `package-lock.json`を再現してくれるとは限らないため。

* `npm install` ⇒ npmのバージョン違いや`package.json` `package-lock.json`の整合性がずれた場合、`package-lock.json`書き換わる事がある。書き換えない場合は`npm install --no-save`だけど`package-lock.json`のバージョンを再現してるとは限らない。
* `npm update` ⇒ `package.json` `package-lock.json`の整合性が取れてる時に実行すると`package.json`が更新されて、ライブラリのバージョン定義自体があがる。`package-lock.json`も更新される。
* `npm ci` ⇒ こちらを使う。1.`node_modules` ディレクトリの削除 2.`package-lock.json` と `package.json` の整合性のチェック 3.`package-lock.json` から `node_modules` を再現 をしてくれる。ciは通称Clean Install. npm 5.7.0以降で導入されたコマンド.

## 脆弱性のあるライブラリチェック

`npm audit`で脆弱性のあるライブラリチェック。<br>
`npm audit fix`で自動修正。

## 関連ページ

[[package.json]]