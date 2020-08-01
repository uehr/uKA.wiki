ヒットログ格納TBL

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|id|int|○|ヒットログID||
|userId|varchar(255)|○|ユーザID|FK(UserConnectionTBL)|
|rank|int|○|ヒット時のトレンド順位||
|word|varchar(280)|○|ヒットした予測ワード||
|date|datetime|○|ヒット時の日時||
|created_at|datetime|○|||
|updated_at|datetime|○|||
