ゲスト処理  
  
| 関数名         | 説明 
|---             |---  
| index          | 初期表示  
| confirm        | 登録時の確認  
| store          | データ登録  


編集処理  
  
| 関数名                  | 説明 
|---                      |---  
| getFirstFrameEditAction | 編集画面の最初のタブ  スーパークラスをオーバーライド  
| editPlugin              | フォーム設定変更画面の表示  
| createPlugin            | フォーム新規作成画面  
| savePlugin              | フォーム登録処理  
| destroyPlugin           | フォーム削除処理  
| editColumn              | カラム編集画面の表示  
| reloadColumn            | カラム再設定関数(POPUP からアクションした場合)  
| settingColumn           | カラム追加関数  
| destroyColumn           | カラム削除関数  
| sequenceUp              | カラム上移動  
| sequenceDown            | カラム下移動  
| cancel                  | カラム編集キャンセル関数  
| save                    | カラム保存関数  
| change                  | データ紐づけ変更関数


内部関数  
  
| 関数名                  | 説明 
|---                      |---             
| getForms                | データ取得  
| getFormsColumns         | カラムデータ取得  
| getFormsColumnsSelects  | カラムの選択肢用データ取得  
| getFormFrame            | 紐づくフォームID とフレームデータの取得  
| formSessionMarge        | メインの画面内容に詳細画面の内容をSessionから追加する。  

