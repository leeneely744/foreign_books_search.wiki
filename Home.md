# 以下の初期設定が必要
## すべての環境
'.env'というファイルをルートディレクトリに作成し、以下の定数を設定する必要がある。
* RAKUTEN_AFFILIATE_ID(楽天アフィリエイトID)
* RAKUTEN_APPLY_ID(楽天アプリID)
* API_URL(GraphQLにアクセスするためのポート情報付きURL。開発環境用と本番環境用の両方のURLがある)

## 本番環境
`config/master.key`というファイルを作成する（.gitignoreに書かれている）
誰かから`config/master.key`の中身を教えてもらい、記入する

# モデル
* [Book](model_book)
* [Genre](model_genre)
* [GenreGroup](model_genre_group)