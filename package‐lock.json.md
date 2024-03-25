[package-lock.json](https://github.com/opensource-workshop/connect-cms/blob/master/package-lock.json)

node_modules と頭に付くものは、モジュールバンドラー（例：webpack：JSがっちゃんこしてくれるコンパイラみたいなもの）<br>
package-lock.json の node_modules のみが更新されても公開js `/js/app.js` 等ではないため、`npm run prod`コマンドを実行しても公開jsは更新されない。



