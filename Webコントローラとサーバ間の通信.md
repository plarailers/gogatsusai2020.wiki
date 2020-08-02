# 速度
## コントローラ→サーバ
```
{"speed" : number}
```
numberは0以上255以下の整数
# パスワード
## コントローラ→サーバ

```
{
  "password": string
}
```

## サーバ→コントローラ

日付・時刻は ISO 8601 に基づく文字列。JavaScript の `Date` などで扱える。

### 成功時
```
{
  "code": 0,
  "startTime": "YYYY-MM-DDThh:mm:ss.sssZ",
  "endTime": "YYYY-MM-DDThh:mm:ss.sssZ"
}
```

### エラー時
```
{
  "code": number,
  "message": string,
  "startTime"?: "YYYY-MM-DDThh:mm:ss.sssZ",
  "endTime"?: "YYYY-MM-DDThh:mm:ss.sssZ"
}
```

|code|message|
|:-:|:--|
|1|無効なJSON形式です。|
|2|パスワードが必要です。|
|3|パスワードが存在しません。|
|4|パスワードの有効期限が始まっていません。|
|5|パスワードの有効期限が切れています。|

`code` が `4` か `5` のときには `startTime` と `endTime` が付属する。