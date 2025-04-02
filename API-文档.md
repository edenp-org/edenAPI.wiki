# EDENAPI
[toc]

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


## 1.5	添加用户讨厌的标签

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

