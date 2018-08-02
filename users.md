```
GET /api/admin/users?page=0
```

Header
```
Authorization:token
```

Reponse

```
{
  "code": 1,
  "msg": "成功",
  "data": {
    "users": [
      {
        "id": 15,
        "username": "123456789",
        "email": "837447352@qq.com",
        "date": "2018-08-02T06:03:04.000+0000",
        "active": true,
        "enable": true,
        "userInfo": {
          "id": 60,
          "nickname": "123456555",
          "headImgUrl": "https://picture-1253231183.cos.ap-shanghai.myqcloud.com/2018/8/2/4dfb81ab-c086-449a-a269-c60e34cccbc5.png"
        },
        "roleList": [
          {
            "id": 1,
            "role": "ROLE_USER"
          }
        ]
      }
    ],
    "totalElements": 1,//总数据
    "totalPages": 1//总页数
  }
}
```
```
{
  "code": 403,
  "msg": "access deny",
}
```