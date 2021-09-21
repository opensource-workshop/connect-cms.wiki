WYSIWYGのPDFアップロードプラグインから呼び出している、外部サービスAPIの仕様を記載します。<br />
PDFアップロードプラグインは、PDFサムネイルを自動作成するプラグインです。<br />

## Request

### HTTP request

```
POST
```

### Parameters

| Parameter name | Value | Required | Description |
| -------------- | ----- | -------- | ----------- |
| api_key | string | Required  | APIキーによってAPIを使えるか判定します。 |
| pdf | string | Required  | base64形式に変換されたPDFファイルです。<br />このPDFを使ってサムネイル画像を生成します。 |
| pdf_password | string |  | PDFのパスワードです。<br />パスワード付PDFからサムネイル画像を生成する場合に使用します。 |
| scale_of_pdf_thumbnails | int |  | サムネイルの大きさを指定します。<br />大きさの値は [WidthOfPdfThumbnail::getScale()](https://github.com/opensource-workshop/connect-cms/blob/master/app/Enums/WidthOfPdfThumbnail.php) から取得します。 |
| number_of_pdf_thumbnails | int |  | サムネイルの数を指定します。<br />値は [NumberOfPdfThumbnail](https://github.com/opensource-workshop/connect-cms/blob/master/app/Enums/NumberOfPdfThumbnail.php) の定数メンバから取得します。<br />値で`all` がAPIサーバに来た場合、全ページサムネイルを出力します。 |


## Response

正常時、json形式でbase64形式のpng画像を配列して返す。

```json
[
  "iVBORw0KGgoAAAAN...base64形式のpng画像...(省略)",
  "iVBORw0KGgoAAAAN...base64形式のpng画像...(省略)"
]
```

## Error-Response

エラー時、json形式で返す。

```json
{
  "errors": {
    "message": "エラーメッセージ"
  }
}
```

