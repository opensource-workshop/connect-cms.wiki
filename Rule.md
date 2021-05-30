## プログラミング時のルール  

### PHPのコーディングルール

* PSR-2を基に下記表のルールを準拠します。<br>
    * 参考：PSR-2 コーディングガイド ([ ja ](http://www.infiniteloop.co.jp/docs/psr/psr-2-coding-style-guide.html)/[ en ](https://www.php-fig.org/psr/psr-2/))<br>
* [[PHP_CodeSniffer]]ページ記載のコマンドでコーディングルールをチェックできます。

ルール | PHP_CodeSniffer設定
--- | ----
1行の長さ制限なし| `Generic.Files.LineLength.TooLong` ルールを外す
constは小文字でOK | `Generic.NamingConventions.UpperCaseConstantName.ClassConstantNotUpperCase` ルールを外す
開きカッコ・閉じカッコ前後の空行OK | `Squiz.WhiteSpace.ControlStructureSpacing.SpacingAfterOpen`<br>`Squiz.WhiteSpace.ControlStructureSpacing.SpacingBeforeClose` ルールを外す
メソッド呼び出しの引数は1行の中に複数記述してOK | `PSR2.Methods.FunctionCallSignature`,`allowMultipleArguments`,`true`にルール変更

### インデント  
ソースのインデントはスペース4つで統一します。  

### クラスの命名規則
頭大文字のキャメル（らくだのこぶ）型

例)<br>
[app/Plugins/User/Blogs/BlogsPlugin.php](https://github.com/opensource-workshop/connect-cms/blob/master/app/Plugins/User/Blogs/BlogsPlugin.php)
```php
class BlogsPlugin extends UserPluginBase
```

### functionの命名規則
頭小文字のキャメル（らくだのこぶ）型

例)<br>
```php
    public function getPublicFunctions()
```

### 変数の命名規則
スネーク型
```php
        $role_ckeck_table = array();
```

## CSSの命名規則
CSS名のつなぎはハイフンで統一します。  

例）<br>
[public/css/connect.css](https://github.com/opensource-workshop/connect-cms/blob/master/public/css/connect.css)

## bladeの命名規則

初めわかんなくって、古めパターンで命名。<br />
最新、新しい目パターンで対応できる事わかって、それで対応。<br />

* 新しい目パターン<br />
[resources\views\plugins\user\linklists\default](https://github.com/opensource-workshop/connect-cms/tree/master/resources/views/plugins/user/linklists/default)
* 古い目パターン<br />
[resources\views\plugins\user\blogs\default](https://github.com/opensource-workshop/connect-cms/tree/master/resources/views/plugins/user/blogs/default)

