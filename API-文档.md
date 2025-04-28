# EDENAPI

## 1	用户相关

## 1.1	登录

> POST  /User/Login
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| data|object||true||
|⇥ password|string||true|密码|
|⇥ captchaId|string||true|图像验证码ID|
|⇥ captchaInput|string||true|用户输入的验证码|
|⇥ uname|string||true|用户名（只能与email选一个）|
|⇥ email|string||true|邮箱（只能与uname选一个）|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|返回状态值，200|
| message|string||true|返回信息|
| data|string||true|Token|


## 1.2	注册

> POST  /User/Register
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| Data|object||true||
|⇥ email|string||true|注册邮件|
|⇥ uname|string||true|用户名|
|⇥ password|string||true|用户密码|
|⇥ passwordSecond|string||true|用户密码（而此次确认的）|
|⇥ captcha|string||true|邮箱验证码|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|返回状态值，200|
| message|string||true|返回信息|


## 1.3	发送邮件验证码

> POST  /User/SendEmailVerificationCode
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| Data|object||true||
|⇥ email|string||true|邮件|
|⇥ captchaId|string||true|图形验证码的ID|
|⇥ captchaInput|string||true|验证码|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|string||true|错误代码！200成功，400失败！|
| message|string||true|提示信息或者错误信息|


## 1.4	添加用户喜欢的标签

> POST  /User/AddUsersLikeTag
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| data|object||true||
|⇥ TagCode|string||true|Tag的ID|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|200成功400失败|
| message|string||true|错误信息|


## 1.5	删除用户喜欢的标签 

> POST  /User/DeleteUsersLikeTag
### 响应体
● 200: OK 响应数据格式：JSON


## 1.6	获取用户喜欢的标签

> GET  /User/GetUserUsersLikeTag
### 请求头
| 参数名称 | 默认值 | 描述 |
| ------ | ------ | ------ |
|Authorization||Token|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|string||true|状态码|
| message|string||true|消息|
| data|array[object]||true|返回内容|
|⇥ userCode|number||true|用户Code|
|⇥ tagCode|number||true|TagCode|
|⇥ tagName|string||true|Tag名称|


## 1.7	添加用户不喜欢的标签

> POST  /User/AddUserDislikedTag
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| data|object||true||
|⇥ TagCode|string||true||
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|200成功400失败|
| message|string||true|错误信息|


## 1.8	删除用户不喜欢的Tag

> POST  /User/DeleteUserDislikedTag
### 响应体
● 200: OK 响应数据格式：JSON


## 1.9	获取用户不喜欢的标签

> GET  /User/GetUserDislikedTag
### 请求头
| 参数名称 | 默认值 | 描述 |
| ------ | ------ | ------ |
|Authorization||Token|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|string||true|状态码|
| message|string||true|消息|
| data|array[object]||true|返回内容|
|⇥ userCode|number||true|用户Code|
|⇥ tagCode|number||true|TagCode|
|⇥ tagName|string||true|Tag名称|


## 1.10	添加用户喜欢的文章

> POST  /User/AddUserLikeWork
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| data|object||true||
|⇥ WorkCode|number||true|文章code|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|状态值|
| message|string||true|返回内容|


## 2	验证码相关

## 2.1	获取验证码

> GET  /Captcha/Captcha
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|错误代码！200成功，400失败！|
| data|object||true|返回内容|
|⇥ captchaID|string||true|验证码ID|
|⇥ base64|string||true|图片的Base64|
| message|string||true|返回消息，错误时候是错误消息|


## 3	Tag相关

## 3.1	添加标签

> POST  /Tag/AddTag
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| data|object||true||
|⇥ Name|string||true|Love Confessions|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|200成功400失败|
| message|string||true|错误信息|


## 3.2	获取标签

> GET  /Tag/GetTag
### 接口说明
> name或者code任选一个
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| name|string||true||
| code|string||true||
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|200|
| message|string||true|成功|
| data|array[object]||true||
|⇥ name|string||true|名称|
|⇥ createdAt|string||true|保存时间|
|⇥ code|string||true|Tag的code|


## 3.3	获取所有标签

> GET  /Tag/GetALLTags
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| page|string||true|第几页|
| pageSize|string||true|每页多少|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| data|object||true|数据内容|
|⇥ Name|string||true|Tag名称|
|⇥ Code|string||true|Code编号|
|⇥ CreatedAt|string||true|创建时间|
| message|string||true|返回消息|
| status|string||true|状态码|


## 3.4	根据TagCode获取作品

> GET  /Work/GetWorksByTagCode
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| tagCode|string||true|tag的code|
| page|string||true|第几页|
| pageSize|string||true|每页多少|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| data|object||true|返回内容|
|⇥ Code|string||true|文章code|
|⇥ Tags|string||true|文章拥有的Tag|
|⇥ Description|string||true|文章简介|
|⇥ Title|string||true|文章标题|
| status|string||true|状态码|
| message|string||true|消息|


## 4	作品相关

## 4.1	通过用户喜欢的标签，获取文章（首页的）

> GET  /Work/GetArticlesByUserFavoriteTags
### 请求头
| 参数名称 | 默认值 | 描述 |
| ------ | ------ | ------ |
|Authorization||Token|
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| page|string||true||
| pageSize|string||true||
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|200|
| message|string||true|消息|
| data|array[object]||true|返回内容|
|⇥ code|number||true|文章Code|
|⇥ tags|string||true|TaG列表（名字）|
|⇥ description|string||true|文章介绍|


## 4.2	发布文章

> POST  /Work/ReleaseWork
### 请求头
| 参数名称 | 默认值 | 描述 |
| ------ | ------ | ------ |
|Authorization||Token|
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| data|object||true|返回内容|
|⇥ title|string||true|标题|
|⇥ description|string||true|介绍|
|⇥ content|string||true|内容|
|⇥ Tags|array[string]||true|Tag列表（名字）|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|number||true|200|
| message|string||true|消息|


## 4.3	获取文章内容

> GET  /Work/GetWork
### 请求体(Request Body)
| 参数名称 | 数据类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| workCode|string|0|true|文章code|
### 响应体
● 200: OK 响应数据格式：JSON
| 参数名称 | 类型 | 默认值 | 不为空 | 描述 |
| ------ | ------ | ------ | ------ | ------ |
| status|string||true|状态码|
| message|string||true|返回消息|
| data|object||true|返回内容|
|⇥ work|string||true|文章内容|
|⇥ url|string||true|文章存储URL|

