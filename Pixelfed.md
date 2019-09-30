
### Pixelfed 0.10.6
- ストリーミングAPIはない。STのカラム設定でオフるの推奨。
- 返信ではない投稿には添付メディアが必須。
- 返信に添付メディアを追加することはできない。
- 添付メディアのサムネイル生成がおかしい。
- 添付メディアのトリミングやエフェクトのAPIがあるのか不明
- 外部タンスから(リプライではなく)メンションを送っても、Pixelfedのアカウントからそれを確認する方法はない。
- ステータス本文のハッシュタグのリンクをタグだと認識しない。 https://github.com/tateisu/SubwayTooter/commit/0313b5d2641a646a2927d0a84d450944f6f47d39
- ステータス本文のステータスURLをカラムで開けない。  https://github.com/tateisu/SubwayTooter/commit/0313b5d2641a646a2927d0a84d450944f6f47d39
- ステータス本文のメンションのリンク先がおかしい。 https://github.com/pixelfed/pixelfed/issues/1731
- ハッシュタグカラムの中身が空。たぶんサーバ側の問題
- お気に入りやブーストのレスポンス中のFavourited,reblogedがtrueにならない https://github.com/pixelfed/pixelfed/issues/1732
- プロフィールカラムを開けない https://github.com/pixelfed/pixelfed/issues/1730
- verify_credential 中のacctがfull acct https://github.com/pixelfed/pixelfed/issues/1730

