Programing tips artisan optimize and composer optimize.

# 結論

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

`-o`は`--optimize`の省略形です<br>
Connect-CMS(Laravel)は、デフォルトからcomposer.jsonに`"optimize-autoloader": true`を設定しているため、<br>
`composer install or update`コマンドを実行時に、`composer dump-autoload -o`が実行されます。<br>
※ `composer dump-autoload -o`は `composer.json`に`"autoload"`の定義があれば有効。ないと、効果なしです。<br>

## (Laravel) artisan optimize

laravelのキャッシュクリア、まとめて実行するコマンドありました。
```
php artisan optimize
```

ただし、laravel 5.5まで。**5.6で削除されました。** <br>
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

* [Laravel キャッシュクリア＆最適化 - qiita](https://qiita.com/ucan-lab/items/c1e561d20cc591966c25)
* `php artisan optimize`は5.6で削除されました。
  * [Laravel 5.6 アップグレードガイド](https://readouble.com/laravel/5.6/ja/upgrade.html)
* Composer
  * [Autoloader Optimization Level 1: Class map generation - Composer](https://getcomposer.org/doc/articles/autoloader-optimization.md#optimization-level-1-class-map-generation)
  * デフォルトからcomposer.jsonに`"optimize-autoloader": true`を設定
    * https://github.com/opensource-workshop/connect-cms/blob/master/composer.json#L65
    * https://github.com/laravel/laravel/blob/5.5/composer.json#L55
  * [composer installをproduct環境で使う際はoptimize-autoloaderオプションを使おう](http://dekokun.github.io/posts/2014-06-22.html)
