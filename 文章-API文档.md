# 文章 API文档

## 1. SaveWork - 保存文章
### 方法签名
```csharp
[Authorize(false), HttpPost("SaveWork")]
public Dictionary<string, object> SaveWork([FromBody] SaveWorkRequest pairs)
```

### 请求格式
```http
POST /Work/SaveWork
Content-Type: application/json
Authorization: Bearer {token}

{
"data": {
"title": "作品标题",
"description": "作品描述",
"content": "作品内容",
"Tags": ["标签1", "标签2"],
"Code": 0
}
}
```

### 入参结构
| 层级 | 参数名 | 类型 | 必填 | 描述 | 约束条件 |
|------|------------|--------------------|------|--------------------------|------------------------------|
| 根 | data | object | 是 | 作品数据容器 | 必须包含完整数据结构 |
| data | title | string | 是 | 作品标题 | 长度>0 |
| data | description| string | 是 | 作品描述 | 长度>0 |
| data | content | string | 是 | 作品正文内容 | 长度>0 |
| data | Tags | List\<string> | 是 | 关联标签列表 | 至少包含1个非空标签 |
| data | Code | long | 是 | 文章code | 0表示新建，非0表示修改  |

### 错误场景
- 400 Bad Request:
- 当`data`字段缺失或结构不完整时
- 标签列表中存在未预定义的标签时

---
## 2. PublishWork - 发布文章
### 方法签名
```csharp
[Authorize(false), HttpPost("PublishWork")]
public Dictionary<string, object> SaveWork([FromBody] PublisWorkRequest pairs)
```

### 请求格式
```http
POST /Work/SaveWork
Content-Type: application/json
Authorization: Bearer {token}

{
"data": {
"Code": "作品Code",
"isScheduledRelease": true,
"ScheduledReleaseTime": "发布时间（UTC）"
}
}
```

### 入参结构
| 层级 | 参数名 | 类型 | 必填 | 描述 | 约束条件 |
|------|------------|--------------------|------|--------------------------|------------------------------|
| 根 | data | object | 是 | 作品数据容器 | 必须包含完整数据结构 |
| data | title | string | 是 | 作品标题 | 长度>0 |
| data | Code | long | 是 | 作品code| 长度>0 |
| data | isScheduledRelease | bool | 是 | 是否定时发布 | 非空 |
| data | ScheduledReleaseTime | string | 是 | 保存时间 | 非空  |

### 错误场景
- 400 Bad Request:
- 当`data`字段缺失或结构不完整时
- 标签列表中存在未预定义的标签时

---

## 3. GetWork - 获取单个作品
### 方法签名
```csharp
[HttpGet("GetWork")]
public Dictionary<string, object> GetWork(long workCode = 0)
```

### 请求示例
```http
GET /Work/GetWork?workCode=123456
```

### 参数说明
| 参数名 | 类型 | 必填 | 默认值 | 描述 | 值域约束 |
|----------|------|------|--------|------------------|-------------------|
| workCode | long | 是 | 0 | 作品唯一编号 | 必须>0的有效值 |

### 特殊说明
- 当workCode=0或无效时会返回"未查询到数据"错误

---

## 4. GetArticlesByUserFavoriteTags - 获取用户收藏标签的作品
### 方法签名
```csharp
[Authorize(false), HttpGet("GetArticlesByUserFavoriteTags")]
public Dictionary<string, object> GetArticlesByUserFavoriteTags(int page = 0, int pageSize = 0)
```

### 请求示例
```http
GET /Work/GetArticlesByUserFavoriteTags?page=1&pageSize=10
```

### 分页参数
| 参数名 | 类型 | 必填 | 默认值 | 描述 | 推荐值范围 |
|----------|------|------|--------|--------------------|----------------|
| page | int | 否 | 0 | 当前页码 | 建议从1开始计数 |
| pageSize | int | 否 | 0 | 每页显示条目数 | 建议10-50 |

### 实现细节
- 当page/pageSize=0时：返回所有匹配结果（慎用）
- 分页逻辑：`skip = (page-1)*pageSize`

---

## 5. GetWorksByTagCode - 按标签获取作品
### 方法签名
```csharp
[HttpGet("GetWorksByTagCode")]
public Dictionary<string, object> GetWorksByTagCode(long tagCode = 0, int page = 0, int pageSize = 0)
```

### 请求示例
```http
GET /Work/GetWorksByTagCode?tagCode=789&page=2&pageSize=20
```

### 参数说明
| 参数名 | 类型 | 必填 | 默认值 | 描述 | 特殊约束 |
|----------|------|------|--------|--------------------|-----------------|
| tagCode | long | 是 | 0 | 标签唯一标识 | 必须>0的有效值 |
| page | int | 否 | 0 | 分页页码 | 同前 |
| pageSize | int | 否 | 0 | 每页条目数 | 同前 |

### 错误处理
- 当tagCode=0时：立即返回"没有标签！"错误

---

## 通用响应结构
```json
{
"status": 200, // 状态码
"message": "成功", // 操作结果描述
"data": {} // 实际业务数据（各接口结构不同）
}
```

## 全局错误响应
```json
{
"status": 400,
"message": "错误描述",
"errDate": 1683945600000, // 错误时间戳（仅系统异常时存在）
"hResult": -2146233088 // 系统错误代码（仅系统异常时存在）
}
```

## 认证要求
- 标有`[Authorize]`的方法需要携带有效的Authorization头
- Token获取方式：通过系统的认证接口获取JWT令牌