# `GET /api/v1/session`

#### 概要
セッション取得

#### Request Header
要求なし

#### Request Body
要求なし

#### Response

ステータスコード：　`200`

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|session|[ユーザオブジェクト](ユーザオブジェクト定義)|○|ログイン中のユーザ情報||

~~~
{
  session: {ユーザオブジェクト}
}
~~~

***

# `DELETE /api/v1/session`

#### 概要
ログアウト（セッション破棄）

#### Request Header
要求なし

#### Request Body
要求なし

#### Response

ステータスコード：　`204`