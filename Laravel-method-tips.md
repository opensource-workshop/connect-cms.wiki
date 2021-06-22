## 目次

* [ルートパラメータを取得する](#ルートパラメータを取得する)
* [いろんなポイントからアクセスする必要がある情報を request にセット＆ゲット](##いろんなポイントからアクセスする必要がある情報を-request-にセットゲット)

## ルートパラメータを取得する

```php
$allRouteParams = $router->getCurrentRoute()->parameters();
```

## いろんなポイントからアクセスする必要がある情報を request にセット＆ゲット

// セット<br>
Request::$request　とは別に格納されてる。<br>
```php
$request->attributes->add(['configs' => $configs]);
```
例）[app/Http/Middleware/ConnectInit.php](https://github.com/opensource-workshop/connect-cms/blob/master/app/Http/Middleware/ConnectInit.php)<br>

// ゲット<br>
$request->attributes は Request::get()で取れる
```php
$configs = $request->get('configs');
```
例）[app/Http/Middleware/ConnectLog.php](https://github.com/opensource-workshop/connect-cms/blob/master/app/Http/Middleware/ConnectLog.php)<br>

#### 参考URL

[Requestの各メソッド（query(), get(), all()...）の使い分け](https://qiita.com/piotzkhider/items/feaba3acda27d2e432d8)
> $attributes
追加データを格納できるプロパティ。 いろんなポイントからアクセスする必要がある情報はここに入れてね！
みたいなことが下記URLに書いてある（と思う）が、どんな場合に有用なのか、思いつかなかった。
自分で何か入れない限り、基本的には空（のはず）。

