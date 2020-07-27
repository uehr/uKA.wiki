Welcome to the uKA wiki!

# キャッチコピー
### あなたは流行に乗れていますか？【Googleトレンド予測ゲーム】

# コンセプト
- Google検索トレンドを予測
- 予測したワードのランキング順位に応じてポイント付与
- Google Auth
- ユーザーポイントランキング
- 予測結果通知をGmailへ送信
- ポイントをSNS共有

# 技術要素
- サーバサイド: Spring Boot
- フロントエンド: Vuetify
- アカウント: Google Auth
- トレンド取得: [Google Trends API](https://trends.google.co.jp/trends/trendingsearches/daily/rss?geo=JP)

# 設計
- [[ワイヤフレーム]]
- [[API仕様]]
- [[テーブル設計]]

# ポイント体系
- 初期付与: 100pt
- ログインpt: 10pt
- ランキング的中
    - 1位: 賭けpt x 10
    - 2位: 賭けpt x 5
    - 3位: 賭けpt x 3
    - 4〜10位: 賭けpt x 2
    - 11〜20位: 賭けpt x 1.5
