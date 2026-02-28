# Tavily Search 使用示例

## 基本示例

### 1. 简单搜索

```bash
# 设置 API 密钥
export TAVILY_API_KEY="your-api-key"

# 搜索
~/.openclaw/skills/tavily-search/scripts/search.sh "AI 技术突破 2026"
```

**输出：**
```
搜索：AI 技术突破 2026
找到 5 条结果
═══════════════════════════════════════
📌 2026 年 AI 技术十大突破
🔗 https://example.com/ai-breakthroughs-2026
📝 2026 年人工智能领域取得了重大进展...
⭐ 评分：0.95
═══════════════════════════════════════
```

### 2. 新闻搜索

```bash
./search.sh "量子计算" --topic news --time_range week
```

### 3. 指定结果数量

```bash
./search.sh "机器学习教程" --max 10
```

## 高级示例

### 4. 限定域名搜索

```bash
curl -X POST https://api.tavily.com/search \
  -H "Content-Type: application/json" \
  -d '{
    "api_key": "$TAVILY_API_KEY",
    "query": "OpenClaw 配置",
    "include_domains": ["github.com", "openclaw.ai"]
  }'
```

### 5. 排除特定域名

```bash
curl -X POST https://api.tavily.com/search \
  -H "Content-Type: application/json" \
  -d '{
    "api_key": "$TAVILY_API_KEY",
    "query": "Python 教程",
    "exclude_domains": ["w3schools.com"]
  }'
```

### 6. 获取 AI 答案

```bash
curl -X POST https://api.tavily.com/search \
  -H "Content-Type: application/json" \
  -d '{
    "api_key": "$TAVILY_API_KEY",
    "query": "量子纠缠是什么",
    "include_answer": true
  }'
```

### 7. 获取完整网页内容

```bash
curl -X POST https://api.tavily.com/search \
  -H "Content-Type: application/json" \
  -d '{
    "api_key": "$TAVILY_API_KEY",
    "query": "React Hooks 使用指南",
    "include_raw_content": true
  }'
```

## 在 OpenClaw 中使用

### 方法 1：直接 exec 调用

```javascript
const { exec } = require('child_process');

exec(`curl -s -X POST https://api.tavily.com/search \\
  -H "Content-Type: application/json" \\
  -d '{"api_key":"'"$TAVILY_API_KEY"'","query":"关键词"}'`, 
  (error, stdout, stderr) => {
    const results = JSON.parse(stdout);
    console.log(results.results[0].content);
  }
);
```

### 方法 2：使用封装脚本

```javascript
const { exec } = require('child_process');

exec(`~/.openclaw/skills/tavily-search/scripts/search.sh "搜索词"`, 
  (error, stdout, stderr) => {
    console.log(stdout);
  }
);
```

## 错误处理示例

```bash
#!/bin/bash

RESPONSE=$(curl -s -w "%{http_code}" -X POST https://api.tavily.com/search \
  -H "Content-Type: application/json" \
  -d "{\"api_key\": \"$TAVILY_API_KEY\", \"query\": \"test\"}")

HTTP_CODE="${RESPONSE: -3}"
BODY="${RESPONSE:0:-3}"

if [ "$HTTP_CODE" != "200" ]; then
    echo "搜索失败 (HTTP $HTTP_CODE)" >&2
    echo "$BODY" | jq '.error.message' >&2
    exit 1
fi

echo "$BODY" | jq '.results'
```

---

_更多示例：https://docs.tavily.com/examples_
