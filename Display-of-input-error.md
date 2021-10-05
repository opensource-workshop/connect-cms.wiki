## 目次
* [通常パターン](#通常パターン)
* [一覧編集パターン](#一覧編集パターン)

## 通常パターン

* 対象項目を赤枠で囲む。<br>
  `@if ($errors && $errors->has('view_count')) border-danger @endif`
* 対象項目下のエラーメッセージは、「▲！○○○は必須です。」にする。 ※▲！はアイコン。<br>
  `@include('common.errors_inline', ['name' => 'learningtasks_name'])`
* プラグイン内の上部に共通エラーメッセージを表示する。<br>
  `@include('common.errors_form_line')`<br>
[共通部品 errors_inline.blade.php ](https://github.com/opensource-workshop/connect-cms/commit/89b09674fcc1a5c56ecd2562856d27f78bf40c07#diff-2568fdbb339709259f77c29205cba68eedfa9b39ea60aa99c3b3db7dcf856748)

### 対応サンプル

プラグイン共通のメール設定<br>
https://github.com/opensource-workshop/connect-cms/commit/eb7d3eee87fca113d9f441555e3599a109bda761

### サンプル画面

![image](https://user-images.githubusercontent.com/2756509/114812470-07488280-9deb-11eb-8dec-81b888f190a8.png)

## 一覧編集パターン

・カテゴリ設定のエラー表示は別パターンとして扱う。統一できる所は統一する。

### 対応サンプル

カテゴリ<br>
https://github.com/opensource-workshop/connect-cms/blob/master/resources/views/plugins/user/learningtasks/default/learningtasks_list_categories.blade.php

### サンプル画面

![image](https://user-images.githubusercontent.com/2756509/113818367-a3063d00-97b2-11eb-8047-da5e7c17e814.png)
