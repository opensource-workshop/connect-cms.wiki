永原のメモ。  
  
### middleware から controller へ値を渡す。
request 経由  
Middleware/ConnectInit でConfig など取得。この方式を試してイケそうなら、共通的に使用するデータはこの方法へ修正していきたい。  
  
### 掲示板の仕様
子記事のあるpost はモデレータ以上でなければ更新できない。    
  
### データ表示テスト（承認、一時停止）
<table>
<tr>
<td>データ条件</td>
<td>記事管理者</td>
<td>モデレータ</td>
<td>承認者</td>
<td>編集者<br />（自分の記事）</td>
<td>編集者<br />（他者の記事）</td>
<td>ゲスト</td>
<tr>
<tr>
<td>Active</td>
<td>表示・編集・承認</td>
<td>表示・編集・承認</td>
<td>表示・承認</td>
<td>表示・編集</td>
<td>表示</td>
<tr>
</table>
  
### 保存テスト（承認、一時停止）
<table>
<tr>
<td>保持権限</td>
<td>アクション</td>
<td>結果</td>
<tr>
<tr>
<td>編集者</td>
<td>保存</td>
<td>保存される</td>
<tr>
</table>
