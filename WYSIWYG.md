## WYSIWYG  
* CSS 反映  
* 多言語のリンク埋め込み  
  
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
* [翻訳 ※有償機能](https://github.com/opensource-workshop/connect-cms/tree/master/public/js/tinymce/plugins/translate)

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

