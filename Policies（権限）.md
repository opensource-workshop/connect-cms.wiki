* Authority and Roles（権限と役割）  
  
Base（基本）  
<table>
<thead>
<tr>
    <th nowrap colspan=2>Authority（権限）</th>
    <th nowrap colspan=5>role（役割）</th>
</tr>
<tr>
    <th nowrap>Target<br />（対象）</th>
    <th nowrap>action<br />（権限）</th>
    <th nowrap>reporter<br />（記事追加）</th>
    <th nowrap>arrangement<br />（配置）</th>
    <th nowrap>approval<br />（承認）</th>
    <th nowrap>article<br />（記事修正）</th>
    <th nowrap>article_admin<br />（記事管理者）</th>
</tr>
</thead>
<tbody>
<tr>
    <th nowrap rowspan="5">frames<br />（フレーム）</th>
    <th nowrap>create（追加）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>move（移動）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>edit（編集）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>delete（削除）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
    <tr>
    <th nowrap>change（選択）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
<th nowrap>OK</th>
</tr>
<tr>
    <th nowrap rowspan="10">buckets<br />（バケツ）</th>
    <th nowrap>create（作成）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>delete（削除）</th>
    <th nowrap></th>
    <th nowrap>Own Only</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>addColumn<br />（カラム追加）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>editColumn<br />（カラム編集）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>deleteColumn<br />（カラム削除）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>reloadColumn<br />（カラム再設定）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>upColumnSequence<br />（カラム上移動）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>downColumnSequence<br />（カラム下移動）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>saveColumn<br />（カラム保存）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>downloadCsv<br />（CSVダウンロード）</th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap rowspan="4">posts<br />（記事）</th>
    <th nowrap>create（追加）</th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>update（変更）</th>
    <th nowrap>Own Only</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>delete（削除）</th>
    <th nowrap>Own Only</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap>OK</th>
</tr>
<tr>
    <th nowrap>approval（承認）</th>
    <th nowrap></th>
    <th nowrap></th>
    <th nowrap>OK</th>
    <th nowrap></th>
    <th nowrap>OK</th>
</tr>
</tbody>
</table>  

        'role_article_admin' => 'コンテンツ管理者',
        'role_arrangement'   => 'プラグイン管理者',
        'role_article'       => 'モデレータ',
        'role_approval'      => '承認者',
        'role_reporter'      => '編集者',
        'role_guest'         => 'ゲスト',

* How to specify in PHP（PHPでの指定方法）  

```
// Authority Check（権限チェック）
if ($this->can('posts.create')) {
    return $this->view_error(403);
}

// Authority Check with Posts（POSTデータの権限チェック）
if ($this->can('posts.update', $blogs_post, 'blogs')) {
    return $this->view_error(403);
}

// Role Check（役割チェック）
if ($this->can('role_reporter')) {
    return $this->view_error(403);
}

// Role Check with Posts（POSTデータの役割チェック）* Unimplemented（未実装）
if ($this->can('role_approval', $blogs_post, 'blogs')) {
    return $this->view_error(403);
}
```
  
* How to specify in Blade Template（ブレードテンプレートでの指定方法）  
  
```
{{-- Authority Check（権限チェック） --}}
@can('posts.create','blogs')
...
@endcan

{{-- Authority Check with Posts（POSTデータの権限チェック） --}}
@can('posts.update',[[$post, 'blogs']])
...
@endcan

{{-- Role Check（役割チェック） --}}
@can('role_reporter','blogs')
...
@endcan

{{-- Role Check with Posts（POSTデータの役割チェック）* Unimplemented（未実装） --}}
@can('role_reporter',[[$post, 'blogs']])
...
@endcan
```
  
Manage（管理）  
<table>
<thead>
<tr>
<th nowrap colspan=2>role（役割）</th>
<tr>
<th nowrap>Explain（説明）</th>
<th nowrap>Define（定義）</th>
</tr>
</tr>
</thead>
<tbody>
<tr>
<td nowrap>System manager</td>
<td nowrap>admin_system</td>
</tr>
<tr>
<td nowrap>Page manager</td>
<td nowrap>admin_page</td>
</tr>
<tr>
<td nowrap>Site manager</td>
<td nowrap>admin_site</td>
</tr>
<tr>
<td nowrap>User manager</td>
<td nowrap>admin_user</td>
</tr>
</tbody>
</table>  
  
## 関連

* [[コントローラー側の$this--can()-の調査]]
