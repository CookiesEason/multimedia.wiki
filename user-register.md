```
POST /api/user/register
```

Request

```
{
    "username":"username",
    "password":"password"
}
```
Response

```
{
    "code": 1,
    "msg": "成功"
}
```
```
{
    "code": 0,
    "msg": "失败",
    "data": [
        "请输入正确的邮箱格式",
        "密码长度至少为8位"
    ]
}
```