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
