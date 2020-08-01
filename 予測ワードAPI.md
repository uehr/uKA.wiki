# `GET /api/v1/predict_words`

## 概要
設定中のトレンド予測ワードを取得

## Request Header
~~~
Authorization: Bearer {{access_token}}
~~~

## Request Body
要求なし

## Response: 成功
ステータスコード：`200`

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|predict_words|array(string)|○|予測ワード||

~~~
{
  predict_words: [
    "word1",
    "word2",
    "word3"
  ]
}
~~~

## Response 失敗
ステータスコード：`200以外`

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|error_code|int|○|[エラーコード](エラーコード定義)|`001`|

***

# `POST /api/v1/predict_words`

## 概要
トレンド予測ワードを設定

## Request Header
~~~
Authorization: Bearer {{access_token}}
~~~

## Request Body
|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|predict_words|array(string)|○|予測ワード||

## Response
ステータスコード: `204`

## Response 失敗
ステータスコード：`200以外`

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|error_code|int|○|[エラーコード](エラーコード定義)|`001`, `003`|
