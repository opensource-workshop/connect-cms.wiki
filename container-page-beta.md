# コンテナ方式（ページ）対応（ベータ版）

* コンテナ方式（ページ）対応はベータ版の機能で、DBを直接編集出来る等、詳しい方向けの機能になります。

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

## 画面

ページ編集で「ページをコンテナとして使う」をＯＮにする（pages.container_flag）

### ページ管理＞ページ登録・編集画面
![image](https://user-images.githubusercontent.com/2756509/164133406-f3fafe9e-7709-4b7e-b746-3e21c82890f3.png)

### （参考）ページ管理＞ページ一覧画面

![image](https://user-images.githubusercontent.com/2756509/164133537-648f4f8d-eb07-444b-b356-56e87bcd028e.png)
![image](https://user-images.githubusercontent.com/2756509/164133595-fefc97ba-433a-44ad-a2ce-22f284187e06.png)

## DBを直接編集

* 既にバケツありなら、DBから直接 `buckets.container_page_id` に対象ページIDを設定する。
* 新規ページ（ページをコンテナとして使う＝ＯＮ）＆新規バケツなら `buckets.container_page_id` は自動設定されるため、DB直接変更不要。

## 備考

* メインエリアは、コンテナページ
* 上下左右エリアは通常ページ
* https://github.com/opensource-workshop/connect-cms/pull/1264
