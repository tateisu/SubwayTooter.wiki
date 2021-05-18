Nightly fedibird の絵文字リアクション機能

## 対応サーバの見分け方
`GET https://nightly.fedibird.com/api/v1/instance`
- fedibird_capabilities[] に "emoji_reaction" が含まれるなら対応サーバ

## Status エンティティの表現

#### "emoji_reactioned" :boolean?
自分がリアクション済みなら真

#### "emoji_reactions": Array

```
[
	{
		"name":"👍",
		"count":1, // 後述する理由で、0の場合にパーサは対応すること
		"me":false // 自分がリアクションしたなら真
	},
	{
		"name":"zzzsushi",
		"count":1,
		"me":true,
		"url":"https://files-nightly.fedibird.com/custom_emojis/images/000/002/352/original/zzzsushi.png",
		"static_url":"https://files-nightly.fedibird.com/custom_emojis/images/000/002/352/static/zzzsushi.png",
		"domain":null // リモートの絵文字ならdomainが設定される
	}
]
```

## リアクションの追加

- Request Method: PUT
- Request URL: https://nightly.fedibird.com/api/v1/statuses/106245771772524935/emoji_reactions/%F0%9F%91%8D
- Request URL: https://nightly.fedibird.com/api/v1/statuses/106245771772524935/emoji_reactions/zzzsushi
- Request URL: https://nightly.fedibird.com/api/v1/statuses/106245771772524935/emoji_reactions/zzzsushi@domain
- Status Code: 200 
- response: new status

- Emoji 13など、サーバが絵文字として認識しないnameを渡すと422エラーとなる


## リアクションの削除

- Request Method: POST
- Request URL: https://nightly.fedibird.com/api/v1/statuses/106245771772524935/emoji_unreaction
- Status Code: 200 
- response: new status

## 通知イベント(A)
- userストリームに通知(notification)イベントがくる
- ステータスの投稿者に送られる。
- 自分でリアクションした時は通知は来ない
- リアクション解除した時は通知は来ない
- Notificationオブジェクト直下のemoji_reactionはcount=0,me=falseになる。絵文字の種別のみが有効な情報である。

```
{
	"stream":["user"],
	"event":"notification",
	"payload":"..." 下記
}
```

```
payload (notification entity)
{
	"id":"27804",
	"type":"emoji_reaction",
	"created_at":"2021-05-16T16:26:47.440Z",
	"account":{
		"id":"106245800227627389",
		"username":"tateisu_test1",
		"acct":"tateisu_test1","display_name":"",
		"locked":false,
		"bot":false,
		"discoverable":null,
		"group":false,
		"created_at":"2021-05-16T00:00:00.000Z",
		"note":"<p></p>",
		"url":"https://nightly.fedibird.com/@tateisu_test1",
		"avatar":"https://nightly.fedibird.com/avatars/original/missing.png",
		"avatar_static":"https://nightly.fedibird.com/avatars/original/missing.png",
		"header":"https://nightly.fedibird.com/headers/original/missing.png",
		"header_static":"https://nightly.fedibird.com/headers/original/missing.png",
		"followers_count":0,
		"following_count":1,
		"subscribing_count":0,
		"statuses_count":0,
		"last_status_at":null,
		"emojis":[],
		"fields":[]
	},
	"status":{
		"id":"106245771772524935",
		"created_at":"2021-05-16T16:17:00.264Z",
		"in_reply_to_id":null,
		"in_reply_to_account_id":null,
		"sensitive":false,
		"spoiler_text":"",
		"visibility":"public",
		"language":"ja",
		"uri":"https://nightly.fedibird.com/users/tateisu/statuses/106245771772524935",
		"url":"https://nightly.fedibird.com/@tateisu/106245771772524935",
		"replies_count":0,
		"reblogs_count":0,
		"favourites_count":0,
		"favourited":false,
		"reblogged":false,
		"muted":false,
		"bookmarked":false,
		"emoji_reactioned":true,
		"pinned":false,
		"content":"<p>a</p>",
		"reblog":null,
		"application":{ "name":"Web","website":null},
		"account":{
			"id":"106245769695846804",
			"username":"tateisu",
			"acct":"tateisu",
			"display_name":"",
			"locked":false,
			"bot":false,
			"discoverable":null,
			"group":false,
			"created_at":"2021-05-16T00:00:00.000Z",
			"note":"<p></p>",
			"url":"https://nightly.fedibird.com/@tateisu",
			"avatar":"https://nightly.fedibird.com/avatars/original/missing.png",
			"avatar_static":"https://nightly.fedibird.com/avatars/original/missing.png",
			"header":"https://nightly.fedibird.com/headers/original/missing.png",
			"header_static":"https://nightly.fedibird.com/headers/original/missing.png",
			"followers_count":1,
			"following_count":0,
			"subscribing_count":0,
			"statuses_count":1,
			"last_status_at":"2021-05-16",
			"emojis":[],
			"fields":[]
		},
		"media_attachments":[],
		"mentions":[],
		"tags":[],
		"emojis":[],
		"emoji_reactions":[
			{"name":"zzzsushi","count":1,"me":true,
				"url":"https://files-nightly.fedibird.com/custom_emojis/images/000/002/352/original/zzzsushi.png",
				"static_url":"https://files-nightly.fedibird.com/custom_emojis/images/000/002/352/static/zzzsushi.png",
				"domain":null
			},
			{"name":"🎆","count":1,"me":false}
		],
		"card":null,
		"poll":null,
		"quote":null
	},
	"emoji_reaction":{
		"name":"🎆",
		"count":0,
		"me":false
	}
}
```

## 通知イベント(B)
- userストリームに emoji_reaction イベントが来る。
- 「サーバ内のリアクションの他、外部からやってきたLikeやEmojiReactアクティビティも含め、サーバ上で処理されたリアクション全て」
- meは設定されない。 読込済ステータスのリアクション集合とは適切にマージを行う必要がある。

```
{
	"stream":["user"],
	"event":"emoji_reaction",
	"payload":"…"
}
payload: 
{
	"name":"majikayo",
	"count":1, // リアクション削除時は0になる
	"url":"https://files-nightly.fedibird.com/cache/custom_emojis/images/000/003/843/original/a436fd4f7d99b3b7.png",
	"static_url":"https://files-nightly.fedibird.com/cache/custom_emojis/images/000/003/843/static/a436fd4f7d99b3b7.png",
	"domain":"misskey.io",
	"status_id":"106256591712106765"
}
```
