Programing tips artisan optimize and composer optimize.

## artisan optimize

laravelのキャッシュクリア、まとめて実行するコマンドありました。
```
php artisan optimize
```

ただし、laravel 5.5まで。5.6で削除されました。<br>
optimizeで実行されるコマンドは下記
```
php artisan view:clear
php artisan cache:clear
php artisan route:clear
php artisan config:clear
php artisan clear-compiled

php artisan config:cache
php artisan route:cache
```

## 参考

* [Laravel 5.6 アップグレードガイド](https://readouble.com/laravel/5.6/ja/upgrade.html)
* [Laravel キャッシュクリア＆最適化 - qiita](https://qiita.com/ucan-lab/items/c1e561d20cc591966c25)
