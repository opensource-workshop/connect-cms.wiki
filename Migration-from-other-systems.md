# ワンクリック移行の説明
## NC2からの移行
### 用意するもの
* Connect-CMS(最新版)
* NC2䛾バックアップファイル(フルバックアップ.tar.gz)
### 移行イメージ
![NC2移行](https://user-images.githubusercontent.com/12688974/124534740-d444e680-de4f-11eb-835e-99456cfe38ae.jpg)

### 注意する点
* .env にNC2のDB情報を記載すること 
> NC2_DB_HOST=127.0.0.1　→　DBサーバは合ってますか？ 
> NC2_DB_PORT=3306　→　よしなに 
> NC2_DB_DATABASE=nc2_db　→　NC2移行用のテンポラリDBを作成し、記載してください 
> NC2_DB_USERNAME=nc_user　→　NC2移行DBのユーザを作成し、記載してください 
> NC2_DB_PASSWORD=nc2_password　→　よしなに 
> NC2_DB_PREFIX=nc2_　→　NC2で利用していたDBのプレフィックスを記載してください 
> NC2_EXPORT_UPLOADS_PATH=C:\nc2\htdocs\webapp\uploads\　→　ワンクリック移行（他システム移行の場合無視でOK） 

* phpの設定（post_max_size, upload_max_filesize）が.tar.gzファイルより大きいこと
* DB（mysql）の設定（max_allowed_packet）が.sqlファイルより大きいこと