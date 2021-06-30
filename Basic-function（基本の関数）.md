### Plugins Basic function（プラグインの基本の関数）   
  
<table>
<thead>
<tr>
    <th nowrap></th>
    <th nowrap>Method<br />（処理）</th>
    <th nowrap>Function name<br />（関数名）</th>
    <th nowrap>Authority<br />（適用される権限）</th>
    <th nowrap>利用プラグイン</th>
</tr>
</thead>
<tbody>
<tr>
    <td nowrap rowspan="11">Posts<br />（記事）</td>
    <td nowrap>Default<br />（初期表示画面）</td>
    <td nowrap>index</td>
    <td nowrap>None（なし）</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>New post form<br />（記事新規画面）</td>
    <td nowrap>create</td>
    <td nowrap>posts.create</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Edit post form<br />（記事編集画面）</td>
    <td nowrap>edit</td>
    <td nowrap>posts.update</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Show post<br />（記事表示画面）</td>
    <td nowrap>show</td>
    <td nowrap>None（なし）</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Store post<br />（記事新規登録処理）</td>
    <td nowrap>store</td>
    <td nowrap>posts.create</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Edit post<br />（記事更新処理）</td>
    <td nowrap>update</td>
    <td nowrap>posts.update</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Save post<br />（記事登録・更新処理）</td>
    <td nowrap>save</td>
    <td nowrap>posts.create<br />posts.update</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Temporary save<br />（記事一時保存処理）</td>
    <td nowrap>temporarysave</td>
    <td nowrap>posts.create<br />posts.update</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Delete post<br />（記事論理削除処理）</td>
    <td nowrap>delete</td>
    <td nowrap>posts.delete</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Destroy post<br />（記事物理削除処理）</td>
    <td nowrap>destroy</td>
    <td nowrap>posts.delete</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Approval post<br />（承認）</td>
    <td nowrap>approval </td>
    <td nowrap>posts.approval </td>
    <td nowrap></td>
</tr>
<tr>
<td rowspan="15">Buckets&Frames<br />（バケツ＆フレーム）</td>
    <td nowrap>List Buckets<br />（バケツ一覧画面）</td>
    <td nowrap>listBuckets</td>
    <td nowrap>frames.change</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Buckets create form<br />（バケツ新規作成画面）</td>
    <td nowrap>createBuckets</td>
    <td nowrap>frames.create</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Buckets edit form<br />（バケツ設定変更画面）</td>
    <td nowrap>editBuckets</td>
    <td nowrap>frames.edit</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Buckets save<br />（バケツ登録処理）</td>
    <td nowrap>saveBuckets</td>
    <td nowrap>frames.create</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Buckets destroy<br />（バケツ削除処理）</td>
    <td nowrap>destroyBuckets</td>
    <td nowrap>frames.delete</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Buckets change<br />（バケツ紐づけ変更処理）</td>
    <td nowrap>changeBuckets</td>
    <td nowrap>frames.change</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Add Column<br />（カラム追加）</td>
    <td nowrap>addColumn</td>
    <td nowrap>buckets.addColumn</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Edit Column<br />（カラム編集）</td>
    <td nowrap>editColumn</td>
    <td nowrap>buckets.editColumn</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Delete Column<br />（カラム削除）</td>
    <td nowrap>deleteColumn</td>
    <td nowrap>buckets.deleteColumn</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Reload Column<br />（カラム再設定）</td>
    <td nowrap>reloadColumn</td>
    <td nowrap>buckets.reloadColumn</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Up Column Sequence<br />（カラム上移動）</td>
    <td nowrap>upColumnSequence</td>
    <td nowrap>buckets.upColumnSequence</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Down Column Sequence<br />（カラム下移動）</td>
    <td nowrap>downColumnSequence</td>
    <td nowrap>buckets.downColumnSequence</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Save Column<br />（カラム保存）</td>
    <td nowrap>saveColumn</td>
    <td nowrap>buckets.saveColumn</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>Download CSV<br />（CSVダウンロード）</td>
    <td nowrap>downloadCsv</td>
    <td nowrap>buckets.downloadCsv</td>
    <td nowrap></td>
</tr>
<tr>
    <td nowrap>権限設定</td>
    <td nowrap>editBucketsRoles</td>
    <td nowrap>frames.edit</td>
    <td nowrap>
        <li>固定記事
        <li>ブログ
        <li>キャビネット
        <li>掲示板
        <li>カレンダー
        <li>データベース
        <li>FAQ
    </td>
</tr>
</tbody>
</table>  
  
### Get post for update check（更新チェックのための記事を取得）
  
Plugin method is getPost($id)  
  
Call from the core.  
（コアから呼び出します）  
  
POST may be stored as an instance variable.  
（POSTはインスタンス変数として保存できます。）  
