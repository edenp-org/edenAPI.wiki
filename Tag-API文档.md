---

# Tag API文档

## 1. AddTag - 添加标签
### 方法签名
```csharp
[Authorize(false), HttpPost("AddTag")]
public Dictionary<string, object> AddTag(Dictionary<string, object> pairs)
```

### 请求格式
```http
POST /Tag/AddTag
Content-Type: application/json
Authorization: Bearer {token}

{
"data": {
"Name": "标签名称"
}
}
```

### 参数说明
| 层级 | 参数名 | 类型 | 必填 | 约束条件 |
|------|--------|--------|------|---------------------|
| data | Name | string | 是 | 1. 唯一标签名称<br>2. 长度>0 |

---

## 2. GetTag - 查询标签
### 方法签名
```csharp
[HttpGet("GetTag")]
public Dictionary<string, object> GetTag(string name = "", long code = 0)
```

### 请求示例
```http
GET /Tag/GetTag?name=前端 # 模糊查询
GET /Tag/GetTag?code=123456789 # 精确查询
```

### 参数说明
| 参数名 | 类型 | 必填 | 默认值 | 查询模式 |
|--------|--------|------|--------|-------------------|
| name | string | 否 | 空 | 模糊匹配标签名称 |
| code | long | 否 | 0 | 精确匹配标签编码 |

### 响应结构
```json
{
"data": [
{
"Code": 123456789,
"Name": "标签名称",
"CreatedAt": "2023-01-01T00:00:00Z"
}
]
}
```

---

## 3. GetALLTags - 分页获取所有标签
### 方法签名
```csharp
[HttpGet("GetALLTag")]
public Dictionary<string, object> GetALLTags(int page = 0, int pageSize = 0)
```

### 请求示例
```http
GET /Tag/GetALLTag?page=2&pageSize=20
```

### 分页参数
| 参数名 | 类型 | 必填 | 默认值 | 功能说明 |
|----------|------|------|--------|------------------|
| page | int | 否 | 0 | 页码（从1开始） |
| pageSize | int | 否 | 0 | 每页记录数量 |

### 响应结构
```json
{
"data": [
{
"Code": 987654321,
"Name": "后端开发",
"CreatedAt": "2023-01-02T00:00:00Z"
}
]
}
```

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

### 错误响应
```json
{
"status": 400,
"message": "错误描述"
}
```

---

## 接口访问要求
| 接口 | 认证要求 | HTTP方法 |
|----------|-----------------------|----------|
| AddTag | 需要Authorization头 | POST |
| GetTag | 无需认证 | GET |
| GetALLTags | 无需认证 | GET |