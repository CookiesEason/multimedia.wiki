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
        "id": 1,
        "username": "837447352@qq.com",
        "date": "2018-08-22 13:10:47",
        "active": true,
        "enable": true,
        "userInfo": {
            "id": 5,
            "nickname": "帅哥一号",
            "headImgUrl": "",
            "signature": "个性签名",
            "introduction": "简介",
            "sex": "保密",
            "province": "浙江",
            "city": "杭州",
            "zone": null
        },
        "roleList": [
            {
                "id": 2,
                "role": "ROLE_ADMIN"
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