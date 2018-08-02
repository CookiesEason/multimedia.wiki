```
POST /api/user/login
```

Header
```
Content-Type:application/x-www-form-urlencoded
```
Request
```
{
	"username": "username",
	"password": "password"
}
```
Response
```
{
    "msg": "成功",
    "code": 1
}
```
```
{
    "code": 0,
    "msg": "账号或密码错误"
}
{
    "code": 0,
    "msg": "账号未激活，请检查您的邮箱激活"
}
```