# モデル構造

![erd_pdf__1_page_](https://user-images.githubusercontent.com/2284908/32098400-87cafe0e-bb47-11e7-8248-aa7585697659.png)

# 1. Crawler

## 収集
5ブログから収集
RSS から一覧取得 → Crawl してタグをスクレイピング

## 登録
ブログに紐付いた記事を Article モデルとして扱う。

しかし同一の内容のものは Story モデルとして集約する。

Blog <- Article -> Story

タイトルの正規化して識別する。

# 2. API

// TODO
主に Story の取得 API を用意している
* paging
* filter (title 検索, tag 指定)
