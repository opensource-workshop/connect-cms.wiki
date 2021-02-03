
## サンプル実装

ブログに仮実装の場合

### PDF出力結果

[sample.pdf](https://github.com/opensource-workshop/connect-cms/wiki/files/tcpdf/sample.pdf)

### ファイル配置

* `resources\pdf\template.pdf` PDFオーバーレイするファイル 
  * [template.pdf](https://github.com/opensource-workshop/connect-cms/wiki/files/tcpdf/template.pdf) よりコピー
* `resources\cert\tcpdf.crt` 証明書
  * [tcpdf.crt](https://github.com/opensource-workshop/connect-cms/wiki/files/tcpdf/tcpdf.crt) よりコピー
  * コピー元：`vendor\tecnickcom\tcpdf\examples\data\cert\tcpdf.crt`
* ※ tcpdf, fpdiライブラリ、IPAフォントは、Connect-CMS最新githubから持ってこれます。<br />
  * `tcpdf` PDF作成するPHPライブラリ<br />
  * `fpdi` PDFオーバーレイに必要なPHPライブラリ（ベースとなるPDFの上に文字を追記できる）<br />
  * `IPAフォント` 日本語フォント。PDFに日本語書き込みに使用<br />

### ダウンロード呼び出し blade
```html
<a href="{{url('/')}}/download/plugin/blogs/downloadPdf/{{$page->id}}/{{$frame_id}}/"><span class="badge badge-info">PDF出力</span></a>
```

### コントローラー BlogsPlugin

```php
use setasign\Fpdi\Tcpdf\Fpdi;
(省略)
class BlogsPlugin extends UserPluginBase
{
(省略)
    /**
     *  関数定義（コアから呼び出す）
     */
    public function getPublicFunctions()
    {
        // 標準関数以外で画面などから呼ばれる関数の定義
        $functions = array();
        $functions['get']  = ['listCategories', 'rss', 'editBucketsRoles', 'settingBlogFrame', 'downloadPdf'];  // downloadPdf追加
        $functions['post'] = ['saveCategories', 'deleteCategories', 'saveBucketsRoles', 'saveBlogFrame'];
        return $functions;
    }
（省略）

    /**
     * PDFダウンロード
     */
    public function downloadPdf($request, $page_id, $frame_id)
    {
        $pdf = new Fpdi();

        // テンプレートPDFの設定
        $template_path = resource_path('pdf/template.pdf');
        $pdf->setSourceFile($template_path);

        // PDF プロパティ設定
        $pdf->SetTitle('Title aiueo あいうえお');  // PDFドキュメントのタイトルを設定  http://tcpdf.penlabo.net/method/s/SetTitle.html
        $pdf->SetAuthor('Author aiueo あいうえお');  // PDFドキュメントの著者名を設定  http://tcpdf.penlabo.net/method/s/SetAuthor.html
        $pdf->SetSubject('Subject aiueo あいうえお');  // PDFドキュメントのサブジェクト(表題)を設定  http://tcpdf.penlabo.net/method/s/SetSubject.html
        $pdf->SetKeywords('KEY1 KEY2 KEY3 あいうえお'); // PDFドキュメントのキーワードを設定 http://tcpdf.penlabo.net/method/s/SetKeywords.html
        $pdf->SetCreator('Creator aiueo あいうえお');  // PDFドキュメントの製作者名を設定  http://tcpdf.penlabo.net/method/s/SetCreator.html

        // set certificate file. 頭のfile://は必須
        $certificate = 'file://' . resource_path('cert/tcpdf.crt');

        // set additional information
        $info = array(
            'Name' => 'TCPDF',
            'Location' => 'Office',
            'Reason' => 'Testing TCPDF',
            'ContactInfo' => 'http://www.tcpdf.org',
        );

        // set document signature
        $pdf->setSignature($certificate, $certificate, 'tcpdfdemo', '', 2, $info);

        // フォントを登録
        // 追加フォントをtcpdf用フォントファイルに変換してvendor\tecnickcom\tcpdf\fontsに登録
        $font = new \TCPDF_FONTS();
        // フォント・サブセットを使用するか（初期はtrueなので呼ばなくてもいい）
        // $pdf->setFontSubsetting(true);
        // ttfフォントファイルからtcpdf用フォントファイルを生成（tcpdf用フォントファイルがある場合は再生成しない）
        $fontX = $font->addTTFfont(resource_path('fonts/ipaexm.ttf'));

        // ヘッダーの出力を無効化
        $pdf->setPrintHeader(false);

        // フッターの出力を無効化
        $pdf->setPrintFooter(false);

        ////
        //// 1ページ目
        ////
        // ページを追加
        $pdf->addPage();

        // テンプレートの適用
        $page = $pdf->importPage(1);
        $pdf->useTemplate($page);
        // テンプレートを背景とする
        $pdf->setPageMark();

        ////
        //// 氏名
        ////
        $name = 'コネクト　花子';
        // フォント設定
        $pdf->setFont('ipaexm', '', 20);
        // Y(縦mm)指定
        $pdf->SetY(74);
        // C=中央揃え http://tcpdf.penlabo.net/method/w/Write.html
        $pdf->Write(0, $name, '', false, 'C');

        ////
        //// シリアル番号
        ////
        $serial_number = '123456789';
        // フォント設定
        $pdf->setFont('ipaexm', '', 10);
        // X(横mm) / Y(縦mm)指定
        $pdf->SetXY(155, 20);
        $pdf->Write(0, $serial_number);

        ////
        //// 日付
        ////
        $date_of_pdf_issue = '2021/01/01';
        // X(横mm) / Y(縦mm)指定
        $pdf->SetXY(155, 25);
        $pdf->Write(0, $date_of_pdf_issue);

        ////
        //// 2ページ目（詳細）
        ////
        // ページを追加
        $pdf->addPage();

        // テンプレートの適用
        $page = $pdf->importPage(2);
        $pdf->useTemplate($page);
        // テンプレートを背景とする
        $pdf->setPageMark();

        // フォント設定
        $pdf->setFont('ipaexm', '', 10);
        // Y(縦mm)指定
        $pdf->SetY(16);

        $titles = [
            'date' => '日付',
            'detail' => '詳細',
            'source' => '情報源'
        ];
        $datas = [
            [
                'date' => '2021/01/01',
                'detail' => 'ハワイの歴史（history of Hawaii）では、アメリカ合衆国50番目の州として登録されているハワイ州を構成するハワイ諸島における歴史を詳述する。',
                'source' => 'wikipedia'
            ],
            [
                'date' => '2021/01/01',
                'detail' => 'フリードリヒ2世は、神聖ローマ帝国ホーエンシュタウフェン朝の皇帝、及びシチリア王。イタリア史関係では、イタリア名のフェデリーコ2世で呼ばれることが多い',
                'source' => 'wikipedia'
            ],
        ];

        // HTML書き込み
        $pdf->writeHTML(
            $this->view("blogs_pdf", compact('name', 'serial_number', 'date_of_pdf_issue', 'titles', 'datas'))->render()
        );

        // 出力指定 ファイル名+拡張子、D(ダウンロード)／I（ブラウザ表示：デフォ）
        // $pdf->output('sample.pdf', 'D');
        $pdf->output('sample.pdf', 'I');

        return redirect()->back();
    }
}
```

### PDFのHTML部分 resources\views\plugins\user\blogs\default\blogs_pdf.blade.php

```html
{{--
 * 詳細PDFテンプレート
--}}
<!doctype html>
<html>
    <head>
        <meta charset="utf-8">
        <style type="text/css">
            .left {  text-align: left; }
            .center {  text-align: center; }
            .right {  text-align: right; }
            .font_table { font-size: 0.9em; }
            .table_head { color: white; background-color: orange; }

            /* セル幅 */
            .table_width_date { width: 10%; }
            .table_width_detail { width: 75%; }
            .table_width_source { width: 15%; }
        </style>
    </head>

    <body>
        <div class="right">
            氏名：{{$name}}<br />
            シリアル番号：{{$serial_number}}<br />
            日付：{{$date_of_pdf_issue}}
        </div>
        <br />

        <table border="1" width="100%" cellpadding="2" class="font_table">
            <thead>
                <tr class="table_head">
                    <th class="table_width_date">{!! $titles['date'] !!}</th>
                    <th class="table_width_detail center">{!! $titles['detail'] !!}</th>
                    <th class="table_width_source center">{!! $titles['source'] !!}</th>
                </tr>
            </thead>
            <tbody>
                @foreach ($datas as $d)
                <tr>
                    <td class="table_width_date">{!! $d['date'] !!}</td>
                    <td class="table_width_detail">{!! $d['detail'] !!}</td>
                    <td class="table_width_source">{!! $d['source'] !!}</td>
                </tr>
                @endforeach
            </tbody>
        </table>
    </body>
</html>
```

## 参考リンク

* [TCPDF](https://tcpdf.org/)
  * [TCPDFマニュアル（勝手訳）](http://tcpdf.penlabo.net/)
  * [TCPDF電子署名埋め込み-サンプル052](https://tcpdf.org/examples/example_052/)
  * [github](https://github.com/tecnickcom/TCPDF)
  * [packagist](https://packagist.org/packages/tecnickcom/tcpdf)
* [FPDI](https://www.setasign.com/products/fpdi/about/)
* [IPAexフォントおよびIPAフォントについて](https://moji.or.jp/ipafont/)


