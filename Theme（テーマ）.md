### Theme（テーマ）

* Theme directory（テーマ・ディレクトリ）  
public\themes\\{theme name}  

*  CSS File rule（CSS ファイル名のルール）  
{theme name}\themes.css  

* Images and other file directory（テーマの画像等のディレクトリ）  
{theme name}\images  
{theme name}\etc...  

### Theme setting（テーマの設定）

* Basic setting（基本設定）  
Site manager > Theme（サイト管理 ＞ テーマ）  
Null is System default Theme.（空の場合、システムのデフォルトです）  
Register is Site default Theme.（登録すると、サイトの基本設定として使用されます）  

* Page setting（ページ設定）  
Page manager > Theme（ページ管理 ＞ テーマ）  
Settings are reflected in the lower hierarchy of this page.  
（設定は、このページの下の階層に反映されます。）  

### Development（開発中）  
* Theme input please directory name text.Goal is selectable.  
（現在は、テーマにディレクトリ名を入力してください。目標は選択可能方式です。）

#### テーマ作成方法

簡単なテーマの作成方法を記載します。<br>
ここではDefaultAccessibilityを例に説明します。<br>

---

**※ [Connect-CMS は Bootstrap 4.3.1 ※2022/05/09現在](https://github.com/opensource-workshop/connect-cms/blob/master/public/css/app.css) です。**<br>
**下記の方法で使っていた外部サービス [Bootstrap.Build](https://bootstrap.build/) は、Bootstrap5にアップデートされたため、使えなくなりました。**<br>
**代わりに Sass を使ってテーマを作成できますので、[[Sass]]ページを参照してください。**<br>

---

1. PC上にテーマのディレクトリ "DefaultAccessibility" を作る
    1. そこに connect-cms//public/themes/Defaults/Default から下記ファイルをコピーする。
        1. [themes.ini](https://github.com/opensource-workshop/connect-cms/blob/master/public/themes/Defaults/Default/themes.ini)
            1. `themes.ini`の`theme_name`を修正する。修正例）[DefaultAccessibility/themes.ini](https://github.com/opensource-workshop/connect-cms/blob/master/public/themes/Defaults/DefaultAccessibility/themes.ini)
        1. [wysiwygディレクトリ](https://github.com/opensource-workshop/connect-cms/tree/master/public/themes/Defaults/Default/wysiwyg)
1. [Bootstrap.Build](https://bootstrap.build/) を開く
    1. "Open the Builder" ボタン押下
    1. 右側の各種パラメータを修正
    1. 画面上部の "Export theme" ボタン押下
    1. PC上にテーマのディレクトリ "DefaultAccessibility" を作って置き、そこにダウンロードする
        1. ダウンロードするファイル: `_variables.scss` (変更内容の確認のため)
        1. `bootstrap.css` ⇒ `themes.css` にリネームする。

これで完成です。

#### 今回の手順で作ったTheme Sample
https://github.com/opensource-workshop/connect-cms/tree/master/public/themes/Defaults/DefaultAccessibility
#### Theme Sample(default)
https://github.com/opensource-workshop/connect-cms/tree/master/public/themes/Defaults/Default

### Color 
<table>
<tr>
<th>Primary</th>
</tr>
</table>
