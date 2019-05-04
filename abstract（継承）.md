* PluginBase.php  
  * Manage/ManagePluginBase.php  
    * Manage/PageManage/PageManage.php
  * User/UserPluginBase.php
    * User/Contents/ContentsPlugin.php  

* UserPluginの共通処理  
コンストラクタでpageオブジェクトとframeオブジェクトを生成

* UserPluginのview関数  
以下を自動的にテンプレートに渡す  
$page：ページオブジェクト  
$frame：フレームオブジェクト  
$page_id  
$frame_id  