## 概要
ユーザプロフィール取得API

## エンドポイント
~~~
/api/v1/users/?id={user_id}
~~~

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