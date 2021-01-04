## さくらのレンタルサーバへのインストール方法を説明します。
  
### 前提
* さくらのレンタルサーバの初期ドメインにディレクトリインストールする。
* https://USERNAME.sakura.ne.jp/test01/
* HTTPSでインストールする場合は、共有SSL設定は済ませておく。
* USERNAME はさくらインターネットのユーザ名に置き換えてください。
  
### データベース作成
* MySQL5.7
* 文字コード：UTF-8(utf8)
* ユーザ名：USERNAME
* データベース名：USERNAME_test01
* データベースパスワード：*********
  
### SSH 接続
* さくらインターネットのユーザ名、パスワードでSSH接続する。
* WinSCPで接続し、puttyでターミナルを立ち上げておくなどすると、便利かなと思います。
  
### Connect-CMS インストール用ディレクトリ作成
<pre>
% cd /home/USERNAME  
% mkdir connect-cms  
% cd connect-cms  
% pwd
/home/USERNAME/connect-cms
</pre>
  
### Connect-CMSコピー
<pre>
% git clone https://github.com/opensource-workshop/connect-cms.git test01
Cloning into 'test01'...
remote: Enumerating objects: 279, done.
remote: Counting objects: 100% (279/279), done.
remote: Compressing objects: 100% (153/153), done.
remote: Total 21847 (delta 184), reused 188 (delta 121), pack-reused 21568
Receiving objects: 100% (21847/21847), 9.70 MiB | 5.94 MiB/s, done.
Resolving deltas: 100% (16263/16263), done.
</pre>
