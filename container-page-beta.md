# コンテナ方式（ページ）対応（ベータ版）

## 機能概要

* バケツ選択画面 - ページがコンテナ（親も見て、一番近い先祖のコンテナ）の場合、そこに出てくるバケツは、コンテナ内のものだけにする。
* 対応プラグイン
  * フォームのみ（2022/9/26時点）

# setup

## .env

.envに下記設定

```env
# Use the container (beta)
USE_CONTAINER_BETA=true
```

## DB

* ページテーブルに、「ページをコンテナとして使う」フラグを持つ。<br />
pages.container_flag ⇒ 画面から設定可能

* バケツの作成時、コンテナページで作成する場合、自動的にバケツにページID（buckets.container_page_id）を持つ。
  * 既にバケツありなら、DBから直接 `container_page_id` を設定する。
  * 新規ページ＆新規バケツなら `container_page_id` は自動設定されるため、DB直接変更不要。

## 備考

* メインエリアは、コンテナページ
* 上下左右エリアは通常ページ
* https://github.com/opensource-workshop/connect-cms/pull/1264
