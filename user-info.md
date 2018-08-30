### 获取个人信息
```
GET /api/user/info/{userId}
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
        "id": 15,
        "username": "username",
        "email": "email",
        "date": "data",//2018-08-04 13:21:05
        "active": boolean,
        "enable": boolean,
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
```
失败则跳转登录页面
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
{
    "nickname": "帅哥一号",
    "signature": "个性签名",
    "introduction": "简介",
    "sex": "保密",
    "province": "浙江",
    "city": "杭州"
    "zone":"zone"
}
```
Response

```
{
    "code": 1,
    "msg": "成功"
}
```