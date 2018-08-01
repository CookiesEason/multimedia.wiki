### 获取个人信息
```
GET /api/user/info
```
Header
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

Header

```
Authorization:token
```
Request
```
form_data
{
  "nickname":"nickname",
  "file":"headImg"
   others.
}
```
Response

```
{
    "code": 1,
    "msg": "成功"
}
```