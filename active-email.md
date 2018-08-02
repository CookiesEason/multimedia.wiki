### 激活邮箱
Request
```
GET /api/user/activateEmail?username=xxx&activeCode=xxx
```

Reponse
```
{
    "code": 1,
    "msg": "成功"
}
{
    "code": 1,
    "msg": "已经激活"
}
```
```
{
    "code": 0,
    "msg": "激活邮件已经过期,稍后重新发送新的激活邮件"
}
{
    "code": 0,
    "msg": "激活失败,请确认邮箱信息"
}
```
