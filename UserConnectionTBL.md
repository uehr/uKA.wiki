spring-socialプラグイン用TBL

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|userId|varchar(255)|○|ユーザID|PK|
|providerId|varchar(255)|○|プロバイダID|PK|
|providerUserId|varchar(255)|○|プロバイダユーザID|PK|
|rank|int|○|||
|displayName|varchar(255)|✖︎|表示名||
|profileUrl|varchar(512)|✖︎|プロフィールURL||
|imageUrl|varchar(512)|✖︎|イメージURL||
|accessToken|varchar(1024)|○|アクセストークン||
|secret|varchar(255)|✖︎|シークレットトークン||
|refreshToken|varchar(255)|✖︎|リフレッシュトークン||
|expireTime|bigint|✖︎|失効時間||
|joinRanking|boolean|○|ランキングへ参加するか||