```
GET /api/user/info
```

Request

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