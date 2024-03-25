# package-lock.json

[package-lock.json](https://github.com/opensource-workshop/connect-cms/blob/master/package-lock.json)

package-lock.json の中にはモジュールバンドラーのものもある（例：webpack：JSがっちゃんこしてくれるコンパイラみたいなもの）<br>
package-lock.json 内の モジュールバンドラー のみが更新されても公開js `public/js/app.js` 対象でないため、`npm run prod`コマンドを実行しても公開jsは更新されません。

## 更新例
https://github.com/opensource-workshop/connect-cms/pull/1982

# public/js/app.js

 `resources/js/app.js` や `resources/js/bootstrap.js` で require してると node_modulesの中身ががっちゃんこされて`public/js/app.js`に出力されます。<br>
※requireしてるライブラリのみ 



