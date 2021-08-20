さくらのレンタルサーバを使ったドキュメントルートへのインストール方法  
  
* さくらのレンタルサーバの初期ドメインでは、ドキュメントルート（ディレクトリではない）へのインストールはできない。
* 独自ドメインを使うと、ドキュメントルートにインストールできる。
* 独自ドメインは購入したものでも良いし、さくらのレンタルサーバで用意されているものから、サブドメイン（ホスト名）を追加する形式でも良い。
* Connect-CMS のインストールは、公開ディレクトリとは別の場所にインストールする。  
* 例： /home/xxx/connect-cms/www
* 公開ディレクトリには、インストールしたディレクトリへのシンボリックリンクを作成する。
* 例： /home/xxx/www/_public_root  は、/home/xxx/connect-cms/www/public へのシンボリックリンク
* シンボリックリンク作成のコマンド  % ln -s /home/xxx/connect-cms/www/public/ _public_root
  
ディレクトリイメージ  
![ディレクトリイメージ](https://github.com/opensource-workshop/connect-cms/wiki/images/install/sakura/original_domain/dir_sample.png)  
  
ドメインリスト  
![ドメインリスト](https://github.com/opensource-workshop/connect-cms/wiki/images/install/sakura/original_domain/domain_list.png)
  
ドメイン設定内容  
![ドメイン設定内容](https://github.com/opensource-workshop/connect-cms/wiki/images/install/sakura/original_domain/domain_detail.png)
