Programing tips package.json.

https://github.com/opensource-workshop/connect-cms/blob/master/package.json

## devDependencies

| npmライブラリ          | laravel標準○×           | 機能     | 依存関係 | 参考URL
| ---------------------- | ------------------------- | -------- | -------- | -----
|"axios": "^0.19.0",     | △ ※0.19にupdate         | Ajax通信          |                 | [axios の導入と簡単な使い方 - Qiita](https://qiita.com/ksh-fthr/items/2daaaf3a15c4c11956e9)
|"bootstrap": "^4.0.0",  | △ ※v4にupdate           | CSSフレームワーク
|"cross-env": "^5.2.0",  | △ ※5.2にupdate          | OSごとの環境変数設定の違いを吸収 |  | [環境変数設定は基本cross-envだけどたまにenv-cmdも使う - Qiita](https://qiita.com/noonworks/items/179c71deaf3280fa5a1e)
|"jquery": "^3.2",       | ○                        | JSフレームワーク | bootstrap v4
|"laravel-mix": "^1.0",  | △ ※1.0にダウングレード? | ビルドツール     |                 | [Laravel Mixとは？webpackをより便利に、簡単に。Laravel以外でも使えるよ。 - Qiita](https://qiita.com/minato-naka/items/bfc3bbd9a388084e6f17)
|"lodash": "^4.17.4",    | ○                        | JSの便利な関数ライブラリ |         | [・Lodash Documentation](https://lodash.com/docs/4.17.15)<br> [・【JavaScript】lodashの使い方 - Qiita](https://qiita.com/sitilma/items/a08e28def541c28458a0) 
|"vue": "^2.5.7"         | ○                        | JSフレームワーク

## dependencies

| npmライブラリ          | laravel標準○×           | 機能     | 依存関係 | 参考URL
| ---------------------- | ------------------------- | -------- | -------- | -----
|"popper.js": "^1.15.0", | ×                        | ツールチップ表示 | bootstrap v4

## 参考

[Laravel5.5/package.json](https://github.com/laravel/laravel/blob/5.5/package.json)
