
## Pixelfed 0.10.6

### たぶん未実装？
- ストリーミングAPIはない。STのカラム設定でオフるの推奨。
- ハッシュタグカラムの中身が空。

### Pixelfed固有の制限？
- 返信ではない投稿には添付メディアが必須。
- 返信に添付メディアを追加することはできない。
- 外部タンスから(リプライではなく)メンションを送っても、Pixelfedのアカウントからそれを確認する方法はない。 https://github.com/pixelfed/pixelfed/issues/1733

### ST側で対応済み
- ステータス本文のハッシュタグのリンクをタグだと認識しない。 https://github.com/tateisu/SubwayTooter/commit/0313b5d2641a646a2927d0a84d450944f6f47d39
- ステータス本文のステータスURLをカラムで開けない。  https://github.com/tateisu/SubwayTooter/commit/0313b5d2641a646a2927d0a84d450944f6f47d39

### バグ臭い
- 添付メディアのサムネイル生成がおかしい。
- ステータス本文のメンションのリンク先がおかしい。 https://github.com/pixelfed/pixelfed/issues/1731
- お気に入りやブーストのレスポンス中のFavourited,reblogedがtrueにならない https://github.com/pixelfed/pixelfed/issues/1732
- プロフィールカラムを開けない https://github.com/pixelfed/pixelfed/issues/1730
- verify_credential 中のacctがfull acct https://github.com/pixelfed/pixelfed/issues/1730

### 調査不足
- 添付メディアのトリミングやエフェクトのAPIがあるのか不明
