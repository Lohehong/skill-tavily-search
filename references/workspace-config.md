# 工作区配置记录

## 原始 MEMORY.md 配置（已归档）

这些配置信息原本存储在 `~/.openclaw/workspace/MEMORY.md` 中，现在已迁移到 skill。

### 搜索偏好

```markdown
### 网络搜索
- ✅ **优先使用 Tavily API**（通过 exec + curl 直接调用）
- ✅ **备选：必应、百度等搜索引擎**（web_fetch）
- ❌ **不使用 web_search 工具**（OpenClaw 不支持 Tavily）
```

### 搜索方案优先级

1. 🥇 **Tavily API** - 通过 exec + curl 调用（结构化结果）
2. 🥈 **必应搜索** - web_fetch 访问（`https://www.bing.com/search?q=`）
3. 🥉 **百度搜索** - web_fetch 访问（`https://www.baidu.com/s?wd=`）

### 工具使用记录

**可用工具：**
- ✅ `exec` - 命令执行（用于 Tavily API 调用）
- ✅ `web_fetch` - 网页抓取（备选方案）
- ❌ `web_search` - 不使用（OpenClaw 不支持 Tavily）

---

_注意：API 密钥不应存储在此处，应使用环境变量管理。_
