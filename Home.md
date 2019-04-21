# 以下の初期設定が必要
## すべての環境
'.env'というファイルをルートディレクトリに作成し、'RAKUTEN_AFFILIATE_ID'と'RAKUTEN_APPLY_ID'をアプリに登録

## 本番環境
`config/master.key`というファイルを作成する（.gitignoreに書かれている）
誰かから`config/master.key`の中身を教えてもらい、記入する

# モデル
* [Book](model_book)
* [Genre](model_genre)
* [GenreGroup](model_genre_group)