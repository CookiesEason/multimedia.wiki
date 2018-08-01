### 获取个人信息
```
GET /api/user/info
```
Head
```
Authorization:token
```
Response

```
{
    "code": 1,
    "msg": "成功",
    "data": {
        "id": id,
        "username": "username",
        "userInfo": {
            "id": id,
            "nickname": "nickname",
            "headImgUrl": "headImgUrl"
        },
        "roleList": [
            {
                "id": 1,
                "role": "role"
            }
        ]
    }
}
```
### 更新个人信息
```
POST /api/user/info
```

Head

```
Authorization:token
```
Request
```
{
  "nickname":"nickname",
   "xxx":"xxx"
}
```
Response

```
{
    "code": 1,
    "msg": "成功"
}
```