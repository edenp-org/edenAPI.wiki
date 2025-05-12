---

# 用户 API文档

## 1. Login - 用户登录
### 方法签名
```csharp
[HttpPost("Login")]
public Dictionary<string, object> Login([FromBody] LoginRequest request)
```

### 请求格式
```http
POST /User/Login
Content-Type: application/json

{
"data": {
"Password": "用户密码",
"CaptchaId": "验证码ID",
"CaptchaInput": "验证码",
"Uname": "用户名（与邮箱二选一）",
"Email": "邮箱（与用户名二选一）"
}
}
```

### 入参结构
| 层级 | 参数名 | 类型 | 必填 | 描述 |
|------|---------------|--------|------|--------------------------|
| data | Password | string | 是 | 密码 |
| data | CaptchaId | string | 是 | 验证码会话ID |
| data | CaptchaInput | string | 是 | 用户输入的验证码 |
| data | Uname/Email | string | 是 | 登录标识（用户名或邮箱） |


---

## 2. RefreshToken - 令牌刷新
### 方法签名
```csharp
[HttpPost("RefreshToken")]
public Dictionary<string, object> RefreshToken()
```

### 请求要求
```http
POST /User/RefreshToken
Cookie: refreshToken={有效的刷新令牌}
```

### 实现流程
1. 从Cookie获取refreshToken
2. 验证令牌有效性
3. 生成新的accessToken（1小时有效）
4. 更新Redis中的令牌记录

---

## 3. SendEmailVerificationCode - 发送邮箱验证码
### 方法签名
```csharp
[HttpPost("SendEmailVerificationCode")]
public Dictionary<string, object> SendEmailVerificationCode([FromBody] SendEmailVerificationCodeRequest request)
```

### 请求格式
```http
POST /User/SendEmailVerificationCode
Content-Type: application/json

{
"data": {
"Email": "user@example.com",
"CaptchaId": "验证码ID",
"CaptchaInput": "验证码"
}
}
```

### 参数验证
| 参数 | 验证规则 |
|---------------|-----------------------------------|
| Email | 符合RFC 5322邮箱格式 |
| CaptchaInput | 与CaptchaId对应的验证码匹配 |


---

## 4. Register - 用户注册
### 方法签名
```csharp
[HttpPost("Register")]
public Dictionary<string, object> Register([FromBody] RegisterRequest request)
```

### 请求格式
```http
POST /User/Register
Content-Type: application/json

{
"data": {
"Email": "user@example.com",
"Uname": "username",
"Password": "加密后的密码",
"PasswordSecond": "重复密码",
"Captcha": "邮箱验证码"
}
}
```

### 字段验证矩阵
| 字段 | 类型 | 必填 |
|----------------|--------|------|
| Email | string | 是 |
| Uname | string | 是 |
| Password | string | 是 |
| Captcha | string | 是 |

---

## 5. 标签管理接口
### 通用参数结构
```json
{
"data": {
"TagCode": 123456789
}
}
```

### 接口列表
| 方法名 | HTTP方法 | 路径 | 功能描述 |
|-------------------------|----------|-------------------------|------------------|
| AddUsersLikeTag | POST | /User/AddUsersLikeTag | 添加偏好标签 |
| DeleteUsersLikeTag | POST | /User/DeleteUsersLikeTag | 删除偏好标签 |
| AddUserDislikedTag | POST | /User/AddUserDislikedTag | 添加屏蔽标签 |
| DeleteUserDislikedTag | POST | /User/DeleteUserDislikedTag | 删除屏蔽标签 |

### 标签操作约束
1. TagCode必须存在于标签库
2. 同一标签不能重复添加
3. 每日添加上限：50个标签

---

## 6. 作品收藏接口
### AddUserLikeWork - 收藏作品
```csharp
[Authorize(false), HttpPost("AddUserLikeWork")]
public Dictionary<string, object> AddUserLikeWork([FromBody] AddUserLikeWorkRequest request)
```

### 请求格式
```http
POST /User/AddUserLikeWork
Content-Type: application/json
Authorization: Bearer {accessToken}

{
"data": {
"WorkCode": 987654321
}
}
```

---

## 全局响应规范
### 成功响应
```json
{
"status": 200,
"message": "操作成功描述",
"data": {} // 各接口数据结构不同
}
```

### 错误响应
```json
{
"status": 400,
"message": "具体错误描述",
"errDate": 1683945600000, // 异常发生时间戳（仅系统错误）
"hResult": -2146233088 // 系统错误代码（仅系统错误）
}
```


> 注意：所有时间字段均采用UTC时区，前端需根据用户时区进行转换处理