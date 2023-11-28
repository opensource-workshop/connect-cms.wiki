# Manual creation, not browser test

## 概要

* マニュアル作成.batをマニュアル作成オプションONで実行
* 実行後、できたHTMLを https://github.com/opensource-workshop/connect-cms-manual にプッシュ
  * マニュアル動画も作り直してる（ローカルにFFMPEG必要、AWSのライブラリ＆APIキーも必要そう）。動画もリポジトリにプッシュ
* マニュアルサイトのサーバでgit pullして公開

## マニュアルの自動生成
  
.env.dusk.local の追加記述

```env
// dusk use uploads dir.  
UPLOADS_DIRECTORY_BASE=uploads_dusk/  
  
// manual put dir.  
MANUAL_PUT_BASE=C:\SitesLaravel\connect-cms-manual\  
```



## 関連ページ

* [[Dusk]]
* https://manual.connect-cms.jp/
