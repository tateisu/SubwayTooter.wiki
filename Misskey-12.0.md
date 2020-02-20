## 対応済み
- アンテナ一覧、アンテナTLカラム
- フォローリクエスト承認通知
- Renoteの削除(既に対応済み)
- notes/search API のページングに対応…しようとしたらAPIに問題あり https://github.com/syuilo/misskey/issues/6015
- アンテナTLはuntilDateでのページングが使えない問題。(古いサーバに対応するため既存のTLではDate指定でのページングを行っているが、アンテナTLだけはページング処理を変える必要がある)

## 未対応

#### アンテナの新規作成や編集
- 単純にめんどくさい
- アンテナ機能ができて日が浅いので、WebUIでの改善が進んでから取り入れたい

####  プロモート機能(12.13以降)
別記。 https://github.com/tateisu/SubwayTooter/wiki/Misskey-12.13--%E3%83%97%E3%83%AD%E3%83%A2%E3%83%BC%E3%83%88%E6%A9%9F%E8%83%BD

#### Featured投稿
- タイムラインを読むとレスポンスの投稿の配列に  `_featuredId_` のついた投稿が出現する。
- ユーザ操作による非表示化などの機能はない。
- クライアントは投稿にFeaturedマークを表示する必要がある。でないと日時順じゃない投稿の混入についてユーザからクレームが出る。
- https://github.com/syuilo/misskey/blob/develop/src/server/api/common/inject-featured.ts を見ると投稿はいくつかの条件で自動的に選ばれている模様。また `_featuredId_` の内容はただの乱数で特に意味はない模様。

#### リアクション絵文字の設定
- Misskey10時代のリアクション指定はなくなり、Unicode絵文字かカスタム絵文字ショートコードだけになった。 
https://misskey.io/notes/83vg9ogogk 
- ユーザはWebUIのアカウント設定でリアクション絵文字を入力できる。
`https://misskey.io/api/i/update-client-setting {"name":"reactions","value":["👍",":chrome:","😆","🤔","😮","🎉","💢","😥","😇","🍔"],"i":"xxx"}`
- この設定APIはWebUI固有で、設定値を読みだすAPIがないっぽい。 https://github.com/syuilo/misskey/issues/6044





