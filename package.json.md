Programing tips package.json.

https://github.com/opensource-workshop/connect-cms/blob/master/package.json

## devDependencies

| npmライブラリ          | laravel標準○×           | コメント | 依存関係
| ---------------------- | ------------------------- | -------- | --------
|"axios": "^0.19.0",     | △ ※0.19にupdate         | Ajax通信
|"bootstrap": "^4.0.0",  | △ ※v4にupdate           | CSSフレームワーク
|"cross-env": "^5.2.0",  | △ ※5.2にupdate          | ?
|"jquery": "^3.2",       | ○                        | JSフレームワーク | bootstrap v4
|"laravel-mix": "^1.0",  | △ ※1.0にダウングレード? | ビルドツール
|"lodash": "^4.17.4",    | ○                        | ?
|"popper.js": "^1.15.0", | ×                        | ツールチップ表示 | bootstrap v4
|"vue": "^2.5.7"         | ○                        | JSフレームワーク

## 参考

[Laravel5.5/package.json](https://github.com/laravel/laravel/blob/5.5/package.json)
