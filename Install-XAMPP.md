## XAMPPへのインストール方法を説明します。
  
### 前提
* Windows＋XAMPP環境でのConnect-CMSインストール方法を解説します。
* 下記のフォルダをあらかじめ作成しておきます。
    * `C:\sites`
* 上記フォルダ配下にXAMPP用のフォルダを作成して動作させます。
    * 例）`C:\sites\connect_cms_php_7427`
* XAMPPはポータブル版を使用します。
* PHPバージョンは要件にあったものを選択してください。
* DB作成時、パスワード設定には触れておりませんが、セキュリティ観点からパスワード設定が推奨されます。
    * DBのパスワード設定時は手順内の.env編集内容にもパスワードの内容を加味してください。
* gitは事前にインストールしておいてください。 
    * 「Windows git インストール」等で検索すれば情報を辿れます。
    * コマンドプロンプトで「git --version」でバージョン確認が出来る状態であればOKです。
* PHPについて
    * 本ページの手順では環境変数にPHP設定（いわゆる「PHPのPATHを通す」こと）をしていません。
    * 他ページの手順と同様「php artisan ～」として実行したい場合、Windowsの環境変数にPHPのPATHを設定してください。
        * 「windows php パスを通す」等で検索すれば情報を辿れます。
    * PATHを通した場合、本ページ手順の「 C:\sites\connect_cms_php_7427\php\php ～」等の「php ～」コマンドは「php artisan ～」として読み替えて実行してください。

### XAMPPインストール用フォルダ作成
<pre>
C:\sites
</pre>

