# 审核功能 API文档

## 2. CheckReviewQuota - 进行审核
### 方法签名
```csharp
[Authorize(false), HttpPost("GetExamineResult")]
public Dictionary<string, object> GetExamineResult(Dictionary<string, object> pairs)
```

### 请求示例
```http
POST /Examine/GetExamineResult
Authorization: Bearer {token}
{
"data"{
"workcode":0
}
}
```
### 字段说明
| 字段 | 类型 | 说明 |
|--------|------|----------------------|
| workcode | long | 文章编号 |

```json
{
"status": 200,
"message": "成功",
"data": {
"AdultResultCode": "0",
"AdultScore": "15",
"AdultContent": ["违规片段1", "违规片段2"],
"AdultEvaluate": "存在少量低俗用语",
"AdultSuggestion": "建议修改「违规词」为「替代词」",

"AIResultCode": "1",
"AIScore": "78",
"AIEvaluate": "检测到AI生成特征",
"AISuggestion": "建议增加个性化表述",

"PoliticsResultCode": "0",
"PoliticsScore": "5",
"PoliticsContent": [],
"PoliticsEvaluate": "无涉政内容",
"PoliticsSuggestion": "保持当前表述",
}
}
```

### 字段说明
#### 成人内容审核
| 字段 | 类型 | 说明 |
|--------------------|----------|------------------------------|
| AdultResultCode | string | 0-正常 / 1-违规 |
| AdultScore | string | 违规概率评分（0-100） |
| AdultContent | string[] | 违规文本片段列表 |
| AdultEvaluate | string | 违规原因分析 |
| AdultSuggestion | string | 修改建议 |

#### AI生成检测
| 字段 | 类型 | 说明 |
|-----------------|--------|------------------------------|
| AIResultCode | string | 0-人工 / 1-疑似AI生成 |
| AIScore | string | AI生成概率评分（0-100） |
| AIEvaluate | string | AI特征分析 |

#### 涉政内容审核
| 字段 | 类型 | 说明 |
|---------------------|----------|------------------------------|
| PoliticsResultCode | string | 0-正常 / 1-违规 |
| PoliticsScore | string | 违规概率评分（0-100） |
| PoliticsContent | string[] | 涉政文本片段列表 |
| PoliticsEvaluate | string | 违规原因分析 |
| PoliticsSuggestion | string | 修改建议 |

---

## 2. CheckReviewQuota - 查询审核配额
### 方法签名
```csharp
[Authorize(false), HttpPost("CheckReviewQuota")]
public Dictionary<string, object> CheckReviewQuota()
```

### 请求示例
```http
POST /Examine/CheckReviewQuota
Authorization: Bearer {token}
```

### 响应结构
```json
{
"data": {
"Count": 950
}
}
```

### 字段说明
| 字段 | 类型 | 说明 |
|--------|------|----------------------|
| Count | int | 本月剩余可用审核次数 |


> 注：每月自动重置1000次审核配额，重置时间为每月1日UTC 00:00