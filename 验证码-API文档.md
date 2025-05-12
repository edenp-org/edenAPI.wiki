# 验证码 API文档

## 1. Captcha - 生成验证码
### 方法签名
```csharp
[HttpGet("Captcha")]
public Dictionary<string, object> Captcha()
```

### 请求示例
```http
GET /Captcha/Captcha
```

### 响应结构
```json
{
"status": 200,
"message": "成功",
"data": {
"CaptchaID": "",
"Base64": ""
}
}
```

### 响应字段说明
| 字段 | 类型 | 描述 |
|------------|--------|-------------------------------|
| CaptchaID | string | 验证码会话ID(后续验证时需携带) |
| Base64 | string | 验证码图片的Base64编码 |

---

## 接口特性
| 属性 | 说明 |
|--------------|---------------------------|
| 认证要求 | 无需认证 |
| 请求方法 | GET |
| 响应类型 | application/json |
| 缓存策略 | 建议客户端不缓存响应 |

---

## 通用响应规范
### 成功响应
```json
{
"status": 200,
"message": "成功",
"data": {}
}
```

