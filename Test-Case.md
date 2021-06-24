### テスト方法の補足
* 一覧で表示されず、編集画面へのリンクが表示されないものは、URLを直接指定してテストする。  
  
### データ表示テスト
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
  
### データ表示テスト（権限はく奪）
* 編集者Ａの記事がある。
* 編集者Ａの投稿権限を不可にする。  
<table>
<thead>
<tr>
<th>テスト内容</th>
<th>対象ユーザ</th>
<th>結果</th>
</tr>
</thead>
<tbody>
<tr>
<th>一覧で自分の記事への編集リンクがでないこと</th>
<td>編集者Ａ</td>
<td>編集リンクは非表示</td>
</tr>
<tr>
<th>編集画面を開いて権限チェック</th>
<td>編集者Ａ</td>
<td>権限エラー</td>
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
  
## 関連ページ

[[Dusk]]