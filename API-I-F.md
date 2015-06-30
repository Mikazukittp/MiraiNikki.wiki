# ユーザ操作
## 新規登録

### request
```
POST http://localhost:3000/api/v1/user
```
#### parameter
|key|value|
|:---:|:---:|
|user[username]| sample|
|user[password]|password1!|

### response
```
{
  "id": 1,
  "username": "sample",
  "email": null,
  "birthday": null,
  "token": "/fmJUtqOxE7hDibXB4g/GvpS5nwqbgn6"
}
```

## ログイン

### request
```
POST http://localhost:3000/api/v1/user
```
#### parameter
|key|value|
|:---:|:---:|
|username| sample|
|password|password1!|

### response
```
{
  "id": 1,
  "username": "sample",
  "email": null,
  "birthday": null,
  "token": "/fmJUtqOxE7hDibXB4g/GvpS5nwqbgn6"
}
```

## ユーザ情報取得

### request
```
GET http://localhost:3000/api/v1/user/1
```

### response
```
{
  "id": 1,
  "username": "sample",
  "email": null,
  "birthday": null,
  "token": "/fmJUtqOxE7hDibXB4g/GvpS5nwqbgn6"
}
```



# 日記操作
## 新規作成
### request
```
POST http://localhost:3000/api/v1/post
```
### parameter
| key | value |
|:---:|:---:|
|post[content]|ランボルギーニを買う|
|post[date]|2020-4-1|

### header
| key | value |
|:---:|:---:|
|uid|1|
|token|/fmJUtqOxE7hDibXB4g/GvpS5nwqbgn6|

### response
```
{
  "id": 1,
  "content": "ランボルギーニを買う",
  "date": "2020-04-01",
  "user_id": 1,
  "created_at": "2015-06-30T12:40:03.769Z",
  "updated_at": "2015-06-30T12:40:03.769Z"
}
```

## 一覧取得
### request
```
GET http://localhost:3000/api/v1/post
```

### header
| key | value |
|:---:|:---:|
|uid|1|
|token|/fmJUtqOxE7hDibXB4g/GvpS5nwqbgn6|

### response
```
[
  {
    "id": 1,
    "content": "ランボルギーニを買う",
    "date": "2020-04-01",
    "user_id": 1,
    "created_at": "2015-06-30T12:40:03.769Z",
    "updated_at": "2015-06-30T12:40:03.769Z"
  },
  {
    "id": 2,
    "content": "宇宙旅行に行く",
    "date": "2030-04-01",
    "user_id": 1,
    "created_at": "2015-06-30T12:43:16.510Z",
    "updated_at": "2015-06-30T12:43:16.510Z"
  }
]
```

## 詳細情報取得
### request
```
GET http://localhost:3000/api/v1/post/1
```

### header
| key | value |
|:---:|:---:|
|uid|1|
|token|/fmJUtqOxE7hDibXB4g/GvpS5nwqbgn6|

### response
```
{
  "id": 1,
  "content": "ランボルギーニを買う",
  "date": "2020-04-01",
  "user_id": 1,
  "created_at": "2015-06-30T12:40:03.769Z",
  "updated_at": "2015-06-30T12:40:03.769Z"
}
```


