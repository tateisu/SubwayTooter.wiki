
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

## その他
- Hostdonは対応を延期した https://mstdn.hostdon.jp/@hostdon/103708257667065546
- Fedibirdは対応検討中らしい https://fedibird.com/@noellabo/103708470283102425
- Yuitoは対応サーバのリストをアプリ内に埋め込んでいるらしい。 https://odakyu.app/@ars42525/103708399937038674 この方法は非公開のテストサーバなどに対応できないためSTでは採用したくない。
- 引用の返信の引用の返信…などしたら何段レンダリングされるんだろうか

## STの対応

#### コミット https://github.com/tateisu/SubwayTooter/commit/09d4a4cbcbd96c1fefe512eaa2395befb9e1506a
- quoteかquote_id があれば引用表記をつける。
- quoteがあればプレビューカードにそれを表示する。
- プレビューカードを用意した&カード非表示設定がオフならcontent末尾の QT: [...] を削る。

#### コミット https://github.com/tateisu/SubwayTooter/commit/ef5beb32d918b4fec3a4a0363bd880631fff7c55
- 対応してるサーバならブーストボタン列に引用ボタンを表示する。本文中のQTリンクを削るのをやめる。 

#### 検討中
- 引用ボタンの表示の有無をアプリ設定で変更可能にする？

