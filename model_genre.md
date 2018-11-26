基本的なデータの集め方
・[楽天ブックスジャンル検索API](https://webservice.rakuten.co.jp/api/ichibagenresearch/)の、ジャンルID = 005（洋書）以下のLevel3のジャンルを取得する
・Level2のジャンル情報も取っておく

|      Field       |     Type     | Null | Key |    Default    |     Extra      |          説明          |
|------------------|--------------|------|-----|---------------|----------------|------------------------|
| id               | int          | No   | PRI | NULL          | auto_increment | ID（自動生成カラム）     |
| books_genre_id   | varchar(255) | No   |     |               |                | ジャンルID              |
| books_genre_name | varchar(255) | No   |     |               |                | ジャンル名              |
| genre_level      | int          | No   |     |               |                | ジャンル階層レベル       |

* varchar(x > 255) = text
* varchar(x <=255) = string
* int = integer