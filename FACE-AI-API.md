WYSIWYGのAI顔認識プラグインから呼び出される、外部サービスAPIの仕様を記載します。
AI顔認識プラグインは、写真から顔を検出し、自動的にぼかし処理をするプラグインです。

## Request

### HTTP request

```
POST
```

### Parameters

| Parameter name | Value | Required | Description |
| -------------- | ----- | -------- | ----------- |
| api_key | string | Required  | APIキーによってAPIを使えるか判定します。 |
| mosaic_fineness| string | Required  | モザイクの粗さを指定します。選択肢は rough、medium、minute です。 |
| photo | string | Required | base64形式に変換された写真ファイルです。 |
| extension | string | Required | 処理する写真のファイル形式を指定します。jpg、png が指定できます。 |

## Response

正常時、json形式でbase64形式の画像を返します。

```json
[
  "mosaic_photo" => base64形式の変換後の写真データ,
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
