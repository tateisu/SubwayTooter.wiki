
## 機能の概要
#### QTの作成
- `POST https://sgp.hostdon.ne.jp/api/v1/statuses {"status":"…","quote_id":"101214898018257169"}`
- カラの本文は許容されない。

#### 投稿データの取得
- TLに出る投稿に "quote":(Statusエンティティ) が出るようになる。

#### QTのネスト
- QTのQTは何段までできるのか試してみたら制限がなさそうだった。
- また、jsonデータのレンダリング時に何段でも展開していた。これはサーバ負荷を上げるはず。
- abuseになりかねないのでHostdonとfedibirdに問い合わせて結果待ち。

## STの対応

検討中。

- quoteかquote_id があればcontent末尾の QT: [...] を削る。
- quoteかquote_id があれば引用表記をつける。
- quoteがあればプレビューカードにそれを表示する。

