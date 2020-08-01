## 概要
ユーザPtランキング

## エンドポイント
~~~
/api/v1/ranking
~~~

## Request: GET
#### Request Header
~~~
Authorization: Bearer {{access_token}}
~~~

#### Request Body
|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|start|int|○|取得開始位置||
|limit|int|○|取得数リミット||

#### Response
|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|ranking|array|○|[ユーザオブジェクト](ユーザオブジェクト定義)リスト|昇順|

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