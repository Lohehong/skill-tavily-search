# Tavily API 文档摘要

## 基础信息

**API 端点：** `https://api.tavily.com/search`

**请求方法：** POST

**Content-Type：** application/json

## 请求格式

```json
{
  "api_key": "your-api-key",
  "query": "搜索关键词",
  "search_depth": "basic",
  "max_results": 5,
  "topic": "general"
}
```

## 完整参数列表

### 必需参数

| 参数 | 类型 | 说明 |
|------|------|------|
| `api_key` | string | API 密钥 |
| `query` | string | 搜索关键词 |

### 可选参数

| 参数 | 类型 | 默认值 | 说明 |
|------|------|--------|------|
| `search_depth` | string | "basic" | "basic" 或 "advanced" |
| `max_results` | number | 5 | 1-10 |
| `topic` | string | "general" | "general" 或 "news" |
| `time_range` | string | - | "day", "week", "month", "year" |
| `include_domains` | array | - | 限定域名列表 |
| `exclude_domains` | array | - | 排除域名列表 |
| `include_answer` | boolean | false | 是否包含 AI 生成的答案 |
| `include_raw_content` | boolean | false | 是否包含完整网页内容 |

## 响应格式

```json
{
  "query": "搜索关键词",
  "follow_up_questions": null,
  "answer": null,
  "images": [],
  "results": [
    {
      "title": "网页标题",
      "url": "网页链接",
      "content": "摘要内容",
      "score": 0.95,
      "raw_content": null,
      "published_date": "2026-02-28"
    }
  ]
}
```

## 错误码

| 状态码 | 说明 |
|--------|------|
| 200 | 成功 |
| 400 | 请求参数错误 |
| 401 | API 密钥无效 |
| 429 | 请求频率超限 |
| 500 | 服务器错误 |

## 限制

### 免费层级

- **月度请求**：1000 次
- **并发请求**：10 次/分钟
- **最大结果数**：10 条

### 付费层级

- **Starter**：$25/月，10000 次
- **Pro**：$250/月，100000 次
- **Enterprise**：定制

## 最佳实践

1. **缓存结果** - 相同查询缓存 5-10 分钟
2. **批量请求** - 避免频繁的单次请求
3. **错误重试** - 5xx 错误添加指数退避重试
4. **结果过滤** - 使用 include/exclude_domains 精确搜索

---

_完整文档：https://docs.tavily.com_
