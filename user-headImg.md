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
    "data": "imgurl"
}

{
    "code": 0,
    "msg": "发生错误,请检查你的文件,文件大小不能超过5Mb"
}
```