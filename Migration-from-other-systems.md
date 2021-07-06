# ワンクリック移行の説明
## NC2からの移行
### 用意するもの
* Connect-CMS(最新版)
* NC2䛾バックアップファイル(フルバックアップ.tar.gz)
### 移行イメージ

### 注意する点
* .env にNC2のDB情報を記載すること
イメージ

* phpの設定（post_max_size, upload_max_filesize）が.tar.gzファイルより大きいこと
* DB（mysql）の設定（max_allowed_packet）が.sqlファイルより大きいこと