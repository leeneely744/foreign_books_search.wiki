基本的なデータの集め方
・Level3のジャンルごとに[楽天ブックス洋書検索API](https://webservice.rakuten.co.jp/api/booksforeignbooksearch/)から情報を取得する
・APIから得られない情報はスクレイピングしたりitem_captionを解析したりしてどうにかする

|      Field       |     Type     | Null | Key |    Default    |     Extra      |          説明          |
|------------------|--------------|------|-----|---------------|----------------|------------------------|
| id               | int          | No   | PRI | NULL          | auto_increment | ID（自動生成カラム）   |
| title            | varchar(500) | No   |     | default_title |                | 洋書タイトル           |
| author           | varchar(255) | Yes  |     |               |                | 著者名                 |
| publisher_name   | varchar(255) | Yes  |     |               |                | 出版社名               |
| isbn             | int          | No   |     | 0             | unique         | ISBNコード             |
| item_caption     | TEXT         | Yes  |     |               |                | 商品説明文             |
| seles_date       | varchar(25)  | Yes  |     |               |                | 出版年度               |
| seles_date_converted| varchar(25)| Yes |     |               |                | 出版年度を修正したもの   |
| item_url         | varchar(500) | Yes  |     |               |                | 商品URL                |
| affiliate_url    | varchar(500) | Yes  |     |               |                | アフィリエイトURL      |
| small_image_url  | varchar(500) | Yes  |     |               |                | 商品画像小             |
| medium_image_url | varchar(500) | Yes  |     |               |                | 商品画像中             |
| large_image_url  | varchar(500) | Yes  |     |               |                | 商品画像大             |
| review_count     | int          | Yes  |     |               |                | レビュー件数           |
| review_average   | varchar(5)   | Yes  |     |               |                | レビュー平均           |
| books_genre_id   | varchar(255) | Yes  |     |               |                | 楽天ブックスジャンルID |
| vocabulary       | int          | Yes  |     | 0             |                | 使用語彙数             |
| official_url     | varchar(500) | Yes  |     |               |                | 公式サイトの商品URL    |
| page             | int          | Yes  |     | 0             |                | ページ数               |
| tags             | varchar(500) | Yes  |     |               |                | タグ                   |
| other            | varchar(500) | Yes  |     |               |                | その他の情報           |

* varchar(x > 255) = text
* varchar(x <=255) = string
* int = integer