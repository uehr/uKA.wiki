ヒットログ格納TBL

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|id|int|○|ヒットログID|PK|
|userId|varchar(255)|○|ユーザID|FK(from:UserConnectionTBL)|
|rank|int|○|ヒット時のトレンド順位||
|word|varchar(280)|○|ヒットした予測ワード||
|date|datetime|○|ヒット時の日時||
|createdAt|datetime|○|作成日時||
|updatedAt|datetime|○|更新日時||
