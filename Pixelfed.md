
## 2019/10/02
Pixelfed対応やめました。
https://github.com/tateisu/SubwayTooter/commit/0d17718402960ce30ab0b6f26fe9adf3d03c7aa2
https://mastodon.juggler.jp/@tateisu/102892109755291872

## Pixelfed 0.10.6 の調査

### たぶん未実装？
- ストリーミングAPIはない。STのカラム設定でオフるの推奨。
- ハッシュタグカラムの中身が空。
- 検索APIが404
- ページネーション用のLinkヘッダーがない https://github.com/pixelfed/pixelfed/issues/1748

### Pixelfed固有の制限？
- 返信ではない投稿には添付メディアが必須。
- 返信に添付メディアを追加することはできない。
- 外部タンスから(リプライではなく)メンションを送っても、Pixelfedのアカウントからそれを確認する方法はない。 https://github.com/pixelfed/pixelfed/issues/1733

### Pixelfedのバグ臭い
- 添付メディアのサムネイル生成がおかしい。 Pixelfed.tokyo の問題なのか Pixelfedの実装の問題なのか不明。
- ステータス本文のメンションのリンク先がおかしい。 https://github.com/pixelfed/pixelfed/issues/1731
- お気に入りやブーストのレスポンス中のFavourited,reblogedがtrueにならない https://github.com/pixelfed/pixelfed/issues/1732
- プロフィールカラムを開けない https://github.com/pixelfed/pixelfed/issues/1730
- verify_credential 中のacctがfull acct https://github.com/pixelfed/pixelfed/issues/1730

### 調査不足
- 添付メディアのトリミングやエフェクトのAPIがあるのか不明
- WebUIから画像を投稿した際にリサイズされることがある。拡張子がjpegでもデータのフォーマットがPNGだったりする。大きな画像でもリサイズされない人もいる。謎い。

### ST側で対応済み
- ステータス本文のハッシュタグのリンクをタグだと認識しない。 https://github.com/tateisu/SubwayTooter/commit/0313b5d2641a646a2927d0a84d450944f6f47d39
- ステータス本文のステータスURLをカラムで開けない。  https://github.com/tateisu/SubwayTooter/commit/0313b5d2641a646a2927d0a84d450944f6f47d39
- 返信かどうかで添付メディアの有無をチェックする。
https://github.com/tateisu/SubwayTooter/commit/1ecf6731d8ac1f23e9f9e01aebdaab262f0344dc
- 「アプリ設定/投稿/添付メディア(Pixelfed)の最大バイト数」を追加。
https://github.com/tateisu/SubwayTooter/commit/de8a4b75750f3ad5d528fba61dcc1f3ec926a9d9
