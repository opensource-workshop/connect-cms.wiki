### Request（要求）  
* Both temporary data and confirmed data  
（一時データと確認済みデータの両方）  
* Both data awaiting approval and confirmed data  
（承認待ちデータと確認済みデータの両方）  
* Preview reflecting data waiting for approval  
（承認待ちのデータを反映したプレビュー）  
* Reuse past data (add history without deleting)  
（過去のデータを再利用（削除せずに履歴を追加））  
* Conditional data cleaning (management function)  
（条件付きデータクリーニング（管理機能））  
### Poicy（方針） 
* Managed with Active flag (WYSIWYG only)  
（Activeフラグで管理（WYSIWYGのみ））  
### Implementation（実装）
* Has an active flag  
（アクティブフラグを持つ）
* Flag contents（フラグ内容  ）  
0:Active（表示）,  
1:Temporary（一時保存）,  
2:Approval pending（承認待ち）,  
9:History（履歴）