# 🔑 API 密钥配置指南

## ⚡ 快速配置（3 步完成）

### 步骤 1：获取密钥

从 Tavily 官网获取 API 密钥：https://app.tavily.com/settings

### 步骤 2：选择存储方式

**方式 A：OpenClaw 配置（推荐）**
```bash
openclaw config set tools.web.search.apiKey "tvly-your-api-key"
```

**方式 B：环境变量**
```bash
echo 'export TAVILY_API_KEY="tvly-your-api-key"' >> ~/.bashrc
source ~/.bashrc
```

### 步骤 3：验证配置

```bash
# 验证 OpenClaw 配置
openclaw config get tools.web.search.apiKey

# 验证环境变量
echo $TAVILY_API_KEY

# 测试 API
~/.openclaw/skills/tavily-search/scripts/search.sh "测试"
```

---

## 📍 密钥存储位置

### 当前系统配置

| 存储方式 | 位置 | 状态 |
|----------|------|------|
| **OpenClaw 配置** | `~/.openclaw/openclaw.json` | ✅ 已配置 |
| **环境变量** | `~/.bashrc` | ⭕ 可选 |

### 配置文件路径

```
~/.openclaw/
├── openclaw.json              # 主配置文件（含 API 密钥）
├── openclaw.json.bak          # 备份文件（可能含旧密钥）
└── logs/
    └── config-audit.jsonl     # 配置变更日志（可能含密钥）
```

### 配置内容示例

```json
{
  "tools": {
    "web": {
      "search": {
        "apiKey": "tvly-xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx"
      }
    }
  }
}
```

---

## 🔒 安全建议

### ✅ 推荐做法

1. **使用 OpenClaw config 命令** - 自动管理文件权限
2. **文件权限 600** - 仅所有者可读写
3. **不提交到 git** - 确保 `.gitignore` 包含配置文件
4. **定期轮换密钥** - 每 3-6 个月更新

### ⚠️ 避免的做法

1. ❌ 不要硬编码在脚本中
2. ❌ 不要明文发送到聊天
3. ❌ 不要提交到版本控制
4. ❌ 不要使用弱权限（如 777）

---

## 🧹 清理敏感信息

### 删除备份文件

```bash
# 删除可能包含密钥的备份
rm ~/.openclaw/openclaw.json.bak
```

### 检查 git 状态

```bash
# 确保配置文件在 .gitignore 中
cat ~/.openclaw/.gitignore | grep openclaw.json
```

### 清理日志（可选）

```bash
# 查看日志中是否有敏感信息
grep -n "tvly-dev" ~/.openclaw/logs/*.jsonl

# 如有需要，清理旧日志
rm ~/.openclaw/logs/config-audit.jsonl
```

---

## 📞 故障排除

### 问题 1：密钥未设置

```bash
# 检查配置
openclaw config get tools.web.search.apiKey

# 如果显示空，重新配置
openclaw config set tools.web.search.apiKey "tvly-your-key"
```

### 问题 2：权限错误

```bash
# 检查文件权限
ls -la ~/.openclaw/openclaw.json

# 如果权限不对，修复
chmod 600 ~/.openclaw/openclaw.json
```

### 问题 3：API 调用失败

```bash
# 测试 API
curl -X POST https://api.tavily.com/search \
  -H "Content-Type: application/json" \
  -d '{"api_key":"tvly-your-key","query":"test"}'

# 检查响应
# 成功：返回 JSON 结果
# 失败：返回错误信息
```

---

## 📚 相关文档

- **SKILL.md** - 完整使用指南
- **scripts/search.sh** - 封装脚本（自动读取配置）
- **references/api-docs.md** - API 文档

---

_最后更新：2026-02-28 | 安全等级：中等_
