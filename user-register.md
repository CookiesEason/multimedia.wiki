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
    "msg": "[密码长度至少为8位,请输入正确的邮箱格式,邮箱已存在]"//注意是集合
}
```