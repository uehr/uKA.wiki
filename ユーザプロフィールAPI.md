## `GET /api/v1/users/?id={user_id}`

## 概要
ユーザプロフィール取得API

## Request: GET
#### Request Header
要求なし

#### Request Body
要求なし

#### Response
|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|user|object|○|[ユーザオブジェクト](ユーザオブジェクト定義)||

~~~
{
  user: {ユーザオブジェクト}
}
~~~