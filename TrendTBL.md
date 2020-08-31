TwitterトレンドTBL

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|id|bigint|○|トレンドID|PK|
|trendingAt|datetime|○|トレンド日時||
|rank|int|○|トレンド順位||
|word|varchar(280)|○|トレンドワード||
|createdAt|datetime|○|作成日時||
|updatedAt|datetime|○|更新日時||