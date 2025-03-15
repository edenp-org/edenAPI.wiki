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

