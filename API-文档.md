# EDENAPI
[toc]

## 1	用户相关

## 1.1	发送邮件验证码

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

