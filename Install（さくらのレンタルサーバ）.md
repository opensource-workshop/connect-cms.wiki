## さくらのレンタルサーバへのインストール方法を説明します。
  
### 前提
* さくらのレンタルサーバの初期ドメインにディレクトリインストールする。
* https://USERNAME.sakura.ne.jp/test01/
* HTTPSでインストールする場合は、共有SSL設定は済ませておく。
  
### データベース作成
* MySQL5.7
* 文字コード：UTF-8(utf8)
* ユーザ名：USERNAME
* データベース名：USERNAME_test01
* データベースパスワード：*********
  
### SSH 接続
* さくらインターネットのユーザ名、パスワードでSSH接続する。
* WinSCPで接続し、puttyでターミナルを立ち上げておくなどすると、便利かなと思います。
  
## Connect-CMS インストール用ディレクトリ作成
<pre>
% cd /home/USERNAME  
% mkdir connect-cms  
% cd connect-cms  
</pre>
  
### Connect-CMSコピー