### 下記からXAMPPポータブル版（欲しいPHPバージョン）をダウンロード
[https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/](https://sourceforge.net/projects/xampp/files/XAMPP%20Windows/)  
※今回は「xampp-portable-windows-x64-7.4.27-2-VC15.zip」

### ダウンロードしたzipファイルを解凍、格納されているxamppフォルダを`C:\sites`配下に配置
<pre>
C:\sites\xampp
</pre>

### 解凍したフォルダ名を変更 ※「xampp」->「connect_cms_php_7427」
<pre>
C:\sites\connect_cms_php_7427
</pre>

### 下記のファイルを実行
<pre>
C:\sites\connect_cms_php_7427\setup_xampp.bat
</pre>

### 下記のファイルを実行
<pre>
C:\sites\connect_cms_php_7427\xampp-control.exe
</pre>

### apacheとmysqlを起動
![image](https://user-images.githubusercontent.com/13323806/158019741-6db2dd58-76ef-4a5c-aae7-fbc998bae783.png)

### （ブラウザ）動作確認
http://localhost  
※「Welocome to XAMPP」等と表示されていれば成功

### phpMyAdminからConnect-CMS用のDB作成
http://localhost/phpmyadmin  
（例）DB名「connect_cms_php_7427」、文字コード「utf8mb4_general_ci」
![image](https://user-images.githubusercontent.com/13323806/158019886-342b58eb-4080-419a-b11c-66475e7cb419.png)

### htdocsの中にあるファイルとフォルダをすべて削除
<pre>
C:\sites\connect_cms_php_7427\htdocs
※「htdocs」フォルダは残します。
</pre>

### （コマンドプロンプト作業）コマンドプロンプトを起動
※Windowsキー＋Rで出てくるウィンドウに「cmd」と入力、Enterでコマンドプロンプトが立ち上がります。

### （コマンドプロンプト作業）git clone ※Connect-CMSのソースコードをダウンロード
<pre>
git clone https://github.com/opensource-workshop/connect-cms.git C:\sites\connect_cms_php_7427\htdocs
</pre>

### （コマンドプロンプト作業）バージョン指定（任意） 
※「git clone」時点ではConnect-CMSは開発版（最新ソース）になります。  
※バージョン指定を行う場合は後述ページ「（参考）Update」の「２．アップデートの実行」を参考にコマンドを実行してください。 
* [（参考）Update](https://github.com/opensource-workshop/connect-cms/wiki/Update-(%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88)#%E3%82%A2%E3%83%83%E3%83%97%E3%83%87%E3%83%BC%E3%83%88)

### ファイル「.env.sample」をコピーして「.env」にファイル名を変更
<pre>
C:\sites\connect_cms_php_7427\htdocs\.env.example

↓

C:\sites\connect_cms_php_7427\htdocs\.env
</pre>
<pre>
＜修正内容＞
DB_DATABASE=connect_cms_php_7427
DB_USERNAME=root
DB_PASSWORD=※DB作成時にパスワード設定している場合はそのパスワードをセット

※メールサーバがある場合はさらに下記を編集
※使用しない場合はデフォルトのまま
MAIL_DRIVER=smtp
MAIL_HOST=mail.test.jp
MAIL_PORT=587
MAIL_USERNAME=inoue@test.jp
MAIL_PASSWORD=xyz
MAIL_ENCRYPTION=null
</pre>

### 下記のファイルをテキストエディタ等で編集
<pre>
C:\sites\connect_cms_php_7427\apache\conf\httpd.conf
</pre>
<pre>
＜編集内容＞
DocumentRoot "/sites/connect_cms_php_7427/htdocs"
<Directory "/sites/connect_cms_php_7427/htdocs">
↓

DocumentRoot "/sites/connect_cms_php_7427/htdocs/public"
<Directory "/sites/connect_cms_php_7427/htdocs/public">
</pre>

### （コマンドプロンプト作業）ルートフォルダに移動
<pre>
cd C:\sites\connect_cms_php_7427\htdocs
</pre>

### （コマンドプロンプト作業）composerをダウンロード ※Connect-CMS動作に必要な周辺プログラムをダウンロードする為の管理ソフトウェアを取得
<pre>
C:\sites\connect_cms_php_7427\php\php -r "eval('?>'.file_get_contents('https://getcomposer.org/installer'));"
</pre>

### （コマンドプロンプト作業）composer installを実行 ※Connect-CMS動作に必要な周辺プログラムのダウンロード
<pre>
C:\sites\connect_cms_php_7427\php\php composer.phar install --no-dev
</pre>

### （コマンドプロンプト作業）APP KEY生成
<pre>
C:\sites\connect_cms_php_7427\php\php artisan key:generate

**************************************
*     Application In Production!     *
**************************************

 Do you really wish to run this command? (yes/no) [no]:
 > yes        ← yes を入力
</pre>

### （コマンドプロンプト作業）Connect-CMS用のテーブルと初期レコード生成
<pre>
C:\sites\connect_cms_php_7427\php\php artisan migrate:fresh --seed

**************************************
*     Application In Production!     *
**************************************

 Do you really wish to run this command? (yes/no) [no]:
 > yes        ← yes を入力
</pre>

### XAMPPコントロールパネルからapacheを再起動 ※「Stop」->「Start」でOKです。
![image](https://user-images.githubusercontent.com/13323806/158019741-6db2dd58-76ef-4a5c-aae7-fbc998bae783.png)

### （ブラウザ）動作確認
http://localhost

### ログイン
初期ID、パスワードは以下の初期データを確認してください。  
ログイン後はログインID、パスワードを変更してください。  
https://github.com/opensource-workshop/connect-cms/blob/master/database/seeders/DefaultUsersTableSeeder.php

### インストール完了
以上で、WindowsへのConnect-CMSのインストールは完了です。  

### アップデート
アップデート方法は以下のページを参考にしてください。  
[[Update (アップデート)]]
- PHPについて
    - 本手順では環境変数にPHP設定（いわゆる「PHPのPATHを通す」こと）をしていません。
    - この為、他手順の「php artisan ～」等の「php ～」コマンドは「 C:\sites\connect_cms_php_7427\php\php ～」として読み替えて実行する必要があります。
    - 他手順と同様「php artisan ～」として実行したい場合、Windowsの環境変数にPHPのPATHを設定してください。
        - 「windows php パスを通す」等で検索すれば情報を辿れます。