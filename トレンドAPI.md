## 概要
Twitterトレンド取得API

## request: GET

## response: JSON

|キー|型|必須|概要|メモ|
|---|---|---|---|---|
|{{HH}}|array|○|現在のトレンド（1〜5位）|例）時刻が15:30の場合15:00時点のトレンド|
|{{HH-1}}|array|○|1時間前のトレンド（1〜5位）|例）時刻が15:30の場合14:00時点のトレンド|
|{{HH-2}}|array|○|2時間前のトレンド（1〜5位）|例）時刻が15:30の場合13:00時点のトレンド|

#### example
~~~
{
  15: {
    1: {word: "word1"},
    2: {word: "word2"},
    3: {word: "word3"},
    4: {word: "word4"},
    5: {word: "word5"}
  }, 
  14: {
    1: {word: "word1"},
    2: {word: "word2"},
    3: {word: "word3"},
    4: {word: "word4"},
    5: {word: "word5"}
  },
  13: {
    1: {word: "word1"},
    2: {word: "word2"},
    3: {word: "word3"},
    4: {word: "word4"},
    5: {word: "word5"}
  },
}
~~~