# `GET /api/v1/ranking`

## 概要
ユーザPtランキング

## Request Header
~~~
Authorization: Bearer {{access_token}}
~~~

## Request Body
|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|start|int|○|取得開始位置||
|limit|int|○|取得数リミット||

## Response
ステータスコード： `200`

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|ranking|array([ユーザオブジェクト](ユーザオブジェクト定義))|○|ランキング情報|昇順|

~~~
{
  ranking: [
    {ユーザオブジェクト},
    {ユーザオブジェクト},
    {ユーザオブジェクト},
    {ユーザオブジェクト},
    {ユーザオブジェクト}
  ]
}
~~~