Programing tips artisan optimize and composer optimize.

## 結論

実行コマンド
```
composer dump-autoload -o
php artisan optimize
```
※ `php artisan optimize`はlaravel 5.5まで。5.6で削除されました。2020/05/17時点のConnect-CMSのlaravelは5.5です<br>

## Composer Autoloader Optimization

```
composer dump-autoload -o
```

## (Laravel) artisan optimize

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
* [Autoloader Optimization - Composer](https://getcomposer.org/doc/articles/autoloader-optimization.md)
