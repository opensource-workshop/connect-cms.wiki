* Update(アップデート)
  * [git pull](#git-pull)
  * [Download the latest library using composer(composerで利用ライブラリの最新をダウンロード)](#download-the-latest-library-using-composercomposerで利用ライブラリの最新をダウンロード)
  * Laravel
    * [DB migration(DBマイグレーション)](#db-migrationdbマイグレーション)
    * [Data import with seeder(seederでデータインポート)](#data-import-with-seederseederでデータインポート)
    * [.env手修正(1度のみ)](#env手修正1度のみ)
  * [Check site display(サイト表示確認)](#check-site-displayサイト表示確認)

# Update(アップデート)

## git pull

```
cd /var/www/html/connect-cms/
git pull
```

## Download the latest library using composer(composerで利用ライブラリの最新をダウンロード)

```
cd /var/www/html/connect-cms/
php -d allow_url_fopen=1 composer.phar install
```

## Laravel

### DB migration(DBマイグレーション)

```
# php artisan migrate
```

### Data import with seeder(seederでデータインポート)

```
# php artisan db:seed
```

### .env手修正(1度のみ)

2021-02-18 以降のアップデートの際は、`.env.example` を参考に `.env` を１度修正してください。

* リネーム：`QUEUE_DRIVER`を`QUEUE_CONNECTION`にリネーム
* 削除：`APP_LOG_LEVEL`
* 下記追加
```env
LOG_CHANNEL=daily

### 既にメール送信設定していてMAIL_FROM_ADDRESS、MAIL_FROM_NAMEの設定があれば、設定不要です
MAIL_FROM_ADDRESS=null
MAIL_FROM_NAME="${APP_NAME}"
### ここまで #########################################################################

AWS_ACCESS_KEY_ID=
AWS_SECRET_ACCESS_KEY=
AWS_DEFAULT_REGION=us-east-1
AWS_BUCKET=

MIX_PUSHER_APP_KEY="${PUSHER_APP_KEY}"
MIX_PUSHER_APP_CLUSTER="${PUSHER_APP_CLUSTER}"
```

## Check site display(サイト表示確認)

http://localhost:8000

// If an error occurs, delete all DB tables, and then re-execute "DB migration" and "Data import with seeder"<br>
// エラーが出る場合、DBテーブルを全削除後、「DBマイグレーション」「seederでデータインポート」を再実行すると動作する

## アップデート注意点（履歴）
  
* 2021-02-18 以降のアップデートの際は、.env手修正 を１度実行してください。
* 2020-11-06 以降のアップデートの際は、composer install も実行してください。
