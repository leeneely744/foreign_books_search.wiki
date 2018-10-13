基本的なデータの集め方
・任意のサイトからISBNや使用語彙数などの情報を得る。
・ISBNをクエリに含めて[楽天ブックス総合検索API](https://webservice.rakuten.co.jp/api/bookstotalsearch/#outputParameter)から書籍のデータを得る
・商品説明文などをどうにか文章解析してタグ情報を生成する

|      Field       |     Type     | Null | Key |    Default    |     Extra      |          説明          |
|------------------|--------------|------|-----|---------------|----------------|------------------------|
| book_id          | int          | No   | PRI | NULL          | auto_increment | ID（自動生成カラム）   |
| title            | varchar(500) | No   |     | default_title |                | 洋書タイトル           |
| author           | varchar(255) | Yes  |     |               |                | 著者名                 |
| publisher_name   | varchar(255) | Yes  |     |               |                | 出版社名               |
| isbn             | int          | No   |     | 0             | unique         | ISBNコード             |
| jan              | int          | Yes  |     |               |                | JANコード              |
| item_caption     | TEXT         | Yes  |     |               |                | 商品説明文             |
| seles_date       | varchar(25)  | Yes  |     |               |                | 出版年度               |
| item_price       | int          | No   |     | 0             |                | 税込み販売価格         |
| item_url         | varchar(500) | Yes  |     |               |                | 商品URL                |
| affiliate_url    | varchar(500) | Yes  |     |               |                | アフィリエイトURL      |
| small_image_url  | varchar(500) | Yes  |     |               |                | 商品画像小             |
| medium_image_url | varchar(500) | Yes  |     |               |                | 商品画像中             |
| large_image_url  | varchar(500) | Yes  |     |               |                | 商品画像大             |
| chirayomi_url    | varchar(500) | Yes  |     |               |                | チラよみURL            |
| availability     | varchar(2)   | Yes  |     |               |                | 在庫状況               |
| postage_flag     | int          | Yes  |     |               |                | 送料フラグ             |
| limited_flag     | int          | Yes  |     |               |                | 限定フラグ             |
| review_count     | int          | Yes  |     |               |                | レビュー件数           |
| review_average   | varchar(5)   | Yes  |     |               |                | レビュー平均           |
| books_genre_id   | varchar(255) | Yes  |     |               |                | 楽天ブックスジャンルID |
| vocabulary       | int          | Yes  |     | 0             |                | 使用語彙数             |
| official_url     | varchar(500) | Yes  |     |               |                | 公式サイトの商品URL    |
| page             | int          | Yes  |     | 0             |                | ページ数               |
| tags             | varchar(500) | Yes  |     |               |                | タグ                   |
| other            | varchar(500) | Yes  |     |               |                | その他の情報           |

`rails generate model Book title:text title_kana:text japanese_title:text author:string author_kana:string publisher_name:string isbn:integer item_caption:text seles_date:date item_price:integer item_url:string affiliate_url:string small_image_url:string medium_image_url:string large_image_url:string availability:string review_count:integer review_average:string books_genre_id:string vocabulary:integer official_url:string page:integer tags:text other:text`

* varchar(x > 255) = text
* varchar(x <=255) = string
* int = integer