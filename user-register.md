```
POST /api/user/register
```

Request

```
{
    "username":"username",
    "email":"email",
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
    "msg": "[密码长度至少为8位, 用户名长度为6-12位, 请输入正确的邮箱格式]"//注意是集合
}
```