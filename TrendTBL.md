TwitterトレンドTBL

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|trendingAt|datetime|○|トレンド時刻|PK|
|rank|int|○|トレンド順位|PK|
|word|varchar(280)|○|トレンドワード||
|createdAt|datetime|○|作成日時||
|updatedAt|datetime|○|更新日時||