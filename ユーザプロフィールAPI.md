# `GET /api/v1/user/?id={user_id}`

## 概要
ユーザプロフィール取得API

## Request Header
要求なし

## Request Body
要求なし

## Response
ステータスコード： `200`

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|user|object|○|[ユーザオブジェクト](ユーザオブジェクト定義)||

~~~
{
  user: {ユーザオブジェクト}
}
~~~