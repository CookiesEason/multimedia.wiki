```
POST /api/user/head
```

Header
```
Authorization:token
```
Request
```
form-data
"file": "file"
```
Response
```
{
    "code": 1,
    "msg": "成功",
    "data": "https://picture-1253231183.cos.ap-shanghai.myqcloud.com/2018/8/1/d2510553-a5a6-453b-b901-bc0242c5596d.gif"
}

{
    "code": 0,
    "msg": "发生错误,请检查你的文件,文件大小不能超过5Mb"
}
```