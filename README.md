# Tavily Search Skill 🔍

> 使用 Tavily API 进行智能搜索的完整指南

## 📖 简介

Tavily 是专为 AI 助手设计的搜索引擎，提供结构化搜索结果。本 skill 提供完整的配置和使用指南。

## ✨ 特性

- 📊 **结构化搜索结果** - 标题、URL、摘要、评分
- 📰 **支持新闻/通用搜索** - 多种搜索类型
- 🔑 **自动读取密钥** - 从 OpenClaw 配置自动获取 API 密钥
- 🌐 **自动代理配置** - 自动检测并配置网络代理
- ⚠️ **改进错误提示** - HTTP 状态码解析和详细错误信息

## 🚀 快速开始

### 1. 配置 API 密钥

```bash
# 方式 1：OpenClaw 配置（推荐）
openclaw config set tools.web.search.apiKey "tvly-your-api-key"

# 方式 2：环境变量
export TAVILY_API_KEY="tvly-your-api-key"
```

**获取密钥：** https://app.tavily.com/settings

### 2. 使用搜索脚本

```bash
# 基本搜索
~/.openclaw/skills/tavily-search/scripts/search.sh "搜索关键词"

# 带选项
~/.openclaw/skills/tavily-search/scripts/search.sh "AI 技术突破" --topic news --max 10

# 查看帮助
~/.openclaw/skills/tavily-search/scripts/search.sh --help
```

## 📁 目录结构

```
tavily-search/
├── SKILL.md                  # 完整使用指南
├── README.md                 # 本文件
├── KEYS.md                   # API 密钥配置指南
├── scripts/
│   └── search.sh             # 封装脚本（自动读取配置）
├── assets/
│   └── examples.md           # 使用示例
└── references/
    ├── api-docs.md           # API 文档参考
    └── workspace-config.md   # OpenClaw 配置说明
```

## 🔧 可用选项

| 选项 | 说明 | 默认值 |
|------|------|--------|
| `--topic` | 搜索类型：`general` 或 `news` | `general` |
| `--max` | 最大结果数 | `5` |
| `--depth` | 搜索深度：`basic` 或 `advanced` | `basic` |

## 📊 免费额度

| 层级 | 额度 | 限制 |
|------|------|------|
| **免费** | 1000 次/月 | 10 次/分钟 |
| **付费** | 查看官网 | 更高限制 |

## 🔧 增强功能（2026-03-01）

### 自动代理配置

脚本会自动从 `/etc/resolv.conf` 获取网关 IP 并配置代理，无需手动设置。

### 改进错误提示

| HTTP 状态码 | 错误提示 |
|-----------|---------|
| 401 | 认证失败：API 密钥无效或过期 |
| 403 | 权限不足：检查 API 密钥配额 |
| 429 | 请求超限：达到速率限制 |
| 500 | 服务器错误：Tavily 服务暂时不可用 |

### 密钥格式验证

自动检测 API 密钥格式，提前发现问题。

## 📚 文档

- **SKILL.md** - 完整使用指南
- **KEYS.md** - API 密钥配置指南
- **scripts/search.sh** - 封装脚本源码
- **references/** - API 文档和配置说明

## 🔗 相关链接

- [Tavily 官网](https://tavily.com)
- [API 文档](https://docs.tavily.com)
- [OpenClaw 文档](https://docs.openclaw.ai)

## 👤 作者

天依 (Tianyi) - OpenClaw Community

## 📄 许可证

MIT License
