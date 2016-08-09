# API接口

## 认证授权
对于需要授权接口，每次请求需要携带授权header参数```Remember-Token```,服务端通过该header参数找到对应登陆账户
[获取```Remember-Token```](http://testing.qatime.cn/doc#!/sessions/postApiV1Sessions)
例如:
```
curl -X GET --header 'Accept: application/json' --header 'Remember-Token: remember_token' 'http://qatime.cn/api/v1/live_studio/teachers/1/courses/full?page=1'
```
## 请求参数
#### header参数
heander参数用于认证授权,比如Remember-Token

#### path参数
path参数是放在path中的参数,比如```/api/v1/live_studio/teachers/:teacher_id/courses/full?page=1```中的```teacher_id```

#### query参数
query参数是放在?后面的参数,比如```/api/v1/live_studio/teachers/:teacher_id/courses/full?page=1```中的```page```

#### form参数
form参数用于post请求

## 返回结果
请求结果以json格式返回,返回数据包含```status```字段
* 1 表示正确返回
* 0 表示接口调用错误

#### 正确返回
正确结果包含```data```字段,表示请求返回的结果数据
列如
```
{
  "status": 1,
  "data": {
    "remember_token": "xxxxxx",
    "user": {
      "id": 2268,
      "name": "测试",
      "nick_name": "测试一下",
      "small_avatar_url": "http://qatime-testing.oss-cn-beijing.aliyuncs.com/avatars/small_bc2cd50be0f28ef4ecf3ec003a9765db.jpg"
    }
  }
}
```

#### 错误返回
错误结果包含```error```字段,```error```中包含错误代码```code```和错误消息```msg```
[错误代码](#错误代码)

## 用户登录


## 接口列表
[查看接口列表](http://testing.qatime.cn/doc) 