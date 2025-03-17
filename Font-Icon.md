# Font icon used（使用するフォントアイコン）  

* fontawesome6.x (> Connect-CMS v1.26.1)
  * v6には、v5 アイコン名のエイリアスが含まれているため、v5のコードでも v6 アイコンを表示できます。
* fontawesome5.x (<= Connect-CMS v1.26.0)

## Commit changes（変更の確定）  

* fontawesome6.x
  * `<button type="submit" class="btn btn-primary"><i class="fa-solid fa-check"></i> 変更確定</button>`
* fontawesome5.x
  * `<button type="submit" class="btn btn-primary"><i class="fas fa-check"></i> 変更確定</button>`
* https://fontawesome.com/icons/check?s=solid<br />
ex. Save, Delete（登録、変更、削除を確定する際に使用）

## Cancel（キャンセル）

* fontawesome6.x
  * `<button type="button" class="btn btn-secondary"><i class="fa-solid fa-xmark"></i> キャンセル</button>`  
* fontawesome5.x
  * `<button type="button" class="btn btn-secondary"><i class="fas fa-times"></i> キャンセル</button>`
* https://fontawesome.com/icons/times?s=solid

## Temporary save（一時保存）  

* fontawesome6.x
  * `<button type="button" class="btn btn-info"><i class="fa-regular fa-floppy-disk"></i> 一時保存</button>`  
* fontawesome5.x
  * `<button type="button" class="btn btn-info"><i class="far fa-save"></i> 一時保存</button>`  
* https://fontawesome.com/icons/save?f=classic&s=regular

## Delete confirm（削除確認）  

* fontawesome6.x
  * `<button type="button" class="btn btn-danger"><i class="fa-solid fa-trash-can"></i> 削除</button>`  
* fontawesome5.x
  * `<button type="button" class="btn btn-danger"><i class="fas fa-trash-alt"></i> 削除</button>`  
* https://fontawesome.com/icons/trash-alt?s=solid

## Edit（編集）  

* fontawesome6.x
  * `<button type="button" class="btn btn-primary btn-sm"><i class="fa-regular fa-pen-to-square"></i> ブログ設定変更</button>`  
* fontawesome5.x
  * `<button type="button" class="btn btn-primary btn-sm"><i class="far fa-edit"></i> ブログ設定変更</button>`  
* https://fontawesome.com/icons/edit?f=classic&s=regular

## Send（登録）  

* fontawesome6.x
  * なし
* fontawesome5.x
  * `<button type="button" class="btn btn-primary"><i class="fab fa-facebook-messenger"></i> 確認画面へ</button>`  
* https://fontawesome.com/icons/facebook-messenger?s=brands
* [Connect-CMSの使用箇所「facebook-messenger」](https://github.com/search?q=repo%3Aopensource-workshop%2Fconnect-cms%20facebook-messenger&type=code)

## Information（通知）  

* fontawesome6.x
  * `<div class="alert alert-info"><i class="fa-solid fa-circle-exclamation"></i>ブログ設定を変更します。</div>`  
* fontawesome5.x
  * `<div class="alert alert-info"><i class="fas fa-exclamation-circle"></i>ブログ設定を変更します。</div>`  
* https://fontawesome.com/icons/exclamation-circle?s=solid
* [Connect-CMSの使用箇所「exclamation-circle」](https://github.com/search?q=repo%3Aopensource-workshop%2Fconnect-cms%20exclamation-circle&type=code)

## Add（追加）  

* fontawesome6.x
  * `<i class="fa-solid fa-plus"></i> <span class="d-none d-sm-inline">追加</span>`  
* fontawesome5.x
  * `<i class="fas fa-plus"></i> <span class="d-none d-sm-inline">追加</span>`  
* https://fontawesome.com/icons/plus?s=solid<br />
ex. Add（選択肢追加の際に使用）
* [Connect-CMSの使用箇所「-plus」](https://github.com/search?q=repo%3Aopensource-workshop%2Fconnect-cms+-plus&type=code)

## List（一覧）  

* fontawesome6.x
  * `<i class="fa-solid fa-list"></i> 一覧へ`  
* fontawesome5.x
  * `<i class="fas fa-list"></i> 一覧へ`  
* https://fontawesome.com/icons/list?s=solid
* [Connect-CMSの使用箇所「fa-list」](https://github.com/search?q=repo%3Aopensource-workshop%2Fconnect-cms%20fa-list&type=code)
  
## Download（ダウンロード） 

* fontawesome5.x
  * `<i class="fas fa-file-download"></i>`  
* https://fontawesome.com/icons/file-download?s=solid
  
## Error（エラー）  

* fontawesome5.x
  * `<i class="fas fa-exclamation-triangle"></i>`  
* https://fontawesome.com/icons/exclamation-triangle?s=solid
  
# All Icons

* https://fontawesome.com/search

# Connect-cms lib path

* [public/css/app.css](https://github.com/opensource-workshop/connect-cms/tree/master/public/css/app.css)

# 参考リンク

* [Full Style Names < What's Changed | Font Awesome Docs](https://docs.fontawesome.com/web/setup/upgrade/whats-changed#full-style-names)
  * （機械翻訳）変更点＞下位互換性<br />
https://docs.fontawesome.com/web/setup/upgrade/whats-changed#backward-compatibility
    * > v4/v5 アイコン名のエイリアスを追加 | バージョン 6 で名前が変更されたアイコンは、古い名前で参照されると、期待どおりに機能し、レンダリングされます
* [[アイコン] fortawesome5→6へアップグレード OW-2522 #2137](https://github.com/opensource-workshop/connect-cms/pull/2137)


