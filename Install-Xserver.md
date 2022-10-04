## Xserverへのインストール方法を説明します。
  
### 前提
* Xserverの初期ドメインにインストールする。
* http://USERNAME.xsrv.jp/
* HTTPSでインストールする場合の記述はまだ
* USERNAME はサーバーIDに置き換えてください。
  
### データベース作成
* MariaDB10.5
* 文字コード：UTF-8(utf8)
* ユーザ名：USERNAME
* データベース名：USERNAME_test01
* データベースパスワード：*********
  
### SSH 接続
* 事前に2段階認証を設定し、接続可能な状態にしてください。
  
### Connect-CMS インストール用ディレクトリ作成
<pre>
$ cd ~/USERNAME.xsrv.jp
</pre>
  
### Connect-CMS Clone
<pre>
$ git clone https://github.com/opensource-workshop/connect-cms.git
</pre>

### Connect-CMS バージョン指定インストール（最新）
<pre>
$ git checkout $(git describe --tags --abbrev=0)
</pre>


### コマンドラインPHPのバージョン指定
<pre>
$ mkdir $HOME/bin
$ ln -s /usr/bin/php7.3 $HOME/bin/php
$ vi ~/.bashrc
- 最下部に追加
	export PATH=$HOME/bin:$PATH
$ source ~/.bashrc
</pre>

### Composerインストール
ディレクトリ移動＆確認
<pre>
$ cd ~/USERNAME.xsrv.jp/connect-cms/
$ pwd
/home/USERNAME/USERNAME.xsrv.jp/connect-cms
</pre>

#### Composerダウンロード
<pre>
$ curl -sS https://getcomposer.org/installer | php
All settings correct for using Composer
Downloading...

Composer (version 2.0.8) successfully installed to: /home/USERNAME/connect-cms/test01/composer.phar
Use it: php composer.phar
</pre>
#### ComposerによりConnect-CMS依存ライブラリのインストール
<pre>
$ php composer.phar install --no-dev
Loading composer repositories with package information
Installing dependencies (including require-dev) from lock file
Package operations: 86 installs, 0 updates, 0 removals
  - Installing kylekatarnls/update-helper (1.2.0): Loading from cache
  - Installing symfony/thanks (v1.2.4): Loading from cache
  - Installing symfony/polyfill-ctype (v1.13.1): Loading from cache
・・・
</pre>

### Connect-CMS初期設定
.URL、データベース設定
<pre>
$ cp .env.example .env
</pre>
.envの変更点
<pre>
APP_URL=http://USERNAME.xsrv.jp
DB_DATABASE=USERNAME_test01
DB_USERNAME=USERNAME
DB_PASSWORD=***********
</pre>
APP_KEYの生成
<pre>
$ php artisan key:generate

**************************************
*     Application In Production!     *
**************************************

 Do you really wish to run this command? (yes/no) [no]:
 > yes        ← yes を入力

Application key [base64:***************************************] set successfully.
</pre>
データベーステーブルの初期構築
<pre>
$ php artisan migrate

**************************************
*     Application In Production!     *
**************************************

 Do you really wish to run this command? (yes/no) [no]:
 > yes        ← yes を入力
・・・
</pre>
データベーステーブルへ初期データ追加
<pre>
$ php artisan db:seed

**************************************
*     Application In Production!     *
**************************************

 Do you really wish to run this command? (yes/no) [no]:
 > yes        ← yes を入力

Seeding: DefaultPagesTableSeeder
Seeding: DefaultUsersTableSeeder
・・・
</pre>

### シンボリックリンク作成
Xserverではpublic_htmlをドキュメントルートとなので、リネームし、シンボリックリンクを作成する。

<pre>
$ mv /home/USERNAME/USERNAME.xsrv.jp/public_html /home/USERNAME/USERNAME.xsrv.jp/public_html_old
$ ln -s ~/USERNAME.xsrv.jp/connect-cms/public/ ~/USERNAME.xsrv.jp/public_html
</pre>

### サイトにアクセスする
<pre>
http://USERNAME.xsrv.jp
</pre>

でサイトにアクセスする。

### ログイン
初期ID、パスワードは以下の初期データを確認してください。  
ログイン後はログインID、パスワードを変更してください。  
https://github.com/opensource-workshop/connect-cms/blob/master/database/seeders/DefaultUsersTableSeeder.php

### インストール完了
以上で、XserverへのConnect-CMSのインストールは完了です。  

### アップデート
Connect-CMSは現在（2021-01-04）、活発に開発されているCMSです。  
適宜アップデートすることをお勧めします。  
アップデート方法は以下のページを参考にしてください。  
[[Update (アップデート)]]