## WYSIWYG  
ここでは、Connect-CMS のWYSIWYG 機能について、説明します。  
  
## TinyMCE
* valid_elements  
<a href="https://www.tiny.cloud/docs-3x/reference/configuration/Configuration3x@valid_elements/" target="_blank">https://www.tiny.cloud/docs-3x/reference/configuration/Configuration3x@valid_elements/</a>
* TinyMCE | Documentation<br>
https://www.tiny.cloud/docs-4x/

### lib

[public/js/tinymce/tinymce.min.js](https://github.com/opensource-workshop/connect-cms/blob/master/public/js/tinymce/tinymce.min.js)
> Version: 5.8.0 (2021-05-06)

### Connect-CMS tinymce.init() 記述箇所

[resources/views/plugins/common/wysiwyg.blade.php](https://github.com/opensource-workshop/connect-cms/blob/master/resources/views/plugins/common/wysiwyg.blade.php)

### 独自プラグイン

* [ファイル添付](https://github.com/opensource-workshop/connect-cms/tree/master/public/js/tinymce/plugins/file)
* [翻訳（外部サービス）](https://github.com/opensource-workshop/connect-cms/tree/master/public/js/tinymce/plugins/translate)
* [PDFアップロード（外部サービス）](https://github.com/opensource-workshop/connect-cms/tree/master/public/js/tinymce/plugins/pdf)
  * [APIドキュメント](https://github.com/opensource-workshop/connect-cms/wiki/PDF-Upload-API)
  * [セットアップ](https://github.com/opensource-workshop/connect-cms/wiki/PDF-Upload-Setup)

### テーマ毎に変更できるWYSIWYG設定

テーマ毎に変更できるWYSIWYG設定があります。<br>
テーマディレクトリにwysiwygフォルダを作り、決まった名前のテキストを配置すると一部のWYSIWYG設定を、テーマによって変更できます。<br>
各テーマにテキストが配置されていない場合は、`public/themes/Defaults/Default/wysiwyg`のWYSIWYG設定を適用します。
詳しくは下記フォルダを参照ください。<br>

[public/themes/Defaults/Default/wysiwyg](https://github.com/opensource-workshop/connect-cms/tree/master/public/themes/Defaults/Default/wysiwyg)

### ファイルアップロードの動作

tinymceのフックあり／なしや、tinymceの公式プラグイン／独自プラグインの関係で、処理によってファイルのアップロードタイミングが異なります。<br>
下記のようになっています。

* 画像アップロード
  * 一般（タブ）：保存ボタン押下時にアップロード
  * アップロード（タブ）：ファイル選択時に即時アップロード
* ファイル添付
  * 保存ボタン押下時にアップロード
* 動画・音声
  * 動画・音声：ファイル選択時に即時アップロード
  * 動画サムネイル：ファイル選択時に即時アップロード
* リンクのファイルアップロード
  * ファイル選択時に即時アップロード

