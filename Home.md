Welcome to the uKA wiki!

# キャッチコピー
### Twitterトレンド予測ゲーム | uKA

# コンセプト
- Twitterトレンドを予測
- 予測したトレンドワードのランキング順位に応じてポイント付与
- 毎時トレンドを取得しポイント計算
- Twitter OAuth
- ユーザーポイントランキング
- 予測結果通知をGmailへ送信
- 獲得ポイントをTwitter共有

# 技術要素
- サーバサイド: Spring Boot
- フロントエンド: Vuetify
- アカウント: Twitter OAuth
- トレンド取得: Twitter API

# 設計
- [ワイヤフレーム](https://xd.adobe.com/view/2c9ba013-534e-475c-a1f4-080d7929a6ae-79c8)
- [[DB設計]]
- API仕様（OpenAPI）  
[ステージング](https://uka-api.s3-ap-northeast-1.amazonaws.com/document-staging.html)  
[プロダクション](https://uka-api.s3-ap-northeast-1.amazonaws.com/document-production.html)  
※wikiにあるAPI仕様は古い情報となります