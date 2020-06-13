Programing tips package.json.

https://github.com/opensource-workshop/connect-cms/blob/master/package.json

## private

このプロパティがtrueになっていると、モジュールの公開ができない。公開しないプロジェクトは誤って公開しないようにtrueにしておく。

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

npmに公開するモジュールを開発するときに必要なものを定義する。

* ・devDependenciesに記載されたものは、自分自身が別プロジェクトの外部モジュールとしてnpm installされる場合にはインストールされない。
* ・対して、プロジェクトをGitでクローンしてnpm installした場合は、インストールされる。開発時のみに必要なライブラリで、実行時には役に立たないので、含める必要がない。

#### --save-devオプション

--save-devオプションを付けると、package.jsonのdevDependenciesに自動登録される。

```
npm install popper.js@1.15.0 --save-dev
```

#### バージョンの記法

--saveオプションで自動で登録されるバージョン指定（^(カレット)と呼ぶらしい）

```
^1.2.3 := >=1.2.3 <2.0.0
^0.2.3 := >=0.2.3 <0.3.0
^0.0.3 := >=0.0.3 <0.0.4
```


## dependencies

| npmライブラリ          | laravel標準○×           | 機能     | 依存関係 | 参考URL
| ---------------------- | ------------------------- | -------- | -------- | -----
|"popper.js": "^1.15.0", | ×                        | ツールチップ表示 | bootstrap v4

依存するモジュールとバージョンを記述する。

* ・package.jsonが置かれているディレクトリでnpm installすると、dependenciesと(devDependencies)に記述されたモジュールがnode_moduleディレクトリにインストールされる。
* ・インストールされたモジュールの中にも依存しているモジュールがあれば、それもインストールされる。数珠つなぎのようにdependenciesに記載された依存関係にあるモジュールがインストールされていく。

#### --saveオプション

--saveオプションを付けると、package.jsonのdependenciesに自動登録される。

```
npm install bootstrap@4.3.1 --save
```

#### devDependenciesをインストールせず、dependenciesのみインストールする

```
npm install --production
```



## 参考

* [Laravel5.5/package.json](https://github.com/laravel/laravel/blob/5.5/package.json)
* [package.jsonの中身を理解する - Qiita](https://qiita.com/dondoko-susumu/items/cf252bd6494412ed7847)
* https://docs.npmjs.com/cli/install

