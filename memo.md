永原のメモ。  
  
### middleware から controller へ値を渡す。
request 経由  
Middleware/ConnectInit でConfig など取得。この方式を試してイケそうなら、共通的に使用するデータはこの方法へ修正していきたい。  
  
### 掲示板の仕様
子記事のあるpost はモデレータ以上でなければ更新できない。    
  
### データ投稿テスト（投稿権限）
<table>
<thead>
<tr>
<th>権限設定</th>
<th>権限</th>
<th>アクション</th>
<th>状態</th>
</tr>
</thead>
<tbody>
<tr>
<td>編集者：投稿不可、承認不要</td>
<td>編集者</td>
<td>edit 画面開く</td>
<td>権限エラー</td>
</tr>
<tr>
<td>編集者：投稿可、承認不要</td>
<td>編集者</td>
<td>edit 画面開く</td>
<td>編集可能</td>
</tr>
<tr>
<td>編集者：投稿不可に変更、承認不要</td>
<td>編集者</td>
<td>登録確定</td>
<td>権限エラー</td>
</tr>
<tr>
<td>編集者：投稿可、承認不要</td>
<td>編集者</td>
<td>登録確定</td>
<td>公開</td>
</tr>
</tbody>
</table>
  
### データ投稿テスト（他者の公開記事に対する権限）
<table>
<thead>
<tr>
<th>権限設定</th>
<th>権限</th>
<th>アクション</th>
<th>状態</th>
</tr>
</thead>
<tbody>
<tr>
<td>編集者Ａ：投稿可、承認不要</td>
<td>編集者Ａ</td>
<td>記事投稿</td>
<td>公開</td>
</tr>
<tr>
<td>↑</td>
<td>編集者Ａ</td>
<td>編集</td>
<td>編集可能</td>
</tr>
<tr>
<td>編集者Ｂ：投稿可、承認不要</td>
<td>編集者Ｂ</td>
<td>edit 画面開く</td>
<td>権限エラー</td>
</tr>
<tr>
<td>編集者Ｂ：一時的にモデレータ、投稿可</td>
<td>編集者Ｂ</td>
<td>edit 画面開く</td>
<td>編集可能</td>
</tr>
<tr>
<td>編集者Ｂ：権限を編集者に戻す、投稿可</td>
<td>編集者Ｂ</td>
<td>変更確定</td>
<td>権限エラー</td>
</tr>
</tbody>
</table>
  
### データ投稿テスト（他者の一時保存記事に対する権限）
<table>
<thead>
<tr>
<th>権限設定</th>
<th>権限</th>
<th>アクション</th>
<th>状態</th>
</tr>
</thead>
<tbody>
<tr>
<td>編集者Ａ：投稿可、承認不要</td>
<td>編集者Ａ</td>
<td>一時保存</td>
<td>一時保存</td>
</tr>
<tr>
<td>↑</td>
<td>編集者Ａ</td>
<td>編集</td>
<td>編集可能</td>
</tr>
<tr>
<td>編集者Ｂ：投稿可、承認不要</td>
<td>編集者Ｂ</td>
<td>edit 画面開く</td>
<td>権限エラー</td>
</tr>
<tr>
<td>編集者Ｂ：一時的にモデレータ、投稿可</td>
<td>編集者Ｂ</td>
<td>edit 画面開く</td>
<td>編集可能</td>
</tr>
<tr>
<td>編集者Ｂ：権限を編集者に戻す、投稿可</td>
<td>編集者Ｂ</td>
<td>変更確定</td>
<td>権限エラー</td>
</tr>
</tbody>
</table>
  
### データ承認テスト（編集者Ａの承認待ちデータがある状態）
<table>
<thead>
<tr>
<th>権限設定</th>
<th>権限</th>
<th>アクション</th>
<th>状態</th>
</tr>
</thead>
<tbody>
<tr>
<td>ゲスト：投稿不可</td>
<td>ゲスト</td>
<td>一覧</td>
<td>非公開</td>
</tr>
<tr>
<td>↑</td>
<td>↑</td>
<td>詳細表示</td>
<td>権限エラー</td>
</tr>
<tr>
<td>編集者Ａ：投稿可、承認不要</td>
<td>編集者Ａ</td>
<td>edit 画面開く</td>
<td>編集画面</td>
</tr>
<tr>
<td>承認者</td>
<td>承認者</td>
<td>edit 画面開く</td>
<td>承認ボタン</td>
</tr>
<tr>
<td>↑</td>
<td>↑</td>
<td>承認</td>
<td>公開</td>
</tr>
</tbody>
</table>
  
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
  
