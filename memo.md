永原のメモ。  
  
### middleware から controller へ値を渡す。
request 経由  
Middleware/ConnectInit でConfig など取得。この方式を試してイケそうなら、共通的に使用するデータはこの方法へ修正していきたい。  
  
### 掲示板の仕様
子記事のあるpost はモデレータ以上でなければ更新できない。    
  
### データ投稿テスト（承認、一時停止）
<!--
<table>
<thead>
<tr>
<th>投稿者権限</th>
<th>状態１</th>
<th>状態２</th>
<th>状態３</th>
<th>状態４</th>
</tr>
</thead>
<tbody>
<tr>
<th>編集者</th>
<td>承認待ち</td>
<td>表示・編集</td>
<td>表示</td>
<td>表示・編集</td>
<td>表示</td>
<td>表示</td>
</tr>
<tr>
<th>1:一時保存</th>
<td>表示・編集</td>
<td>表示・編集</td>
<td>非表示</td>
<td>表示・編集</td>
<td>非表示</td>
<td>非表示</td>
</tr>
<tr>
<th>2:承認待ち</th>
<td>表示・編集・承認</td>
<td>表示・編集・承認</td>
<td>表示・承認</td>
<td>表示・編集</td>
<td>非表示</td>
<td>非表示</td>
</tr>
</tbody>
</table>
-->  
### データ表示テスト（承認、一時停止）
<table>
<thead>
<tr>
<th>データ条件</th>
<th>記事管理者</th>
<th>モデレータ</th>
<th>承認者</th>
<th>編集者<br />（自分の記事）</th>
<th>編集者<br />（他者の記事）</th>
<th>ゲスト</th>
</tr>
</thead>
<tbody>
<tr>
<th>0:公開</th>
<td>表示・編集</td>
<td>表示・編集</td>
<td>表示</td>
<td>表示・編集</td>
<td>表示</td>
<td>表示</td>
</tr>
<tr>
<th>1:一時保存</th>
<td>表示・編集</td>
<td>表示・編集</td>
<td>非表示</td>
<td>表示・編集</td>
<td>非表示</td>
<td>非表示</td>
</tr>
<tr>
<th>2:承認待ち</th>
<td>表示・編集・承認</td>
<td>表示・編集・承認</td>
<td>表示・承認</td>
<td>表示・編集</td>
<td>非表示</td>
<td>非表示</td>
</tr>
</tbody>
</table>
  
